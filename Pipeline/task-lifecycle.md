---
category: Pipeline
type: guide
---
# Task lifecycle

How one task moves from idea to merged code. See [[Concepts/glossary]] for any term
below, and [[Pipeline/priority-ladder-and-task-sources]] for how a task gets generated
in the first place.

## 1. Generation

A **task source** (`adhoc`, `deep_dive`, `arch_review`, ...) produces a task file. The
**priority ladder** decides which source gets asked first when a worker wants new work --
lower priority number wins, and a source only fires once every higher one has nothing
to offer. `adhoc` (priority 10) always wins, since it's a human-injected task, not
generated work.

## 2. Claim

A worker **instance** moves the task file into its own per-instance drafting folder --
an atomic, same-volume move. This is the **claim**; it marks the task as owned by that
instance until it's done or the process dies.

## 3. Drafting: plan -> implement -> critique -> (revise)

Inside the claiming instance, the task goes through a sequence of **passes**: `plan`,
`implement`, `critique`, and optionally `revise` if critique found something. Each pass
is a real model call. A response that's mechanically unusable (empty, fails a basic
sanity check) is **degenerate** and blocks the task immediately, before anything is
judged for correctness -- distinct from a response that's merely wrong.

## 4. Review

Once drafting produces a candidate diff, a *separate* instance (the reviewer) evaluates
it -- this is not another pass of the same drafting instance, it's an independent check.
A rejection here sets `blockedStage: "review"`, which is the *only* kind of blocked task
the queue watchdog automatically requeues for a fresh redraft (up to a configured retry
limit). Every other way a task becomes blocked (a degenerate pass, a manual
intervention) sits permanently until a human acts.

## 5. Approved -> apply -> merge

An approved task is applied: a real branch is pushed. **Gated main** means the pipeline
never pushes to a remote's main branch on its own -- the only way a change reaches main is
a human merge, whether that's the dashboard's merge button or a PR. This is deliberate,
added after a real incident where an unattended auto-merge path reached a third-party
repo's `origin/main`.

## 6. Done

Once merged, the task's record moves to `queue/done/` with its full history intact --
plan text, implement text, review verdict, blocked/requeue history if any, and the
final merge commit reference.

## Failure paths worth knowing up front

- **Orphaned claim**: the claiming instance died. Recovered automatically at the next
  worker startup (crash-resume).
- **Stranded claim**: the claiming instance is alive, but isn't actually working that
  file right now. Invisible to crash-resume (which only checks folder-level ownership,
  not per-file) -- needs manual intervention. See
  [[Runbooks/stranded-vs-orphaned-claim]].
- **Duplicate instance**: two processes claim the same `instanceId` and race each
  other. Fixed in code with a startup liveness check; see
  [[Runbooks/duplicate-instance]] for the real incident this came from.
