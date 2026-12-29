# gas-supply-capacity-pipeline
Data pipeline on Databricks that ingests European gas flow and capacity data from the ENTSOG Transparency Platform and prepares it for supply forecasting.

## Unity Catalog layout

| Object | Name | Purpose |
|---|---|---|
| Catalog | `practice_cat_stag` | Top-level container for all project data |
| Schema | `gas_bronze` | Raw data exactly as it arrived from the APIs |
| Volume | `gas_bronze.raw_files` | Raw JSON files from ENTSOG and Open-Meteo |
| Schema | `gas_silver` | Cleaned data: correct types, MWh units, UTC times, no duplicates |
| Schema | `gas_gold` | Business-ready tables for dashboards, analysts and the forecast model |

In the `dev` target, schema names get the prefix `dev_<user>_` (development mode).

## Setup

1. Install the Databricks CLI and log in: `databricks auth login --host <workspace-url> --profile gas`
2. Check the bundle: `databricks bundle validate`
3. Deploy to dev: `databricks bundle deploy`

## CI

Every pull request to `master` runs `databricks bundle validate` in GitHub Actions.