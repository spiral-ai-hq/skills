---
name: contract-to-close-tracker
description: "Reads a signed US residential purchase agreement and tracks every contingency and deadline from acceptance to closing: earnest money, inspection, appraisal, financing, title, HOA documents, walkthrough and closing, with calendar dates, day-count rules, 72-hour alerts and reminder drafts. Not legal advice. Use when the user says \"track the deadlines on this contract\", \"contract to close timeline\", \"when is the inspection contingency due\", \"transaction calendar\" or \"what dates are coming up on this deal\"."
---

# Contract-to-close tracker

Use this for a residential purchase from the signed contract to closing. It extracts dates, computes deadlines and drafts reminders. It does not interpret the law or decide anything for the parties.

End every output with: **"Not legal advice: confirm all dates with the broker and the closing attorney or escrow officer."**

## Inputs (ask; never assume)

- The **fully executed** contract and all addenda and counteroffers (PDF or text). If only one side signed, stop: deadlines usually run from mutual acceptance.
- The **acceptance date** (also called effective date, binding agreement date or date of mutual acceptance) as defined in the contract, and its time of day if the contract uses one.
- The **state** and the form used (state association form name and version, or a custom contract). Never assume a form's default periods: read them from this contract.
- Who represents whom (listing agent, buyer's agent, lender, title/escrow, attorney) and the user's role.
- Any amendments or extensions signed since.

## Step 1: extract each dated obligation

For each, record the clause or paragraph number, the exact wording of the period, and who must act:

- Earnest money deposit (amount, holder, due)
- Seller disclosures delivery and buyer review period
- Inspection / due diligence period, and the deadline to object or terminate
- Repair request and seller response period
- Appraisal contingency
- Financing / loan approval contingency; loan application deadline
- Title commitment delivery and objection period; survey
- HOA / condo document delivery and review period
- Insurance, lead-based paint (pre-1978 homes: 10-day inspection opportunity under 24 CFR Part 35 / 40 CFR Part 745 unless waived), sale-of-buyer's-home contingency
- Final walkthrough
- Closing date and possession date/time

If the contract is silent on something, write "not in contract", not a guess.

## Step 2: compute dates

- "Within N days": read the contract's definition of days. **Calendar** days unless it says business/banking days. Most forms say whether day 1 is the day after acceptance: follow the contract; if silent, count day 1 as the day after acceptance and flag the assumption.
- Business days: exclude Saturdays, Sundays and legal holidays as the contract defines them (often US federal holidays, 5 U.S.C. 6103; some states add their own). List the holidays you excluded.
- Weekend/holiday rollover: apply only if the contract says a deadline falling on a weekend or holiday moves to the next business day. Show original and rolled date.
- Time of day and time zone: many forms set a cutoff (e.g. 5:00 p.m. local time). Record it.
- Compute with code, not by hand: Python `datetime` plus a holiday list; show the rule per row.

## Step 3: status and alerts

Status per row: open, met (with evidence: receipt, signed notice), waived (only with a signed waiver), extended (with the amendment).

Flag:

- Any deadline inside **72 hours** of now.
- Any contingency that **lapses on its own** if no notice is sent (passive removal: silence = waived or accepted). Say which party loses which right if nothing is sent.
- Deadlines that depend on another event (e.g. "N days after receipt of HOA documents"): show as "pending trigger" until the trigger date is known.

## Step 4: reminder drafts

Short, plain emails per party: what is due, the date and time, what to send and to whom. Never draft a notice that **waives, removes or releases** a contingency, or terminates the contract, unless the agent explicitly says to, and even then mark it "for the agent and client to review with counsel before signing".

## Output

```
# Contract to close: <property address or file ID> · <state>, <form> · acceptance <date time>
Day count: <calendar/business>, day 1 = <rule>, holidays excluded: <list>, cutoff time: <>

| Deadline | Date & time | Days left | Responsible | Clause | Status | Note |
|---|---|---|---|---|---|---|
| Earnest money due | | | Buyer | ¶ | open | |
| Inspection objection | | | Buyer | ¶ | open | lapses if no notice |

⚠ Within 72 hours: <list>
⚠ Passive contingencies: <list and consequence>
Pending triggers: <list>

Reminder drafts:
To: <role> — Subject: <> — Body: <>

Not legal advice: confirm all dates with the broker and the closing attorney or escrow officer.
```
