---
name: cost-guardrails
description: Inventories every paid service an app calls, such as cloud hosting, databases, AI model APIs, email, SMS, maps and storage, then sets budgets, spend caps, usage limits and billing alerts at each provider and adds app-level limits like rate limiting, per-user quotas and max tokens. Use when a user asks how to avoid a surprise bill, set billing alerts on AWS, Google Cloud, Azure, Vercel, Supabase, Firebase, OpenAI or Anthropic, protect an AI feature from abuse, or review costs before launching an app.
---

# Cost Guardrails

Finds everything in an app that can cost money and puts limits and alerts in front of each one before launch.

## When to use

- Before launching an app, especially one with AI features or public sign-up.
- After a surprise bill, to stop it happening again.

## When not to use

- Financial forecasting or pricing strategy. This skill sets limits; it does not give financial advice.

## Before you start

- Get the code and the list of accounts the user pays for. Ask who has billing access at each provider; only they can change some settings.
- Do not quote prices or rates. For any cost question, point the user to the provider's current pricing page.

## Workflow

1. **Inventory from the code.**
   - Read `package.json`, `requirements.txt` and similar for SDKs (for example `openai`, `@anthropic-ai/sdk`, `stripe`, `twilio`, `@aws-sdk/*`, `@google-cloud/*`, `resend`, `@sendgrid/mail`).
   - Search env files and config for keys and URLs: `grep -rE "API_KEY|SECRET|_TOKEN|https://api\." --include=*.{ts,js,py,env*} .`
   - Add hosting, database, storage, CDN, domains, monitoring and scheduled jobs from the deploy config.
2. **Build the table:**

   | Service | What the app uses it for | Billed by (requests, tokens, GB, seats) | What drives usage | Hard cap available? | Alert set? | Owner |
   |---|---|---|---|---|---|---|

   "Billed by" comes from the provider's pricing page, which the user should read.
3. **Set provider-side guardrails.** Settings move, so confirm each in the provider's billing docs:
   - AWS: AWS Budgets with email or SNS alerts; Cost Anomaly Detection. Budgets alert by default; budget actions can apply restrictions if configured.
   - Google Cloud and Firebase (Blaze plan): budgets and alerts in Cloud Billing. Alerts do not stop spending; stopping requires an automated response (Pub/Sub plus a function), as Google's docs describe.
   - Azure: budgets in Cost Management.
   - AI APIs (OpenAI, Anthropic, others): set spend or usage limits and notification thresholds in the console's billing or limits pages; use a separate project or workspace and key per app.
   - Hosting and databases (Vercel, Netlify, Supabase, others): check for spend management, spend caps or usage alerts in billing settings, and whether the cap pauses the app.
   - Anything without a hard cap: set the lowest alert that still makes sense and note it as a risk.
4. **Add app-level guardrails.**
   - Rate limit per user and per IP on expensive endpoints (AI, SMS, email, uploads).
   - Per-user quotas stored in the database (daily requests or tokens), checked before the paid call.
   - AI calls: set `max_tokens` or the equivalent, cap input size, cache repeated answers, pick the smallest model that meets the need.
   - Require sign-in, email verification or CAPTCHA before costly actions.
   - Timeouts and retry limits so a bug cannot loop on a paid API.
   - A kill switch: an env flag that disables the expensive feature without a deploy.
5. **Protect keys.** Paid keys live only on the server. A leaked key is a cost risk; rotate any that were exposed.
6. **Monitor.** Log usage per user for paid calls. Schedule a weekly look at each dashboard until usage is understood.
7. **Test the alerts.** Where the provider allows, set a temporary low threshold and confirm the email arrives, then restore it.

## Checks / Common mistakes

- Alerts are not caps. Say clearly which services can still overspend.
- Billing data often lags by hours; caps based on it can trigger late.
- Free tiers can turn paid automatically when a card is added; check each provider.
- Background jobs, cron and webhook retries are common hidden costs.
- Egress and storage grow quietly; include them.

## Output

The service table filled in, a list of guardrails set (or still to set, with who must do it), app-level code changes, remaining risks, and links to each provider's pricing and billing docs. No price figures.
