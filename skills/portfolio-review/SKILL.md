---
name: portfolio-review
description: Reviews a product, UX, UI or visual design portfolio website the way a hiring manager would, covering first impression, case study structure, process, outcomes and metrics, role clarity, visual craft, accessibility, performance and mobile layout. Use when a designer asks to "review my portfolio", "critique my case study", "why am I not getting interviews", or shares a Webflow, Framer, Squarespace, Notion, Behance or personal site link before applying for design jobs. Produces a prioritized fix list and rewritten copy suggestions.
---

# Portfolio Review

Give a designer a frank, specific review of their portfolio site, prioritized by what a recruiter and hiring manager see first.

## When to use
- A user shares a portfolio URL, a PDF portfolio, or a single case study and wants feedback.
- A user is targeting a specific role (product designer, UX researcher, brand designer) and wants the site tuned to it.

## When not to use
- Code review of the site's source, or building a new site from scratch (only touch layout if asked).

## Before you start
Ask for:
1. The URL or files, and any password for protected case studies.
2. Target role, seniority and two or three example job posts.
3. Whether anything is under NDA, so you do not suggest publishing it.

## Workflow
1. **First 10 seconds.** Load the home page on desktop and a narrow mobile viewport. Note: is the role and specialty clear above the fold? Is there a clear path to two or three best case studies? Are contact and resume links easy to find? Take screenshots if a browser tool is available.
2. **Case study audit.** For each of the top three case studies, check for:
   - Context: company, product, team, timeframe, the user's role and what they personally did.
   - Problem: who had it and how it was known (research, data, support tickets).
   - Process: decisions and tradeoffs, not a generic double-diamond diagram. Show discarded options and why.
   - Outcome: measured results (metrics, launch, adoption) or honest learning if not shipped.
   - Scannability: headings, short paragraphs, captions on every image, a summary at the top.
   - Length: a reader should get the story from headings and captions alone.
3. **Visual craft.** Typography hierarchy, spacing consistency, image quality and cropping, consistent mockup style.
4. **Accessibility.** Check color contrast against WCAG 2.2 AA, alt text on images, heading order, keyboard focus, readable text inside images, and motion that can be paused. Run Lighthouse or axe if available (`npx lighthouse URL --only-categories=accessibility,performance --view`).
5. **Performance and hygiene.** Page weight of large images and video, broken links, placeholder text, outdated dates, password pages that do not explain how to get access.
6. **Fit to target role.** Compare the work shown with the job posts: research depth for UX roles, systems work for design system roles, visual range for brand roles.
7. **Prioritize.** Sort findings into: fix before applying, fix this month, nice to have.

## Review rubric
Score each item 1 to 3 (1 missing, 2 present but weak, 3 strong) and list the top fix:

| Area | What good looks like |
|---|---|
| Positioning | One line says role, specialty and domain |
| Selection | Two to four case studies, strongest first, matching the target role |
| Role clarity | Says what the designer did vs the team |
| Problem framing | Evidence-based problem, named users |
| Process | Decisions and tradeoffs shown with artifacts |
| Outcomes | Metrics or concrete results, honestly stated |
| Craft | Clean hierarchy, consistent images, no clutter |
| Accessibility | Contrast, alt text, headings, keyboard use |
| Logistics | Contact, resume, LinkedIn, location and work status if relevant |

## Rewrite pattern for a case study summary
"[Product] for [users]. I led [scope] as [role] on a team of [n]. Problem: [evidence]. I [key decisions]. Result: [outcome, date]."

## Checks / Common mistakes
- Be specific: quote the line or name the image, and give the rewrite.
- Do not invent metrics. If outcomes are missing, suggest how to find or phrase them honestly ("shipped to all users in March", "reduced steps from 7 to 4").
- Respect NDAs; suggest anonymizing rather than removing context.
- Do not judge taste alone; tie visual comments to readability and hierarchy.
- Check on mobile; many reviewers open links on a phone.

## Output
1. A three-line overall verdict.
2. A prioritized table: Issue, Where, Why it matters, Fix.
3. Rewritten copy for the hero line and one case study summary.
4. An accessibility and performance checklist with pass or fail per item.
