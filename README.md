<h1 align="center">Hi, I'm Krushal Sardhara</h1>

<p align="center">
  <b>Entry-level AI/ML Developer · Machine Learning · LLMs & AI Agents · NLP · Data Science · Python</b><br>
  Ottawa, Ontario · <b>Open to full-time roles across Canada, available now</b><br>
  <b>Portfolio:</b> <a href="https://krushal16.github.io/">krushal16.github.io</a>
</p>

<p align="center">
  <a href="https://krushal16.github.io/"><img src="https://img.shields.io/badge/Portfolio-krushal16.github.io-8B7FFF?style=flat-square&logo=githubpages&logoColor=white" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/krushal-sardhara/"><img src="https://img.shields.io/badge/LinkedIn-krushal--sardhara-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:krushalsardhara1608@gmail.com"><img src="https://img.shields.io/badge/Email-krushalsardhara1608%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://jobshield-le49gzqwc393qo6yl6l6sn.streamlit.app/"><img src="https://img.shields.io/badge/Live_app-JobShield-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="JobShield live app"></a>
  <a href="https://intelligent-news-classifier-dhecwgfu4rg3utdnrc5xn9.streamlit.app/"><img src="https://img.shields.io/badge/Live_demo-News_Classifier-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="News Classifier live demo"></a>
</p>

---

### About me

- I'm an **entry-level AI/ML developer** looking for a **full-time role** in machine learning, AI/LLM engineering, data science or Python development.
- I've completed the course and capstone projects of Lambton College's postgraduate **Artificial Intelligence & Machine Learning** program in Ottawa.
- Before Canada, I spent **one year as an AI/ML intern** at Exosoft IT Solutions in Surat, India, cleaning data, testing regression and classification models, and documenting experiments.
- I build projects end to end: data cleaning → modelling → evaluation → an app or agent someone can actually use.
- I judge models by more than accuracy: precision/recall, PR-AUC, cross-validation, cost-based thresholds, drift tests and error analysis.

---

### Featured projects

