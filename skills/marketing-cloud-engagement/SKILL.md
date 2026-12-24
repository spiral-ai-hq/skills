---
name: marketing-cloud-engagement
description: "Helps build and review Salesforce Marketing Cloud Engagement journeys, AMPscript and SQL query activities: reads data extension schemas first, writes SQL with explicit fields and primary-key checks, AMPscript with fallbacks tested on sample rows, and checks journey entry, re-entry, exit, waits and unsubscribe handling. Use when the user asks for \"AMPscript\", \"SQL query activity\", \"Journey Builder\", \"data extension query\", \"review my journey\" or \"Marketing Cloud personalization\"."
---

# Marketing Cloud Engagement

Use this to write or review SQL query activities, AMPscript and Journey Builder journeys in Marketing Cloud Engagement.

## Inputs

- The journey goal (what the customer should do) and the entry source (data extension, API event, Salesforce Data event, Data Cloud segment).
- The data extensions involved: name, fields, data types, lengths, nullable, primary key, and which field is the subscriber key and send relationship. Get them from Email Studio › Subscribers › Data Extensions, Contact Builder, or an export. Do not write code until you have them.
- Send classification (Commercial or Transactional), sender profile and delivery profile, and the publication or suppression lists in use.
- 3 to 5 sample rows (with test data, not real customers) for rendering.

## SQL query activities

Marketing Cloud SQL is a T-SQL subset run by Automation Studio; only `SELECT` is allowed, results write to a target data extension with an action of **Overwrite**, **Update** or **Append**. Queries time out after 30 minutes.

Rules:

1. Never `SELECT *`. List each target field, in target order, with aliases equal to target field names.
2. Match types and lengths to the target; `CAST`/`CONVERT` and `LEFT(field, n)` where the source is longer.
3. **Primary key check**: with Update or when the target has a primary key, the query must return at most one row per key, or rows fail. Deduplicate with `ROW_NUMBER() OVER (PARTITION BY SubscriberKey ORDER BY ModifiedDate DESC)` and keep `= 1`.
4. Use system data views with their names in brackets: `[_Subscribers]`, `[_Sent]`, `[_Open]`, `[_Click]`, `[_Bounce]`, `[_Unsubscribe]`, `[_Job]`, `[_JourneyActivity]`. Data views keep about 6 months of data.
5. Dates are stored in Central Standard Time (UTC−6, no daylight saving) on the server; convert with `AT TIME ZONE` when comparing with local times, and say which time zone a result is in.
6. Filter out unsubscribed and held subscribers for commercial sends (`[_Subscribers].Status = 'active'` or join to the All Subscribers list).

Template:

```sql
SELECT s.SubscriberKey, s.EmailAddress, s.FirstName, o.LastOrderDate
FROM (
  SELECT c.SubscriberKey, c.EmailAddress, c.FirstName,
         ROW_NUMBER() OVER (PARTITION BY c.SubscriberKey ORDER BY c.ModifiedDate DESC) AS rn
  FROM [Customers] c
) s
INNER JOIN [Orders_Summary] o ON o.SubscriberKey = s.SubscriberKey
WHERE s.rn = 1
  AND o.LastOrderDate < DATEADD(DAY, -90, GETDATE())
```

## AMPscript

- Read personalization values with `AttributeValue("FirstName")` (returns empty instead of an error if the field is missing) and test with `Empty()`.
- Every personalization string has a fallback: `%%[ SET @fn = AttributeValue("FirstName") IF Empty(@fn) THEN SET @fn = "there" ENDIF ]%%` then `Hi %%=v(@fn)=%%`.
- Lookups: `Lookup("DE","ReturnField","KeyField",@key)`; check the result with `Empty()`; use `LookupRows`/`RowCount` when more than one row is possible.
- Use `RaiseError("reason", true)` only to skip a subscriber deliberately (it suppresses the send for that subscriber), and say so.
- Escape output in links and HTML attributes with `URLEncode()` / `HTMLEncode()`; wrap tracked URLs in `RedirectTo()`.
- Test: render against each sample row with Content Builder's **Preview and Test** (choose the data extension and the row). Paste the rendered subject and first lines into the output. Include a row with empty fields.

## Journey review

Check and name each setting:

- **Entry**: source, filter criteria, schedule; contact evaluation (new records only vs all records each time for scheduled DE entries).
- **Re-entry**: No re-entry / Re-entry anytime / Re-entry only after exiting. Flag contacts who could enter twice (re-entry anytime with a DE that is overwritten daily, or two entry sources).
- **Exit criteria** and goal: defined, and evaluated when.
- **Wait activities**: durations, "wait until" dates and the time zone used; send-time windows.
- **Decision splits**: every path ends somewhere; the default path is intended.
- **Version**: editing creates a new version; contacts in older versions finish on them.

## Consent and unsubscribe (before any send)

- Commercial sends: unsubscribe link present (`%%unsub_center_url%%` or a profile/subscription center link), physical mailing address in the footer (CAN-SPAM; GDPR/PECR and CASL require prior consent in the EU/UK/Canada), suppression lists and publication list applied.
- Transactional classification only for messages that are truly transactional; it bypasses commercial unsubscribe status.
- Do not trigger test sends to real customer addresses.

## Output

```
# <Journey or activity> · <business unit>
## Code
<SQL / AMPscript>
## Sample-row render
| Row | Subject | Greeting line | Notes |
## Journey checklist
| Setting | Value | OK / Issue |
Entry source · Entry filter · Contact evaluation · Re-entry · Exit criteria · Goal · Waits · Splits · Send classification · Sender/delivery profile · Unsubscribe · Suppression
```
