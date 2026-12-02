<h1 align="center">Hi, I'm Upahar Bhaddra 👋</h1>

<p align="center">
  <b>Senior Software Development Engineer at Capgemini · AI Engineer · Bengaluru, India</b><br/>
  I build LLM and agentic AI systems for high-stakes enterprise workflows, with grounded answers, guardrails, human oversight and full audit trails.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/upahar-bhaddra-141b5586"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:yoube@upaharbhadra.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

---

### 🧠 What I do

I have 11 years of experience at Capgemini, moving from software engineering through data science and machine learning into applied AI engineering. My focus now is taking LLMs from a prototype to a service a business can trust.

- **Agentic workflows:** LangGraph state machines that plan, retrieve, answer, verify and revise, with bounded retries and safe fallbacks
- **Grounded RAG:** cited answers, relevance thresholds, self-grading for groundedness, and a "no evidence" answer instead of a guess
- **AI governance:** input and output guardrails, prompt-injection defence, PII redaction, human-in-the-loop approval queues, hash-chained audit logs
- **Shipping to production:** FastAPI services, Docker, CI/CD with GitHub Actions, and deployments on AWS, Azure and Databricks
- **Evaluation:** golden-set evaluation harnesses tracked in MLflow, with release gates and offline test suites

---

### 🚀 Featured projects

Each project is an end-to-end MVP for a real industry workflow, built the way I'd build it for a client.

| Project | The problem | What's inside |
|---|---|---|
| **[Agentic 10-K Analyst](https://github.com/ubhadra/Agentic_QA_MVP)**<br/><sub>Finance</sub> | Analysts need answers from SEC 10-K filings that they can verify | Live SEC EDGAR ingestion, section-aware parsing, LangGraph agent (govern → plan → retrieve → answer → verify → revise), citation validation, refusal of investment advice, PII redaction, MLflow golden-set evaluation, 38 offline tests. Deploys to Azure Container Apps and Databricks. |
| **[ATLAS Enterprise AI](https://github.com/ubhadra/ATLAS_Enterprise_AI_MVP)**<br/><sub>Enterprise knowledge</sub> | Employees need answers from company policies without leaking sensitive data | Multi-tenant RAG on Amazon Bedrock and Pinecone, presigned direct-to-S3 uploads, guardrails against prompt injection and credential leakage, approval queue for sensitive requests, PostgreSQL, CI/CD from GitHub Actions to ECR and EC2. |
| **[CloudOps Sentinel](https://github.com/ubhadra/Enterprise_Incident_Response_MVP)**<br/><sub>SRE / incident response</sub> | On-call engineers lose time searching runbooks during an outage | Self-RAG copilot that searches private runbooks and postmortems first, grades evidence, checks grounding, falls back to labelled web search only when needed, and keeps per-incident memory and an audit log. |
| **[Return-Fraud Review](https://github.com/ubhadra/Retail_FDE_MVP)**<br/><sub>Retail / e-commerce</sub> | Return fraud must be caught without wrongly blocking honest customers | Multi-agent review with deterministic policy rules, explainable risk scoring, AI photo checks, human review and appeals, and a hash-chained audit log. FastAPI and Azure OpenAI. |
| **[Cold-Chain Control Tower](https://github.com/ubhadra/Cold_Chain_FDE_MVP)**<br/><sub>Logistics / pharma</sub> | Temperature excursions need fast, documented, SOP-compliant decisions | Excursion rules engine, SOP retrieval, LangGraph assistant with a read-only text-to-SQL sandbox, human approvals and a tamper-evident audit log. Streamlit and Azure OpenAI. |

---

### 🛠️ Tech stack

**AI and LLMs**<br/>
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Azure OpenAI](https://img.shields.io/badge/Azure%20OpenAI-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Amazon Bedrock](https://img.shields.io/badge/Amazon%20Bedrock-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=flat-square&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)

**Backend and data**<br/>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)

**Cloud and DevOps**<br/>
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

---

### 🧭 How I build AI systems

1. **Rules before models.** Deterministic policy checks run first, so the LLM handles judgement and not compliance.
2. **Evidence or no answer.** Every answer cites its sources, and the system says "not enough evidence" rather than guessing.
3. **Humans approve what matters.** Consequential actions go to an approval queue, and nothing runs on its own.
4. **Everything is auditable.** Inputs, routes, sources and decisions are logged, and tamper-evident where it counts.
5. **Measure before shipping.** Golden-set evaluations and release gates decide when a change is ready.

---

<p align="center"><i>Happy to talk about agentic AI, RAG in regulated industries, or turning an AI prototype into a production system.</i></p>
