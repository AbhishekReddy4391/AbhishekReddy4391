<div align="center">

# Abhishek Reddy

### Senior Director, AI Architecture & Engineering · Resolve Tech Solutions (RTS)

**Former Director of AI/ML Engineering, Amazon Web Services (AWS) · Ph.D., Data Science · Austin, Texas**

Enterprise AI platforms · Agentic AI · AI infrastructure and GPU systems · MLOps and LLMOps · AIOps · Cloud security and governance

*I turn emerging AI into enterprise platforms that are secure, governed, and measurable,<br/>and I build the engineering organizations that run them.*

[![Portfolio](https://img.shields.io/badge/Portfolio-abhishek--reddy--portfolio.web.app-1F6FEB?style=flat-square&logo=firebase&logoColor=white)](https://abhishek-reddy-portfolio.web.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-abhishekreddy4391-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abhishekreddy4391)
[![Medium](https://img.shields.io/badge/Medium-abhishek--reddy-000000?style=flat-square&logo=medium&logoColor=white)](https://abhishek-reddy.medium.com)
[![Email](https://img.shields.io/badge/Email-abhishekreddy4391%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:abhishekreddy4391@gmail.com)

</div>

---

## At a glance

| 20+ years | ~60 people | 150+ engineers | $2B+ |
|:---:|:---:|:---:|:---:|
| from enterprise software engineering to AI executive leadership | in the engineering organization I lead at RTS | in the AWS organization I grew from fewer than 30 | annual revenue associated with the AWS Marketplace platforms my organizations supported |
| **7,000+ VMs** | **8 to 10 pods** | **~60%** | **60+ hires** |
| under AI driven observability and incident intelligence (CloudSensAI) | standardized on governed agentic software delivery (AppForge) | reduction in deployment cycle time with AppForge (reported) | as an Amazon Bar Raiser |

**Jump to:** [Architecture philosophy](#how-i-architect-enterprise-ai) · [Platforms I lead](#platforms-i-lead-at-rts) · [AWS, Pfizer, Cision, HP](#earlier-platforms) · [Leadership](#how-i-lead) · [Open source](#hands-on-open-source-work) · [Toolkit](#technical-toolkit) · [Education](#education-certifications-and-research)

---

## Executive summary

I have spent more than 20 years building systems people depend on, and the last decade leading the organizations that build them. My path runs from a statewide K-12 education data platform at HP, through NLP (Natural Language Processing) and real-time stream processing at Cision, a cloud MLOps platform for drug discovery research at Pfizer, and six years at AWS, where I grew an AI, data, and API engineering organization from fewer than 30 to more than 150 people supporting AWS Marketplace businesses associated with more than $2 billion in annual revenue.

At RTS I lead an organization of about 60 people across full stack and forward deployed engineering, AI/ML, MLOps and LLMOps (Large Language Model Operations), DevSecOps (Development, Security, and Operations), and product and engineering management. I own the architecture and roadmaps for platforms in governed agentic software delivery, AIOps (AI for IT Operations) and observability for a 7,000+ VM (virtual machine) SAP and cloud estate, executive financial intelligence, healthcare operations AI, security posture and fleet lifecycle, and AI data center intelligence for GPU (Graphics Processing Unit) infrastructure.

I stay hands-on. I write the architecture, prototype the agents, review the designs, and build working demos myself, several of which are in this account.

---

## How I architect enterprise AI

Every platform I lead uses the same layered reference architecture. Governance is not a layer you add at the end. It runs through every layer, and it is enforced in code.

```mermaid
flowchart TB
    subgraph EXP["Experience and channels"]
        direction TB
        E1["Executive assistants<br/>Salesforce Agentforce"]
        E2["Contact center, portals<br/>Amazon Connect, Pega"]
        EG["Identity and data class<br/>travel with every request"]
    end
    subgraph ORC["Agent orchestration"]
        direction TB
        O1["Coordinator and specialist<br/>agents, A2A task contracts"]
        O2["MCP tool servers<br/>Jira, GitLab, SAP, AWS"]
        OG["Human approval gates,<br/>scoped tool credentials"]
    end
    subgraph MOD["Models and retrieval"]
        direction TB
        M1["AI gateway and router<br/>Claude, Llama, Gemini"]
        M2["Two tier cache,<br/>hybrid retrieval"]
        MG["PII and PHI redaction,<br/>Guardrails, Cedar policy"]
    end
    subgraph DAT["Data and integration"]
        direction TB
        D1["Snowflake, Databricks,<br/>MSK, Flink, Iceberg"]
        D2["Systems of record<br/>EHR, SAP, ServiceNow"]
        DG["Row access policies,<br/>validated citations"]
    end
    subgraph PLT["Platform and infrastructure"]
        direction TB
        P1["Terraform, GitOps, EKS,<br/>commercial and GovCloud"]
        P2["GPU clusters,<br/>InfiniBand, RoCE"]
        PG["Signed images, SBOMs,<br/>OPA, Object Lock audit"]
    end
    EXP --> ORC --> MOD --> DAT --> PLT
    classDef gov fill:#FFF4E5,stroke:#D97706,color:#7C2D12
    class EG,OG,MG,DG,PG gov
```

<sub>Amber boxes mark the governance control enforced inside each layer.</sub>

| Principle | What it means in practice |
|---|---|
| **Agentic, but governed** | Agents plan, draft, and recommend. Production, financial, and security sensitive actions wait for a named human approver, implemented as workflow task tokens rather than conventions. |
| **Deterministic where it matters** | Financial values, infrastructure changes, and compliance evidence come from SQL, Python, Terraform, or source systems. Models explain results; they never invent them. |
| **Grounded answers with evidence** | Retrieval runs over approved sources only, and every important claim carries a citation that is validated before the answer is released. |
| **One door to every model** | All model calls pass through a gateway that applies routing, quotas, caching, guardrails, and audit. IAM (Identity and Access Management) denies direct model invocation to everything else, so the gateway cannot be bypassed. |
| **Contracts between agents** | Agents hand work to each other through versioned, schema validated task contracts and immutable context versions, not free form prompts. |
| **Standard tools through MCP** | Agents reach Jira, GitLab, AWS, SAP, ServiceNow, and data platforms through MCP (Model Context Protocol) servers instead of hard coded integrations, and they never see tool credentials. |
| **Complement systems of record** | The EHR (Electronic Health Record), the warehouse, ServiceNow, and SAP stay authoritative. AI reads from them and writes back through governed paths. |

---

## Platforms I lead at RTS

| Platform | Domain | What it does | Evidence |
|---|---|---|---|
| [**AppForge**](#appforge-governed-agentic-software-delivery) | Agentic software delivery | Governed AI delivery factory from requirements to signed production release, across 8 to 10 engineering pods | ~60% faster deployment cycles, <5% change failure rate, ~30% lower agent latency, 40 to 60% of model calls served from cache *(reported)* |
| [**AI Governance Gateway**](#ai-governance-gateway-and-model-routing) | AI security and governance | Shared gateway that enforces redaction, policy based model routing, guardrails, quotas, and tamper evident audit for every AI solution | Applied across programs, including GovCloud |
| [**CloudSensAI**](#cloudsensai-aiops-and-incident-intelligence) <br/><sub>HawkAI · NimbusMind · Nexus ITSM</sub> | AIOps and observability | Streaming incident intelligence that clusters, correlates, and explains alerts across commercial and GovCloud estates | ~30 to 40% faster MTTR (Mean Time to Resolve), ~30% better p99 latency, ~20% lower compute cost per million events *(reported)* |
| [**FinIQ**](#finiq-executive-financial-intelligence) | Executive decision support | Two level agent architecture across Salesforce Agentforce, Bedrock AgentCore, and Snowflake with hallucination controls | ~83 markets on standardized reporting; anomalies found in under 24 hours instead of 3 to 4 weeks *(reported)* |
| [**Helios**](#helios-ai-data-center-intelligence) | AI infrastructure and HPC | Intelligence layer for GPU clusters, AI fabrics, storage, power, and cooling that feeds placement decisions back to Kubernetes | *Target architecture* |
| [**MedPulse 360**](#medpulse-360-healthcare-operations-ai) | Healthcare AI | HIPAA aligned agents for call center, preadmission, history summarization, and assistive imaging, with per agent PHI scope | *Design scope* |
| [**Sentinel Wiz and Stratum**](#sentinel-wiz-and-stratum-security-posture-and-fleet-lifecycle) | Cybersecurity | Cloud and Kubernetes posture, attack paths, Linux patching, and STIG compliance across cloud, on-premises, and air gapped estates | *Design scope* |

<sub>These are proprietary RTS platforms, so their source code is not public. Client names and confidential details are intentionally left out. Evidence labels follow my portfolio: **reported** means measured project results, **target architecture** and **design scope** describe designs, not outcomes.</sub>

### AppForge: governed agentic software delivery

AppForge is the platform and operating model that takes an engagement from intake to a production application on AWS. It unifies three modules under one roadmap: the **SDLC (Software Development Life Cycle) Agent Engine** (specialist agents for product, architecture, database, development, frontend, QA, security, and DevOps), the **Agentic AI Factory** (reusable multi agent orchestration, MCP servers, and operational agents), and **LaunchPad** (the paved road for Terraform, GitOps, CI/CD, Kubernetes, observability, cost governance, and GovCloud delivery). I drove adoption across teams outside my reporting line through working demos rather than mandates.

Each stage's output is the required input to the next, and the platform enforces it:

```mermaid
flowchart LR
    subgraph DEF["Define"]
        direction TB
        S1["1 PRD and user stories<br/>gate: PRD approval"] --> S2["2 Architecture design"]
        S2 --> S3["3 Monolith or services<br/>gate: architecture<br/>approval"]
        S3 --> S4["4 OpenAPI contract"]
    end
    subgraph BLD["Build and verify"]
        direction TB
        S5["5 Development<br/>Cursor, Claude Code"] --> S6["6 Unit tests<br/>gate: test coverage"]
        S6 --> S7["7 Security scanning<br/>Snyk, Semgrep, Trivy<br/>findings return to 5"]
        S7 --> S8["8 Source publication<br/>gate: merge approval"]
    end
    subgraph SHP["Deploy and release"]
        direction TB
        S9["9 Terraform, FinOps<br/>gate: budget approval"] --> S10["10 Integration and<br/>load tests<br/>gate: UAT approval"]
        S10 --> S11["11 Signed release<br/>promotion, gate:<br/>production approval"]
    end
    DEF --> BLD --> SHP
```

<sub>Security findings and failed integration or load tests loop back to development, so every downstream stage reruns.</sub>

<details>
<summary><b>AppForge architecture and design decisions</b></summary>

<br/>

**Separate the factory from the product.** AppForge runs as a control plane in its own AWS account and pushes signed, approved releases into separate DEV, UAT, and PROD workload accounts through cross account deploy roles that only the release pipeline can assume. The platform that builds software never shares a blast radius with the software it builds.

**Contract and artifact first.** Every stage reads a versioned input manifest and writes an output manifest with SHA-256 hashes to an evidence bucket with S3 Object Lock, so a stage cannot start on an artifact that was never approved, and an auditor can replay any delivery.

**Gates as code.** Each engagement is one Step Functions standard workflow. Human approvals use the `waitForTaskToken` pattern, surfaced to the named approver as a Jira transition or a Teams adaptive card. A rejection routes back to the owning stage with the reviewer's comments attached, and security findings or failed integration tests always return to development so every downstream stage reruns.

**Model router with a two tier cache.** Every agent calls models through one stateless router; IAM denies `bedrock:InvokeModel` to every other role.
- The exact match tier keys on a SHA-256 hash of the normalized prompt, model family, generation parameters, and tenant, so tenants can never read each other's cached answers.
- The semantic tier embeds prompts with Titan Text Embeddings V2 into a Milvus HNSW index partitioned by tenant and model. The similarity threshold starts at 0.92 and is tuned per task type by replaying logged prompts offline, because a loose threshold quietly returns wrong answers.
- Cache keys include the prompt template version, so publishing a new template invalidates stale answers automatically. If a cache is unavailable the router fails open to the model: caching can affect cost, never availability.
- Routing policy lives in AppConfig. Code generation, architecture reasoning, and long context work go to Claude Sonnet; summarization, formatting, and extraction go to Llama.

**Supply chain integrity.** Images are signed at build, SBOMs (Software Bills of Materials) are generated with Syft, and the Kubernetes admission controller rejects any workload whose signature or SBOM attestation is missing.

**Control plane.** EKS across three Availability Zones with Karpenter, Istio mutual TLS, OPA (Open Policy Agent) Gatekeeper, and EKS Pod Identity for per service roles. No public ingress; private API integration and VPC endpoints throughout. The same Terraform modules deploy to AWS commercial and AWS GovCloud (US); only the model catalog, endpoints, and identity provider differ.

**Agents and tools.** The SDLC Agent Engine uses a Strands based orchestrator with A2A (Agent to Agent) handoffs that pass a context reference and version instead of pasted text, so agents cannot silently overwrite each other's work. The Database agent validates schemas and migrations on a disposable Aurora fast clone before a human reviews them. The Agentic AI Factory runs a Master Agent and SRE, network, knowledge, remediation, and FinOps specialists on Bedrock AgentCore Runtime, with four production MCP servers (Knowledge, SRE, Network, Financial) behind AgentCore Gateway and per agent IAM roles.

**Where vibe coding belongs.** Tools such as Emergent, Lovable, v0, and Replit are confined to disposable pre PRD prototypes. Cursor and Claude Code own implementation against the OpenAPI contract, and AI generated Terraform is always reviewed before apply.

**FinOps and operability.** A FinOps governor runs Infracost on every Terraform plan and blocks apply when the monthly estimate exceeds the engagement budget. The router meters model spend by engagement and stage. OpenTelemetry traces cover every agent step, and dashboards track the four DORA metrics plus alarms on gate wait time so stalled approvals are visible.

| Outcome *(reported)* | Result |
|---|---|
| Delivery cycle time | From roughly one quarter to 2 to 3 weeks, about 60% faster |
| Change failure rate | Held under 5% |
| Agent execution latency | About 30% lower with two tier caching |
| Model call avoidance | 40 to 60% of model calls served from cache |
| Supply chain integrity | 100% signed SBOM coverage enforced at admission |

**What was hard:** adoption outside my reporting line (solved with demos and visible wins), speed versus governance on regulated SAP and healthcare workloads (stage gates and policy as code instead of manual reviews), infrastructure drift (Terraform as the single source of truth with continuous drift detection), and non deterministic tool calls (JSON schema validation and contract first development).

</details>

### AI Governance Gateway and model routing

I own the governance framework that every RTS AI solution inherits. It is implemented as a shared, stateless AI gateway so each control is written, tested, and proven to auditors once.

```mermaid
flowchart TB
    subgraph IN["Before the model: classify, redact, authorize"]
        direction LR
        A["Calling solution<br/>with data class"] --> B["1 Preprocessing<br/>PII and PHI redaction,<br/>template check"]
        B --> C["2 Model gateway<br/>Cedar policy, quotas,<br/>routing"]
    end
    subgraph OUT["Model call and response: execute, validate, record"]
        direction LR
        D["3 Model execution<br/>Bedrock in GovCloud,<br/>Azure or Vertex AI,<br/>self hosted vLLM"] --> E["4 Postprocessing<br/>Guardrails, JSON<br/>schema, PII rescan"]
        E --> F[("5 Audit<br/>hash chained records,<br/>Object Lock, Splunk")]
    end
    IN --> OUT
```

<details>
<summary><b>Gateway design details</b></summary>

<br/>

- **Ordered routing, first match wins:** data classification first, then authorization, then quota, then cost and accuracy. Cost optimization can never send confidential, export controlled, or PHI (Protected Health Information) data to a path that is not approved for it. When the caller's classification and the preprocessing classifier disagree, the stricter one wins, and unclassified prompts are treated as confidential.
- **Model paths:** FedRAMP (Federal Risk and Authorization Management Program) authorized Bedrock models in GovCloud as the primary path, Azure OpenAI or Vertex AI at approved impact levels over private connectivity when a customer allows it, and self hosted models with vLLM on EKS GPU nodes as the fallback.
- **Policy and redaction:** Amazon Verified Permissions evaluates Cedar policies on principal, application, model, and data class. Comprehend and Comprehend Medical detect PII (Personally Identifiable Information) and PHI before any prompt reaches a model. Bedrock Guardrails' ApplyGuardrail API checks outputs for any model, including non Bedrock models.
- **Tamper evident audit:** every record holds identity, prompt template version, data classification, the routing rule that matched, tokens, cost, guardrail results, and SHA-256 hashes of prompt and response, chained to the previous record. Records stream to S3 with Object Lock and to Splunk.
- **Fail safe behavior:** provider outages fail over through the fallback rule. If the audit stream is unavailable, the gateway fails closed for regulated data.
- **Compliance alignment:** FIPS endpoints and NIST 800-53 aligned logging in GovCloud; HIPAA eligible services under a BAA (Business Associate Agreement) with minimum necessary prompts enforced by redaction policy.

</details>

### CloudSensAI: AIOps and incident intelligence

CloudSensAI is a streaming system first and an AI system second. It complements existing monitoring tools rather than replacing them, turns a flood of disconnected signals into a single explained incident, and keeps production impacting remediation under human approval. It ships as **HawkAI** for commercial estates and **NimbusMind** for GovCloud, with **Nexus ITSM** adding an agent fleet for supervised ticket resolution, SLA tracking, and automation savings reporting. Its flagship deployment covers a 7,000+ VM SAP and cloud estate.

```mermaid
flowchart TB
    subgraph SRC["1 Collect: existing tools stay in place"]
        direction TB
        A1["Telemetry<br/>OpenTelemetry,<br/>eBPF, Prometheus,<br/>CloudWatch"]
        A2["Logs and APM<br/>Splunk, Datadog,<br/>Dynatrace,<br/>LogicMonitor"]
        A3["SAP<br/>Focused Run,<br/>Solution Manager,<br/>Threat Detection"]
        A4["ITSM and audit<br/>ServiceNow,<br/>CloudTrail"]
    end
    subgraph STR["2 Stream and govern"]
        direction LR
        K["Amazon MSK<br/>replayable<br/>backbone"] --> F["Managed Flink<br/>Unified Data Model,<br/>redaction, enrichment,<br/>dedupe"]
        F --> L[("Iceberg lake,<br/>OpenSearch,<br/>Neptune topology")]
    end
    subgraph ACT["3 Explain and act"]
        direction LR
        ML["Incident intelligence<br/>HDBSCAN clusters,<br/>LSTM correlation,<br/>XGBoost triage"] --> R["Grounded RCA<br/>Bedrock and<br/>Step Functions,<br/>cited evidence"]
        R --> H{{"Human approval,<br/>then ServiceNow<br/>guided remediation"}}
        H -.->|"operator feedback<br/>becomes labels"| ML
    end
    SRC --> STR --> ACT
```

<details>
<summary><b>CloudSensAI architecture and design decisions</b></summary>

<br/>

- **Unified Data Model (UDM):** five core entities (Resource, Signal, Alert, Change, Ticket) keyed by a stable resource ID so they join across tools. Field names follow OpenTelemetry semantic conventions, extended with SAP fields such as SID, client, instance, and component. Records that fail schema validation go to a dead letter topic instead of being dropped, and the streaming backbone retains enough history to replay any job after a mapping fix.
- **Governed before modeled:** classification and redaction run inside the stream processor, so nothing reaches a model without a classification tag.
- **Machine learning, not just LLMs:** HDBSCAN (with a DBSCAN baseline) clusters alerts that describe the same problem; an LSTM (Long Short-Term Memory) sequence model correlates events across VM, storage, network, and SAP components; XGBoost classifies alert patterns, likely false positives, and priority; a separate model recommends the ServiceNow assignment group.
- **Operators are the labelers:** merging or splitting clusters, correcting a classification, and the ticket's resolution code all flow back as training labels. Retraining runs weekly and on detected drift, and a new model replaces the old one only if it beats it on a held out month of data and an ML lead approves it in the model registry.
- **Evidence or nothing:** ticket enrichment is idempotent on the ServiceNow record and update count. The model receives only evidence (alert cluster, topology, log excerpts, similar incidents, runbook passages) and must return structured JSON with a citation for every claim; any output whose citations do not resolve to that evidence is rejected.
- **Agents for follow up:** SRE, network, knowledge, remediation, and historical ticket agents from the Agentic AI Factory handle interactive investigation from the console and ServiceNow.
- **Variants:** HawkAI integrates broadly with commercial tools and model choices; NimbusMind adds GovCloud hosting, tenant isolation, boundary compliant integrations, and FedRAMP authorized or self hosted models.

| Outcome | Result |
|---|---|
| MTTR *(reported)* | ~30 to 40% improvement across a 7,000+ VM environment |
| p99 latency *(reported)* | ~30% improvement |
| Event processing cost *(reported)* | ~20% lower compute cost per million events |
| Alert noise *(design target)* | 30 to 50% fewer duplicate and low value alerts; 25 to 45% false positive suppression |
| Routing and traceability *(design target)* | 70 to 85% assignment accuracy; 90%+ of high priority incidents with a traceable AI evidence bundle |

</details>

### FinIQ: executive financial intelligence

FinIQ gives CFOs, CIOs, and market leaders of an enterprise client one conversational and visual view across CRM, financial, portfolio, and market data. Salesforce Agentforce owns the executive conversation, identity, and CRM context; analytical work is delegated through a versioned task contract to specialist agents on Amazon Bedrock AgentCore; Snowflake stays the analytical source of truth.

<details>
<summary><b>FinIQ architecture and hallucination controls</b></summary>

<br/>

```mermaid
flowchart TB
    SF["Salesforce Agentforce<br/>executive conversation,<br/>identity, CRM, Data 360"]
    SF -->|"versioned task contract<br/>carrying user identity"| CO["FinIQ coordinator on Bedrock AgentCore<br/>API Gateway, EventBridge, SQS, Step Functions"]
    CO --> SP1["Client and market<br/>specialists"]
    CO --> SP2["Financial and portfolio<br/>specialists"]
    SP1 --> DQ[("Snowflake semantic views,<br/>row access policies,<br/>guarded text to SQL")]
    SP2 --> DQ
    SP2 --> CI["Code Interpreter<br/>deterministic calculations"]
    DQ --> V{{"Source, citation and<br/>number validation"}}
    CI --> V
    V --> EV[("Evidence in<br/>DynamoDB and S3")]
    V -.->|"validated answer"| SF
```

- **Separate computing from writing.** An early lesson was that asking a model to calculate and summarize in one step produces unreliable figures. In FinIQ, numbers are computed in code and the model only explains computed values. Market summaries are capped at 250 words and drafted from those values.
- **Guarded text to SQL.** Prompt to SQL runs on a self hosted SQLCoder2 endpoint against semantic view metadata. A SQL guard parses every statement, allows only approved views and read only operations, and adds row limits.
- **Delegation never widens access.** The Salesforce user's identity travels inside the task contract and is enforced again by Snowflake row access policies.
- **Report pipeline at scale.** A quarterly report run is one Step Functions execution with a per market Map state whose concurrency is matched to the warehouse, so batch reporting never starves interactive users. Outputs pass analyst approval, and reasoning traces are kept for audit.

| Outcome *(reported)* | Result |
|---|---|
| Market reporting | About 83 markets on standardized reporting |
| Anomaly detection | Under 24 hours, down from three to four weeks |

</details>

### Helios: AI data center intelligence

Helios is a target architecture for running large AI infrastructure as one system. AI workloads depend on tightly coupled compute, fabric, storage, power, cooling, and scheduling, and monitoring each in isolation misses the cross layer bottlenecks that drive reliability and total cost of ownership.

<details>
<summary><b>Helios target architecture</b></summary>

<br/>

```mermaid
flowchart TB
    subgraph EDGE["Data center edge"]
        direction TB
        G["GPU nodes<br/>NVIDIA DCGM"]
        N["InfiniBand UFM<br/>and RoCE switches"]
        P["Power, UPS, liquid<br/>cooling and DCIM"]
    end
    EDGE -->|"edge OpenTelemetry<br/>collectors over<br/>Direct Connect"| MSK["Amazon MSK<br/>telemetry streams"]
    MSK --> FL["Managed Flink<br/>stream processing"]
    FL --> TS[("Timestream<br/>hot telemetry")]
    FL --> IC[("S3 and Iceberg<br/>history")]
    FL --> AU[("Aurora asset<br/>and vendor data")]
    TS --> SM
    IC --> SM
    AU --> SM["SageMaker models<br/>capacity forecasts,<br/>hardware and fabric<br/>failure prediction,<br/>thermal and power<br/>placement scores"]
    SM --> OP["Helios operator"]
    SM --> UI["Grafana, QuickSight<br/>and Helios agents"]
    OP --> K8["Kubernetes scheduler<br/>PyTorch and vLLM<br/>workloads"]
```

- **Capabilities:** capacity forecasting, predictive hardware and fabric health, congestion analysis, thermal and power aware workload placement, SLA governance, PUE (Power Usage Effectiveness) tracking, and vendor total cost of ownership analysis.
- **Close the loop:** insight should change placement through the scheduler, not stop at a dashboard. Power and cooling headroom are scheduling inputs, not only facility metrics.
- **Validate before scaling:** the design is defined in a full PRD with use cases, epics, KPIs, and risks, and is to be proven in an initial build phase. No measured outcomes are claimed.

</details>

### MedPulse 360: healthcare operations AI

MedPulse 360 coordinates governed AI agents across call center support, preadmission assessment, patient history summarization, clinical information retrieval, and assistive imaging (X-ray, CT, MRI, and ultrasound) for healthcare organizations, across AWS and Google Cloud.

<details>
<summary><b>MedPulse 360 authority model and design decisions</b></summary>

<br/>

| System | Stays authoritative for | What MedPulse does |
|---|---|---|
| EHR | Clinical record | Reads and summarizes through the interoperability layer |
| Pega | Workflow and case state | Supplies intelligence inside the workflow |
| QNXT | Payer administration and transactions | Recommends; QNXT keeps the authoritative transaction |
| PACS | Imaging archive | Assistive reads only; clinicians make the final decision |

- **Scope every PHI touching agent individually.** Each agent runs under its own IAM role, Bedrock Guardrails, role based access, and minimum necessary PHI scope. I rejected a single broad agent with narrow permission checks because it keeps the raw capability to reach PHI and widens the blast radius.
- **Interoperability as its own layer.** A FHIR (Fast Healthcare Interoperability Resources) facade, an HL7 listener, and AWS HealthLake sit between AI services and systems of record, so a new clinical integration changes one layer instead of every agent.
- **Cross cloud orchestration.** AWS Bedrock Agents and Google Vertex AI ADK (Agent Development Kit) are coordinated by one MedPulse orchestration layer, with Comprehend Medical, Transcribe, Amazon Connect, and AWS HealthImaging below the governance layer, never beside it.
- **Assistive by architecture.** Imaging is a triage and second read aid, enforced in the workflow UI, with every final decision routed to a qualified clinician. No claim of autonomous diagnosis or regulatory clearance is made.

</details>

### Sentinel Wiz and Stratum: security posture and fleet lifecycle

Sentinel Wiz brings cloud and Kubernetes posture, vulnerability prioritization, identity and data protection, attack path analysis, and audit evidence into one console. Stratum covers Linux fleet lifecycle, patching, and STIG (Security Technical Implementation Guide) compliance across cloud, on-premises, GovCloud, and air gapped estates.

<details>
<summary><b>Security platform scope</b></summary>

<br/>

- **One prioritized findings queue** across CSPM (cloud security posture), CWPP (workload protection), DSPM (data security posture), infrastructure as code scanning, cloud detection and response, compliance, and OT (operational technology) modules, built on a security knowledge graph that connects accounts, resources, identities, network paths, and findings.
- **Incident management** mapped to MITRE ATT&CK, with an agent fleet for posture monitoring, threat intelligence, risk scoring, remediation planning, and ticket synchronization.
- **Stratum fleet operations:** Amazon Linux 2023, RHEL, Rocky 9, SLES 15, Debian 12, and Ubuntu; rule based host groups by tag, distribution, region, or environment; CVE (Common Vulnerabilities and Exposures) tracking prioritized by KEV (Known Exploited Vulnerabilities) and CVSS scores; DISA STIG hardening from XCCDF benchmarks; and patch sources that include air gapped disaster recovery bundles.
- **Remediate through change control:** patch plans move through approval and maintenance windows, execution is validated, and a posture recheck produces audit evidence before a finding is closed.

</details>

### Also in the portfolio I lead

| Solution | What it does | Stage |
|---|---|---|
| **Halo** | Agentic SAP AMS (Application Management Services) support for runtime errors, authorizations, ABAP, and reporting | Active program |
| **Aura (with Atlas)** | AI migration control tower for SAP ECC to S/4HANA programs | Discovery used in live projects |
| **Cygnus** | Governed digital workforce of ERP agents for finance and operations | Active program |
| **Invoice Assistant** | End to end invoice ingestion, extraction, deterministic validation against SAP master data, and SAP posting | Built, client deployable |
| **Call Center Operations** | Agent assist, conversation intelligence, and post call automation | Active program |
| **Talent Assist** | AI sourcing, screening, and structured evaluation for recruiting | Active program |

---

## Earlier platforms

<details>
<summary><b>AWS, 2019 to 2025: MarketNavigator, MAESTRO and MOSS, and Responsible AI governance</b></summary>

<br/>

**Director of AI/ML Engineering, AWS Partner Advantage and Marketplace Insights** (promoted to Director in March 2022; previously Senior Software Development Manager). I led engineering organizations across Marketplace AI and Analytics and Marketplace Core Services: AI and machine learning, distributed systems, data engineering, search and discovery, and API platforms.

**MarketNavigator: generative AI product discovery.** Conversational discovery and recommendation for AWS Marketplace buyers. Buyer intent enters through Amazon Lex and catalog search; hybrid dense and sparse retrieval over Kendra and OpenSearch grounds a Bedrock and Titan model layer with prompt and policy controls; model customization and RAG (Retrieval-Augmented Generation) shape relevance; and legal and third party data constraints are enforced inside the recommendation path itself. Design targets were sub 100 millisecond search responses and conversational responses within a few seconds, with feedback and model evaluation closing the loop.

**MAESTRO, later MOSS: AI enabled operational support.** As single threaded owner I built a 28 engineer cross functional team in Seattle and Vancouver. The first generation used Sentence-BERT embeddings with Elasticsearch semantic retrieval, a fine tuned BERT model on SageMaker for context aware guidance, and EventBridge, Lambda, and Lex for the engineer workflow. I then led its modernization into MOSS with Titan embeddings, Kendra, OpenSearch, and Titan generation. Result *(reported)*: about 30% faster ticket resolution while maintaining SLA performance as ticket volume grew.

**Human in the loop customer experience.** An assistive generative AI experience connecting Marketplace buyers with sales agents and technical account managers, using generative AI for intent classification, sentiment analysis, and interaction summaries.

**Responsible AI.** I served on the Responsible AI Governance Review Board, reviewing ML systems with product, legal, security, and compliance partners for transparency, bias, fairness, privacy, and regulatory alignment.

</details>

<details>
<summary><b>Pfizer, 2016 to 2019: LiSRA (later VOX) life sciences MLOps platform</b></summary>

<br/>

**Senior Engineering Manager, MLOps.** I led the design, development, and deployment of LiSRA, a cloud ML platform for drug discovery research, and the multidisciplinary ML engineering team that built it.

- Argo Workflows and MLflow orchestrated the lifecycle from data preparation through training, evaluation, lineage, and controlled deployment.
- A model registry organized the way researchers think (by pathogen type, drug class, and subclass) turned past work into a starting point for new experiments.
- Elastic Azure ML and Kubernetes compute handled bursty research demand, with GPU, FPGA, and Graphcore IPU options for large experiments, across Random Forest, XGBoost, deep and graph neural networks, transformers, and H2O.ai AutoML.
- Fairness and performance evaluation, plus privacy safeguards for clinical trial data, were part of the platform rather than an afterthought.

Results *(reported)*: 99.99% uptime while absorbing a ~400% traffic surge, and p99 latency reduced from 200 ms to 90 ms without additional operational overhead.

</details>

<details>
<summary><b>Cision, 2012 to 2016, and Hewlett Packard (HP), 2007 to 2012</b></summary>

<br/>

**Senior Machine Learning Engineer, Cision.** I built Semantic Article Insights for PR Newswire: multi model NLP tagging and search on Azure, real-time stream processing with Spark Streaming and Kafka, sentiment analysis (VADER, BERT), topic modeling (LDA, NMF, K-Means), Structural Equation Modeling for causal analysis, and Bayesian optimization for model tuning. I also refactored legacy MapReduce ETL jobs into Spark. The work raised client retention by 15% and PR coverage analysis by 26%.

**Software Development Engineer, Hewlett Packard (HP).** I built and maintained Washington State's K-12 State Longitudinal Data System: Informatica PowerCenter ETL (Extract, Transform, Load) into OLAP databases, data modeling with ERwin, Tableau and BIDS reporting, and Java and JSP applications used by state agencies, districts, and schools.

</details>

---

## How I lead

| Leadership practice | How I apply it |
|---|---|
| **Strategy connected to architecture** | I translate customer needs, workload requirements, industry trends, and operating data into product architectures, vendor decisions, investment priorities, and multiyear roadmaps. |
| **Platforms over projects** | Reusable standards such as AppForge and LaunchPad let 8 to 10 pods adopt agentic engineering the same governed way. I spread them through working demos and measured results, not mandates. |
| **Clear ownership** | Single threaded ownership for products, as I practiced it with MAESTRO and MOSS at AWS, so decisions do not wait on me. |
| **People first** | Hiring deliberately (60+ hires as an Amazon Bar Raiser), developing managers, coaching directly, and planning succession early, so the team keeps getting stronger whether or not I am in the room. |
| **Operating rhythm** | Budget stewardship, roadmap and delivery reviews, operational readiness, incident response, and DORA and FinOps metrics that make progress visible to executives. |
| **Responsible by design** | Governance, security, and evidence designed into the platform from the first sprint, not added as a final review gate. |

---

## Hands-on open source work

### [Prologis Financial Assistant](https://github.com/AbhishekReddy4391/Prologis_Financial_Assistant) and its [Databricks edition](https://github.com/AbhishekReddy4391/Prologis_Databricks_AI_Assistant)

An end-to-end, multi-cloud AI financial assistant for a public industrial REIT (Real Estate Investment Trust) that I designed and built hands-on.

```mermaid
flowchart TB
    U(["Executive user"]) --> S["Streamlit web app"]
    S --> M["SageMaker endpoints<br/>regression and<br/>classification"]
    S --> A["Vertex AI Gemini agent<br/>function calling"]
    A --> P[("Supabase<br/>Postgres")]
    A --> E["SEC EDGAR<br/>XBRL facts"]
    A --> D[("Databricks SQL<br/>and Genie")]
    A --> B["Bedrock<br/>Claude Haiku"]
```

- **Agent:** Gemini on Vertex AI with function calling (the primitive under the Vertex AI Agent Development Kit), with the model name externalized so it can change without a code release.
- **Data:** Postgres on Supabase for properties and financials, SEC (Securities and Exchange Commission) EDGAR XBRL data for authoritative company metrics, and in the Databricks edition a Delta table on a Serverless SQL Warehouse queried by the agent's `query_databricks` tool and through a Genie space for natural language to SQL.
- **Machine learning:** scikit-learn pipelines trained in notebooks and deployed to SageMaker real-time endpoints. A Random Forest regressor reaches R² 0.80 on California Housing; a class balanced logistic regression reaches 0.82 recall on the imbalanced UCI Bank Marketing dataset, a deliberate recall over precision trade-off explained in the repository.
- **Summarization:** Claude Haiku on Amazon Bedrock, giving one application across three clouds.

<sub>Independent demonstration projects built on public SEC data, open datasets, and synthetic records. They are not affiliated with or endorsed by Prologis.</sub>

---

## Technical toolkit

| Area | Tools and practices |
|---|---|
| **Agentic AI** | LangGraph, Strands Agents, Amazon Bedrock Agents and Flows, Bedrock AgentCore (Runtime, Gateway, Identity, Memory), Vertex AI ADK, Salesforce Agentforce, MCP, A2A, structured task contracts |
| **Generative AI and retrieval** | Claude (Sonnet, Haiku), Llama, Titan, Nova, Gemini, Bedrock Knowledge Bases and Guardrails, OpenSearch Serverless vectors, Kendra, Milvus, Pinecone, hybrid dense and sparse retrieval, RAG, fine tuning, guarded text to SQL |
| **Machine learning** | XGBoost, HDBSCAN and DBSCAN, LSTM, Random Forest, logistic regression, Sentence-BERT, BERT fine tuning, LDA and NMF topic modeling, Bayesian optimization, Structural Equation Modeling |
| **MLOps and LLMOps** | SageMaker (Pipelines, Model Registry, Model Monitor, Feature Store, real-time and async endpoints), MLflow, Argo Workflows, Azure ML, H2O.ai AutoML, Evidently AI, model routing, semantic caching, token metering, evaluation |
| **AI infrastructure and HPC** | GPU clusters, NVIDIA DCGM, InfiniBand and RoCE fabrics, RDMA, PyTorch and vLLM, distributed training and inference, Karpenter, capacity forecasting, power and thermal aware placement, DCIM, liquid cooling, TCO analysis |
| **Data and streaming** | Amazon MSK and Kafka, Managed Flink, Spark and Spark Streaming, Apache Iceberg, Glue, Athena, Snowflake, Redshift, Databricks, Aurora PostgreSQL, DynamoDB, Neptune, Timestream, FHIR and HL7, HealthLake |
| **Cloud and platform** | AWS (commercial and GovCloud), Google Cloud, Azure, Terraform and Terragrunt, EKS, Istio, FluxCD GitOps, GitHub Actions, GitLab CI, CodePipeline, Step Functions, EventBridge, OpenTelemetry, Prometheus, Grafana, CloudWatch |
| **Security and governance** | Bedrock Guardrails, Amazon Verified Permissions (Cedar), OPA Gatekeeper, least privilege IAM, KMS, mutual TLS, Snyk, Semgrep, Trivy, OWASP ZAP, signed images and SBOMs, STIG and XCCDF, CVE and KEV prioritization, MITRE ATT&CK, FedRAMP and HIPAA alignment |
| **Enterprise systems** | ServiceNow, SAP (Focused Run, Solution Manager, ECC, S/4HANA), Salesforce, Pega, Amazon Connect, Jira, GitLab |
| **Languages** | Python, SQL, Java, C#, C++, JavaScript and TypeScript, R |

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Amazon Bedrock](https://img.shields.io/badge/Amazon_Bedrock-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Microsoft Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Apache Flink](https://img.shields.io/badge/Apache_Flink-E6526F?style=flat-square&logo=apacheflink&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white)
![NVIDIA](https://img.shields.io/badge/NVIDIA-76B900?style=flat-square&logo=nvidia&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-425CC7?style=flat-square&logo=opentelemetry&logoColor=white)
![Salesforce](https://img.shields.io/badge/Salesforce-00A1E0?style=flat-square&logo=salesforce&logoColor=white)
![SAP](https://img.shields.io/badge/SAP-0FAAFF?style=flat-square&logo=sap&logoColor=white)

---

## Education, certifications and research

| Degree | Institution |
|---|---|
| **Ph.D., Data Science** | Leiden University, Netherlands |
| **MBA, Information Systems Management** | Durham University Business School, United Kingdom |
| **M.S., Computer Science** | Northern Illinois University, United States |

**Doctoral research:** speech signal feature extraction and modeling, using Mel Frequency Cepstral Coefficients (MFCC) with Hidden Markov Models and Discrete Fourier Transform methods to minimize boundary discontinuities.

**Certifications:** CISSP (Certified Information Systems Security Professional) · CISM (Certified Information Security Manager) · AWS Certified Solutions Architect, Professional · PMP (Project Management Professional) · CompTIA Security+ · IBM Certified Data Science Professional · IBM Certified Cybersecurity Compliance Administration

**Writing:** technical perspectives on [Medium](https://abhishek-reddy.medium.com), and a CIO Review interview, *Modernizing Enterprise IT with AI*.

---

## Let's connect

I am always glad to talk about governed agentic AI, AI infrastructure, and building engineering organizations that ship with both speed and discipline. The best places to reach me are [LinkedIn](https://www.linkedin.com/in/abhishekreddy4391) and my [portfolio](https://abhishek-reddy-portfolio.web.app), which has full case studies for the platforms above.

<details>
<summary><sub>Glossary of acronyms used on this page</sub></summary>

<br/>

| Term | Meaning |
|---|---|
| A2A | Agent to Agent protocol for handing tasks between agents |
| ABAP | Advanced Business Application Programming, SAP's programming language |
| AIOps | AI for IT Operations |
| CSPM, CWPP, DSPM | Cloud Security, Cloud Workload Protection, and Data Security Posture Management |
| DCGM, UFM | NVIDIA Data Center GPU Manager; NVIDIA Unified Fabric Manager for InfiniBand |
| DCIM | Data Center Infrastructure Management |
| DORA metrics | Deployment frequency, lead time for changes, change failure rate, and time to restore service |
| HNSW | Hierarchical Navigable Small World, an approximate nearest neighbor index for vector search |
| KEV, CVSS | Known Exploited Vulnerabilities catalog; Common Vulnerability Scoring System |
| MCP | Model Context Protocol, an open standard for connecting agents to tools and data |
| MSK | Amazon Managed Streaming for Apache Kafka |
| PACS, QNXT | Picture Archiving and Communication System; a payer administration platform |
| PRD | Product Requirements Document |
| RoCE, RDMA | RDMA over Converged Ethernet; Remote Direct Memory Access |
| SBOM | Software Bill of Materials |
| STIG, XCCDF | Security Technical Implementation Guide; Extensible Configuration Checklist Description Format |

</details>
