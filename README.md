<div align="center">

# Abhishek U Pai

**AI Engineer · Agentic Systems · Cloud-Native ML & Full-Stack**

B.Tech Computer Science & Engineering (Artificial Intelligence) student building production RAG systems, multi-agent workflows, Kubernetes-native ML tooling, and full-stack applications.

<p>
  <a href="https://github.com/ABHISHEKUPAI">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
  <a href="https://www.linkedin.com/in/abhishek-u-pai/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:abhishekupai6055@gmail.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

</div>

---

## About Me

I focus on engineering practical AI and software systems from **architecture → implementation → evaluation → deployment**. My work spans open-source cloud-native AI infrastructure, retrieval-augmented generation (RAG), multi-agent orchestration, and full-stack product engineering.

- **Open Source & Cloud-Native AI**: Contributing to Kubeflow ecosystems across RAG ingestion pipelines, MCP tooling, and Kubernetes dataset cache initializers.
- **Applied AI & Agentic Systems**: Designing stateful multi-agent architectures, hybrid dense + sparse retrieval, context compression, and evaluation/observability pipelines.
- **Full-Stack & Backend Engineering**: Shipping typed APIs, real-time WebSocket services, relational database migrations, and modern React/Next.js interfaces.

---

## Open Source Contributions

### Kubeflow Docs Agent — [`kubeflow/docs-agent`](https://github.com/kubeflow/docs-agent)

Contributed across the RAG ingestion pipeline, MCP server context compressor, embedding configuration, and documentation:

- **Contextual Chunk Retrieval**: Implemented document and section breadcrumb enrichment, sentinel-delimited chunking, code-fence re-wrapping, and Markdown table header retention across the canonical RAG v4 ingestion and citation pipeline (`canonical_rag_ingest.py`, `citations.py`, `milvus_store.py`, `incremental-pipeline.py`).
- **Structure-Preserving Context Compressor**: Updated the MCP server compressor (`compressor.py`) to preserve Markdown headings, lists, quote boundaries, code fences, and multi-row tables under separator-aware character budgets, backed by unit tests.
- **TEI Embeddings & KFP Configuration**: Parameterized Text Embeddings Inference (`max_tei_chars`) limits and BGE query-prefix configuration across Kubeflow Pipelines (KFP) components, Helm charts, ConfigMaps, and Terraform; modernized docs for the Flo assistant, FastMCP tools, and Milvus defaults.

`Python` `FastMCP` `Milvus` `Kubeflow Pipelines` `TEI` `Helm` `Terraform` `Pytest`

---

### Kubeflow Trainer — [`kubeflow/trainer`](https://github.com/kubeflow/trainer)

Contributed reliability and idempotency improvements to the dataset cache initializer:

- **Idempotent `LeaderWorkerSet` Creation**: Hardened `pkg/initializers/dataset/cache.py` against Kubernetes `409 AlreadyExists` conflicts on retries by validating owner UIDs, spec parity, and parsed Kubernetes resource quantity comparisons (`parse_quantity`), with comprehensive unit test coverage.

`Python` `Kubernetes` `LeaderWorkerSet` `Pytest`

---

## Featured Projects

### AgentPay — [`ABHISHEKUPAI/agentpay`](https://github.com/ABHISHEKUPAI/agentpay)
**Agentic Commerce & Gated Payment Engine**

An AI-powered shopping and payment system enabling intelligent agents to navigate multi-merchant catalogs, optimize basket recommendations under budget constraints, trigger policy-bounded cart recovery, and enforce gated, HMAC-verified checkout execution.

`Agentic AI` `LLMs` `Next.js` `FastAPI` `E-Commerce` `Payments`

---

### Silicon Architect — [`ABHISHEKUPAI/ZeroOne-amFOSS-`](https://github.com/ABHISHEKUPAI/ZeroOne-amFOSS-)
**AI-Powered Semiconductor Engineering Platform**

A multi-agent engineering platform exploring how specialized AI agents can coordinate and automate stages of the semiconductor design and hardware engineering workflow.

`Multi-Agent Systems` `Agentic AI` `LLMs` `Automation` `Full-Stack`

---

## Technical Skills

### AI, Machine Learning & Computer Vision
<p>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white" alt="Scikit-Learn" />
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy" />
  <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas" />
  <img src="https://img.shields.io/badge/PyMC-181717?style=flat-square" alt="PyMC" />
  <img src="https://img.shields.io/badge/PyTensor-181717?style=flat-square" alt="PyTensor" />
</p>

`Supervised & Unsupervised ML` · `Computer Vision` · `Speech-to-Text (Whisper)` · `Feature Engineering` · `Cross-Validation & Model Evaluation` · `Exploratory Data Analysis`

### Generative AI, RAG & Agentic Systems
<p>
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square" alt="LangGraph" />
  <img src="https://img.shields.io/badge/MCP_/_FastMCP-111827?style=flat-square" alt="MCP / FastMCP" />
  <img src="https://img.shields.io/badge/Milvus-00A1EA?style=flat-square" alt="Milvus" />
  <img src="https://img.shields.io/badge/OpenTelemetry-000000?style=flat-square&logo=opentelemetry&logoColor=white" alt="OpenTelemetry" />
  <img src="https://img.shields.io/badge/Langfuse-111827?style=flat-square" alt="Langfuse" />
  <img src="https://img.shields.io/badge/LiteLLM-412991?style=flat-square" alt="LiteLLM" />
</p>

`Multi-Agent Orchestration` · `Hybrid Retrieval (Dense + BM25)` · `Cross-Encoder Reranking` · `Context Compression` · `Text Embeddings Inference (TEI)` · `Agent Evaluation & OTLP Tracing`

### Cloud, MLOps & Infrastructure
<p>
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes" />
  <img src="https://img.shields.io/badge/Kubeflow-0F52BA?style=flat-square" alt="Kubeflow" />
  <img src="https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white" alt="Helm" />
  <img src="https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white" alt="Terraform" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="Google Cloud" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" />
</p>

### Backend, Databases & Testing
<p>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy" />
  <img src="https://img.shields.io/badge/Alembic-111827?style=flat-square" alt="Alembic" />
  <img src="https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white" alt="Pydantic" />
  <img src="https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="Pytest" />
  <img src="https://img.shields.io/badge/Ruff-D7FF64?style=flat-square&logo=ruff&logoColor=black" alt="Ruff" />
</p>

`REST APIs` · `WebSockets` · `Schema Migrations` · `Rate Limiting & Auth (JWT)` · `Static Typing (Mypy)` · `Unit & Integration Testing`

### Languages & Frontend
<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black" alt="C" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white" alt="SQL" />
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite" />
</p>

---

## Experience & Continuous Learning

- **Google Cloud — Data Analysis**: Hands-on training in cloud-based data workflows, exploratory data analysis, transformation pipelines, and analytical visualization—forming the foundation for my work across ML and production AI engineering.
- **Hackathons & Rapid Prototyping**: Building end-to-end AI, agentic automation, and full-stack products under real-world constraints.

<div align="center">
  <sub>Build → Measure → Refine → Ship</sub>
</div>
