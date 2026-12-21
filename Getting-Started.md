Install Keel, connect a cluster, and open your first workload.

> Keel runs as your OS user. Start with a trusted, read-only kubeconfig. You can investigate workloads without enabling MCP or installing monitoring.

## Install

Keel is available over HTTPS without a GitHub account, token or SSH key. You need Git on the Orca host and Orca Desktop 1.4.315 or later.

### In Orca Desktop

1. Open **Settings → Plugins**. Add a catalog source with the URL `https://github.com/eldridgeh/keel.git` and branch `main`.
2. Confirm the publisher is **eldridgeh** and review the catalog approval.
3. Choose **Keel for Kubernetes** from the catalog. Review its worker permissions and approve the installation if you trust the source.
4. Open **Keel** in the sidebar. On a new host, choose **Choose kubeconfig** to connect to Kubernetes. Cluster access requires your own Kubernetes credentials.

For automatic updates, enable them on the catalog installation. Existing SSH catalog users can keep their catalog entry. A direct Git install uses a separate update channel.

### From the command line

On macOS, add the catalog first. On Linux, replace `orca` with `orca-ide`.

```sh
orca plugin catalog add https://github.com/eldridgeh/keel.git --ref main
```

Review the source and run the approval command Orca prints. Then install Keel.

```sh
orca plugin install eldridgeh.keel
```

Review the permissions and run the second approval command for that exact build. Confirm that `orca plugin list` shows `eldridgeh.keel` and open it with `orca plugin open eldridgeh.keel`.

The panel, Kubernetes SDK, terminal and MCP server ship together. No separate installation of Node.js, npm, kubectl, a terminal app or Helm is needed.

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
