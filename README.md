# HarvestShield UK

**UK Crop Yield & Supply Chain Disruption Forecasting, Multispectral Satellite Crop Stress AI, and Defra BTOM / FSA Border Biosecurity Compliance Copilot**

HarvestShield UK is an end-to-end agricultural intelligence and border biosecurity platform designed around UK Defra crop statistics, Met Office agro-meteorological anomalies, Sentinel-2 multispectral remote sensing, HMRC 8-digit CN/HS agri-food trade flows, and Defra Border Target Operating Model (BTOM) / FSA compliance rules.

## Architecture

1. **Live Connectors, Data Contracts & GDPR Ingestion (`src/ingestion/live_agri_connectors.py`, `src/ingestion/agri_trade_pipeline.py`)**
   - `fetch_live_uk_fsa_and_agri_weather()` queries the live Food Standards Agency (FSA) Food Alerts API (`https://data.food.gov.uk/food-alerts/id?_limit=50`) and Open-Meteo UK agro-meteorological precipitation/soil-moisture observations with `tenacity` retries and `LIVE_FSA_AGRI_DEGRADED` offline fallback.
   - Pandera `AgriTradeSchema` enforcing valid UK ITL1 agricultural regions, 8-digit CN/HS commodity codes, non-negative import tonnage, cloud cover `<= 80%`, and NDVI/NDWI spectral bounds `[-1.0, 1.0]`.
   - UK GDPR pseudonymisation of commercial importer EORI numbers and farm IDs via HMAC-SHA256 (`pseudonymise_identifier()`).
   - Clean rows persisted to DuckDB (`data/processed/harvestshield.duckdb`); violating or cloud-obscured records routed to Parquet dead-letter quarantine (`data/quarantine/agri_quarantine.parquet`).

2. **Agro-Meteorological & Causal Econometrics (`src/analytics/crop_weather_econometrics.py`)**
   - Computes regional Growing Degree Days (GDD, base 5°C) and Standardized Precipitation-Evapotranspiration Index (SPEI) waterlogging anomalies across UK farming regions (East Anglia, Lincolnshire, Yorkshire, West Midlands, South West, Scotland).
   - Two-Model (T-Learner) causal estimator quantifying supply-shock import surge uplift and wholesale food price elasticity.

3. **Yield Conformal Forecasting & Sentinel-2 Deep Learning (`src/models/yield_and_satellite.py`)**
   - Region-grouped LightGBM + `MAPIE` 90% conformal regressor predicting county crop yield deviation (`t+1m`, `t+3m`) and UK port clearance delay risk with `GroupKFold` by agricultural region and MLflow SQLite tracking (`sqlite:///mlruns/mlflow.db`).
   - PyTorch `SentinelCropStressNet` processing 6-band Sentinel-2 patches (`Blue`, `Green`, `Red`, `RedEdge`, `NIR`, `SWIR`) to classify waterlogged vs. healthy arable fields.

4. **Sliced Error Analysis (`src/evaluation/error_analysis.py`)**
   - Generates [`docs/ERROR_ANALYSIS_REPORT.md`](docs/ERROR_ANALYSIS_REPORT.md) auditing MAE/RMSE, 90% conformal coverage across `Arable Eastern Lowlands`, `Pastoral Western Uplands`, `Extreme Wet Winter Anomaly`, and `High-Risk SPS Import Corridor`, plus `SentinelCropStressNet` F1/IoU under partial cloud cover.

5. **Defra BTOM / FSA Border Biosecurity Copilot (`src/agents/biosecurity_copilot.py`)**
   - `load_btom_regulatory_corpus()` parses `.pdf` (`pypdf`), `.md`, and `.txt` statutory Defra BTOM, IPAFFS, UK Phytosanitary Manual, and FSA Food Law documents from `data/regulatory_docs/`.
   - Guardrailed LangGraph workflow with hybrid BM25 + TF-IDF retrieval, citation-verifier judge node, and deterministic 8-digit HS-code BTOM risk-tier lookup fallback.

6. **API, UI & End-to-End Runner (`src/app/main.py`, `src/app/dashboard.py`, `src/run_pipeline.py`)**
   - FastAPI endpoints: `/health`, `/forecast-harvest` (with automatic weather-only fallback when Sentinel-2 cloud cover exceeds 80%), and `/compliance-copilot`.
   - Streamlit dashboard for UK regional crop stress monitoring and border compliance queries.

