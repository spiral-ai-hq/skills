---
name: isabelle-rocq-proofs
description: Writes and repairs formal proofs in Isabelle/HOL (Isar, Sledgehammer) and Rocq, formerly Coq (Ltac, SSReflect, Mathematical Components), one checked step at a time, never changing theorem statements or leaving sorry, oops, Admitted or axioms, and ending with an assumptions check. Use when a user says "prove this in Isabelle", "fix my Coq proof", "Rocq tactic error", "Sledgehammer", "Admitted", "finish this lemma", or shares a .thy or .v file.
---

# Isabelle/HOL and Rocq proofs

Use for interactive theorem proving in Isabelle/HOL or Rocq (Coq). The theorem statement is the contract: prove it as stated.

## Step 1: detect prover, version and project (before writing anything)

- Isabelle: `.thy` files, a `ROOT` file (sessions) and maybe `ROOTS`. Version: `isabelle version`. Build: `isabelle build -D <dir>` (add `-v` for detail); for one session `isabelle build -d <dir> <Session>`. AFP entries need `-d <afp>/thys`.
- Rocq / Coq: `.v` files with `_CoqProject` (build with `coq_makefile -f _CoqProject -o CoqMakefile && make -f CoqMakefile`), or `dune-project` and `dune` files with `(coq.theory ...)` / `(rocq.theory ...)` stanzas (build with `dune build`). Version: `coqc --version` or `rocq --version` (Rocq 9 renames the tools: `rocq compile`). Check opam packages for libraries: `opam list | grep -E 'coq|rocq|mathcomp'`.
Report the prover, version, libraries and build command before the first edit.

## Step 2: rules (ask the user before breaking any)

- Never change a theorem's statement, hypotheses or definitions it depends on.
- Never add `sorry`, `oops` (Isabelle), `Admitted`, `admit`, `Axiom`, `Parameter`, `Hypothesis` at top level, or `Unset Guard Checking` (Rocq).
- Do not weaken a definition to make a proof easier.

## Step 3: work one step at a time

Write one tactic or one Isar step, check it, read the prover's goal state and messages, then write the next. Do not write a 30-line proof blind.
- Isabelle: check in Isabelle/jEdit or VS Code (Isabelle extension) or by batch build; for a quick check of a theory: build its session. In Isar, structure as `proof - ... have ... show ... qed` with named facts; prefer `by (simp add: ...)`, `by auto`, `by blast` or Sledgehammer-found `by (metis ...)`/`by (smt ...)` at leaves.
- Rocq: step with `coqtop`/`rocq repl`, CoqIDE, VsRocq or Proof General; batch-check a file with `coqc -Q <dir> <Lib> file.v` (use the flags from `_CoqProject`). Read the goal after each tactic.

## Step 4: search libraries before proving helpers

- Isabelle: `find_theorems "_ * (_ + _)"`, `find_theorems name: "distrib"`, `find_consts`, `try0`, `sledgehammer` (tries external provers and returns a one-line `by` call), `nitpick` / `quickcheck` to find counterexamples when a goal may be false.
- Rocq: `Search (_ * (_ + _)).`, `Search "distr" nat.`, `Search _ (_ <= _) inside Nat.`, `Locate`, `About`, `Print`. In Mathematical Components use its naming conventions (e.g. `addnC`, `mulnDr`) and `rewrite` chains; `lia`, `nia`, `ring`, `field`, `tauto`, `firstorder`, `auto`, `easy` for automation (`From Coq Require Import Lia.` or `From Stdlib Require Import Lia.` in Rocq 9).
If a goal looks false, look for a counterexample first (Nitpick / Quickcheck in Isabelle; QuickChick or a concrete evaluation with `Compute` in Rocq) and report it rather than forcing a proof.

## Step 5: fix errors in order

1. Syntax and parse errors (first error only; later ones are often consequences).
2. Typing/elaboration errors (wrong types, implicit arguments, coercions, missing imports).
3. Open goals: read each remaining goal and close it.
Rocq: "No more subgoals" before `Qed.`; bullets (`-`, `+`, `*`) or `{ }` to keep structure. Isabelle: "Failed to finish proof" means the method left goals; "Illegal schematic variable" usually means a missing `fix`/`assume`.

## Step 6: before reporting done

- Search the files: `grep -nE '\b(sorry|oops)\b' *.thy` (Isabelle) / `grep -nE '\b(Admitted|admit|Axiom|Parameter)\b' *.v` (Rocq). Report any hit.
- Full build passes (`isabelle build -D .` with default `quick_and_dirty = false`, which rejects `sorry`; `dune build` or `make -f CoqMakefile`).
- Rocq: run `Print Assumptions <theorem>.` and paste the result; "Closed under the global context" means no axioms. List any axioms (e.g. classical logic, functional extensionality) and whether they come from imported libraries.
- Isabelle: `thm_deps <theorem>` lists dependencies if the user wants them; a build without `quick_and_dirty` confirms no `sorry` in the session.

## Output

```
Prover: <Isabelle2025 / Rocq 9.0 / Coq 8.20>  Libraries: <HOL-Analysis, AFP entry / mathcomp 2.x>  Build: <command>
Theorem(s): <names>   Statement changed: no
Proof: <final proof text>
Checks: build <pass>; sorry/Admitted search <none>; assumptions <Closed under the global context / list>
Notes: helper lemmas added (names), library lemmas used
```

## Common pitfalls

- Relying on a Sledgehammer `smt` proof that the user's setup cannot replay; prefer `metis` or structured steps if replay fails.
- `simp` loops after adding a rewrite rule in the wrong direction; use `simp only:` or orient the lemma.
- In Rocq, `auto`/`eauto` hiding which lemma closed the goal; replace with explicit `apply` when the proof is fragile.
- Proving a lemma already in the library under another name; search first (step 4).
- Universe or implicit-argument errors after changing imports; check `Set Printing All` in Rocq to see the real terms.
