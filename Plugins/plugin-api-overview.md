---
category: Plugins
type: guide
---
# Plugin API overview

Agent Manager has three separate, real plugin mechanisms -- they solve different
problems and a given plugin repo can use one, two, or all three. Sourced from
agent-manager's own `docs/PLUGIN_API.md` and direct code reading (2026-09-27).

## 1. Task-source plugins (`AGENT_MANAGER_REGISTER_PATH`)

The original mechanism. `AGENT_MANAGER_REGISTER_PATH` points at one or more
comma-separated JS files that get `require()`'d once at startup, for the side effect of
calling `registerTaskSource`/`updateTaskSource` on the shared registry. This is how
**agent-manager-hygiene** adds `observability_*`, `performance_*`, `function_length_*`,
`arch_*`, and `unused_export` without any of that logic living in core.

Dependency direction is one-way: the plugin `require()`s back into
`agent-manager/src/*` for real helpers (documented exhaustively in
`docs/PLUGIN_API.md`'s contract table -- `task-source-registry.js`'s
`registerTaskSource`, the SDK candidate-fulfillment helpers, `atomic-write.js`, and
more); core never imports the plugin. A companion test (`src/plugin-api.test.js`)
imports every documented export and asserts it still exists, so a breaking rename shows
up in agent-manager's own CI instead of silently breaking a plugin at load time.

A newer rule (ADR-0022 Stage G): core `src/*.js` never names a plugin-owned source
literal (no `task.source === 'arch_review'`). Behavior a source opts into reads a field
off its own registration (`directToMain`, `hygieneFamily`, `preValidateCitedPaths`, ...)
instead. This is why adding a hygiene-family source doesn't require a core PR just to
teach the dashboard about it.

## 2. Manifest-driven dashboard tabs (`plugins.json`'s `tab` field)

A plugin that isn't a task source at all -- WikiForge is exactly this shape -- can still
get a real row in the dashboard's nav. A `plugins.json` entry declares:

```json
{
  "name": "my-plugin",
  "registerPath": "/path/to/my-plugin/register.js",
  "tab": { "key": "my-tab", "label": "My Tab", "kind": "script", "script": "ui/my-tab.js" }
}
```

`script` is served at `GET /api/plugins/<name>/ui/<path-under-ui>` and loaded as a plain
classic `<script>` the first time its tab is visited. It's expected to call a
core-provided global, `registerPluginTabRenderer(key, renderFn)`, at load time --
`renderFn` gets called on every render cycle (including the dashboard's 5s poll), so it
needs to be safe to call repeatedly. See WikiForge's own `ui/secondbrain-tab.js` /
`ui/agent-manager-wiki-tab.js` for a real, working example.

**A real current limitation**: only a script-loaded plugin (`registerPath`, no server of
its own) can declare a tab today -- a server-slotted plugin (below) can't yet. This is
why WikiForge's own server is started independently (`scripts/start.sh` in the wikiforge
repo) rather than through the process-manager mechanism below, even though it *is* a
standalone server.

## 3. Slotted process plugins (`process` + `url` + `proxy`)

For a plugin agent-manager should actually start, stop, and health-check itself (the
Hardware-tab plugins, the Chat sidebar plugin), a `plugins.json` entry instead declares:

```json
{
  "name": "my-process-plugin",
  "slot": "hardware-tab",
  "url": "http://localhost:7440",
  "process": { "command": "...", "args": [...], "cwd": "...", "healthPath": "/healthz" },
  "proxy": { "sse": false }
}
```

`slot` binds it to a fixed dashboard location (only Hardware and the Chat sidebar exist
today -- an arbitrary new tab isn't one of them, see the limitation above).
`plugin_process_manager.py` starts/stops the child process using the same PID/log
conventions as `scripts/launch.sh`, with a real safety check: it refuses to start a
duplicate if the configured port is already answering but its own pidfile doesn't know
why, rather than silently double-binding. Any path under the declared `proxy` block gets
forwarded to the plugin's own `url` automatically (`/api/plugins/<name>/proxy/<subpath>`),
including SSE streams if `proxy.sse: true` -- this is how the Chat sidebar's own
long-running streamed responses get proxied without a hand-written route per plugin.

## Choosing one

- Adding autonomous coding work the pipeline should generate and act on -> task-source
  plugin.
- Adding a new dashboard view over data you already compute -> manifest-driven tab,
  with your own server started independently if you need one (today's real path for a
  standalone server + tab, per the limitation above).
- Adding something agent-manager itself should keep alive (Hardware stats, Chat) -> a
  slotted process plugin, at one of the two existing slots.
