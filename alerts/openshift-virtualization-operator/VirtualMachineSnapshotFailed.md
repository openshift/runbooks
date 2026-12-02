# VirtualMachineSnapshotFailed

## Meaning

This alert fires when a `VirtualMachineSnapshot` stays unready for at least
15 minutes while in either the `Failed` or `InProgress` phase.

The `kubevirt_vmsnapshot_info` metric reports one series per
`VirtualMachineSnapshot`. The `name` label is the snapshot name and the `vm`
label is the name of its source virtual machine (VM). The alert matches
`ready_to_use="false"` with `phase="failed"` or `phase="inprogress"`. Moving
from `InProgress` to `Failed` does not reset the timer. A `Succeeded`
snapshot can still be waiting for CSI readiness and does not trigger the alert.

By default, a snapshot that does not complete within 5 minutes
(`spec.failureDeadline`) is marked as failed with the condition reason
`snapshot deadline exceeded`. A failed snapshot object remains in the cluster
until it is deleted. If `spec.failureDeadline` is set to 0, the deadline is
disabled and a stuck snapshot stays in progress indefinitely.

## Impact

The snapshot cannot be used to restore the VM or to export its disks.

While the snapshot is in progress, the source VM is protected from deletion.
A running VM can continue to run. During online snapshot capture, the
controller can temporarily freeze guest filesystems, which can pause guest
writes. It skips the freeze if the VM is paused or no guest agent is
connected. If the controller froze the filesystems, it attempts to unfreeze
them when the snapshot finishes or fails.

Because a failed snapshot object is never removed automatically, the alert
keeps firing until the failed snapshot is deleted.

## Diagnosis

Set environment variables from the alert labels:

```bash
$ export NAMESPACE="<namespace label>"
$ export SNAPSHOT_NAME="<name label>"
$ export VM_NAME="<vm label>"
```

1. Get the snapshot status and error:

   ```bash
   $ oc get vmsnapshot $SNAPSHOT_NAME -n $NAMESPACE -o yaml
   ```

   Check `status.error.message`, `status.conditions` and `status.phase`. For
   example, the condition reason `snapshot deadline exceeded` means the
   snapshot did not complete within `spec.failureDeadline`.

2. Check whether the VM's volumes can be snapshotted:

   ```bash
   $ oc get vm $VM_NAME -n $NAMESPACE -o yaml
   ```

   `status.volumeSnapshotStatuses` lists each volume with `enabled: false`
   and the reason:

   - `Snapshot is not supported for this volumeSource type`: the volume is
     not backed by a persistent volume claim (PVC), a DataVolume or a memory
     dump volume.
   - `No VolumeSnapshotClass`: the storage class of the volume has no
     matching VolumeSnapshotClass.

   If present, `status.snapshotVolumes.excludedVolumes` on the
   `VirtualMachineSnapshot` lists the volumes omitted from this attempt.

3. Check the volume snapshots that the Container Storage Interface (CSI)
   driver created for the VM:

   ```bash
   $ oc get volumesnapshots -n $NAMESPACE \
     -l snapshot.kubevirt.io/source-vm-name=$VM_NAME
   ```

   The label also matches other attempts for the same VM. Use the owner
   reference to match each volume snapshot to the
   `status.virtualMachineSnapshotContentName` of the VM snapshot.
   Describe any matching volume snapshot that is not ready to use and check
   `status.error` for CSI errors.

   The snapshot content and its owned volume snapshots may already have been
   cleaned up by the time the alert fires. If they are missing, check the
   `VirtualMachineSnapshot` status from step 1, any remaining namespace
   events, and the controller logs in step 4.

   ```bash
   $ oc get events -n "$NAMESPACE" --sort-by=.lastTimestamp
   ```

   Look for events involving the VM snapshot, its snapshot content, or the
   related CSI volume snapshots. Events may have expired.

4. Check the logs of the snapshot controller, which runs in the
   `virt-controller` deployment:

   ```bash
   $ export KV_NAMESPACE="$(oc get kubevirt -A \
       -o custom-columns="":.metadata.namespace)"
   $ oc logs -n $KV_NAMESPACE -l kubevirt.io=virt-controller \
     | grep $SNAPSHOT_NAME
   ```

5. Show the phase and readiness of the snapshot:

**Note:** You can run the query in the web console by navigating to
**Observe** -> **Metrics**.

   ```promql
   kubevirt_vmsnapshot_info{namespace="<namespace>", name="<name>"}
   ```

## Mitigation

1. Address the cause of the failure:

   - If the condition reason is `snapshot deadline exceeded`, check the
     storage backend and CSI diagnostics. If the backend is healthy but
     needs more time, set a longer `spec.failureDeadline` when creating the
     replacement snapshot. `Failed` is terminal; editing the deadline on
     the failed object does not retry it.
   - If a volume's storage class has no matching VolumeSnapshotClass, ask
     the cluster administrator to configure one. OpenShift Virtualization
selects the
     VolumeSnapshotClass from the CDI StorageProfile, or by matching the
     storage class provisioner, preferring the class annotated with
     `snapshot.storage.kubernetes.io/is-default-class: "true"`.
   - An excluded volume, such as cloud-init, does not by itself indicate
     a snapshot failure. Review the excluded volumes and the VM's
     `status.volumeSnapshotStatuses` to determine whether any omitted data
     needs separate protection. Do not remove a volume just because it
     cannot be snapshotted.

2. Before deleting the snapshot, collect the diagnosis details and recheck
   its phase. Delete a `Failed` attempt when you are ready to replace it.
   If it is still `InProgress`, do not delete it based on the alert alone.
   Compare snapshot and CSI status over time and check the namespace events
   and controller logs for a persistent blocker. If the deadline is disabled
   and you confirm the attempt is not progressing and cannot complete,
   delete it to cancel the attempt.

   By default (`spec.deletionPolicy: Delete`), deletion removes the snapshot
   content and its owned CSI volume snapshots. Unready snapshot content can
   be removed even with `spec.deletionPolicy: Retain`.

   ```bash
   $ oc delete vmsnapshot "$SNAPSHOT_NAME" -n "$NAMESPACE"
   ```

3. Wait for deletion to finish and confirm the source VM's
   `status.snapshotInProgress` no longer references the deleted snapshot.
   The controller releases the source lock after any required cleanup.
   After correcting the cause, create a replacement and wait until its
   `status.readyToUse` is `true`.

Create and delete snapshots by following
[Backup and restore by using VM
snapshots](https://docs.redhat.com/en/documentation/openshift_container_platform/latest/html/virtualization/backup-and-restore#virt-backup-restore-snapshots).

The alert resolves when the snapshot becomes ready to use, leaves the
`Failed` and `InProgress` phases, or is deleted.

If you cannot resolve the issue, log in to the
[Red Hat Customer Portal](https://access.redhat.com) and open a support case,
attaching the artifacts gathered during the diagnosis procedure.