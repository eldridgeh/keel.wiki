Connect existing telemetry or review a proposed installation.

## Monitoring and incident history

Open **Monitoring** to discover sources using the current Kubernetes connection. Keel looks for conventional Service names, labels and ports. It probes candidates for data and reports inaccessible or unavailable sources separately. Select the Service endpoint to override discovery for a read query. Service queries need access to the Kubernetes Service proxy. Kubelet reads use the node proxy. The cluster still enforces access. A namespace in the header does not constrain a custom PromQL or LogsQL query. Include the appropriate labels in the query.

- **Sources** lists Metrics Server, Node Exporter, kube-state-metrics and kubelet/cAdvisor. Inspect live samples without a time-series store. A Node Exporter Service can return a different node on each request.
- **Metrics**, **Logs** and **Traces** query Prometheus or VictoriaMetrics, VictoriaLogs, and the VictoriaTraces Jaeger API. **Alerts** shows Alertmanager alerts and silences, with controls to create and expire silences.
- **Timeline** combines retained workload events, rollout revisions, configuration metadata, container exits, logs and historical CPU, memory and throttling. It follows owner UIDs and uses up to 25 retained Pods for history. Time-series and log correlation depend on labels and retention. Where a series lacks a Pod UID, Keel flags the weaker match and limits the entire sample window to that Pod’s lifetime. Keel reports missing evidence and falls back to Kubernetes logs where possible. It has no independent history database.

![Incident timeline for a checkout deployment with CPU throttling, restarts and logs](images/timeline.png)

### Optional setup

**Monitoring → Set up monitoring → Full monitoring setup** prepares one collection pipeline per cluster. Pick the namespace, metrics store and optional webhook, then review the destinations, resources and changes. Keel reuses compatible services, installs missing components and can repair its own resources. The default metrics destination is VictoriaMetrics. Automatic selection can also reuse an existing Prometheus with remote write enabled. Individual chart installation remains available.

![Monitoring setup catalog with existing sources and available components](images/monitoring.png)

| Signal | Data path |
| --- | --- |
| Current usage | Metrics Server supplies the Kubernetes Metrics API. |
| Historical metrics | vmagent scrapes Node Exporter, kube-state-metrics, kubelet, cAdvisor and collector metrics. It writes to VictoriaMetrics or Prometheus. |
| Pod logs | An OpenTelemetry Collector DaemonSet tails Linux Pod logs and sends them to VictoriaLogs. |
| Traces | Applications send OTLP spans to the in-cluster collector Service, which forwards them to VictoriaTraces. The panel shows the endpoint and protocol for instrumentation. |
| Alerts | vmalert evaluates six rules for failing or missing scrapes, unhealthy nodes, crash loops, unavailable replicas and throttling. Alertmanager can use an existing Secret in the target namespace with a `url` key. Without a receiver, alerts remain visible in the cluster. External Alertmanager routing is left alone. |

**Install monitoring** starts a background job. Closing the dialog leaves the worker running. **View last run** recovers progress in the same worker. A repair checks the live Helm release again during rendering. If its revision, status, chart or values have changed, Keel stops before applying that repair. Review the current cluster again after a partial installation. **Check ingestion** distinguishes ready workloads from recent metrics, Pod logs, spans and healthy rules. An application must emit traces for the span check to pass. These checks do not send a test notification. Individual Helm releases and Keel-managed collectors are separate resources. Removing a release leaves the collectors and any retained volumes in place.

**Cluster access and storage.** Setup inspects workloads and Helm release metadata across namespaces. New stores are single-node deployments and need suitable storage where the chart requests a PVC. Automatic wiring expects internal, selector-backed HTTP Services. vmagent has cluster-wide discovery and [privileged kubelet access through nodes/proxy](https://kubernetes.io/docs/concepts/security/rbac-good-practices/#access-to-kubelet-api), which can permit Pod execution. The collector runs as UID 0 with a read-only mount of `/var/log/pods` on Linux nodes. The internal OTLP receiver accepts unauthenticated traffic. Consider cluster access, log sensitivity and network reachability when reviewing the plan.

Keel checks archive digests for the eight charts from [Kubernetes](https://kubernetes-sigs.github.io/metrics-server/), [Prometheus Community](https://prometheus-community.github.io/helm-charts/) and [VictoriaMetrics](https://victoriametrics.github.io/helm-charts/). See the [chart catalog](https://github.com/eldridgeh/keel/blob/main/src/monitor.mjs), [collector images and configuration](https://github.com/eldridgeh/keel/blob/main/src/collector.mjs) and [ingestion checks](https://github.com/eldridgeh/keel/blob/main/src/pipeline-checks.mjs).

### Shared monitoring

If another team manages your metrics store, start with source discovery. Confirm the store receives node, object, kubelet and cAdvisor metrics before adding more collectors. Metrics Server supplies current usage. It does not provide historical samples.

---

[All guides](https://github.com/eldridgeh/keel/wiki) · Next: [Agents and MCP](https://github.com/eldridgeh/keel/wiki/Agents-and-MCP)
