---
name: nsf-economics-proposal
description: Drafts an NSF grant proposal for the Economics program (or another SBE program) that follows the named solicitation and the current PAPPG - Project Summary in its three required parts, Project Description, Data Management and Sharing Plan - and checks every page, character and format limit in a compliance table. Use when a researcher says "write my NSF proposal", "NSF economics grant", "project summary", "broader impacts", "data management plan for NSF", or gives an NSF solicitation number.
---

# NSF economics proposal

Use for a research proposal to the National Science Foundation's Economics program (SBE directorate) or a related NSF program. Rules come from the solicitation or program description the user names and from the NSF Proposal and Award Policies and Procedures Guide (PAPPG) in force on the submission date. Always read those documents (nsf.gov) before drafting; when you cannot fetch them, say so and ask the user to paste the relevant sections. The figures below are from recent PAPPG versions and must be checked against the current one.

## Inputs (ask for anything missing)

- Research question, the gap in the literature, and the main contribution.
- Preliminary results the user actually has (tables, figures, working paper). Never create them.
- Team: PI, co-PIs, senior/key personnel, students and postdocs (postdocs or graduate students funded trigger mentoring requirements).
- Data sources and access restrictions (public, licensed, restricted-access such as Census RDC, IRB status for human subjects).
- Timeline (years), the program or solicitation number, and the target deadline.

## Steps

1. **Read the solicitation / program description** and list: deadline type (target date vs deadline), eligibility, required and optional sections, any program-specific review criteria, and supplementary documents required.
2. **Project Summary** (PAPPG Chapter II): one page, about 4,600 characters including spaces, with three headed parts, "Overview", "Intellectual Merit" and "Broader Impacts". Written in third person. Count characters and report the count.
3. **Project Description** (15 pages unless the solicitation says otherwise). Structure:
   - Motivation and research question.
   - Contribution relative to the literature (cite real works only; mark "[citation needed]" where the user must supply one).
   - Research design and identification strategy (e.g. the source of exogenous variation, the model and its estimation plan), and threats to validity.
   - Data: sources, sample, access, linkage.
   - Work plan by year with milestones and who does what.
   - Broader Impacts as its own headed section (required by PAPPG), with concrete activities (training, public data release, policy engagement, outreach), not general claims.
   - Results from Prior NSF Support (required when the PI or co-PI received an award in the past 5 years): award number, amount, period, title, intellectual merit and broader impacts results, publications.
4. **Data Management and Sharing Plan** (up to 2 pages; check the SBE directorate's specific guidance): data types and formats, metadata standards, repositories by name (e.g. ICPSR, openICPSR, Harvard Dataverse, Zenodo), access restrictions and how restricted data are handled (e.g. replication packages that run within an RDC), the timeline for sharing, and the replication package following the AEA Data and Code Availability Policy if the user publishes in AEA journals.
5. **Other required documents** to list in the compliance table: References Cited (no page limit), Biographical Sketch and Current and Pending (Other) Support for each senior person (prepared in SciENcv), Collaborators and Other Affiliations, Budget and Budget Justification (up to 5 pages; the user supplies figures), Facilities, Equipment and Other Resources, Mentoring Plan (1 page, if postdocs or graduate students are funded), letters of collaboration (in the format the PAPPG allows).
6. **Format checks** (PAPPG Chapter II): allowed fonts and minimum sizes (e.g. Arial, Courier New, Palatino Linotype at 10 point or larger; Times New Roman at 11 point or larger; Computer Modern at 11 point or larger), no more than 6 lines per inch, margins at least 1 inch in all directions, paper size 8.5 x 11 inches. Verify against the current PAPPG.
7. **Claims check:** go through the draft and list every sentence that needs a citation or preliminary evidence. Never invent results, effect sizes, citations, or letters of support.
8. **Review criteria pass:** reread as a reviewer, scoring Intellectual Merit and Broader Impacts against the five PAPPG review elements (potential to advance knowledge / benefit society, creativity and originality, well-reasoned plan with assessment of success, qualified team, adequate resources). List weaknesses a panel would raise.

## Output

Write each section as a separate file:

```
project_summary.md          (with character count)
project_description.md      (with estimated page count at 11 pt)
data_management_plan.md
mentoring_plan.md           (if needed)
compliance_table.md
```

Compliance table:

```
| Item | Required? | Limit | Current length | Status (OK / Over / Missing) | Source (solicitation section or PAPPG chapter) |
```

Followed by "Claims needing support" (sentence, what is needed) and "Reviewer concerns" (concern, suggested fix). Remind the user that the institution's sponsored research office submits through Research.gov and checks the budget.

## Common pitfalls

- Broader Impacts written as a vague paragraph instead of specific activities with who, what and when.
- Identification strategy described only in words, without the estimating equation and the variation it uses.
- Results from Prior NSF Support left out when the PI had an award in the last five years.
- Data plan that promises open release of data the licence or IRB does not allow.
- URLs in the Project Description where the PAPPG restricts them; check the current rule.
- Exceeding the Project Summary character limit after final edits: recount last.
