
# Hi, I'm Rihua! 👋

**Data Scientist | Applied AI & Machine Learning**

Predictive Modeling · Statistical Inference · Experimentation · NLP · RAG

I build rigorous, production-oriented data science, machine learning, and applied AI solutions. My work spans predictive modeling, time series forecasting, A/B testing, causal inference, NLP classification, and retrieval-augmented generation (RAG), with an emphasis on data quality, reliable model evaluation, and actionable business insights.

---


## 👩‍💻 About Me

I'm Rihua Steenburgh, a Data Scientist focused on statistical analysis, machine learning, and applied AI.

I'm currently pursuing an M.S. in Information Technology with a Data Analytics concentration at Middle Georgia State University, expected December 2026.

My work combines statistical rigor, predictive modeling, and software engineering to solve real-world problems. I emphasize leakage-safe validation, reproducible experiments, reliable AI systems, and evidence-based decision-making.

I also bring hands-on experience in full-stack development, cloud platforms, and data engineering, enabling me to build end-to-end data and AI solutions.


---


## 🚀 Featured Projects
### [Seattle Building Permit Analytics](https://github.com/rihua-tech/permit-processing-analytics)

Predictive machine learning and time series forecasting for municipal permit processing and operational planning.

- Audited a dataset of 194,564 Seattle building permit records.
- Compared regression models using chronological validation and leakage-prevention safeguards.
- Reduced processing-time holdout MAE by 14.0% versus a permit-type median baseline.
- Reduced weekly application forecasting MAE by 25.7% versus a seasonal naive baseline across a 52-week rolling backtest.
- Documented model limitations, appropriate use cases, and operational recommendations.

**Tech:** Python, pandas, scikit-learn, Ridge Regression, Random Forest, XGBoost, Feature Engineering, Time Series Forecasting, pytest

### [Hillstrom Marketing A/B/n Testing & Causal Impact Analysis](https://github.com/rihua-tech/hillstrom-ab-testing)

Statistical experimentation and causal impact analysis of a randomized email marketing campaign involving 64,000 customers.

- Conducted sample ratio mismatch and covariate balance checks to assess experiment integrity.
- Estimated treatment effects using hypothesis testing, confidence intervals, and Holm correction.
- Validated statistical methods through Monte Carlo simulations with 2,000 replications per scenario.
- Conducted break-even and sensitivity analyses to support campaign decisions.

**Tech:** Python, SQL, pandas, SciPy, statsmodels, Statistical Inference, A/B Testing, Causal Inference, Monte Carlo Simulation

### [Financial Complaint Auto-Routing with NLP](https://github.com/rihua-tech/financial-complaint-auto-routing-nlp)

Leakage-safe CFPB complaint-classification and selective-routing study comparing TF-IDF + Linear SVM with a frozen DistilBERT challenger.

- Identified 39.39% normalized-text leakage in the original test split and redesigned evaluation to achieve zero development/test overlap
- Compared classical NLP and transformer approaches using classification, coverage, routed accuracy, and misroute metrics
- Added human-review routing and retrospective temporal evaluation
- Retained V1 as the temporally validated benchmark while documenting V2 trade-offs

**Tech:** Python, scikit-learn, TF-IDF, Linear SVM, PyTorch, Transformers, DistilBERT, model evaluation

### [CivicLens RAG — NYC 311 Operations Copilot](https://github.com/rihua-tech/civiclens-rag-nyc311)

Hosted, non-production hybrid RAG application for grounded NYC 311 documentation Q&A and bounded analytics.

- Combines semantic retrieval with PostgreSQL full-text search using deterministic Reciprocal Rank Fusion
- Uses PostgreSQL/pgvector, FastAPI, validated citations, explicit abstention handling, and bounded analytics
- Hybrid retrieval reached 83.9% Recall@5 and 92.9% expected-source retrieval on the approved local evaluation
- Includes retrieval experiments, failure analysis, and a hosted Vercel → Render → Neon application path

**Tech:** Python, PostgreSQL, pgvector, embeddings, vector search, RAG, Streamlit, Docker, pytest, GitHub Actions


## Additional Data Engineering Projects

### [NYC 311 Service Requests Lakehouse](https://github.com/rihua-tech/nyc-311-service-requests-lakehouse)

Azure lakehouse pipeline using Azure Data Factory, ADLS Gen2,
Databricks, PySpark, SQL, and Delta Lake to produce validated
Bronze, Silver, Gold, fact, dimension, and analytics-mart outputs.

### [Cloud Flight Fare Pipeline](https://github.com/rihua-tech/cloud-flight-fare-pipeline)

AWS batch data pipeline using Docker, ECS/Fargate, EventBridge,
S3, Redshift Serverless, SQL, and dbt with data-quality tests,
CI checks, runbooks, and cloud execution proof.

---
## 💼 Skills & Focus Areas

- **Programming & Data Analysis:** Python, SQL, R, pandas, NumPy, Power BI, Exploratory Data Analysis, Data Visualization
- **Statistics & Experimentation:** Statistical Inference, Hypothesis Testing, Confidence Intervals, A/B Testing, Causal Inference, Monte Carlo Simulation
- **Machine Learning:** scikit-learn, Regression, Classification, Random Forest, XGBoost, Feature Engineering, Predictive Modeling, Time Series Forecasting
- **Applied AI & NLP:** PyTorch, Transformers, DistilBERT, LLMs, RAG, Embeddings, Hybrid Retrieval, PostgreSQL/pgvector
- **Model & AI Evaluation:** Leakage-Safe Validation, Temporal Validation, Backtesting, MAE, RMSE, Macro F1, Retrieval Evaluation, Error Analysis, Abstention
- **Data & Cloud Engineering:** AWS, Azure, Databricks, PySpark, dbt, Data Pipelines, Data Quality
- **Software Engineering:** FastAPI, Next.js, Git, Docker, pytest, GitHub Actions, REST APIs, CI/CD
---

## 📫 Connect With Me

- 💼 [LinkedIn](https://www.linkedin.com/in/rihua/)
- 🌐 [Portfolio](https://rihua.dev/)
- 🧑‍💻 [GitHub](https://github.com/rihua-tech)

---

<p align="center">
  Thanks for stopping by! ✨
</p>
