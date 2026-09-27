---
category: Configuration
type: reference
---
# Environment variables

Agent Manager has no config *file* of its own -- everything is env vars, following the
model client's own existing convention. Sourced verbatim from agent-manager's own
`README.md` (2026-09-27). See [[Pipeline/priority-ladder-and-task-sources]] for what
several of the path variables below actually feed.

| Var | Required | Meaning |
|---|---|---|
| `AGENT_MANAGER_REPO_ROOT` | **yes** | Absolute path to the repo this pipeline operates on. |
| `AGENT_MANAGER_PIPELINE_DIR` | no (defaults to `REPO_ROOT`) | Where `queue/`, `instances/`, and your own local task-source/applier scripts live. |
| `AGENT_MANAGER_REGISTER_PATH` | no | Path (or comma-separated list) to a script `require()`'d once for its side effect of registering out-of-tree task sources. See [[Plugins/plugin-api-overview]]. |
| `SECOND_BRAIN_DIR` | no | A personal-notes vault, if you use the `secondbrain` built-in source. This is the real path WikiForge's `secondbrain` space is pointed at. |
| `AGENT_MANAGER_GREP_DIRS` | no (default `frontend/src,backend/src`) | Comma-separated dirs the `grep_codebase` tool is allowed to search. |
| `AGENT_MANAGER_TROUBLE_LOG_PATH` | no (default `<repoRoot>/Docs/TROUBLE_LOG.md`) | Issue-tracker doc for the `trouble_log` source. |
| `AGENT_MANAGER_ARCH_CANDIDATES_PATH` | no (default `<repoRoot>/Docs/ARCH_REVIEW_CANDIDATES.md`) | Architecture-candidates doc for `arch_review`/`arch_discovery`. |
| `AGENT_MANAGER_COMMUNITY_COVERAGE_PATH` | no (default `<pipelineDir>/community-coverage.json`) | Rotation state for `arch_discovery`. |
| `AGENT_MANAGER_GRAPH_PATH` | no (default `<repoRoot>/graphify-out/graph.json`) | A codebase graph for `arch_discovery`. |
| `AGENT_MANAGER_DOMAINS_PATH` | no (default `<pipelineDir>/task-domains.json`) | Your own domain config -- see [[Concepts/glossary]]'s "Domain" entry. |
| `AGENT_MANAGER_DEFAULT_DOMAIN` | no (default `default`) | The domain stamped on tasks from `trouble_log`/`arch_review`/`arch_discovery`/`unused_export` -- must match a real key in your domains config. `adhoc` and `secondbrain` are a fixed contract, unaffected. |
| `AGENT_MANAGER_COMPARE_URL_BASE` | no | e.g. a GitHub compare-URL prefix, appended with the pushed branch name in log output. |
| `OLLAMA_URL` | no (default `http://localhost:11434`) | |
| `ORNITH_MODEL` | no (default `ornith:9b`) | Ollama model tag. |
| `ORNITH_AB_MODELS` | no (default unset, A/B off) | Comma-separated candidate model tags for a same-stage A/B test of the implement pass. A task deterministically hashes to one candidate, stable across redraft. Only safe on a single worker instance. |
| `AGENT_MANAGER_MODEL_STATS_DB_PATH` | no (default `<pipelineDir>/model-stats.db`) | SQLite DB of per-model-call outcome/performance stats -- feeds the dashboard's Models tab. The one deliberate exception to the no-database-required design. |
| `REVIEW_PROVIDER` | no (default `ornith`) | Set to `claude` to use `claude -p` for a combined review+apply call instead. |
| `DRAFT_MAX_TURNS` | no (default `20`) | Hard ceiling on agentic turns for a single `claude -p` draft call, to prevent runaway cost. |

## WikiForge-specific variables (not part of agent-manager core)

These belong to the WikiForge plugin repo, not agent-manager itself:

| Var | Meaning |
|---|---|
| `WIKIFORGE_SECOND_BRAIN_ROOT` | Registers WikiForge's `secondbrain` space against a real markdown+git vault. |
| `WIKIFORGE_AM_WIKI_ROOT` | Registers WikiForge's `agent-manager` space against a clone of this repo (`wikiforge-agent-manager`). |
| `WIKIFORGE_PORT` | Which port WikiForge's own HTTP server listens on (default `7421`). |
