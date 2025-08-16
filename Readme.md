# Vertex NYC Taxi Fare Prediction — demo

This repository is a **tiny end-to-end demo** that shows how to run a simple ML workflow inside **Vertex AI Workbench** using **GCS** and **BigQuery** on Google Cloud Platform (GCP).

> **Goal:** Train a quick model to predict `fare_amount` from NYC taxi trip data, save artifacts to Cloud Storage, and demonstrate how to push code to GitHub from your Workbench instance.

---

## Project layout

```
vertex-nyc-taxi/
├─ notebooks/
│  └─ 01_train_nyc_taxi.ipynb      # main Jupyter notebook (training + eval + upload)
├─ scripts/
│  └─ export_bigquery_sql.sql      # BigQuery CREATE/EXPORT queries
├─ artifacts/                      # saved models / metrics (ignored in Git)
├─ README.md                       # this file
└─ .gitignore
```

---

## Prerequisites

1. A Google Cloud Project with billing enabled.
2. A Vertex AI Workbench instance (JupyterLab) running inside the project.
3. A GCS bucket (same location as your BigQuery dataset) to store raw data, exports, and model artifacts.
4. BigQuery dataset to load/clean data.
5. Basic git/GitHub account to push the repo.

---

## Important environment variables

Edit these in your terminal (or in the notebook) to match your setup:

```bash
PROJECT_ID="<your-gcp-project-id>"        # e.g. sincere-charmer-468314-i0
REGION="us-east1"
BQ_LOCATION="US"                          # BigQuery dataset location (US or regional)
BUCKET_NAME="alok-vertex-demo-bucket"     # must be globally unique
BUCKET_URI="gs://${BUCKET_NAME}"
BQ_DATASET="nyc_taxi"
```

---

## Quick reproduction (high level)

1. Download `yellow_tripdata_2019-06.parquet` to the Workbench VM and upload to `gs://$BUCKET_NAME/raw/`.
2. Create a BigQuery dataset `\$BQ_DATASET` and load the parquet file into a staging table.
3. Run the provided SQL to create a cleaned training table and export it to GCS (Parquet).
4. In the Jupyter notebook (`notebooks/01_train_nyc_taxi.ipynb`) read the exported Parquet(s) from GCS, train a scikit-learn/XGBoost model, evaluate it, and upload artifacts to `gs://$BUCKET_NAME/model/`.
5. (Optional) Register and deploy the model to Vertex AI.

---

## What to include in Git (recommended .gitignore)

```
artifacts/
*.pyc
__pycache__/
*.ipynb_checkpoints/
.env
.DS_Store
```

---

## Notes & tips

* Keep the bucket and BigQuery dataset in the **same location** (e.g., `US` multi-region) to avoid cross-region load/export issues.
* For pushing to GitHub: prefer `gh` CLI or HTTPS + personal access token (PAT). Avoid putting tokens directly in command history.

---

## License & contact

This demo is provided as-is for learning purposes. If you need help, comment or open an issue in the GitHub repo after you push it.
