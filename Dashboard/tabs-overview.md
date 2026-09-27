---
category: Dashboard
type: reference
---
# Dashboard tabs overview

Every tab in the real dashboard nav, sourced directly from `CORE_TABS` in
agent-manager's own `templates/index.html` (2026-09-27) -- not paraphrased, this is what
each tab's own tooltip actually says. Job Status is a nested group of six sub-tabs,
listed separately below.

| Tab | What it's for |
|---|---|
| 📁 Project | Pick the target repo and grep dirs, then start, stop, or force-stop the pipeline against it and watch its live run status. |
| 👷 Workers | See every running agent instance across the local-model and reasoning lanes, with per-instance status and model selection. |
| 🖥️ Hardware | Live CPU/RAM/disk/GPU utilization, VRAM used vs total, and CPU/GPU temperature vs their 24h rolling average, with a temperature history graph. |
| 🧠 Models | Configure which models are used for each pipeline stage, review implement-pass quality and usage stats, and run reasoning benchmarks. |
| 📋 Job List | Turn individual job types on or off for the pipeline, independent of which project is currently targeted -- plus live per-stage counts and behavior flags for every registered source, read straight off the source registry and the queue so they can never drift out of sync. |
| 🧩 Plugins | Enable or disable the `AGENT_MANAGER_REGISTER_PATH` plugins the manager works on, and register a new one by its `register.js` path. Changes take effect on the next task (the pipeline is restarted if running). See [[Plugins/plugin-api-overview]]. |
| 🔭 Scouted Repos | Browse repos the scouting pass has found, with enough detail to decide whether to deep-dive or queue them for work. |
| 🔍 Discovery | Watch the architecture-discovery job work through the project's code communities, and read the candidate write-ups it has produced. |
| 💭 Brain Dump | Capture quick unstructured notes and browse Second Brain files without disturbing the rest of the dashboard. Human notes only -- see Filed Findings for anything a pipeline sweep raised on its own. |
| 🗂️ Filed Findings | Every finding a pipeline sweep raised on its own -- side-findings, debrief follow-ups, concept research, review/audit findings -- split out of Brain Dump so a human note never gets crowded out by machine-filed volume. |
| 🧹 Hygiene | How much hygiene work is waiting for the active project, read-only: scanner flags not yet tasked, candidates (waiting, stuck, awaiting your merge), tasks in flight, and a rough estimate of the model time to clear it. |
| 🔬 Concepts | Track named concepts that get research-fork treatment -- a running audit log of research and build work per concept, plus a self-reported (unverified) built-from-scratch vs adapted tally. |
| 🕒 Time Tracking | Review how much time the pipeline has spent per job, stage, or project. |
| ⚡ TokenFold Savings | See how many tokens the TokenFold compression proxy has saved across all pipeline model calls, broken down per model. |
| 🎨 PromptForge / 🎬 AdForge / 📝 ScriptForge | Standalone companion apps (ComfyUI image generation, ad-pipeline orchestration, ad-script generation) embedded as iframe tabs, each its own independently-started local server. |
| 🌿 Unmerged Branches | List branches the pipeline has created that have not yet been merged, so nothing gets lost or forgotten. |
| 📌 Adhoc Tasks | Every adhoc task in one place, with which queue state it currently sits in -- cuts across the whole Job Status group instead of checking each state tab by hand. |
| 📖 WikiForge tabs | This wiki. Two spaces: 📓 SecondBrain (the operator's own notes vault) and 📖 Agent Manager Wiki (this repo) -- deliberately separate, since a personal notes vault and Agent Manager's own reference material answer different questions. |

## Job Status (nested group)

| Sub-tab | What it's for |
|---|---|
| ⏳ Pending | Jobs queued and waiting for an agent to pick them up. |
| ✍️ Drafting | Jobs where an agent is currently writing the initial implementation. |
| 👀 Review | Jobs with a draft implementation waiting on review before they can proceed. |
| ✅ Approved | Jobs that passed review and are approved to move forward. |
| 🚫 Blocked | Jobs that cannot proceed until something outside the pipeline is resolved. |
| ⚠ Needs Clarification | Jobs paused because the agent needs a human decision or missing information before it can continue. |
| 🗑 Awaiting Confirm | Delete batches and forensics reports pending a confirm/deny call. Auto-reviewed each watchdog tick; only cases the automated review couldn't decide wait for you here. |
| 🧭 Hub Tasks | Decomposed parent tasks that stay alive as a hub, tracking their sub-tasks on a checklist until all are done. Sort by priority or by name; the sort also drives which hub's sub-tasks workers claim next. |
| 🏁 Done | Jobs that have completed the full pipeline. |

These six-plus-two rows mirror `queue/*/` directly off disk -- one row per task, click any
row for its full detail (plan/implement text, blocked reason, pushed branch). See
[[Pipeline/task-lifecycle]] for how a task moves between these states.
