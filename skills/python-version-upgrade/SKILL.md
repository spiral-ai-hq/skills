---
name: python-version-upgrade
description: Moves a Python codebase to a newer Python version one minor version at a time - finds every version pin, checks dependency support first, applies ruff pyupgrade fixes, replaces removed stdlib modules and updates CI and Docker in the same step, with tests after each step. Use when the user says "upgrade to Python 3.12", "drop Python 3.8", "move off an end-of-life Python" or "bump requires-python".
---

# Python version upgrade

Use this to move a project from one Python version to a newer one safely.

## 1. Find every place the version is pinned

Search and list each hit with file and line:

```sh
rg -n "requires-python|python_requires|python-version|python_version|target-version|py3[0-9]+|python:3\.[0-9]+|PYTHON_VERSION" \
  -g 'pyproject.toml' -g 'setup.cfg' -g 'setup.py' -g '.python-version' -g 'tox.ini' -g 'noxfile.py' \
  -g 'Dockerfile*' -g '*.yml' -g '*.yaml' -g 'runtime.txt' -g 'Pipfile' -g '.tool-versions' -g 'environment.yml'
```

Typical places: `[project] requires-python`, `.python-version` (pyenv/uv), `runtime.txt` (Heroku-style), `.tool-versions` (asdf/mise), CI matrices (`actions/setup-python` `python-version`), Docker `FROM python:3.x`, `tox.ini` envlist, `[tool.ruff] target-version`, `[tool.mypy] python_version`, `[tool.black] target-version`, Pipfile `python_version`, conda `environment.yml`.

State the current version and the target. Ask the user for the target if not given; check the target is not end-of-life (python.org "Status of Python versions" page / PEP 602 annual cycle).

## 2. Check dependencies before touching code

1. List direct dependencies (`pyproject.toml`, `requirements*.txt`).
2. For each, check the target is supported: the package's PyPI classifiers / `Requires-Python`, and whether wheels exist for the target (`pip download <pkg>==<ver> --python-version 3.12 --only-binary=:all: --no-deps -d /tmp/x`). C-extension packages (numpy, pandas, lxml, psycopg2, grpcio) are the usual blockers.
3. Try resolving in a clean virtual environment on the target version: `uv venv -p 3.12 && uv pip install -r requirements.txt` (or `python3.12 -m venv .venv && .venv/bin/pip install -r requirements.txt`).
4. List blockers (package, current version, first version supporting target, notes) before any code change. If a blocker has no supported release, stop and report.

## 3. Upgrade one minor version per step

For a jump of more than one minor (3.9 → 3.12), do 3.9 → 3.10 → 3.11 → 3.12. Each step:

1. Create the environment for the step's version and install dependencies (bumping only the blockers found).
2. Apply syntax upgrades scoped to the new floor:
   ```sh
   ruff check --select UP --target-version py310 --fix .
   ```
   (`target-version` uses `py39`, `py310`, `py311`, `py312`, `py313`.) Without ruff: `pyupgrade --py310-plus $(git ls-files '*.py')`. Review the diff: `UP007` (`X | Y` unions) and `UP006` (builtin generics) are safe on the floor version; check any runtime-evaluated annotations (pydantic, dataclasses, `typing.get_type_hints`).
3. Replace removed or deprecated stdlib modules (see table below). Grep: `rg -n "^\s*(import|from) (distutils|imp|asynchat|asyncore|smtpd|cgi|cgitb|telnetlib|crypt|pipes|nntplib|imghdr|sndhdr|audioop|chunk|mailcap|msilib|nis|ossaudiodev|spwd|sunau|uu|xdrlib|lib2to3)\b"`.
4. Run with warnings visible: `python -W error::DeprecationWarning -m pytest` (or `-W default` if the dependency tree is noisy) and fix warnings that come from the project's own code.
5. Update, in the same commit: `requires-python`, `.python-version`, CI matrix, Docker base image, tool `target-version` settings.
6. Run the full test suite. Stop on failure and report it.

## Removed stdlib modules and replacements

| Removed in | Module | Replacement |
|---|---|---|
| 3.12 | `distutils` | `setuptools` (build), `shutil` / `sysconfig` / `packaging.version` (runtime) |
| 3.12 | `imp` | `importlib` (`importlib.util.spec_from_file_location`, `importlib.reload`) |
| 3.12 | `asynchat`, `asyncore` | `asyncio` |
| 3.12 | `smtpd` | `aiosmtpd` (third party) |
| 3.13 | `cgi`, `cgitb` | `email.message` / `urllib.parse.parse_qs`; a web framework |
| 3.13 | `telnetlib` | `telnetlib3` (third party) or raw sockets |
| 3.13 | `crypt` | `hashlib`, `passlib` / `bcrypt` (third party) |
| 3.13 | `pipes` | `shlex.quote`, `subprocess` |
| 3.13 | `imghdr` | `filetype` or Pillow (third party) |
| 3.13 | `lib2to3` | `libcst` or `ast` |
| 3.13 | others from PEP 594 | see PEP 594 for each |

Also check the "What's New in Python 3.x" page for the step's version ("Removed" and "Porting to" sections) for API removals (e.g. 3.12 removed `unittest` aliases like `assertEquals`; 3.11 removed `asyncio.coroutine`; 3.10 removed `collections` ABC aliases such as `collections.Mapping`).

## Rules

- Never update CI, Docker or `requires-python` separately from the code they test.
- Never drop support for an old version that downstream users need without asking (libraries publish to others; applications do not).
- Do not mix the upgrade with unrelated refactors.

## Output

```
## Python upgrade: <from> → <to>
Pins found: <file:line list>
Dependency blockers: <package — needed version — status>

| Step | Version | Code changes | Stdlib replacements | Deps bumped | Tests |
|---|---|---|---|---|---|
| 1 | 3.9 → 3.10 | ruff UP: 42 fixes | none | numpy 1.21 → 1.22 | 812 passed |

Skipped / deferred: <dependency or change — reason>
```
