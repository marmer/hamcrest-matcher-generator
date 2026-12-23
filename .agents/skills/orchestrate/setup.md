# Set up or update the profile

The profile records which models may do what. Limits are written once; tiers and classes belong to a **harness** (OpenCode, Claude Code, Copilot CLI, …) and are written once per harness.

The files listed under "Load the profile" in [SKILL.md](SKILL.md) share one [format](#format); one of the user's own may hold only a table or only limits.

Enter at the step that fits:

- **No base**: all steps.
- **Own rules for this project**: all steps, with the global profile as the proposal.
- **No table for this harness, or a class is not served**: steps 1, 4 and 5, for the missing part only; the limits stand. Start from the table in use and take proposals from the global one. Map this harness's provider and model names to those in the limits and have the user confirm the mapping. For a provider without an entry in the limits, do steps 2 and 3 as well; committed rules stay as binding as they are.
- **Update requested**: all steps, with the current profile as the proposal. Over committed rules, ask whether the change is for this user or for everyone. Changing the global one affects every project that uses it; when the change concerns only this project, offer own rules instead. Name what is new, gone, or placed differently at today's prices.

## Is the global profile enough?

Ask once, showing its default level, permitted providers and ceiling. Where the project's own rules (`AGENTS.md` and the like) demand something about confidentiality, providers or models that it does not meet, name the conflict and recommend own rules.

- **It is enough**: add `<project>` to its "Confirmed for" list. The project stays untouched, so other developers are not bothered.
- **Own rules**: enter the setup above.

Done when the project is listed or its own rules are saved.

## 1. Take stock

List the models this harness can give to a subagent, with their effort levels (also called variant, thinking or reasoning). Effort levels differ per model; use only those listed. Establish whether the harness silently replaces an unavailable model; without evidence, record `unknown`. See [Harnesses](#harnesses) for where to look.

Done when every provider, its models with their effort levels, and the fallback behaviour are known.

## 2. Agree on confidentiality

Show the providers and ask, in one round:

- Which providers or models may see `public`, `internal` and `confidential` material?
- Which level is the default?
- Which paths or topics are stricter?

Propose answers from an existing profile and from the project's own rules. Permission is the user's to give: list a provider only where they confirmed it.

Done when every provider is assigned to levels or excluded, and the default level is confirmed.

## 3. Agree on the limits

Ask per permitted provider:

- **Ceiling**: the strongest model (or tier) that may ever be used.
- **Release line**: the strongest model (or tier) and effort that run without asking.

Done when every permitted provider has a confirmed ceiling and release line, or `none`.

## 4. Propose tiers, classes and runs

Get today's prices for the permitted models up to the ceiling: from the harness, else from the provider's price page. For models still without a price, ask the user in one question whether they are paid per token, covered by a subscription, or local; a missing price does not mean free. Prices serve this one evaluation and stay out of the profile.

Then put one complete proposal to the user, as the tables in [Format](#format):

- **Tiers**, weakest first: group the permitted models by strength, under any names. Within a tier, the user's cheaper one comes first (subscription, local or lower price). Each tier has an effort range and runs. A model costing more than a stronger one drops out, unless a level needs it. Have the user confirm the grouping.
- **Classes**: per class the weakest tier likely to manage it, with the lowest effort in its range likely to manage it. `mechanical` starts on the weakest capable tier. Several classes may share a tier. Add an alternative (tier or model) where a kind of task or a level suits another better.
- **Runs**: how often a tier may try before the next stronger one takes over. Default 1; 2 when the next tier is clearly more expensive (about 3 times); 3 when it is far more expensive (about 10 times); the third run is then used for short subtasks only. For subscription and local models propose 2, and for the strongest or only tier at least 2, so that its higher effort gets used.

Compare the price of a finished task, not of a token: high effort on a cheap model can cost more than low effort on the next one, and every miss also costs a verification and waiting time.

Check every class against every level the project uses: the start tier or an alternative must hold a permitted model. Name each gap and let the user decide; write `ask` where it stays open.

Done when the user has confirmed the whole proposal.

## 5. Save

A table is always saved whole: to change a part, such as a replaced model, copy the table in use and change the copy. Where a change goes:

- **Under committed rules**: into the user's file for this project (2). It goes into the committed file only when the user wants it for everyone.
- **Otherwise**: limits into the base; a table into file 2 where that exists, else into the global file.

For new rules, let the user choose:

- **Global** (`~/.agents/orchestrate/models.md`): every project without rules of its own. Add this project to "Confirmed for". Offered when no base exists and this project has no stricter paths of its own; with such paths it gets its own file.
- **This project, this user** (`~/.agents/orchestrate/projects/<project>.md`).
- **This project, everyone** (`docs/agents/models.md`): write it and offer to commit. For a public repo, point out that provider names can be internal.

**Loosening** the global profile (a provider permitted for more, a limit raised, a lower default level, a stricter path dropped) empties "Confirmed for", apart from the current project. Tightening it, or changing models, tiers, effort or runs, keeps the list.

**Saving for everyone** while the user has a file 2 for this project: offer to remove or adapt it, so that it does not override what was just agreed.

Done when the file is written and the user knows its path. Return to "Load the profile" in [SKILL.md](SKILL.md).

## Format

All names and values below are examples.

```markdown
# Model profile

Read by the `orchestrate` skill. To change it, ask for a profile update.

## Confidentiality

Default level: internal

| Level | Permitted |
|---|---|
| public | cloud-a, cloud-b, local |
| internal | cloud-a, local |
| confidential | local |

Stricter: `customers/**` confidential; contracts confidential

## Limits

| Provider | Ceiling | Release line |
|---|---|---|
| cloud-a | medium-model | medium-model#medium |
| cloud-b | mini-model | mini-model#high |
| local | none | none |

## Confirmed for

Global profile only. Empty this list when you loosen the profile.

- github.com-example-org-example-repo

## Harness: OpenCode

Silent fallback: unknown
Names in the limits: vendor-a = cloud-a

| Tier, weakest first | Models, preferred first | Effort | Runs |
|---|---|---|---|
| tiny | local/tiny | low–high | 2 |
| small | vendor-a/small-model, cloud-b/mini-model | medium–high | 3 |
| medium | vendor-a/medium-model | low–medium | 2 |

| Class | Start | Alternatives |
|---|---|---|
| mechanical | small#medium | confidential: tiny#low |
| judgement | medium#low | confidential: ask |
| verify | small#medium | confidential: tiny#medium |
| sub-orchestrator | medium#low | confidential: ask |
```

## Harnesses

Harnesses change; where the running one differs from these notes, trust what it shows.

- **OpenCode**: the `opencode.models` tool lists models, variants and prices, and `opencode models` does on the shell. The subagent tool takes `provider/model#variant`, across providers. Silent fallback: undocumented here; look for evidence.
- **Claude Code**: the subagent tool takes a model alias (`haiku`, `sonnet`, …) per call. Effort per call needs version 2.1.292 or later; before that, it comes from the `effort` field of an agent definition. Silent fallback: yes, when an `availableModels` allowlist blocks the model; `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` and `CLAUDE_CODE_EFFORT_LEVEL` override your choice. `/tasks` shows the model that runs.
- **Copilot CLI**: `/subagents` shows and sets model and effort per agent. Silent fallback: yes, to the session's model, unless the agent definition requires its model (`model-policy: required`). With the session on `Auto`, subagents inherit the resolved model, so have the user pick a fixed one.
- **Any other**: look in its documentation for the model list, the per-subagent settings and the behaviour when a model is unavailable. Record what you cannot establish as `unknown`.
