---
name: app-security-checklist
description: Audits an AI-built or vibe-coded web or mobile app for common security holes before launch, including leaked API keys and secrets, client-side auth checks, missing Supabase row level security or open Firebase rules, broken access control, unsafe file uploads, missing rate limits, exposed admin routes and vulnerable dependencies. Use when a user asks if their Lovable, Bolt, Cursor, Replit, v0 or similar app is safe to launch, wants a pre-launch security review, or worries their keys or database are exposed.
---

# App Security Checklist

A pre-launch pass over an app the user owns, finding the holes that most often ship in quickly built apps, with concrete fixes.

## When to use

- Before launching an app built with AI tools or by a small team without a security review.
- After a scare: a leaked key, odd database rows, unexpected bills.

## When not to use

- On apps or systems the user does not own or is not authorized to test. Do not probe third-party sites.
- As a replacement for a professional security assessment. Apps handling payments, health data, children's data or other regulated data need a qualified security professional's review. This checklist is not a guarantee of safety.

## Before you start

- Get the source code (repo or export) and the list of services: database, auth, storage, hosting, AI APIs, payments.
- Ask how users sign in, what data is stored, and who should see what.
- Work locally. Do not paste secrets or user data into other third-party tools.

## Workflow

1. **Secrets in code and history.**
   - Search the repo for keys: `sk-`, `AKIA`, `service_role`, `secret`, `password`, `PRIVATE KEY`, `.env`. Use a scanner such as gitleaks (`gitleaks detect`) or trufflehog on the full git history.
   - Any variable with a client-exposing prefix (`NEXT_PUBLIC_`, `VITE_`, `EXPO_PUBLIC_`, `REACT_APP_`) ships to every browser. Only publishable keys belong there.
   - Check the built bundle too: search the deployed JavaScript for key patterns.
   - Any secret that was ever committed or shipped: rotate it at the provider, then remove it. Deleting the line is not enough.
2. **Server-side calls for paid or privileged APIs.** AI, email, payment and admin calls must go through a server route or function that holds the key, checks the user, and limits usage.
3. **Authentication.** Every protected API route checks the session on the server. Hiding a button in the UI is not access control. Confirm sign-up, password reset and email verification flows behave as intended.
4. **Authorization (who can see what).**
   - Supabase: row level security enabled on every table in exposed schemas, with policies that use `auth.uid()`. Use the Security Advisor in the dashboard. The `service_role` key must never reach the client.
   - Firebase: Firestore and Storage rules must not be test mode (`allow read, write: if true` or a date-based allow). Test with the Rules Playground or emulator.
   - Custom APIs: changing an ID in a URL or request must not return another user's data. Test with two accounts.
   - Admin routes and dashboards require an admin role checked on the server.
5. **Input and output.** Use parameterized queries or the ORM, never string-built SQL. Escape user content rendered as HTML; avoid `dangerouslySetInnerHTML` and `v-html` with user input. Validate request bodies with a schema (for example zod).
6. **File uploads.** Enforce size and type limits on the server, store in a private bucket, serve with short-lived signed URLs, rename files, and never execute or render uploaded HTML or SVG inline.
7. **Rate limits and abuse.** Limit sign-up, login, password reset, contact forms and AI endpoints per user and IP. Add CAPTCHA or bot protection where forms are public.
8. **Transport and headers.** HTTPS only. Set sensible security headers (Content-Security-Policy, Strict-Transport-Security, X-Content-Type-Options, frame-ancestors). Restrict CORS to the app's own origins.
9. **Dependencies.** Run `npm audit` (or `pnpm audit`, `pip-audit`) and update packages with known critical issues. Remove unused packages.
10. **Errors and logs.** Production errors must not show stack traces or queries. Logs must not store passwords, tokens or full card numbers.
11. **Backups and recovery.** Confirm database backups exist and someone knows how to restore.

## Checks / Common mistakes

- "It is in .gitignore" does not help if the key was committed before.
- Supabase anon keys are meant to be public only when row level security is correct.
- AI tools often generate auth checks only on the client. Read each server route.
- Retest every fix with a second, non-admin account.
- Preview and staging deployments are often public and use production keys. Protect them or give them separate keys.
- Old test accounts, seed data and default admin passwords left in production.
- Webhooks (payments, auth) must verify the provider's signature before trusting the payload.
- Password reset and magic-link tokens must expire and work only once.
- Do not test by attacking production data; use a staging copy or test accounts.

## Output

A table of findings: area, issue, evidence (file and line, or the request that proved it), severity (critical, high, medium, low), fix, status. Critical items first, with rotation steps for any exposed secret, and a clear note of what was not checked and what needs a professional review.
