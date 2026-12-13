# Incident Report: Immich Machine-Learning Cache Volume Attachment Failure

**Date:** December 10, 2026
**Status:** Resolved
**Severity:** Service degradation / component unavailable
**Affected service:** Immich Machine Learning
**Affected infrastructure:** k3s, Longhorn 1.13.0, NFS share manager
**Affected storage:** `immich-machine-learning` PVC (`longhorn-ssd-rwx`)

## 1. Executive Summary

The Immich machine-learning pod was unable to mount its cache volume because Longhorn's NFS share manager was being scheduled onto `pi-3`, a node intentionally excluded from Longhorn storage scheduling.

The underlying issue was a mismatch between Longhorn's storage placement rules and the Kubernetes scheduling rules used by the share manager. The original StorageClass constrained replica placement to SSD-tagged Longhorn disks but did not constrain where the RWX share manager could run.

A dedicated RWX StorageClass was created with an explicit share-manager node selector. After correcting the selector syntax, the share manager successfully scheduled onto `pi-4`, the volume attached and initialized, and Immich's machine-learning pod reached `Ready`.

**Final result:** The PVC is mounted at `/cache`, the Longhorn volume is healthy, and the Immich machine-learning pod is running without restarts.

## 2. Impact

- Immich's machine-learning component could not start normally because its cache volume was unavailable.
- The affected PVC was unable to establish a functioning RWX NFS export.
- The rest of the cluster and unrelated Immich components were not identified as affected by this incident.
- The replacement cache volume was newly provisioned and formatted. Existing cache contents were not recovered; the cache was recreated.

## 3. Infrastructure Context

The cluster consists of three nodes:

| Node | Architecture | Storage role |
|---|---|---|
| `dell-debian` | x86_64 | Longhorn SSD storage |
| `pi-3` | ARM64 | Edge/ingress; excluded from Longhorn storage scheduling |
| `pi-4` | ARM64 | Longhorn SSD storage |

The affected volume used Longhorn's RWX functionality. Unlike an ordinary RWO volume, an RWX volume requires a share manager to expose the underlying block volume through NFS.

Two separate placement decisions are involved:

1. **Replica placement:** Where Longhorn stores the volume's replicas.
2. **Share-manager placement:** Where Kubernetes schedules the NFS share-manager pod.

The existing StorageClass constrained the first decision but not the second.

## 4. Root Cause

The original StorageClass used the following parameters:

```yaml
parameters:
  dataLocality: disabled
  nodeSelector: ssd
  numberOfReplicas: "2"
```

The `nodeSelector: ssd` parameter is a Longhorn disk-tag selector. It controls which Longhorn disks are eligible for volume replicas.

It does not constrain the Kubernetes node on which the RWX share-manager pod runs.

Consequently, the share manager could be scheduled onto `pi-3`, despite that node being intentionally excluded from Longhorn storage scheduling and having no eligible Longhorn disk.

The key distinction was that disabling Longhorn storage scheduling on a node does not, by itself, prevent Kubernetes from scheduling the share-manager workload there.

## 5. Investigation and Troubleshooting

The investigation established that the problem was not simply an unhealthy replica or an unavailable storage disk.

The affected volume was detached, its engine and replicas were stopped, and the share-manager was unable to establish a working NFS export.

The investigation then focused on the relationship between:

- Longhorn node and disk scheduling.
- Kubernetes pod scheduling.
- RWX share-manager placement.
- The StorageClass parameters governing each.

This identified the missing share-manager placement constraint.

## 6. Remediation

### 6.1 Created a dedicated RWX StorageClass

A new StorageClass, `longhorn-ssd-rwx`, was created rather than modifying the existing StorageClass.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: longhorn-ssd-rwx
provisioner: driver.longhorn.io
allowVolumeExpansion: true
parameters:
  dataLocality: disabled
  nodeSelector: ssd
  numberOfReplicas: "2"
  shareManagerNodeSelector: "diskType:ssd"
