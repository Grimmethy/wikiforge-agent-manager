---
category: Runbooks
type: guide
---
# Runbook: stranded vs. orphaned claim

Two failure modes that look similar (a task claimed by an instance, sitting untouched)
but need opposite handling. See [[Concepts/glossary]] for the one-line definitions of
**Claim**, **Orphaned claim**, and **Stranded claim**.

## Orphaned claim -- self-healing, no action needed

The claiming instance is confirmed *dead* (its process no longer exists). Crash-resume
recovers this automatically at the next worker startup -- it checks folder-level
ownership (does this drafting folder belong to a live process?) and reclaims anything
under a dead one's folder. If you see a task sitting claimed by an instance whose
process genuinely isn't running, the next worker startup should clear it without any
manual step.

## Stranded claim -- invisible to crash-resume, needs a human

The claiming instance is *alive*, but the specific file sitting in its drafting folder
isn't the one it's actually working right now -- maybe it moved on to a different task
and left this one behind, or a prior operation left a stale copy. Crash-resume's
liveness check only looks at the folder level (is the owning process alive?), not the
per-file level (is the owning process actually touching *this* file?), so a stranded
claim passes every automatic check and sits there indefinitely.

**This requires manual or `pipeline-doctor.ps1` intervention** -- it will not resolve on
its own no matter how long you wait, because nothing in the automatic recovery path is
looking for this specific shape.

## Telling them apart before acting

1. Find the claiming `instanceId` on the task record.
2. Check that instance's own heartbeat file (`instances/<instanceId>.json`) and confirm
   whether its pid is actually alive right now.
3. **Pid dead** -> orphaned claim. Wait for or trigger the next worker startup; don't
   hand-edit the task.
4. **Pid alive** -> check whether that instance's *current* task/pass (from its own
   heartbeat, `currentTaskId`/`currentPass`) actually matches this file. If it doesn't,
   this is a stranded claim -- use `pipeline-doctor.ps1` or move the file back to
   `queue/pending/` by hand, matching the same care described in the [[Plugins/plugin-api-overview]]
   page's caution about not editing a live-watched queue directory while something else
   might also be touching it.
