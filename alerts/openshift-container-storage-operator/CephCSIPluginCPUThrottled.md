# CephCSIPluginCPUThrottled

## Meaning

A Ceph CSI plugin container (`csi-rbdplugin`, `csi-cephfsplugin` or
`csi-nfsplugin`) has been CPU throttled in more than 25% of its CFS periods
for more than 15 minutes. The container is running into its CPU limit.

The alert labels identify the `pod`, `container` and `node`.

## Impact

The node plugin stages, publishes and unstages every Ceph volume used on its
node, and the `rbd`, `mount` and filesystem check processes it starts run
inside the same container and count against the same CPU limit. When it is
throttled, these operations slow down until they exceed the kubelet timeout.
The kubelet then retries operations that are still running, which adds more
load.

Pods and virtual machines using Ceph volumes on the affected node can be slow
to start or stop, or fail with `FailedMount` / `FailedAttachVolume` events.
This happens mostly on large nodes running many volumes at once, for example
during VM boot storms. Volumes that are already mounted keep working.

If a controller plugin (`ctrlplugin`) pod is throttled, volume provisioning,
snapshots, clones and resizes are slow.

## Diagnosis

Check the throttling ratio and CPU usage of the container from the alert
labels:

```promql
sum by (pod, container, node) (rate(container_cpu_cfs_throttled_periods_total{pod="<pod>", container="<container>"}[5m]))
/
sum by (pod, container, node) (rate(container_cpu_cfs_periods_total{pod="<pod>", container="<container>"}[5m]))

sum by (pod, container) (rate(container_cpu_usage_seconds_total{pod="<pod>", container="<container>"}[5m]))
```

Check the current limits of the container:

```bash
oc -n openshift-storage get pod <pod> \
    -o jsonpath='{range .spec.containers[*]}{.name}{"\t"}{.resources}{"\n"}{end}'
```

Look for symptoms on the affected node. Events like the following point to
slow node plugin operations:

```bash
oc get events -A --field-selector reason=FailedMount | grep -E \
    'DeadlineExceeded|operation with the given Volume ID .* already exists'
```

Check whether the node plugin was restarted:

```bash
oc -n openshift-storage get pod <pod> \
    -o jsonpath='{range .status.containerStatuses[*]}{.name}{"\t"}{.restartCount}{"\n"}{end}'
```

## Mitigation

Raise the CPU limit of the plugin container on the `Driver` resource for the
affected driver. Settings on the `Driver` resource take precedence over the
defaults from the `OperatorConfig`. List the drivers with:

```bash
oc -n openshift-storage get drivers.csi.ceph.io
```

For example, for the RBD node plugin:

```bash
oc -n openshift-storage patch drivers.csi.ceph.io openshift-storage.rbd.csi.ceph.com \
    --type merge \
    --patch '{"spec": {"nodePlugin": {"resources": {"plugin": {
      "limits": {"cpu": "4", "memory": "12Gi"},
      "requests": {"cpu": "100m", "memory": "250Mi"}}}}}}'
```

For a controller plugin, set `spec.controllerPlugin.resources.plugin`
instead.

The default plugin container limits are 1 CPU and 1.5Gi of memory. As a
starting point, allow about one CPU for every 32 node CPUs, up to 4, then check
the result with the queries from the diagnosis section. Raising only the limit
does not change scheduling or the capacity reserved on the node.

Do not lower the memory limit. It also covers kernel memory for every mapped
RBD image, about 15KB per node CPU per image, so large nodes with many volumes
need more than the default (the example above fits about 2,500 images on a
256 CPU node).

The change rolls out the node plugin DaemonSet one pod at a time. While a pod
restarts, new volume operations on that node wait. Existing mounts are not
affected.

See also "Configuring CSI pods managed by ceph-csi-operator" in the OpenShift
Data Foundation troubleshooting guide.
