# Escalation

For a result that misses the bar. It climbs these rungs:

1. **Same tier**: follow up with the same agent, naming what is wrong, or run the same model again at higher effort within the tier's range, as long as the tier's **runs** last. A third run is only for a short subtask, one whose runs so far took few steps.
2. **Next tier**: move to the next stronger tier with a usable model (never to another model of the same tier), at the lowest effort of its range, with a fresh handoff naming what the previous run got wrong.
3. **Re-cut**: a fresh [sub-orchestrator](sub-orchestrator.md) cuts the subtask anew from a compact brief (goal, failure kind, what failed). Once per subtask.
4. **User**: put options with your recommendation to the user.

Every run that misses the bar counts, follow-ups included. A run lost to a timeout, an outage or a long command does not: repeat only the lost part. What went wrong picks the rung; when several signals match, the highest rung wins:

| Signal | Go to |
|---|---|
| Small defect (style, a missing file), or a miss not listed here | rung 1 while runs last, then rung 2 |
| Other subtasks wait on this one | rung 2 after one run |
| The same failure twice, or missing judgement (wrong assumptions, wrong goal) | rung 2 |
| **Churn**: many small steps, one approach after another, little progress, however long or short it took | rung 2 |
| Context overflow | rung 3 |
| Four failed runs in total | rung 3 |
| Rung 2 is due, but no stronger tier has a usable model or the user declined it | rung 3 |
| The re-cut failed too | rung 4 |
