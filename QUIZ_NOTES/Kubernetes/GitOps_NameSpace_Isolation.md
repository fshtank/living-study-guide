# GitOps Namespace Isolation | Automation
- Argo
- Flux (2.0 Release this week Nov 23, 2026)

--- 
## Repo Structure: One Directory Per Tenant

The foundational pattern is **directory-as-tenant**. Adding a new team is a single PR that adds a folder — no manual `kubectl` steps.

```
platform-infra/
├── tenants/
│   ├── _template/              # base kustomization all tenants inherit
│   │   ├── kustomization.yaml
│   │   ├── namespace.yaml
│   │   ├── resourcequota.yaml
│   │   ├── limitrange.yaml
│   │   ├── networkpolicy-deny-all.yaml
│   │   ├── networkpolicy-allow-internal.yaml
│   │   └── rolebinding.yaml
│   ├── team-payments/
│   │   ├── kustomization.yaml  # overlays _template, sets team name
│   │   └── values.yaml         # tier, quota overrides, allowed egress
│   ├── team-checkout/
│   │   ├── kustomization.yaml
│   │   └── values.yaml
│   └── team-search/
│       ├── kustomization.yaml
│       └── values.yaml
├── policies/                    # Kyverno / Gatekeeper constraints
└── gitops/                      # ApplicationSet or Kustomization manifests
```

Each tenant's `kustomization.yaml` inherits the template:

```yaml
# tenants/team-payments/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - ../_template
  - namespace.yaml
  - resourcequota.yaml
  - limitrange.yaml
  - networkpolicy.yaml
  - rolebinding.yaml
namePrefix: team-payments-
labels:
  - pairs:
      tenant: payments
      cost-center: cc-1234
```

The `_template/namespace.yaml` carries the Pod Security label so it's never forgotten:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: team-payments
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/warn: restricted
    tenant: payments
```

---

## GitOps Controller: Two Approaches

### Argo CD — ApplicationSet fan-out

An Argo CD `ApplicationSet` with a **list generator** reads a file per tenant and creates one `Application` per team. Adding a tenant = adding a line to the list file.

```yaml
# gitops/tenant-appset.yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: tenant-provisioning
  namespace: argocd
spec:
  generators:
    - list:
        elements:
          - name: team-payments
            path: tenants/team-payments
          - name: team-checkout
            path: tenants/team-checkout
          - name: team-search
            path: tenants/team-search
  template:
    metadata:
      name: '{{name}}-isolation'
    spec:
      project: platform
      source:
        repoURL: https://git.example.com/platform-infra.git
        targetRevision: main
        path: '{{path}}'
      destination:
        server: https://kubernetes.default.svc
        namespace: '{{name}}'
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
        syncOptions:
          - CreateNamespace=true
```

**Key Argo CD multi-tenancy settings:**

| Setting | Purpose |
|---|---|
| `AppProject` per tenant | Restricts which source repos and destination namespaces that project can deploy to |
| `clusterResourceWhitelist: []` | Tenants can't create cluster-scoped resources |
| `sourceNamespaces` (Argo CD ≥ 2.5) | Allows tenant-managed `Application` resources to live in their own namespace instead of `argocd` |
| `syncOptions: CreateNamespace=true` | Namespace is created atomically with the first sync, not as a separate step |

### Flux — Kustomization with ServiceAccount impersonation

Flux has no separate RBAC layer. Multi-tenancy comes from **service account impersonation**: each tenant's `Kustomization` names a limited SA, and Kubernetes RBAC does the enforcing.

```yaml
# gitops/tenants/team-payments.yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: team-payments
  namespace: flux-system
spec:
  interval: 5m
  path: ./tenants/team-payments
  prune: true
  sourceRef:
    kind: GitRepository
    name: platform-infra
  serviceAccountName: team-payments-reconciler  # limited SA
  targetNamespace: team-payments
