---
name: misra-cpp-compliance
description: Checks C++ code against the coding standard the team has adopted (MISRA C++:2023 or AUTOSAR C++14) - confirms the rule set and deviations file, maps rules to available checkers, reviews uncovered rules by hand with rule numbers, classifies findings by the rule set's own categories, and records deviations instead of skipping. Use when the user asks for a "MISRA C++ check", "AUTOSAR C++14 review", "safety coding standard compliance" or "prepare a deviation record" for C++ code.
---

# MISRA C++ / AUTOSAR C++14 compliance

Use this for safety- or security-critical C++ that must follow MISRA C++:2023 or AUTOSAR C++14 (Guidelines for the use of the C++14 language in critical and safety-related systems). Rule texts are copyrighted by MISRA / AUTOSAR: cite rule numbers and short paraphrases, never paste full rule text, and ask the user for their licensed copy when a rule's exact wording matters.

This review supports, and does not replace, the project's formal compliance process (e.g. MISRA Compliance:2020 guidance, ISO 26262 or IEC 61508 assessment). Say so in the output.

## 1. Ask before starting (never assume)

- Which rule set and version: MISRA C++:2023, MISRA C++:2008, or AUTOSAR C++14 (R17-03 / R18-10 / R19-03 etc.).
- Which C++ standard the code targets (MISRA C++:2023 targets C++17).
- The project's guideline re-categorization plan and deviations file (permits and existing deviations), if any.
- The scope: files/directories, and whether third-party and generated code are excluded.
- Which checkers they have licences for.

## 2. Map rules to checkers

| Checker | Coverage notes |
|---|---|
| Commercial MISRA/AUTOSAR tools (Helix QAC, Parasoft C/C++test, LDRA, Polyspace Bug Finder, PC-lint Plus, Coverity, SonarQube with C++ plugin, Axivion) | Publish per-rule coverage matrices; use the vendor's matrix for the exact version |
| clang-tidy | No MISRA module; partial overlap via `cppcoreguidelines-*`, `bugprone-*`, `hicpp-*`, `cert-*`, `misc-*`. Map individual checks to rules by hand |
| cppcheck | The free MISRA addon (`--addon=misra`) covers MISRA **C** 2012 only, not C++; Cppcheck Premium sells MISRA C++ and AUTOSAR coverage |
| Compiler warnings | `-Wall -Wextra -Wconversion -Wsign-conversion -Wshadow -Wold-style-cast -Wuseless-cast -Wnull-dereference` overlap some rules |

Build a coverage table: rule → checker(s) or "manual". Rules that are undecidable (MISRA's "undecidable" class) or not covered by any available tool go to manual review. Say plainly which rules have no tool coverage.

Run the tools with the real compile flags (from `compile_commands.json`) and save their reports.

## 3. Manual review of uncovered rules

Read the code for each uncovered rule. Typical manual-heavy topics (check the exact rule numbers in the user's rule set):

- Dynamic memory use after initialization; `new`/`delete` restrictions.
- Exception handling policy (whether exceptions are allowed at all; `noexcept` contracts).
- Recursion and unbounded loops.
- Implicit conversions and integer promotions; narrowing; signed/unsigned mixing.
- Use of `reinterpret_cast`, C-style casts, unions, `goto`.
- Single point of exit (rule-set dependent), `switch` completeness and fall-through.
- Unused code, unused parameters and return values ignored.
- Use of banned library parts (`<cstdlib>` `atoi`/`exit`, `<csignal>`, `<ctime>`, `<cstdio>` in some sets).

For every finding cite the rule number of the rule set in use, in its own format: "MISRA C++:2023 Rule <x.y.z>" (or "Dir <x.y.z>" for directives), "AUTOSAR C++14 <Axx-y-z | Mxx-y-z>". Take the number from the tool report or the user's copy of the standard. If you are not sure of a rule number, say "rule number to confirm against the standard" rather than guessing.

## 4. Classify

Use the categories the rule set defines:

- **MISRA C++:2023**: Mandatory, Required, Advisory (plus Decidable / Undecidable). Mandatory rules cannot be deviated.
- **AUTOSAR C++14**: Required and Advisory, with "Enforcement by" automated, partially automated or non-automated.
- Apply the project's re-categorization plan if it has one (e.g. Advisory raised to Required).

## 5. Fix or deviate

- Propose fixes that keep behavior; show the before/after code. Prefer the smallest change (an explicit `static_cast`, a `default:` branch, `[[nodiscard]]` handling, `std::array` instead of a C array).
- When a finding is kept, draft a deviation record instead of skipping it: rule, location, justification (why compliance is impractical here), risk and mitigation (tests, reviews, runtime checks), and an approver field left blank for the team. Never deviate a Mandatory rule.
- Never silence a checker with suppression comments without a matching deviation entry.
- Re-run the tools after fixes and confirm the finding is gone.

## Output

```
Rule set: <MISRA C++:2023 | AUTOSAR C++14 R..>, target C++<NN>, scope <paths>
Tools run: <tool version — command>
Not professional certification: supports the team's compliance process.

## Findings
| File | Line | Rule | Category | Source (tool/manual) | Finding | Fix or deviation |
|---|---|---|---|---|---|---|

## Deviations (draft)
| ID | Rule | Location | Justification | Risk / mitigation | Approver |
|---|---|---|---|---|---|

## Coverage note
Rules checked by tools: <n>; manually: <n>; not checked: <list with reason>
```
