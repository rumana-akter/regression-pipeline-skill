---
name: regression-pipeline
description: Builds an Azure Pipelines YAML pipeline that runs a chosen set of Playwright regression test cases and posts the result to a Microsoft Teams channel. Give it the test cases (case ids, spec files, a folder or a tag), the environments and the Teams channel; it tags the cases, writes the pipeline YAML in the house style (fail-fast secret check, headless run, cleanup step, JUnit + Allure + HTML report + failure screenshots, Teams result card), validates it, opens the PR, and drafts the setup request for whoever creates pipeline definitions and the announcement message. Use when the user asks to "make / create / prepare a pipeline" for test cases, "add these cases to a pipeline", "put the regression suite in CI", or "send pipeline results to Teams".
---

# Regression pipeline

Turns a list of automated test cases into a manual (or scheduled) Azure Pipelines run that anyone can start,
with results in the run's Tests tab, an Allure tab, the HTML report, failure screenshots, and a result card
in a Teams channel. It follows one proven layout: `references/pipeline-template.yml`.

| Step | What happens | Reference | Gate after it |
|---|---|---|---|
| 0 | Load or build the project profile | `references/profile-template.md` | none |
| 1 | Resolve the cases the user named into tests, specs and one suite tag | this file | **G1** plan |
| 2 | Tag the tests, write the pipeline YAML | `references/pipeline-template.yml`, `references/teams-notification.md` | none |
| 3 | Validate: test list, type check, YAML compile, one real run | `references/checklist.md` | none |
| 4 | Branch, commit, PR | project PR rules | **G2** before commit, push, PR |
| 5 | Ask the pipeline admin to create the definition and secrets | `references/messages.md` | **G3** user sends it |
| 6 | First pipeline run, check the Teams card | `references/checklist.md` | **G4** before staging or prod |
| 7 | Announcement message and summary | `references/messages.md` | **G5** user posts it |

## How to call it

| The user says | Do |
|---|---|
| "create a pipeline for `<cases>`" (ids, specs, folder or tag), optionally with env and channel | Steps 0 to 7 |
| "add `<cases>` to pipeline `<name or id>`" | Steps 0, 1, 2 (edit the existing YAML: dropdown and tag only), 3, 4, 7 |
| "add Teams notification to pipeline `<name or id>`" | Step 2 Teams part only, then 3 and 4 |
| "set up the pipeline skill" or no profile exists | Step 0 only |

## Rules

1. **Nothing outward-facing without approval.** Edits to the local repo are fine. Commit, push, PR, queuing a
   run on a shared environment, and any message to a person or channel need the user's OK on that exact draft.
2. **Secrets by name only.** Logins and the webhook URL live in a pipeline variable group as secret variables.
   Never write a value in YAML, the PR, a message or the chat. Values go to the admin privately (DM), and any
   local file holding them is deleted once sent.
3. **Lowest environment first.** Validate on the first environment in the profile. A run that writes data on
   staging or production needs the user's OK. Production write cases sit behind a separate boolean parameter
   that defaults to false.
4. **Fail fast and clean up.** Every pipeline checks its secrets before installing anything, and deletes the
   test data it created in a step that runs whatever the result (UI or API cleanup, never SQL).
5. **Report what happened.** Counts come from the real `--list` output and run results. A skipped test is not a
   pass. A pipeline that says "succeeded" with 0 tests run did not prove anything.
6. **Follow the project's rules first**: its CLAUDE.md, PR title and branch rules, lint rules, banned packages.
7. **Write plainly.** Short comments in YAML that explain why, not what. No em dashes.

## Step 0: Project profile

Look for `qa/pipeline-profile.md`, then `.claude/pipeline-profile.md`.

- **Found:** read it, then re-check anything that may have moved (default branch, existing pipelines folder).
- **Not found:** detect what you can (repo remote, `playwright.config.*` projects and reporters, the test folder,
  existing `azure-pipelines*.yml` files and shared step templates, an existing Teams notification step,
  `.env.example` key names), ask the rest in ONE message with defaults filled in, write the profile from
  `references/profile-template.md`, and show it. Never write secret values in it.

## Step 1: Resolve the cases

1. Take the cases exactly as the user gave them. Find each one in the tests folder: by case id in test titles or
   annotations, by spec file name, by folder, or by tag. Use `npx playwright test --list` with a `--grep` for the
   ids (escape regex characters), not memory.
2. Build a table: case id, spec file, test title, current tags, found yes/no. Any case not found is reported
   as missing, never silently dropped. A case that is `test.fixme` or `test.skip` is reported as not runnable.
3. Pick the **suite tag** `@<suite>-regression` (profile naming rule). If the cases already share one tag that
   selects exactly them, reuse it. Check the tag does not also select tests outside the list.
4. Decide from the profile and the user's words: pipeline name, environments (dropdown or fixed), the account or
   tenant id the tests need, whether a cleanup step is needed (does any case create data?), whether production
   needs a write gate, manual or scheduled trigger, and the Teams channel.
5. **G1:** show the plan in one message: the case table, the tag, the files that will change, pipeline name and
   folder, environments, variable group and secret NAMES, Teams channel and "post always or only on failure".
   Wait for OK.

## Step 2: Tag the tests and write the YAML

1. Add the suite tag to each test (or its `describe`) in the project's tag style. Change nothing else in the tests.
2. Copy `references/pipeline-template.yml` to the profile's pipelines folder as
   `azure-pipelines-<suite>.yml` and fill every `<<PLACEHOLDER>>`. Remove the blocks the plan does not need
   (each one is marked OPTIONAL). The spec dropdown lists `All` plus every spec file that holds a tagged test.
3. Add the Teams step from `references/teams-notification.md`: the project's shared step template when the
   profile names one, else the self-contained step in that file.
4. If the project has an npm script convention for suites, add `test:<suite>` (and `:cleanup`) scripts.
5. If the project keeps a KB or how-to note per suite, update it.

## Step 3: Validate

Run everything in `references/checklist.md` "Before the PR". Fix and rerun until clean. Record the counts
(tests listed, passed, skipped, failed) for the PR description.

## Step 4: PR

**G2:** show the branch name, the commit message and the PR title and body (what the pipeline runs, where,
which secrets it needs, how to run it, validation counts). Follow the project's PR rules (draft first, title
format, template). Push and open the PR only after OK.

## Step 5: Pipeline definition

Most teams limit who can create pipeline definitions and variable groups. After the PR merges, draft the
setup request from `references/messages.md` (folder, YAML path, branch, variable group, secret NAMES, webhook
variable). **G3:** the user sends it. If a values file was needed, delete it once the user confirms it was sent.
If the user has the rights, create the definition through the REST API only after OK.

## Step 6: First run

**G4** before queuing on staging or production. Queue the run (REST `pipelines/<id>/runs` with
`templateParameters`) or ask the user to. When it finishes, read the test results and check that the Teams card
arrived with the same counts. Any failure is triaged: test bug, environment, or product defect.

## Step 7: Announce and summarize

Draft the short announcement from `references/messages.md` (**G5**). End with a summary: files changed, PR,
pipeline id, first run counts, Teams card seen yes/no, anything still owed (secrets, admin, flaky tests).