```

The `team-payments-reconciler` SA is bound via a `RoleBinding` to a `Role` that only allows managing resources **in `team-payments`**. The platform admin's SA is the only one that can create or delete namespaces.

**Flux 2.10 (released this week)** adds `managedNamespaces` to the `Kustomization` spec, enabling declarative namespace provisioning with CEL-validated names and automatic pruning — tenant onboarding becomes a single `Kustomization` object with no separate namespace-creation step.

---

## CI Validation: The Gate Before Merge

A PR that adds a new tenant directory must pass automated checks **before** it can merge. This is where most teams go wrong — they merge and then discover the quota is missing or the NetworkPolicy is wrong.

```yaml
# .github/workflows/tenant-onboarding.yml
name: Tenant Onboarding Validation

on:
  pull_request:
    paths:
      - 'tenants/**'

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup kubectl
        run: |
          curl -LO "https://dl.k8s.io/release/$(curl -Ls https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
          chmod +x kubectl && sudo mv kubectl /usr/local/bin/

      - name: Detect changed tenant
        id: changed
        run: |
          CHANGED=$(git diff --name-only origin/main | grep '^tenants/' | head -1 | cut -d/ -f2)
          echo "tenant=$CHANGED" >> $GITHUB_OUTPUT

      - name: Kustomize build
        run: |
          kustomize build tenants/${{ steps.changed.outputs.tenant }} > /tmp/rendered.yaml

      - name: Validate required resources
        run: |
          grep -q 'kind: ResourceQuota' /tmp/rendered.yaml
          grep -q 'kind: LimitRange' /tmp/rendered.yaml
          grep -q 'kind: NetworkPolicy' /tmp/rendered.yaml
          grep -q 'pod-security.kubernetes.io/enforce' /tmp/rendered.yaml
          echo "All required isolation resources present"

      - name: Dry-run apply
        run: |
          kubectl apply --dry-run=server -f /tmp/rendered.yaml \
            --kubeconfig=${KUBECONFIG}

      - name: Policy lint (Kyverno)
        run: |
          kyverno apply policies/ --resource /tmp/rendered.yaml
```

**What this catches:** missing quota, missing default-deny NetworkPolicy, wrong PSA label, invalid YAML, quota values that exceed the cluster ceiling.

---

## Kyverno Generate: Auto-Provision on Namespace Creation

An alternative (or complement) to the GitOps directory pattern: use Kyverno `generate` rules so that **creating the namespace triggers creation of all isolation primitives**. The GitOps repo only needs to contain the namespace definition.

```yaml
# policies/tenant-bootstrap.yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: tenant-bootstrap
spec:
  validationFailureAction: Enforce
  rules:
    # Generate ResourceQuota
    - name: generate-quota
      match:
        any:
          - resources:
              kinds: [Namespace]
              selector:
                matchExpressions:
                  - key: tenant
                    operator: Exists
      generate:
        apiVersion: v1
        kind: ResourceQuota
        name: tenant-quota
        namespace: "{{ request.object.metadata.name }}"
        synchronize: true
        data:
          spec:
            hard:
              requests.cpu: "10"
              requests.memory: 20Gi
              limits.cpu: "20"
              limits.memory: 40Gi
              pods: "50"
              services.loadbalancers: "2"

    # Generate default-deny NetworkPolicy
    - name: generate-default-deny
      match:
        any:
          - resources:
              kinds: [Namespace]
              selector:
                matchExpressions:
                  - key: tenant
                    operator: Exists
      generate:
        apiVersion: networking.k8s.io/v1
        kind: NetworkPolicy
        name: default-deny-all
        namespace: "{{ request.object.metadata.name }}"
        synchronize: true
        data:
          spec:
            podSelector: {}
            policyTypes: [Ingress, Egress]

    # Generate intra-namespace allow
    - name: generate-allow-internal
      match:
        any:
          - resources:
              kinds: [Namespace]
              selector:
                matchExpressions:
                  - key: tenant
                    operator: Exists
      generate:
        apiVersion: networking.k8s.io/v1
        kind: NetworkPolicy
        name: allow-same-namespace
        namespace: "{{ request.object.metadata.name }}"
        synchronize: true
        data:
          spec:
            podSelector: {}
            policyTypes: [Ingress, Egress]
            ingress:
              - from:
                  - podSelector: {}
            egress:
              - to:
                  - podSelector: {}
              - to:
                  - namespaceSelector:
                      matchLabels:
                        kubernetes.io/metadata.name: kube-system
                    podSelector:
                      matchLabels:
                        k8s-app: kube-dns

    # Generate PSA restricted label
    - name: enforce-psa
      match:
        any:
          - resources:
              kinds: [Namespace]
              selector:
                matchExpressions:
                  - key: tenant
                    operator: Exists
      validate:
        message: "Tenant namespaces must have pod-security.kubernetes.io/enforce=restricted"
        pattern:
          metadata:
            labels:
              pod-security.kubernetes.io/enforce: restricted
