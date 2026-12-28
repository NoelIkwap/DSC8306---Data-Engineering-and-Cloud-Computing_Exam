# NARO Agricultural Data Platform (simulated cloud environment)

Working prototype for **Question One** of the UCU Data Engineering and Cloud Computing examination: a cloud-style data platform for the
National Agricultural Research Organisation (NARO), built on the supplied **NARO Agriculture Data Engineering Sample Dataset**
(Masaka, Mbarara, Mbale, Gulu, Wakiso). All data are synthetic.

It loads farmers, farms, geospatial attributes, weather, market prices and production into a **PostgreSQL star schema** (SQLite fallback),
validates and reconciles the data, simulates **offline field collection and synchronisation**, calculates nine indicators, and serves a
**Streamlit dashboard** and a role-protected **REST API**. The full technical report is `reports/NARO_Technical_Report.docx` (Trebuchet MS 12 pt, 1.5 spacing, justified, Harvard references). Export it to PDF from Word to keep the font.

**To see the dashboard, read section 3 below.**

## 1. Requirements
* Python 3.10 or newer
* Optional: PostgreSQL 14+ (or Docker). Without it the system uses SQLite automatically.

```bash
python -m venv .venv && source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## 2. Quick start (SQLite, no database install)
```bash
python -m nario profile      # Part 1: profile the raw dataset (tables saved in data/processed/profile_*.csv)
python -m nario all          # schema, load, evaluate against clean reference, indicators, dashboard (about 15 s)
streamlit run dashboard/app.py
```
Outputs: warehouse `data/warehouse/nario.db`; indicators and `dashboard.html` in `data/processed/`; cleaned files in `data/staging/`;
demo API keys in `data/secrets/demo_keys.json` (git-ignored).

## 3. Opening the dashboard

There are two versions.

| Version | What it is | How to open it |
|---|---|---|
| **Streamlit app** (full dashboard) | 7 pages, role, district and crop filters, price-alert slider | run a local server (below) |
| `data/processed/dashboard.html` (summary) | fixed snapshot with 3 tabs and a crop selector for price trends; no server needed | double-click the file |

**Streamlit app, step by step** (from the project folder, the one containing `requirements.txt`):

```bash
python -m venv .venv
.venv\Scripts\activate              # Windows. Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt     # needs internet the first time
python -m nario all                 # builds the database; must be run before the dashboard
streamlit run dashboard/app.py
```
Open **http://localhost:8501** if the browser does not open by itself. Keep the terminal open; press `Ctrl+C` to stop.
In the sidebar, choose *View as* (policy maker or district officer), districts, crops and the page.

**HTML snapshot.** It is rebuilt by `python -m nario all` or `python -m nario dashboard`. The chart library is inside the file, so it
needs no internet, API or server. It shows the data as they were when it was built.

**Troubleshooting**

| Problem | Cause and fix |
|---|---|
| HTML shows only the number cards, no charts | A file built by an older version loaded the chart library after the charts (`Plotly is not defined`). Rebuild with `python -m nario dashboard`. |
| HTML is blank inside an email, Drive or zip preview | Previews do not run JavaScript. Extract or download the file and open it in Chrome, Edge or Firefox. |
| `streamlit` is not recognised | Activate the virtual environment, or use `python -m streamlit run dashboard/app.py`. |
| "no such table" or an empty dashboard | Run `python -m nario all` first, in the same terminal and with the same `DATABASE_URL`. |
| Port 8501 is busy | `streamlit run dashboard/app.py --server.port 8502` |

## 4. PostgreSQL
```bash
docker compose up -d                                     # or install PostgreSQL and run:
#   CREATE USER nario WITH PASSWORD 'nario_pass'; CREATE DATABASE nario_agri OWNER nario;
export DATABASE_URL=postgresql+psycopg2://nario:nario_pass@localhost:5432/nario_agri     # Windows: set DATABASE_URL=...
python -m nario all
psql "$DATABASE_URL" -f database/security_postgres.sql   # optional: database roles and row-level security
streamlit run dashboard/app.py
```
`python -m nario all` **drops and recreates** the tables. To run `database/schema.sql` by hand: `psql "$DATABASE_URL" -f database/schema.sql`.

## 5. Project layout
```
data/raw/            the NARO dataset (csv_uploads, mobile_forms, weather_api, market_submissions, district_production, geospatial)
data/reference/      districts.csv, crops.csv, data dictionary          data/gold_standard/  the dataset's clean files (used only to evaluate the ETL)
data/staging/        cleaned files from the pipeline                    data/processed/      indicators, profile tables, dashboard.html
database/            schema.sql, views.sql, analytical_queries.sql, security_postgres.sql
ingestion/           csv_ingestion.py, api_ingestion.py, offline_sync.py
transformations/     etl_pipeline.py                                    analytics/  indicators.py        dashboard/  app.py (Streamlit)
diagrams/            architecture.png, data_flow.png, erd.png (+ .dot sources)
nario/               shared code: config, schema, db, quality, sync_service, ingest, field_client, api, analytics, profiling, evaluate, security, backup
tests/               63 pytest tests          scripts/  demo_offline_sync.py          reports/  report, figures, logs, test results, verify_results.py
```

## 6. Commands
| Command | Purpose |
|---|---|
| `python -m nario profile` | dataset profiling (inventory, types, keys, anomalies, coverage) |
| `python -m nario init [--fresh]` | create tables, views, reference data |
| `python -m nario run [--no-chaos]` | load all sources (idempotent; mobile prices replayed through simulated offline devices over a lossy network) |
| `python -m nario evaluate` | compare the warehouse with the clean reference files (detection precision/recall, fidelity) |
| `python -m nario indicators` / `dashboard` | write indicator CSVs / self-contained `dashboard.html` |
| `python -m nario serve` | REST API on http://localhost:5000 |
| `python -m nario backup` | verified backup (plus `pg_dump` on PostgreSQL) |
| `python -m transformations.etl_pipeline --fresh` | same as init + run + evaluate |
| `python -m ingestion.csv_ingestion` / `api_ingestion` / `offline_sync [--demo]` | run one ingestion workflow |
| `python -m analytics.indicators` | print the main indicators |
| `python reports/verify_results.py` | independent re-calculation of the report's figures from the raw files (191 checks) |

## 7. API
Keys are created by `python -m nario run` and stored in `data/secrets/demo_keys.json` (users such as `OFFICER-01` roaming field officer, `FO-D004` field officer for Gulu,
`DO-D004` district officer, `ANALYST-1`, `POLICY-1`, `ADMIN-1`).
```bash
python -m nario serve &
KEY=$(python -c "import json;print(json.load(open('data/secrets/demo_keys.json'))['POLICY-1'])")
curl -H "X-API-Key: $KEY" http://localhost:5000/api/v1/indicators/yield | head -c 300
```
Endpoints: `GET /health`, `POST /api/v1/sync`, `GET /api/v1/reference`, `GET /api/v1/prices/latest`, `GET /api/v1/indicators/{yield|yield_index|price_monthly|price_change|weather|production|farm_distribution|gross_value|price_alerts|rain_watch}`,
`GET /api/v1/farmers` (masked personal data, role and district scoped), `GET /dashboard`.

## 8. Tests (63)
```bash
pytest -q                                                    # SQLite, isolated temporary folder
createdb nario_test                                          # separate database: tests DROP and recreate tables!
TEST_DATABASE_URL=postgresql+psycopg2://nario:nario_pass@localhost:5432/nario_test pytest -q
```
Covers validation rules, ingestion, ETL accounting, detection of the 11 known data problems, equality with the clean reference, referential integrity,
idempotency, offline sync under lost requests and lost acknowledgements, role-based access and personal-data masking, indicators, backup/restore, and every dashboard page.

## 9. Configuration
Environment variables: `DATABASE_URL`, `NARIO_API_KEY_PEPPER`, `NARIO_PHONE_PEPPER` (change both in any real deployment), `NARIO_DATA_DIR`, `NARIO_SOURCE_DIR`, `NARIO_TODAY` (validation date, default 2026-12-16).
Plausibility limits (yield and price bands, age, temperature, rainfall) are in `nario/config.py`.

## 10. What is built and what is proposed
Built and tested: everything above. Proposed only: real cloud hosting, TLS and encryption at rest, single sign-on, a real Android app, live weather API calls, PostGIS and satellite data, load testing.
The dataset has **no satellite imagery**; geospatial data are farm points. See the report, sections 2, 5 and 9.5.
