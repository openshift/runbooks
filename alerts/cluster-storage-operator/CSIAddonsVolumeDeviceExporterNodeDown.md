# CSIAddonsVolumeDeviceExporterNodeDown

## Meaning

A single `csi-volume-device-exporter` pod has not been scraped by Prometheus for
at least 10 minutes. Unlike `CSIAddonsVolumeDeviceExporterDown` (which fires
when *all* targets are missing), this alert fires for individual targets while
others remain healthy.

## Impact

Storage path health for CSI volumes **on the affected node** cannot be reported.
Workloads on that node will have no multipath/NVMe degradation alerts.

## Diagnosis

1. The `instance` alert label is the pod IP and port (`<pod-ip>:8443`). Find
   the pod and node:

   ```bash
   oc get pods -n <namespace> -l app=csi-volume-device-exporter -o wide | grep <pod-ip>
   ```

2. Check the pod status, logs and events:

   ```bash
   oc logs -n <namespace> <pod-name> --all-containers
   oc describe pod -n <namespace> <pod-name>
   ```

3. Check why Prometheus fails to scrape the target (`health`, `lastError`):

   ```bash
   oc -n openshift-monitoring exec -c prometheus prometheus-k8s-0 -- \
     curl -s 'http://localhost:9090/api/v1/targets?state=active&scrapePool=serviceMonitor/openshift-cluster-storage-operator/csi-volume-device-exporter/0' \
     | jq '.data.activeTargets[] | {instance: .labels.instance, health, lastError}'
   ```

4. If the pod is `Running` but the scrape times out, the network path is
   likely blocked. The pod must carry the
   `openshift.storage.network-policy.operator-metrics=allow` label to be scraped
   through the namespace's default-deny NetworkPolicy:

   ```bash
   oc get pod -n <namespace> <pod-name> --show-labels
   oc get networkpolicy -n <namespace>
   ```

5. Check the node is `Ready`:

   ```bash
   oc get node <node>
   ```

## Mitigation

- If the pod is missing the `...operator-metrics=allow` label, delete it so
  the DaemonSet recreates it with the correct labels:

  ```bash
  oc delete pod -n <namespace> <pod-name>
  ```

- If the pod is crashlooping, fix the startup error shown in the logs
  (permission denied on host paths, SELinux denials, missing `NODE_NAME`).

- If the node is `NotReady`, fix the node first. The pod recovers with it.

A pod that is missing entirely has no scrape target, so it does not trigger
this alert. The DaemonSet tolerates all taints, so do not uncordon a node to
get the pod scheduled.

The alert clears automatically once Prometheus scrapes the target successfully.

---

If you cannot resolve the issue, log in to the
[Red Hat Customer Portal](https://access.redhat.com) and open a support case,
attaching the artifacts gathered during the diagnosis procedure.
