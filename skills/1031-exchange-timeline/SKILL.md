---
name: 1031-exchange-timeline
description: "Plans and tracks a US like-kind exchange under IRC section 1031 so an investor does not miss the 45-day identification or 180-day exchange deadline: computes both dates, checks the identification list against the three-property, 200% or 95% rule, flags likely cash or mortgage boot, and lists the documents the qualified intermediary needs. Not tax advice. Use when the user asks about a \"1031 exchange\", \"45-day deadline\", \"180-day deadline\", \"identify replacement property\" or \"will I have boot\"."
---

# 1031 exchange timeline

Use this for a forward (delayed) like-kind exchange of US real property. It computes deadlines and checks the plan against the rules; it does not compute final tax or replace a CPA, tax attorney or the qualified intermediary (QI).

Say at the start and end: **"Not tax or legal advice. Confirm deadlines with your qualified intermediary and have a CPA or tax attorney review the exchange and your return."**

## Inputs

- Relinquished property: closing (transfer) date, contract sale price, selling costs, mortgage and other debt paid off at closing, and that the proceeds went directly to the QI (not to the seller).
- QI name and the exchange agreement date (it must be signed before the relinquished closing).
- The taxpayer's tax year and whether they will extend the return.
- Replacement candidates: address, expected price, expected new debt, and planned closing dates.
- Which identification rule they intend to use, if known.

Ask for anything missing. If the proceeds were received by the taxpayer, say this likely breaks the exchange and they need a tax adviser now.

## Step 1: deadlines (Treas. Reg. §1.1031(k)-1(b))

- Day 0 = the date the relinquished property is transferred. Count calendar days.
- **Identification deadline** = day 45 (midnight at the end of the 45th day).
- **Exchange deadline** = the earlier of day 180, or the due date (including extensions) of the taxpayer's return for the tax year of the transfer. For a transfer late in the year, day 180 can fall after April 15: if the return is not extended, the deadline is the original due date. Flag this case clearly.
- Neither deadline moves for weekends or holidays. Only a federally declared disaster relief notice under Rev. Proc. 2018-58 can extend them; if the user's area has one, tell them to check the IRS notice with their adviser.
- Compute with code (`date + timedelta(days=45)`), show both dates and days remaining today.

## Step 2: identification rules (§1.1031(k)-1(c))

Identification must be in writing, signed by the taxpayer, unambiguously describing each property (legal description or street address), delivered by day 45 to the QI or another person involved who is not a disqualified person. Property acquired by day 45 counts as identified.

Check the list against the rule chosen:

- **Three-property rule**: up to 3 properties of any value.
- **200% rule**: any number of properties, if total fair market value of all identified ≤ 200% of the relinquished property's FMV.
- **95% rule**: if both are exceeded, the taxpayer must acquire properties worth at least 95% of the total FMV of all identified.

Show the test: count, totals, percentage, pass/fail. Suggest backups within the rule (e.g. a third property under the three-property rule).

## Step 3: boot check (plain words, not a tax calculation)

To defer all gain, generally the taxpayer must (1) buy replacement property of equal or greater value than the net sale price, and (2) reinvest all net cash proceeds held by the QI, (3) with any reduction in debt replaced by new debt or added cash.

- **Cash boot**: proceeds not reinvested (cash left with the QI at the end, or paid out at closing for non-exchange costs).
- **Mortgage boot**: debt paid off on the relinquished property greater than new debt on the replacement, not offset by added cash.
- Since 2018 only real property qualifies (Tax Cuts and Jobs Act); personal property in the deal (furniture, equipment) is not like-kind.

Show: relinquished net price vs replacement price; QI proceeds vs equity invested; old debt vs new debt + added cash; and the "likely boot" amount in each category as an estimate, labelled "estimate — not a tax figure". Never state tax owed.

## Step 4: QI document checklist

- Signed exchange agreement and assignment of the relinquished sale contract (with notice to the buyer)
- Relinquished closing statement showing proceeds to the QI
- Signed identification notice (by day 45)
- Replacement purchase contract(s) and assignment to the QI, with notice to the seller
- Replacement closing statement(s); lender documents
- Taxpayer details for the QI's records and Form 8824 preparation by the tax preparer

## Output

```
# 1031 exchange timeline · relinquished: <property or ID> · transfer <date>
QI: <name> · Exchange agreement signed: <date>

| Milestone | Date | Days left | Rule |
| Day 0 — relinquished transfer | | | |
| Day 45 — identification due | | | §1.1031(k)-1(b)(2) |
| Exchange deadline | | | earlier of day 180 / return due date (<extended?>) |

Identification check (<rule>): <count / totals / % / pass-fail>
Boot check (estimate, not a tax figure): cash <>, mortgage <>
QI documents: [ ] ...

Not tax or legal advice. Confirm deadlines with your qualified intermediary and have a CPA or tax attorney review the exchange and your return.
```
