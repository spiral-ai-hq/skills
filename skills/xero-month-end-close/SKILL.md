---
name: xero-month-end-close
description: "Runs a month-end close checklist against a live Xero organisation through a Xero connector or the Xero Accounting API: trial balance, bank reconciliations, AR and AP control ties per currency, draft and unapproved documents, late manual journals and suspense balances, with proposed (never posted) accruals and a close checklist. Use when the user asks to \"close the month in Xero\", \"month-end checklist\", \"Xero reconciliation status\", \"what is left to close\" or \"is the period ready to lock\"."
---

# Xero month-end close

Use this with a connected Xero organisation to check close readiness for one month and report what is done and what is open. It reads; it proposes journals but never posts them, and it does not set lock dates.

Note in the output: "Bookkeeping support, not accounting or tax advice; the responsible accountant reviews and approves every journal."

## Step 0: confirm scope

1. Confirm the organisation by name and the Xero tenant ID the connector uses (`GET https://api.xero.com/connections` lists tenants). If there are several, ask which one.
2. Confirm the period end date (e.g. 2026-11-30) and the base currency (`GET /api.xro/2.0/Organisation` → `BaseCurrency`).
3. Read lock dates from the same call: `PeriodLockDate` and `EndOfYearLockDate`. If the period is already locked, say so: anything found needs an adviser-level unlock to fix.

Use the connector's tools if one is connected (read their schemas first); otherwise the Accounting API at `https://api.xero.com/api.xro/2.0/` with the `xero-tenant-id` header and an OAuth 2.0 token from the user's app. Never ask for a token in chat.

## Step 1: pull the data

| Data | Accounting API |
|---|---|
| Trial balance at period end | `GET Reports/TrialBalance?date=YYYY-MM-DD` |
| Balance sheet at period end | `GET Reports/BalanceSheet?date=YYYY-MM-DD` |
| Bank accounts and balances | `GET Accounts?where=Type=="BANK"`; `GET Reports/BankSummary?fromDate=&toDate=` |
| Unreconciled account transactions | `GET BankTransactions?where=IsReconciled==false AND Date<=DateTime(YYYY,MM,DD)` |
| Open receivables / payables | `GET Invoices?Statuses=AUTHORISED&where=Type=="ACCREC"` (and `"ACCPAY"`), paged with `page=` |
| Drafts and awaiting approval in the period | `GET Invoices?Statuses=DRAFT,SUBMITTED&where=Date>=DateTime(...) AND Date<=DateTime(...)` |
| Manual journals | `GET ManualJournals?where=Date<=DateTime(period end)` with `If-Modified-Since` set to the period end, to find journals entered after it |

The Accounting API does not list unreconciled **bank statement lines** directly. Ask the user to export the Bank Reconciliation Summary report for each bank account at the period end (Accounting › Reports in Xero), or read it if the connector provides it.

## Step 2: checks

1. **Bank**: per account, statement balance (from the reconciliation summary) vs Xero balance; count and age of unreconciled statement lines; list items older than 30 days. A difference with no unreconciled lines to explain it = blocker.
2. **AR and AP control ties**: sum of `AmountDue` on open invoices (converted at the invoice's `CurrencyRate` only for the base-currency check), compared with the Accounts Receivable / Accounts Payable balance on the trial balance. Tie per currency, to the cent. List any difference and its likely cause (credit notes, overpayments, prepayments, journals posted to the control account).
3. **Unapproved documents**: drafts and awaiting-approval invoices and bills dated in the period: count, total, oldest.
4. **Late manual journals**: journals dated on or before the period end but created or modified after it.
5. **Suspense and clearing accounts**: any account named or used as suspense, clearing, wages clearing, payment provider clearing (Stripe, PayPal) or rounding with a non-zero balance.
6. **Trial balance sanity**: negative balances on asset or liability accounts that should not be negative; GST/VAT control accounts against the latest return.

## Step 3: propose journals (never post)

For each proposed journal give: date, accounts, debit/credit, amount, narration, working (the calculation), and source document (invoice, contract, fixed asset register).

- **Accruals**: services received in the period without a bill (from recurring bills missing this month, contracts, or the user's list).
- **Prepayment releases**: from the prepayment schedule (amount ÷ months of cover).
- **Depreciation**: if Xero fixed assets are used, the user runs depreciation in Fixed Assets; otherwise compute from the register and the stated method.

Mark every proposed journal "for review". Post only if the user explicitly asks after review, and even then prefer the user posting it in Xero.

## Output

```
# Month-end close · <organisation> · period ending <date> · base <currency>
Lock dates: period <>, end of year <> · Data read at <timestamp>

## Close checklist
| Task | Status (done / open / blocked) | Evidence | Owner |
| Bank rec: <account> | | statement <> vs Xero <>, <n> unreconciled (<n> >30 days) | |
| AR control tie (<currency>) | | aged total <> vs TB <>, diff <> | |
| AP control tie (<currency>) | | | |
| Drafts/awaiting approval in period | | <n>, total <> | |
| Manual journals after period end | | <n> | |
| Suspense/clearing balances | | <account: balance> | |
| Accruals / prepayments / depreciation | | <n> proposed | |

## Blockers
1. ...

## Proposed journals (for review, not posted)
| # | Date | Account | Debit | Credit | Narration | Working | Source |

Next: when every blocker is cleared, set the period lock date in Xero (Settings › Advanced › Financial settings) — shall I list what to confirm first?
```

Ask before any lock date change; the user sets it in Xero.
