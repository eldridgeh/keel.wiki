Build the plugin, run checks and understand releases.

## Develop

Contributors can rebuild with Node.js 24. The browser check uses an existing Chromium executable. Tests use loopback API and WebSocket fixtures, local MCP stdio and fake agent destinations. The optional Helm archive test runs when `KEEL_TEST_HELM_ARCHIVE` points to the official archive for this host. For offline chart rendering, set `KEEL_HELM_PATH` to the Helm executable and `KEEL_TEST_PIPELINE_CHARTS` to the directory of pinned archives. `KEEL_COLLECTOR_BIN` can point to the directory containing `vmagent-prod`, `vmalert-prod` and `otelcol-contrib` for native configuration checks.

```sh
npm ci
npm run build
npm test
CHROMIUM=/path/to/chromium npm run test:ui
orca plugin validate .
```

To inspect a clean install tree, extract the committed files to a new directory. This keeps npm symlinks and binaries out of the plugin. Run the following after committing the bundle.

```sh
stage=$(mktemp -d)
git archive HEAD | tar -x -C "$stage"
orca plugin inspect "$stage"
orca plugin release-entry .
```

[entry.mjs](https://github.com/eldridgeh/keel/blob/main/entry.mjs) starts the [worker](https://github.com/eldridgeh/keel/blob/main/main.mjs). The build bundles it and the [MCP server](https://github.com/eldridgeh/keel/blob/main/mcp.mjs) into `runtime/`. The [panel source](https://github.com/eldridgeh/keel/tree/main/ui/) builds into identical HTML at `panel.html` and `workspace.html`. Orca uses the entry path to select the correct bridge for the sidebar or editor. See [AGENTS.md](https://github.com/eldridgeh/keel/blob/main/AGENTS.md) for interaction conventions and [THIRD_PARTY.md](https://github.com/eldridgeh/keel/blob/main/THIRD_PARTY.md) for notices.

## Publishing

GitHub Actions releases plugin changes on `main`. It builds and tests Keel, increments the patch unless the manifest already specifies a higher stable version, and publishes the version tag and updated catalog together. The catalog keeps the latest 32 releases. Documentation, tests and release tooling alone do not trigger a version bump. Private catalog updates follow Orca’s waiting period and may require approval for new permissions.


The community directory indexes a public repository with the `orca-plugin` topic and a version tag matching the manifest. See [Orca's listing requirements](https://orca.dev/plugins/add) and [Keel's listing status](https://orca.dev/plugins/eldridgeh/keel).

[Apache License 2.0](https://github.com/eldridgeh/keel/blob/main/LICENSE)

---

[All guides](https://github.com/eldridgeh/keel/wiki) · Next: [Gallery](https://github.com/eldridgeh/keel/wiki/Gallery)
