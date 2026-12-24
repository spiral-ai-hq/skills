---
name: scheduled-workflows
description: Builds scheduled and event-driven automations on GitHub Actions. Covers cron schedules (in UTC), workflow_dispatch, repository_dispatch and workflow_run triggers, secrets and environments, least-privilege GITHUB_TOKEN permissions, concurrency groups, timeouts, retrying flaky steps, and failure alerts to Slack or email. Use when someone asks for a nightly job, a cron job in GitHub Actions, a scheduled workflow, a workflow triggered by another workflow or an external webhook, or wants to be alerted when a scheduled run fails.
---

# Scheduled and Event-Driven Workflows on GitHub Actions

Writes GitHub Actions workflows that run on a schedule or an event, keep secrets safe, retry where it is safe, and tell someone when they fail.

## When to use / When not to use

- Use for: nightly reports, data syncs, cleanup jobs, dependency checks, chained workflows, jobs started by an external system.
- Not for: jobs that must run at an exact second, very frequent jobs (more than every few minutes), or long-running services. Use a proper scheduler or a hosted job service for those.

## Before you start

- Ask what the job does, how often, in which time zone the user thinks, and what counts as failure.
- Ask which secrets it needs and who may read them. Secrets go in repository or environment secrets, never in the file.
- Check whether the repo is public or private and which runners are allowed.

## Workflow

1. **Create the file** at `.github/workflows/<name>.yml`.
2. **Set triggers.**
   ```yaml
   on:
     schedule:
       - cron: "17 6 * * 1-5"   # 06:17 UTC, Monday to Friday
     workflow_dispatch:          # manual run button, for testing
   ```
   - Cron is always UTC. Convert the user's local time and note daylight saving changes.
   - The shortest interval is every 5 minutes. Runs can start late or be dropped when GitHub is busy, most often at the top of the hour; pick an odd minute.
   - Schedules run from the default branch only.
   - In public repos, scheduled workflows are disabled after 60 days without repository activity.
   - Other triggers: `workflow_run` (after another workflow finishes), `repository_dispatch` (external POST to the GitHub API with an event type), `push`, `pull_request`, `release`.
3. **Limit permissions and runtime.**
   ```yaml
   permissions:
     contents: read
   concurrency:
     group: nightly-sync
     cancel-in-progress: false
   jobs:
     sync:
       runs-on: ubuntu-latest
       timeout-minutes: 20
   ```
   Set `permissions` at the top level and add only what the job needs. Use `concurrency` so a slow run does not overlap the next one. Always set `timeout-minutes`; the default is much longer than most jobs need.
4. **Use secrets.** `env: API_TOKEN: ${{ secrets.API_TOKEN }}`. Use environments for production secrets with required reviewers if needed. Secrets are not passed to workflows triggered from forks.
5. **Pin actions.** Use full commit SHAs for third-party actions (`uses: owner/action@<sha>`), with the version in a comment.
6. **Retry transient steps.** There is no built-in step retry. Retry in the shell for network calls:
   ```bash
   for i in 1 2 3; do
     curl -fsS --max-time 60 "$URL" -o out.json && break
     [ "$i" = 3 ] && exit 1
     sleep $((i * 20))
   done
   ```
   Only retry steps that are safe to repeat. A reviewed retry action pinned by SHA is an option.
7. **Alert on failure.**
   ```yaml
       - name: Notify on failure
         if: failure()
         env:
           SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
         run: |
           curl -fsS -X POST -H 'Content-Type: application/json' \
             -d "{\"text\":\"${{ github.workflow }} failed: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}\"}" \
             "$SLACK_WEBHOOK_URL"
   ```
   `if: failure()` runs when an earlier step failed. For a job-level alert, add a final job with `needs: [sync]` and `if: failure()`. GitHub also emails the workflow's actor on failure, depending on notification settings; for schedules that is the user who last changed the cron.
8. **Make output visible.** Write a summary to `$GITHUB_STEP_SUMMARY`, and upload files with `actions/upload-artifact`.
9. **Test.** Trigger with `workflow_dispatch` (or `gh workflow run <file>`), read the logs (`gh run view --log`), and check the alert by forcing a failure once.

## Checks / Common mistakes

- Expecting local time in cron.
- Expecting the schedule to run from a feature branch.
- Printing secrets in logs; GitHub masks known secrets but not values derived from them.
- `pull_request_target` or `workflow_run` workflows that check out and run untrusted fork code with secrets.
- Jobs with no timeout or no concurrency group piling up.
- Treating the schedule as exact. For jobs that must not be missed, record the last success and alert when it is too old.
- Check GitHub Docs "Events that trigger workflows" and "Workflow syntax for GitHub Actions" for current limits.

## Output

- The workflow YAML, with the cron converted and the local time in a comment.
- The list of secrets and permissions to configure.
- How to test it and what the failure alert looks like.
