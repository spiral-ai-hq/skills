---
name: dsge-dynare
description: Sets up, solves, simulates and estimates a DSGE model in Dynare (.mod files) with the checks a referee asks for - steady-state residuals, Blanchard-Kahn conditions, prior table, multiple MCMC chains with convergence diagnostics, labelled impulse responses and model-vs-data moments. Use when an economist says "write a Dynare mod file", "my model doesn't solve", "Blanchard-Kahn conditions not satisfied", "estimate my New Keynesian model", or "plot IRFs".
---

# DSGE models in Dynare

Use for building or debugging a DSGE model in Dynare (MATLAB or GNU Octave). Check the version first: `dynare_version` in MATLAB/Octave, or the banner Dynare prints. Syntax below is for Dynare 5.x and 6.x.

## Inputs (ask for anything missing)

- The model equations, or the paper and equation numbers it follows (e.g. a textbook 3-equation New Keynesian model, Smets-Wouters 2007).
- Calibration targets (e.g. steady-state interest rate, labour share, hours) and their data sources.
- The goal: simulation only, or Bayesian / maximum likelihood estimation. For estimation: the observables, the data file (CSV, XLSX or .mat with one column per observable), the sample, and the transformation (log-difference, detrended, demeaned).

## Steps

1. **Write the .mod file** with these blocks in order:
   - `var` (endogenous, with `$LaTeX$` and `(long_name='...')` labels), `varexo` (shocks), `parameters`.
   - Parameter values, each with a comment naming its target or source.
   - `model;` ... `end;` (use `model(linear);` only if the equations are already log-linearized). Name each equation with `[name='...']` so residuals and errors are traceable.
   - `steady_state_model;` ... `end;` with the analytical steady state where it exists, or `initval;` ... `end;` with good guesses.
   - `shocks;` ... `end;` with `var e_x; stderr ...;`.
   Keep a parameter table (name, value, target or prior, source) next to the file.
2. **Steady state.** Run with `resid;` after the steady-state block and `steady;`. Every equation residual must be near zero (below 1e-8). If not, report which named equations fail; do not proceed.
3. **Determinacy.** Run `check;` and report: number of eigenvalues with modulus > 1 vs number of forward-looking (jumping) variables. Blanchard-Kahn needs them equal. Too many explosive roots means no stable solution; too few means indeterminacy (common cause: Taylor-rule inflation coefficient below 1). Also run `model_diagnostics;` to catch collinear or singular equations.
4. **Identification** (before estimation): `identification;` reports parameters that are not locally identified or are collinear; list them.
5. **Simulation:** `stoch_simul(order=1, irf=40, periods=0) y pi r;` (order=2 or 3 for nonlinear effects; add `pruning` at order 2+). Report IRFs with units (percent deviation from steady state if variables are logs) and horizon in quarters.
6. **Estimation:**
   - `varobs` with the observables; check the number of shocks plus measurement errors is at least the number of observables (else stochastic singularity).
   - `estimated_params;` block: for each parameter, prior shape (`beta_pdf`, `gamma_pdf`, `normal_pdf`, `inv_gamma_pdf`, `uniform_pdf`), mean and standard deviation, with the source of the prior in a comment.
   - Mode first: `estimation(datafile=data, first_obs=1, mode_compute=4, mh_replic=0, ...)`; check the mode with `mode_check`. Try `mode_compute=5` or `6` if the Hessian is not positive definite.
   - Then MCMC: `estimation(..., mode_file=<model>_mode, mode_compute=0, mh_replic=200000, mh_nblocks=2, mh_jscale=0.3, mh_drop=0.5, bayesian_irf, moments_varendo)`. At least two chains (`mh_nblocks >= 2`) so the Brooks-Gelman diagnostics are computed.
   - Tune `mh_jscale` until acceptance is roughly 20-35%; report the rate per chain.
   - Report convergence: Brooks-Gelman univariate and multivariate plots should stabilize; report the effective sample size if computed. Say if any parameter's posterior equals its prior (weakly identified).
7. **Model vs data:** a table of standard deviations, relative standard deviations, first-order autocorrelations and correlations with output, model vs data, using the same filter on both.

## Rules

- Never change an equation, timing convention or sign to make the model solve without telling the user which equation changed, what it was, and why.
- Never invent calibration values or priors: if the user has no source, say the value is an assumption and mark it so in the table.
- Stock variables use Dynare's end-of-period timing (capital `k` chosen at t appears as `k(-1)` in production); check this first when Blanchard-Kahn fails.

## Output

```
Dynare version: <x.y>   Mode: simulation / estimation
Files: <model>.mod, parameter table

Steady state: max |residual| = <value> (equation name)
Blanchard-Kahn: <n> eigenvalues > 1 vs <m> forward-looking variables -> satisfied / not

Priors and posteriors:
| Parameter | Prior (shape, mean, sd) | Source | Posterior mode | Posterior mean | 90% HPD |
MCMC: chains <n>, draws <n>, acceptance <%, %>, Brooks-Gelman <converged / not>

IRFs: <figure list, each with shock, size, units, horizon>
Moments: | Variable | Data sd | Model sd | Data autocorr | Model autocorr |
Changes made to equations: <none / list with reason>
```
