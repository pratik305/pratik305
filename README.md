# Hi, I'm Pratik 👋

## 💼 Data Engineer | Analytics Engineering

Data Engineer with 1.5+ years of hands-on experience at a retail and manufacturing company running 100+ stores. I own a production MySQL data warehouse, build ETL pipelines across multiple ERP systems, run a data lake, and maintain 15+ Metabase dashboards used by field operations and sales teams. Open to **Data Engineering** and **Analytics Engineering** roles.

## 🏢 Experience

**Data Engineer / Business Data Analyst** — Nuvo Aeon Diamond & Jewellery PVT. LLP, Mumbai
*Intern Feb 2025 – Aug 2025 · Full-time Aug 2025 – Present*

- Own the `forge` MySQL data warehouse (74+ tables) feeding 15+ Metabase dashboards for field operations and sales reporting
- Build ETL pipelines that integrate multiple ERP systems (including Oracle) into the central warehouse
- Lead **DataBank**, a production data lake (~600 GB, 12,000+ source files) on DuckDB and partitioned Parquet over object storage
- Engineered a PostgreSQL pipeline for the manufacturing division, integrated into Metabase
- Built store-wise stock health dashboards; fixed join fan-out and inconsistent store-name matching affecting ~28 stores
- Rebuilt a 17-card sales summary dashboard on a materialized Metabase Model; built attendance dashboards that parse nested JSON form data with `JSON_TABLE` / lateral joins
- Designed effective-dated assignment tracking so historical attribution survives staff reassignment
- Built an OCR pipeline (PaddleOCR + Streamlit) to digitize certification reports, and a read-only MCP server over an Oracle database
- Documented an undocumented manufacturing workflow as a process flowchart to support auditing and to brief internal software developers

## 🚀 Current Focus

- 🏗️ Snowflake data platform project (staging → marts, with dbt)
- 🤖 Exposing data platforms to AI agents through **MCP** (Model Context Protocol)
- 📐 Dimensional modeling, semantic layers, and medallion architecture
- 🔧 Data quality, testing, and CI/CD for pipelines

## 🛠️ Technical Stack

**Data Engineering**
- **Platforms:** Databricks, Snowflake, AWS, DigitalOcean
- **Processing:** PySpark, Delta Lake, DuckDB, Parquet, dbt
- **Orchestration:** Apache Airflow
- **Modeling:** Star schema, Kimball methodology, medallion architecture

**Languages & Databases**
- **Languages:** Python (FastAPI, Pydantic), SQL
- **Databases:** MySQL, PostgreSQL, Oracle, Snowflake
- **DevOps:** Docker, Terraform, GitHub Actions

**Analytics & Visualization**
- **BI Tools:** Metabase (MBQL, native SQL), Power BI (DAX, Power Query)
- **Notebooks:** Databricks, Jupyter

**AI / ML**
- scikit-learn, MLflow, LLM agents (Groq), RAG, PaddleOCR

## 💡 Featured Projects

### 🏆 End-to-End Sales Analytics Pipeline
[View Project](https://github.com/pratik305/Sales-Analysis-End-To-End)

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

Lakehouse for stock market data: historical and real-time ingestion via yfinance, Delta Lake tables with ACID transactions, time travel, and schema evolution, plus PySpark processing and time-series analysis.

**Tech:** Delta Lake, PySpark, yfinance, Databricks, Jupyter

---

### 🤖 Autonomous LLM Agent
Self-correcting agent that uses a reflection pattern to iteratively refine its output, served through FastAPI and generating Word documents.

**Tech:** FastAPI, Groq (Llama 3.3 70B), python-docx

## 📊 Additional Projects

<details>
<summary>Click to expand past projects</summary>

1. **[News Summarization using Transformers](https://github.com/pratik305/News_summarization)**: Hugging Face Pegasus on CNN/Daily Mail, Flask UI, ROUGE evaluation
2. **[Flight Price Prediction – AWS SageMaker](https://github.com/pratik305/sagemaker-flight-prices-prediction)**: ML pipeline on SageMaker with a Streamlit frontend
3. **[Global Terrorism Database – EDA](https://github.com/pratik305/LGMVIP-DataScience/blob/main/EDA_on_Terrorism.ipynb)**: exploratory analysis and visualization
4. **[Image Classification Android App](https://github.com/pratik305/imageclassification)**: on-device classification with pre-trained models

</details>

## 🏅 Achievements

- 🥉 **Kaggle:** Top 368 in the Rohlik Orders Forecasting Challenge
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
