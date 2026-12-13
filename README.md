## Data Engineer

**SQL · Python · Power BI · Azure** &nbsp;|&nbsp; Building reliable pipelines from raw files to star schemas and dashboards

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/shaikfareed2002/)
![Open to work](https://img.shields.io/badge/Open%20to-Data%20Engineer%20roles%20in%20Germany-2ea44f?style=flat-square)

---

### About

- Build end-to-end data pipelines: ingestion, staging, dimensional modelling and reporting
- Work comfortably with large datasets, most recently a 33.7M-row fact table
- Treat data quality as part of the job: every load is reconciled with row-count checks
- Present results clearly in Power BI
- Currently learning dbt, Apache Airflow and Azure (DP-900 in progress)

---

### Featured projects

#### [OBETA SQL Data Warehouse](https://github.com/shaikfareeddev-cmd/SQL-Data-Warehouse-project-public)

End-to-end data warehouse on 34M real warehouse pick records from an electrical wholesaler, written in plain SQL and run with one command.

```mermaid
flowchart LR
    A[Raw CSVs<br/>2.2 GB] --> B[(MySQL staging<br/>clean + enrich)]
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
| Databases & SQL | MySQL, DuckDB, dimensional modelling (star schema) |
| Programming | Python, SQL, JavaScript, PowerShell |
| Data processing | pandas, NumPy, Apache Parquet |
| Machine learning | scikit-learn, imbalanced-learn, PyTorch, computer vision (ConvNeXt, Swin), Monte Carlo simulation |
| APIs & apps | FastAPI, Streamlit, Three.js |
| BI & reporting | Power BI |
| Tools | Git, GitHub, VS Code |
| Learning | dbt, Apache Airflow, Microsoft Azure (DP-900) |

---

### Next up

Rebuilding the OBETA pipeline with dbt models and an Airflow DAG, then moving it to Azure.
