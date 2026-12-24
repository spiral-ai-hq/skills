---
name: cloud-cost-compare
description: Compares what one architecture would cost on AWS, Microsoft Azure and Google Cloud by mapping each component to the equivalent service and pricing it with each vendor's own pricing calculator or price API (AWS Price List Query API, Azure Retail Prices API, Google Cloud Billing Catalog API). Use when someone asks to estimate cloud costs, compare AWS vs Azure vs GCP pricing, build a cloud cost estimate, or check which provider is cheaper for a given setup.
---

# Cloud Cost Comparison Across AWS, Azure and Google Cloud

Produces a like-for-like cost estimate of one architecture on three clouds, with every number traced to the vendor's own calculator or price API.

## When to use / When not to use

- Use for: planning a new deployment, a migration business case, checking a quote, comparing regions.
- Not for: analyzing an existing bill (use the provider's cost management tools), or negotiated enterprise pricing the user has not shared.

## Before you start

Ask for:
- The architecture: each component with size and usage (instance vCPU and memory, hours per month, storage GB and class, requests, data transfer out, database engine and size, managed services).
- Region or regions, and whether data must stay in a country.
- Commitment options in scope: on-demand only, or also reserved instances, savings plans or committed use discounts, and for how long.
- Operating system and license needs (Windows, SQL Server, Red Hat), since license costs change totals.
- Support plan level, if it should be included.

Never quote prices from memory. Prices change often and differ by region; every number must come from a current vendor source, with the date it was read.

## Workflow

1. **Build a component table.** One row per component: function, size, monthly usage, region.
2. **Map equivalents.** For each row pick the closest service per cloud, for example:
   - VMs: Amazon EC2 / Azure Virtual Machines / Compute Engine.
   - Managed Postgres: Amazon RDS for PostgreSQL / Azure Database for PostgreSQL flexible server / Cloud SQL for PostgreSQL.
   - Object storage: Amazon S3 / Azure Blob Storage / Cloud Storage.
   - Kubernetes: Amazon EKS / Azure Kubernetes Service / Google Kubernetes Engine.
   Match on vCPU, memory, CPU family, storage performance and availability setup (single zone vs multi-zone). Note where no true equivalent exists.
3. **Price each row from the vendor source.**
   - AWS: AWS Pricing Calculator (calculator.aws), or the Price List Query API, for example `aws pricing get-products --service-code AmazonEC2 --region us-east-1 --filters Type=TERM_MATCH,Field=instanceType,Value=m7i.large Type=TERM_MATCH,Field=location,Value="US East (N. Virginia)"`. The pricing API is served from a few regions only; check the AWS Price List docs for which.
   - Azure: Azure Pricing Calculator, or the Azure Retail Prices API, which needs no login: `curl "https://prices.azure.com/api/retail/prices?\$filter=serviceName eq 'Virtual Machines' and armRegionName eq 'eastus'"` (URL-encode spaces). Results are paged; follow `NextPageLink`.
   - Google Cloud: Google Cloud Pricing Calculator, or the Cloud Billing Catalog API (`GET https://cloudbilling.googleapis.com/v1/services`, then `/v1/services/SERVICE_ID/skus`), which needs an API key or OAuth.
   Read each vendor's API docs before writing filters; field names differ and change.
4. **Include the costs people forget.** Data transfer out to the internet and between zones or regions, load balancers, NAT gateways, public IPv4 addresses, managed Kubernetes control plane fees, backup and snapshot storage, logging and monitoring ingestion, support plans.
5. **Compute monthly totals** per cloud for on-demand and, if in scope, each commitment option. Keep the unit price, quantity and source per line.
6. **Save the calculator links.** All three calculators can save or share an estimate; include those links so the user can check and adjust.
7. **Write the comparison.** Totals, the biggest cost drivers, and non-price differences that matter (service maturity, egress model, existing credits or agreements, team skills).

## Checks / Common mistakes

- Comparing different instance generations or CPU vendors as if they were equal.
- Mixing hourly and monthly units, or using 720 vs 730 hours a month inconsistently. State the hours used.
- Leaving out egress, which can dominate for media or API-heavy workloads.
- Forgetting that free tiers and promotional credits do not last.
- Pulling prices from a different region than the one asked for.
- Currency: APIs may return USD by default; state the currency.
- Showing numbers without the date they were read.

## Output

- A table per cloud: component, mapped service, size, quantity, unit price, monthly cost, source (calculator link or API query).
- Totals per cloud and per pricing option, with the date of the price data.
- Assumptions and gaps (no equivalent service, usage guesses).
- A short note that figures are estimates and the vendor's own quote or calculator governs.
