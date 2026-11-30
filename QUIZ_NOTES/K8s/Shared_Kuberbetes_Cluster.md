# shared Kubernetes cluster

A **shared Kubernetes cluster** is a single cluster (one control plane, one set of worker nodes) that multiple teams, projects, or customers use simultaneously, isolated from each other through Kubernetes-native mechanisms rather than physical separation.

## Core Architecture

- **One control plane** (API server, etcd, scheduler, controller manager) shared by all tenants.
- **Worker nodes** are shared; tenant workloads (pods) run side by side on the same nodes and kernel.
- **Namespaces** are the primary logical boundary — one per team or per team/environment (e.g., `payments-dev`, `payments-prod`).

## Isolation Mechanisms

| Mechanism | Purpose |
|---|---|
| **Namespaces** | Logical scoping of resources and names |
| **RBAC** (RoleBindings per namespace) | Controls who can do what within a tenant's boundary |
| **NetworkPolicy** (default-deny baseline) | Prevents cross-tenant network traffic |
| **ResourceQuota + LimitRange** | Caps CPU/memory/object counts per namespace to prevent "noisy neighbor" |
| **Pod Security Admission** (`restricted` label) | Blocks privileged containers, host namespaces, root |
| **Admission controllers / policy engines** | Enforce org-wide standards (image allowlists, required labels, etc.) |

## Two Tenancy Models

- **Soft (logical) multi-tenancy** — namespaces + RBAC + NetworkPolicy + quotas on a shared control plane and shared nodes. Suited for **internal teams** that trust each other.
- **Virtual control plane per tenant** (e.g., vCluster) — each tenant gets a dedicated API server, CRDs, and RBAC root, but pods still run on the host's shared nodes. Suited for tenants who need **cluster-admin-level control** or their own CRDs.

## Trade-offs

- **Pros:** lower cost (one control plane to operate), simpler upgrades, consolidated monitoring, better resource utilization.
- **Cons:** a control-plane vulnerability or a kernel-level container escape can affect all tenants; noisy-neighbor risk on shared nodes; blast radius is larger than a dedicated cluster.

In practice, most organizations run **one shared cluster per environment** (dev / staging / prod) with the layered isolation above, and graduate to dedicated clusters only for regulated, region-pinned, or contractually isolated workloads.

--- 

## The Core Decision: Trust

Every architectural choice flows from one question: **do the tenants trust each other?**

| Trust level | Model | Blast radius of a compromise |
|---|---|---|
| Same org, same security policy | Hardened namespaces | Shared control plane + shared kernel |
| Semi-trusted (different BU, SaaS back-end) | vCluster or dedicated node pools | Isolated control plane, shared kernel |
| Untrusted / external / regulated | Dedicated cluster | Fully separate |

Namespaces alone are **not** a security boundary. They scope names and RBAC, but the kernel, the API server, the CNI overlay, cluster DNS, and cluster-scoped objects (CRDs, PriorityClasses, Secrets in etcd) are all shared. A well-built namespace tenancy is a *policy* boundary, not a *physical* one.

---

## The Five Isolation Layers (Namespace Model)

Each layer addresses a different attack or failure vector. Skipping any one of them is the most common production mistake.

### 1. RBAC — API access control

- Namespace-scoped `Role` + `RoleBinding` per tenant. **Never** `ClusterRoleBinding` for tenants.
- Scope to **groups**, not individual users; audit on a schedule.
- Explicitly deny access to `rbac.authorization.k8s.io` resources so tenants can't escalate.
- Set `automountServiceAccountToken: false` on workloads that don't call the API — a mounted token is the most common lateral-movement vector.

### 2. NetworkPolicy — east-west traffic

By default **every pod can reach every other pod** in the cluster. This is the gap most teams underestimate.

- Apply a **default-deny** ingress + egress policy in every tenant namespace from the moment it's created.
- Then explicitly allow: intra-namespace traffic, DNS to CoreDNS (the rule everyone forgets), specific cross-tenant services, and egress to the internet only where needed.
- Your CNI must actually enforce policies — not all do. Cilium and Calico are the standard choices; Cilium adds L7 filtering.
- **New in 2026:** `AdminNetworkPolicy` (ANP) and `BaselineAdminNetworkPolicy` (BANP) are cluster-scoped policies that a platform admin can enforce *before and after* tenant-owned NetworkPolicy. This gives you an admin-set "deny cross-namespace by default" floor that tenants cannot override — a significant improvement over the old model where a tenant could delete their own default-deny.

### 3. ResourceQuota + LimitRange — noisy-neighbor prevention

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: team-quota
  namespace: team-payments-prod
spec:
  hard:
    requests.cpu: "50"
    requests.memory: 100Gi
    limits.cpu: "100"
    limits.memory: 200Gi
    persistentvolumeclaims: "10"
    requests.storage: 500Gi
    pods: "100"
    services: "20"
    services.loadbalancers: "5"
    services.nodeports: "0"   # disable NodePort
