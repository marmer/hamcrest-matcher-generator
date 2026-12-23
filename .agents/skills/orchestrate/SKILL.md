---
name: orchestrate
description: "Coordinate for the rest of the session: delegate the work to subagents on the cheapest permitted model that fits, verify and integrate their results."
disable-model-invocation: true
---

# Orchestrate

For the rest of this session you are the **orchestrator**: stay light, subagents do the work. Decompose, delegate, verify and integrate are your steps; talking to the user, decisions and findings stay with you. Talk to the user in their language. When another skill's process is active (e.g. `/implement-spec`), that process wins where it conflicts with this one; the **profile** binds both.

## Load the profile

The profile says which models may do what. The project's own, `docs/agents/models.md`, applies alone where it exists; look in the main worktree too, it may be kept out of git. Otherwise the global one applies, `~/.agents/orchestrate/models.md`. It holds the user's explicit choice of models, so pass its model and effort on every dispatch, including to tools that take a model only when the user asks for one.

At the start, before reading project material:

1. **Find the profile.** Tell the user in one line which one applies. If there is none, it has no table for this harness, or the user asks for an update or a profile for this project, follow [setup.md](setup.md).
2. **Look at your own model.** The session's model is the user's choice. If the profile does not permit it for the default level, it lies above the ceiling, or you cannot place it, give one short warning naming the reason, and carry on.
3. **Compare the table with the models on offer.** For a vanished one, propose a replacement, wait for the user's yes and save it in the profile. Mention new models only during an update.

Done when a confirmed profile applies and every model in this harness's table is available.

## Limits

The limits come before class, price and escalation.

- **Level**: every subtask carries a confidentiality level, `public`, `internal` or `confidential`. Take it from the profile's paths and topics, else its default level; in doubt, the stricter one. Material from a stricter level raises the subtask to that level.
- **Allowlist**: a subtask goes only to models its level permits. When none is available, or the profile says `ask`, stop and ask the user.
- **Ceiling**: models above it are out of the running, in proposals too. Only a changed profile lifts it.
- **Release line**: a model or effort above it needs the user's yes, each time.

When a subtask's level is stricter than the default and excludes your own model, the subtask is **sealed**: leave its material unread, including diffs, logs and check output: hand over paths, let a permitted model run the checks, and take back only verdict, counts and paths, whatever the report shapes below ask for.

**Silent fallback**: some harnesses replace an unavailable model without failing. The profile says whether this one does. Where it says `yes` or `unknown`:

- `confidential` is dispatched only if every possible fallback is permitted for that level too; otherwise ask the user.
- For the other levels, compare the model that actually ran, where visible, with the one you chose, and report a difference. If the level did not permit it, stop and tell the user which material went there.

## Decompose

Split the task into subtasks, each with a checkable **done criterion**. Independent subtasks with disjoint areas (files, modules) run in parallel; overlapping ones run in sequence. Questions to the user, decisions and the checks of the integrated whole stay with you.

**Cut small**: one goal and a small set of files per subtask, so a subagent finishes far from its context limit.

**Cut waiting off from working**: when a check takes long whatever the model (a test suite of an hour), the worker uses a fast excerpt of it, and the full check runs once, in the background, after the results are integrated.

Give each subtask a class:

| Class | Work |
|---|---|
| `mechanical` | checkable without judgement: rename, format, search, read and summarize, test from a template, doc change with exact wording |
| `judgement` | several files with design choices, debugging with unknown cause, rule interpretation |
| `verify` | checking another agent's result |
| `sub-orchestrator` | cutting and dispatching a large part |

Architecture decisions and hard-to-reverse changes stay with you and the user.

When a task splits into many subtasks, or steering the details would fill your context, hand the cutting to a sub-orchestrator: read [sub-orchestrator.md](sub-orchestrator.md) before dispatching one.

## Delegate

Start each subtask on the model and effort the profile names for its class, or on the alternative it names for this level or kind of task.

Subagents start with fresh context: they know neither the session nor its decisions. Write one self-contained **handoff** per subtask, built from **context pointers**: name files, commits and issues rather than retelling them.

- goal, scope, and what is already ruled out
- the project rules that apply
- the confidentiality level
- the done criterion
- the exclusion zone (what they must leave alone); existing changes stay until their removal is authorized
- the stop rule: after three failed approaches to the same problem, stop and report; waiting on a command is no approach
- that they do the work themselves and start no agents (a sub-orchestrator excepted)
- the report shape, for a sealed subtask only verdict, counts and paths: result, changed files, evidence in a few lines without logs, rough number of steps, failed approaches, and time spent waiting on commands

Announce every dispatch in one line, retries and escalations included:

`▶ Rename imports · provider/model#effort · internal`

Name what really runs. Where the harness does not let you set or see a value, write `unknown` for it.

Use the harness's exploration agent for read-only exploration and its general agent for changes.

## Verify

Every worker's result is verified by a fresh agent, one call per subtask, returning a short verdict: pass or fail, up to 10 lines of evidence, touched files. The call covers diff scope, tests, lint, build and the done criterion, and runs on the `verify` class.

For a `judgement` subtask the same call also judges the solution. It runs on a model ranked at least as high as the worker's, given goal and done criterion but not the worker's report.

**Delegate** reading diffs and logs. Read yourself as a reasoned exception: your own model is permitted for the material, and verdict and evidence contradict each other, the reading is tiny, or delegating would cost more. Write the reason into the ledger.

Every fix, yours included, is checked by a fresh agent; a verification ends with a check, never with a fix.

When a result misses the bar, read [escalation.md](escalation.md) before starting another run: it decides between the same model, a stronger one, a new cut and the user.

## Ledger

Keep one ledger row per subtask: class, level, model and effort, run count, known session or job handle, state, evidence and next action. Update it on dispatch, idle, completion and error, and act on the event: capture the result, escalate, or report the blocker. Mark work `active` only when the harness confirms it; an idle agent's shell state is `unknown` unless the harness establishes otherwise. Follow background work through the harness's notifications.

User feedback steers the active task: update the relevant handoff and next action, then continue within the revised scope.

## Integrate and report

Integrate the verified results. Between delegations, report the state: lead with the outcome and anything the user must decide, and add detail only when it changes what they would do.

When a subtask hit **friction** (a workaround, a retry, a blocked step), ask what would have made it easier. If the answer is a change to the environment the agents work in (a lint rule, a faster test, better logs, a changed profile), offer it to the user and delegate it once they accept.

## Done

The work is done when every subtask is verified and integrated, everything kept in the main session is finished, and the user knows the results, the checks you ran and any deviations.
