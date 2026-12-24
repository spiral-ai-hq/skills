---
name: transactional-email
description: Sets up transactional email that reaches the inbox, such as sign-up confirmations, password resets, receipts and notifications, covering provider choice and setup (Amazon SES, Postmark, SendGrid, Mailgun, Resend and similar), a sending subdomain, SPF, DKIM and DMARC records, templates with plain-text parts, bounce and complaint webhooks, suppression lists, retries and inbox testing. Use when a user asks why app emails go to spam, how to send email from their app, how to set up SPF, DKIM or DMARC, how to handle bounces, or how to meet Gmail and Yahoo sender requirements.
---

# Transactional Email

Gets app emails delivered: authenticated domain, clean sending practices, and bounces handled.

## When to use

- Adding email sending to an app.
- Emails landing in spam or not arriving.
- Adding DMARC or meeting mailbox provider sender requirements.

## When not to use

- Marketing campaigns and newsletters: related, but they add consent, unsubscribe and list rules. Keep them on a separate stream or subdomain.
- Email HTML layout problems: a separate task.

## Before you start

- Access to DNS for the domain and to the provider account.
- Existing email on the domain (Google Workspace, Microsoft 365): their SPF and DKIM records must be kept.
- Provider limits, sandbox rules and pricing vary; read the provider's docs and pricing page. Amazon SES, for example, starts new accounts in a sandbox that only sends to verified addresses until production access is granted.
- Recipient emails are personal data: keep logs minimal and do not paste addresses into other tools.

## Workflow

1. **Pick a sending subdomain**, for example `mail.example.com` or `notify.example.com`, so app mail reputation is separate from staff mail. Use a real From address users recognize, and a monitored Reply-To.
2. **Verify the domain at the provider** and add exactly the records it shows.
3. **SPF.** One SPF TXT record per name. Merge includes rather than adding a second record:
   ```
   example.com  TXT  "v=spf1 include:_spf.google.com include:<provider-include> ~all"
   ```
   Use the include string from the provider's docs. SPF allows at most 10 DNS lookups; too many includes cause failures. Many providers use their own return-path subdomain, which handles SPF for you; follow their instructions.
4. **DKIM.** Add the CNAME or TXT records the provider gives (selector records like `s1._domainkey`). Do not edit the values.
5. **DMARC.** Start in monitoring mode:
   ```
   _dmarc.example.com  TXT  "v=DMARC1; p=none; rua=mailto:dmarc-reports@example.com"
   ```
   Read reports for a few weeks, fix any legitimate senders that fail, then move to `p=quarantine` and later `p=reject`. DMARC passes when SPF or DKIM passes and is aligned with the From domain.
6. **Mailbox provider rules.** Gmail and Yahoo publish sender requirements (authentication, DMARC, low spam complaint rates, and one-click unsubscribe for bulk marketing mail). Read Google's and Yahoo's current sender guidelines and check the app meets them.
7. **Templates.** Clear subject, include a plain-text part, consistent From name, no link shorteners, links on your own domain where possible. Keep password reset and receipt emails free of marketing.
8. **Sending code.**
   - Send from a background job or queue, not inside the user's request, with retries and backoff on temporary errors.
   - Use an idempotency key or a sent-flag in the database so retries do not send twice.
   - Never send to addresses on the suppression list.
9. **Bounces and complaints.** Subscribe to the provider's webhooks or notifications. On hard bounce or spam complaint, mark the address and stop sending. Verify webhook signatures as the provider documents.
10. **Test delivery.**
    - `dig +short TXT example.com`, `dig +short TXT _dmarc.example.com`, and the DKIM selector name.
    - Send to Gmail and Outlook test inboxes; in Gmail use "Show original" and confirm `SPF: PASS`, `DKIM: PASS`, `DMARC: PASS`.
    - Use a test address you control, not real customers.

## Checks / Common mistakes

- Two SPF records on one name: both fail.
- DKIM signing with the provider's domain instead of yours: DMARC alignment fails.
- Jumping to `p=reject` before checking reports blocks legitimate mail.
- Sending from `no-reply@` with no way to respond can raise complaints.
- Free-mail From addresses (gmail.com) cannot be authenticated for your app.
- New domains or IPs need gradual volume; read the provider's warm-up guidance.

## Output

DNS records added (type, name, value), provider settings, sending code changes, webhook handling, and test results showing SPF, DKIM and DMARC pass, plus the plan for moving DMARC policy forward.