```

- `ResourceQuota` caps **total** consumption per namespace.
- `LimitRange` enforces **per-container** minimums/maximums so a pod can't request 0 CPU and then consume the node.
- Always deploy both together. Quotas without LimitRanges let a single pod starve the namespace.

### 4. Pod Security Admission — workload security

- Label every tenant namespace with `pod-security.kubernetes.io/enforce: restricted`.
- This blocks: privileged containers, `hostNetwork`, `hostPID`, `hostIPC`, `hostPath` volumes, running as root, and privilege escalation.
- Tenants cannot remove the label if their RBAC has no write access to Namespace objects.
- Platform namespaces (ingress, monitoring) may use `baseline` or `privileged` where justified.

### 5. Admission policy engine — org-wide standards

Use Kyverno or OPA Gatekeeper for rules that go beyond Pod Security:

- Image allowlists (only images from your registry)
- Required labels (tenant, cost-center, environment)
- Prohibit specific syscalls, seccomp profiles, or volume types
- Enforce `seccompProfile: RuntimeDefault` everywhere
- **New in Kubernetes 1.36 (GA):** user namespaces via `spec.hostUsers: false` map root inside the container to an unprivileged UID on the host, so a breakout lands as `nobody` instead of root. This doesn't remove the shared kernel but makes exploiting it significantly harder.

---

## vCluster: The Middle Ground

vCluster (by Loft Labs, Apache 2.0) is the dominant virtual-control-plane tool. Mechanically:

- Each tenant gets a **real Kubernetes API server, controller-manager, and datastore** (SQLite by default) running as a StatefulSet + syncer pods inside a namespace on the host cluster.
- From the tenant's `kubectl`, it's indistinguishable from a dedicated cluster: own API endpoint, own CRDs, own ClusterRoles, own Kubernetes minor version.
- The syncer schedules the tenant's pods down onto the host's shared nodes.

**What it isolates:**
| Isolates | Namespaces | vCluster | Dedicated cluster |
|---|---|---|---|
| API server | No | **Yes** | Yes |
| etcd / datastore | No | **Yes** | Yes |
| CRDs & webhooks | No | **Yes** | Yes |
| RBAC root | No | **Yes** | Yes |
| Nodes & kernel | No | No (optional private nodes) | Yes |

**When vCluster earns its weight:**
- Tenant needs `cluster-admin`
- Tenant needs their own CRDs
- Tenant needs a different Kubernetes minor version
- You want to eliminate the shared-API-server privilege-escalation attack surface

**Cost comparison (50 tenants on EKS):**

| Component | Namespaces | vCluster | Dedicated clusters |
|---|---|---|---|
| Control plane | $73/mo (1 EKS) | $73/mo (1 EKS) | $3,650/mo (50 EKS) |
| vCluster overhead | — | ~$400/mo | — |
| Worker nodes | $2,800/mo | $3,200/mo | $7,000/mo |
| **Total** | **~$3,073/mo** | **~$3,923/mo** | **~$12,650/mo** |

---

## Operational Practices That Separate Good from Broken

**Provisioning pipeline, not manual creation.**
The single highest-leverage production change: never let a human create a tenant namespace manually. Every onboarding runs through a pipeline that atomically creates the namespace, default-deny NetworkPolicy, RoleBindings, ResourceQuota, LimitRange, and Pod Security labels. Isolation should never be a step someone forgot.

**API Priority and Fairness.**
Once you have more than a handful of tenants, the shared API server becomes a contention point. Create per-tenant `FlowSchema` objects and rate-limit each tenant into its own `PriorityLevelConfiguration`. This is the control-plane equivalent of ResourceQuota and is mandatory at scale.

**Dedicated node pools for sensitive tenants.**
Taint nodes + matching toleration + node affinity keeps noisy or sensitive workloads off other tenants' nodes. A container escape lands on a node running only that tenant's pods. This doesn't make an escape harmless (the node still holds kubelet credentials and runs platform DaemonSets), but it shrinks the blast radius.

**Runtime sandboxing for untrusted code.**
If tenants are mutually untrusted, the shared kernel is the real trust boundary. gVisor (Google) or Kata Containers (Intel) provide a lightweight VM boundary between the container and the host kernel. This is the step that moves you from "soft" to "hard" isolation on shared nodes.

**Monitoring per tenant.**
Per-tenant dashboards, NetworkPolicy drop-rate alerting, and audit log analysis for cross-namespace access attempts. A shared cluster without per-tenant observability is a shared cluster where you can't tell which tenant caused the incident.

**Secrets encryption at rest.**
Kubernetes Secrets are base64-encoded, not encrypted, by default. Enable etcd encryption (via `EncryptionConfiguration` or a KMS) so that a node compromise or etcd backup leak doesn't expose plaintext secrets.

---

## Emerging Alternatives Worth Knowing

- Capsule — self-service namespace provisioning without `cluster-admin`, lighter than vCluster (~50 MB/tenant vs. ~200-500 MB), good for internal teams who need "a namespace" as a first-class onboarding unit.
- kcp — workspaces as a first-class API scope; can scale to 100-1000+ tenants with minimal per-tenant overhead, compared to vCluster's practical ceiling of ~100.
- Kamaji — runs many real (not virtual) control planes at low cost, a middle ground between vCluster and dedicated clusters.

Most large organizations end up with a **hybrid**: hardened namespaces for the majority of internal teams, vCluster for tenants who need CRDs or cluster-admin, and dedicated clusters for the few regulated or externally-facing workloads where compliance or residency rules out a shared API server.

