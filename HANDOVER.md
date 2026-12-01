# Consid Lead Intelligence Platform — Technical Handover & Operations Guide

**Purpose:** This document is a complete handover guide for Consid's engineering and leadership teams. It details what has been built, what is currently live vs. sandboxed, how to migrate the codebase to a new company repository without losing automated workflows, and what credentials are needed from Consid to complete 100% production integration.

---

## 1. What Was Built (Architecture & Module Inventory)

The **Consid Lead Intelligence & Bench Optimization Platform** is an end-to-end market intelligence, demand forecasting, and consultant matching application tailored for **Region Öst & E4 Syd** (Linköping, Norrköping, Södertälje, Nyköping, Finspång, Motala).

### Repository Structure

| Path | Role & Responsibility |
| :--- | :--- |
| `app.py` | Main Streamlit application controller, navigation, session caching (`@st.cache_data`), and DB initialization. |
| `config.py` | Central configuration (geographic hubs, municipality codes, environment loading). |
| `database/models.py` | SQLAlchemy 2.0 ORM models: `Lead`, `Skill`, `lead_skills`, `MarketFeature`, `MarketForecast`, `MacroIndicator`, `Consultant`. |
| `database/connection.py` | Database engine setup supporting PostgreSQL (Supabase connection pool) and local SQLite (`leads.db`) fallback. |
| `views/market_overview.py` | **View 1:** Real-time market KPIs, top demanded skills, top hiring companies, and regional distribution. |
| `views/opportunity_pipeline.py` | **View 2:** Paginated Mini-CRM (`Nytt` → `Granskas` → `Pitch skickad` → `Intervju` → `Vunnet`), recruiter filtering, CSV export, and quick sales pitch generator. |
| `views/consultant_matching.py` | **View 3:** Bench matching UI syncing with Cinode consultants (or custom CV paste), proficiency star ratings (1–5), and deal economics calculator. |
| `views/forecast_trends.py` | **View 4:** 6-month Holt-Winters demand forecast (P10–P90), interactive Macro What-If simulator, 58-month historical trends (2022–2026), and upskilling matrix. |
| `views/weekly_digest_view.py` | **View 5:** Executive weekly briefing preview with Markdown/HTML export and Teams/Slack webhook dispatch. |
| `ingestion/pipeline.py` | Main ingestion runner orchestrating JobTech + Brainville fetching, deduplication (`Upsert` on `source, external_id`), and skill extraction. |
| `ingestion/jobtech_client.py` | Live REST integration with Arbetsförmedlingen JobTech Dev API (free public API). |
| `ingestion/brainville_client.py` | Dual-mode client for Brainville API v2 (uses live token if configured, otherwise mock data). |
| `ingestion/cinode_client.py` | Dual-mode OAuth2 client for Cinode ERP & Skills API (live sync if credentials exist, otherwise 6 realistic Consid sandbox profiles). |
| `ingestion/historical_ingestion.py` | Backfills 2022–2026 historical regional IT job postings for time-series training. |
| `ingestion/macro_ingestion.py` | Fetches/updates macroeconomic indicators (Riksbanken policy rate, Konjunkturinstitutet IT barometer, layoff notices). |
| `ingestion/normalizer.py` | Precompiled regex NLP taxonomy extracting 30+ IT skills in `<50 ms` and classifying recruitment agencies vs. direct clients. |
| `analytics/feature_pipeline.py` | Builds monthly time-series feature vectors (`lag_1m`, `lag_2m`, `lag_3m`, `lag_12m`, `rolling_mean_3m`, `rolling_mean_6m`) into `market_features`. |
| `analytics/forecast_engine.py` | Trains damped Holt-Winters Exponential Smoothing models per hub and writes 6-month predictions to `market_forecasts`. |
| `analytics/bench_matcher.py` | Weighted multi-criteria matching engine (skills, Cinode proficiency levels, location/commute, RK3/SUA security clearance). |
| `analytics/pitch_generator.py` | Generates tailored Swedish B2B consulting sales pitches using lead requirements and consultant CV summaries. |
| `analytics/weekly_digest.py` | Compiles weekly market intelligence summaries and dispatches them to Microsoft Teams / Slack webhooks. |
| `ui/styles.py` | Consid brand CSS, SVG logo, and theme-adaptive card helpers. |

---

## 2. Current Status: Live vs. Sandbox / Pending Credentials

| Component | Current Status | Notes |
| :--- | :--- | :--- |
| **JobTech Dev (Arbetsförmedlingen)** | **100% Live** | Public API; ingests active regional IT ads daily. |
| **Historical Data (2022–2026)** | **100% Live** | 58 months / 3,800+ postings stored for ML forecasting. |
| **ML Demand Forecasting** | **100% Live** | Holt-Winters model + P10–P90 confidence intervals working in production. |
| **Database (Supabase PostgreSQL)** | **100% Live** | Currently hosted on the developer's Supabase instance (needs transfer or new company DB). |
| **Streamlit Dashboard & Mini-CRM** | **100% Live** | All 5 views operational with server-side pagination and caching. |
| **Brainville API** | **Sandbox / Mock** | Runs in mock mode until `BRAINVILLE_API_KEY` is provided by Consid. |
| **Cinode ERP Integration** | **Sandbox / Demo** | Falls back to 6 realistic regional profiles until `CINODE_ACCESS_ID`, `CINODE_ACCESS_SECRET`, and `CINODE_COMPANY_ID` are provided. |
| **Teams / Slack Weekly Digest** | **Ready / Unconnected** | Code & workflow ready; activates automatically once `TEAMS_WEBHOOK_URL` (or `SLACK_WEBHOOK_URL`) is added. |

---

## 3. Moving to a New Repository & Restoring Workflows

