---
name: structural-estimation
description: Guides a structural econometric model from specification to estimates and counterfactuals - BLP random-coefficients demand (PyBLP), dynamic discrete choice (NFXP, CCP, MPEC) or GMM - with identification arguments, instrument checks, a simulation-recovery test and convergence logs. Use when an economist says "estimate a BLP model", "structural estimation", "dynamic discrete choice", "Rust model", "run a merger counterfactual", or "my GMM won't converge".
---

# Structural estimation

Use when estimating an economic model's primitives (preferences, costs, dynamics) and running counterfactuals with them.

## Inputs (ask for anything missing)

- Model class: static demand (logit, nested logit, BLP random coefficients), supply side (Bertrand-Nash pricing), dynamic discrete choice (single agent), or a general GMM / maximum likelihood model.
- Data: unit of observation (market-product, individual-choice, firm-period), number of markets, products, periods; key variables (shares, prices, characteristics, states, choices).
- The moments or likelihood to use, and the software: Python (PyBLP, NumPy/SciPy, JAX), R, Stata, Julia, MATLAB.
- The counterfactual question (merger, tax, new product, policy change).

## Steps

1. **Write the model first, in LaTeX**, before any code: utility or payoff, the error structure (e.g. i.i.d. type I extreme value), the parameters, the equilibrium or optimality conditions, and the estimating equations. For each parameter, write one line: "identified by ...". Stop and ask the user if any parameter has no stated source of identifying variation.
2. **BLP demand** (Berry, Levinsohn and Pakes 1995; Conlon and Gortmaker 2020 for PyBLP practice):
   - Instruments must be named and justified: cost shifters, Hausman prices (with the independence assumption stated), BLP sums of rival characteristics, or differentiation instruments (Gandhi and Houde 2019). Compute optimal instruments in a second step where possible (`results.compute_optimal_instruments()` in PyBLP).
   - Check first-stage strength for the price instrument(s) in the logit IV regression (report the first-stage F; the Olea-Pflueger effective F if errors are heteroskedastic or clustered).
   - Contraction tolerance tight (1e-12 or tighter on log shares, PyBLP's default iteration is `pyblp.Iteration('squarem', {'atol': 1e-14})`), and an outer optimizer gradient check.
   - Estimate from at least 5 starting values for the nonlinear parameters; report if they reach different objective values.
   - Use enough simulation draws or quadrature (`pyblp.Integration('product', size=...)` or Halton draws with 1,000+ per market) and check results are stable when draws double.
3. **Dynamic discrete choice** (Rust 1987; Hotz and Miller 1993; Su and Judd 2012):
   - State the discount factor: fixed and its value, or estimated with the exclusion restriction that identifies it. Say so plainly; it is usually not identified without one.
   - Define the state space and its discretization; report its size.
   - Method: NFXP (nested fixed point, solve value function per parameter guess), CCP (two-step with first-stage choice probabilities, faster but sensitive to first-stage error), or MPEC (constrained optimization, e.g. with Ipopt or KNITRO).
   - Check the inner Bellman iteration converged (sup norm change < 1e-10) at the final estimate, and use Newton-Kantorovich polishing for NFXP when beta is near 1.
4. **GMM in general:** report the number of moments vs parameters; use two-step or continuously updated efficient weighting; report Hansen's J test when over-identified; check the Jacobian rank at the estimate.
5. **Simulation recovery test (required before real data):** fix parameters at plausible values, simulate a dataset of the same size and structure, estimate, and repeat for 50-100 replications if time allows. Report mean bias and RMSE per parameter. If a parameter is not recovered, it is not identified by this design; stop and tell the user.
6. **Estimate on real data.** Report:
   - estimates with standard errors (clustered as the design requires),
   - own- and cross-price elasticities (median and distribution) or marginal effects,
   - implied markups and marginal costs when a supply side is included; flag negative marginal costs,
   - fit: targeted moments vs data, and at least one untargeted moment.
7. **Counterfactuals.** Only from a converged estimate. List every assumption that is held fixed (e.g. product set, conduct, unobserved quality xi). For mergers, compute new equilibrium prices (`results.compute_prices(firm_ids=...)` in PyBLP) and consumer surplus change. Report uncertainty by parametric bootstrap from the estimate's covariance (`results.bootstrap(...)`) where possible.

## Rules

- Never present a counterfactual from a run whose optimizer or inner loop did not converge; say what failed.
- Never invent estimates, elasticities or literature values; cite only papers the user can check.
- Keep a seed for every simulation.

## Output

```
Model: <one paragraph + LaTeX equations>
Identification: | Parameter | Source of variation |

Simulation recovery:
| Parameter | True | Mean estimate | Bias | RMSE |

Estimates:
| Parameter | Estimate | SE | Notes |
Elasticities / markups summary: <table>
Fit: | Moment | Data | Model | Targeted? |

Convergence log:
| Start # | Objective | Gradient norm | Converged? | Inner-loop max error |

Counterfactual <name>: assumptions held fixed; results table; one paragraph of interpretation.
```
