---
name: multilingual-reply-check
description: Checks a translated customer-support reply before it is sent, against the team's glossary, do-not-translate terms, formality level, local date and number formats and channel length, using a back-translation to catch meaning changes, and returns the corrected reply with a list of changes. Use when the user says "check this translation", "review my French/German/Spanish reply", "is this reply OK in Japanese", or "proofread a translated support answer".
---

# Multilingual reply check

Use this when a support reply has been written or machine-translated into the customer's language and must be checked before it goes out.

## Inputs

- The customer's latest message (to detect the language).
- The source reply (usually English) and the translated draft.
- The team's glossary: a CSV, spreadsheet, TBX file (ISO 30042) or list with columns like `source term, target language, approved translation`, plus a do-not-translate list (product, feature and plan names).
- The channel: chat, email, social, SMS.

If the glossary is missing, ask for it once. If the user has none, continue but say glossary checks were skipped, and treat capitalised product and plan names in the source as do-not-translate.

If only the translation is given, ask for the source reply; without it, the meaning check compares against the customer's question instead and is weaker: say so.

## Steps

1. **Detect the language from the customer's latest message**, not the account's language setting or earlier messages. Name it with a BCP 47 tag (`fr-FR`, `fr-CA`, `de-DE`, `de-CH`, `pt-BR`, `es-MX`, `ja-JP`). Use regional clues (spelling, currency, "vous" vs Quebec usage, `ß` vs `ss`). If the message is too short or mixed, say which language you chose and why. If the draft is in a different language than the customer wrote in, that is the first finding.
2. **Load the glossary and do-not-translate list.** For each glossary term in the source, check the draft uses the approved translation. For each do-not-translate term, check it appears exactly as in the source (same case, no inflection added inside the name, no translated plan name like "Plan Professionnel" for "Pro plan" unless the glossary says so).
3. **Back-translate** the draft into English yourself, sentence by sentence, literally (keep the draft's meaning, do not smooth it). Put the source and back-translation side by side and flag any:
   - Changed meaning, commitment or scope ("we will refund" vs "we may refund"; "within 24 hours" vs "in 24 hours").
   - Dropped or added sentences, steps, links or warnings.
   - Negation flips and changed conditions ("unless", "only if").
   - Numbers, amounts, dates, version numbers or UI labels that differ.
4. **Check formality.** Use the team's stated register; if none, use the formal register for customer support:
   - French: `vous` (not `tu`); German: `Sie` with capitalised `Ihr/Ihnen` (not `du`); Spanish: `usted` in most of Latin America and formal Spain contexts, or the team's chosen `tú`; Italian: `Lei`; Dutch: `u` or the brand's chosen `je`; Portuguese: `você` (pt-BR) or `o senhor/a senhora`/third-person forms (pt-PT); Japanese: polite `です/ます` form, with `お客様` rather than `あなた`; Korean: `합니다/해요` polite forms.
   Flag every switch of register within the reply.
5. **Check local formats** with Unicode CLDR conventions for the detected locale:
   - Dates: `en-US` 12/24/2026, `en-GB` 24/12/2026, `de-DE` 24.12.2026, `fr-FR` 24/12/2026, `ja-JP` 2026/12/24. Prefer spelled-out months in email to avoid ambiguity ("24 December 2026", "24. Dezember 2026").
   - Numbers: `en` 1,234.56; `de-DE` 1.234,56; `fr-FR` 1 234,56 (narrow no-break space); `de-CH` 1’234.56.
   - Currency: amount and ISO 4217 code or symbol placed as the locale does (`12,50 €` in `fr-FR`/`de-DE`, `€12.50` in `en-IE`).
   - Times: 24-hour clock outside `en-US`; give the time zone.
   - UI labels: use the product's localized label text if the product is localized; otherwise keep the English label in quotes.
   To verify a format if Python is available: `python3 -c "from babel.dates import format_date; import datetime; print(format_date(datetime.date(2026,12,24), format='long', locale='de_DE'))"` (needs `pip install babel`). In Node: `new Intl.DateTimeFormat('de-DE',{dateStyle:'long'}).format(new Date('2026-12-24'))`.
6. **Check length for the channel:** chat 1-4 sentences; email a greeting, a few short paragraphs (each up to about 3 sentences) and a sign-off; SMS within 160 GSM-7 characters per segment (70 if the text needs UCS-2, which most non-Latin scripts and many accented characters do). Trim without dropping a step or commitment.
7. **Check the rest:** greeting and sign-off natural for the locale, the customer's name spelled exactly as they wrote it, links point to the localized help article if one exists, no leftover source-language words.
8. **Write the corrected reply** with the smallest edits that fix each finding. Keep the author's wording wherever it was correct.

## Limits

Your back-translation is a check, not a certified translation. For legal, medical, safety or financial wording (terms of service, refunds with legal effect, health information), say the reply should be reviewed by a qualified native speaker before sending.

## Output

```
Language: fr-FR (from customer's message of <date>) · Channel: email · Glossary: <name> (<n> terms checked)

Corrected reply:
<full corrected reply>

Changes
| # | Original (draft) | Corrected | Why |
| 1 | "votre plan Professionnel" | "votre forfait Pro" | Glossary: "Pro plan" → "forfait Pro"; plan name not translated |
| 2 | "tu peux" | "vous pouvez" | Formality: team register is vous |
| 3 | "12/24/2026" | "24 décembre 2026" | Date in fr-FR format |

Meaning check: <"matches source" or each mismatch with source line and back-translation>
Not checked: <anything skipped, for example "no glossary provided">
```
