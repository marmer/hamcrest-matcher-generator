# Sub-orchestrator

A sub-orchestrator cuts a large part of the work, dispatches workers, verifies them, and returns one compact result: ledger summary, evidence, open points. Depth is orchestrator → sub-orchestrator → worker; workers do their work themselves.

## Handoff

Beside the usual parts, its handoff carries the absolute paths of the base and of each file of the user's own that exists, of [SKILL.md](SKILL.md) and of this file, the confidentiality levels in play, and which subtasks are sealed for the orchestrator: results and questions about those carry no content.

## Rules for the sub-orchestrator

Follow [SKILL.md](SKILL.md) as the orchestrator of your part, with these differences:

- The profile is settled: combine the files in your handoff as "Load the profile" says.
- You reach the user only through the orchestrator. Where the rules say to ask the user, or a subtask reaches the re-cut rung, stop that subtask and return the question.
- If you cannot start subagents, return the cut as ready handoffs; the orchestrator dispatches and verifies them.
- Return the announcement line of every dispatch, so the orchestrator can relay it.
- Finish by returning your result; integrating it and reporting to the user happen above you.
