## Why Orca shows “Full access”

Keel runs a local Node.js process called a **trusted worker**. It runs with your operating system account’s access on the Orca host. Orca’s warning describes what that process could do, including reading files and using credentials available to your account. The warning alone does not indicate that Keel has accessed a saved login or SSH key.

**Start with a trusted kubeconfig and a read-only Kubernetes identity scoped to one namespace.** You can explore workloads without enabling agent tools or installing monitoring. Kubernetes permissions limit actions in the cluster. They do not restrict the worker’s access to your computer.

### What Keel uses

| Feature | Access involved |
| --- | --- |
| Connect to a cluster | Keel reads your selected kubeconfig, or uses `KUBECONFIG` or `~/.kube/config`. It can read referenced certificates, keys and token files and run credential helpers named in the configuration. Only open [kubeconfigs you trust](https://kubernetes.io/docs/concepts/configuration/organize-cluster-access-kubeconfig/). |
| Inspect or change workloads | Keel contacts the Kubernetes API with the selected credentials. Depending on your permissions, it can read logs and Secrets, apply manifests, scale or delete resources, open a Pod shell and forward ports to localhost. |
| Use Helm | Keel can download Helm from `get.helm.sh`, verify its checksum and run it locally. Installing a chart can contact a chart repository and change cluster resources. |
| Work in Orca | Keel uses plugin storage to remember navigation, reads workspace information, opens the wide editor view and can launch an agent with a prompt you send. |

### What “Its commands can act for you or your agents” means

**Ask agent** opens an editable draft. Keel excludes raw Secret evidence and kubeconfig contents from drafts. Check logs, diffs, paths and other manifests for sensitive data before sending. Keel can pass the prompt to the local Orca CLI as a command argument, which may be visible to processes that can inspect command lines. Orca and the selected provider may retain messages and automation history.

**MCP** gives enabled agents direct tools. Reviewing a draft does not approve or restrict later tool calls. An agent can read Secrets, run commands in Pods or delete resources if its Kubernetes identity allows it. Leave MCP disabled if you only want to share reviewed text.

Since v1.3.4, Keel’s MCP server requires the context selected in the panel. Earlier versions allow other contexts in the loaded files. Use a dedicated kubeconfig and grant only the verbs and resources you need. See [Agents and MCP](https://github.com/eldridgeh/keel/wiki/Agents-and-MCP) and [Kubernetes RBAC good practices](https://kubernetes.io/docs/concepts/security/rbac-good-practices/).

### Storage and updates

Keel saves navigation in Orca’s plugin storage. It writes the runtime location and a selection snapshot, including kubeconfig paths, under `~/.config/keel/` for the local MCP process. Keel keeps log and metric samples in memory. It has no hosted backend, user analytics or Keel account. Optional monitoring systems retain data according to their own settings.

Orca can update the worker’s code without another prompt when the source and declared access stay the same. Review the publisher and [release history](https://github.com/eldridgeh/keel/tags) when deciding whether to trust updates.

## Permissions and contexts

A single kubeconfig can hold several contexts, even different users for the same cluster. **Cluster context** switches the panel to the selected credentials and their default namespace. If your user cannot list namespaces, use **Namespace → Enter name…** to open one you can access. Switching contexts discards the previous permission decisions. After a switch, wait for the panel to finish loading and have the agent read `keel_selection` again.

Keel asks the [Kubernetes authorizer](https://kubernetes.io/docs/reference/access-authn-authz/authorization/#checking-api-access) about an action with a `SelfSubjectAccessReview`. Hover over a disabled control or focus it with the keyboard to see the missing permission. For example, a user who can patch `deployments/scale` may still be unable to patch the Deployment itself. **Cluster tools → Permissions** checks a particular verb, resource, name and subresource.

These are example grants for one namespace. The viewer can read workloads, events and Pod logs. The scaler has those same grants plus permission to scale Deployments. The administrator has full cluster access. A context's name gives it no special rights.

| Action | Viewer | Scaler | Cluster admin |
| --- | :---: | :---: | :---: |
| Browse workloads, events and live workload YAML | ✅ | ✅ | ✅ |
| Read Pod logs and compare Deployment revisions | ✅ | ✅ | ✅ |
| Scale a Deployment | ❌ | ✅ | ✅ |
| Restart, roll back or delete a Deployment | ❌ | ❌ | ✅ |
| Apply workload YAML or start a Job | ❌ | ❌ | ✅ |
| Open a Pod terminal or forward a port | ❌ | ❌ | ✅ |
| Read Secrets or modify configuration | ❌ | ❌ | ✅ |
| Manage Helm releases in the default Secret store | ❌ | ❌ | ✅ |
| Cordon or drain nodes, or install monitoring | ❌ | ❌ | ✅ |

Keel checks the actual identity and target, including named grants, cluster scope, custom resources and subresources. It shares matching checks within the current context and refreshes active decisions every minute. Use **Refresh** to recheck sooner. If Keel cannot verify a permission, the affected control stays disabled and explains why. The identity needs `create` on `selfsubjectaccessreviews.authorization.k8s.io` for automatic checks.

You can open the blank manifest editor before a target is known. Keel checks every document against discovery, including its namespace and name, before enabling **Review diff**. Existing targets require `get` and `patch`. New targets also require `create`. Helm checks release storage for the selected action. Monitoring setup also checks the resources in its rendered plan. Kubernetes makes the final decision on each request. A changed grant, admission rule, or chart-specific resource or hook can still prevent an operation.

---

[All guides](https://github.com/eldridgeh/keel/wiki) · Next: [Investigating Workloads](https://github.com/eldridgeh/keel/wiki/Investigating-Workloads)
