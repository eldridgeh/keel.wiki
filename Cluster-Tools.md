Inspect scheduling, network routes, storage and access.

## Cluster and resource views

Open **Cluster tools** in the top bar. The same menu works when the Orca sidebar is narrow. Resource-specific views also appear under **Resource actions**. Back and Escape return to the previous view.

| View | What it shows and does |
| --- | --- |
| Cluster overview | Node readiness and pressure, current usage, requests, capacity and pending or unhealthy Pods across namespaces. Select a node to edit labels or taints, cordon, uncordon or drain. Drain uses bounded Eviction API batches. Continue processes the remaining original Pod UIDs. Blocked, skipped and uncertain outcomes are shown separately. |
| Scheduling | Compare a Pod with each node using requests, available capacity, selectors, affinity, topology spread, volumes and tolerations. Inspect Volcano PodGroup and queue evidence where available. Kubernetes events supply the scheduler's explanation. Local estimates cannot reproduce binding, preemption or custom scheduler decisions. |
| Network paths | Follow declared Ingress and Gateway API routes through Services and EndpointSlices to Pods and selecting NetworkPolicies. These are configuration relationships. Actual traffic can differ. |
| Storage | Follow claims, volumes, StorageClasses and snapshots. Expand a supported claim, request a snapshot or restore to a new claim. Snapshot APIs and a compatible CSI driver must exist. |
| Permissions | Inspect your namespace rules, trace role bindings, or check a verb against a named resource and subresource. A named subject check requires SubjectAccessReview access and evaluates the supplied groups. |
| Autoscaling and Job history | Inspect HPA targets, current utilization and retained scale events. Inspect Jobs and CronJobs, change a schedule, suspend, resume, or launch a new execution. |
| Edit keys and Resource schema | Edit ConfigMap and Secret keys with version checks. Custom resource views use the installed CRD schema and printer columns. Nested values support typed forms and JSON editing. Review a server dry run before saving a custom field. |

---

[All guides](https://github.com/eldridgeh/keel/wiki) · Next: [Monitoring](https://github.com/eldridgeh/keel/wiki/Monitoring)
