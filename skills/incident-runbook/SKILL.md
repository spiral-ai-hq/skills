---
name: incident-runbook
description: Walks an on-call engineer through a live production incident step by step - declaring severity, assigning roles (incident commander, comms, scribe), triage questions, mitigation before root cause, timed status updates for internal channels and status pages, and a blameless postmortem with action items afterward. Use when someone says an incident, outage, SEV1 or SEV2, site down, paged, on-call, error spike, or asks for a status update draft, incident timeline, or postmortem.
---

# Incident Runbook

Keep a live incident calm and ordered: stop the damage first, keep people informed on a schedule, and learn from it afterward.

## When to use

- An alert fired or users report an outage, error spike or data problem.
- Someone needs a status update, timeline or postmortem drafted.
- A team wants a runbook template for future incidents.

## When not to use

- A suspected security breach or data leak: follow the organization's security incident process and bring in the security team and legal counsel at once. This skill can help keep the timeline, but it is not a breach response plan.

## Before you start

Ask, in this order, and do not wait for perfect answers:
1. What is broken, for whom, since when? (user impact, not internal symptoms)
2. Is it getting worse, stable, or recovering?
3. What changed recently? (deploys, config, feature flags, traffic, vendor status pages)
4. Who is already working on it, and where is the incident channel?

## Workflow

1. **Declare and set severity.** Use the org's scale if it has one. A common default:
   - SEV1: core service down or data loss for many users.
   - SEV2: major feature broken or heavy degradation; workaround is poor.
   - SEV3: minor feature or small user group; workaround exists.
   When unsure, pick the higher severity. Downgrading later is cheap.
2. **Assign roles.** One person per role, named in the channel:
   - Incident commander (IC): decides, coordinates, does not debug.
   - Operations lead(s): investigate and change systems.
   - Comms lead: writes all updates.
   - Scribe: keeps the timeline with UTC timestamps.
3. **Open the timeline** and log every action and finding:
   ```
   14:02 UTC  Alert: checkout 5xx rate above threshold
   14:05 UTC  IC: <name>. SEV2 declared.
   14:09 UTC  Deploy 1234 at 13:55 identified as suspect
   14:12 UTC  Rolled back deploy 1234
   14:18 UTC  5xx rate back to baseline; monitoring
   ```
4. **Mitigate before you diagnose.** Prefer fast, reversible actions:
   - Roll back the last deploy or config change.
   - Turn off the feature flag.
   - Fail over, scale out, or shed non-critical load.
   - Block the abusive client or bad traffic source.
   Each action: say it in the channel, do it, check the metric, log the result.
5. **Triage with evidence.** Dashboards for the four golden signals (latency, traffic, errors, saturation), recent logs for the failing path, dependency health, vendor status pages. Write hypotheses in the channel and rule them out one at a time.
6. **Send updates on a fixed clock.** For example every 30 minutes for SEV1, hourly for SEV2, even when nothing changed. Template:
   ```
   [SEV2] Checkout errors - update 3 (14:30 UTC)
   Impact: Some customers see errors at checkout. Started 13:58 UTC.
   Status: Mitigated. We rolled back a recent change; error rates are normal.
   Next: Monitoring for 30 minutes before resolving.
   Next update: 15:00 UTC.
   ```
   Public status page text: plain language, impact and next update time, no internal names, no blame, no guesses about cause.
7. **Resolve.** Close only when the metric is back to normal for an agreed period. Post a final update with the duration and say a postmortem will follow.
8. **Postmortem (within a few business days).** Blameless: describe systems and decisions, not people's faults.
   ```
   Title, date, severity, duration, authors
   Summary (3 sentences)
   Impact (users, requests, revenue or data affected; numbers from data)
   Timeline (from the scribe's log)
   Root cause and contributing factors
   Detection: how we found out and how fast
   What went well / what went poorly / where we got lucky
   Action items: owner, due date, ticket link, type (prevent, detect, mitigate)
   ```
   Action items must be specific and tracked; "be more careful" is not an action item.

## Checks / Common mistakes

- The IC debugging instead of coordinating: hand debugging to someone else.
- Several people changing production at once without saying so in the channel.
- Silence: missed update times erode trust more than bad news.
- Root-causing before mitigating while users are still affected.
- Personal data in the incident channel, tickets or postmortem: cite counts and ids instead. Keep customer details in the approved private system.
- Statements about legal, contractual or regulatory impact (SLA credits, breach notification) need review by the right owner or legal counsel before they go out.

## Output

Depending on the moment: the next action list and owners, a status update ready to post, the timeline so far, or a postmortem draft with owned action items.
