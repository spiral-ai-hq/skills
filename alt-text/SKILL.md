---
name: alt-text
description: Writes alt text for images in batches, deciding first whether each image is informative, functional, decorative, complex or text-based, then writing short descriptions that fit the image's purpose and page context, following WCAG 1.1.1 and the W3C alt decision tree, with empty alt for decorative images and longer descriptions for charts. Use when a user asks for alt text, image descriptions for accessibility, screen reader text, an alt attribute audit, missing alt warnings from Lighthouse or axe, or alt text for a website, CMS, ecommerce catalog, slides or social posts.
---

# Alt Text

Writes alt text that says what each image means in its context, in batches, with consistent rules.

## When to use

- A page, catalog, deck or post set has images with missing or poor alt text.
- An accessibility audit (axe, Lighthouse, WAVE) flags image alternatives.
- A team wants rules and a reviewed batch for its CMS.

## When not to use

- Full audio description for video, or captions; those are different formats.
- Legal sign-off that a site is accessible. Alt text is one part of conformance; a full audit by an accessibility specialist is needed for compliance claims.

## Before you start

Ask for:

1. The images and, for each, the page or slide it sits on, the nearby text, and any link or button it is part of. Alt text depends on context; the same photo can need different text on two pages.
2. Language and tone, and any brand terms or product names to use.
3. Where the text goes: HTML `alt`, a CMS field, an Office "Alt Text" pane, or a social media image description field.
4. Any length limit in the target system.

Images may show people or private documents. Keep them local; do not upload them to third-party captioning tools without the user's approval. Do not guess a person's identity, race, age, gender or disability from appearance; name people only when the context names them.

## Workflow

### 1. Classify each image (W3C alt decision tree)

| Type | Example | Alt rule |
|---|---|---|
| Informative | Product photo, team photo | Short description of what matters in context |
| Functional | Linked logo, icon button | Describe the action or destination: "Home", "Search", "Download PDF" |
| Decorative | Background texture, divider, image repeated by adjacent text | Empty alt: `alt=""` (do not omit the attribute) |
| Text in image | Banner with a headline | The text itself, word for word |
| Complex | Chart, diagram, map | Short alt with the key point, plus a longer description or data table nearby |
| Group | Several images forming one picture, like star ratings | Alt on one image ("4 of 5 stars"), empty on the rest |

### 2. Write the text

- Lead with what matters for the page's purpose. Product page: color, material, key feature. News story: who, doing what.
- Be concise. A common guideline is about 125 characters or less for simple images; that is a convention, not a WCAG rule. Some systems cap length; check the target.
- Do not start with "Image of" or "Picture of"; screen readers announce the image already. Do say "Photo", "Illustration" or "Screenshot" when the medium matters.
- Do not repeat the caption or nearby text. If the caption already says it all, the image may be decorative in that context.
- End with a period so screen readers pause.
- Use the page's language and spell product names correctly.

Examples:

- Product: `Navy wool crew-neck sweater with ribbed cuffs, folded on a white table.`
- Linked logo: `Acme home page`
- Chart: `Bar chart: support tickets fell from 1,200 in January to 450 in June.` with the full data in a table below.

### 3. Work in batches

Use a table so a reviewer can scan it:

| file | page or context | type | alt text | notes |
|---|---|---|---|---|
| hero.jpg | Home, above headline | decorative | (empty) | headline repeats message |
| sku-1042-front.jpg | Product page | informative | Navy wool crew-neck sweater... | |

Apply rules the same way across the batch: same naming of products, same detail level for the same image type.

### 4. Put it in place

- HTML: `<img src="..." alt="...">`; decorative: `alt=""`. SVG inline: `role="img"` with `<title>` or `aria-label`; decorative SVG: `aria-hidden="true"`.
- CSS background images carry no alt; if they convey meaning, add text in the page.
- Office: right-click > View Alt Text (or Edit Alt Text); tick "Mark as decorative" for decorative images.

## Checks

- Every image has an alt decision; decorative ones have `alt=""`, not a missing attribute.
- Functional images describe the action, not the picture.
- No alt text duplicates the adjacent caption or link text.
- All text in images appears in the alt or nearby text.
- Charts have a longer description or data table.
- Run an automated checker (axe DevTools, Lighthouse, WAVE) after placing the text; it finds missing alt but cannot judge quality, so review by reading.

## Common mistakes

- File names or keyword stuffing as alt text.
- Describing every visual detail instead of the purpose.
- Guessing identities or traits of people.
- Leaving the same alt on many different product images.

## Output

The batch table with final alt text, a list of images needing a long description or data table, and any images the user must decide on (purpose unclear from context).
