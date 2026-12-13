## Data & ML Engineer

**Python · SQL · Airflow · dbt · PostgreSQL · Docker · Power BI · PyTorch** &nbsp;|&nbsp; I build orchestrated, tested data pipelines and the ML models and dashboards that run on them.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/shaikfareed2002/)
![Open to work](https://img.shields.io/badge/Open%20to-Data%20%26%20ML%20Engineer%20roles%20in%20Germany-2ea44f?style=flat-square)

---

### About

I'm a data & ML engineer who likes the whole path from messy source data to a result someone can act on. Across five public projects I have:

- **Data warehousing:** loading 33.9M raw pick records into MySQL, modelling a star schema with a 33.7M-row fact table, and reporting KPIs in Power BI
- **Layered pipelines:** bronze, silver and gold layers with pandas, DuckDB and Parquet, served through a FastAPI backend
- **Orchestrated pipelines:** daily, idempotent Airflow loads into Postgres, incremental dbt models with data tests, Docker Compose and CI
- **Applied machine learning:** forecasting with scikit-learn, computer vision with PyTorch, and cost-sensitive models for imbalanced sensor data
- **Data quality and honest evaluation:** row-count reconciliation within 0.003%, leakage-safe pipelines and group-aware splits

Currently learning Microsoft Azure (DP-900 in progress).

---

### At a glance

| Project | Focus | Result |
|---|---|---|
| [German Energy & Weather Pipeline](https://github.com/shaikfareeddev-cmd/germany-energy-pipeline) | Orchestration (Airflow), dbt, CI | Daily incremental loads, 29 dbt tests; renewable share fell from 48% to 21%, prices peaked above 900 EUR/MWh |
| [OBETA SQL Data Warehouse](https://github.com/shaikfareeddev-cmd/SQL-Data-Warehouse-project-public) | Data warehousing, BI | 33.7M-row fact table, validated within 0.003% |
| [AeroOps AI](https://github.com/shaikfareeddev-cmd/AeroOps-AI-public) | Data pipeline, forecasting, simulation | 1M+ flight records through a bronze/silver/gold pipeline |
| [Cloud-Type Classification](https://github.com/shaikfareeddev-cmd/ml-cloud-type-classification) | Computer vision | 96.8% on the TU Berlin ML Hackathon leaderboard |
| [Semiconductor Defect Prediction](https://github.com/shaikfareeddev-cmd/ml-semiconductor-defect-prediction) | Imbalanced, cost-sensitive ML | 20 of 21 defects caught, ~60% lower error cost |

---

### Featured projects

#### [German Energy & Weather Pipeline](https://github.com/shaikfareeddev-cmd/germany-energy-pipeline)

Daily batch pipeline that joins Germany's hourly electricity data (SMARD, Bundesnetzagentur) with weather data (Open-Meteo), orchestrated by Airflow and modelled with dbt.

```mermaid
flowchart LR
    A[SMARD + Open-Meteo<br/>public APIs] --> B[Landing zone<br/>raw JSON]
    B --> C[(Postgres<br/>raw schema)]
    C --> D[dbt staging<br/>+ incremental marts]
    D --> E[Streamlit<br/>dashboard]
    F{{Airflow<br/>daily DAG}} -.-> B
    F -.-> C
    F -.-> D
```

- Airflow 3 DAG that processes one day per run, with retries and backfills
- Idempotent loads: re-running a day gives the same result, so retries are safe
- Incremental dbt fact table that rebuilds only the hours that changed, with 29 data tests
- Findings: the renewable share fell from 48% to 21%, and prices peaked above 900 EUR/MWh
- Runs with one `docker compose` command; GitHub Actions runs lint, tests and `dbt build` on every push

**Stack:** Python · Apache Airflow · dbt · PostgreSQL · Docker Compose · Streamlit · GitHub Actions

#### [OBETA SQL Data Warehouse](https://github.com/shaikfareeddev-cmd/SQL-Data-Warehouse-project-public)

End-to-end data warehouse on 34M real warehouse pick records from an electrical wholesaler, written in plain SQL and run with one command.

```mermaid
flowchart LR
    A[Raw CSVs<br/>33.9M pick rows] --> B[(MySQL staging<br/>clean + enrich)]
    B --> C[(Star schema<br/>33.7M-row fact)]
    C --> D[(Monthly<br/>summary tables)]
    D --> E[Power BI<br/>3 pages · 9 KPIs]
```

- MySQL staging layer with typed, cleaned and enriched data
- Star schema with surrogate and foreign keys; fact table of 33.7M rows
- Row counts validated against the reference within 0.003%
- Power BI report with 3 pages and 9 KPIs, built on pre-aggregated summary tables

**Stack:** MySQL · SQL · PowerShell · Power BI

#### [AeroOps AI](https://github.com/shaikfareeddev-cmd/AeroOps-AI-public)

Airport operations analytics and disruption simulator built on public EUROCONTROL / OPDI flight data (1M+ raw records).

```mermaid
flowchart LR
    A[OPDI flight data<br/>+ OpenStreetMap] --> B[(Bronze)]
    B --> C[(Silver)]
    C --> D[(Gold<br/>DuckDB · Parquet)]
    D --> E[ML forecasting<br/>scikit-learn]
    D --> F[Monte Carlo<br/>disruption scenarios]
    E --> G[FastAPI<br/>recovery engine]
    F --> G
    G --> H[Streamlit dashboard<br/>+ 3D airport view]
```

- Medallion pipeline (bronze, silver, gold) using pandas, DuckDB and Parquet
- Hourly traffic forecasting with scikit-learn (Random Forest, Gradient Boosting)
- Monte Carlo risk analysis of runway closures and a recovery scheduling engine
- FastAPI backend with WebSockets, Streamlit dashboard and a Three.js 3D view

**Stack:** Python · pandas · DuckDB · Parquet · scikit-learn · FastAPI · Streamlit · Three.js

#### [Cloud-Type Classification](https://github.com/shaikfareeddev-cmd/ml-cloud-type-classification)

Computer-vision model that classifies cloud types from all-sky camera images, built at the TU Berlin ML Hackathon.

```mermaid
flowchart LR
    A[All-sky<br/>images] --> B[Group-aware<br/>train/val split]
    B --> C[ConvNeXt + Swin<br/>PyTorch]
    C --> D[Test-time augmentation<br/>8 views]
    D --> E[Prediction<br/>96.8% leaderboard]
```

- Fine-tuned ConvNeXt and Swin Transformer models in PyTorch
- Group-aware split to prevent leakage between similar images
- Test-time augmentation over 8 views per image
- 0.962 on the held-out set and 96.8% on the hackathon leaderboard

**Stack:** Python · PyTorch · ConvNeXt · Swin Transformer

#### [Semiconductor Manufacturing Defect Prediction](https://github.com/shaikfareeddev-cmd/ml-semiconductor-defect-prediction)

Cost-sensitive, leakage-safe ML pipeline that predicts production defects from 590 sensor signals.

```mermaid
flowchart LR
    A[590 sensor<br/>signals] --> B[Leakage-safe<br/>preprocessing pipeline]
    B --> C[Imbalance handling<br/>imbalanced-learn]
    C --> D[Classifier<br/>scikit-learn]
    D --> E[Cost-based<br/>threshold tuning]
```

- Leakage-safe pipeline: all preprocessing is fitted on training data only
- Handles a heavily imbalanced target with imbalanced-learn
- Decision threshold tuned on error cost instead of accuracy
- Catches 20 of 21 defects on the hold-out test set and cuts error cost by about 60% compared with the default threshold

**Stack:** Python · scikit-learn · imbalanced-learn · pandas

---

### Technical skills

| Area | Tools |
|---|---|
| Data engineering | Apache Airflow, dbt, ETL/ELT, incremental and idempotent loads, staging layers, medallion architecture (bronze/silver/gold), dimensional modelling (star schema), data validation |
| Databases & SQL | PostgreSQL, MySQL, DuckDB, SQL |
| Programming | Python, SQL, JavaScript, PowerShell |
| Data processing | pandas, NumPy, Apache Parquet |
| Machine learning | scikit-learn, imbalanced-learn, PyTorch, computer vision (ConvNeXt, Swin), forecasting, Monte Carlo simulation |
| APIs & apps | FastAPI, Streamlit, Three.js |
| BI & reporting | Power BI |
| Tools | Docker, Docker Compose, GitHub Actions, Git, GitHub, VS Code |
| Learning | Microsoft Azure (DP-900) |

---

### Next up

Moving the energy pipeline's warehouse and landing zone to Azure, and rebuilding the OBETA warehouse with dbt.
