# Messages

All three are drafts. The user sends them. Keep them short.

## 1. Setup request to the pipeline admin (after the PR merges)

```
Hi <admin>, the YAML for <suite title> regression is merged to <default branch>. Could you please create
the pipeline?

- Name: <pipeline name>
- Folder: <pipelines folder>
- Repo / YAML: <repo>, <yaml path>, branch <default branch>
- Variable group: <var group> (link it to the pipeline)
  Secrets needed (I will DM the values): <SECRET_1>, <SECRET_2>, ...
- Teams webhook: <teams var group> with secret <TEAMS_WEBHOOK_VAR> for the <channel> channel
  <or: already exists, please link it>

It runs manually; I will do the first run once it is created. Thanks!
```

The values go in a separate private message. If they had to be written to a local file to hand over, delete
the file as soon as the user confirms it was sent.

## 2. Announcement (after the first good run)

```
Hi all, I have set up the <suite title> regression pipeline: <pipeline name> (<id>), in <folder>.

- What it runs: <N> test cases (<short scope>), tag <suite_tag>
- Environments: <envs>; <prod note if any>
- Cleans up its test data after the run <if it does>
- Results: Tests and Allure tabs, HTML report, failure screenshots, and a card in <channel>
- Last run: <passed> passed, <skipped> skipped, <failed> failed

Run it before a release or after a deploy. Let me know if you have questions.
```

For several pipelines, one block per pipeline with the same fields.

## 3. Summary to the user (end of the skill)

| Item | Value |
|---|---|
| Cases | <N> requested, <N> tagged, <N> missing / not runnable |
| Files | YAML, specs tagged, npm scripts, notes |
| PR | <link>, state |
| Pipeline | <id or "waiting for admin"> |
| First run | <counts>, <link> |
| Teams card | seen yes/no |
| Owed | secrets, admin step, flaky tests, follow-ups |
