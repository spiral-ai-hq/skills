---
name: engineering-metrics
description: Measures software delivery performance with the DORA metrics (deployment frequency, lead time for changes, change failure rate, time to restore service) from git history, CI/CD deploy logs and incident records, writes the SQL or scripts to compute them, and explains how to read trends without turning them into targets people game. Use when an engineering manager or team asks for DORA metrics, delivery metrics, deployment frequency, lead time, change failure rate, MTTR, a team health dashboard, or how to measure engineering productivity.
---

# Engineering Metrics (DORA)

Compute delivery metrics from real system data and present them as signals for team improvement, not as scores for individuals.

## When to use

- Setting up DORA metrics for a team or org.
- Checking whether a process change (smaller PRs, new CI, trunk-based development) improved delivery.
- Preparing a delivery health section for a planning or review meeting.

## When not to use

- Rating or ranking individual engineers. These metrics describe systems and teams; using them on people makes the data worthless and harms trust. Performance decisions belong with managers and HR using a fuller picture.

## Before you start

- Definitions: DORA publishes the current metric set and definitions at dora.dev; the set has been revised over the years. Check it and agree on definitions with the team before computing.
- Data sources and access:
  - Deploys: CI/CD system (GitHub Actions, GitLab, Jenkins, Argo CD, Spinnaker) or a deploy log table.
  - Changes: git commits and merged pull requests.
  - Failures: incident tracker (PagerDuty, Opsgenie, Jira), rollbacks, hotfix deploys.
- Scope: which services, which environment counts as "production", which time window.

## Metrics and how to compute them

1. **Deployment frequency:** count of successful production deploys per day or week, per service.
2. **Lead time for changes:** time from commit (or PR merge) to that commit running in production. For each deploy, take the commits it shipped that the previous deploy did not, and compute `deploy_time - commit_time`. Report the median and the 90th percentile, not the mean.
3. **Change failure rate:** deploys that caused a failure in production (incident, rollback, hotfix) divided by all deploys. Needs a link from incidents to the deploy that caused them; agree on how to tag it.
4. **Time to restore service:** from incident start (or detection) to recovery for incidents caused by changes or outages. Report the median.

Example SQL with a `deploys(service, sha, environment, deployed_at, status)` table and a `commits(sha, service, committed_at, deploy_sha)` mapping:
```sql
-- Deployment frequency per week
SELECT service, date_trunc('week', deployed_at) AS week, count(*) AS deploys
FROM deploys
WHERE status = 'success' AND environment = 'production'
GROUP BY 1, 2 ORDER BY 1, 2;

-- Lead time (median and p90, hours)
SELECT c.service,
       percentile_cont(0.5) WITHIN GROUP (ORDER BY extract(epoch FROM d.deployed_at - c.committed_at)/3600) AS median_h,
       percentile_cont(0.9) WITHIN GROUP (ORDER BY extract(epoch FROM d.deployed_at - c.committed_at)/3600) AS p90_h
FROM commits c JOIN deploys d ON d.sha = c.deploy_sha
WHERE d.status = 'success' AND d.environment = 'production'
GROUP BY 1;
```
Syntax above is PostgreSQL; adjust date functions for other databases. To fill `deploy_sha`, walk git history: `git log --format='%H %cI' <prev_deploy_sha>..<deploy_sha>` lists commits in each deploy.

## Workflow

1. Agree on definitions and write them down next to the dashboard.
2. Pull raw events into one table per source; keep raw timestamps in UTC.
3. Compute weekly values per team or service; use rolling 4-week medians to smooth noise.
4. Sanity-check against reality: pick three deploys and three incidents and verify by hand.
5. Present trends over at least a quarter, alongside context (team size changes, big launches, holidays).
6. Pair the numbers with a qualitative check: ask the team what slows them down. Metrics show where; people explain why.

## Reading the numbers without gaming them

- Look at the four metrics together. Faster deploys with a rising failure rate is not improvement.
- Compare a team to its own past, not to other teams with different systems.
- Never set individual targets on these numbers. Once a measure becomes a target, people change behavior to hit it (splitting deploys, closing incidents early, not declaring incidents).
- Watch for definition drift: a new CI system or incident process can shift numbers overnight.
- Small samples (a few deploys a month) make percentages swing; show counts beside rates.

## Checks / Common mistakes

- Counting deploys to staging or failed deploys as production deploys.
- Lead time measured from ticket creation: that is a different metric (it includes waiting for prioritization).
- Change failure rate with no link between incidents and deploys: the number is guessed.
- Mean time hiding outliers: use medians and percentiles.
- Commit author names and emails are personal data; aggregate before sharing, and keep raw exports local.

## Output

The definitions used, the queries or scripts, a table or chart of each metric by week, a short reading of the trends with caveats, and a list of data gaps to fix.
