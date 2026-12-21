Send evidence to an agent or enable direct Kubernetes tools.

> **Before enabling MCP**, use a dedicated kubeconfig containing only the contexts and permissions the agent should have. Reviewing a handoff does not gate subsequent tool calls.

**Ask agent** opens a draft. Choose a local bot or a workspace agent. Add events, recent logs or a revision diff where available. Actions on individual views can include that view's excerpt. **Preview handoff** gathers the requested evidence into an editable message. A Pod-specific handoff uses the selected Pod UID, container and previous-log setting. Workspace drafts show the remaining space against Orca’s 4,096-character limit. Copy the message or choose **Send**. A bot receives a one-time automation scheduled about 30 seconds ahead with results in chat. Keel looks for Orca's own bot command in the application and on the host.

For workspace agents, Keel uses Orca's local CLI to wait for confirmation that the terminal received the prompt. This receipt does not tell you whether the agent read it. If Keel cannot find the CLI, it uses Orca's plugin launch API once. That API can return a terminal ID before delivery finishes, so Keel reports delivery as unconfirmed. A failed or uncertain handoff keeps the draft open. Keel never automatically resends it.

![Agent handoff with selectable evidence](images/handoff.png)

Keel contributes **keel-kubernetes** under **Settings → MCP servers → From plugins**. Choose which agents and workspaces should have these tools. On macOS and Linux, the built-in `sh` launches the packaged stdio server with Orca's Node runtime. The MCP launcher requires a POSIX shell. There is no HTTP listener, npm download or separate daemon for MCP.

The worker saves its runtime location and panel selection under `~/.config/keel/` for the same OS user. The selected kubeconfig paths resolve on the worker, including default paths. The server detects changes to that profile, the panel context and file metadata. A remote VM has its own home directory. When several profiles exist, the launcher needs the matching `ORCA_USER_DATA_PATH`.

**MCP can use any context in the loaded kubeconfig.** A read-only selection in the panel does not restrict an agent to that identity. An agent can pass a different context to a tool and use its credentials, including administrator credentials. To keep Keel MCP read-only, load only files whose contexts all have read-only access. [Issue #1](https://github.com/eldridgeh/keel/issues/1) tracks restricting MCP to the panel selection.

- `keel_selection` returns the view, resource UID, stale or loading state, and available focus details such as a Pod, container, time range, incident or telemetry endpoint. After a target change, read it again and confirm the intended context. `keel_contexts` lists available contexts without credentials.
- `keel_list` accepts `pageSize` from 1 to 500 and an opaque `continueToken`. Use the same scope, filters and size for the next page. Omitting the page size returns the complete array.
- Agents can discover resources, read objects and logs, inspect events, compare manifests, query metrics and examine Helm releases.
- Tools can also execute commands, apply or delete resources, scale, restart, roll back and start a Job. Enabling MCP grants direct tool access within the selected kubeconfig's permissions. The review step in **Ask agent** applies to the outgoing message only.

The bundled server advertises 75 tools. The panel and agents share the same implementation for every new view.

| MCP family | Typical use |
| --- | --- |
| `keel_fleet_*` | Inspect capacity, explain a pending Pod or manage a node. |
| `keel_topology_*` | Trace network paths and storage, expand a PVC, take a snapshot or restore it. |
| `keel_access_*` | Check permissions, inspect rules and resolve bindings. |
| `keel_objects_*` | Inspect scaling and jobs, manage schedules, read or edit keys and custom fields. |
| `keel_telemetry_*` | Discover sources, inspect samples, run queries, investigate an incident and manage silences. |
| `keel_monitor_*` | List optional components, preview an installation and install the reviewed chart. |
| `keel_pipeline_*` | Preview, install, inspect progress and verify the full monitoring pipeline. |

For the complete stack, `keel_pipeline_preview` returns the plan and confirmation. `keel_pipeline_install` takes the same parameters plus that confirmation. Poll `keel_pipeline_status` with its operation ID in the same MCP session. Progress is held in the worker or server process that started the job and expires 30 minutes after completion. `keel_pipeline_verify` reads installed state independently from the cluster.

For example, an agent can call `keel_selection`, then `keel_telemetry_investigate` with the selected context, namespace, kind, name and UID. For setup, `keel_monitor_catalog` lists charts. `keel_monitor_preview` returns the plan and a confirmation value tied to its inputs. `keel_monitor_install` requires the same inputs and confirmation. The token checks consistency. An agent with tool access can obtain and use it directly. Orca controls which agents have access. General Helm operations and repository changes are also available through MCP. Port forwards started over MCP last for that server session and are separate from panel forwards.

---

[All guides](https://github.com/eldridgeh/keel/wiki) · Next: [Troubleshooting](https://github.com/eldridgeh/keel/wiki/Troubleshooting)
