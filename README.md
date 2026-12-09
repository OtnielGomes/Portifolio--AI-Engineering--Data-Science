<a id="readme-top"></a>

**Language:** English | [Português](README.pt-BR.md)

<div align="center">
  <h1>AI Engineer Portfolio</h1>
  <p><strong>Otniel Gomes</strong> — I build and evaluate LLM-powered systems<br />with measurable quality, latency, and observability.</p>
  <p>
    <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"></a>
    <a href="https://www.langchain.com/langgraph"><img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangGraph"></a>
    <a href="https://fastapi.tiangolo.com/"><img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI"></a>
    <a href="https://smith.langchain.com/"><img src="https://img.shields.io/badge/LangSmith-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangSmith"></a>
    <a href="https://pytorch.org"><img src="https://img.shields.io/badge/PyTorch-EE4C2C.svg?style=for-the-badge&logo=PyTorch&logoColor=white" alt="PyTorch"></a>
    <a href="https://www.docker.com/"><img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"></a>
    <a href="https://linkedin.com/in/otnielgomes"><img src="https://img.shields.io/badge/-LinkedIn-0077B5.svg?style=for-the-badge&logo=linkedin&colorB=0077B5" alt="LinkedIn"></a>
  </p>
  <a href="https://github.com/OtnielGomes/Portifolio--AI-Engineering--Data-Science">
    <img src="projects/covers/portfolio-hero/cover.en.png" alt="AI Engineer Portfolio" width="900">
  </a>
</div>

---

