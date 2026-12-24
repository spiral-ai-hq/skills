---
name: brand-voice-check
description: Reviews visuals and copy together against a single brand guide. Checks colors against the palette values, typefaces and type scale, logo clear space, minimum size and misuse, imagery style, accessibility contrast, and the written voice, tone, terminology and banned words, then returns a findings list with fixes. Use when a user shares a brand guide or style guide with a design, landing page, ad, social post, deck, email or screenshot and asks if it is on brand, for a brand review, a tone of voice check, or a consistency audit.
---

# Brand Voice Check

Compares a piece of work with one brand guide, covering both how it looks and how it reads, and lists what to change.

## When to use

- A design, page, ad, email or deck needs a brand review before launch.
- Copy needs checking for tone, terms and banned words.
- Auditing several assets for consistency.

## When not to use

- No brand guide exists: offer to draft one instead, and do not invent rules.
- Legal review of claims (health, financial, comparative, regulated product claims) or trademark clearance. Flag them for a qualified legal reviewer.

## Before you start

- Get the brand guide (PDF, web page, Figma library, or a tokens file) and confirm it is the current version.
- Get the asset in a form you can inspect: source file, HTML/CSS, exported PNG or PDF, and the copy as text.
- Ask the audience, channel and goal of the asset; tone often differs by channel.
- Do not upload unreleased campaign material to outside tools without the user's consent.

## Workflow

1. **Turn the guide into a checklist.** Extract exact values and rules:
   - Colors: names with HEX, RGB, CMYK and spot values; primary vs accent use; ratios if stated.
   - Type: families, weights, scale, line height, case rules.
   - Logo: versions, clear space, minimum size, allowed backgrounds, list of misuses.
   - Imagery and icons: style, crop, filters, illustration rules.
   - Voice: traits (for example "plain, warm, direct"), reading level, person (we/you), punctuation and capitalization rules, preferred and banned terms, product name spellings.

2. **Visual checks.**
   - Colors: pull values from the source or CSS. For images, sample pixels and compare to the palette; small differences can come from compression, so note tolerance.
   - Contrast: compute WCAG contrast ratios for text on its background. Normal text needs at least 4.5:1 and large text 3:1 for level AA.
   - Type: font family, weight and sizes match the scale; no fake bold or italics; heading case per guide.
   - Logo: correct version for the background, clear space respected, at or above minimum size, not stretched, recolored, rotated or with effects.
   - Layout and imagery: grid and spacing tokens, photo style, icon set.

3. **Copy checks.**
   - Read for each voice trait and note lines that miss it, with a rewrite.
   - Search for banned words and old product names; check product and feature names, capitalization and trademarks as the guide writes them.
   - Check reading level if the guide sets one, and sentence length.
   - Check calls to action match the guide's patterns.
   - Flag claims that need substantiation (numbers, "best", "guaranteed") for review.

4. **Visual and copy together.** Tone of imagery matches the words; headline hierarchy matches type scale; the most important message has the strongest visual weight.

5. **Rank findings.** Must fix (wrong logo, wrong color, contrast fail, banned term, unsupported claim), should fix (tone drift, type scale off), nice to have.

## Checks / Common mistakes

- Cite the rule from the guide for each finding (page or section). If the guide is silent, mark it as a suggestion, not a violation.
- Do not judge colors from a screenshot in a dark-mode viewer or a different color profile; prefer source values.
- Rewrites must keep the meaning and any legal wording intact.
- Check every size variant and channel crop (social sizes, mobile) if provided.
- Personal data in sample content (names, emails in mockups) should be placeholders.

## Output

- A findings table: location, element, rule (with guide reference), issue, fix, priority.
- Rewritten copy lines next to the originals.
- A short verdict: on brand, on brand with fixes, or off brand, plus open questions for the brand owner.
