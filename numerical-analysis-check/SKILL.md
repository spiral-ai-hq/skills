---
name: numerical-analysis-check
description: Checks a numerical method before its results are trusted - condition number of the problem and how many digits the data supports, stability of the method (backward stability, A-stability, CFL), an empirical convergence study with observed vs theoretical order, and comparison with a high-precision or manufactured reference. Use when a user says "is my solver accurate", "convergence study", "order of accuracy", "condition number", "numerical stability", "how many digits can I trust", or "my simulation blows up".
---

# Numerical analysis check

Use to judge whether a numerical result is trustworthy. Work in Python (NumPy, SciPy, mpmath) unless the user's code is in another language; the same checks apply in MATLAB, Julia or C.

## Inputs (ask for anything missing)

- The problem (linear system, eigenproblem, root finding, quadrature, ODE, PDE, optimization) and its data.
- The method and its parameters (step size, mesh, tolerance, solver options).
- Floating-point precision used (float64 by default; float32 on GPUs) and the accuracy the user needs (digits or tolerance).
- The code, or enough of it to run the method at several resolutions.

## Steps

1. **Conditioning of the problem** (property of the problem, not the method):
   - Linear systems: `np.linalg.cond(A)` (2-norm; for large sparse, estimate the 1-norm with `scipy.sparse.linalg.onenormest` on A and its inverse via a factorization). Rule of thumb: relative error in x can be up to cond(A) times the relative error in the data; with machine epsilon 1.1e-16 (float64) you lose about log10(cond(A)) digits.
   - Root of f: condition about 1/|f'(x*)| relative to perturbations in f; multiple roots are ill-conditioned.
   - Function evaluation: relative condition |x f'(x) / f(x)|.
   - Eigenvalues of non-normal matrices: check eigenvector condition (`np.linalg.cond(V)`) or pseudospectra.
   State: data accurate to d digits and condition about 10^k leaves about d - k reliable digits.
2. **Stability of the method:**
   - Linear algebra: LU with partial pivoting is backward stable in practice (check growth factor if suspicious); QR and SVD are backward stable; normal equations square the condition number (prefer `np.linalg.lstsq` or QR). Compute the residual ||Ax - b|| / (||A|| ||x||): about machine epsilon means backward stable for that solve.
   - ODEs: for stiff problems (eigenvalues of the Jacobian with large negative real parts relative to the time scale) explicit methods need tiny steps; use an A-stable or L-stable method (`scipy.integrate.solve_ivp(..., method="Radau")` or `"BDF"`). Check the step size against the method's stability region using the Jacobian's eigenvalues.
   - PDEs, explicit time stepping: check the CFL condition, e.g. advection with forward Euler upwind: c dt / dx <= 1; heat equation FTCS: alpha dt / dx^2 <= 1/2. Report the actual number.
   - Catastrophic cancellation: look for subtraction of nearly equal numbers (e.g. 1 - cos x for small x, the quadratic formula with b^2 >> 4ac) and suggest stable rewrites (`np.expm1`, `np.log1p`, the alternative quadratic formula).
3. **Convergence study** (at least 4 resolutions, each refining by a factor r, usually 2):
   - Compute error e_h against a reference (exact solution, manufactured solution, or the finest run with Richardson's method if none).
   - Observed order p = log(e_h / e_{h/r}) / log(r) for each pair. Or fit log e vs log h with `np.polyfit`.
   - Compare with the theoretical order (e.g. trapezoid 2, Simpson 4, RK4 4, second-order central differences 2). A lower observed order points to a bug, a lack of smoothness in the solution, a boundary treatment of lower order, or a tolerance that dominates (e.g. `rtol` in `solve_ivp`, default 1e-3, swamps the discretization error).
   - Watch for the round-off floor: below some h the error stops falling or rises; report that h.
4. **Reference solution:**
   - High precision with mpmath: `from mpmath import mp; mp.dps = 50` and re-evaluate the quantity (e.g. `mp.quad`, `mp.findroot`, `mp.lu_solve`), or the same algorithm in higher precision to separate round-off from truncation.
   - Method of manufactured solutions for PDEs: choose u, compute the forcing term symbolically (SymPy), solve, measure error.
   - Known closed forms or published benchmark values only if the user supplies the source.
5. **Verdict:** how many digits of the result are trustworthy, given conditioning, discretization error (from the study) and solver tolerances. The smallest bound wins.

## Output

```
Problem: <type>  Method: <name, parameters>  Precision: float64  Needed: <digits/tolerance>

Conditioning: cond = <value> (<how computed>) -> about <k> digits lost; data good to <d> digits
Stability: <verdict with the check, e.g. CFL = 0.8 <= 1 OK; residual 3e-16 backward stable>

Convergence:
| h | error | observed order |
| ... |
Theoretical order: <p>   Match: yes / no (<reason>)
Round-off floor: <h, error>

Reference: <exact / manufactured / mpmath at N digits>
Trustworthy digits: <n>, limited by <conditioning / discretization / tolerance>
Fixes suggested: <list>
```

## Common pitfalls

- Measuring convergence against a reference that is itself not converged.
- Comparing in a norm that hides boundary errors (check the max norm as well as L2).
- Solver tolerance looser than the discretization error, so refining the mesh shows no improvement.
- Calling a method unstable when the problem is ill-conditioned (check step 1 before step 2).
