---
name: leave-accommodation-tracker
description: Walks HR through a US employee leave (FMLA plus state leave laws) or ADA disability accommodation case step by step, checks eligibility, lists the required notices and their deadlines, runs the interactive process and keeps a dated case timeline. Use when HR says "an employee asked for medical leave", "is this person FMLA eligible", "accommodation request", "interactive process", or "what notices do I owe".
---

# Leave and accommodation tracker (US)

Use for a US leave of absence or disability accommodation case. It covers federal FMLA and ADA and points to state laws that may stack. This is not legal advice: state that in the output, and tell the user to confirm state-law steps and any unclear eligibility with employment counsel. Never record or repeat a medical diagnosis in the tracker.

## Inputs (ask for anything missing)

- Date the employer first learned the leave may be FMLA-qualifying (the clock starts here, not on a form date).
- Employee's work location (state, city), employer headcount within 75 miles of that worksite, and total US headcount.
- Employee's start date and hours actually worked in the last 12 months (from payroll; paid leave hours do not count).
- Reason category only: own serious health condition, family member's condition, birth/bonding, placement for adoption/foster care, military exigency, military caregiver. No diagnosis.
- Whether the employee also asked for a workplace change (accommodation), and what.
- Leave already used in the employer's 12-month FMLA period and which period method the employer uses (calendar, fixed, forward, rolling backward).

## Steps

1. **FMLA coverage and eligibility** (29 CFR Part 825):
   - Employer covered: 50+ employees for 20+ workweeks in the current or prior calendar year (private sector); public agencies and schools are covered regardless.
   - Employee eligible: 12 months of employment (need not be consecutive; breaks of 7+ years generally do not count), 1,250 hours worked in the 12 months before leave starts, and 50+ employees within 75 miles of the worksite.
   - Entitlement: 12 workweeks per 12-month period; 26 workweeks for military caregiver leave in a single 12-month period.
   Mark each test Met / Not met / Unknown with the figure used.
2. **State laws that may stack.** Name the state's leave and paid-leave programs that might apply (for example California CFRA and PDL, New York Paid Family Leave, New Jersey FLA, Washington PFML, Massachusetts PFML, Colorado FAMLI, Oregon PLO, Connecticut FMLA) and mark each "check with counsel" unless the user gives the statute text. Never state a state threshold or benefit amount from memory as fact; label it unverified.
3. **Notices and deadlines** (FMLA):
   - Eligibility notice (WH-381) and Rights and Responsibilities notice: within 5 business days of learning of the need for leave, absent extenuating circumstances.
   - Certification request (WH-380-E employee, WH-380-F family member, WH-384/385 military): employee gets at least 15 calendar days to return it.
   - If certification is incomplete or insufficient: written notice of what is missing and 7 calendar days to cure.
   - Designation notice (WH-382): within 5 business days of having enough information to decide.
   Compute each date from the inputs and list them; skip weekends and holidays for business days and say which holidays you assumed.
4. **Certification limits.** Flag any request that asks for more than the DOL forms allow: diagnosis is not required, genetic information is barred by GINA (include the GINA safe-harbor language in requests), and the employer may not contact the health care provider except HR, a leave administrator or a health care provider (never the direct supervisor) to authenticate or clarify. Second and third opinions are at the employer's cost.
5. **ADA interactive process** (42 U.S.C. 12101 et seq.; EEOC guidance on reasonable accommodation). Applies to employers with 15+ employees. Record, without diagnosis:
   - the limitation the employee describes and the job functions affected (use the job description's essential functions),
   - medical documentation requested, limited to establishing the disability and need for accommodation,
   - each accommodation considered (including the employee's suggestion, schedule changes, equipment, remote work, reassignment to a vacant position, leave as an accommodation after FMLA is exhausted), with result and reason,
   - undue hardship analysis only if counsel is involved,
   - the decision, communicated in writing, and a follow-up date to check it works.
   The Job Accommodation Network (askjan.org) lists accommodation ideas by limitation.
6. **Pregnancy.** If related to pregnancy, childbirth or related conditions, add the Pregnant Workers Fairness Act (employers with 15+ employees) and flag that documentation requests must be limited.
7. **Return to work.** Fitness-for-duty certification only if the employer's policy requires it for all similarly situated employees and the employee was told in the designation notice; job restoration to the same or equivalent position.

## Output

```
Not legal advice. State-law items marked "verify" need counsel.

Case: <case ID, not name>   Opened: <date employer learned>   Type: FMLA / ADA / both / state only
Eligibility:
| Test | Figure | Result |
Applicable laws: FMLA (Met/Not met), ADA (Yes/No), PWFA (Yes/No), State: <law - verify>

Timeline:
| Date due | Step | Form | Status (Done/Due/Overdue) | Notes |

Interactive process log (ADA):
| Date | Contact | Limitation (functional, no diagnosis) | Option considered | Outcome | Reason |

Open risks: <e.g. certification request asks for diagnosis; notice late>
```

Store medical certifications separately from the personnel file (29 CFR 825.500(g); ADA confidentiality) and say so in the output.