reclaimPolicy: Delete
volumeBindingMode: Immediate
```

This configuration explicitly separates the two placement requirements:

- `nodeSelector: ssd` restricts Longhorn replica placement to SSD-tagged disks.
- `shareManagerNodeSelector: "diskType:ssd"` restricts share-manager placement to Kubernetes nodes labeled `diskType=ssd`.

### 6.2 Corrected selector syntax

An initial configuration attempt used Kubernetes-style selector syntax:

```yaml
shareManagerNodeSelector: "diskType=ssd"
```

This was incorrect for Longhorn's `shareManagerNodeSelector` parameter.

The accepted syntax is colon-delimited:

```yaml
shareManagerNodeSelector: "diskType:ssd"
```

After correcting the syntax, the share manager was successfully scheduled onto `pi-4`.

### 6.3 Recreated the PVC

Because a PVC's `storageClassName` is immutable, the existing claim could not simply be switched to the new StorageClass.

The claim was recreated using `longhorn-ssd-rwx`.

The resulting Longhorn volume was:

```text
pvc-9bef2056-29f8-4147-9f9a-cce9a441655b
```

The volume was provisioned with two replicas, one on `pi-4` and one on `dell-debian`.

### 6.4 Verified NFS initialization

The share manager initially reported that the volume was not attached and that it was waiting to start the NFS server.

After attachment, its logs showed:

- Successful filesystem initialization and ext4 formatting.
- Filesystem resizing.
- NFS server startup.
- Successful NFS-Ganesha initialization.
- Export creation.
- A successful NFSv4.1 client session from `pi-4`.

Some DBus and configuration warnings appeared in the logs, but they did not prevent NFS-Ganesha from starting or serving the export.

## 7. Validation and Recovery

The final validation confirmed that the storage and application layers were both operational.

### Longhorn volume

```text
State:       attached
Robustness:  healthy
Engine:      running
Share:       running
Endpoint:    nfs://10.43.92.131/pvc-9bef2056-29f8-4147-9f9a-cce9a441655b
```

Both replicas were running:

- `pi-4`
- `dell-debian`

### Immich machine-learning pod

Pod: `immich-machine-learning-6546d57889-d4phj`

| Check | Result |
|---|---|
| Node assignment | `pi-4` |
| Pod status | Running |
| Container readiness | Ready |
| Restart count | 0 |
| PVC mount | `/cache` |
| Volume attachment event | Successful |
| Pod scheduling | Successful |

A startup probe initially timed out while checking the machine-learning service at `/ping`. The pod subsequently became ready without restarting. This was treated as transient startup latency rather than an ongoing failure.

## 8. Lessons Learned

**Longhorn storage scheduling and Kubernetes workload scheduling are separate concerns.**

A node being disabled for Longhorn storage does not automatically make it ineligible for every Kubernetes workload associated with Longhorn.

For RWX volumes, share-manager placement must be considered independently of replica placement.

The incident also exposed an important configuration detail: Longhorn's `shareManagerNodeSelector` uses a colon-delimited selector format rather than the familiar Kubernetes `key=value` syntax.

Finally, using a dedicated StorageClass for RWX workloads makes the distinction explicit and avoids unintentionally changing the behavior of existing RWO workloads.

## 9. Follow-up Actions

- [x] Create a dedicated RWX StorageClass.
- [x] Apply the correct share-manager node selector.
- [x] Recreate the affected PVC using the new StorageClass.
- [x] Confirm the share manager schedules onto an eligible SSD node.
- [x] Confirm the Longhorn volume is attached and healthy.
- [x] Confirm the NFS export is operational.
- [x] Confirm the Immich machine-learning pod mounts `/cache` and reaches Ready.
- [ ] Review other RWX StorageClasses and PVCs for the same share-manager placement issue.
- [ ] Document the distinction between Longhorn disk selectors and share-manager node selectors in cluster configuration notes.

## 10. Final Assessment

**Incident resolved.**

The failure was caused by incomplete RWX workload placement configuration, not by a failed SSD, insufficient replica count, or a persistent NFS server defect.

The corrective action was to explicitly constrain the share manager to eligible Kubernetes nodes using `shareManagerNodeSelector`.

The resulting volume is healthy, both replicas are running, the NFS export is available, and Immich's machine-learning service is operational.
