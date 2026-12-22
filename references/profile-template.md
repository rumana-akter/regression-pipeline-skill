# Pipeline profile template

Saved as `qa/pipeline-profile.md` in the workspace. Names only, never secret values.

```markdown
# Pipeline profile: <project>

| Setting | Value |
|---|---|
| CI system | Azure Pipelines (`<org>` / `<project>`) |
| Code host and repo | <GitHub org/repo or Azure Repos repo>; mirrored to Azure Repos: yes/no |
| Default branch | main |
| Local clone | <path> |
| Test app folder | <e.g. tests/ui> (folder with package.json and playwright.config) |
| Test root | <test_app>/tests/<suite folders> |
| Pipelines folder (files) | <test_app>/azurepipeline/ |
| Pipelines folder (ADO) | \<folder> |
| Existing pipelines to copy from | <id name yaml> per line |
| Agent pool | <pool> (Linux demand needed: yes/no) |
| Node version | 22.x |
| Playwright project for CI | chrome |
| JUnit output | test-results/*.xml |
| Tag naming | `@<area>-regression` (+ `@<area>-cleanup` for cleanup specs) |
| Write tag for prod gate | `@<area>-writes` |
| Environments (order) | dev, stage, prod |
| First environment | dev |
| Tenant / account selector | env var `<NAME>` = <value or "per suite"> |
| Login secrets pattern | `<PREFIX>_<ENV>_<TENANT>_USERNAME/_PASSWORD` |
| Variable group(s) | <name> (<id>) |
| Flags the suite needs in CI | <e.g. SKIP_LOCAL_CREDENTIALS_FILE=true> |
| Teams step | shared template `<path>` / self-contained |
| Teams channels | <channel>: group `<group>`, secret `<var>` |
| Notify | always / failure only |
| Who creates pipelines and groups | <person or team> |
| PR rules | <title format, draft first, template> |
| Time zone pinned by config | <tz> (avoid the hour before its midnight) |
| Notes | <anything learned> |
```
