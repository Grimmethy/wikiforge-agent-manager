# Codebase Map

Where each file of wikiforge-agent-manager is, and what it is for. Written once by the wiki index from git's file list; add or correct
rows by hand. The last column of each table, Context, holds wiki links only.

## Section 1 — root folder

| File | What it is for | Context |
|---|---|---|
| `README.md` | A WikiForge knowledge base for Agent Manager, seeded 2026-09-27, with gaps in per-tab deep-dives and troubleshooting. | [[doc/index/wikiforge-agent-manager-root]] |
| `home.md` | A home page linking to glossary, task lifecycle, priority ladder, dashboard tabs, plugin API, environment variables, and two runbooks. | [[doc/index/wikiforge-agent-manager-root]] |

## Section 2 — `Concepts/`

| File | What it is for | Context |
|---|---|---|
| `Concepts/glossary.md` | A glossary of 25 terms sourced from agent-manager's CONTEXT.md, defining pipeline concepts like task sources, claims, and review stages. | [[doc/index/wikiforge-agent-manager-concepts]] |

## Section 3 — `Configuration/`

| File | What it is for | Context |
|---|---|---|
| `Configuration/environment-variables.md` | A table of 25 environment variables for Agent Manager and WikiForge, with defaults and descriptions, sourced from agent-manager's README. | [[doc/index/wikiforge-agent-manager-configuration]] |

## Section 4 — `Dashboard/`

| File | What it is for | Context |
|---|---|---|
| `Dashboard/tabs-overview.md` | A table of 20 dashboard tabs and 10 Job Status sub-tabs, describing their purpose and linking to related pages. | [[doc/index/wikiforge-agent-manager-dashboard]] |

## Section 5 — `Pipeline/`

| File | What it is for | Context |
|---|---|---|
| `Pipeline/priority-ladder-and-task-sources.md` | A table of 30 task sources with priorities and descriptions, grouped into discovery-review-fix and core-scope families. | [[doc/index/wikiforge-agent-manager-pipeline]] |
| `Pipeline/task-lifecycle.md` | A guide describing the six-stage task lifecycle from generation to done, plus three failure paths: orphaned, stranded, and duplicate instances. | [[doc/index/wikiforge-agent-manager-pipeline]] |

## Section 6 — `Plugins/`

| File | What it is for | Context |
|---|---|---|
| `Plugins/plugin-api-overview.md` | A guide explaining three plugin mechanisms: task-source plugins, manifest-driven dashboard tabs, and slotted process plugins. | [[doc/index/wikiforge-agent-manager-plugins]] |

## Section 7 — `Runbooks/`

| File | What it is for | Context |
|---|---|---|
| `Runbooks/duplicate-instance.md` | A runbook describing the duplicate instance incident, its root cause, the shipped fix with liveness checks, and how to verify it. | [[doc/index/wikiforge-agent-manager-runbooks]] |
| `Runbooks/stranded-vs-orphaned-claim.md` | A runbook distinguishing stranded and orphaned claims, explaining recovery mechanisms and manual intervention steps for each. | [[doc/index/wikiforge-agent-manager-runbooks]] |
