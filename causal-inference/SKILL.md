---
name: causal-inference
description: Plans and runs causal studies on observational data in Python. Draws the causal graph, identifies the estimand, estimates effects with DoWhy and EconML (including heterogeneous effects with double machine learning and causal forests), and uses difference-in-differences and synthetic control for policy or rollout changes, with refutation and placebo tests. Use when a user asks whether X caused Y without an experiment, mentions DoWhy, EconML, DAG, confounders, propensity scores, uplift, CATE, diff-in-diff, parallel trends, event study or synthetic control.
---

# Causal Inference

Helps estimate a causal effect from data that was not randomized, and be honest about how much the estimate can be trusted.

## When to use

- A feature, price change or policy launched without an A/B test and someone asks "did it work?"
- Estimating which users benefit most from a treatment (heterogeneous effects, uplift).
- A rollout by region or date that suits difference-in-differences or synthetic control.

## When not to use

- A randomized experiment is available: analyze it as an experiment.
- Pure prediction tasks.
- Medical, legal or policy decisions about people: the analysis can support them, but a qualified domain expert and statistician must review it. Say so in the output.

## Before you start

- The causal question in one sentence: treatment, outcome, population, time window.
- How treatment was assigned (who chose, based on what). This decides the method.
- Candidate confounders measured before treatment.
- Library versions (`dowhy`, `econml`, `statsmodels`). APIs move; check each library's docs for the installed version.
- Keep person-level data local.

## Workflow

1. **Draw the DAG.** List treatment, outcome, confounders (cause both), mediators (on the path; do not adjust for them when estimating total effect), colliders (do not adjust). Write it as a DOT or GML string and review it with the user; the result depends on it.

2. **Pick a design.**
   - Assignment explained by measured covariates: backdoor adjustment (regression, matching, weighting, DML).
   - Policy change at a point in time with a comparison group: difference-in-differences.
   - One or few treated units with long pre-period series: synthetic control.
   - A valid instrument or threshold: IV or regression discontinuity (mention, then check docs).

3. **DoWhy (identify, estimate, refute):**

   ```python
   from dowhy import CausalModel
   model = CausalModel(data=df, treatment="promo", outcome="spend",
                       common_causes=["tenure", "plan", "prior_spend"])
   estimand = model.identify_effect()
   est = model.estimate_effect(estimand, method_name="backdoor.propensity_score_weighting")
   print(est.value)
   ref = model.refute_estimate(estimand, est, method_name="placebo_treatment_refuter")
   ref2 = model.refute_estimate(estimand, est, method_name="random_common_cause")
   ```

   A placebo treatment should give an effect near zero; adding a random common cause should barely move the estimate.

4. **Heterogeneous effects with EconML:**

   ```python
   from econml.dml import LinearDML, CausalForestDML
   from sklearn.ensemble import GradientBoostingRegressor, GradientBoostingClassifier
   est = CausalForestDML(model_y=GradientBoostingRegressor(),
                         model_t=GradientBoostingClassifier(),
                         discrete_treatment=True)
   est.fit(Y, T, X=X_effect_modifiers, W=W_controls)
   cate = est.effect(X_test)
   lo, hi = est.effect_interval(X_test, alpha=0.05)
   ```

   X holds features the effect may vary by; W holds other confounders.

5. **Overlap check.** Plot propensity scores by group. Where treated and untreated do not overlap, the effect is not identified; trim and say so.

6. **Difference-in-differences:**

   ```python
   import statsmodels.formula.api as smf
   m = smf.ols("y ~ treated * post + C(unit) + C(period)", data=panel).fit(
       cov_type="cluster", cov_kwds={"groups": panel["unit"]})
   ```

   With unit and period fixed effects, read the `treated:post` coefficient. Plot pre-period trends and run an event study (leads and lags) to test parallel trends. With staggered adoption, two-way fixed effects can be biased; use a method built for it (for example Callaway and Sant'Anna) and check that package's docs.

7. **Synthetic control.** Build a weighted mix of untreated units that tracks the treated unit before treatment, then compare after. Report pre-period fit (RMSPE) and run placebo tests on each donor unit. Use a maintained package and check its docs for the API.

8. **Sensitivity.** Report how strong an unmeasured confounder would need to be to remove the effect (DoWhy has sensitivity refuters; check the docs for names in your version).

## Checks / Common mistakes

- Never adjust for post-treatment variables.
- Report the estimand (ATE, ATT, CATE) and the population it applies to.
- Always give intervals, not only point estimates.
- A passing refutation does not prove causality; it removes some doubts.
- Say plainly which assumptions are untestable (no unmeasured confounding, parallel trends).

## Output

- The DAG and the chosen design with reasons.
- Effect estimates with intervals, from at least two methods where possible.
- Refutation, overlap and sensitivity results.
- A plain-language summary of what the evidence supports and what it does not, plus the code to rerun.
