# Incident Report: Joplin Server PostgreSQL Recovery

**Incident date:** December 23, 2026  
**Service:** Joplin Server  
**Environment:** Bare-metal Kubernetes (k3s), Longhorn storage  
**Severity:** Major service disruption; database startup failure  
**Status:** Recovered; post-recovery validation and backup improvements remain

---

## 1. Executive Summary

On December 23, 2026, the PostgreSQL database backing Joplin Server failed to start following a manually initiated reboot of the primary homelab host.

PostgreSQL reported an invalid resource manager ID in its checkpoint record and could not locate a valid checkpoint. As a result, the database entered a crash-recovery failure loop, preventing Joplin Server from accessing its database.

The original database volume was preserved. Rather than attempting destructive repairs against the original, a recovery workflow was developed using Longhorn snapshots and independent clones.

A disposable clone was successfully repaired using `pg_resetwal`. PostgreSQL then started, allowing a logical database dump to be created. That dump was restored into a newly provisioned PostgreSQL database.

The restored database passed structural and content-integrity checks. Joplin Server successfully connected to it, completed its migration checks, and the web interface confirmed that the user's notes were present.

The permanent Kubernetes Deployment was subsequently updated through the GitOps repository to use the restored PVC.

**Outcome: Service recovered. User-created notes preserved. Original database volume retained for forensic purposes.**

## 2. Impact

- Joplin Server was temporarily unavailable.
- PostgreSQL could not complete startup and database recovery.
- Normal access to notes through Joplin Server was interrupted.
- No confirmed loss of user-created notes.
- No evidence of permanent loss of the recovered database contents.

The database contained:

- 8 note records.
- 1 folder record.
- 4 resource records.
- 1 user account.
- 20 total item records, including internal records.

Of the eight notes, five were active user-created notes and three were deleted Joplin sample/tutorial notes.

All five active notes were recovered with readable content.

## 3. Initial Symptoms

PostgreSQL 16.16 reported:

```text
database system was interrupted
invalid resource manager ID in checkpoint record
PANIC: could not locate a valid checkpoint record
startup process terminated by signal 6: Aborted
```

The database directory was recognized as an existing PostgreSQL cluster, so initialization was skipped.

This was not an ordinary missing-database or configuration problem. PostgreSQL could read the cluster metadata but could not find a valid checkpoint record at the location indicated by its control data.

## 4. Investigation and Findings

### 4.1 Host reboot and storage investigation

System logs established that a manual reboot was initiated at approximately 12:00:15 CST.

During shutdown:

- Longhorn instance managers and storage targets were stopped.
- Multiple iSCSI connections were terminated.
- Some container shutdown operations exceeded their timeouts and were forcibly terminated.
- Kernel logs recorded I/O errors and EXT4 journal errors on multiple devices.

These findings establish that the reboot involved an abrupt storage teardown.

They do not conclusively establish the exact mechanism that caused PostgreSQL's checkpoint metadata to become inconsistent.

### 4.2 PostgreSQL control data and WAL examination

A Longhorn recovery clone was mounted read-only.

Inspection showed:

- PostgreSQL system identifier was readable.
- The cluster was marked as being in production.
- The latest checkpoint location in `pg_control` was `4/7D51C0C0`.
- The WAL contained a valid checkpoint record beginning at `4/7D51C048`.
- The WAL records following the checkpoint were readable using `pg_waldump`.

The discrepancy between the checkpoint location recorded in `pg_control` and the actual checkpoint record was consistent with the startup failure.

This provided a concrete basis for attempting recovery on a disposable clone.

### 4.3 Preservation strategy

The original database volume was never subjected to `pg_resetwal`.

Instead:

1. The original Longhorn volume was preserved.
2. A recovery clone was created from a Longhorn snapshot.
3. A separate repair clone was created.
4. A further forensic clone was retained for independent inspection.

This allowed recovery operations without sacrificing the original database state.

## 5. Recovery Procedure

### 5.1 WAL reset on disposable clone

A dry run of `pg_resetwal` was performed first.

After reviewing the proposed reset and explicitly accepting the risks, the reset was executed against the repair clone only.

PostgreSQL subsequently started successfully.

The original database and read-only recovery clone remained untouched.

### 5.2 Logical database dump

A PostgreSQL custom-format logical dump was created:

```bash
pg_dump -U joplin -Fc -d joplin
```

The resulting archive was approximately 69 MB.

The archive was checked using `pg_restore --list` and a full archive-read test.

Both succeeded.

### 5.3 Restoration into a clean database

A new Longhorn-backed PVC was provisioned:

`db-data-restored`

A clean PostgreSQL 16 instance was initialized using the existing Joplin database credentials.

The logical dump was restored using `pg_restore` with `--exit-on-error`.

The restoration completed successfully.

## 6. Data Integrity Validation

The restored database underwent several read-only validation checks.

| Validation | Result |
|---|---|
| PostgreSQL startup | Passed |
| Logical archive readability | Passed |
| Clean database restoration | Passed |
| Public database tables | 27 |
| User accounts | 1 |
| Item records | 20 |
| Note records | 8 |
| Resource records | 4 |
| Resource relationships | 4/4 valid |
| User-item ownership relationships | 20/20 valid |
| Item content lengths | 20/20 matched |
| Note JSON parsing | 8/8 successful |

