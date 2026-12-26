# wikiforge-agent-manager

A WikiForge content space: real, grounded knowledge about what's *in* Agent Manager and
how to use it -- not a copy of its SecondBrain notes vault (that's a separate space,
`secondbrain`, in the same WikiForge instance). This repo is just markdown; WikiForge's
`GitMarkdownAdapter` reads it directly, no build step, no migration.

## Why this exists

WikiForge's first real integration pointed a space at agent-manager's SecondBrain vault
and called it "agent-manager." That was a naming mistake, not a scope decision: a
personal notes vault (Journal, Ideas, Projects, Characters, ...) is not "Agent Manager
knowledge" -- it's the pipeline operator's own second brain, which happens to be a
project among many it contains. This repo is the real thing: a knowledge base whose
entire subject is Agent Manager's own functioning -- its concepts, pipeline stages,
dashboard, plugin system, configuration, and known failure modes -- written to actually
answer "what is this and how do I use it," not "what has the operator been thinking
about."

## Content is grounded, not invented

Every page here is sourced from agent-manager's own real files at the time of writing --
`CONTEXT.md` (the canonical glossary), `README.md` (dashboard tabs, task-source table,
env vars), `docs/PLUGIN_API.md`, and direct code reading -- never fabricated or guessed.
Where agent-manager's own source changes, these pages can drift; treat them as a
snapshot, and prefer the real repo when in doubt about current behavior.

## Structure

```
home.md              front page / category index
Concepts/             the pipeline's own vocabulary (glossary.md) + deeper dives
Pipeline/              how a task actually moves through the system end to end
Dashboard/             what each tab shows and is for
Plugins/               the plugin contract: task sources, dashboard tabs, proxying
Configuration/         every env var that changes real behavior
Runbooks/              real, previously-hit failure modes and how they were fixed
```

## Status (2026-09-27, initial seed)

Seeded: the full glossary, the end-to-end task lifecycle, the task-source priority
ladder, a dashboard tabs overview, the plugin API contract, the environment-variable
reference, and two runbooks (duplicate instance, stranded vs. orphaned claim).

Not yet written (real gaps, not silently skipped): per-tab deep-dive pages beyond the
overview, a task-source deep-dive per source, the ADR index, the domains config
walkthrough, and a troubleshooting page per failure class in `docs/agents/codebase-map.md`'s
"Known gaps" section. Extend this repo the same way any WikiForge space is extended --
`PUT /api/spaces/agent-manager/pages/:slug` with a template, or by hand.

## License

MIT, see `LICENSE`.
