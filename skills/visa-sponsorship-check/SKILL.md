---
name: visa-sponsorship-check
description: Checks whether a specific job and employer can plausibly sponsor a work visa, country by country, using public government registers and disclosure data (UK register of licensed sponsors, US H-1B Employer Data Hub and Department of Labor LCA disclosure files, Canada LMIA employer lists, Netherlands IND recognised sponsor register, and others). Use when a job seeker asks "does this company sponsor visas", "can I get a Skilled Worker visa for this job", "has this employer filed H-1Bs", "is this employer a recognised sponsor", or wants a sponsorship shortlist of employers. Produces an evidence table with sources and dates, not immigration advice.
---

# Visa Sponsorship Check

Find public evidence on whether an employer can sponsor a work visa for a given role, and say plainly what the evidence does and does not show.

## When to use
- A user names an employer and a country and asks if sponsorship is possible.
- A user wants to filter a job list to employers with a sponsorship track record.

## When not to use
- The user needs a decision on their own eligibility, a visa application, or status questions (overstays, refusals, dependants). That needs a qualified immigration lawyer or registered adviser.

## Before you start
Ask for:
1. Target country (or countries) and the exact employer legal name. Trading names often differ from the registered entity.
2. Job title, location, and salary if known. Many routes have salary and occupation thresholds.
3. The user's citizenship only if they offer it. Do not ask for passport numbers or immigration history. Keep anything personal local.

State up front: this is research from public sources, not legal advice. Rules, thresholds and occupation lists change often; always read the current government page.

## Workflow
1. Resolve the legal entity. Search the company registry for the country (UK: Companies House; US: state registries or the employer's own filings) and note subsidiaries, since sponsorship is held by a specific entity.
2. Check the country's public source. Use the official source first:
   - **United Kingdom**: GOV.UK "Register of licensed sponsors: workers" (CSV, updated often). Search by organization name; note town, type and rating (A or B) and the route (for example Skilled Worker). Then check the job against the current Skilled Worker eligible occupations and salary rules on GOV.UK.
   - **United States**: USCIS "H-1B Employer Data Hub" (petitions by employer and fiscal year) and the Department of Labor OFLC "Performance Data" disclosure files (LCA for H-1B, PERM for green cards). LCAs show job title, worksite and wage level. Note that H-1B is subject to an annual cap and lottery unless the employer is cap-exempt (some universities, affiliated nonprofits and research bodies); check USCIS for the current process.
   - **Canada**: ESDC publishes lists of employers who received positive LMIAs on Open Government (open.canada.ca). Many roles are LMIA-exempt (for example some intra-company and trade agreement routes); check IRCC's current pages.
   - **Netherlands**: IND "Public register of recognised sponsors" (labour section). The highly skilled migrant route requires a recognised sponsor.
   - **Ireland**: the Department of Enterprise publishes employment permit statistics by company. Check the Critical Skills Occupations List and the Ineligible list.
   - **Germany and other EU states**: there is usually no public sponsor register. Check the national rules (for Germany, the EU Blue Card and skilled worker pages on make-it-in-germany.com) and whether the employer posts roles in English with relocation support.
   - **Australia**: there is no public list of approved sponsors. Check the Department of Home Affairs pages for the current employer-sponsored visa and the relevant occupation list; look for sponsorship mentioned in the job ad.
   - For any other country, find the immigration ministry's page and say if no register exists.
3. Look for secondary signals: the job ad text ("sponsorship available", "must have right to work"), the employer's careers FAQ, and past LCA job titles close to this role. Label these as weaker evidence.
4. Match the role. A licence alone does not mean this job qualifies. Compare occupation code, salary and location against current route rules and flag gaps.
5. Record dates. Registers change; write the date you checked and the file or page version.

## Example evidence wording
- Strong: "Listed on the UK register of licensed sponsors (Skilled Worker, A rating) as of the register dated 2 Dec 2026. Job title maps to an eligible occupation on the current list."
- Medium: "Filed LCAs for similar titles in this city in the last two fiscal years (DOL OFLC disclosure data). No evidence this role is open to sponsorship."
- Weak: "Job ad does not mention sponsorship; careers FAQ silent."
- None found: "Not on the IND recognised sponsor register as of the date checked. Ask the recruiter whether another group entity sponsors."

## Questions to send the recruiter
1. Does the company sponsor this specific role, and through which entity?
2. Has the company sponsored this visa route recently?
3. Who pays which costs, and is relocation support offered? (Ask; do not assume.)
4. What is the expected start date, given processing times?

## Checks / Common mistakes
- Name matching: search partial names and former names; one brand can have several entities.
- A UK B rating or a recently revoked licence matters; check the register's latest version.
- H-1B data hub counts are approvals by fiscal year, not open roles.
- Do not state salary thresholds or fees from memory. Quote the current official page or tell the user to read it.
- Never say "you will get a visa". Say "public records show X as of date Y".
- Flag where a lawyer or registered immigration adviser must review (eligibility, timing, dependants, change of employer).

## Output
A table per country:

| Country | Employer entity | Source checked (with date) | Evidence found | Role fit vs current rules | Confidence |
|---|---|---|---|---|---|

Then a short summary: likely, unclear, or unlikely, the gaps, and the questions to put to the employer's recruiter or an immigration professional.
