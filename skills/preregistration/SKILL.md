---
name: preregistration
description: Drafts a study preregistration for the Open Science Framework (OSF) or AsPredicted from a study plan, covering hypotheses, design, sampling plan with power analysis, variables, analysis plan, inference criteria, exclusions and handling of deviations. Use when a user asks to preregister a study, fill in the OSF Preregistration template, write hypotheses and an analysis plan before data collection, justify a sample size, or turn a grant or thesis plan into a registration.
---

# Preregistration

Turn a study plan into a specific, checkable preregistration that a reviewer can hold the final paper against.

## When to use
- Before data collection, or before looking at existing data for a secondary analysis.
- Preparing a Registered Report Stage 1, as a starting draft that the journal's format will refine.

## When not to use
- Data has already been analyzed. Say plainly that a preregistration cannot be written after the fact.
- Clinical trials that must register in a trial registry (for example ClinicalTrials.gov). Point the user there; an OSF registration does not replace it.

## Before you start
1. The study plan: question, design, materials, population, procedure, measures and planned analyses.
2. Target platform and template. OSF offers several templates (for example "OSF Preregistration", secondary data, qualitative). Check the current template list on OSF before drafting. AsPredicted uses a short fixed set of questions.
3. Data status: not yet collected, collected but not observed, or existing data already seen in part. This must be stated honestly.
4. Ethics approval status and any embargo needs. Check OSF's current embargo options in its help guides.

## Workflow
1. Hypotheses. Write each as a testable prediction with direction: "Participants in condition A will report higher X than those in condition B." Number them. Mark which are confirmatory and which are exploratory.
2. Design. Between or within subjects, factors and levels, randomization method, blinding, and study procedure in enough detail to repeat.
3. Sampling plan:
   - Population, recruitment source, inclusion and exclusion criteria.
   - Planned sample size and its justification: a power analysis (effect size and its source, alpha, power, test), a resource limit, or a sequential design with stopping rules.
   - Stopping rule: when data collection ends.

   Example with the R `pwr` package:
   ```r
   library(pwr)
   pwr.t.test(d = 0.4, sig.level = 0.05, power = 0.9, type = "two.sample")
   ```
   Justify the effect size from prior studies or a smallest effect size of interest, not from a guess.
4. Variables. Manipulated variables, measured variables with exact items or instruments, and how indices are computed (sum, mean, reverse-scored items).
5. Analysis plan, for each hypothesis:
   - Statistical model and exact specification (outcome, predictors, covariates, random effects).
   - Inference criteria: alpha, one- or two-sided, correction for multiple tests, or Bayes factor thresholds.
   - What result supports, contradicts or is inconclusive for the hypothesis.
6. Data handling. Exclusion rules (attention checks, outliers with the exact rule), missing data approach, and assumption checks with the fallback if violated.
7. Exploratory analyses. List them and label them exploratory.
8. Deviations. State that any deviation will be reported with reasons in the final paper.
9. Review pass: read each section as a skeptical reviewer and replace every vague word ("may", "appropriate test", "outliers will be removed") with a specific rule.

## AsPredicted and other formats
- AsPredicted asks a short set of fixed questions (data collected yet, hypothesis, dependent variable, conditions, analyses, outliers and exclusions, sample size, other). Keep answers short and specific; it is meant to be read in minutes.
- For secondary data, state exactly what the authors have already seen or analyzed in the dataset, and how bias from prior knowledge is limited.
- For qualitative studies, preregister the research questions, sampling, data collection and analysis approach rather than statistical tests.
- Registered Reports follow the journal's own Stage 1 guidelines. Use the journal's checklist over any template.

## Checks / Common mistakes
- One analysis per hypothesis. No "we will run t-tests or Mann-Whitney" without the decision rule.
- Sample size matches the power analysis and includes expected exclusions.
- Variable names and scoring match the materials exactly.
- Data status is honest. Misstating it undermines the registration.
- Do not include participant personal data or private materials in the public registration. Keep identifiable data local.
- The researcher is responsible for the registration. Statistical choices should be checked by a methods advisor or statistician when the stakes are high.

## Output
- A draft preregistration, section by section, matching the chosen template's headings.
- The power analysis code and its output.
- A list of open decisions the user must make before submitting.
