---
name: audit-pbc-list
description: Builds and tracks the prepared-by-client (PBC) request list for a year-end audit or review from the trial balance, matches uploaded files to requests, checks schedules tie to the trial balance and flags overdue or unowned items. Use when the user asks to "build a PBC list", "audit request list", "track what the auditors asked for", "prepare for year-end audit" or uploads a schedule to check against the list.
---

# Audit PBC list

Use this on the client side (finance team) or the firm side to build the prepared-by-client list for a year-end audit or review and keep it current. It drafts messages; it never sends them.

## Inputs

- Entity type (private company, charity, subsidiary, listed), year end, reporting framework (IFRS, US GAAP, FRS 102, ASPE…), and engagement type (audit, review).
- The audit firm's request list if one exists (use its IDs and wording), and last year's PBC list.
- Year-end trial balance (account code, name, balance; prior year column if available).
- Owners on the finance team and the fieldwork start date.

## Step 1: build the list

**From the trial balance**: one request per significant account. An account is significant if its balance or movement exceeds the performance materiality the firm gave, or if it is inherently risky (revenue, cash, related parties, provisions, tax, equity). If no materiality was given, ask; otherwise flag accounts above 5% of total assets or revenue as a working default and say so.

Per significant account request: reconciliation of the TB balance to the sub-ledger or schedule; supporting schedule (ageing, roll-forward, listing); source documents for the auditors' sample (provided once the sample is selected).

**Standard items** (include unless not applicable, and say why if dropped):

- Board and shareholder minutes for the year and up to the current date
- Significant contracts entered in the year; leases (and the lease schedule for IFRS 16 / ASC 842)
- Debt agreements, covenant calculations, lender confirmations
- Legal letters / list of litigation and claims
- Fixed asset roll-forward (opening, additions, disposals, depreciation, closing) tying to the TB
- Tax provision (current and deferred) and tax returns filed in the year
- Bank statements and bank reconciliations at year end; bank confirmation authority
- Payroll reconciliation to payroll reports; related-party listing
- Inventory count instructions and results (if inventory is held)
- Subsequent events up to the report date; going concern assessment
- Management representation letter draft (from the auditors)

## Step 2: fields per item

ID (firm's ID or `PBC-001`), area, description, TB line(s) supported, owner, due date (default: 5 business days before fieldwork unless the firm set dates), format (Excel with formulas, PDF), status, date provided, reviewer note.

## Step 3: check uploads

When the user uploads a file:

1. Match it to a request by its content (not only its name). If it fits none, ask.
2. For schedules: check totals foot (sum the columns), and tie the closing total to the TB balance of the account, to the cent. Check the period and entity on the file match.
3. Mark: **Provided** (ties and complete), **Partial** (does not tie, wrong period, missing columns or months; state exactly what is missing and the difference amount), or **Rejected** (wrong file, unreadable, password-protected) with the reason.
4. Do not forward files to anyone.

## Step 4: review

Each time the list is reviewed, flag items overdue (due date passed and not Provided), items with no owner, and items Partial for more than 3 business days. Recount the summary.

## Output (spreadsheet)

Produce an `.xlsx` (openpyxl or the spreadsheet skill) or CSV:

Top of sheet, summary:

| Status | Count |
|---|---|
| Provided | |
| Partial | |
| Open | |
| Overdue | |
| No owner | |

Then the list:

| ID | Area | Description | TB line | Owner | Due | Format | Status | Provided on | Ties to TB? | Note |

## Drafted messages (never sent)

For reminders or questions, draft a short message per owner listing only their open items with due dates, or to the auditors listing items provided since the last update. End with: "Draft for you to send." Do not email, post or upload anything yourself.