All automated workflows are stored inside `.github/workflows/` in Git, so **they will not be lost** if you push/mirror this repository to a new GitHub organization repository. However, **secrets do not transfer** when cloning/moving a repo and must be re-added.

### Option A: Moving to a New GitHub Repository (Recommended)

1. **Mirror/Push the Codebase:**
   ```bash
   git clone https://github.com/mohakay73/lead-intelligence.git
   cd lead-intelligence
   git remote set-url origin https://github.com/<CONSID-ORG>/<NEW-REPO-NAME>.git
   git push -u origin main
   ```

2. **Enable GitHub Actions:**
   - Go to the new repository on GitHub → **Actions** tab → click **"I understand my workflows, go ahead and enable them"**.
   - Verify the 3 workflows appear:
     - `.github/workflows/ingest_cron.yml` (*Scheduled Lead Ingestion* — runs Sun 20:35 UTC & Mon–Fri 00:35 UTC)
     - `.github/workflows/forecast_retrain.yml` (*Bi-Weekly Market Model Retraining & Forecast* — runs 1st & 15th at 01:42 UTC)
     - `.github/workflows/weekly_digest.yml` (*Scheduled Executive Weekly Digest* — runs Mon 01:17 UTC)

3. **Add Repository Secrets:**
   Go to **Settings → Secrets and variables → Actions → New repository secret** and add:
   - `DATABASE_URL` *(Required)* — PostgreSQL connection string
   - `BRAINVILLE_API_KEY` *(Required for live broker leads)*
   - `JOBTECH_API_KEY` *(Optional)*
   - `TEAMS_WEBHOOK_URL` *(Required for automated Monday Teams reports)*
   - `SLACK_WEBHOOK_URL` *(Optional)*

### Option B: If Moving to Azure DevOps / GitLab / Internal Server (No GitHub Actions)

If Consid hosts the repo outside GitHub, `.github/workflows/*.yml` will not run automatically. Replicate the 3 scheduled jobs using **Azure Pipelines (`azure-pipelines.yml`)**, **GitLab CI**, or a **Linux cron / Windows Task Scheduler** running the exact same Python module commands:

| Schedule (Swedish Time) | Command to Execute |
| :--- | :--- |
| **Sun 21:35 & Mon–Fri 01:35** | `python -m ingestion.pipeline` |
| **1st & 15th of month at 02:42** | `python -m ingestion.macro_ingestion && python -m analytics.feature_pipeline && python -m analytics.forecast_engine` |
| **Every Monday at 02:17** | `python -m analytics.weekly_digest` |

*(Ensure all `.env` environment variables are loaded in the runner environment before executing.)*

---

## 4. Setting Up a Fresh Database & Hosting From Scratch

If you create a **brand-new PostgreSQL database** (e.g., a Consid-owned Supabase, Azure PostgreSQL, or AWS RDS instance):

1. **Configure `.env` (or cloud Secrets):**
   Copy `.env.example` to `.env` and fill in `DATABASE_URL` and any available API keys.
2. **Install Python 3.11+ & Dependencies:**
   ```bash
   python -m venv .venv
   pip install -r requirements.txt
   ```
3. **Initialize Schema & Backfill Historical Data (One-Time Setup):**
   Run these commands in order to populate a blank database with 58 months of market history, macro data, and initial forecasts:
   ```bash
   python -c "from database.connection import init_db; init_db()"
   python -m ingestion.historical_ingestion
   python -m ingestion.pipeline
   python -m ingestion.macro_ingestion
   python -m analytics.feature_pipeline
   python -m analytics.forecast_engine
   python -m ingestion.cinode_client
   ```
4. **Deploy the Dashboard (Streamlit Cloud or Docker/Azure):**
   - **Streamlit Cloud:** Connect the new GitHub repo, set main file path to `app.py`, Python version `3.11`, and paste all `.env` key-value pairs into **App Settings → Secrets** (TOML format, e.g. `DATABASE_URL = "postgresql://..."`).
   - **Local / Internal Server:** Run `streamlit run app.py --server.port 8501 --server.address 0.0.0.0`.

---

## 5. Checklist: What Consid Needs to Provide for 100% Completion

To transition the platform from pilot/sandbox to full enterprise production, Consid IT/Management should provide:

1. **Brainville API Key (`BRAINVILLE_API_KEY`):**
   - *Why:* Unlocks live consulting broker assignments and tenders instead of mock fallback data.
   - *Where to get:* Consid's Brainville account administrator / API settings.
2. **Cinode ERP API Credentials (`CINODE_ACCESS_ID`, `CINODE_ACCESS_SECRET`, `CINODE_COMPANY_ID`):**
   - *Why:* Replaces the 6 sandbox consultant profiles with Consid's real-time regional bench, skills (levels 1–5), and CV summaries.
   - *Where to get:* Consid's Cinode administrator (create a read-only OAuth2 API client).
3. **Microsoft Teams Incoming Webhook (`TEAMS_WEBHOOK_URL`):**
   - *Why:* Enables automated Monday morning executive market briefings directly in the regional sales Teams channel.
   - *Where to get:* Teams Channel → *Connectors / Workflows* → *Incoming Webhook*.
4. **Company-Owned Database (`DATABASE_URL`) & Hosting:**
   - *Why:* Ensures Consid owns all CRM pipeline notes (`assigned_to`, `candidate_name`, `notes`) and historical market data under internal GDPR/security policies.
   - *Action:* Provision a Consid Supabase / Azure PostgreSQL database and run the Step 4 initialization commands.
5. *(Optional Future Enhancement)* **Two-Way Cinode Write-Back:**
   - Currently Cinode sync is read-only (Cinode → Lead Intelligence). A future sprint can add a Cinode API call when a lead is marked `Vunnet` to update consultant allocation in Cinode.
