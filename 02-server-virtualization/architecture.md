# Reference Architecture — Proxmox & Storage

The diagram below is a generalized representation. Replace labels only with sanitized, non-sensitive information.

```mermaid
flowchart TB
    subgraph Cluster["Proxmox VE Cluster — 3 Nodes"]
      N1["Node 1\nCompute + Ceph OSD"]
      N2["Node 2\nCompute + Ceph OSD"]
      N3["Node 3\nCompute + Ceph OSD"]
      MON["Ceph MON services\n3-monitor configuration"]
      N1 --- N2
      N2 --- N3
      N3 --- N1
      N1 --- MON
      N2 --- MON
      N3 --- MON
    end
    NAS["QNAP NAS\nNFS Storage"]
    N1 --- NAS
    N2 --- NAS
    N3 --- NAS
```

## Design Notes
- Three physical nodes form the Proxmox VE cluster.
- Ceph OSDs are distributed across the three nodes.
- Ceph uses a three-monitor configuration.
- QNAP NAS is connected as additional NFS storage.
- This diagram does not assert that Proxmox HA is enabled or that every workload is automatically failover-capable.
