## AI Engineer · ML Engineer

**Python · LLMs & RAG · PyTorch · scikit-learn · Airflow · dbt · SQL · Azure** &nbsp;|&nbsp; I build AI and ML systems on top of reliable data pipelines, and I evaluate them honestly.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/shaikfareed2002/)
![Open to work](https://img.shields.io/badge/Open%20to-Werkstudent%20roles%20in%20AI%2C%20ML%20%26%20Data%20(Germany)-2ea44f?style=flat-square)

---

### About

M.Sc. student in Project Management and Data Science with nearly three years of industry experience in data engineering and analytics. I work across the whole path from raw data to a decision someone can trust:

- **GenAI & LLM applications:** local LLMs (Ollama), RAG with hybrid retrieval (BM25 + embeddings), OCR and document AI, built with GDPR privacy by design
- **Machine learning & deep learning:** forecasting, cost-sensitive classification, and computer vision with PyTorch (ConvNeXt, Swin)
- **Data engineering:** orchestrated pipelines with Airflow and dbt, Bronze-Silver-Gold lakehouses, star schemas, incremental loads
- **Honest evaluation:** confidence intervals, significance tests, leakage-safe splits and automated data tests

---

### Experience

**Business & Data Analyst** (previously Data Associate) · Domain Elevators · Jun 2023 – Mar 2026

- Built cloud data infrastructure on Azure (Data Factory, Databricks, Data Lake) and PostgreSQL
- Automated ETL/ELT pipelines in Python, SQL and PySpark, cutting manual processing time by 40%
- Designed a Bronze-Silver-Gold lakehouse on Databricks and optimised Snowflake queries on dimensional models
- Built 15 Power BI dashboards and found 8–12% procurement cost savings across 30+ vendors

---

### At a glance

| Project | Focus | Result |
|---|---|---|
| [AI Travel Refund Assistant](https://github.com/shaikfareeddev-cmd/ai-travel-refund-assistant) | Local LLM, RAG, OCR, GDPR | Receipts to a fully explained expense claim, evaluated with CIs and significance tests |
| Pharma Operations Digital Twin | Lakehouse, digital twin, robotics | ISPE Hackathon, sponsored by Takeda |
| [AeroOps AI](https://github.com/shaikfareeddev-cmd/AeroOps-AI-public) | Data pipeline, forecasting, simulation | R² 0.90 forecasting; 38% fewer simulated delays |
| [Cloud-Type Classification](https://github.com/shaikfareeddev-cmd/ml-cloud-type-classification) | Computer vision | 0.962 macro-F1 held-out, 96.8% on the TU Berlin ML Hackathon leaderboard |
| [Germany Energy Pipeline](https://github.com/shaikfareeddev-cmd/germany-energy-pipeline) | Airflow, dbt, CI | Daily incremental loads with 29 dbt data tests |
| [SECOM Semiconductor Defect Prediction](https://github.com/shaikfareeddev-cmd/ml-semiconductor-defect-prediction) | Imbalanced, cost-sensitive ML | 20 of 21 defects caught, ~60% lower error cost |
| [OBETA SQL Data Warehouse](https://github.com/shaikfareeddev-cmd/SQL-Data-Warehouse-project-public) | Data warehousing, Power BI | 33.7M-row fact table, validated within 0.003% |

---

### Featured projects

#### [AI Travel Refund Assistant](https://github.com/shaikfareeddev-cmd/ai-travel-refund-assistant)

Research prototype that turns travel receipts (photos, scans, PDFs) into a complete, fully explained expense claim, running entirely on local hardware.

```mermaid
flowchart LR
    A[Receipts<br/>photos · scans · PDFs] --> B[OCR<br/>Tesseract]
    B --> C[Mask personal data<br/>GDPR]
    C --> D[Hybrid extraction<br/>local LLM + rules]
    D --> E[Rules engine<br/>cited calculation]
    E --> F[HR review<br/>human in the loop]
    G[(Guidelines)] --> H[RAG assistant<br/>BM25 + embeddings]
    H -.-> E
```

- Hybrid extraction: a local LLM and rule-based extraction are cross-checked and grounded in the source text, so every field has a confidence score and an evidence snippet
- RAG rules assistant with hybrid retrieval and rank fusion that answers only from the guidelines, enforces valid citations and abstains when a question is out of scope
- Research-grade evaluation with bootstrap confidence intervals, McNemar tests and calibration. On poor scans, 93% of claims were complete but only 10% correct, which motivated the hybrid verification
- Privacy by design (masking, pseudonymisation, retention purge), 36 pytest tests, GitHub Actions CI and Docker

**Stack:** Python · FastAPI · Ollama · Tesseract OCR · RAG · SQLite · Docker

#### Pharmaceutical Operations Digital Twin with Robotic Orchestration

ISPE Hackathon, sponsored by Takeda.

- Designed a central data lakehouse connecting SAP, LIMS, CMMS and industrial control systems
- Built an interactive digital twin that simulates material movement across warehouse, manufacturing and laboratory areas, with simulated data flows for monitoring and traceability
- Designed a vendor-independent robot fleet orchestration framework based on VDA 5050 for automated material transport

**Focus:** data lakehouse · VDA 5050 · SAP · LIMS · CMMS · simulation

#### [AeroOps AI: Airport Operations & Optimisation](https://github.com/shaikfareeddev-cmd/AeroOps-AI-public)

Accel AI Innovate Hackathon. Airport operations analytics and disruption recovery built on public EUROCONTROL (OPDI) and OpenStreetMap data.

```mermaid
flowchart LR
    A[1.03M flight records<br/>OPDI + OSM] --> B[(Bronze)]
    B --> C[(Silver)]
    C --> D[(Gold<br/>DuckDB · Parquet)]
    D --> E[Forecasting<br/>Random Forest]
    D --> F[Monte Carlo<br/>disruption scenarios]
    E --> G[FastAPI + WebSockets<br/>recovery engine]
    F --> G
    G --> H[Streamlit app<br/>+ Three.js 3D twin]
```

- Bronze-Silver-Gold ETL with Python, SQL, DuckDB and Parquet, from 1.03M raw records down to 12,735 airport movements
- Compared six forecasting models and baselines; Random Forest reached validation R² 0.90 and MAE 2.72
- Recovery algorithm with Monte Carlo simulation and greedy optimisation cut simulated delays by 38% across 30 scenarios
- 3D digital twin in Three.js with a FastAPI + WebSockets backend and a Streamlit app

**Stack:** Python · SQL · DuckDB · Parquet · scikit-learn · FastAPI · Streamlit · Three.js

#### [Cloud-Type Classification from Sky-Camera Images](https://github.com/shaikfareeddev-cmd/ml-cloud-type-classification)

TU Berlin ML Hackathon, built in one day as a team.

- Classified fisheye all-sky images into 7 cloud types with an ensemble of fine-tuned ConvNeXt-Tiny and Swin-Tiny plus logistic regression on frozen pretrained (DINOv2) features
- Prevented leakage between near-duplicate frames by clustering images into 457 groups and using grouped 5-fold cross-validation
- 0.962 macro-F1 on held-out data and 96.8% on the public leaderboard, with 8-view test-time augmentation and pseudo-labelling

**Stack:** Python · PyTorch · ConvNeXt · Swin Transformer · DINOv2 · scikit-learn

#### [Germany Energy Data Pipeline](https://github.com/shaikfareeddev-cmd/germany-energy-pipeline)

Daily batch pipeline joining German electricity data (SMARD) with weather data (Open-Meteo).

- Airflow 3 DAG that loads one day per run into PostgreSQL, with retries and backfills
- dbt models protected by 29 data tests, with incremental loads that rebuild only the hours whose source data changed
- Full stack in Docker Compose, GitHub Actions CI, and a Streamlit dashboard on the modelled data

**Stack:** Python · Apache Airflow · dbt · PostgreSQL · Docker Compose · GitHub Actions · Streamlit

---

### More projects

- [**Semiconductor Defect Prediction**](https://github.com/shaikfareeddev-cmd/ml-semiconductor-defect-prediction): cost-sensitive, leakage-safe ML on 590 sensor signals; catches 20 of 21 defects and cuts error cost by about 60%
- [**North Sea Emergency**](https://github.com/shaikfareeddev-cmd/north-sea-emergency-simulation-game): multiplayer team-leadership simulation game for Agile and leadership training (Node.js)
- [**OBETA SQL Data Warehouse**](https://github.com/shaikfareeddev-cmd/SQL-Data-Warehouse-project-public): MySQL star schema with a 33.7M-row fact table, validated within 0.003%, reported in Power BI

---

### Technical skills

| Area | Tools |
|---|---|
| GenAI & NLP | LLMs (Ollama), RAG, BM25 and embeddings, OCR (Tesseract), document AI, GDPR privacy by design |
| Machine learning | scikit-learn, XGBoost, regression, classification, forecasting, cross-validation, cost-sensitive learning, hypothesis testing, Monte Carlo simulation |
| Deep learning | PyTorch, transfer learning (ConvNeXt, Swin Transformer), test-time augmentation, model ensembling |
| Data engineering | Apache Airflow, dbt, ETL/ELT, Bronze-Silver-Gold, data warehousing, star schemas, incremental loads, data testing |
| Cloud | Azure (Data Factory, Databricks, Data Lake), Snowflake; AWS and GCP fundamentals |
| Programming & data | Python (pandas, NumPy), SQL, PySpark, PostgreSQL, MySQL, DuckDB, SQLite |
| Apps & DevOps | FastAPI, Streamlit, Docker, Docker Compose, GitHub Actions, pytest, Git |
| BI | Power BI (DAX), Tableau, Excel (Power Query) |

**Languages:** English (C1), German (A2, studying towards B1), Telugu (native), Hindi (B2)
