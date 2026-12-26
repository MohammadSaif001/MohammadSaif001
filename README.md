<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=180&section=header&text=Mohammad%20Saif&fontSize=48&fontAlignY=35" width="100%" alt="Mohammad Saif" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1000&center=true&vCenter=true&width=600&lines=Aspiring+Data+Engineer;Python+%7C+SQL+%7C+PySpark;Building+batch+ELT+pipelines;Open+to+internships" alt="Aspiring Data Engineer. Python, SQL, PySpark. Open to internships." />

**B.Tech CSE (Data Science & AI) · Class of 2027**

I build batch ELT pipelines with **Python, SQL and PySpark**: Medallion architecture, star-schema modeling and automated data-quality checks.

**Open to Data Engineering internships and entry-level roles.**

[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://my-portfolio-mohammadsaif001.vercel.app/) [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mohammadsaif0655/) [![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:Mohammadsaif005421@gmail.com)

</div>

---

## About Me

```sql
SELECT name, role, location, building, looking_for
FROM   developers
WHERE  name = 'Mohammad Saif';

-- name        : Mohammad Saif
-- role        : Aspiring Data Engineer
-- location    : Lucknow, India
-- building    : ELT Lakehouse (PySpark + Delta Lake + dbt)
-- looking_for : Data Engineering internship / entry-level role
```

## Featured Projects

### [ELT Lakehouse with PySpark, Delta Lake and dbt](https://github.com/MohammadSaif001/ELT-LAKEHOUSE)

A batch lakehouse on synthetic Olist-schema e-commerce data.

```mermaid
flowchart LR
    A[Data generators] --> B[(Bronze)] --> C[(Silver)] --> D[(Gold: dbt)] --> E[(PostgreSQL)]
```

- **Contract-driven Silver layer:** JSON schema contracts, Delta `MERGE`, and quarantine tables for bad rows
- **Gold star schema in dbt:** 6 dimensions and 4 facts with relationship, uniqueness and revenue-reconciliation tests
- **Safe reruns:** run, batch and execution IDs; completed stages are skipped unless replayed
- **Observability:** FastAPI monitoring dashboard and optional email reports
- **Next:** Kafka ingestion and Airflow orchestration

`Python` `PySpark` `Delta Lake` `dbt` `PostgreSQL` `FastAPI` `Pytest`

### [CRM–ERP ELT Data Warehouse](https://github.com/MohammadSaif001/crm-erp-elt-pipeline)

A Bronze / Silver / Gold warehouse in MySQL that combines six CRM and ERP source files.

- **YAML-driven** source-to-table mappings and ingestion tracking
- **Star-schema Gold layer** for customer, product and sales analytics
- **Data-quality checks** for nulls, duplicates, row counts and foreign keys
- **Five-page FastAPI dashboard** for pipeline health and lineage
- **Dockerized** with Docker Compose

`Python` `SQL` `MySQL` `FastAPI` `Docker` `Pytest`

### Other Projects

- **LinkedIn Job Scraper:** Python, Playwright, BeautifulSoup; pagination, deduplication, CSV/JSON export
- **Power Consumption Analysis:** Python, Pandas, NumPy, SQL

## Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white) ![Delta Lake](https://img.shields.io/badge/Delta_Lake-00ADD4?style=for-the-badge&logo=databricks&logoColor=white) ![dbt](https://img.shields.io/badge/dbt-FF694B?style=for-the-badge&logo=dbt&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white) ![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge)

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white) ![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge) ![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge)

## Achievements

- **1st Prize, Code Clash League**, CodeClub, Dept. of CSE, Integral University (team of 2)
- **Data Analytics and Visualization Job Simulation**, Forage (Accenture North America), 2024

## Currently Learning

Pipeline orchestration (Airflow) · Streaming (Kafka) · Cloud data systems

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" alt="" />
