---
category: Concepts
type: reference
---
# Glossary

Every term below is sourced directly from agent-manager's own `CONTEXT.md` (its
canonical internal glossary) as of 2026-09-27. See [[Pipeline/task-lifecycle]] for how
these fit together end to end.

**Task Source** -- A priority-ranked generator, registered via `registerTaskSource`,
that produces tasks for the queue (e.g. `adhoc`, `deep_dive`, `backlog_fulfillment`).
The priority ladder between task sources determines claim order. Sources come from
agent-manager's own `src/task-sources.js` **and** from any out-of-tree plugin loaded via
`AGENT_MANAGER_REGISTER_PATH` -- the programming-hygiene sources (`observability_*`,
`performance_*`, `function_length_*`, `arch_*`, `unused_export`) live in the
**agent-manager-hygiene** plugin, not core. See [[Plugins/plugin-api-overview]].

**Core-scope source** -- A task source registered with `scope: 'core'` whose subject is
agent-manager ITSELF (its daemons, queue health, failure classes, README, dashboard UI):
`pipeline_health_audit`, `pipeline_self_audit`, `pipeline_forensics`,
`pipeline_forensics_fix`, `pipeline_debrief`, `doc_drift_fix`, `ui_visibility_audit`. It
runs only when agent-manager is the active project, so a self-audit can't outrank that
project's own hygiene work.

**Source** (task field) -- Records which task source produced a given task. Usually
matches the task source's registered name -- except tasks from the `adhoc` task source,
whose `source` field is `manual`, not `adhoc`.

**Domain** (task field) -- Governs where and how a task executes: its working-directory
kind and success check, per `task-domains.json`. Independent of which task source
produced the task.

**Claim** -- A task file that has been moved into a per-instance drafting folder (an
atomic, same-volume move), marking it as owned by that instance.

**Orphaned claim** -- A claim whose owning process is confirmed dead. Recovered
automatically at the next worker startup (crash-resume).

**Stranded claim** -- A claim sitting inside a drafting folder whose owning process is
alive, but the file isn't the one that owner is currently working -- invisible to
crash-resume, since recovery only checks folder-level ownership, not per-file. Not
recovered automatically; requires manual intervention. See
[[Runbooks/stranded-vs-orphaned-claim]].

**Instance** -- One running process identified by an `instanceId` (a worker lane named
for its GPU such as `worker-3090` or `worker-p40`, `reviewer`, `queue-watchdog`), which
owns exactly one heartbeat file.

**Heartbeat** -- The JSON file an instance writes on every status change (`pid`,
`status`, `currentTaskId`, `currentPass`, `lastHeartbeat`) -- the system's only source of
truth for whether an instance is alive and what it's doing.

**Watchdog sweep** -- A periodic check (`coordinator-sweep.js`,
`decompose-loop-autoroute.js`, `blocked-drain.js`, `staleness-audit.js`'s sweep,
`context-trim-sweep.js`, and others) that `queue-watcher.sh watchdog` invokes as a plain
one-shot subprocess once per tick, then exits -- **not a standalone daemon and not its
own instanceId/heartbeat**. It will always be absent from a process list between ticks
even when working perfectly; the correct liveness question is whether
`instances/watchdog.json`'s `lastHeartbeat` is fresh, not whether a process by that name
is currently running.

**Duplicate instance** -- Two or more processes sharing the same `instanceId`, racing to
write the same heartbeat file and claim from the same drafting folder. Fixed in code:
every spawn path now calls a startup liveness check that refuses to start under an
`instanceId` a confirmed-alive process already holds. See
[[Runbooks/duplicate-instance]].

**Pass** -- One of the stages a task's draft goes through inside a single instance:
`plan` -> `implement` -> `critique` -> (optionally) `revise`. Distinct from review, which
happens afterward, by a separate instance.

**Degenerate** -- An Ornith response judged mechanically unusable -- empty, or otherwise
failing a basic sanity check -- before anything is evaluated for correctness. Caught
immediately and blocks the task. Distinct from a response that is merely wrong, which
review exists to catch.

**Blocked** -- A task sitting in `queue/blocked/`, not actively being worked. Reached
from a degenerate pass, a manual intervention (e.g. breaking a crash loop), or a
review-stage rejection -- the `blockedStage` field on the task is what distinguishes
which, and it decides what happens next.

**Review-stage rejection** -- A blocked task whose `blockedStage` is exactly
`"review"` -- a real reviewer looked at the draft and rejected it. The *only* kind of
blocked task the queue watchdog auto-requeues for a fresh redraft (up to a configured
retry limit). Every other blocked task sits permanently until a human acts.

**Priority ladder** -- The ordered list of registered task sources -- lower number
wins. The queue walks it in order, so a task source only fires once every
higher-priority one has nothing to offer. See
[[Pipeline/priority-ladder-and-task-sources]].

**Gated main** -- The pipeline never pushes to a remote's main branch on its own -- the
only way onto main is a human merge (the dashboard's merge button, or a PR). Also
gated: the coordinator's auto-merge of verified mechanical moves, and any fast-forward
of origin.

**Adhoc** -- The special task source (priority 10, always wins the priority ladder) for
tasks injected directly into `queue/adhoc/`, bypassing normal generation. Tasks from it
carry `source: 'manual'`.

**Candidate** -- A proposed finding written by a discovery-style task source (e.g.
`arch_discovery`) into a doc for later action, self-rated Strong or Weak, for a human or
a consumer task source to act on.
