# databricks-dlt-pipeline

Databricks Delta Live Tables (DLT) bronze-silver-gold lakehouse notebooks, SQL models, and cloud-platform engineering references.

## Repository Structure

- `Notebooks/` — End-to-end feature engineering and ranking notebooks (`01_ingest_and_features.ipynb`, `02_train_ranker_meta_regime.ipynb`, `03_live_rank_and_paper_signals.ipynb`), `enrich_fact_table.py`, and `query_optimization.txt`.
- `Pipeline01/` — SQL table definitions (`SQL/Tables/sales.sql`), operational scripts (`Docs/restart-pm2.sh`), and documentation.
- `databricks-ai/` — Reference material on Databricks AI column descriptions.
- `terraform/cross-account/` — Notes covering AWS cross-account connectivity and VPC Lattice patterns.
- `Kubernates/` — Sample Kubernetes pod certificate attachment manifest (`my-app-deployment.yaml`) and notes.
- `mcp-atlasian/` — Atlassian MCP application prototype (`atlassian_mcp_app.py`) and dependency notes.

## Usage

1. Import the notebooks under `Notebooks/` into your Databricks workspace or run them with a PySpark/Delta-enabled cluster.
2. Review `Pipeline01/SQL/Tables/sales.sql` for sample lakehouse table schema setup.
3. Configure environment variables locally (never commit `.env` or credential files).

## License

Licensed under the [MIT License](LICENSE).
