<!-- Banner -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Data%20Engineer&fontSize=50&fontColor=ffffff&fontAlignY=36&desc=SQL%20%C2%B7%20Python%20%C2%B7%20Power%20BI%20%C2%B7%20Azure&descAlignY=58&descSize=18&animation=fadeIn" alt="Data Engineer banner" />
</p>

<!-- Typing headline -->
<p align="center">
  <a href="https://github.com/shaikfareeddev-cmd">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=800&color=2EA4F2&center=true&vCenter=true&width=620&lines=Building+pipelines+from+raw+files+to+star+schemas;Validating+every+load+with+row+counts;Turning+33.7M+rows+into+clear+Power+BI+KPIs;Learning+dbt+%C2%B7+Airflow+%C2%B7+Azure+(DP-900)" alt="Typing headline" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Open%20to-Data%20Engineer%20roles%20in%20Germany-2ea44f?style=for-the-badge" alt="Open to Data Engineer roles in Germany" />
  <a href="https://www.linkedin.com/in/shaikfareed2002/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
</p>

---

### 👋 About me

- 🏗️ I build **end-to-end data pipelines**: raw files → staging → star schema → BI dashboards
- 📦 Comfortable with **big tables**: my latest warehouse handles a **33.7M-row fact table**
- ✅ I care about **data quality**: every load is checked with row-count reconciliation
- 📊 I make results easy to read in **Power BI**
- 🌱 Currently learning **dbt**, **Apache Airflow** and **Azure**

---

### ⭐ Featured projects

#### 🏭 [OBETA SQL Data Warehouse](https://github.com/shaikfareeddev-cmd/SQL-Data-Warehouse-project-public)

End-to-end warehouse on **34M real warehouse pick records** from an electrical wholesaler. Plain SQL, runs with one command.

```mermaid
flowchart LR
    A[Raw CSVs<br/>2.2 GB] --> B[(MySQL staging<br/>clean + enrich)]
    B --> C[(Star schema<br/>33.7M-row fact)]
    C --> D[(Monthly<br/>summary tables)]
    D --> E[Power BI<br/>3 pages · 9 KPIs]
```

<p>
  <img src="https://img.shields.io/badge/Fact%20table-33.7M%20rows-0f2027?style=flat-square" />
  <img src="https://img.shields.io/badge/Validated-within%200.003%25-2ea44f?style=flat-square" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square" />
  <img src="https://img.shields.io/badge/PowerShell-5391FE?style=flat-square" />
</p>

#### ✈️ [AeroOps AI](https://github.com/shaikfareeddev-cmd/AeroOps-AI-public)

Airport operations analytics and disruption simulator built on **public EUROCONTROL / OPDI flight data** (1M+ raw records): a medallion data pipeline, ML traffic forecasting, Monte Carlo risk analysis, recovery optimisation, a FastAPI backend and an interactive 3D airport view.

```mermaid
flowchart LR
    A[OPDI flight data<br/>+ OpenStreetMap] --> B[(Bronze)]
    B --> C[(Silver)]
    C --> D[(Gold<br/>DuckDB · Parquet)]
    D --> E[ML forecasting<br/>scikit-learn]
    D --> F[Monte Carlo<br/>disruption scenarios]
    E --> G[FastAPI + WebSockets<br/>recovery engine]
    F --> G
    G --> H[Streamlit dashboard<br/>+ Three.js 3D view]
```

<p>
  <img src="https://img.shields.io/badge/Raw%20records-1M%2B-0f2027?style=flat-square" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black" />
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" />
  <img src="https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Simulation-Monte%20Carlo-e36209?style=flat-square" />
</p>

---

### 🧰 Tech stack

| Category | Tools |
|---|---|
| **Databases & SQL** | <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" /> <img src="https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black" alt="DuckDB" /> |
| **Programming** | <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" /> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" /> <img src="https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge" alt="PowerShell" /> |
| **Data processing** | <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas" /> <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy" /> <img src="https://img.shields.io/badge/Apache%20Parquet-50ABF1?style=for-the-badge&logo=apacheparquet&logoColor=white" alt="Apache%20Parquet" /> |
| **Machine learning** | <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit--learn" /> <img src="https://img.shields.io/badge/Monte%20Carlo%20simulation-e36209?style=for-the-badge" alt="Monte Carlo" /> |
| **APIs & apps** | <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" /> <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit" /> <img src="https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white" alt="Three.js" /> <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" /> |
| **BI & visualization** | <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge" alt="Power BI" /> |
| **Tools** | <img src="https://skillicons.dev/icons?i=git,github,vscode" height="32" alt="Git, GitHub, VS Code" /> |

---|---|
| **Databases & SQL** | <img src="https://skillicons.dev/icons?i=mysql" alt="MySQL" /> |
| **Programming** | <img src="https://skillicons.dev/icons?i=py,powershell" alt="Python, PowerShell" /> |
| **BI & Visualization** | <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge" alt="Power BI" /> |
| **Tools** | <img src="https://skillicons.dev/icons?i=git,github,vscode" alt="Git, GitHub, VS Code" /> |

---

### 🌱 Currently learning & next up

| | |
|---|---|
| 📘 **Learning** | <img src="https://skillicons.dev/icons?i=azure" height="32" alt="Azure" /> <img src="https://img.shields.io/badge/dbt-FF694B?style=for-the-badge" alt="dbt" /> <img src="https://img.shields.io/badge/Apache%20Airflow-017CEE?style=for-the-badge" alt="Apache Airflow" /> |
| 🎓 **Certification in progress** | <img src="https://img.shields.io/badge/Microsoft-DP--900%20Azure%20Data%20Fundamentals-0078D4?style=for-the-badge" alt="DP-900 in progress" /> |
| 🚀 **Next project** | Rebuild the OBETA pipeline with **dbt models** and an **Airflow DAG**, then move it to **Azure** |

---

### 🛠️ How I work

> **Load it. Clean it. Model it. Prove it.**
> I don't call a pipeline done until the row counts reconcile and the dashboard tells a clear story.

---

### 📈 GitHub stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=shaikfareeddev-cmd&show_icons=true&theme=transparent&hide_border=true&include_all_commits=true&count_private=true" alt="GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=shaikfareeddev-cmd&layout=compact&theme=transparent&hide_border=true" alt="Top languages" />
</p>
<p align="center">
  <img src="https://streak-stats.demolab.com?user=shaikfareeddev-cmd&theme=transparent&hide_border=true" alt="GitHub streak" />
</p>

---

### 🤝 Connect

<p align="left">
  <a href="https://www.linkedin.com/in/shaikfareed2002/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://github.com/shaikfareeddev-cmd"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=100&section=footer" width="100%" alt="" />
