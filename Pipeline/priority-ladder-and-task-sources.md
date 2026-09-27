---
category: Pipeline
type: reference
---
# Priority ladder and task sources

Every registered task source, real as of agent-manager's own `README.md` (2026-09-27) --
this package's built-ins plus whatever an `AGENT_MANAGER_REGISTER_PATH` plugin adds.
Lower priority number wins; the queue walks this list in order, so a source only fires
once every higher-priority one has nothing to offer. See [[Concepts/glossary]]'s
"Priority ladder" and "Task Source" entries.

| Source | Priority | Reads |
|---|---|---|
| `adhoc` | 10 | `queue/adhoc/*.json` (submit via `queue-adhoc-task.js`) |
| `research_task` | 10 | `queue/research/*.json` -- Claude-only agentic web research |
| `product_spec` | 15 | greenfield product spec doc |
| `backlog_fulfillment` | 16 | Strong-rated backlog candidates |
| `backlog_decomposition` | 17 | breaks a backlog item into AC-NNN candidates |
| `trouble_log` | 20 | issue-tracker doc, entries flagged robot |
| `secondbrain` | 40 | `SECOND_BRAIN_DIR/Inbox/*.md` |
| `brain_dump_sort` | 42 | captured brain-dump entries -- always active, above any project allowlist |
| `pipeline_forensics_fix` | 43 | turns a confirmed forensics fix candidate into a real diff |
| `pipeline_forensics` | 44 | the deep sibling of `pipeline_self_audit` -- full evidence bundle + contrast set of sibling tasks that succeeded, ranked root-cause report, human-gated |
| `path_prefetch_resolve` | 45 | LLM-assisted file-path suggestion for a held needs-clarification task -- never auto-resolves |
| `doc_drift_fix` | 68 | turns a detected "static doc drifted from the live registry" gap into a grounded edit |
| `arch_review` | 70 | Strong-rated architecture candidates |
| `arch_import_review` | 71 | same fulfillment logic as `arch_review`, against `arch_import`'s candidates |
| `function_length_fix` | 72 | hygiene plugin -- same fulfillment logic as `arch_review` |
| `observability_fix` | 72 | consumes a Strong `observability_review` candidate into a real fix |
| `performance_fix` | 73 | consumes a Strong `performance_review` candidate into a real fix |
| `arch_discovery` | 80 | generates new architecture candidates one codebase-graph community at a time |
| `observability_review` | 80 | deterministic scan (no LLM) against the active project, triaged one flag at a time |
| `performance_review` | 80 | deterministic scan (no LLM) against the active project, triaged one flag at a time |
| `function_length_review` | 80 | hygiene plugin -- deterministic scan against the active project |
| `arch_import` | 81 | promotes a reviewed external-repo finding into a real import candidate |
| `deep_dive` | 82 | reviews one import-graph community at a time from a scouted repo |
| `project_search` | 85 | proposes external open-source leads -- discovery-only, no auto-fulfillment |
| `unused_export` | 90 | hygiene plugin -- dead-code flags |
| `pipeline_health_audit` | 90 | periodic deterministic pipeline-health check, files an advisory |
| `staleness_audit` | 91 | flags an old or repeatedly-rejected task for a human to re-check -- never applies anything |
| `ui_visibility_audit` | 63 | checks that pipeline state a human needs is actually surfaced in the dashboard |

Priorities 30, 50, and 60 are deliberately left open in the real registry.

## The two families worth understanding as groups

**Discovery -> review -> fix, three-stage sources.** `arch_discovery`/`arch_review`,
`observability_review`/`observability_fix`, `performance_review`/`performance_fix`,
`function_length_review`/`function_length_fix` all follow the same shape: a
deterministic (no-LLM) scanner finds candidates, a review stage rates them, and a fix
stage consumes a Strong rating into a real diff. Understanding one of these pairs
transfers directly to the others.

**Core-scope sources.** `pipeline_health_audit`, `pipeline_self_audit`,
`pipeline_forensics`, `pipeline_forensics_fix`, `doc_drift_fix`, and
`ui_visibility_audit` are about agent-manager's *own* functioning, not whatever project
it's currently pointed at. They only run when agent-manager itself is the active
project, so they can never crowd out real project work.
