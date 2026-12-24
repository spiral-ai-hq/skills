---
name: feature-store
description: Defines, stores and serves machine learning features with Feast. Covers feature_store.yaml, entities, data sources, feature views and feature services, feast apply, point-in-time correct training data with get_historical_features, materialization to the online store, and online lookups at inference time. Use when a user mentions Feast, a feature store, feature views, entity keys, training-serving skew, point-in-time joins, feature leakage, materialize, or serving features to a model with low latency.
---

# Feature Store (Feast)

Helps define features once in Feast and use the same definitions for training data and online serving.

## When to use

- Several models reuse the same features and teams compute them differently.
- Training data needs point-in-time correctness to avoid leakage.
- A model needs features at low latency in production.

## When not to use

- One model, batch scoring only, with features computed in the same SQL as scoring. A feature store adds overhead without much gain.
- Managed feature stores from cloud vendors: their APIs differ; read the vendor's docs.

## Before you start

- Feast version: `feast version`. Configuration keys and supported stores change between releases; check the Feast docs for the installed version.
- Offline store (files, BigQuery, Snowflake, Redshift, Spark and others), online store (SQLite for local, Redis, DynamoDB, Postgres and others) and registry location.
- The entities (for example `customer_id`) and where feature source tables live, each with an event timestamp column.
- Store credentials in environment variables or the platform's secret manager, not in `feature_store.yaml` committed to Git.

## Workflow

1. **Create a repo:** `feast init my_repo` then edit `feature_store.yaml`:

   ```yaml
   project: shop
   registry: data/registry.db
   provider: local
   online_store:
     type: sqlite
     path: data/online_store.db
   offline_store:
     type: file
   entity_key_serialization_version: 2
   ```

   Swap stores for production values from the docs.

2. **Define entities, sources and feature views** in Python:

   ```python
   from datetime import timedelta
   from feast import Entity, FeatureView, Field, FileSource, FeatureService
   from feast.types import Float32, Int64

   customer = Entity(name="customer", join_keys=["customer_id"])

   orders_src = FileSource(
       path="data/customer_order_stats.parquet",
       timestamp_field="event_timestamp",
       created_timestamp_column="created",
   )

   customer_orders = FeatureView(
       name="customer_orders",
       entities=[customer],
       ttl=timedelta(days=30),
       schema=[
           Field(name="orders_30d", dtype=Int64),
           Field(name="avg_order_value_30d", dtype=Float32),
       ],
       source=orders_src,
       online=True,
   )

   churn_v1 = FeatureService(name="churn_v1", features=[customer_orders])
   ```

3. **Register:** `feast apply`. Run `feast plan` first in newer versions to preview changes.

4. **Training data with point-in-time joins.** Give an entity dataframe with the entity key and an `event_timestamp` per label row. Feast returns, for each row, the latest feature values at or before that time and within the TTL.

   ```python
   from feast import FeatureStore
   store = FeatureStore(repo_path=".")
   training_df = store.get_historical_features(
       entity_df=labels_df,   # customer_id, event_timestamp, label
       features=store.get_feature_service("churn_v1"),
   ).to_df()
   ```

5. **Materialize to the online store** on a schedule:

   ```bash
   feast materialize-incremental $(date -u +"%Y-%m-%dT%H:%M:%S")
   ```

   Or `feast materialize <start> <end>` for a backfill window. Run it from an orchestrator after source tables update.

6. **Serve online:**

   ```python
   feats = store.get_online_features(
       features=store.get_feature_service("churn_v1"),
       entity_rows=[{"customer_id": 1001}],
   ).to_dict()
   ```

   `feast serve` starts a feature server if the model calls over HTTP; check the docs for its endpoints.

7. **Version by feature service.** Pin each model to a feature service name; add a new service for changed features rather than editing one a live model uses.

## Checks / Common mistakes

- Source tables need a correct event timestamp: when the value became true, not when it was loaded. Wrong timestamps leak future data.
- TTL too short gives nulls in training and online; too long serves stale values.
- Online values exist only after materialization; check the last materialized time before debugging the model.
- Compare a sample of online values with offline values for the same entity and time to catch training-serving skew.
- Do not store raw personal data as features unless needed; prefer aggregates.

## Output

- `feature_store.yaml` and feature definition files.
- A training dataset sample (schema and row count, not personal values) built with `get_historical_features`.
- The materialization command and schedule, and an online lookup example that returns values.
