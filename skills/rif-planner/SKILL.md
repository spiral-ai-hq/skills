---
name: rif-planner
description: Checks a planned layoff or reduction in force before it is announced - WARN and state mini-WARN notice thresholds per site, four-fifths adverse impact on the selection by age band and other groups, OWBPA release disclosures for workers 40 and over - and drafts manager talking points, the employee letter and FAQ, ending in a go / fix-first / stop memo. Use when HR says "plan a layoff", "RIF", "reduction in force", "do we need WARN notice", or "check the selection for adverse impact".
---

# RIF planner (US)

Use before a reduction in force is announced. This is not legal advice: print that on the memo, and make employment counsel a required sign-off. Never decide who is selected; check the selection the employer already made.

## Inputs (ask for anything missing)

- The business reason and the selection criteria, written down before names were chosen (ratings, skills, seniority, role elimination).
- The decisional unit: the group from which people were chosen (department, job family, site).
- A table of everyone in the decisional unit, selected and not selected, with: anonymous ID, job title, site (address), age or age band, and the protected fields the employer already keeps (sex, race/ethnicity for EEO-1). Use IDs, never names, in anything you produce.
- Headcount per site and company-wide, counting full-time and part-time separately; separations at each site in the last 90 days and planned in the next 90 days.
- Planned notice date and separation date; whether severance is offered in exchange for a release; any union agreement.

## Steps

1. **Federal WARN** (Worker Adjustment and Retraining Notification Act, 29 U.S.C. 2101; 20 CFR Part 639):
   - Employer covered: 100+ employees excluding part-time, or 100+ employees working a combined 4,000+ hours per week.
   - Plant closing: a single site (or units within it) shut down causing employment loss for 50+ employees (excluding part-time) in a 30-day period.
   - Mass layoff: at a single site, employment loss in a 30-day period for 500+ employees, or 50-499 employees if they are at least 33% of the active workforce at that site (excluding part-time).
   - Aggregation: losses in any 90-day period are combined if together they meet the thresholds, unless the employer shows separate causes.
   - Notice: 60 calendar days before the separation to each affected employee (or union), the state dislocated worker unit and the chief elected official of local government.
   Compute per site and show the numbers.
2. **State mini-WARN laws.** For every state with an affected site, check whether a state law applies (for example California, New York, New Jersey, Illinois, and others have their own thresholds and notice periods, some of 90 days). List each as "verify with counsel" with the statute name; do not state thresholds from memory as fact.
3. **Adverse impact check** (Uniform Guidelines on Employee Selection Procedures, 29 CFR 1607.4(D), four-fifths rule, applied to the retention rate):
   - For each group, retention rate = not selected / total in group.
   - Impact ratio = group's retention rate / retention rate of the group with the highest rate.
   - A ratio below 0.80 is evidence of adverse impact. Also run a significance test when groups are small or ratios are near 0.80: Fisher's exact test on the 2x2 table (selected / not selected by group), e.g. `scipy.stats.fisher_exact`. Report both; small groups can swing the ratio with one person.
   - Age: compare 40 and over vs under 40, and also bands (40-49, 50-59, 60+), since the ADEA protects 40+ and courts accept subgroup comparisons.
   - Show the counts behind every ratio.
4. **OWBPA** (Older Workers Benefit Protection Act, 29 U.S.C. 626(f); 29 CFR 1625.22) for any release of age claims offered to employees 40+ in a group program:
   - 45 days to consider the agreement (21 days if individual), 7 days to revoke after signing.
   - Written in plain language, advises consulting an attorney, refers specifically to ADEA rights, gives consideration beyond what the employee already gets.
   - Disclosure of the decisional unit, eligibility factors, time limits, and the job titles and ages of everyone selected and not selected in the decisional unit.
   Draft the disclosure table from the input (title and age only, no names).
5. **Other checks to list:** anyone on leave, with a pending complaint or accommodation, or who recently raised a concern (retaliation risk); visa holders (H-1B notice duties); final pay timing by state; benefits continuation (COBRA notices); union bargaining duties.
6. **Communications.** Draft:
   - manager talking points: the business reason, the decision is final, what support is offered, what not to say (no promises, no reasons tied to age, health or leave, no speculation about others),
   - the employee notification letter (separation date, pay through date, severance if approved, benefits, return of property, contact person),
   - an FAQ.
   Use only terms the company has approved; mark anything unapproved as "[to confirm]".

## Output: memo

```
NOT LEGAL ADVICE - requires review by employment counsel before any announcement.

Recommendation: GO / FIX FIRST / STOP

WARN:
| Site | Employees (FT/PT) | Losses in 30d | Losses in 90d | Federal trigger? | State law (verify) | Notice days | Latest notice date |

Adverse impact:
| Group | Total | Selected | Retained | Retention rate | Impact ratio | Fisher p | Flag |

OWBPA: applies Y/N; consideration period; disclosure table attached Y/N

Findings:
| # | Finding | Severity (Stop/Fix/Note) | Fix | Sign-off owner |

Sign-offs required: Employment counsel; HR lead; Business owner; Finance (severance)
Attachments: talking points, letter, FAQ, OWBPA disclosure
```

STOP if a WARN notice period cannot be met by the planned date, or any impact ratio is below 0.80 with no documented job-related reason. FIX FIRST for missing documentation, OWBPA gaps or communications issues.
