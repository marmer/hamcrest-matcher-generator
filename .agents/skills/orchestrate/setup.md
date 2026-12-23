# Set up or update the profile

The profile records which models may do what. Limits are written once; model tables belong to a **harness** (OpenCode, Claude Code, Copilot CLI, …) and are written once per harness.

There are two profiles in the same format: a global one, `~/.agents/orchestrate/models.md`, for every project without its own, and a project's own, `docs/agents/models.md`, which replaces the global one there completely.

Enter at the step that fits:

- **No profile at all**: all steps.
- **The user wants a project profile**: all steps, with the global one as the proposal.
- **The profile that applies has no table for this harness**: steps 1, 4 and 5; the limits stand. Map this harness's provider and model names to those in the limits have the user confirm the mapping, and save it under the harness's heading. For a provider without an entry, do steps 2 and 3 as well.
- **Update requested**: all steps, with the current profile as the proposal. Changing the global one affects every project that uses it; when the change concerns only this project, offer a project profile instead. Name what is new, gone, or placed differently at today's prices.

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

- **Ceiling**: the strongest model that may ever be used.
- **Release line**: the strongest model and effort that run without asking.

Done when every permitted provider has a confirmed ceiling and release line, or `none`.

## 4. Propose ranking, classes and runs

Get today's prices for the permitted models up to the ceiling: from the harness, else from the provider's price page. For models still without a price, ask the user in one question whether they are paid per token, covered by a subscription, or local; a missing price does not mean free. Prices serve this one evaluation and stay out of the profile.

Then put one complete proposal to the user, as the tables in [Format](#format):

- **Ranking**: weakest to strongest, each with the effort range it may use. A model costing more than a stronger one drops out, unless a level needs it.
- **Classes**: per class the cheapest model likely to manage it, with the lowest effort in its range likely to manage it. `mechanical` starts on the cheapest capable model. The same model may serve several classes. Add an alternative where a kind of task suits another model better.
- **Runs**: how often a model may try before the next stronger one takes over. Default 1; 2 when the next model is clearly more expensive (about 3 times); 3 when it is far more expensive (about 10 times); the third run is then used for short subtasks only. For subscription and local models propose 2, and for the strongest or only model at least 2, so that its higher effort gets used.

Compare the price of a finished task, not of a token: high effort on a cheap model can cost more than low effort on the next one, and every miss also costs a verification and waiting time.

Check every class against every level the project uses: the start model or an alternative must be permitted. Name each gap and let the user decide; write `ask` where it stays open.

Done when the user has confirmed the whole proposal.

## 5. Save

A profile that already exists is updated where it is. For a new one, ask where it belongs:

- **Global**: applies to every project without its own profile. Leave out paths of single projects.
- **Project**: applies here only. Ask whether it is committed or stays local; provider names can be internal, so recommend local for a public repo. For local, write it in the main worktree and add it to `info/exclude` under `git rev-parse --git-common-dir`.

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
| cloud-b | small-model | small-model#high |
| local | none | none |

## Harness: OpenCode

Silent fallback: unknown
Names in the limits: vendor-a = cloud-a

| Ranking, weakest first | Effort | Runs |
|---|---|---|
| local/tiny | low–high | 2 |
| cloud-a/small-model | medium–high | 3 |
| cloud-a/medium-model | low–medium | 2 |

| Class | Start | Alternatives |
|---|---|---|
| mechanical | cloud-a/small-model#medium | confidential: local/tiny#low |
| judgement | cloud-a/medium-model#low | confidential: ask |
| verify | cloud-a/small-model#medium | confidential: local/tiny#medium |
| sub-orchestrator | cloud-a/medium-model#low | confidential: ask |
```

## Harnesses

Harnesses change; where the running one differs from these notes, trust what it shows.

- **OpenCode**: the `opencode.models` tool lists models, variants and prices, and `opencode models` does on the shell. The subagent tool takes `provider/model#variant`, across providers. Silent fallback: undocumented here; look for evidence.
- **Claude Code**: the subagent tool takes a model alias (`haiku`, `sonnet`, …) per call. Effort per call needs version 2.1.292 or later; before that, it comes from the `effort` field of an agent definition. Silent fallback: yes, when an `availableModels` allowlist blocks the model; `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` and `CLAUDE_CODE_EFFORT_LEVEL` override your choice. `/tasks` shows the model that runs.
- **Copilot CLI**: `/subagents` shows and sets model and effort per agent. Silent fallback: yes, to the session's model, unless the agent definition requires its model (`model-policy: required`). With the session on `Auto`, subagents inherit the resolved model, so have the user pick a fixed one.
- **Any other**: look in its documentation for the model list, the per-subagent settings and the behaviour when a model is unavailable. Record what you cannot establish as `unknown`.
