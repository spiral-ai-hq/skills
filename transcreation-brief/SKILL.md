---
name: transcreation-brief
description: Writes a per-market transcreation brief for marketing or campaign copy before anyone translates it, separating fixed claims and legal lines from what may be adapted, listing cultural risks and proposing directions with back-translations. Use when the user says "transcreation brief", "localize this campaign", "adapt this slogan for Japan/Germany/Brazil", "will this tagline work in other markets" or is preparing copy for local agencies or translators.
---

# Transcreation brief

Use this before campaign, ad, packaging or brand copy goes to translators or local agencies, so each market knows what it may change and what it must keep.

## Inputs to ask for

Ask in one message for what is missing:

1. The source copy, line by line (headline, subhead, body, CTA, legal lines, alt text, voice-over script), and the format (banner, video, OOH, email, app store).
2. The product and the single message the campaign must land.
3. The audience (age, segment, B2B or B2C) and the tone of voice guide, if any.
4. The call to action and where it leads (store, landing page, sign-up).
5. Target markets as language + country (e.g. `fr-CA` is not `fr-FR`; `es-MX` is not `es-ES`).
6. The brand glossary: names and terms that must not be translated, and terms that are banned.
7. Any visuals that will run with the copy (colors, gestures, people, settings, food, animals).

If the user has no glossary, build a short one from the copy (product names, feature names, trademarks) and ask them to confirm it.

## Steps

1. **Split every line into fixed and flexible.**
   - Fixed: product and brand names, trademarks (™/®), regulated claims ("clinically proven", "up to 50% faster", "free"), legal and disclaimer lines, prices and offers (keep as variables such as `{price}`, `{offer_end_date}`; never translate a figure), URLs, legal entity names.
   - Flexible: idioms, puns, humour, cultural references, rhythm and rhyme, imagery, the CTA wording (its intent is fixed, its words are not).
2. **Write the intent of every line** in one plain sentence ("make the reader feel the product saves them a morning"). Translators adapt intent, not words.
3. **Check each market for cultural risk.** For each line and visual, check:
   - Wordplay or double meanings that do not exist in the target language, or create an unwanted one (check slang and regional meanings).
   - Colours, numbers, gestures and animals with local meanings (e.g. white for mourning in parts of East Asia, the number 4 in Chinese, Japanese and Korean markets, the thumbs-up or OK gesture in some regions).
   - Dates and holidays the timing collides with (Ramadan, Lunar New Year, Golden Week, Diwali, local elections, national days of mourning).
   - Formality: tu/vous, du/Sie, tú/usted, Japanese keigo level; pick one per market and state it.
   - Local competitors' slogans that the proposal might echo; search for the exact proposed phrase in quotes before recommending it.
   - Character limits: German and Finnish often run 20–35% longer than English; CJK runs shorter but needs larger type. Note every field with a hard limit.
   - Script and layout: right-to-left (Arabic, Hebrew) flips layout and arrows; check any visual that implies left-to-right reading.
4. **Propose two or three directions per flexible line, per market.** Each direction has: the target-language line, a literal back-translation into the source language, and one sentence on why it fits this market. Mark one as recommended.
5. **Flag what needs review.**
   - Claims that need local legal or regulatory review (comparative advertising, health, "free", environmental or green claims, financial promises, claims aimed at children). Say "needs local legal review"; do not decide legality yourself.
   - Any proposed word that is on the brand's banned list, or a trademark that is not registered in that market (ask the user to check).
6. **Write the brief.** One section per market, using the template below. Keep the fixed lines verbatim.

## Output format

For each market:

```
## Market: de-DE  (formality: Sie)   Channels: social video, banner 300x250
Campaign message: <one sentence>
Must keep: <brand names, claims, legal lines, variables>
Do not use: <banned terms>
Deadline for local review: <date or "ask">
```

| Line | Source | Intent | Constraint | Suggested direction (recommended first) | Back-translation | Risk |
|---|---|---|---|---|---|---|
| H1 | Wake up to better | Promise of an easier morning | ≤ 25 characters | 1. Der Morgen kann kommen. 2. … | 1. "Morning can come." | Low: no wordplay in source to lose |
| CTA | Grab yours | Prompt purchase now | Button, ≤ 15 characters | Jetzt sichern | "Secure now" | "sichern" common in promos; check not used by named competitor |
| Legal | *Up to 2x faster… | Fixed claim | Verbatim meaning, local legal review | (translate only) | — | Comparative claim: needs local legal review |

Close with a list: open questions for the user, lines flagged for legal review per market, and glossary terms you added.

## Rules

- Never present a back-translation as the final copy; native-speaking copywriters in each market make the final call.
- Never invent statistics, market facts or competitor slogans; if you cannot verify one, say "not verified".
- Keep figures, prices and dates as variables so local teams cannot change them by accident.
