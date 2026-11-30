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

