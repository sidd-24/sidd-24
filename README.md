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

### 🤖 AI Engineering & LLM Applications

| Project | What it does | Result |
| :--- | :--- | :--- |
| **[order-to-erp-agent](https://github.com/sidd-24/order-to-erp-agent)** | LLM agent that turns customer order e-mails and PDF purchase orders (German and English) into ERP orders. Clean orders are booked automatically; anything doubtful waits for a person. | **0** unsafe auto-approvals, 98.9 % correct decisions on 93 test documents |
| **[agent-regression-ci](https://github.com/sidd-24/agent-regression-ci)** | Regression testing for LLM agents in CI: YAML scenarios run several times against a saved baseline, and a pull request comment lists what got worse. | 42 tests · CI |
| **[it-service-desk-triage](https://github.com/sidd-24/it-service-desk-triage)** | ITIL ticket triage API: an LLM judges category, impact and urgency; fixed rules set priority, resolver group and SLA deadlines. English and German tickets. | **0 of 16** P1/P2 incidents under-called (keyword baseline: 12) |
| **[policy-compliance-rag](https://github.com/sidd-24/policy-compliance-rag)** | Q&A over company policies, GDPR, the AI Act and NIS2. Every answer cites document, page and section; questions the policies don't cover are refused. | 25/25 answers correct and cited, 8/8 uncovered questions refused |
| **[resume-screener-eu-ai-act](https://github.com/sidd-24/resume-screener-eu-ai-act)** | Ranks CVs against a job description but never decides: anonymisation before the LLM call, evidence-checked claims, audit log, built for the EU AI Act's high-risk rules. | 53 tests · CI |
| **[it-ops-compliance-assistant](https://github.com/sidd-24/it-ops-compliance-assistant)** | LangGraph agent for IT operations and ISO 27001, using role-restricted MCP tools, with audit logging and human-approved ticket drafts. | 43 tests · CI |
| **[llm-agent](https://github.com/sidd-24/llm-agent)** | Tool-calling agent (LangChain + Groq) that chooses between web search, Wikipedia and a calculator to answer questions. | Handles failing tools gracefully |
| **[n8n-llm-automation](https://github.com/sidd-24/n8n-llm-automation)** | Low-code workflow: support requests arrive by webhook, an LLM classifies and summarises them, urgent ones are routed to an external API. | No-code / low-code automation |

### 🏗️ Data Engineering

| Project | What it does | Result |
| :--- | :--- | :--- |
| **[db-delay-tracker](https://github.com/sidd-24/db-delay-tracker)** | Deutsche Bahn punctuality pipeline for Nürnberg, Fürth, Erlangen and Bamberg: DuckDB extract from a national archive, dbt models with data tests, monthly scheduled refresh. | 1.6M train stops · 13 dbt data tests |
| **[job-skill-tracker](https://github.com/sidd-24/job-skill-tracker)** | Daily pipeline that collects German job postings and extracts skills, seniority and language requirements, with an auto-updated report. | Runs daily · 48 tests |
| **[energy-market-airflow-etl](https://github.com/sidd-24/energy-market-airflow-etl)** | Airflow pipeline for the German electricity market (SMARD): idempotent daily loads, data-quality checks, cheapest hours for energy-intensive production. | Load shifting would have cut a 2 MW job's October energy cost by **35 %** |
| **[kg-etl-pipeline](https://github.com/sidd-24/kg-etl-pipeline)** | ETL from JSON, YAML and XML into an RDF knowledge graph, with Pydantic validation and a FastAPI interface. | 22 tests · CI |

### 📈 Machine Learning & Data Science

| Project | What it does | Result |
| :--- | :--- | :--- |
| **[credit-default-model](https://github.com/sidd-24/credit-default-model)** | Default risk for 30,000 credit card customers: baselines, tuned LightGBM, calibration, a threshold set by business cost, SHAP, MLflow and a model card. | AUC 0.784 · cost **17 %** below the analyst rule |
| **[demand-forecast](https://github.com/sidd-24/demand-forecast)** | 28-day sales forecasts for 3,049 Walmart products (M5), backtested on three earlier windows against simple baselines. | Store-level error **6.8 %** vs 15.1 % for a 28-day average |
| **[german-news-classifier](https://github.com/sidd-24/german-news-classifier)** | Fine-tuned German BERT vs a TF-IDF baseline on 10,000 news articles, compared on accuracy, speed, size and error types. | **90.7 %** vs 87.1 % accuracy, at 620× the CPU cost |
| **[dax-risk-monitor](https://github.com/sidd-24/dax-risk-monitor)** | Weekly 99 % Value-at-Risk for 15 DAX stocks: historical simulation, EWMA, GARCH and filtered historical simulation, backtested over 20 years with Kupiec, Christoffersen and Basel traffic-light tests. Refreshes every week. | Only filtered HS passes the Kupiec test · refreshes weekly |
| **[industry4-semiconductor-quality-monitoring](https://github.com/sidd-24/industry4-semiconductor-quality-monitoring)** | Early warning for failing wafers on real fab data (UCI SECOM): PCA monitoring, autoencoder and Isolation Forest, with sensor root-cause hints. | **~2×** more failures caught than random inspection |
| **[f1-race-predictor](https://github.com/sidd-24/f1-race-predictor)** | Predicts Formula 1 finishing positions from qualifying, championship standings, recent form and track history (FastF1 data), with Random Forest and XGBoost. | About as good as "finish = grid" (Spearman 0.66 vs 0.64; the grid wins on MAE) |
| **[FLM](https://github.com/sidd-24/FLM)** | University team project: federated learning (Flower, PyTorch) on non-IID data across 6 clients, full vs partial client participation, compared with centralised training. | Team project · partial participation is unstable on non-IID data |

### 📊 Data Analytics & BI

| Project | What it does | Result |
| :--- | :--- | :--- |
| **[retail-sales-powerbi](https://github.com/sidd-24/retail-sales-powerbi)** | Four-page Power BI report on 1 million real retail transactions: cleaned star schema, 20 DAX measures checked against Python, cohort retention. | Revenue +2.5 % driven by order size, not order count |
| **[german-trade-powerbi](https://github.com/sidd-24/german-trade-powerbi)** | Seven-page Power BI report on Germany's exports and imports for every month since 2000 (6 million rows from Eurostat): five crises compared on one scale, from the 2008 crash to the US tariffs. | Export growth since 2019 is a price effect: +18 % in euros, −2 % at 2019 prices |
| **[controlling-report](https://github.com/sidd-24/controlling-report)** | Monthly controlling report from SAP cost exports: reconciliation, data checks, budget vs actual vs prior year, red/amber/green status and written commentary in Excel. | Every file reconciled · 19 tests |
| **[IT-asset-compliance-tracker](https://github.com/sidd-24/IT-asset-compliance-tracker)** | Excel IT asset register with Python automation: ISO 27001 evidence packs, end-of-life checks and licence reconciliation. | Audit-ready Excel evidence pack |
| **[email-ab-test](https://github.com/sidd-24/email-ab-test)** | Analysis of a randomised e-mail experiment with 64,000 customers: significance tests, multiple-testing correction, power analysis and a decision memo. | **+$0.77** revenue per customer vs no e-mail |

### 🗂️ Product & Project Management

| Project | What it does | Result |
| :--- | :--- | :--- |
| **[order-automation-case-study](https://github.com/sidd-24/order-automation-case-study)** | PRD for an order-entry AI agent: users, success metrics, phased rollout, risks (GDPR, works council) and an Excel business case. | **€89k** a year, 8-month payback |
| **[sample-tracker](https://github.com/sidd-24/sample-tracker)** | Excel tracker for product development samples with a dashboard and data checks, plus an auto-generated weekly PowerPoint status deck. | Weekly deck in one command |
| **[IT-governance-status-reporter](https://github.com/sidd-24/IT-governance-status-reporter)** | Turns Jira tickets into PMO reports: KPI trends, RAG status and a one-page steering committee PDF. | Validated on a live Jira Cloud sandbox |
| **[ai-use-case-assessment-eu-ai-act](https://github.com/sidd-24/ai-use-case-assessment-eu-ai-act)** | Prioritises AI use cases by value and feasibility, then checks each against EU AI Act risk tiers and GDPR. | Portfolio matrix and steering one-pager |

### 🧪 Software Testing & QA

| Project | What it does | Result |
| :--- | :--- | :--- |
| **[qa-coverage-tool](https://github.com/sidd-24/qa-coverage-tool)** | Python and TypeScript regression suites for an auth module (100 % line coverage), an LLM CLI that drafts tests for review, and a coverage-gap tracker. | pytest + Jest in CI |
| **[playwright-e2e-suite](https://github.com/sidd-24/playwright-e2e-suite)** | End-to-end browser tests for a web app with Playwright and pytest: creating, editing, filtering and deleting items. | Runs in GitHub Actions |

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
