# Checklist

## Before the PR

| # | Check | How | Pass when |
|---|---|---|---|
| 1 | The tag selects exactly the requested cases | `npx playwright test <test_dir> --list --project=<pw_project> --grep <suite_tag>` | count and titles match the G1 table, nothing extra |
| 2 | Each spec in the dropdown exists | `ls <test_dir>/<spec>.spec.ts` for every value | all found |
| 3 | Type check (TS projects) | `npx tsc --noEmit` (or the project's lint / check script) | no new errors |
| 4 | Project PR checks | run the repo's own pre-PR scripts if it has them | same result as `main` |
| 5 | YAML compiles | Azure DevOps preview, see below | `finalYaml` returned, no errors except a variable group that does not exist yet |
| 6 | One real run, headless, same command as the pipeline | `CI=true BROWSER_HEADLESS=true TEST_ENV=<first_env> npx playwright test <test_dir> --project=<pw_project> --grep <suite_tag>` | all pass, or each failure explained |
| 7 | Cleanup works (if any) | run the cleanup spec right after #6, then again | first run deletes what #6 created, second deletes 0 |
| 8 | No secret in any changed file | `git diff` read through; search for the `.env` values | none |

Run #6 on the first environment in the profile. Staging or production needs the user's OK (rule 3).

### YAML compile without creating a pipeline

Azure DevOps can compile YAML against any existing pipeline you can read, without running it:

```
POST https://dev.azure.com/<org>/<project>/_apis/pipelines/<any_existing_pipeline_id>/preview?api-version=7.1
Authorization: Bearer <token>
{ "previewRun": true, "yamlOverride": "<full YAML text>", "templateParameters": { "testEnvironment": "<env>" } }
```

- Token: `az account get-access-token --resource 499b84ac-1321-427f-aa17-267ca6975798 --query accessToken -o tsv`
  (a PAT also works). Never print it.
- Template includes (`- template: ...`) resolve from that pipeline's repo and default branch, so a shared
  template must already be on that branch.
- Preview every value of the environment parameter, and `allowProdWrites: true` if it exists.
- A missing variable group is expected before the admin creates it; any other error is a real one.

## Gotchas

- **Headless browser.** Use the Playwright project the team runs in CI. Some configs pass launch flags that the
  bundled headless shell rejects; installed Chrome (`--project=chrome` with `playwright install --with-deps chrome`)
  avoids that.
- **Linux demand.** The steps are bash + apt. Add `Agent.OS -equals Linux` when the pool mixes OSes.
- **Unset secrets** arrive as the literal text `$(NAME)`. The fail-fast step checks for that. Optional secrets
  are cleared in the test step so their tests skip instead of failing at login.
- **Pass secrets through `env:`** only. Never inline `$(SECRET)` inside a script body.
- **Template expressions in `pool:`** (`${{ }}`) are not allowed in some places; set the pool on the job.
- **One worker** when tests share one login or switch shared state (for example the selected office or
  account). Two runs at the same time interfere; say so in the YAML header.
- **Date-sensitive suites**: if the config pins a time zone, a run that crosses that midnight breaks "today".
  Note the hour to avoid in the header, and keep any schedule away from it.
- **Cleanup output** goes to its own folder (`--output=test-results-cleanup`, `--reporter=list`) so it does not
  overwrite the JUnit, Allure and HTML results of the real run.
- **Production**: read-only by default. Cases that create or change data carry a write tag and run on prod only
  when `allowProdWrites` is true and the user approved that run.
- **Mirrors**: when pipelines build from a mirror of the code host, the YAML must be on the mirrored default
  branch before the admin can create the definition.

## After the first run

| Check | Pass when |
|---|---|
| Tests tab | total = tests listed in #1 (minus skips that are expected and explained) |
| Allure tab, HTML report artifact | present |
| Failure screenshots | present only when something failed |
| Cleanup step | ran, deleted what the run created |
| Teams card | arrived in the right channel, counts match the Tests tab, button opens the run |
