---
name: image-model-prompting
description: Writes and adapts prompts for image generation tools Midjourney, Ideogram, Recraft and Adobe Firefly, using each tool's own controls such as Midjourney parameters (--ar, --stylize, --chaos, --no, --seed, --sref, --style raw), Ideogram's text rendering and Magic Prompt, Recraft's styles, vector output and brand colors, and Firefly's content type, style and structure references. Use when a user asks for a Midjourney prompt, an Ideogram prompt with text or a logo-like layout, a Recraft vector or icon set, a Firefly prompt, consistent style across images, or translating one prompt between image tools.
---

# Image Model Prompting

Writes prompts that fit each image tool's controls, so the first batch is close and iterations are deliberate.

## When to use

- A user names one of these tools and wants prompts for a specific result.
- Converting a prompt from one tool to another.
- Getting a consistent style or character across a set of images.

## When not to use

- Images of real, identifiable people, or copying a living artist's work or a brand's logo. Suggest an original description instead, and run an image rights check before any commercial use.
- Tools not listed here; their syntax differs.

## Before you start

Ask for:

1. Tool and model version (Midjourney model versions, Ideogram and Firefly models change their controls).
2. Use: social post, ad, slide, product mockup, icon set, print. This sets aspect ratio and resolution.
3. Must-have content, text to render exactly, brand colors (hex), and things to avoid.
4. Reference images the user owns or has rights to.

Parameters and UI options change between releases. Before giving final syntax, check the tool's current docs: Midjourney's parameter list, Ideogram's help center, Recraft's docs and Adobe Firefly's help pages. If a parameter is not confirmed there, leave it out.

## Workflow

### 1. Write a tool-neutral brief

Subject, action, setting, composition (shot type, angle), lighting, color palette, medium (photo, 3D render, flat vector, watercolor), mood, and text. Example:

"Ceramic coffee mug on a wooden table by a window, morning side light, shallow depth of field, muted earth tones, product photo, centered with space at the top for a headline."

### 2. Adapt per tool

**Midjourney**

- Short, concrete phrases work better than long instructions. Put the main subject first.
- Parameters go at the end:

```
ceramic coffee mug on a wooden table, morning side light, shallow depth of field, muted earth tones, product photography --ar 4:5 --stylize 100 --no text, logo
```

- Common parameters: `--ar` aspect ratio, `--stylize` (`--s`) amount of house style, `--chaos` variety between images, `--no` exclusions, `--seed` repeatable starting noise, `--style raw` less default styling, `--sref` style reference (URL or code), `--v` model version, `--tile` repeating patterns. Character or object reference parameters differ by version; check the docs.
- Iterate with Vary, Remix and region edits instead of rewriting from zero.

**Ideogram**

- Best choice when the image must contain readable text. Put the exact text in quotes: `a poster with the headline "Open Studio Night" in bold sans serif`.
- Magic Prompt rewrites the prompt; turn it off for tight control, on for exploration.
- Set aspect ratio and style type in the UI; use a negative prompt field where offered.
- Check spelling in every output; generated text can still have errors.

**Recraft**

- Pick the style first (for example a vector illustration or icon style vs realistic image). Vector styles can export SVG.
- Set brand colors in the color palette control rather than describing them only in words.
- For icon sets, keep one prompt template and change only the object: `"[object] icon, single line weight, rounded corners"`.

**Adobe Firefly**

- Choose content type (photo or art), aspect ratio and visual intensity in the panel, then write a plain description.
- Use a style reference image to match a look and a structure or composition reference to match layout.
- Check Adobe's current terms for commercial use of outputs for the user's plan; do not promise legal safety.

### 3. Consistency across a set

- Fix the seed (where supported), the style reference and the wording of style phrases; change only the subject.
- Keep a prompt log: tool, model, full prompt, parameters, seed, chosen output.

### 4. Iterate

Change one thing at a time: composition, then lighting, then color. If the model ignores a detail, move it earlier, make it more concrete, or use an edit or inpainting tool for that region.

## Checks

- The prompt uses only parameters and options confirmed in the tool's current docs.
- Aspect ratio matches the destination.
- Exact text is spelled right in the output.
- No real people, trademarks or a named living artist's style unless the user has rights and has confirmed the use.
- Do not paste personal data or confidential product details into a third-party image tool without the user's approval.

## Common mistakes

- Using Midjourney parameter syntax in other tools.
- Long paragraphs of adjectives that dilute the subject.
- Asking for text in tools that render it poorly instead of adding it later in a design tool.
- Changing several things between iterations, so it is unclear what helped.

## Output

- One ready-to-paste prompt per tool requested, with parameters or UI settings listed.
- Two or three variants that change one thing each.
- A short prompt log template for the set.
