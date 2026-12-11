# CSIAddonsVolumeNVMeSubsystemDegraded

## Meaning

A Kubernetes PersistentVolume backed by an NVMe-oF (NVMe over Fabrics) subsystem
has at least one controller path that is not in the `live` state.

The subsystem is still accessible via remaining live controllers, but redundancy
is reduced.

## Impact

Workloads (including VMs) using the affected PersistentVolume are running with
degraded NVMe-oF path redundancy. If the remaining controllers also fail, the
workload will experience I/O errors.

## Diagnosis

```bash
NODE=<node label from alert>
SUBSYSTEM=<subsystem label from alert, e.g. nvme-subsys1>
PV=<persistentvolume label from alert>
```

1. Check the NVMe subsystem controller states:

   ```bash
   oc debug node/$NODE -- chroot /host nvme list-subsys -o json 2>/dev/null | \
     jq --arg s "$SUBSYSTEM" '.[].Subsystems[] | select(.Name == $s) | {NQN, Paths}'
   ```

2. Check for NVMe errors in kernel logs:

   ```bash
   oc debug node/$NODE -- chroot /host dmesg | grep -i nvme | tail -30
   ```

3. Identify the affected workload:

   ```bash
   oc get pv $PV -o jsonpath='{.spec.claimRef.namespace}/{.spec.claimRef.name}'
   ```

## Mitigation

**Network connectivity issue (NVMe/TCP or NVMe/RDMA):**

- Check network connectivity between the node and the storage target.
- Verify the NVMe-oF target portal is reachable from the node.

**Controller failure on the storage array:**

- Contact your storage administrator to check the health of the NVMe
  target controllers.

**Reconnection:**

- The NVMe-oF driver should automatically reconnect. If it does not:

  ```bash
  oc debug node/$NODE -- chroot /host nvme connect-all
  ```

The alert will clear once all controllers return to `live` state.

---

If you cannot resolve the issue, log in to the
[Red Hat Customer Portal](https://access.redhat.com) and open a support case,
attaching the artifacts gathered during the diagnosis procedure.
