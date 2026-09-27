---
category: Runbooks
type: guide
---
# Runbook: duplicate instance

See [[Concepts/glossary]]'s "Duplicate instance" entry for the one-line definition.
This page is the real incident and fix, sourced from agent-manager's own `CONTEXT.md`.

## What it looks like

Two or more processes end up sharing the same `instanceId` (e.g. two things both
calling themselves `worker-3090`), racing to write the same heartbeat file and claim
from the same drafting folder. Symptoms: heartbeat status flickering between two
inconsistent states, tasks appearing to be claimed and then immediately reclaimed, or a
worker's drafting folder containing files neither of its "own" recent actions explain.

## Root cause

A manual restart racing `queue-watchdog`'s own automatic restart of the same lane --
both start a process claiming the same `instanceId` before either one has had a chance
to notice the other exists.

## The fix (already shipped, since 2026-08-16)

Every spawn path (`local-worker`, `queue-watchdog`, `apply-runner`, `review-runner`,
`queue-watcher`) now calls a startup liveness check
(`Test-InstanceLiveness`/`check_instance_liveness` in
`agent-manager-common.ps1`/`.sh`) that refuses to start under an `instanceId` a
confirmed-alive process already holds.

Hardened twice more since:

- **2026-08-22**: switched to pure pid-liveness instead of a heartbeat-staleness
  window, which could wrongly call a slow-but-alive process dead.
- **2026-08-25**: the surviving process claims its own heartbeat immediately on
  startup, before any slower setup work, closing the remaining window where a stale
  pre-restart heartbeat could fool a concurrent dead-process check into spawning a
  replacement anyway.

## If you think you're seeing this today

Check `git log --oneline -- src/agent-manager-common.ps1` for `Test-InstanceLiveness`
first -- this entry was left stale in an earlier version of agent-manager's own
`CONTEXT.md` after the fix landed, and caused several redundant "still unfixed"
tasks/brain-dump entries to get filed against an already-fixed problem. If the fix is
present and you're still seeing duplicate instances, that's a real regression worth a
fresh, specific investigation -- not a rerun of the original 2026-07-19 incident
(`docs/pipeline-incident-2026-07-19.md` in agent-manager's own repo has the full
original writeup).
