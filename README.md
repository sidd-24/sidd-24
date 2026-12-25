<div align="center">

  <h1>Hi, I'm Siddhant Chindhe 👋</h1>
  <h3>AI · Data · Machine Learning · M.Sc. International Information Systems @ FAU Erlangen-Nürnberg</h3>

  <p>
    <em>I build data and AI systems for real business problems, and I measure whether they work:<br>
    baselines, held-out tests, and an honest account of what didn't.</em>
  </p>

  <p>
    <img src="https://img.shields.io/badge/N%C3%BCrnberg%2C_Germany-1F2937?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Location: Nürnberg, Germany" />
    <img src="https://img.shields.io/badge/Open_to-Working_Student_·_Internship_·_Master's_Thesis-2563EB?style=for-the-badge" alt="Open to Working Student, Internship, Master's Thesis" />
  </p>

  <p>
    <a href="https://www.linkedin.com/in/siddhant-chindhe/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
    <a href="mailto:siddhant.chindhe.de@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  </p>

</div>

---

### 🛠️ Skills & Technologies

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,pytorch,sklearn,fastapi,docker,githubactions,git,linux,aws,azure" height="44" alt="Python, PyTorch, scikit-learn, FastAPI, Docker, GitHub Actions, Git, Linux, AWS, Azure" />
</p>

| Domain | Technologies |
| :--- | :--- |
| **🤖 AI & LLMs** | `LangGraph` · `LangChain` · `MCP` · `RAG` · `Hugging Face Transformers` · `LLM evaluation` · `Azure OpenAI` · `Groq` |
| **🏗️ Data Engineering** | `SQL` · `dbt` · `DuckDB` · `Apache Airflow` · `Parquet` · `ETL/ELT` · `Data quality tests` · `GitHub Actions` |
| **📈 Machine Learning** | `scikit-learn` · `LightGBM` · `XGBoost` · `PyTorch` · `MLflow` · `SHAP` · `Time series` · `NLP` · `GARCH / Value-at-Risk` |
| **📊 Analytics & BI** | `Power BI` · `DAX` · `Excel` · `pandas` · `A/B testing` · `Statistics` |
| **🗂️ Product & Project** | `PRDs` · `Business cases` · `Jira` · `Agile/Scrum` · `Stakeholder reporting` · `EU AI Act` · `GDPR` |
| **⚙️ Engineering** | `FastAPI` · `Pydantic` · `pytest` · `Docker` · `REST APIs` · `CI/CD` |

---

## ⭐ Main projects

### 🤖 AI & LLM Applications

