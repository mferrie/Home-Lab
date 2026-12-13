# Incident Report: Immich PostgreSQL Recovery Failure

**Incident date:** December 12–13, 2026
**Affected service:** Immich
**Affected infrastructure:** k3s, CloudNativePG, Longhorn
**Severity:** High — application unavailable
**Status:** Resolved
**Data loss:** None observed

---

## 1. Executive Summary

The Immich application became unavailable after its CloudNativePG-managed PostgreSQL instance failed to start.

Investigation revealed that the PostgreSQL PersistentVolumeClaim (PVC) was missing, despite the underlying Longhorn PersistentVolume (PV) and its data remaining intact.

CloudNativePG identified the cluster as unrecoverable because it had previously created an instance but could no longer find its associated PVC. The operator consequently refused to create the primary instance, leaving the database unavailable and Immich unable to connect.

The original Longhorn volume was confirmed healthy, with both replicas operational. Recovery involved manually reconnecting the original PV to a newly created PVC and restoring CloudNativePG's internal PVC metadata.

After the metadata was corrected, CloudNativePG accepted the existing data directory, executed its instance bootstrap process, and successfully brought PostgreSQL online.

**The original database was recovered without initializing a replacement database or restoring from backup. No data loss was observed.**

## 2. Impact

- Immich was unavailable while its PostgreSQL database could not start.
- Database connectivity was lost.
- Immich's existing library and database contents were at risk of becoming inaccessible.
- The underlying Longhorn volume remained healthy throughout the investigated recovery process.
- No evidence of permanent data loss was found.

The incident affected the Immich deployment. No evidence established that other applications or shared infrastructure services were affected.

## 3. Infrastructure Overview

| Component | Configuration |
|---|---|
| Kubernetes | k3s |
| Database operator | CloudNativePG 1.30.0 |
| Database | PostgreSQL 16 |
| PostgreSQL image | TensorChord VectorChord |
| Storage backend | Longhorn 1.13.0 |
| Database PVC | `immich-database-1` |
| Database cluster | `immich-database` |
| Namespace | `immich` |
| Database storage | 10 GiB |
| Longhorn replicas | 2 |
| Longhorn storage | SSD-backed |

The PostgreSQL cluster consisted of a single instance. Its persistent storage was backed by a Longhorn volume with two replicas distributed across the homelab nodes.

## 4. Incident Timeline

### Initial failure

The PostgreSQL instance failed to become operational. Immich subsequently entered a crash/restart cycle because it could not reach its database.

CloudNativePG reported the cluster as:

`Cluster is unrecoverable and needs manual intervention`

The associated phase reason indicated that instances had previously existed but no PersistentVolumeClaims could be found.

### Storage investigation

The original Longhorn volume was identified:

`pvc-2103afbf-58c9-4fb0-b39f-9af25dd6a5e3`

Investigation confirmed:

- Volume state: Attached
- Volume robustness: Healthy
- Desired replicas: 2
- Both replicas: Running and healthy
- Volume actual size: Approximately 1.54 GiB
- Restore required: False

This established that the underlying storage had not disappeared along with the Kubernetes PVC.

A manual Longhorn snapshot was also created as a recovery checkpoint.

### PersistentVolumeClaim reconstruction

The original PV had entered the `Released` state, retaining a stale claim reference to the previous PVC.

The stale claim reference was removed, allowing the original PV to be rebound.

A replacement PVC named `immich-database-1` was created with the original PV explicitly specified as its `volumeName`.

The PVC successfully bound to the original Longhorn volume.

### CloudNativePG metadata recovery

Although the PVC was successfully rebound, CloudNativePG continued to reject the database instance.

The operator logs repeatedly reported:

`refusing to create the primary instance because the cluster already initialized`

This indicated that restoring the Kubernetes storage binding alone was insufficient.

The PVC was missing CloudNativePG's internal bookkeeping metadata. Recovery involved restoring the appropriate owner reference and the following annotations:

- `cnpg.io/nodeSerial: "1"`
- `cnpg.io/operatorVersion: "1.30.0"`
- `cnpg.io/pvcStatus: "ready"`

These values allowed the operator to recognize the PVC as belonging to its existing database instance rather than treating it as an unrecognized or uninitialized volume.

### Successful recovery

