---
name: ab-test-readout
description: Writes an A/B test or online experiment readout from raw assignment and outcome data or a platform export. Runs a sample ratio mismatch (SRM) check, computes effect sizes with confidence intervals, reviews guardrail metrics and ends with a clear ship, do not ship or extend call. Use when a user asks to analyze an experiment, write up an A/B test, check SRM, compute lift and p-values, or decide whether to ship a variant from Optimizely, Statsig, Eppo, GrowthBook, Amplitude or a CSV of results.
---

# A/B Test Readout

Produces a decision-ready experiment readout: data checks, primary effect with intervals, guardrails, segments, and a ship call.

## When to use

- An experiment has finished (or hit its planned sample) and needs a write-up.
- A stakeholder asks "did it win?" or "is this result real?"
- Results from a platform look odd and need a sanity check.

## When not to use

- Designing the test (power, sample size) before launch. Do that separately, though step 1 below reuses the plan.
- Observational before/after comparisons with no randomization. Those need causal inference methods.

## Before you start

Get from the user:

1. The pre-registered plan if any: hypothesis, primary metric, guardrails, minimum detectable effect, alpha, planned sample size or duration, planned split.
2. Data: per-unit rows (unit_id, variant, exposure time, metric values) or per-variant aggregates (n, sum, sum of squares, or conversions).
3. The randomization unit (user, session, account) and the analysis unit. If they differ, flag it.
4. The platform's own stats method if comparing (frequentist fixed horizon, sequential, CUPED, Bayesian). Check the vendor's docs for how it computes intervals.

Keep user-level data local. Share only aggregates.

## Workflow

1. **Restate the plan.** If there was none, say the readout is exploratory and keep the primary metric to one.

2. **Sample ratio mismatch check.** Chi-square goodness of fit on unit counts vs the planned split.

   ```python
   from scipy.stats import chisquare
   observed = [n_control, n_treatment]
   total = sum(observed)
   expected = [total * 0.5, total * 0.5]  # use the planned split
   stat, p = chisquare(observed, f_exp=expected)
   ```

   A very small p (common thresholds are 0.001 or 0.0005) means SRM. Stop and investigate assignment, bot filtering, logging or redirect loss before reading any effect.

3. **Other validity checks:** pre-period metric balance, exposure dates match the plan, no unit in both arms, novelty effect (plot daily effect).

4. **Primary effect.**
   - Conversion (binary): difference in proportions, two-proportion z-test, Wald or Newcombe interval.
   - Continuous (revenue, time): Welch's t-test; for heavy tails, also a bootstrap interval or winsorize at a stated percentile.
   - Ratio metrics where the analysis unit differs from the randomization unit (clicks per session, randomized by user): use the delta method or a bootstrap clustered by randomization unit.
   - Report absolute difference, relative lift, the confidence interval for each, and the p-value.

   ```python
   import numpy as np
   from statsmodels.stats.proportion import confint_proportions_2indep, test_proportions_2indep
   ci = confint_proportions_2indep(x_t, n_t, x_c, n_c, compare="diff")
   test = test_proportions_2indep(x_t, n_t, x_c, n_c, compare="diff")
   ```

5. **Variance reduction.** If pre-period data exist, CUPED (regress on the pre-period covariate) narrows intervals. Report whether it was used.

6. **Guardrails.** Check each guardrail (errors, latency, unsubscribes, revenue) for harm. A non-significant guardrail is not proof of no harm; report its interval and whether it excludes the harm threshold.

7. **Multiple comparisons.** If there are several variants or primary metrics, correct (Bonferroni or Holm) or say clearly which comparison was planned. Segment cuts are exploratory unless pre-registered.

8. **Peeking.** If the test was stopped early on a fixed-horizon method, say the p-value is not valid as stated. Sequential methods need their own boundaries.

9. **Make the call.**
   - Ship: primary effect positive, interval excludes zero (or meets the planned threshold), guardrails safe.
   - Do not ship: effect negative or guardrail harm.
   - Inconclusive: interval includes zero and the plausible effects are still worth knowing. Recommend extend only if the planned sample was not reached; otherwise call it a flat result.

## Checks / Common mistakes

- Never read effects before the SRM check passes.
- Do not report relative lift without the baseline rate.
- "Not significant" does not mean "no effect". Show the interval.
- Do not cherry-pick a winning segment and ship on it.
- Check that units who never saw the change are handled per the plan (intent-to-treat vs triggered analysis).
- Write the time window and data freshness.

## Output

A readout in Markdown:

1. One-line decision and why.
2. Test setup: dates, split, units, sample per arm.
3. Validity: SRM result, other checks.
4. Primary metric table: control, treatment, absolute diff, relative lift, CI, p.
5. Guardrails table.
6. Secondary and segment results, labeled exploratory.
7. Caveats and next steps.
