# Architecture and Workload Scheduling

## 1. Overview

- 3-node bare-metal k3s deployment
- Hybrid x86_64 and ARM64 architecture
- 21 GB total RAM
- Dell Latitude 7490 serves as primary compute and control plane
- Raspberry Pis provide edge services, secondary compute, and distributed storage
- GitOps is managed through Forgejo and Argo CD

## 2. Hardware Inventory

| Node | Architecture | RAM | Storage | Primary Role |
| --- | --- | --- | --- | --- |
| Dell Latitude 7490 | x86_64 | 16 GB | SSD | Control plane, primary compute, storage peer |
| Raspberry Pi 3 | ARM64 | 1 GB | SD Card | Edge compute, ingress, DNS |
| Raspberry Pi 4 | ARM64 | 4 GB | USB SSD | Compute, storage peer |

## 3. Node Roles and Responsibilities

### Dell Latitude 7490
- Primary k3s control-plane node
- Hosts Argo CD and Forgejo
- Handles memory-intensive workloads
- Primary Longhorn storage peer
- Hosts the observability stack

### Raspberry Pi 3
- Dedicated edge and ingress node
- Hosts Traefik reverse proxy / ingress controller
- Hosts Pi-hole + Unbound recursive DNS
- Excluded from Longhorn storage due to limited RAM and SD card storage

### Raspberry Pi 4
- Hosts lightweight application workloads
- Secondary Longhorn storage peer
- Provides additional ARM64 compute capacity
- Hosts a second independent Pi-hole + Unbound deployment

## 4. Scheduling Configuration

### 4.1 Node Taints and Tolerations

- Pi-3 is tainted with `compute-only`, restricting workload scheduling to pods explicitly configured with a matching toleration.
- This prevents ordinary application workloads from being scheduled on the resource-constrained edge node.
- Pi-hole + Unbound workloads tolerate this taint, allowing DNS services to run on the dedicated edge node.
- Tolerations permit scheduling onto tainted nodes but do not guarantee placement; additional scheduling constraints may be required.

### 4.2 Node Labels and Workload Affinity

- Node labels and affinity rules are used where necessary to influence workload placement.
- Workload placement takes into consideration hardware capabilities, resource availability, and storage requirements.
- Architecture compatibility is particularly important when scheduling across x86_64 and ARM64 nodes.
- Longhorn replica placement is managed separately from application workload placement.

### 4.3 Storage and Workload Placement Considerations

- Longhorn replica placement is restricted to the Dell and Raspberry Pi 4.
- The Raspberry Pi 3 is excluded from Longhorn replica scheduling to avoid sustained storage I/O against its boot SD card.
- Applications consuming Longhorn-backed PVCs may run on nodes that do not participate in Longhorn replica storage.
- Volume attachment and replica placement are separate operations.
- Stateful workloads must account for volume availability, replica health, and node scheduling constraints.

### 4.4 DNS Redundancy and Configuration Synchronization

- Two independent Pi-hole + Unbound deployments operate on the Raspberry Pi 3 and Raspberry Pi 4.
- Nebula Sync synchronizes Pi-hole configuration between the deployments.
- Each deployment provides an independent DNS service instance.
- The Raspberry Pi 4 provides an additional DNS endpoint in the event of Pi 3 failure.
- Configuration synchronization is separate from service availability: Nebula Sync does not automatically provide DNS failover. Clients must have an alternative DNS server configured to use the second instance.

## 5. Resource Management Considerations

- The Dell is reserved for memory-intensive workloads and control-plane services.
- Raspberry Pi 3 has limited memory capacity and is primarily dedicated to edge services.
- Raspberry Pi 4 provides additional compute capacity for lightweight workloads.
- Workload resource requests and limits should account for the limited memory available on ARM nodes.
- Multi-architecture container image compatibility must be considered when deploying workloads across the cluster.

## 6. Design Decisions and Trade-offs

I chose to implement a bare-metal cluster with no off-premises cloud components to eliminate third-party infrastructure dependencies as much as possible, and to minimize the amount of personal data stored on hardware not under my physical control.

The decision to design this as a mixed-architecture cluster was almost inevitable, seeing as the market for ultra-low-power x86_64 devices, particularly single-board computers, was practically nonexistent when I designed the project.

The Raspberry Pi 3 is excluded from Longhorn to prevent its boot SD card from degrading under sustained storage I/O load. This decision was informed by prior experience; heavy disk activity resulted in three SD card failures over a three-month period, prompting me to design this as a cost-saving measure.

The Dell is designated as the control plane because the Raspberry Pi 4 does not have enough memory to comfortably support the control-plane components of k3s while retaining sufficient resources for useful workloads.

The Raspberry Pi 4 participates in the distributed storage scheme as a peer due to its ability to boot from USB 3.0, freeing it from requiring an SD card, as well as providing a second physical replication point for Longhorn volumes.

The two independent Pi-hole deployments provide DNS redundancy across separate physical nodes. Nebula Sync maintains configuration consistency between them without requiring both instances to share a single deployment or storage dependency.
