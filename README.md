# PasarBaru Data Pipeline (L4 Lab)

This project establishes a clean, unified, and trustworthy SQL dataset (`orders_clean`) for analyzing monthly and quarterly trends, specifically investigating cold-chain courier performance and rising refund rates.

## Project Structure

* **`README.md`** — Project overview and workflow context.

* **`data/`** — Raw data files (excluded from Git via `.gitignore`).

* **`sql/01_orders_clean.sql`** — Production-ready SQL pipeline scripts to ingest, deduplicate, and clean the data.

* **`notebooks/L4_Lab.ipynb`** — Exploratory analysis and visualization notebook for investigating trends and refund rates.

* **`docs/data_dictionary.md`** — Definitions and leakage analyses for every column in the output table.