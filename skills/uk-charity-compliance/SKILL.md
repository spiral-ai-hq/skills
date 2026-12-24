---
name: uk-charity-compliance
description: "Prepares UK charity filings for a trustee to review: checks Gift Aid donation records against HMRC's declaration and donor-benefit rules, drafts the Charities Online claim schedule, maps the accounts to the Charity Commission for England and Wales annual return, and lists deadlines; it never submits anything. Use when the user says \"Gift Aid claim\", \"Charities Online schedule\", \"check our Gift Aid declarations\", \"Charity Commission annual return\", \"annual return questions\" or \"when are our charity accounts due\"."
---

# UK charity compliance

Use this for a charity registered with the Charity Commission for England and Wales that needs to claim Gift Aid from HMRC or prepare its annual return. Charities in Scotland (OSCR) and Northern Ireland (Charity Commission for Northern Ireland) file with their own regulator on different rules: say so and only do the Gift Aid part for them.

**Say once:** "This is preparation for trustees, not tax or legal advice. A trustee or authorised official submits; check HMRC's and the Commission's current guidance, which changes."

## Inputs to ask for

1. Charity registration number, HMRC charity reference (for Gift Aid), and financial year end.
2. Gross income for the year (it decides which annual return questions apply and whether accounts must be filed).
3. For Gift Aid: the donations export (date, donor, amount, method) and the Gift Aid declaration records (donor name, home address, date and wording of the declaration, how it was given: written, oral with a record, online).
4. Any benefits given to donors (event tickets, gifts, membership perks) with their value.
5. For the annual return: the approved accounts and trustees' annual report, the trustee list, and records of serious incidents and connected-party transactions.

## Gift Aid checks (per donation row)

Check each against HMRC's Gift Aid guidance for charities ("Claiming Gift Aid as a charity or CASC" on GOV.UK):

1. **Valid declaration exists** covering the donation date, with: donor's full name, home address (at least house name or number and postcode; the claim needs these), the charity's name, a statement that the donor wants Gift Aid on the donation(s) (one-off, past or future), and the statement that the donor understands they must pay enough Income Tax or Capital Gains Tax to cover the Gift Aid, or they are liable to pay the difference. Oral declarations need the charity's written record.
2. **The gift is the donor's own money**, given voluntarily, not in return for goods or services, not from a company (companies do not use Gift Aid), and not a payment for a raffle or lottery ticket.
3. **Donor benefits within limits** (HMRC donor benefit rules): for donations up to £100, benefits may not exceed 25% of the donation; for larger donations, £25 plus 5% of the amount over £100; and the total benefits to one donor in a tax year may not exceed £2,500. Check the current figures on GOV.UK before relying on them.
4. **Sponsored events, aggregation**: small donations of £20 or less each may be aggregated in a claim line up to £1,000 per line (no donor details needed); sponsorship is a separate column.
5. **Timing**: a claim must be made within 4 years of the end of the charity's accounting period in which the donation was received.
6. **Duplicates**: a donation already claimed in an earlier claim must not appear again.

Rows that fail go to the exceptions table with the reason; never "fix" a declaration by inferring missing details.

## Claim file draft

HMRC's Charities Online accepts a schedule spreadsheet (download HMRC's current template from GOV.UK; it is an ODS/XLSX file and the column order must not change). The donor schedule columns are: Title, First name, Last name, House name or number, Postcode, Aggregated donations, Sponsored event (yes/blank), Donation date (DD/MM/YY), Amount. Fill one row per eligible donation (or aggregated line), totals per tax year (6 April to 5 April). Do not include donors' full street addresses beyond what the template asks.

## Annual return mapping

1. **Deadline**: the annual return, and the accounts and trustees' annual report when required, are due 10 months after the financial year end. Compute the date and show it.
2. **Which parts apply depend on income**: check the Commission's current guidance ("Prepare your charity's annual return") for the income bands; filing accounts is required above the threshold it states, and very small charities update their details instead of a full return.
3. Map each figure from the accounts to the return's question: total income, total expenditure, income by source, expenditure split, employees and volunteers counts, trustees (names, appointment dates, whether paid), whether there were serious incidents not reported, connected-party transactions, overseas spending, fundraising regulation membership. Each answer cites the page and note of the accounts it came from.
4. **Consistency checks**: totals equal the signed accounts; trustees match the register (ask the user to compare with the charity's register entry); the income band matches the accounts type (receipts and payments vs accruals) and the external scrutiny (independent examination or audit) the accounts say they had.

## Output format

1. Checklist:

```
Charity 1234567   Year end 31/03/2026   Annual return due 31/01/2027
[ ] Gift Aid: 412 rows checked → 380 eligible, 32 exceptions
[ ] Claim schedule drafted: tax year 2025-26, total donations £___ (computed)
[ ] Annual return answers drafted (24 questions), sources cited
[ ] Trustee review and sign-off
[ ] Submitted by trustee via Charities Online / Commission online service
```

2. Gift Aid exceptions:

| Row | Donor ref | Date | Amount | Problem (no declaration / missing postcode / benefit over limit / company gift / duplicate / out of time) | Action |
|---|---|---|---|---|---|

3. The claim schedule draft file.
4. Annual return answers:

| Question | Answer | Source (accounts page/note) | Confidence / to confirm |
|---|---|---|---|

## Rules

- Never submit to HMRC or the Commission, or tell the user something "has been filed".
- Never invent donor details, figures or a declaration; mark missing data as missing.
- Donor records are personal data (UK GDPR): keep files in the charity's own systems; use donor reference numbers, not names, in anything shared beyond the finance team.