Following the metadata correction, CloudNativePG accepted the restored PVC and proceeded with its instance bootstrap process.

PostgreSQL successfully started using the existing persistent data directory.

The database became operational, and Immich returned to service.

## 5. Root Cause Analysis

### Confirmed technical failure

The immediate failure was a mismatch between Kubernetes persistent-storage state and CloudNativePG's expected cluster metadata.

The original PV and its underlying Longhorn volume remained available, but the corresponding PVC was absent.

CloudNativePG maintained enough cluster state to know that the database had already been initialized. However, it could not associate the existing database instance with a valid PVC.

This resulted in an unrecoverable cluster state and prevented automatic primary-instance creation.

### Root cause

**Loss of the Kubernetes PVC and its associated CloudNativePG metadata, while the underlying persistent volume and PostgreSQL data remained intact.**

The precise event that originally caused the PVC to disappear was not established during this investigation.

### Contributing factors

1. **Separation of storage and orchestration state:** Longhorn retained the database data even though the Kubernetes PVC was missing.
2. **Operator recovery limitations:** CloudNativePG did not automatically reconstruct the missing PVC association.
3. **Incomplete PVC reconstruction:** Recreating a PVC with the correct name, labels, and PV binding was not sufficient to satisfy CloudNativePG's recovery requirements.
4. **Single-instance database topology:** The cluster had no additional PostgreSQL instance available to provide database service during recovery.

## 6. Resolution

The following recovery procedure restored service:

1. Identified the original Longhorn PV and verified that its volume and replicas were healthy.
2. Removed the stale PV claim reference.
3. Recreated the original PVC using the existing PV.
4. Restored CloudNativePG ownership and internal PVC metadata.
5. Allowed CloudNativePG to reconcile the instance and execute its bootstrap process.
6. Confirmed that PostgreSQL started against the existing data directory.
7. Confirmed that Immich returned to service.

No new database initialization or replacement volume was required.

No database backup restoration was performed.

## 7. Lessons Learned

### Persistent storage is not the same as application recoverability

The incident demonstrated that retaining the underlying data is only part of a successful recovery strategy.

The storage backend can remain completely healthy while the orchestration layer becomes unable to use it.

In this case, Longhorn successfully preserved the database volume, but CloudNativePG could not recover the database until its Kubernetes metadata was reconstructed.

### Operator metadata matters

CloudNativePG relies on Kubernetes resources and metadata to manage database instances.

A PVC's name and storage binding are not necessarily sufficient to reconstruct an existing database instance. Internal annotations and ownership relationships can be necessary for recovery.

### Backup availability needs independent verification

Continuous WAL archiving was enabled, but no CloudNativePG Backup or ScheduledBackup resources were present during the investigation.

WAL archiving alone does not establish that a complete base backup is available.

A separate, verified backup and restore procedure is necessary to protect against actual loss or corruption of the underlying volume.

## 8. Preventive Actions

| Priority | Action | Purpose |
|---|---|---|
| High | Establish scheduled PostgreSQL base backups | Provide an independent recovery path |
| High | Verify backup restoration periodically | Ensure backups are actually usable |
| High | Monitor CloudNativePG cluster health | Detect unrecoverable states early |
| Medium | Alert on missing or unexpectedly deleted PVCs | Detect storage/orchestration inconsistencies |
| Medium | Document manual PVC recovery procedures | Reduce recovery time during future incidents |
| Medium | Preserve Longhorn snapshots before database recovery operations | Provide an additional recovery checkpoint |
| Low | Review PVC and cluster deletion safeguards | Reduce the chance of accidental resource removal |

## 9. Final Outcome

**Resolved — Data recovered**

The Immich PostgreSQL database was successfully recovered using its original Longhorn persistent volume.

The incident was resolved without a database restore, replacement storage, or data reinitialization.

The primary failure was not physical storage loss. It was a failure of the database operator's ability to associate surviving persistent data with the expected Kubernetes resources.

**Final assessment:** The storage layer performed as intended. The recovery challenge was reconstructing the orchestration metadata required to make the surviving data usable again.

---

*Report prepared from the observed Kubernetes, CloudNativePG, and Longhorn state during the incident. Exact incident start and end times, the original PVC deletion event, and a complete post-recovery integrity verification were not independently established in the available investigation record.*