```

**Onboarding becomes a single command:**

```bash
kubectl create namespace team-payments \
  --dry-run=client -o yaml | \
  kubectl label -f - --local \
    tenant=payments \
    cost-center=cc-1234 \
  -o yaml | kubectl apply -f -
```

Kyverno's `generate` rules fire, and the namespace, quota, NetworkPolicies, and PSA label all appear atomically. `synchronize: true` means if someone later deletes the ResourceQuota, Kyverno recreates it on the next admission.

**Trade-off vs. the GitOps directory pattern:**

| | GitOps directory | Kyverno generate |
|---|---|---|
| Source of truth | Git repo | Kyverno policy (in cluster) |
| Audit trail | PR + commit | Audit log only |
| Per-tenant overrides | `values.yaml` per tenant | Requires separate policy per tier |
| Drift detection | `selfHeal: true` in GitOps controller | `synchronize: true` in generate rule |
| Complexity | Lower (just YAML in a repo) | Higher (Kyverno must be running and healthy) |

Most mature platforms use **both**: the GitOps repo is the source of truth for the namespace definition and per-tenant overrides, and Kyverno enforces that the required labels and PSA settings are present as a backstop.

---

## The Full Onboarding Flow

```
Team requests onboarding
        │
        ▼
Platform admin (or self-service bot) creates PR:
  adds tenants/team-new/ directory
  adds entry to ApplicationSet list (Argo CD)
  or adds Kustomization YAML (Flux)
        │
        ▼
CI pipeline runs:
  • kustomize build
  • kubectl apply --dry-run=server
  • Kyverno policy lint
  • quota sanity check (doesn't exceed cluster ceiling)
        │
        ▼
PR reviewed & merged
        │
        ▼
GitOps controller detects change:
  Argo CD: ApplicationSet reconciles → creates Application → syncs
  Flux:    Kustomization reconciles → applies manifests
        │
        ▼
Cluster now has:
  • Namespace with PSA labels
  • ResourceQuota + LimitRange
  • Default-deny + allow-internal NetworkPolicies
  • RoleBindings scoped to the namespace
  • (Kyverno) auto-generated resources as backstop
        │
        ▼
Team gets:
  • kubectl context for their namespace
  • Git repo (or CODEOWNERS path) for their workloads
  • Argo CD AppProject / Flux SA scoped to their namespace
```

---

## Drift Detection and Self-Healing

The GitOps controller's `selfHeal: true` (Argo CD) or `prune: true` (Flux) is what makes this more than a one-time provisioning. If a tenant (or a compromised pod) deletes their own `ResourceQuota` or modifies a `NetworkPolicy`, the next reconciliation cycle (typically 5 minutes) restores it from the Git repo.

**What this does NOT protect against:** a tenant with write access to their namespace can modify their own `NetworkPolicy` to allow cross-namespace traffic *between* reconciliation cycles. The mitigation is the **AdminNetworkPolicy** (cluster-scoped, admin-owned) that sets a deny-cross-namespace floor tenants cannot override, plus audit log alerting on `networkpolicies` mutations.

