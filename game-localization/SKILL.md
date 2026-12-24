---
name: game-localization
description: Plans and implements game localization, including externalizing text into string tables with stable keys, exporting CSV, PO or XLIFF files for translators, plural and gender handling with CLDR rules or ICU MessageFormat, font coverage for CJK, Cyrillic and Arabic, right-to-left text, text expansion in UI, pseudo-localization and localization QA. Use when a user asks to localize or translate a game, set up Unity Localization, Unreal's Localization Dashboard or Godot translations, add a new language, fix missing glyphs or tofu boxes, handle plurals, or test UI for long German or Russian strings.
---

# Game Localization

Gets a game ready for many languages and keeps strings, fonts, UI and testing under control.

## When to use

- Preparing a game for translation, or adding languages after launch.
- Setting up the engine's localization system.
- Fixing missing characters, broken plurals, clipped text or RTL layout.

## When not to use

- Writing the translations themselves for release. Machine output can be a placeholder for testing; shipped text needs native-speaking translators and review.
- Age ratings and legal text per country; those need the publisher's legal and ratings contacts.

## Before you start

Ask for:

1. Engine and version, and how text is stored today (hard-coded, scripts, data files).
2. Target languages and locales (for example `pt-BR` vs `pt-PT`, `zh-Hans` vs `zh-Hant`).
3. The translation vendor's or tool's preferred file format (CSV, PO, XLIFF, JSON).
4. Fonts in use and their licenses (some licenses limit embedding or modification).
5. Text in images, audio and video that also needs work.

## Workflow

### 1. Externalize every string

- Replace literals with keys: `ui.menu.start`, `dlg.npc_smith.greeting_01`. Keys never change once shipped; the text does.
- Use whole sentences with placeholders, never concatenation: `"{player} found {count} coins"`, not `"found " + n + " coins"`. Word order differs by language.
- Add a context column (where it appears, who speaks, max length) and screenshots for translators.

### 2. Engine setup

- Unity: the Localization package (`com.unity.localization`): String Tables in a Table Collection, `LocalizedString` fields, Smart Strings for placeholders and plurals, CSV or XLIFF export.
- Unreal: wrap text in `FText` (`NSLOCTEXT`, `LOCTEXT`, or text properties in assets); use the Localization Dashboard to gather text, export PO files, import translations and compile.
- Godot: CSV or gettext PO files added under Project Settings > Localization; `tr("KEY")` and `tr_n()` for plurals (PO only); `TranslationServer.set_locale("de")`.
- Custom engines: store tables as JSON or CSV keyed by string ID, loaded per locale, with fallback to the source language.

### 3. Plurals, gender and formatting

- Languages have different plural categories (CLDR: zero, one, two, few, many, other). English has two; Russian and Polish have more; Arabic uses all six. Use ICU MessageFormat, PO plural forms or the engine's plural support, never `if n == 1`.
- Gender and grammatical case: give translators variant strings or select syntax, not word fragments.
- Format numbers, dates and currencies with locale-aware APIs (.NET `CultureInfo`, ICU), not string math.

### 4. Fonts

- Check glyph coverage for every target language. Noto fonts cover most scripts and are under the SIL Open Font License; check the license of any font.
- CJK fonts are large: use dynamic font atlases or per-language subsets. In Unity TextMeshPro, set fallback font assets per language.
- Arabic and Hebrew need right-to-left layout and, for Arabic, letter shaping. Confirm the text renderer supports shaping; some do not by default.
- Thai, Hindi and other complex scripts need shaping too; test them in game, not in a spreadsheet.

### 5. UI and text expansion

- Translations are often longer than English, especially in German, French and Russian, and short UI labels can grow the most. Design buttons and boxes to grow or wrap.
- Use auto-sizing with a minimum font size, and line breaking that respects the language (CJK breaks between characters).
- Mirror layouts for RTL languages where the design calls for it.

### 6. Pseudo-localization

Before real translations, generate a pseudo locale: accented characters, brackets to show truncation, and padding of about 30 to 40 percent. Example: `Start` becomes `[Šţàŕţ~~~~]`. Play through every screen to catch hard-coded text, clipping and missing glyphs.

### 7. Translation hand-off and import

- Export only new or changed strings with their keys, context and limits.
- Import into the table; run a script that flags missing keys, empty values, placeholder mismatches (`{count}` present in source but not translation) and strings over their length limit.

### 8. Localization QA

- Native-speaking testers play each language: meaning, consistency, truncation, wrong fonts, untranslated text.
- Track bugs with screenshot, language, key and build number.
- Check platform holder requirements (console certification has language and font rules); read the platform's current guidelines.

## Checks

- No user-facing literal strings left in code (search for quoted text in UI code).
- Every key exists in every shipped language, with a fallback for missing ones.
- Placeholders match between source and translation.
- Every target language renders in game with no missing glyph boxes.
- Save files and settings store the language code, not the display name.

## Common mistakes

- Concatenating sentence parts.
- Reusing one key for the same English word in different contexts ("Open" the door vs "Open" status).
- Embedding text in textures without a plan to replace it.
- Shipping machine translation without native review.

## Output

- The string table structure and export files.
- Engine setup changes and the import validation script or steps.
- A QA checklist per language and a list of open issues (fonts, layout, untranslatable assets).
