---
name: model-cards
description: Writes a model card for a trained machine learning model from its logged run, including parameters, metrics, training and evaluation data, and evaluation slices. Follows the standard Model Cards for Model Reporting sections and the Hugging Face model card format (README.md with YAML metadata). Pulls facts from MLflow or Weights and Biases runs and flags gaps. Use when a user asks for a model card, model documentation, a model README, intended use and limitations, fairness or slice metrics write-up, or documentation before a model release or review.
---

# Model Cards

Turns a model's logged run and evaluation results into an accurate model card that says what the model is for, how well it works, and where it fails.

## When to use

- Before releasing or handing off a model.
- Publishing a model on the Hugging Face Hub.
- An internal review asks for model documentation.

## When not to use

- Dataset documentation alone (write a datasheet or dataset card instead).
- Regulatory conformity documents. A model card can feed them, but legal and compliance professionals must review those; say so.

## Before you start

- Where the facts live: MLflow run ID, W&B run path, a training repo, evaluation notebooks.
- Intended users and uses, and uses the owner wants to rule out. Only the owner can state these; ask.
- Evaluation slices: which groups or conditions were evaluated (region, device, language, age band, data source).
- Whether the card will be public. If so, remove internal paths, customer names and personal data.

## Workflow

1. **Collect facts from the run.** Do not write numbers from memory.

   ```python
   from mlflow.tracking import MlflowClient
   run = MlflowClient().get_run(run_id)
   params, metrics, tags = run.data.params, run.data.metrics, run.data.tags
   ```

   For W&B: `wandb.Api().run("entity/project/run_id")` gives `.config` and `.summary`. Record the run ID, code commit and date.

2. **Collect slice results.** Get per-slice metrics from the evaluation output (for example a table of metric by group with counts). If missing, compute them on the held-out set and record the code. Include slice sizes; small slices get wide intervals.

3. **Write the card** with these sections:
   - **Model details:** name, version, date, owner/contact, model type and architecture, training framework, license, run ID and commit.
   - **Intended use:** primary uses, primary users, out-of-scope uses.
   - **Factors:** groups, instruments and environments that may change performance.
   - **Metrics:** which metrics and why, thresholds used, how uncertainty was estimated.
   - **Training data:** source, time range, size, preprocessing, labeling process, known gaps. Link to a dataset card if one exists.
   - **Evaluation data:** source, how it differs from training data, size.
   - **Quantitative analyses:** overall and per-slice metrics in tables with counts and intervals.
   - **Ethical considerations:** sensitive data used, risks of harm, mitigations taken.
   - **Caveats and recommendations:** known failure modes, monitoring advice, when to retrain.

4. **Hugging Face format** if publishing there: a `README.md` with YAML front matter, then the sections above.

   ```yaml
   ---
   license: apache-2.0
   language: en
   library_name: transformers
   tags: [text-classification]
   datasets: [org/dataset-name]
   metrics: [f1]
   ---
   ```

   Check the Hugging Face "Model Cards" docs for the current metadata fields, including `model-index` for structured results.

5. **Mark gaps.** Where a fact is unknown, write "Not recorded" and add it to an open-items list. Never fill gaps with guesses.

6. **Review with the owner** for intended and out-of-scope uses and ethical considerations.

## Checks / Common mistakes

- Every number matches the logged run or evaluation output; cite the source run.
- Overall metrics alone hide failures; include slices and their sizes.
- Test set and training set time ranges are stated, so readers can judge drift.
- Out-of-scope uses are explicit.
- No personal data, secrets or internal URLs in a public card.
- For high-stakes uses (credit, hiring, health, legal), state that the card is documentation, not a fairness or legal assessment, and that qualified reviewers must assess the model.

## Output

- The model card as Markdown (`MODEL_CARD.md` or a Hub `README.md`).
- A list of open items the owner must fill or confirm.
- The run IDs and evaluation code references used.
