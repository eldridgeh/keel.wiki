Install Keel, connect a cluster, and open your first workload.

> Keel runs as your OS user. Start with a trusted, read-only kubeconfig. You can investigate workloads without enabling MCP or installing monitoring.

## Install

For automatic updates in Orca 1.4.315 or later, add `https://github.com/eldridgeh/keel.git` as a **catalog source** on branch `main` in Settings → Plugins. Install Keel from that catalog and enable automatic updates. A direct Git install stays separate from the catalog update channel. If you already installed via Git, switch to the catalog installation. The equivalent macOS commands are

```sh
orca plugin catalog add https://github.com/eldridgeh/keel.git --ref main
orca plugin install eldridgeh.keel
```

HTTPS uses your host’s Git credentials while the repository is private. Confirm that Git can read the repository on the machine running Orca. Existing SSH catalog users can keep their catalog entry. If the plugin fetch asks for credentials, check HTTPS access on that host before retrying.

On Linux, use `orca-ide` for the CLI name. Orca shows the requested access and the approval command for that exact build. Open **Keel** in the sidebar. Add a working kubeconfig and choose a context. The panel, Kubernetes SDK, terminal and MCP server ship together. No separate installation of Node.js, npm, kubectl, a terminal app or Helm is needed.

The [official Kubernetes JavaScript SDK](https://github.com/kubernetes-client/javascript) runs in Orca's separate worker. Discovery and resource operations use authenticated asynchronous requests. Logs stream over HTTP, and Pod terminals and port forwards use WebSockets. No Kubernetes command line runs in the panel or worker.

## Connect a cluster

Use **Cluster tools → Kubeconfig**. Leave the path blank for the usual default, `~/.kube/config`. A host path can point to one file or a path list separated by colons on macOS and Linux or semicolons on Windows. Keel supplies the context and namespace per operation. It leaves your current context alone.

If a kubeconfig on disk changes, Keel marks the view stale and stops new cluster operations. Confirm the file and choose **Kubeconfig → Load contexts**. Old dialogs and queued actions cannot follow the changed path to another cluster. Each Helm command uses private temporary copies of the selected files so it sees the same settings even if the originals change during startup. Keel removes those copies when the command finishes.

**Import a copy** accepts pasted YAML and saves a separate file under `~/.kube/keel/` on the Orca host. On POSIX systems the file is created with mode 0600. The import stays there until you remove that file. Use embedded certificates or absolute paths. Credentials, helpers and network routes must work on that host, including inside a VM. Orca filters the worker environment, so interactive shell exports such as cloud credentials may be absent. Only use trusted configurations because they can execute credential helpers.

A self-contained config with a bearer token or client certificate works directly. If your config uses an external login command, the specified helper and login must already work on the host. For example, an [EKS exec config](https://docs.aws.amazon.com/eks/latest/userguide/create-kubeconfig.html) that invokes `aws eks get-token` requires the AWS CLI. A k3s config copied from another machine needs a reachable server address and a matching certificate.

Live CPU and memory samples in Overview use the Kubernetes Metrics API. The timeline can also query a metrics store. Keel works without either source and never deploys monitoring on connection.

## Sidebar and workspace

In Orca Desktop, open a local workspace and click **Open Keel in workspace** in the sidebar header. Keel opens a reusable editor tab in the main area. **Return to Keel sidebar** moves the investigation back. If you hid the sidebar, open Keel there first. Close the editor tab normally to reveal the previous tab. Orca controls the pane widths and tab switch. Keel animates its contents and honors reduced motion.

The handoff carries the context, namespace, resource, tab, filter, navigation history and scroll positions in memory. The destination reconnects and loads fresh data. Sample history starts over. If you close the tab directly, **Resume in sidebar** loads the last saved selection. Remote-only workspaces and browser clients can use the sidebar.

Orca requires `workspace:write` to open editor tabs. The first expansion creates `.keel/.gitignore` and `.keel/Keel.keelview` in the focused workspace. The marker holds a random ID only. Keel never writes cluster details or credentials there. You can remove those two files after closing the tab.

---

[All guides](https://github.com/eldridgeh/keel/wiki) · Next: [Access and Permissions](https://github.com/eldridgeh/keel/wiki/Access-and-Permissions)
