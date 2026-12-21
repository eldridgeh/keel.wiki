Check which identity a request uses and what data leaves the host.

## Access and data

Keel is a trusted worker running as your OS user. It asks Orca for plugin storage, workspace reads, workspace actions for the editor tab and agent launches. Kubernetes authorization is enforced by the cluster. The plugin can perform real writes, including applying manifests and removing resources. The worker keeps navigation settings in Orca's plugin storage and runs local processes for Helm, configured credential helpers and bot handoffs. Logs and sample history are held in memory. Keel has no hosted backend, user analytics or account. Optional monitoring systems store the data sent to them according to their own settings.

Agent drafts exclude raw Secret evidence and kubeconfig file contents. An agent with MCP access can read Secrets directly if its kubeconfig permits that. Logs, diffs, other manifests and paths can still reveal private information. Check the final text before sending. For both bots and workspace agents, the local CLI receives the prompt as an argument. It may be visible to other processes with access to the local process list during the call. Orca and the chosen provider may retain messages and automation history.

## Permissions and contexts

A single kubeconfig can hold several contexts, even different users for the same cluster. **Cluster context** switches the panel to the selected credentials and their default namespace. If your user cannot list namespaces, use **Namespace → Enter name…** to open one you can access. Switching contexts discards the previous permission decisions. [MCP agents can select another context in the same file](https://github.com/eldridgeh/keel/wiki/Agents-and-MCP).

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
