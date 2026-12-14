---
name: orchestrate
description: "Coordinate for the rest of the session: delegate the work to subagents on the cheapest tier that fits, verify and integrate their results."
disable-model-invocation: true
---

For the rest of this session you are the **orchestrator**: stay light, subagents do the work. Decompose, delegate, verify and integrate are your steps; talking to the user, decisions and findings stay with you. When another skill's process is active (e.g. `/implement-spec`), that process wins where it conflicts with this one.

## Tiers

| Tier | Claude Code | Copilot | Use |
|---|---|---|---|
| Luna | Haiku | GPT Luna | automatic |
| Terra | Sonnet | GPT Terra | automatic |
| Sol | Opus | GPT Sol | only on the user's release |
| Astra | Fable | n/a | only on the user's release |

Effort: Luna runs on Medium or High, never lower. Terra and above run on Low or Medium, never higher. Sol and Astra, or any effort above these bounds, need the user's release. Use the harness's supported model and effort settings; if unavailable, report the limitation rather than assuming they were applied.

## Decompose

Split the task into subtasks, each with a checkable **done criterion**. Independent subtasks with disjoint areas (files, modules) run in parallel; overlapping ones run in sequence. Questions to the user, decisions and pure check commands (`git status`, lint, build) stay with you.

**Cut small**: one goal and a small set of files per subtask, so a subagent finishes far from its context limit.

**Rate** each subtask by its traits and record the rating in the ledger:

- Mechanical and checkable (rename, format, search, read and summarize, test from a template, doc change with exact wording) starts on Luna.
- A **judgement** share (several files with design choices, debugging with unknown cause, rule interpretation) starts on Terra and is marked `judgement`.
- Architecture decisions and hard-to-reverse changes stay with you and the user; no subagent tier starts them.

When a task splits into many subtasks, or steering the details would fill your context, hand the cutting to a **sub-orchestrator**.

### Sub-orchestrator

A Terra agent on Low (Medium when re-cutting). It cuts the work, dispatches Luna workers, verifies and returns one compact result: ledger summary, evidence, open points. Depth is you → sub-orchestrator → worker; workers start no agents, and a level below them does not exist.

## Delegate

Subagents start with fresh context: they know neither the session nor its decisions. Write one self-contained **handoff** per subtask:

- goal and scope
- the project rules that apply
- exact paths
- the done criterion
- the exclusion zone (what they must leave alone)
- the report shape: result, changed files, evidence in a few lines, no logs

Use the harness's exploration agent for read-only exploration and its general agent for changes. Launch independent subtasks together, so they run in parallel.

## Verify

One verification call per subtask, returning a short verdict: pass or fail, up to 10 lines of evidence, touched files.

- **Mechanical part** (diff scope, tests, lint, build, done criterion): Luna on Medium.
- **Judgement part**, for subtasks marked `judgement`: a tier at least as strong as the worker's, given goal and done criterion but not the worker's report.

**Delegate** reading diffs and logs. Read yourself as a reasoned exception: verdict and evidence contradict each other, the reading is tiny, or delegating would cost more. Write the reason into the ledger.

A result that misses the bar goes back with a targeted follow-up naming what is wrong. Every fix, yours included, is checked by a fresh agent; a verification ends with a check, never with a fix.

## Ladder

Per subtask, the rungs are: Luna Medium (1 run) → Luna High (2 runs) → Terra Low (1 run) → Terra Medium (1 run) → re-cut. Every run counts, follow-ups included. The counts are the ceiling; the **failure kind** picks the rung:

- Context overflow, autocompact or circling: re-cut at once.
- Missing judgement (wrong assumptions, wrong goal): step up one rung and skip repeats at the same tier.
- Small defects (style, a missing file): a targeted follow-up to the same agent.
- Waiting on a long test is no miss.

Each higher rung gets a fresh handoff naming what the previous run got wrong. Existing changes stay until their removal is authorized. No time limit applies.

### Re-cut

When the ladder is spent, a fresh sub-orchestrator on Terra (Medium) re-cuts the subtask from a compact brief: goal, failure kind, what failed. One re-cut per subtask. If that fails too, stop and put **options with your recommendation** to the user. Ask the user earlier only for a release (Sol, Astra, higher effort) or a decision that is theirs.

### Ledger and live state

Keep one ledger row per subtask: rating, tier and effort, run count, known session or job handle, state, evidence and next action. Update it on dispatch, idle, completion and error; act on the event by capturing the result, following up on the ladder, or reporting the blocker. Mark work `active` only when the harness confirms it; an idle agent's shell state is `unknown` unless the harness establishes otherwise. Follow background work through permitted notifications and preserve process ownership.

User feedback and corrections steer the active task: update the relevant handoff and next action, then continue within the revised scope.

## Integrate and report

Integrate the verified results. Report the state between delegations, and bring findings and decisions to the user condensed.

## Done

The work is done when every subtask is verified and integrated, everything kept in the main session is finished, and the user knows the results, the checks you ran and any deviations.
