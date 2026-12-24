---
name: snakemake-workflow-author
description: Writes, lints and tests Snakemake workflows that follow the Snakemake Workflow Catalog standard layout - config schema, sample sheet, per-rule log, threads, resources and conda/container directives, wildcard constraints, input functions - and checks every change with snakemake --lint, a dry run and a small .tests/ integration run. Use when a user says "write a Snakemake pipeline", "convert my bash script to Snakemake", "snakemake lint errors", "my Snakefile dry run fails", or "make this workflow reproducible".
---

# Snakemake workflow author

Use when creating or editing a Snakemake workflow. Check the version first (`snakemake --version`); Snakemake 8 changed several CLI flags (noted below).

## Standard layout (Snakemake Workflow Catalog / snakemake-workflows template)

```
workflow/
  Snakefile
  rules/<topic>.smk
  envs/<tool>.yaml          # one conda env per tool, pinned versions
  scripts/<name>.py|.R
  schemas/config.schema.yaml
  schemas/samples.schema.yaml
config/
  config.yaml
  samples.tsv
.tests/integration/         # tiny test data and its own config
```

## Steps

1. **Ask** for the steps of the analysis, tools and versions, input file patterns, sample sheet columns, and where it will run (local, SLURM, cloud).
2. **Snakefile skeleton:**
   ```python
   from snakemake.utils import min_version, validate
   import pandas as pd
   min_version("8.0")
   configfile: "config/config.yaml"
   validate(config, "schemas/config.schema.yaml")
   samples = pd.read_csv(config["samples"], sep="\t", dtype=str).set_index("sample", drop=False)
   validate(samples, "schemas/samples.schema.yaml")
   wildcard_constraints:
       sample="|".join(samples.index)
   include: "rules/qc.smk"
   rule all:
       input: expand("results/qc/{sample}_fastqc.html", sample=samples.index)
   ```
3. **Every rule** has `input`, `output`, `log`, `threads`, `resources` and a software directive (`conda:` and/or `container:`); `params` for non-file options. Example:
   ```python
   rule fastp:
       input:
           r1=lambda wc: samples.loc[wc.sample, "fq1"],
           r2=lambda wc: samples.loc[wc.sample, "fq2"],
       output:
           r1="results/trimmed/{sample}_R1.fq.gz",
           r2="results/trimmed/{sample}_R2.fq.gz",
           json="results/trimmed/{sample}.fastp.json",
       log: "logs/fastp/{sample}.log"
       threads: 4
       resources: mem_mb=4000, runtime=60
       conda: "../envs/fastp.yaml"
       shell:
           "fastp -i {input.r1} -I {input.r2} -o {output.r1} -O {output.r2} "
           "-j {output.json} -w {threads} > {log} 2>&1"
   ```
   Rules:
   - Never loop over samples inside one rule's shell; let wildcards fan out.
   - Use input functions (or `lookup()` in Snakemake 8) for sample sheet values, not hard-coded paths.
   - Mark large intermediates `temp()` and final outputs `protected()` where appropriate.
   - Scripts via `script:` read `snakemake.input`, `snakemake.output`, `snakemake.log`.
   - Paths in rules are relative to the working directory; `conda:`, `script:` and `include:` paths are relative to the file that contains them.
4. **Conda envs** pin versions and channels:
   ```yaml
   channels: [conda-forge, bioconda]
   dependencies: [fastp=0.23.4]
   ```
   (`nodefaults` in channels avoids the Anaconda defaults channel.)
5. **Config schema** (JSON Schema in YAML) lists required keys and types; sample schema lists required columns.
6. **Check after every change:**
   ```sh
   snakemake --lint                         # fix every finding
   snakefmt --check workflow/                # formatting, if snakefmt is installed
   snakemake -n -p                          # dry run, print shell commands
   snakemake --rulegraph | dot -Tsvg > rulegraph.svg   # needs graphviz
   ```
7. **Integration test** on tiny data (a few thousand reads, a small reference):
   ```sh
   snakemake --directory .tests/integration --cores 2 --sdm conda   # Snakemake 8
   snakemake --directory .tests/integration --cores 2 --use-conda   # Snakemake 7
   ```
   Then check outputs: `md5sum` against a stored `expected.md5` for deterministic outputs, or check line counts or key values for outputs with timestamps.
8. **Cluster/cloud**: use a profile (`--profile profiles/slurm`) with the executor plugin in Snakemake 8 (`snakemake-executor-plugin-slurm`, `--executor slurm`); do not hard-code `sbatch` in rules.

## Output

```
Files written: <list>
Lint: <n findings -> 0>   (paste remaining findings, if any)
Dry run: <n jobs> across <rules>:
| Rule | Jobs |
Integration test: pass/fail, outputs checked by <md5 / counts>
Run command: snakemake --cores <n> --sdm conda [--profile ...]
```
