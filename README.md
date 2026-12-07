# Hi, I'm Pratik 👋

## 💼 Data Engineer | Analytics Engineering

Data Engineer with 2+ years of hands-on experience at a retail and manufacturing company running 100+ stores. I own a production MySQL data warehouse, build ETL pipelines across multiple ERP systems, run a data lake, and maintain 15+ Metabase dashboards used by field operations and sales teams. 🥈 2nd place in the Zindi Google Mumbai Data Challenge 2026. Open to **Data Engineering** and **Analytics Engineering** roles.

## 🏢 Experience

**Data Engineer / Business Data Analyst** — Nuvo Aeon Diamond & Jewellery LLP, Mumbai
*Business Data Analyst Intern Aug 2024 – Jan 2025 · Data Engineer Jan 2025 – Present*

- Own the `forge` MySQL data warehouse (74+ tables) feeding 15+ Metabase dashboards for field operations and sales reporting
- Build ETL pipelines that integrate multiple ERP systems (including Oracle) into the central warehouse
- Lead **DataBank**, a production data lake (~600 GB, 12,000+ source files) on DuckDB and partitioned Parquet over object storage
- Engineered a PostgreSQL pipeline for the manufacturing division, integrated into Metabase
- Matched production data against payroll records during a data audit, found a payroll calculation bug costing ~₹5 lakh/month, and implemented the fix
- Built store-wise stock health dashboards; fixed join fan-out and inconsistent store-name matching affecting ~28 stores
- Rebuilt a 17-card sales summary dashboard on a materialized Metabase Model; built attendance dashboards that parse nested JSON form data with `JSON_TABLE` / lateral joins
- Designed effective-dated assignment tracking so historical attribution survives staff reassignment
- Built an OCR pipeline (PaddleOCR + Streamlit) to digitize certification reports, and a read-only MCP server over an Oracle database
- Documented an undocumented manufacturing workflow as a process flowchart to support auditing and to brief internal software developers

## 🚀 Current Focus

- 🤖 Exposing data platforms to AI agents through **MCP** (Model Context Protocol)
- 📐 Dimensional modeling, semantic layers, and medallion architecture
- 🔧 Data quality, testing, and CI/CD for pipelines

## 🛠️ Technical Stack

**Data Engineering**
- **Platforms:** Databricks, Snowflake, AWS (S3, Lambda, Glue, Athena, EC2, IAM), DigitalOcean
- **Processing:** PySpark, Delta Lake, DuckDB, Parquet, dbt
- **Orchestration:** Apache Airflow
- **Modeling:** Star schema, Kimball methodology, medallion architecture

**Languages & Databases**
- **Languages:** Python (FastAPI, Pydantic), SQL
- **Databases:** MySQL, PostgreSQL, Oracle, Snowflake
- **DevOps & Observability:** Docker, Terraform, AWS SAM, GitHub Actions, Prometheus, Grafana

**Analytics & Visualization**
- **BI Tools:** Metabase (MBQL, native SQL), Power BI (DAX, Power Query)
- **Notebooks:** Databricks, Jupyter

**AI / ML**
- scikit-learn, MLflow, LLM agents (Groq), RAG, PaddleOCR

## 💡 Featured Projects

