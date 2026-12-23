---
title: "Placement groups"
description: "AWS description and use of EC2 Key Pairs"
categories: [Network, Security]
tags: [SSH, keys]
---

# Placement Groups

**AWS Placement groups** are logical groupings of EC2 instances within an AWS Region that let you control *where* your instances are physically placed on the underlying networking hardware. By default, AWS spreads instances across a Location to reduce interference, but placement groups give you explicit influence over instance placement patterns — trading off network performance, availability, and capacity for your specific workload.

You can see them in the console under **EC2 → Network & Security → Placement Groups**, which matches the page you shared.

### The four placement strategies

| Strategy | How it places instances | Best used for | Key trade-off |
|---|---|---|---|
| **Cluster** | Packs instances close together inside a single Availability Zone, enabling low-latency, high-throughput networking | HPC, tightly-coupled compute clusters, ML/AI training, GPU workloads using EFA | A hardware failure can affect all instances at once; harder to get capacity |
| **Spread** | Places each instance on distinct underlying hardware (dedicated hosts), either within one AZ or across up to 6 AZs | Databases, critical applications where you want to minimize correlated failures; small, essential sets of servers | Hard limit of **7 instances per AZ per strategy**; higher cost if using dedicated hosts |
| **Partition** | Divides instances into partitions on separate racks with independent power/networking; no two partitions share underlying hardware | Large distributed, replicated workloads: Hadoop, Cassandra, Kafka, HBase, MongoDB | Doesn't provide the ultra-low latency of cluster mode |
| **Spread (host level) / Capacity reservation–aware variants** | Newer options tie placement to Capacity Reservations or Dedicated Hosts | Workloads needing guaranteed capacity plus placement control | Requires managing reservations/hosts alongside |

> Note: AWS recently added **UltraServers** and **Capacity Manager** (both marked "New" in your console sidebar) — these work alongside placement groups for large-scale AI/HPC capacity, letting you reserve contiguous capacity that placement groups then schedule onto.

### What they're used for

- **Low-latency networking**: Cluster groups combined with **Elastic Fabric Adapter (EFA)** and instance types that support "cluster networking" (e.g. `p5`, `trn1`, `c6gn`, `g5`) deliver the microsecond-level latency needed for distributed training and simulation.
- **High throughput**: Increased network bandwidth between instances in the same group.
- **Fault isolation**: Spread and partition strategies keep instances from sharing racks, power supplies, or network switches, so a single failure doesn't take down your whole fleet.
- **Predictable performance**: Reduces "noisy neighbor" network interference for latency-sensitive apps.

### Important constraints & gotchas

- A placement group is scoped to **one Region**, but the strategy determines AZ scope (cluster = single AZ; spread/partition = one or many AZs).
- You **cannot merge** placement groups, and an instance can belong to only **one** group at a time.
- **Cannot change strategy** after creation — you must launch new instances into a new group.
- Naming rules: names must be unique per account/Region; alphanumeric, hyphens, underscores.
- Stopping/starting an instance in a **cluster** group may fail to restart if capacity isn't available — use **stop-mode "keep stopped resources"** or Capacity Reservations to avoid this.
- Quotas: e.g., up to 7 instances per AZ for spread groups; partition groups limited by total instance count per Region.
- Some instance types/families aren't supported in certain strategies (notably burstable `t` classes in cluster groups).

### Quick CLI example

```bash
# Create a cluster placement group
aws ec2 create-placement-group \
  --group-name hpc-cluster-1 \
  --strategy cluster \
  --region us-east-1

# Launch an instance into it
aws ec2 run-instances \
  --image-id ami-0abcdef1234567890 \
  --instance-type p5.48xlarge \
  --placement GroupName=hpc-cluster-1 \
  --count 8
```

**Rule of thumb:** use **cluster** when instances must talk to each other fast, **spread** when you have a handful of irreplaceable servers, and **partition** when you run a large replicated distributed system.