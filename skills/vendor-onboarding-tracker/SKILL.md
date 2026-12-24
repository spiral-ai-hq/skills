---
name: vendor-onboarding-tracker
description: Tracks the paperwork each new or existing supplier owes (tax forms such as W-9 or W-8BEN-E, certificates of insurance, contracts, security reviews, bank details), reads insurance certificates against the policy's required coverage, warns before documents expire, treats bank-detail changes as fraud risk and drafts request emails with sensitive numbers masked. Use when the user asks to "track vendor documents", "supplier onboarding checklist", "check this COI", "which vendors have expired insurance" or "vendor compliance status".
---

# Vendor onboarding tracker

Use this to keep every supplier's required documents current and to catch shortfalls and expiries before they matter.

## Inputs

- Supplier list: name, supplier ID, type (e.g. contractor on site, software/SaaS, goods supplier, professional services), country, owner inside the company, active or onboarding.
- Onboarding requirements by supplier type, from the company's policy. Typical set: tax form (US: IRS Form W-9 for US persons, W-8BEN or W-8BEN-E for foreign persons; elsewhere the local equivalent such as a VAT registration), certificate of insurance (COI) with minimum coverage, signed contract or MSA, data processing agreement where personal data is processed, security review (questionnaire, SOC 2 Type II report or ISO/IEC 27001 certificate) for vendors handling company data, bank details, sanctions screening.
- Minimum insurance per type, e.g. commercial general liability per occurrence and aggregate, auto, workers' compensation, professional/E&O, cyber, umbrella; and required wording (additional insured, waiver of subrogation, notice of cancellation).
- Documents already received, with dates (uploads or a spreadsheet).
- Today's date and the warning window (default 30 days).

If requirements are missing, ask for the policy; do not invent minimum limits.

## Step 1: record per supplier and document

Supplier · document type · received date · effective date · expiry date · required minimum (from policy) · actual (from the document) · status · notes. Status rules:

- **Complete**: received, meets the requirement, not expiring within the window.
- **Missing**: required and not received.
- **Expiring**: expiry within the warning window.
- **Expired**: expiry date before today.
- **Shortfall**: received but below the requirement (wrong form, low limit, missing wording).

W-9 and W-8 forms: W-9 has no expiry but should be refreshed when details change; a W-8BEN/W-8BEN-E generally remains valid until the end of the third calendar year after signing (IRS instructions), unless facts change.

## Step 2: read insurance certificates

From an ACORD 25 (Certificate of Liability Insurance) or the local equivalent, extract per coverage line: insurer, policy number (mask all but the last 4 characters), effective and expiry dates, each limit (each occurrence, general aggregate, products-completed operations, auto combined single limit, umbrella each occurrence, workers' comp statutory and employer's liability). Check the "additional insured" and "waiver of subrogation" boxes per line and the description of operations wording against the policy (e.g. "<Company> is named as additional insured with respect to general liability"). Check the certificate holder name.

Note on the output that a COI is evidence of coverage only; it does not amend the policy (ACORD 25 itself says so). Where the contract requires an additional insured endorsement, ask for the endorsement, not just the certificate.

Flag every shortfall with required vs actual.

## Step 3: bank details and fraud risk

Any new or changed bank details are a fraud risk (business email compromise):

- Never update bank details from an email, PDF or phone call that came in alone, even from a known address.
- Call-back check: call the supplier on a phone number already on file (from the contract or prior records), not one in the request; confirm the change with a known contact; get a second internal approver; record who called, when, and the number used.
- Flag any request that pairs a bank change with urgency, a new contact, or a lookalike domain.

## Step 4: drafts

For each supplier with anything Missing, Expiring, Expired or Shortfall, draft one request email listing only what it still owes, the requirement for each (e.g. "general liability at least <limit from policy> per occurrence, naming <Company> as additional insured"), and the due date. Mark "Draft — for you to send." Do not send.

## Masking

In every output, mask tax IDs (EIN, SSN, VAT) and bank account or IBAN numbers to the last 4 characters (`•••• 6789`). Never write full numbers, even if the source shows them.

## Output

```
# Vendor document status · as of <date> · warning window <n> days

Summary: Complete <n> · Missing <n> · Expiring <n> · Expired <n> · Shortfall <n>

| Supplier | Type | Document | Received | Expires | Required | Actual | Status | Note |
|---|---|---|---|---|---|---|---|---|

## Insurance shortfalls
| Supplier | Coverage | Required | On certificate | Gap |

## Bank detail changes pending verification
| Supplier | Requested via | Call-back done? | Approver | Status |

## Request drafts (not sent)
To: <supplier contact role> — Subject: Documents needed for <Company> vendor file — Body: <>
```