## Quickstart

```bash
uv venv --python 3.12
source .venv/bin/activate
uv pip install -e ".[dev]" streamlit tabulate

# Run end-to-end pipeline with live FSA Food Alerts & Open-Meteo feeds (or --no-live for offline)
python -m src.run_pipeline --live

# Run tests and linter
pytest -v
ruff check src tests

# Start FastAPI service
uvicorn src.app.main:app --reload --port 8000

# Start Streamlit dashboard
streamlit run src/app/dashboard.py
```

See [`docs/SKILLS_MATRIX.md`](docs/SKILLS_MATRIX.md) for the 300-capability implementation mapping and [`docs/ERROR_ANALYSIS_REPORT.md`](docs/ERROR_ANALYSIS_REPORT.md) for the conformal & satellite slice audit.

## Docker Compose Stack

```bash
docker compose up --build
```

Services:
- `pgvector`: PostgreSQL 16 + pgvector on port `5432`
- `mlflow`: MLflow tracking server backed by SQLite on port `5000`
- `api`: FastAPI HarvestShield service on port `8000`


## Interactive decision replay

Explore [the dashboard](https://chrisha-tech.github.io/replay/?project=harvestshield-uk) or reproduce the [scenario benchmark and error analysis](replay/README.md). The bundled replay uses synthetic scenarios.

## Data source and retrieval

Read this section before quoting any metric in this README. Two different things are combined here:

- Live at run time: `src/ingestion/live_agri_connectors.py` queries the Food Standards Agency Food Alerts API (`https://data.food.gov.uk/food-alerts/id?_limit=50`) and the Open-Meteo forecast API (`https://api.open-meteo.com/v1/forecast`) for six UK farming regions, with bounded retries and an 8-second client timeout. Retrieval time is the moment you run the pipeline; record the run date yourself if you share outputs, because no retrieval timestamp is stored with the rows.
- Generated, not observed: the agri-trade rows built around those live values are simulated with a seeded generator (`seed=42`). Yield deviation, import tonnage, wholesale price, NDVI/NDWI, cloud cover and port delay are drawn from formulas plus noise, identifiers are fabricated, and about 3 percent of rows are deliberately corrupted to exercise quarantine. `src/run_pipeline.py` likewise generates a synthetic dataset, and the bundled decision replay uses synthetic scenarios. Metrics in `docs/ERROR_ANALYSIS_REPORT.md`, including the conformal coverage and the SentinelCropStressNet scores, are computed on this generated data and demonstrate the evaluation code; they are not measured performance on real Defra, HMRC or Sentinel-2 data.

## Error handling

- Live fetches retry up to three times with exponential backoff and validate the FSA payload shape. If the live fetch fails, the pipeline continues on fixed regional weather and alert baselines and labels the feed `LIVE_FSA_AGRI_DEGRADED`, so degraded output is visible in the data.
- Ingestion validates rows against a Pandera schema (region, 8-digit HS code, non-negative tonnage, cloud cover at most 80 percent, spectral indices within [-1, 1]), pseudonymises importer and farm identifiers with HMAC-SHA256, persists clean rows to DuckDB and routes violating rows to a Parquet dead-letter quarantine.
- At inference, cloud cover above 80 percent or missing spectral inputs switch the API to a weather-only fallback and say so in the response. The compliance copilot falls back to a deterministic HS-code risk-tier lookup when retrieved citations do not verify, and flags that fallback in its output.

## Error analysis and limitations

- `docs/ERROR_ANALYSIS_REPORT.md` slices conformal error by region type, wet-winter anomaly and import corridor. Coverage near 0.99 for a nominal 90 percent interval means the intervals are wider than needed on this generated data, not that they are well calibrated for real yields.
- A perfect F1 and IoU of 1.0 for the satellite classifier across every cloud regime is a sign the synthetic classes are trivially separable. Expect materially worse results on real Sentinel-2 patches with mixed pixels, shadows and label noise, none of which are represented here.
- Regulatory documents in `data/regulatory_docs/` are local summaries for retrieval testing; check current Defra BTOM and FSA guidance before acting on any compliance output. Coverage is not measured; CI runs ruff, the pipeline smoke check and the pytest suite in `tests/`.
