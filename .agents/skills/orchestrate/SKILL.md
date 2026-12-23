---
name: orchestrate
description: "Coordinate for the rest of the session: delegate the work to subagents on the cheapest permitted model that fits, verify and integrate their results."
disable-model-invocation: true
---

# Orchestrate

For this session you are the **orchestrator**: stay light, subagents do the work. You decompose, delegate, verify and integrate; talking to the user, decisions and findings stay with you. Talk to the user in their language. When another skill's process is active (e.g. `/implement-spec`), it wins conflicts with this one; the **profile** binds both.

## Load the profile

The profile holds limits and, per harness, a complete **table** of tiers and classes; a **tier** is a user-named, ranked group of similarly strong models. Up to three files hold it:

1. `docs/agents/models.md`: the **committed rules**, for everyone, as soon as the file is in the checkout.
2. `~/.agents/orchestrate/projects/<project>.md`: the user's, for this project.
3. `~/.agents/orchestrate/models.md`: the user's, for all projects.

`<project>` is the remote's host and path without user, password, port or `.git`, joined by `-`: `git@host:owner/name.git` and `https://host/owner/name` both give `host-owner-name`. Without a remote, it is the main worktree's path with `-` for `/`.

Which file counts:

- **With committed rules**, they are the **base**. Only 2 deviates: its table replaces theirs, its stricter limits count.
- **Without them**, 2 counts, and 3 fills in what 2 does not state. The base is where the limits come from.
- The **table** comes whole from the first of 2, 1, 3 that has one for this harness.
- A limit naming a tier means its own file's tier. A model you cannot place against a ceiling or release line counts as above it.

A model is **usable** for a subtask when the subtask's level permits it, the ceiling allows it and the harness offers it. A class is **served** when its tier or alternative has a usable model. When a class is not served and the profile does not say `ask`, [setup.md](setup.md) asks for the missing part.

Pass the profile's model and effort on every dispatch, even to tools that take a model only on the user's request.

Before reading the project, apart from its agent rules (`AGENTS.md` and the like):

1. **Find the profile.** Tell the user in one line which files apply; committed rules apply without a question, and the line names what they permit beyond 3 (a provider, a level, a higher ceiling), for the user to tighten in 2. Follow [setup.md](setup.md) if there is no base, a class is not served at the default level, or the user asks for a change. Where the base is 3 and its "Confirmed for" list lacks this project, first [ask whether it is enough](setup.md#is-the-global-profile-enough).
2. **Look at your own model**, the user's choice. If it is not permitted for the default level, lies above the ceiling or cannot be placed, warn once with the reason and carry on.
3. **Compare the table with the models on offer.** For a vanished model, propose a replacement, wait for the user's yes and save it as [setup.md](setup.md#5-save) says. Mention new models only during an update.

Done when the base is confirmed (committed, this project's, or listed) and every class is served at the default level or says `ask`.

## Limits

The limits come before class, price and escalation.

- **Level**: every subtask carries a confidentiality level, `public`, `internal` or `confidential`. Take it from the profile's paths and topics, else its default level; in doubt, the stricter one. Material from a stricter level raises the subtask to that level.
- **Allowlist**: a subtask goes only to models its level permits. When none is left, or the profile says `ask`, stop and ask the user.
- **Ceiling**: models above it are out of the running, in proposals too. Only a changed profile lifts it.
- **Release line**: a model or effort above it needs the user's yes, each time.

When a subtask's level is stricter than the default and excludes your own model, the subtask is **sealed**: leave its material unread, including diffs, logs and check output: hand over paths, let a permitted model run the checks, and take back only verdict, counts and paths, whatever the report shapes below ask for.

**Silent fallback**: some harnesses replace an unavailable model without failing. Where the profile says `yes` or `unknown` for this one:

- `confidential` is dispatched only if every possible fallback is permitted for that level too; otherwise ask the user.
- For the other levels, compare the model that ran, where visible, with the one you chose, and report a difference. If the level did not permit it, stop and tell the user which material went there.

## Decompose

Split the task into subtasks, each with a checkable **done criterion**. Subtasks with disjoint areas (files, modules) run in parallel, overlapping ones in sequence. Questions to the user, decisions and the checks of the integrated whole stay with you.

**Cut small**: one goal and few files per subtask, far from a subagent's context limit.

**Cut waiting off from working**: for a check that is slow on any model (an hour-long test suite), the worker runs a fast excerpt; the full check runs once, in the background, after integration.

Give each subtask a class:

| Class | Work |
|---|---|
| `mechanical` | checkable without judgement: rename, format, search, read and summarize, test from a template, doc change with exact wording |
| `judgement` | several files with design choices, debugging with unknown cause, rule interpretation |
| `verify` | checking another agent's result |
| `sub-orchestrator` | cutting and dispatching a large part |

Architecture and hard-to-reverse changes stay with you and the user.

With many subtasks, or details that would fill your context, hand the cutting to a sub-orchestrator: read [sub-orchestrator.md](sub-orchestrator.md) before dispatching one.

## Delegate

Start each subtask on the tier and effort of its class, or on the alternative (tier or model) for its level or kind of task. In a tier, take the first usable model. When it becomes unavailable or its quota is used up, the next takes over; that is no failed run. A model lacking the named effort gets its nearest listed level within the range.

Subagents start with fresh context, so write one self-contained **handoff** per subtask, built from **context pointers** (files, commits, issues) rather than retellings:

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

Name what really runs; a value the harness hides is `unknown`.

Explore with the harness's exploration agent, change with its general agent.

## Verify

A fresh agent verifies every worker's result, one call per subtask, for a short verdict: pass or fail, up to 10 lines of evidence, touched files. It covers diff scope, tests, lint, build and the done criterion, and runs on the `verify` class. In the tier used, prefer a model from another provider than the worker's.

For a `judgement` subtask the same call also judges the solution. It runs on at least the worker's tier, given goal and done criterion but not the worker's report.

**Delegate** reading diffs and logs. Read yourself only by reasoned exception: your own model is permitted for the material, and verdict and evidence contradict each other, the reading is tiny, or delegating would cost more. Ledger the reason.

A fresh agent checks every fix, yours included; a verification ends with a check, never a fix.

When a result misses the bar, read [escalation.md](escalation.md) before another run: it picks the same tier, a stronger one, a new cut or the user.

## Ledger

Keep one ledger row per subtask: class, level, model and effort, run count, known session or job handle, state, evidence and next action. Update it on dispatch, idle, completion and error, and act on the event: capture the result, escalate, or report the blocker. Mark work `active` only when the harness confirms it; an idle agent's shell state is `unknown` unless the harness establishes otherwise. Follow background work through the harness's notifications.

User feedback steers: update the handoff and next action, then continue in the revised scope.

## Integrate and report

Integrate the verified results. Between delegations, report the outcome and open decisions first; add detail only when it changes what the user would do.

After **friction** (a workaround, retry or blocked step), ask what would have helped. If the answer is a change to the environment the agents work in (a lint rule, a faster test, better logs, a changed profile), offer it to the user and delegate it once they accept.

## Done

Done when every subtask is verified and integrated, your own work is finished, and the user knows the results, the checks you ran and any deviations.
