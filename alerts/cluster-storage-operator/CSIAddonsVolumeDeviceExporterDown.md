# CSIAddonsVolumeDeviceExporterDown

## Meaning

No `csi-volume-device-exporter` targets have been scraped by Prometheus for at
least 5 minutes. The exporter DaemonSet has either been removed from the cluster
or all of its pods are failing to start or stay running.

## Impact

Storage path health for CSI volumes cannot be reported. The
`CSIAddonsVolumeMultipathDegraded` alert will not fire even if multipath
paths are faulty, creating a blind spot in storage observability.

## Diagnosis

1. Check the DaemonSet status:

   ```bash
   oc get daemonset csi-volume-device-exporter -n <namespace>
   ```

   Look for pods that are not in the `Running` state.

2. Identify failing pods and inspect their logs:

   ```bash
   oc get pods -n <namespace> -l app=csi-volume-device-exporter
   oc logs -n <namespace> <pod-name> --previous
   ```

3. Check pod events for scheduling or mount failures:

   ```bash
   oc describe pod -n <namespace> <pod-name>
   ```

4. Verify the DaemonSet is present and not accidentally deleted:

   ```bash
   oc get daemonset -n <namespace>
   ```

5. Confirm the ServiceMonitor exists and check scrape target health:

   ```bash
   oc get servicemonitor -n <namespace> csi-volume-device-exporter
   oc -n openshift-monitoring exec -c prometheus prometheus-k8s-0 -- \
     curl -s 'http://localhost:9090/api/v1/targets?state=active&scrapePool=serviceMonitor/openshift-cluster-storage-operator/csi-volume-device-exporter/0' \
     | jq '.data.activeTargets[] | {instance: .labels.instance, health, lastError}'
   ```

   No output means Prometheus has no target (check the Service and
   ServiceMonitor). `health: down` with a `lastError` shows why the scrape
   fails.

## Mitigation

- If pods are crashlooping, review the logs from step 2 above for startup
  errors (missing `NODE_NAME`, inaccessible host paths, permission errors).

- If pods are in `Pending` state, a node may lack resources or be `NotReady`.
  The DaemonSet tolerates all taints, so taints are not the cause. Review
  `oc describe pod` events and `oc describe node <node>`.

- If the DaemonSet was deleted, the cluster-storage-operator recreates it.
  Check the operator is healthy and restart it if the DaemonSet does not
  reappear:

  ```bash
  oc get co storage
  oc rollout restart deployment/cluster-storage-operator -n <namespace>
  ```

- If pods fail admission with SCC errors, verify the RoleBinding granting the
  `hostmount-anyuid-v2` SCC to the exporter ServiceAccount still exists:

  ```bash
  oc get rolebinding csi-volume-device-exporter-hostmount-anyuid-v2-scc -n <namespace>
  ```

The alert will clear automatically once Prometheus successfully scrapes at least
one exporter target.

---

If you cannot resolve the issue, log in to the
[Red Hat Customer Portal](https://access.redhat.com) and open a support case,
attaching the artifacts gathered during the diagnosis procedure.
