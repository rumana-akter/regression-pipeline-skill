# Teams result card

The pipeline's last step posts one card to a Teams channel: pipeline, build, branch, who ran it, environment,
pass / fail / skip counts, the first failed tests, and a "View Pipeline Run" button.

## 1. Webhook (once per channel)

Office 365 connectors (the old "Incoming Webhook") are retired. Use the Workflows app:

1. In the Teams channel: `...` > **Workflows** > template **"Send webhook alerts to a channel"**
   (or "Post to a channel when a webhook request is received").
2. Pick the team and channel, save, and copy the URL it shows.
3. The URL is a secret: anyone with it can post to the channel. It goes into a pipeline variable group as a
   **secret** variable (for example `Teams_<Channel>_Webhook_URL`), sent to the admin privately. Never in YAML,
   a PR, a ticket, a chat message to a group, or a committed file.

If the project already has a webhook variable group for the channel the user wants, reuse it (profile).

## 2. The step: form A, the project's shared step template

When the profile names a shared notification template, include it as the last step and pass its parameters.
Read the template first: check its parameter names, which folder it reads JUnit from, and whether it
self-skips when the webhook is unset. Example shape:

```yaml
      - template: <<SHARED_TEAMS_TEMPLATE>>      # path relative to this YAML file
        parameters:
          teamsWebhookUrl: $(<<TEAMS_WEBHOOK_VAR>>)
          notifyAlways: ${{ parameters.notifyAlways }}
          testEnvironment: ${{ parameters.testEnvironment }}
          browser: <<PW_PROJECT>>
          resultsDir: 'test-results'
          pgid: '<<TENANT_ID>>'                  # whatever "account / tenant" field the template shows
```

## 3. The step: form B, self-contained

Use when the project has no shared template. It needs Node on the agent (the pipeline installs it earlier),
reads every JUnit XML under `test-results/`, and skips itself when the webhook is unset, when there are no
results, or when all passed and `notifyAlways` is false. It never fails the run.

```yaml
      - bash: |
          node - <<'NODE'
          const fs = require('fs'), path = require('path'), https = require('https');
          const hook = process.env.TEAMS_WEBHOOK_URL || '';
          if (!hook || hook.startsWith('$(')) { console.log('Teams webhook not set. Skipping.'); process.exit(0); }
          const dir = 'test-results';
          const files = [];
          (function walk(d) { if (!fs.existsSync(d)) return;
            for (const f of fs.readdirSync(d)) { const p = path.join(d, f);
              if (fs.statSync(p).isDirectory()) walk(p); else if (p.endsWith('.xml')) files.push(p); } })(dir);
          if (!files.length) { console.log('No JUnit results. Skipping.'); process.exit(0); }
          let total = 0, failed = 0, skipped = 0; const failedNames = [];
          for (const f of files) {
            const xml = fs.readFileSync(f, 'utf8');
            for (const m of xml.matchAll(/<testcase\b[^>]*?\sname="([^"]*)"[^>]*?(\/>|>([\s\S]*?)<\/testcase>)/g)) {
              total++;
              const body = m[3] || '';
              if (/<failure|<error/.test(body)) { failed++; failedNames.push(m[1]); }
              else if (/<skipped/.test(body)) skipped++;
            }
          }
          const passed = total - failed - skipped;
          const always = String(process.env.NOTIFY_ALWAYS).toLowerCase() === 'true';
          if (!failed && !always) { console.log('All passed and notifyAlways is off. Skipping.'); process.exit(0); }
          const unesc = s => s.replace(/&quot;/g, '"').replace(/&apos;/g, "'").replace(/&lt;/g, '<').replace(/&gt;/g, '>').replace(/&amp;/g, '&');
          const status = failed ? 'FAILED' : 'PASSED';
          const e = process.env;
          const runUrl = `${e.SYSTEM_COLLECTIONURI}${encodeURIComponent(e.SYSTEM_TEAMPROJECT)}/_build/results?buildId=${e.BUILD_BUILDID}`;
          const body = [
            { type: 'TextBlock', size: 'Large', weight: 'Bolder', color: failed ? 'Attention' : 'Good',
              text: `${e.BUILD_DEFINITIONNAME} on ${e.TEST_ENV_LABEL} ${status}`, wrap: true },
            { type: 'FactSet', facts: [
              { title: 'Build:', value: e.BUILD_BUILDNUMBER },
              { title: 'Branch:', value: e.BUILD_SOURCEBRANCHNAME },
              { title: 'Triggered by:', value: e.BUILD_REQUESTEDFOR },
              { title: 'Environment:', value: e.TEST_ENV_LABEL },
              { title: 'Specs:', value: e.SPEC_FILE },
              { title: 'Completed:', value: new Date().toISOString().replace('T', ' ').slice(0, 16) + ' UTC' } ] },
            { type: 'TextBlock', weight: 'Bolder', wrap: true,
              text: `Passed: ${passed} | Failed: ${failed} | Skipped: ${skipped} | Total: ${total}` } ];
          if (failed) body.push({ type: 'TextBlock', wrap: true, text: 'Failed tests:\n\n' +
            failedNames.slice(0, 10).map(n => '- ' + unesc(n).slice(0, 150)).join('\n') +
            (failed > 10 ? `\n- ...and ${failed - 10} more` : '') });
          const payload = JSON.stringify({ type: 'message', attachments: [{
            contentType: 'application/vnd.microsoft.card.adaptive', contentUrl: null,
            content: { $schema: 'http://adaptivecards.io/schemas/adaptive-card.json', type: 'AdaptiveCard',
              version: '1.4', msteams: { width: 'Full' }, body,
              actions: [{ type: 'Action.OpenUrl', title: 'View Pipeline Run', url: runUrl }] } }] });
          const req = https.request(hook, { method: 'POST', headers: { 'Content-Type': 'application/json' } }, res => {
            console.log(`Teams answered HTTP ${res.statusCode}.`);
            if (res.statusCode >= 300) console.log('##vso[task.logissue type=warning]Teams card not accepted.');
          });
          req.on('error', err => console.log(`##vso[task.logissue type=warning]Teams post failed: ${err.message}`));
          req.end(payload);
          NODE
        displayName: 'Post Teams Notification (result summary)'
        condition: always()
        workingDirectory: '$(System.DefaultWorkingDirectory)/<<APP_DIR>>'
        env:
          TEAMS_WEBHOOK_URL: $(<<TEAMS_WEBHOOK_VAR>>)
          NOTIFY_ALWAYS: ${{ parameters.notifyAlways }}
          TEST_ENV_LABEL: ${{ parameters.testEnvironment }}
          SPEC_FILE: ${{ parameters.specFile }}
```

Notes:
- The webhook goes in through `env`, never inline in the script: an unset variable arrives as the literal
  `$(NAME)`, which the script checks for.
- It reads only `test-results/`, so the cleanup step's `test-results-cleanup/` never changes the counts.
- If the JUnit reporter writes somewhere else, change `dir`.
- A Workflows webhook answers `202 Accepted`. The card shows up a few seconds later.

## 4. Check it

- Before the PR: post one test card from your machine to a private test channel (or a chat with yourself) with
  the same payload, if the user agrees. Do not post test cards to a team channel.
- After the first pipeline run: the card's counts must match the run's Tests tab.