| Project | What it does | Result |
| :--- | :--- | :--- |
| **[order-to-erp-agent](https://github.com/sidd-24/order-to-erp-agent)** | LLM agent that turns customer order e-mails and PDF purchase orders (German and English) into ERP orders. Clean orders are booked automatically; anything doubtful waits for a person. | **0** unsafe auto-approvals, 98.9 % correct decisions on 93 test documents |
| **[order-extraction-small-llm](https://github.com/sidd-24/order-extraction-small-llm)** | A small open language model (Qwen3 0.6B), fine-tuned with LoRA on a laptop, reads order e-mails instead of the 200 times larger cloud model of the order agent. | **79 of 88** orders completely right (4 before training, 86 for the large model) |
| **[agent-regression-ci](https://github.com/sidd-24/agent-regression-ci)** | Regression testing for LLM agents in CI: YAML scenarios run several times against a saved baseline, and a pull request comment lists what got worse. | 50 tests · CI |
| **[policy-compliance-rag](https://github.com/sidd-24/policy-compliance-rag)** | Q&A over company policies on information security, data protection, AI use and incident reporting. Every answer cites document, page and section; questions the policies don't cover are refused. | 25/25 answers correct and cited, 8/8 uncovered questions refused |
| **[it-service-desk-triage](https://github.com/sidd-24/it-service-desk-triage)** | ITIL ticket triage API: an LLM judges category, impact and urgency; fixed rules set priority, resolver group and SLA deadlines. English and German tickets. | **0 of 16** P1/P2 incidents under-called (keyword baseline: 12) |

### 🏗️ Data Engineering

| Project | What it does | Result |
| :--- | :--- | :--- |
| **[db-delay-tracker](https://github.com/sidd-24/db-delay-tracker)** | Deutsche Bahn punctuality pipeline for Nürnberg, Fürth, Erlangen and Bamberg: DuckDB extract from a national archive, dbt models with data tests, monthly scheduled refresh. | 1.6M train stops · 13 dbt data tests |
| **[energy-market-airflow-etl](https://github.com/sidd-24/energy-market-airflow-etl)** | Airflow pipeline for the German electricity market (SMARD): idempotent daily loads, data-quality checks, cheapest hours for energy-intensive production. | Load shifting would have cut a 2 MW job's October energy cost by **35 %** |

### 📈 Machine Learning

| Project | What it does | Result |
| :--- | :--- | :--- |
| **[credit-default-model](https://github.com/sidd-24/credit-default-model)** | Default risk for 30,000 credit card customers: baselines, tuned LightGBM, calibration, a threshold set by business cost, SHAP, MLflow and a model card. | AUC 0.784 · cost **17 %** below the analyst rule |
| **[german-news-classifier](https://github.com/sidd-24/german-news-classifier)** | Fine-tuned German BERT vs a TF-IDF baseline on 10,000 news articles, compared on accuracy, speed, size and error types. | **90.7 %** vs 87.1 % accuracy, at 620× the CPU cost |
| **[industry4-semiconductor-quality-monitoring](https://github.com/sidd-24/industry4-semiconductor-quality-monitoring)** | Early warning for failing wafers on real fab data (UCI SECOM): PCA monitoring, autoencoder and Isolation Forest, with sensor root-cause hints. | **~2×** more failures caught than random inspection |

### 📊 Data Analysis & BI

| Project | What it does | Result |
| :--- | :--- | :--- |
| **[german-trade-powerbi](https://github.com/sidd-24/german-trade-powerbi)** | Seven-page Power BI report on Germany's exports and imports for every month since 2000 (6 million rows from Eurostat): five crises compared on one scale, from the 2008 crash to the US tariffs. | Export growth since 2019 is a price effect: +18 % in euros, −2 % at 2019 prices |
| **[email-ab-test](https://github.com/sidd-24/email-ab-test)** | Analysis of a randomised e-mail experiment with 64,000 customers: significance tests, multiple-testing correction, power analysis and a decision memo. | **+$0.77** revenue per customer vs no e-mail |
| **[controlling-report](https://github.com/sidd-24/controlling-report)** | Monthly controlling report from SAP-style cost exports (synthetic demo data): reconciliation, data checks, budget vs actual vs prior year, red/amber/green status and written commentary in Excel. | Every file reconciled · 19 tests |

<details>
<summary><strong>More projects (14)</strong></summary>
<br>

**AI**

- **[it-ops-compliance-assistant](https://github.com/sidd-24/it-ops-compliance-assistant)**: IT operations assistant with role-restricted MCP tools (LangGraph)
- **[resume-screener-eu-ai-act](https://github.com/sidd-24/resume-screener-eu-ai-act)**: CV ranking that explains but never decides, built for the EU AI Act
- **[n8n-llm-automation](https://github.com/sidd-24/n8n-llm-automation)**: low-code workflow that sorts support requests

**Data and machine learning**

- **[job-skill-tracker](https://github.com/sidd-24/job-skill-tracker)**: daily pipeline of German job postings and the skills they ask for
- **[demand-forecast](https://github.com/sidd-24/demand-forecast)**: 28-day sales forecasts for 3,049 products
- **[dax-risk-monitor](https://github.com/sidd-24/dax-risk-monitor)**: weekly risk figures for 15 DAX stocks
- **[kg-etl-pipeline](https://github.com/sidd-24/kg-etl-pipeline)**: JSON, YAML and XML files into a knowledge graph
- **[FLM](https://github.com/sidd-24/FLM)**: university team project on federated learning

**Reporting, product and governance**

- **[retail-sales-powerbi](https://github.com/sidd-24/retail-sales-powerbi)**: Power BI report on 1 million retail transactions
- **[IT-governance-status-reporter](https://github.com/sidd-24/IT-governance-status-reporter)**: Jira tickets into management status reports
- **[order-automation-case-study](https://github.com/sidd-24/order-automation-case-study)**: product requirements and business case for the order agent
- **[ai-use-case-assessment-eu-ai-act](https://github.com/sidd-24/ai-use-case-assessment-eu-ai-act)**: ranks AI use cases and checks them against the EU AI Act

**Testing**

- **[qa-coverage-tool](https://github.com/sidd-24/qa-coverage-tool)**: Python and TypeScript test suites with a coverage tracker
- **[playwright-e2e-suite](https://github.com/sidd-24/playwright-e2e-suite)**: browser tests for a web app

</details>

---

### 💼 Experience & Education

**🎓 Education**

- **Friedrich-Alexander-Universität Erlangen-Nürnberg (FAU)** | *Nürnberg, Germany*
  - **M.Sc. in International Information Systems** *(Oct 2024 – Present)*
  - **Focus**: Machine Learning, Process Mining & Analytics, Federated Learning, Enterprise Knowledge Management.

**💼 Industry Experience**

- **Cognizant** | *Software Engineer (GenAI / Data)* | `Apr 2023 – Sep 2024` *(Pune, India)*
  - Developed an enterprise AI chatbot utilizing LangChain and Azure OpenAI, integrating retrieval-augmented workflows to cut employee internal inquiry response times by **40%**.
  - Architected and deployed scalable REST endpoints on Azure Cloud, implementing structured function calling and dynamic tool invocation to handle complex multi-step user requests.
  - Built end-to-end Python data and machine learning pipelines, handling data extraction, schema validation, and model evaluation under an Agile SDLC workflow.
  - Collaborated with product owners and cross-functional engineering teams to scope and validate generative AI Proof-of-Concepts (PoCs), translating business requirements into production-ready architectures.
- **Cognizant** | *Intern - Data Integration* | `Mar 2022 – Sep 2022` *(Pune, India)*
  - Assisted in building and testing automated ETL data pipelines using Python and MySQL, improving data ingestion reliability and reducing manual data entry errors.
  - Authored Python and Bash/Shell scripts to automate repetitive data cleaning, validation checks, and routine file transformation workflows across large datasets.
  - Monitored pipeline execution logs, debugged data integration failures alongside senior engineers, and documented pipeline schemas for operational handover.

---

<div align="center">
  <sub>Open to <strong>Working Student</strong>, <strong>Internship</strong> and <strong>Master's Thesis</strong> positions in AI Engineering, Data Engineering, Data Science, BI and Product / Project Management (Germany / EU / Remote).</sub>
  <br><br>
  <a href="https://www.linkedin.com/in/siddhant-chindhe/" title="LinkedIn"><img src="https://skillicons.dev/icons?i=linkedin" height="38" alt="LinkedIn" /></a>
  &nbsp;&nbsp;
  <a href="mailto:siddhant.chindhe.de@gmail.com" title="Email"><img src="https://skillicons.dev/icons?i=gmail" height="38" alt="Gmail" /></a>
  &nbsp;&nbsp;
  <a href="https://github.com/sidd-24" title="GitHub"><img src="https://skillicons.dev/icons?i=github" height="38" alt="GitHub" /></a>
</div>
