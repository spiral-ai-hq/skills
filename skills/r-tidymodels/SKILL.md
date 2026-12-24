---
name: r-tidymodels
description: Builds predictive models in R with the tidymodels packages. Covers data splitting with rsample, preprocessing with recipes, model specs with parsnip, workflows, cross-validation and resampling, hyperparameter tuning with tune and dials, metrics with yardstick, and a final fit with last_fit. Use when a user works in R and mentions tidymodels, recipes, parsnip, workflows, tune_grid, vfold_cv, yardstick, roc_auc, or wants to train, tune and evaluate a classification or regression model without data leakage.
---

# R tidymodels

Helps train and evaluate models in R with tidymodels, keeping preprocessing inside resampling so results are honest.

## When to use

- Classification or regression on tabular data in R.
- Tuning hyperparameters with cross-validation.
- Comparing several models on the same resamples.

## When not to use

- Python projects (use scikit-learn).
- Pure statistical inference where coefficients and p-values are the goal; plain `lm`/`glm` reporting may fit better.

## Before you start

- R version and package versions: `packageVersion("tidymodels")`. Install with `install.packages("tidymodels")` if missing; engine packages (for example `ranger`, `xgboost`, `glmnet`) are separate installs.
- The outcome, its type, and the metric that matters (for example ROC AUC, RMSE). For imbalanced classes, agree on the metric first.
- Whether rows are independent. Grouped or time-ordered data need group or time-based resampling.
- Keep personal data local; do not paste rows into outside tools.

## Workflow

1. **Split once, early.**

   ```r
   library(tidymodels)
   set.seed(42)
   split <- initial_split(df, prop = 0.8, strata = churned)
   train <- training(split)
   test  <- testing(split)
   folds <- vfold_cv(train, v = 5, strata = churned)
   ```

   Use `group_vfold_cv()` for grouped data and `rolling_origin()` or `sliding_period()` for time series.

2. **Recipe for preprocessing.** All learned steps (imputation, scaling, encoding) live here so they are fit inside each fold.

   ```r
   rec <- recipe(churned ~ ., data = train) |>
     update_role(customer_id, new_role = "id") |>
     step_impute_median(all_numeric_predictors()) |>
     step_novel(all_nominal_predictors()) |>
     step_dummy(all_nominal_predictors()) |>
     step_zv(all_predictors()) |>
     step_normalize(all_numeric_predictors())
   ```

3. **Model spec with parsnip.** Mark parameters to tune with `tune()`.

   ```r
   spec <- rand_forest(mtry = tune(), min_n = tune(), trees = 500) |>
     set_engine("ranger", importance = "impurity") |>
     set_mode("classification")
   ```

4. **Workflow** bundles recipe and model:

   ```r
   wf <- workflow() |> add_recipe(rec) |> add_model(spec)
   ```

5. **Tune on resamples.**

   ```r
   metrics <- metric_set(roc_auc, pr_auc, accuracy)
   res <- tune_grid(wf, resamples = folds, grid = 20, metrics = metrics,
                    control = control_grid(save_pred = TRUE))
   show_best(res, metric = "roc_auc")
   best <- select_best(res, metric = "roc_auc")
   ```

   `tune_bayes()` can follow a small grid for larger spaces. For a parameter that depends on the data (like `mtry`), finalize its range with `extract_parameter_set_dials()` and `finalize()` if tune asks.

6. **Final fit and test.** `last_fit` trains on the full training set and evaluates once on the test set.

   ```r
   final_wf <- finalize_workflow(wf, best)
   final <- last_fit(final_wf, split, metrics = metrics)
   collect_metrics(final)
   collect_predictions(final) |> roc_curve(churned, .pred_yes) |> autoplot()
   ```

   For yardstick class metrics, the event level defaults to the first factor level; set `event_level = "second"` or reorder the factor if needed.

7. **Compare models** with `workflow_set()` and `workflow_map()` over the same folds.

8. **Save for use:** `fitted <- extract_workflow(final)`; `saveRDS(fitted, "model.rds")`; later `predict(readRDS("model.rds"), new_data)`. Check the `vetiver` package docs if the user needs deployment.

## Checks / Common mistakes

- Never preprocess (scale, impute, select features) on the full data before splitting.
- Touch the test set once, at the end.
- Set the event level correctly; reversed levels flip AUC meaning.
- Stratify splits for imbalanced outcomes.
- Report the resampling estimate with its standard error, not only the best fold.
- Set seeds for reproducibility and report package versions with `sessionInfo()`.

## Output

- An R script or Quarto/R Markdown file with split, recipe, spec, tuning and final fit.
- A metrics table (resampled and test), key plots (ROC, calibration or residuals), and chosen hyperparameters.
- Notes on limits: data size, leakage risks, fairness checks still needed.
