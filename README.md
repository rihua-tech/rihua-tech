# Hi, I'm Rihua! 👋

**Data Scientist | Applied AI & Machine Learning**

Predictive Modeling · Statistics & Experimentation · NLP · LLM Applications & RAG

I hold an M.S. in Information Technology (Data Analytics) from Middle Georgia State University (December 2026). I combine statistics, machine learning, and full-stack engineering to solve real-world problems and build end-to-end AI applications. My focus is on rigorous evaluation, reproducible workflows, and actionable business insights.

I'm open to opportunities in Data Science and Applied AI Engineering.

[Portfolio](https://rihua.dev/) · [LinkedIn](https://www.linkedin.com/in/rihua/)

## Featured Projects

### [Seattle Building Permit Analytics](https://github.com/rihua-tech/permit-processing-analytics)

Predictive modeling of permit processing times and weekly application demand for municipal planning.

- Analyzed a snapshot of 194,564 permit records using chronological validation and label-maturity safeguards.
- XGBoost reduced processing-time MAE by **14.0%** (56.6 vs. 65.8 days) against a permit-type median baseline on a retrospective holdout.
- Weekly forecasting reduced MAE by **25.7%** (13.2 vs. 17.7 applications/week, rounded) against a seasonal naive baseline across a 52-week historical backtest.

**Tech:** Python, pandas, scikit-learn, Ridge Regression, Random Forest, XGBoost, time series forecasting, pytest

### [Hillstrom Marketing A/B/n Testing & Causal Impact Analysis](https://github.com/rihua-tech/hillstrom-ab-testing)

Statistical experimentation and business decision analysis of a historical randomized email campaign with 64,000 customers.

- Estimated conversion gains of **6.81 and 3.11 additional buyers per 1,000** assigned customers versus no email; both comparisons passed Holm-adjusted significance testing.
- Used randomization checks, confidence intervals, and Monte Carlo validation (2,000 replications per scenario), then modeled break-even costs and contribution under explicit business assumptions.

**Tech:** Python, SQL, pandas, SciPy, statsmodels, statistical inference, A/B/n testing, causal inference, pytest

### [Financial Complaint Auto-Routing with NLP](https://github.com/rihua-tech/financial-complaint-auto-routing-nlp)

Eight-class CFPB complaint classification and human-in-the-loop routing research prototype.

- Detected **39.39%** normalized-text overlap in the original test split and redesigned evaluation to eliminate development/test overlap.
- DistilBERT improved Macro F1 from **0.7671 to 0.7949** on the shared 2024 benchmark; retained TF-IDF + Linear SVM as the temporally validated benchmark after evaluating routing risk and 2025 performance.

**Tech:** Python, scikit-learn, TF-IDF, Linear SVM, PyTorch, Transformers, DistilBERT, selective routing

### [CivicLens RAG — NYC 311 Operations Copilot](https://github.com/rihua-tech/civiclens-rag-nyc311)

Hosted, non-production AI assistant for evidence-grounded documentation Q&A and bounded analytics.

- Built hybrid retrieval with semantic search, PostgreSQL full-text search, RRF, citation validation, and safe abstention; exposed bounded read-only analytics through FastAPI and Next.js.
- The reviewed November 2026 local Hybrid + OpenAI evaluation achieved **83.93% Recall@5** (n=14) and **100% abstention recall** (n=6), with 5.56% false abstention (n=18). These are local fixture results, not hosted performance.

**Tech:** Python, OpenAI, Sentence Transformers, PostgreSQL/pgvector, FastAPI, Next.js, TypeScript, Docker, pytest; optional LangGraph

[Hosted demo](https://civiclens-rag-nyc311.vercel.app) · [Evaluation report](https://github.com/rihua-tech/civiclens-rag-nyc311/blob/main/docs/evaluation-p0-report.md)

## Additional Data Engineering Projects

### [NYC 311 Service Requests Lakehouse](https://github.com/rihua-tech/nyc-311-service-requests-lakehouse)

Validated an Azure cloud workflow from Azure Data Factory REST ingestion and ADLS Gen2 landing to Databricks/PySpark processing, Delta Lake bronze/silver/gold layers, and SQL analytics marts.

### [Cloud Flight Fare Pipeline](https://github.com/rihua-tech/cloud-flight-fare-pipeline)

Demonstrated end-to-end AWS batch execution using EventBridge Scheduler, ECS/Fargate, S3, Redshift Serverless, Docker, SQL, and dbt, with data-quality tests and CloudWatch success logs.

## Skills & Focus Areas

- **Programming & Data Analysis:** Python, SQL, R, pandas, NumPy, Power BI, EDA, data visualization
- **Statistics & Experimentation:** Statistical inference, hypothesis testing, confidence intervals, A/B testing, causal inference, Monte Carlo simulation
- **Machine Learning:** scikit-learn, regression, classification, Random Forest, XGBoost, feature engineering, time series forecasting, model evaluation
- **Applied AI & NLP:** PyTorch, Transformers, LLMs, RAG, embeddings, hybrid retrieval, LLM evaluation, citation validation, abstention
- **Software, Data & Cloud:** FastAPI, Next.js, TypeScript, PostgreSQL/pgvector, Git, Docker, pytest, GitHub Actions, AWS, Azure, Databricks, PySpark, dbt
