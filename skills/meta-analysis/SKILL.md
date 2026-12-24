---
name: meta-analysis
description: Runs a meta-analysis end to end, from study extraction to effect sizes, random-effects models, heterogeneity statistics, subgroup and meta-regression, sensitivity analysis, and publication bias checks, mainly with the R metafor package and PRISMA 2020 reporting. Use when a user asks to pool study results, compute Hedges g, odds ratios or correlations across studies, run rma or escalc, make a forest plot or funnel plot, report I-squared or tau-squared, or check small-study effects.
---

# Meta-Analysis

Pool results across studies with a transparent, reproducible model and honest reporting of uncertainty.

## When to use
- A systematic review needs quantitative synthesis.
- Checking or redoing someone's pooled estimate, forest plot or bias checks.

## When not to use
- The studies measure very different things or designs, and pooling would mislead. Recommend narrative synthesis.
- Clinical or policy decisions: results need review by a qualified statistician and domain experts. This is not medical advice.

## Before you start
1. The research question in PICO or similar form and the effect measure (SMD, mean difference, log odds ratio, log risk ratio, Fisher z correlation).
2. The extraction sheet: one row per study or per comparison, with sample sizes, means, SDs, event counts or correlations, plus moderators and risk-of-bias ratings.
3. Dependence: multiple effects from the same study or sample. This changes the model.
4. Software: R with `metafor` is assumed. Check package docs (`?rma`, `?escalc`, the metafor website) for the installed version.

## Workflow
1. Check the data. Look for impossible values, SDs reported as SEs, duplicated samples, and direction of effects (higher is better or worse). Record each fix.
2. Compute effect sizes:

```r
library(metafor)
dat <- escalc(measure = "SMD", m1i = m_t, sd1i = sd_t, n1i = n_t,
              m2i = m_c, sd2i = sd_c, n2i = n_c, data = df, slab = study)
# odds ratios: measure = "OR", ai, bi, ci, di
# correlations: measure = "ZCOR", ri, ni
```
   `measure = "SMD"` gives the bias-corrected standardized mean difference (Hedges g).
3. Fit a random-effects model:

```r
res <- rma(yi, vi, data = dat, method = "REML", test = "knha")
summary(res)
predict(res)                 # pooled estimate with CI and prediction interval
```
   For ratio measures, back-transform with `predict(res, transf = exp)`. For Fisher z, use `transf = transf.ztor`.
4. Heterogeneity. Report Q and its p-value, tau-squared, I-squared, and the prediction interval. The prediction interval often says more than I-squared.
5. Dependent effects: use a multilevel model, for example `rma.mv(yi, vi, random = ~ 1 | study/es_id, data = dat)`, and consider cluster-adjusted standard errors with metafor's `robust()` function. Explain the choice.
6. Moderators: subgroup or meta-regression with `rma(yi, vi, mods = ~ moderator, data = dat)`. Pre-specified moderators only, or label others exploratory. Few studies per subgroup means low power.
7. Sensitivity: `leave1out(res)`, `influence(res)`, and a rerun excluding high risk-of-bias studies.
8. Small-study effects and publication bias: `funnel(res)`, `regtest(res)` (Egger-type test), and optionally `trimfill(res)`. These tests are weak with fewer than about ten studies. Say so and treat results as indications.
9. Plots: `forest(res)` with study labels, and the funnel plot. Save as PNG or PDF.
10. Reporting: follow PRISMA 2020, with a flow diagram of records screened and included. Rate certainty with GRADE if the field uses it.

## Checks / Common mistakes
- Do not pick fixed versus random effects by the heterogeneity test. Decide from the question and say why.
- Do not mix change scores and final scores in SMD without checking it is appropriate.
- Count each participant once. Split shared control groups or use a multilevel model.
- Keep the sign convention consistent across studies.
- Report k (studies) and total N with every pooled estimate.
- Re-run the script from a clean session to confirm the numbers.

## Output
- Pooled estimate with 95 percent CI and prediction interval, in the original scale.
- Heterogeneity table, moderator and sensitivity results, bias checks with caveats.
- Forest and funnel plots.
- The R script and cleaned data file, kept with the extraction sheet.
- A limits section, and a note that a statistician should review before publication or decisions.
