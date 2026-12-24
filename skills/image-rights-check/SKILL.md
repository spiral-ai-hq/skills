---
name: image-rights-check
description: Reviews AI-generated or stock images before publication for rights risks, including logos and trademarks, recognizable real people and celebrity lookalikes, copyrighted characters and artworks, readable text and watermarks, close copies of reference images, the generating tool's commercial-use terms, and Content Credentials (C2PA) metadata, and produces a risk log with a clear or escalate decision per image. Use when a user asks if a generated image is safe to use, wants a brand or trademark check, a likeness or lookalike check, a pre-launch image review for ads, packaging or a website, or a reverse image search on generated art.
---

# Image Rights Check

Screens images for rights problems before they go into ads, products or public pages, and logs what was found.

This is a screening checklist, not legal advice. Anything flagged as medium or high risk, and any commercial campaign or packaging, should go to a qualified intellectual property lawyer or the company's legal team before use.

## When to use

- Before publishing generated images commercially (ads, packaging, merchandise, websites, app stores).
- When an image looks like a real person, a known character or a brand.
- When a team needs a record that images were checked.

## When not to use

- Deciding a legal dispute or answering whether something is infringement. Escalate to a lawyer.
- Images of real people the user took or licensed; that is a model release and consent question for legal.

## Before you start

Ask for:

1. The images (files, not screenshots) and where each will be used (country, medium, paid or organic, product or editorial).
2. The tool and model that made each image, the prompt, and any reference images uploaded.
3. The tool's terms of service and plan for commercial use. Read the vendor's current terms page; do not summarize from memory.
4. The company's brand and legal guidelines, if any.

Keep images and prompts local. Reverse image search uploads the image to a third party; only do it with the user's approval and never for images that show private individuals or confidential products.

## Workflow

Check each image against the list below and record a finding for each item.

### 1. Trademarks and logos

- Zoom to 100 to 200 percent. Look for logos, brand marks, distinctive product shapes, packaging and trade dress (for example a recognizable sneaker stripe pattern or bottle shape).
- Check partial or garbled logos too; a near logo can still suggest a brand.
- Check clothing, vehicles, devices, storefronts and background signs.

### 2. People and likeness

- Does any face or figure resemble a real, recognizable person (celebrity, politician, influencer, employee)? Right of publicity and personality rights vary by country and state.
- Was a real person's name used in the prompt, or a photo of a real person used as a reference?
- Generated "people" used in ads may still need a disclosure under platform or local rules; ask legal.

### 3. Copyrighted works and characters

- Known characters, mascots, comic or game art, film stills.
- Close copies of famous artworks, photos or designs.
- Prompts naming a living artist or a studio's style; flag them even if the output looks original.
- Compare against any reference images: is the output a near copy of a work the user does not own?

### 4. Text, watermarks and signatures

- Readable text: misspellings, slogans that belong to others, false claims.
- Watermarks or signature-like marks (a sign the model copied training images).
- Fake labels, certifications or seals (for example a certification mark the product does not hold).

### 5. Provenance

- Check for Content Credentials (C2PA) metadata with the Content Credentials verify tool (contentcredentials.org) or the C2PA tools. Record what it shows; absence proves nothing.
- With approval, run a reverse image search (Google Lens, TinEye, Bing Visual Search) to find near-identical existing images.
- Keep the prompt, tool, model, date and seed with the image.

### 6. Context of use

- Sensitive uses raise risk: health claims, political ads, children, endorsements, packaging, trademark filings.
- Some platforms and countries require labeling AI-generated or altered images. Check the ad platform's current policy and ask legal about local rules.

### 7. Decide per image

| Rating | Meaning | Action |
|---|---|---|
| Clear | No findings | Use; keep the log |
| Low | Minor item fixable by edit (blur a sign, remove text) | Edit, re-check |
| Medium | Possible lookalike, style-copy prompt, unclear tool terms | Escalate to legal before use |
| High | Visible third-party logo, recognizable real person, known character, near copy | Do not use; regenerate or replace |

## Checks

- Every image has a row in the log, including clear ones.
- Edited images were checked again after editing.
- Tool terms were read from the vendor's current page and the date noted.
- No personal data or confidential images were sent to third-party services without approval.

## Common mistakes

- Checking only the main subject and missing background signs and clothing.
- Treating "the tool says outputs are commercially safe" as a guarantee; terms vary by plan and change.
- Treating no reverse-search match as proof of originality.

## Output

A risk log (table) with: image file, intended use, tool and model, findings per category, rating, action, and who must review. Plus a short summary of images cleared, images to fix, and images to escalate to legal.