A live restaurant recommendation stack ([recomenda.otnielgomes.tech](https://recomenda.otnielgomes.tech/)) ranks feeds from Postgres before any model and blocks personal data from prompts; alongside it, document extraction with deterministic checks, RAG pipelines, and multi-agent assistants — all built so the interesting claims can be checked. Business rules live in code rather than in prompts, retrieval quality gets measured instead of assumed, and every project here links to the repository that produced it.

Open to **AI Engineering, LLM Systems, and applied Generative AI** roles and collaborations.

| Focus area | Skills |
|---|---|
| **AI Engineering** | LangGraph multi-agent systems, RAG (Naive, HyDE, Reranking), FastAPI, Next.js, Docker |
| **Evaluation & Observability** | RAGAS, BLEU, ROUGE, LLM-as-Judge, LangSmith, Langfuse, OpenTelemetry |
| **Data & Modeling** | CRISP-DM, scikit-learn, XGBoost, LightGBM, PyTorch, Azure Databricks |
| **Data & Infrastructure** | PostgreSQL, pgvector, Redis, ChromaDB, Docker Compose, GitHub Actions |

---

## Project index

| Project | Problem | Stack | Highlight |
|---|---|---|---|
| [Restaurant recommendation](projects/restaurant-recommendation.md) | Show restaurants that deliver in the session district without sending personal data to a model | FastAPI, Next.js, PostgreSQL/pgvector, OpenAI, Docker | Live demo; the release gate passes four checks without calling a model |
| [NFe Document Extraction](projects/nfe-document-extraction.md) | Turn a DANFE PDF or photo into validated JSON and name the fields a person must review | LangGraph, OpenAI, LangSmith, Docker | Cheap vision, `gpt-6-luna`: **0.9870** field accuracy on digital PDFs |
| [AI Customer Support Platform](projects/ai-customer-support-platform.md) | Answer about real orders without hallucinating, and escalate when policy forbids acting | LangGraph, FastAPI, Next.js, PostgreSQL/pgvector, Redis | Multi-agent supervisor with deterministic policy engine and human-in-the-loop |
| [AI Agent with Docker](projects/ai-agent-email-docker.md) | Read the inbox and draft mail without sending until a person confirms | LangGraph, FastAPI, Next.js, PostgreSQL, Docker | SMTP runs only after the draft is confirmed |
| [PGD Teletrabalho](projects/pgd-teletrabalho.md) | Answer current telework rules from the act in force, or refuse | FastAPI, Next.js, PostgreSQL, Docker | Citation gate; **89** pytest passed |
| [Credit Card Churn Prediction](projects/churn-prediction-credit-card.md) | Identify credit-card customers at risk of leaving | XGBoost, LightGBM, scikit-learn, SHAP | End-to-end CRISP-DM pipeline with explainability |
| [Credit Risk Classification](projects/credit-risk-classification.md) | Classify loan default risk at application time | PyTorch, Azure Databricks | **71.08%** AUC-ROC on test data |

---

## Featured project

### [Restaurant recommendation](projects/restaurant-recommendation.md) 🍽️

<p align="center">
  <a href="projects/restaurant-recommendation.md">
    <img src="projects/covers/restaurant-recommendation/cover.en.png" alt="Restaurant recommendation" width="600">
  </a>
</p>

**Problem:** A delivery app must show restaurants and dishes for a fictional consumer, district, and meal period inside the service area — without sending personal identifiers to a model.

**Solution:** A service-area pre-filter and Postgres-backed feed ranking run before any model; a guardrail refuses Portuguese queries that carry PII; clean input becomes structured filters; keyword match plus pgvector search stays inside the district.

**Result:** Live demo at [recomenda.otnielgomes.tech](https://recomenda.otnielgomes.tech/); deployed commits pass **four** release evals without calling a model.

**[Read the full case study →](projects/restaurant-recommendation.md)** · [Source repository](https://github.com/OtnielGomes/restaurant-recommendation-system)

---

## AI Engineering

### [AI Customer Support Platform](projects/ai-customer-support-platform.md) 🎧

<p align="center">
  <a href="projects/ai-customer-support-platform.md">
    <img src="projects/covers/ai-customer-support-platform/cover.en.png" alt="AI Customer Support Platform" width="600">
  </a>
</p>

**Problem:** The retailer has to say when the order arrives from the real shipment row, refuse a refund the policy does not allow, and hand the same thread to a person when the automation has no mandate.

**Solution:** A LangGraph **supervisor** routes each ticket to billing, logistics, or account workers. Those workers read order facts from **PostgreSQL**, retrieve procedures through **RAG over pgvector**, and run a **deterministic policy engine** before any refund or cancellation.

**Result:** A Customer Portal and a Support Console in the same thread, with the assistant's tool trail visible. Deployed on DigitalOcean App Platform with OpenTelemetry and Langfuse tracing.

**[Read more →](projects/ai-customer-support-platform.md)** · [Source repository](https://github.com/OtnielGomes/AI-Customer-Support-Platform-With-Langgraph)

---

### [AI Agent with Docker Containers and Python](projects/ai-agent-email-docker.md) 🤖

<p align="center">
  <a href="projects/ai-agent-email-docker.md">
    <img src="projects/covers/ai-agent-email-docker/cover.en.png" alt="AI Agent with Docker" width="600">
  </a>
</p>

**Problem:** Someone who answers mail all day reads the inbox, writes the reply, and sends it. An assistant that fires SMTP as soon as the draft is ready can get the recipient or the body wrong, with no step where a person stops the send.

**Solution:** The assistant reads the inbox and prepares a draft. A **LangGraph supervisor** routes research and email work. Next.js shows the inbox, the chat, and the review card; FastAPI and PostgreSQL store messages and drafts.

**Result:** Gmail SMTP runs only after that card is confirmed. Docker Compose locally; DigitalOcean App Platform in production.

**[Read more →](projects/ai-agent-email-docker.md)** · [Source repository](https://github.com/OtnielGomes/AI-Agent-with-Docker-Containers-and-Python)

---

### [PGD Teletrabalho](projects/pgd-teletrabalho.md) 📜

<p align="center">
  <a href="projects/pgd-teletrabalho.md">
    <img src="projects/covers/pgd-teletrabalho/cover.en.png" alt="PGD Teletrabalho" width="600">
  </a>
</p>

**Problem:** A technical-administrative servidor at Unifesp asks which telework rule is in force. The answer has to cite the current act and an article that opens in the PDF. A revoked act cannot show up as if it still applied.

**Solution:** **Ask** retrieves from a dated snapshot of five normative acts, drafts an answer, then a **deterministic citation gate** keeps only citations whose article was retrieved. What the snapshot cannot support comes back as **Insufficient Evidence**. Resolução CONSU 213/2021 is cited only on a historical question.

**Result:** **89** pytest passed with the extractive draft and an empty API key, including a human-annotated golden set of **43** items. Corpus cutoff: **18 September 2026**.

**[Read more →](projects/pgd-teletrabalho.md)** · [Source repository](https://github.com/OtnielGomes/Enterprise-Knowledge---RAG-Platform)

---

## Data Science

### [Credit Card Churn Prediction](projects/churn-prediction-credit-card.md) 💳

<p align="center">
  <a href="projects/churn-prediction-credit-card.md">
    <img src="projects/covers/churn-prediction-credit-card/cover.en.png" alt="Credit Card Churn Prediction" width="600">
  </a>
</p>

**Problem:** A bank loses revenue when a card holder leaves without warning. Marketing needs a list of who is at risk, and a reason for each name.

**Solution:** Full **CRISP-DM** pipeline: EDA, feature engineering, and a comparison across Logistic Regression, SVM, KNN, Random Forest, XGBoost, and LightGBM, with stratified splits and calibration analysis.

**Result:** A serialized model and a high-risk customer list for a retention campaign, with SHAP on each prediction.

**[Read more →](projects/churn-prediction-credit-card.md)** · [Source repository](https://github.com/OtnielGomes/Churn-Prediction-Credit-Card)

---

### [Credit Risk Classification](projects/credit-risk-classification.md) 💸

<p align="center">
  <a href="projects/credit-risk-classification.md">
    <img src="projects/covers/credit-risk-classification/cover.en.png" alt="Credit Risk Classification" width="600">
  </a>
</p>

**Problem:** Default risk has to be estimated from what is known before approval. Approving too much eats margin. Denying too much leaves revenue on the table.

**Solution:** A **PyTorch** network trained on LendingClub data in **Azure Databricks**, and a four-level risk classifier that routes each application to approval, denial, or reassessment.

**Result:** **71.08% AUC-ROC**, 66.42% accuracy, and 63.87% recall on the test set.

**[Read more →](projects/credit-risk-classification.md)** · [Source repository](https://github.com/OtnielGomes/0_Portfolio-Credit_Risk_Analysis_with_Pytorch)

---

## About this repository

This is a **showcase portfolio** documenting my work in **AI Engineering** (primary focus) and **Data Science** (complementary study area). Each project lives in its own repository with the full source code; this repo holds the case studies, architecture diagrams, benchmark results, and demo media that tie them together.

Distributed under the MIT License — see [`LICENSE`](LICENSE).

## Contact

[![LinkedIn][linkedin-shield]][linkedin-url]
[![GitHub][github-shield]][github-url]

**Otniel Gomes** — AI Engineer

- GitHub: [@OtnielGomes](https://github.com/OtnielGomes)
- LinkedIn: [linkedin.com/in/otnielgomes](https://linkedin.com/in/otnielgomes)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

[linkedin-shield]: https://img.shields.io/badge/-LinkedIn-black.svg?style=for-the-badge&logo=linkedin&colorB=555
[linkedin-url]: https://linkedin.com/in/otnielgomes

[github-shield]: https://img.shields.io/badge/-GitHub-black.svg?style=for-the-badge&logo=github&colorB=555
[github-url]: https://github.com/OtnielGomes