| Project | Problem it solves | What was built and the results | Stack |
| --- | --- | --- | --- |
| **[Sentinel Canada – AI early warning for wildfires and floods](https://github.com/gouthamrp576-stack/sentinel_canada)** · 5-person capstone | Emergency managers must decide fast which new wildfires to attack and when to warn communities. | Wildfire-growth and 48-hour flood models feed a **Commander agent** that drafts action plans from official guides; a person approves every alert before it is sent. **My part:** the LangGraph agent and its 10 tools, prompts v1–v3 (**18/18** on the test questions with v3), RAG over 9 government emergency guides, the flood model (recall 0.818) and the agent tests. | LangGraph · Claude API · Voyage AI · pgvector · XGBoost · FastAPI · React |
| **[JobShield – Explainable fake job posting detection](https://github.com/Krushal16/JobShield)** · 4-person capstone · [live app](https://jobshield-le49gzqwc393qo6yl6l6sn.streamlit.app/) | Fake job postings steal money and personal data from job seekers. | Compared TF-IDF + Logistic Regression, red-flag features + XGBoost and fine-tuned DistilBERT. The deployed model catches **91 of 107 test scams (recall 0.85, PR-AUC 0.890)** and **7 of 10 recent 2026 scams**. **My part:** coordination, repository setup, the live-data pipeline, the Streamlit app and deployment. | Python · scikit-learn · XGBoost · DistilBERT · SHAP · LIME · Streamlit |
| **LocalPulse – social media reputation intelligence** · 4-person project · private course repo | Local business owners can't easily see what customers say about them online. | Collected 1,176 YouTube comments (YouTube Data API) and Google Places ratings for three Ottawa businesses; sentiment, aspect-level issues, engagement-weighted issue ranking, a Louvain topic network and z-score anomaly alerts in a Streamlit dashboard. **My part:** NLP and sentiment: the VADER baseline and its validation on hand-labelled comments (macro-F1 0.63), the comparison with a Yelp-trained TF-IDF model (0.80 on Yelp, 0.58 on YouTube) and aspect-level sentiment. | Python · NLTK · VADER · scikit-learn · NetworkX · Streamlit |
| **[makemore re-implementation – language models from scratch](https://github.com/Krushal16/makemore-reimplementation)** · 4-person project | Understanding how neural language models learn, by building them step by step. | Bigram, MLP with embeddings, Kaiming init + BatchNorm and a longer-context bonus, trained on 32K names. Best model: **test loss 2.089** (bigram 2.458). 14 MLflow runs; weights saved with model cards. **My part:** repository setup, shared helper code and Part 1 (bigram). | PyTorch · MLflow · Jupyter |
| **[Airbnb price prediction with MLflow and AWS S3](https://github.com/Krushal16/Software-Tools-and-Emerging/tree/main/airbnb-price-prediction-mlflow-aws)** · individual | New hosts guess their nightly price and lose bookings or income. | Data loaded from **AWS S3** with boto3, a scikit-learn pipeline, 5 regression models tracked in **MLflow**; the best (Gradient Boosting, **R² 0.705, MAE $53.55**) is registered as `AirbnbPriceModel@champion`. | scikit-learn · MLflow · AWS S3 · boto3 · pandas |
| **[Delivery delay prediction with Slack alerts](https://github.com/Krushal16/Software-Tools-and-Emerging/tree/main/maplefreight-delay-prediction)** · individual | Late shipments are only found out when the customer calls. | Cleaned a messy 6,035-shipment export, chose a balanced logistic regression and a cost-based threshold; it catches **174 of 247 late test shipments (2× the baseline)** and posts the riskiest ones to Slack. | scikit-learn · pandas · Slack webhooks |
| **[COVID-19 Research Assistant – Agentic RAG](https://github.com/Krushal16/covid19-rag-assistant)** · individual | Answers grounded in documents, with sources, instead of guesses. | Five Databricks notebooks: PDF ingestion into Unity Catalog, FAISS retrieval, **Llama 3.3 70B** answers with page-level citations, a context-quality gate with Wikipedia fallback, and route accuracy and latency tracked in MLflow. | Databricks · LangChain · FAISS · Sentence Transformers · MLflow |
| **[Intelligent News Classifier](https://github.com/Krushal16/Intelligent-News-Classifier)** · 4-person project · [live demo](https://intelligent-news-classifier-dhecwgfu4rg3utdnrc5xn9.streamlit.app/) | Sorting news into World, Sports, Business and Sci/Tech. | TF-IDF + LinearSVC tuned against Logistic Regression on 120,000 AG News articles: **90.17% accuracy, 0.90 macro-F1**. **My part:** label handling, refactoring, tuning experiments, final evaluation and the dev container. | Python · scikit-learn · Streamlit |
| **[Uber & Lyft ride price prediction](https://github.com/Krushal16/uber-lyft-price-prediction)** · 2-person project | Predicting ride prices from 693K Boston rides. | Cleaning, feature engineering and tuned ensembles: Gradient Boosting reached **R² 0.970, RMSE $1.52** (5-fold CV R² 0.969). **My part:** data loading and cleaning, baselines, Random Forest modelling and tuning. | pandas · scikit-learn |
| **[Retail Sales Analytics Dashboard](https://github.com/Krushal16/retail-sales-powerbi-dashboard)** · individual | Where profit comes from across channels and customers. | 4-page Power BI report on $17.3M in sales: star-schema model and 14 DAX measures; found Delivery's refund rate (~4%) is double In-Store's (~2%). | Power BI · DAX |
| **[Airport & Food-Delivery Database Design](https://github.com/Krushal16/airport-food-delivery-database-design)** · 4-person project | Data models for an airport and a food-delivery platform. | A 17-table relational design (ER diagram, data dictionary, composite keys) and FoodFleet, a 6-collection MongoDB Atlas design with 10 queries and CRUD. | SQL · ER modelling · MongoDB Atlas |

---

### Tech stack

**Languages**
<br>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="SQL">
<img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java">
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
<img src="https://img.shields.io/badge/C%2FC%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C/C++">
<img src="https://img.shields.io/badge/HTML%2FCSS-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML/CSS">

**Machine learning & deep learning**
<br>
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn">
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
<img src="https://img.shields.io/badge/XGBoost-337AB7?style=flat-square" alt="XGBoost">
<img src="https://img.shields.io/badge/SHAP-555555?style=flat-square" alt="SHAP">
<img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas">
<img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy">
<img src="https://img.shields.io/badge/Matplotlib-11557C?style=flat-square" alt="Matplotlib">
<img src="https://img.shields.io/badge/Seaborn-4C72B0?style=flat-square" alt="Seaborn">

**LLMs, agents & NLP**
<br>
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangGraph">
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangChain">
<img src="https://img.shields.io/badge/Claude_API-D97757?style=flat-square&logo=anthropic&logoColor=white" alt="Claude API">
<img src="https://img.shields.io/badge/Llama_3.3-0467DF?style=flat-square&logo=meta&logoColor=white" alt="Llama 3.3">
<img src="https://img.shields.io/badge/RAG-6E40C9?style=flat-square" alt="RAG">
<img src="https://img.shields.io/badge/pgvector-336791?style=flat-square&logo=postgresql&logoColor=white" alt="pgvector">
<img src="https://img.shields.io/badge/FAISS-0467DF?style=flat-square" alt="FAISS">
<img src="https://img.shields.io/badge/Sentence_Transformers-555555?style=flat-square" alt="Sentence Transformers">

**MLOps, cloud & data platforms**
<br>
<img src="https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white" alt="MLflow">
<img src="https://img.shields.io/badge/AWS_S3-569A31?style=flat-square&logo=amazons3&logoColor=white" alt="AWS S3">
<img src="https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white" alt="Databricks">
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit">
<img src="https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logoColor=black" alt="Power BI">
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL">
<img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB">

**Tools**
<br>
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git">
<img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub">
<img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="pytest">
<img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter">
<img src="https://img.shields.io/badge/VS_Code-007ACC?style=flat-square" alt="VS Code">
<img src="https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white" alt="Jira">
<img src="https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white" alt="Postman">

<sub>Also used: React, Node.js, Express.js, QGIS, REST APIs, Slack webhooks.</sub>

---

### Experience

**AI/ML Intern** · Exosoft IT Solutions, Surat, India · Jun 2024 – Jun 2025
- Collected, cleaned and validated data from Excel, CSV and database sources with Python (pandas, NumPy)
- Helped build and test regression and classification models, and reported their performance
- Visualized trends and model results with Matplotlib and documented experiments for the team

### Education

| Program | School | Dates |
| --- | --- | --- |
| Post Graduation Diploma, Artificial Intelligence & Machine Learning | Lambton College, Ontario | Sep 2025 – May 2027 |
| Bachelor of Computer Applications (BCA) | Bhagwan Mahavir University, Surat | Aug 2021 – Apr 2024 |

---

### What I'm looking for

Full-time, entry-level roles such as **Machine Learning Engineer, AI/LLM Engineer, Data Scientist, Data Analyst, Python Developer or Software Developer**. Based in Ottawa and open to on-site, hybrid or remote roles across Canada.

<!-- Certifications: add each one here once earned, with a link to the credential. -->

<p align="center"><sub>Thanks for visiting! The best way to reach me is <a href="mailto:krushalsardhara1608@gmail.com">email</a> or <a href="https://www.linkedin.com/in/krushal-sardhara/">LinkedIn</a>.</sub></p>