### Note contents

The five active notes were identified:

- 5. Joplin Privacy Policy
- "Baraban" by Artem Pivovarov
- 4. Tips
- Visual Novel Notes
- Independent Living notes

Three additional records were marked deleted and corresponded to Joplin's sample/tutorial notes.

All five active note bodies were present and readable.

### Resource relationships

All four resource relationships were verified.

The investigation also established that:

- `item_resources.item_id` references the server-side `items.id`.
- `item_resources.resource_id` references the Joplin-side `items.jop_id`.

An initial integrity query used the wrong identifier relationship. After correcting the query, all four relationships resolved successfully.

### Existing anomalies

Three notes referenced parent-folder IDs that did not resolve to an existing folder.

These missing folder records were also absent from the pre-repair forensic clone.

Therefore, they were not introduced by `pg_resetwal` or the logical dump/restore procedure.

Their original cause remains undetermined.

## 7. Application-Level Validation

The restored PostgreSQL database was connected to Joplin Server through the existing Kubernetes service.

The application initially logged connection-refused errors during the service transition.

Subsequently:

- Database connectivity succeeded.
- Automatic migration checks completed.
- The latest migration was reported as completed.
- Scheduled background tasks executed successfully.
- The Joplin web interface loaded.
- User login and note visibility were confirmed.

This established that the recovered database was usable by the actual application, not merely readable through PostgreSQL.

## 8. Permanent Deployment Restoration

The GitOps repository was updated to point the database Deployment at the restored PVC.

Previous configuration:

```yaml
persistentVolumeClaim:
  claimName: db-data
```

Updated configuration:

```yaml
persistentVolumeClaim:
  claimName: db-data-restored
```

The change was committed to the Home-Lab repository.

Argo CD subsequently reconciled the Deployment.

The permanent database pod started successfully using the restored PVC.

The original `db-data` PVC remained Bound and preserved.

## 9. Root Cause Assessment

**Confirmed facts:**

- A manual host reboot occurred.
- Longhorn storage targets and iSCSI sessions were shut down during the reboot.
- Forced container termination and storage I/O errors occurred during shutdown.
- PostgreSQL subsequently failed because it could not locate a valid checkpoint record.
- The database control data and WAL contained inconsistent checkpoint-location information.

**Unconfirmed:**

The precise mechanism by which the checkpoint metadata became inconsistent has not been established.

It would be premature to attribute the failure solely to PostgreSQL, Longhorn, iSCSI, or the manual reboot itself.

The incident demonstrates that the existing shutdown and storage recovery behavior was insufficiently resilient to this particular failure sequence.

## 10. Corrective Actions and Recommendations

### Completed

- [x] Preserved the original PostgreSQL volume.
- [x] Created independent Longhorn recovery clones.
- [x] Inspected PostgreSQL control data and WAL.
- [x] Repaired a disposable clone using `pg_resetwal`.
- [x] Created and validated a logical database dump.
- [x] Restored the database into a clean PostgreSQL instance.
- [x] Verified user-created notes and resource relationships.
- [x] Verified Joplin Server application-level access.
- [x] Updated the GitOps deployment to use the restored PVC.
- [x] Retained the original database volume.

### Outstanding

- [x] Stop the temporary `db-restored` pod after confirming the permanent database pod is serving requests.
- [x] Verify synchronization from a Joplin client.
- [ ] Establish a regular PostgreSQL logical backup schedule.
- [ ] Store database backups outside the Kubernetes cluster.
- [ ] Verify backup restoration periodically.
- [ ] Investigate the three unresolved parent-folder references.
- [ ] Review Longhorn and Kubernetes shutdown behavior.
- [ ] Establish an explicit database shutdown and host reboot procedure.

## 11. Lessons Learned

### Storage health is not database health

Longhorn can report a volume as healthy while PostgreSQL's internal control data or WAL is inconsistent.

Storage-level health checks cannot replace database-level validation.

### Preserve before repairing

Keeping the original volume untouched made it possible to investigate the incident and create multiple independent recovery attempts.

Running `pg_resetwal` directly against the original database would have unnecessarily increased the risk of permanent data loss.

### Logical backups are essential

A working PostgreSQL volume is not necessarily a recoverable PostgreSQL database.

A regular logical dump provides an independent recovery path that does not depend on the original volume's physical consistency.

### GitOps made permanent recovery straightforward

Once the restored database was validated, the permanent deployment change was limited to replacing the PVC reference in the source manifest.

The recovered configuration was committed to version control and reconciled through the existing GitOps workflow.

---

## 12. Final Status

**Incident status: Recovered.**

Joplin Server is operational using a clean PostgreSQL instance restored from the recovered database.

All five active user-created notes were confirmed present.

The original PostgreSQL volume remains preserved, and the recovery process produced a validated logical backup.

The incident exposed weaknesses in the existing database backup and shutdown recovery strategy. Addressing those weaknesses is the next reliability improvement for the homelab.

**Final assessment:** Data recovery successful. Application service restored. Long-term backup and shutdown improvements remain outstanding.
