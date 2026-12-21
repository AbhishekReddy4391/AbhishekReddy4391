<div align="center">

# Abhishek Reddy

### Senior Director, AI Architecture & Engineering at Resolve Tech Solutions (RTS)

**Former Director of AI/ML Engineering at Amazon Web Services (AWS) · Ph.D., Data Science · Austin, Texas**

I turn emerging AI into enterprise platforms that are secure, governed, and measurable,<br/>
and I build the engineering organizations that run them.

[![Portfolio](https://img.shields.io/badge/Portfolio-abhishek--reddy--portfolio.web.app-1F6FEB?style=flat-square&logo=firebase&logoColor=white)](https://abhishek-reddy-portfolio.web.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-abhishekreddy4391-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abhishekreddy4391)
[![Medium](https://img.shields.io/badge/Medium-abhishek--reddy-000000?style=flat-square&logo=medium&logoColor=white)](https://abhishek-reddy.medium.com)
[![Email](https://img.shields.io/badge/Email-abhishekreddy4391%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:abhishekreddy4391@gmail.com)

</div>

---

## About me

I have spent more than 20 years turning data and machine learning into systems people rely on every day: a statewide K-12 education data platform at HP, NLP (Natural Language Processing) search at Cision, a machine learning research platform for drug discovery at Pfizer, and AI platforms behind AWS Marketplace businesses with more than $2 billion in annual revenue.

Today I lead an engineering organization of about 60 people at RTS, spanning full stack and forward deployed engineering, AI/ML, MLOps and LLMOps, DevSecOps (Development, Security, and Operations), and product and engineering management. I stay close to the work: I design the architectures, prototype the agents, and build working demos myself, which is what this GitHub account is for.

**How I approach enterprise AI:** agents can plan, draft, and recommend. Policy, money, and production changes stay deterministic, and they stay behind a human approval.

---

## What I lead today at RTS

| Platform | What it does | Highlights |
|---|---|---|
| **AppForge** | Governed agentic AI delivery platform across the SDLC (Software Development Life Cycle), from requirements and API (Application Programming Interface) contracts to coding, testing, security scanning, infrastructure, and release | About 60% reduction in deployment cycle time and a change failure rate under 5% across 8 to 10 engineering pods (reported) |
| **CloudSensAI** <br/><sub>HawkAI (commercial) · NimbusMind (GovCloud) · Nexus ITSM</sub> | Multi-cloud and GovCloud observability that correlates telemetry, logs, alerts, topology, changes, and ServiceNow incidents | 30 to 40% MTTR (Mean Time to Resolve) improvement across a 7,000+ VM (virtual machine) environment (reported) |
| **FinIQ** | Governed executive financial and market intelligence with Salesforce Agentforce, Amazon Bedrock AgentCore, Snowflake, and auditable evidence | Anomalies identified in under 24 hours, down from three to four weeks (reported) |
| **Helios** | AI data center intelligence across GPU (Graphics Processing Unit) clusters, InfiniBand and RoCE fabrics, Kubernetes, power, and cooling | Target architecture |
| **MedPulse 360** | HIPAA (Health Insurance Portability and Accountability Act) aligned healthcare operations AI for call centers, preadmission assessment, and clinical summarization | Design scope; clinical authority stays with clinicians and systems of record |
| **Sentinel Wiz** | Linux fleet lifecycle, patching, STIG (Security Technical Implementation Guide) compliance, vulnerability prioritization, and attack path analysis | Design scope across cloud, on-premises, GovCloud, and air-gapped estates |

<sub>These are proprietary RTS platforms, so their source code is not public. Client names and confidential details are intentionally left out. Full case studies are on my <a href="https://abhishek-reddy-portfolio.web.app">portfolio</a>.</sub>

---

## Career highlights

| Years | Role | Organization | Highlights |
|---|---|---|---|
| 2025 to present | Senior Director, AI Architecture & Engineering | **Resolve Tech Solutions (RTS)** | Enterprise AI architecture and strategy across agentic AI, AI infrastructure, observability, cybersecurity, SAP, and healthcare |
| 2019 to 2025 | Director of AI/ML Engineering <sub>(promoted to Director in 2022)</sub> | **Amazon Web Services (AWS)** | AWS Marketplace AI, analytics, and core services platforms associated with $2B+ in annual revenue; organization grew from fewer than 30 to more than 150 engineers and managers; MarketNavigator and MOSS; Amazon Bar Raiser |
| 2016 to 2019 | Senior Engineering Manager, MLOps | **Pfizer** | Led LiSRA (later VOX), a cloud ML research platform for life sciences, with 99.99% uptime through a roughly 400% traffic surge |
| 2012 to 2016 | Senior Machine Learning Engineer | **Cision** | NLP tagging, search, and content discovery with real-time stream processing |
| 2007 to 2012 | Software Development Engineer | **Hewlett Packard (HP)** | Washington State K-12 longitudinal data system, ETL (Extract, Transform, Load) pipelines, and reporting |

---

## Featured projects (hands-on, open source)

### 🏢 [Prologis Financial Assistant](https://github.com/AbhishekReddy4391/Prologis_Financial_Assistant)
An end-to-end, multi-cloud AI financial assistant for a public industrial REIT (Real Estate Investment Trust). A Gemini agent on Google Cloud Vertex AI uses function calling to query Postgres, read SEC (Securities and Exchange Commission) EDGAR filings, call AWS SageMaker models, and summarize with Claude Haiku on Amazon Bedrock.

### 🧱 [Prologis Financial Assistant, Databricks Edition](https://github.com/AbhishekReddy4391/Prologis_Databricks_AI_Assistant)
Extends the assistant with a Databricks SQL Warehouse for lease transaction analytics and a Databricks Genie space for natural language to SQL.

```mermaid
flowchart LR
    U([Executive user]) --> S[Streamlit web app]
    S --> A[Vertex AI Gemini agent<br/>function calling]
    S --> M[AWS SageMaker endpoints<br/>regression + classification]
    A --> P[(Supabase Postgres<br/>properties + financials)]
    A --> E[SEC EDGAR<br/>10-K and 10-Q data]
    A --> D[(Databricks SQL Warehouse<br/>+ Genie text to SQL)]
    A --> B[Amazon Bedrock<br/>Claude Haiku summaries]
```

<sub>Independent demonstration projects built on public SEC data, open datasets, and synthetic records. They are not affiliated with or endorsed by Prologis.</sub>

---

## Technical toolkit

| Area | Tools and practices |
|---|---|
| **Agentic & generative AI** | LangGraph, Amazon Bedrock and AgentCore, Bedrock Agents, Vertex AI ADK (Agent Development Kit), Salesforce Agentforce, MCP (Model Context Protocol), RAG (Retrieval-Augmented Generation), guardrails, model routing |
| **ML & MLOps** | PyTorch, scikit-learn, XGBoost, SageMaker, Azure ML, MLflow, Argo Workflows, Databricks, Snowflake, Spark, Kafka |
| **AI infrastructure** | GPU cluster strategy, InfiniBand and RoCE fabrics, Kubernetes (EKS), vLLM, distributed training and inference, capacity planning |
| **Cloud & platform** | AWS, Google Cloud, Azure, GovCloud, Terraform, Docker, GitHub Actions, OpenTelemetry, eBPF, OpenSearch, Grafana, ServiceNow |
| **Security & governance** | Responsible AI review, STIG compliance, SBOM (Software Bill of Materials), OPA (Open Policy Agent) Gatekeeper, Snyk, least-privilege IAM (Identity and Access Management) |
| **Languages** | Python, SQL, Java, C#, C++, JavaScript, R |

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Amazon Bedrock](https://img.shields.io/badge/Amazon_Bedrock-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Microsoft Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-425CC7?style=flat-square&logo=opentelemetry&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

---

## Education & certifications

**Ph.D., Data Science**, Leiden University, Netherlands<br/>
**MBA, Information Systems Management**, Durham University Business School, United Kingdom<br/>
**M.S., Computer Science**, Northern Illinois University, United States

AWS Certified Solutions Architect (Professional) · CISSP (Certified Information Systems Security Professional) · PMP (Project Management Professional) · CompTIA Security+ · IBM Certified Data Science Professional

---

## Let's connect

I am always happy to talk about governed agentic AI, AI infrastructure, and building engineering teams that ship with both speed and discipline. The best places to reach me are [LinkedIn](https://www.linkedin.com/in/abhishekreddy4391) and my [portfolio](https://abhishek-reddy-portfolio.web.app).
