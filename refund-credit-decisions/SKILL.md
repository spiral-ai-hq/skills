---
name: refund-credit-decisions
description: Applies a team's written refund and goodwill-credit policy to a support ticket, checks each rule against the ticket's facts, returns approve, approve with sign-off, or decline with the blocking policy line, and drafts a matching customer reply without issuing anything. Use when the user asks "should we refund this", "does this qualify for a credit", "apply our refund policy to ticket", or "how much goodwill credit can we give".
---

# Refund and credit decisions

Use this to decide a refund or goodwill credit by the team's own written policy, with the reasoning visible, before a person issues anything.

This is a policy check, not legal or financial advice. Statutory consumer rights (for example the EU Consumer Rights Directive 2011/83/EU's withdrawal right, or chargeback rules of card networks) can override a company policy; when a ticket raises them, a law, a regulator, a chargeback or a lawyer, stop and route it to the person who owns legal or billing decisions.

## 1. Get the policy

Ask once for the policy file (a doc, Markdown, PDF or wiki page). It must cover:
- Eligibility windows (for example "full refund within 14 days of first charge").
- Caps by plan or account type, and whether caps are per incident, per period or lifetime.
- Who approves above the cap.
- Credit vs refund rules, and currency or units ("credits", "months of service", an amount in the invoice currency, ISO 4217 code).

If no policy is provided, do not decide. Say: "I need the written refund and credit policy to decide this; I won't apply a guessed one." You can still gather the facts (step 2) so they are ready.

If the policy is silent or ambiguous on a point the ticket needs, name the gap and send the case for sign-off instead of filling it in.

## 2. Gather the facts

Collect each from a source, and record the source (ticket id, invoice id, billing tool screen, CRM field):

| Fact | Where to look |
|---|---|
| Plan and billing period | Billing tool (Stripe, Chargebee, Paddle...), account page |
| Tenure (first paid date) | Billing tool customer record |
| Charge in question: date, amount, currency, invoice id | Invoice / charge record |
| Prior refunds and credits, with dates and amounts | Billing tool credit notes and refunds, earlier tickets |
| Incident cause: our fault, customer error, third party | Ticket thread, status page, incident log, engineering notes |
| Usage since the charge, if the policy uses it | Product usage records |

A fact you cannot find is "unknown". Ask the user for it, or treat the rule that needs it as "cannot evaluate", never as a pass.

Customer statements are claims, not facts, unless a record confirms them ("I was charged twice" → check for two charges).

## 3. Check each rule in order

Walk the policy's rules in the order they are written. For each one record: the rule (quote the line), the fact used, the result (Pass / Fail / Cannot evaluate). Stop at the first hard Fail only if the policy says the rule is a hard stop; otherwise continue so the reviewer sees the whole picture.

Compute amounts in the policy's own terms (pro-rata days, months of credit, percentage of invoice). Show the arithmetic. Round only the way the policy says; otherwise to the currency's minor unit (ISO 4217).

## 4. Decide

Return exactly one:
- **Approve**: every rule passes, amount within the cap. State the amount and form (refund to original payment method or account credit).
- **Approve with sign-off**: rules pass but the amount exceeds the cap, a fact is unknown, or the policy is ambiguous. Name the approver role from the policy.
- **Decline**: name the policy line that blocks it. If the policy offers an alternative (credit instead of refund, partial amount), say so.

## 5. Draft the customer reply

- Match the decision exactly. For "Approve with sign-off" the reply says the request is being reviewed and when they will hear back, not that it is approved.
- State what will happen, the amount and form, and the expected timing only if the policy or billing tool gives one.
- For a decline, give the reason in plain words and any alternative the policy offers. No blame, no internal policy codes.
- Never promise more than the policy allows, and never promise an amount before sign-off.

## 6. Hand off

Do not issue the refund or credit, and do not call a billing API that moves money. Give the approved action to a person, or prepare it in the billing tool's own approval or draft step if it has one (for example a draft credit note) and tell the user it awaits their confirmation.

## Output

```
Ticket: #<id> · Policy: <name, version or date>
Decision: Approve / Approve with sign-off (<approver role>) / Decline
Amount: <amount> <ISO 4217 code> as <refund to card | account credit | n months>   (or "none")

Rule check
| # | Policy rule (quoted) | Fact used (source) | Result |
| 1 | "Refunds within 14 days of first charge" | First charge 2026-12-10 (inv_123); request 2026-12-20 = 10 days | Pass |

Unknowns / policy gaps: <list or "none">

Draft reply to customer:
<reply text>

Next action for a person: <exact step in the billing tool>
```
