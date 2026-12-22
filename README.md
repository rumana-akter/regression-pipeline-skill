# regression-pipeline (Claude Code skill)

Give Claude a list of automated Playwright test cases and it builds an Azure Pipelines regression pipeline
for them, with a result card in a Microsoft Teams channel.

```
create a pipeline for TC101-TC118 and checkout.spec.ts, dev and stage, post to the QA results channel
```

What you get:

- the cases tagged with one suite tag (`@<suite>-regression`)
- `azure-pipelines-<suite>.yml`: manual run (schedule optional), environment and spec dropdowns, fail-fast
  secret check, headless run, cleanup step, JUnit + Allure + HTML report + failure screenshots
- a Teams card after each run (pass/fail counts, failed tests, link to the run), or only on failure
- validation: `--list` count, type check, YAML compile through the Azure DevOps preview API, one real run
- a draft PR, a draft setup request for whoever creates pipeline definitions, and a draft announcement

It stops for your OK before every commit, push, PR, shared-environment run and message.

## Install

Copy this folder to `~/.claude/skills/regression-pipeline/` (all projects) or `<repo>/.claude/skills/regression-pipeline/`
(one project). On first use it detects your setup and writes `qa/pipeline-profile.md`; review that file once.

## Needs

- Playwright tests in a Node project
- Azure Pipelines, with someone who can create pipelines and variable groups
- For the YAML compile check: Azure CLI login (`az login`) or a PAT with Build read
- A Teams channel webhook from the Workflows app ("Send webhook alerts to a channel"), stored as a secret
  pipeline variable

## Files

| File | What it is |
|---|---|
| `SKILL.md` | the workflow and rules |
| `references/pipeline-template.yml` | the pipeline layout with `<<PLACEHOLDERS>>` |
| `references/teams-notification.md` | webhook setup and the Teams card step |
| `references/checklist.md` | validation steps and gotchas |
| `references/messages.md` | setup request, announcement, summary |
| `references/profile-template.md` | per-project settings |