### 🥈 PM2.5 Forecasting — Zindi Google Mumbai Data Challenge (2nd place)
[View on GitHub](https://github.com/pratik305/google-mumbai-data-challenge)

Hourly PM2.5 forecasting for Mumbai air-quality stations. ExtraTrees model combined with a seasonal baseline and Diwali-aware profiles; finished 2nd on the private leaderboard (RMSE 30.48).

**Tech:** Python, scikit-learn, pandas, time-series forecasting

---

### 🗄️ LakeForge — Partitioned Parquet Data Lake
[View on GitHub](https://github.com/pratik305/lakeforge)

Synthetic 7-table data lake on partitioned Parquet with a DuckDB point-lookup index (~5x faster lookups), a FastAPI query layer, and Prometheus/Grafana monitoring. Runs locally with one `docker compose up`, and on EC2 against real S3 (662 MB, 306 objects) using a least-privilege IAM role. Vectorized data generation cut a 1.25M-row job from 71 s to 0.1 s.

**Tech:** Python, DuckDB, Parquet, FastAPI, Docker Compose, MinIO, AWS EC2/S3/IAM, Prometheus, Grafana

---

### ☁️ ParquetFlow — Serverless CSV → Parquet Pipeline on AWS
[View on GitHub](https://github.com/pratik305/ParquetFlow)

S3 upload triggers a Lambda that cleans the CSV and writes date-partitioned Parquet, catalogued by Glue and queried in Athena. On 400K NYC taxi trips the same query scans ~69x less data than the CSV. Built first with the AWS CLI, then as a SAM template.

**Tech:** AWS S3, Lambda, Glue, Athena, CloudWatch, SAM, Python

---

### 🏆 End-to-End Sales Analytics Pipeline
[View on GitHub](https://github.com/pratik305/Sales-Analysis-End-To-End)

Sales analytics solution with a Bronze → Silver → Gold medallion architecture, a star schema with separate fact tables for sales and refunds, a DAX semantic layer, and executive dashboards for revenue, profitability, and operational KPIs.

**Tech:** Databricks, Delta Lake, PySpark, Power BI, DAX

---

### 📊 SaaS Analytics with dbt + Databricks
[View on GitHub](https://github.com/pratik305/saas_dbt_analytics)

dbt project for SaaS metrics: staging, intermediate, and mart layers, dbt tests for data integrity, subscription lifecycle tracking, and MRR / ARR logic with incremental models.

**Tech:** dbt Core, PostgreSQL, Databricks, SQL, Jinja

---

### 📈 Stock Market Data Lakehouse
[View on GitHub](https://github.com/pratik305/stock_finance_lakehouse)

Daily OHLCV prices from the Alpha Vantage API land in append-only Bronze Delta tables; Silver deduplicates with a Delta `MERGE` on ticker + trade date so reruns are idempotent; Gold Spark SQL tables compute daily returns, 7/30-day moving averages, and 30-day rolling volatility.

**Tech:** Databricks, Delta Lake, PySpark, Spark SQL, Alpha Vantage API

## 📊 Additional Projects

<details>
<summary>Click to expand past projects</summary>

1. **[News Summarization using Transformers](https://github.com/pratik305/News_summarization)**: Hugging Face Pegasus on CNN/Daily Mail, Flask UI, ROUGE evaluation
2. **[Flight Price Prediction – AWS SageMaker](https://github.com/pratik305/sagemaker-flight-prices-prediction)**: ML pipeline on SageMaker with a Streamlit frontend
3. **[Global Terrorism Database – EDA](https://github.com/pratik305/LGMVIP-DataScience/blob/main/EDA_on_Terrorism.ipynb)**: exploratory analysis and visualization
4. **[Image Classification Android App](https://github.com/pratik305/imageclassification)**: on-device classification with pre-trained models
5. **Autonomous LLM Agent**: self-correcting agent using a reflection pattern, served through FastAPI (Groq, Llama 3.3 70B, python-docx)

</details>

## 🏅 Achievements

- 🥈 **Zindi Gold — 2nd place**, Google Mumbai Data Challenge 2026 (hourly PM2.5 forecasting)
- 📝 **Open source:** [Authored Codecademy documentation](https://www.codecademy.com/resources/docs/ai/neural-networks/adam-optimization) for the Adam optimization algorithm
- 📄 **Publication:** Co-authored "Image Classification Android Application," IJCRT, Oct 2022
- 🎓 **B.E. in Information Technology**, University of Mumbai (2023)
- ☁️ **Recent certifications:** Complete MLOps Bootcamp (Udemy, 2026), Generative AI with LLMs (DeepLearning.AI / AWS, 2024)

## 📫 Let's Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat&logo=linkedin)](https://www.linkedin.com/in/pratikjadhavlink/)
[![Kaggle](https://img.shields.io/badge/Kaggle-Profile-20BEFF?style=flat&logo=kaggle)](https://www.kaggle.com/pratik250)
[![Email](https://img.shields.io/badge/Email-Contact-red?style=flat&logo=gmail)](mailto:pratikjivanjadhav77@gmail.com)

---

*Open to opportunities in Data Engineering, Analytics Engineering, and Modern Data Stack roles*
