Follow a Service to a Pod, inspect logs, and compare revisions.

### First five minutes

1. Select a namespace and choose **Needs attention**. Open a workload and look for the failing Pod in **Overview**. Each matching Service has its own card.
2. Select the Pod and check the termination reason, restarts and memory limit. Use **Show more pods** for larger workloads.
3. Open **Logs** and check the previous container. Compare **Events** with the rollout time. In a narrow panel, choose hidden views from **More**.
4. For a Deployment, compare **Revisions** before proposing a change. To hand off the investigation, use [Agents and MCP](https://github.com/eldridgeh/keel/wiki/Agents-and-MCP).

## Investigate and act

- **Browse** by context, namespace or resource kind, including discovered custom resources. Filter with `/` or `Cmd/Ctrl+K`. Use **Needs attention** for unhealthy or pending objects. The arrow or `Alt+Left` returns to the previous selection.
- **Live** uses Kubernetes watches for the resource list and selected workloads’ Pods. Lists arrive in pages of 100. Scroll, use **Load more**, or search to fetch additional pages. A plus sign means the count covers only loaded rows. Filtering continues through further pages as needed. A watch can fall back to a 15-second refresh. Cluster totals and relationship queries need the full matching set. The first load uses a wave animation that respects reduced motion.
- **Overview** connects selectors to Pods. Open the Service to see EndpointSlice readiness and ports. Choose a Pod to see container status, restarts, resource limits and recent logs. Metrics accumulate while viewed. The 15-minute, one-hour and six-hour windows cover samples observed in this panel session.
- **Logs** can follow a workload, select a container, fetch previous logs, filter levels, search, inspect JSON, copy or save. Event inspection includes the workload and related Pods in its namespace. Desktop Orca supplies the save dialog.
- **YAML** shows the live manifest. Edit it or open **Apply a manifest** from cluster tools. Review the server-side dry run before applying. Keel uses server-side apply and reports field ownership conflicts. **Revisions** compares retained Deployment ReplicaSet templates and can request a rollback. A command receipt does not establish rollout health.
- **Resource actions** include scale, restart, run a CronJob now, delete, execute a command, open an interactive Pod shell inside Keel, and forward a TCP port. Forwards listen on the Orca host's loopback interface until stopped or the worker exits. When Orca runs in a VM, that listener belongs to the VM.
- **Helm** browses releases and history, reads values, installs, upgrades, rolls back and uninstalls releases. Manage chart repositories in the same dialog. First use downloads [Helm 3.22.2](https://github.com/helm/helm/releases/tag/v3.22.2) from `get.helm.sh`, verifies the pinned archive and executable digests and caches it in `~/.cache/keel/helm/`. Later calls verify and reuse that private copy. Other features work without the download.

![Combined pod logs with severity and structured entries](images/logs.png)

---

[All guides](https://github.com/eldridgeh/keel/wiki) · Next: [Cluster Tools](https://github.com/eldridgeh/keel/wiki/Cluster-Tools)
