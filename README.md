# Nadia Rodgers

Systems Engineer building distributed backend systems and decision pipelines for AI and data-driven workflows.

## What I work on
- Event-driven backend systems on AWS (Lambda, SQS)
- Evaluation and ranking systems for model and system selection
- AI agent orchestration and RAG-based workflows
- Backend services designed for reliability and real-world usage

## 🚀 Flagship Systems & Automation Platforms

### 🛠️ Agentic GitOps Telemetry Harness | [Repository](https://github.com/NadiaR96/gitops-telemetry-harness)
An autonomous, self-healing infrastructure automation platform built natively inside the Linux kernel to bridge event-driven network gates with generative AI remediation loops.
*   **Polyglot Systems Plumbing**: Structured an asynchronous network ingress gateway in **Ruby 3.4** utilizing cryptographic token verification (`X-Hub-Signature-256`) and decoupled background process spawning (`Process.detach`) to eliminate inter-process subshell pipe deadlocks under peak traffic.
*   **High-Velocity Data Streaming**: Compiled a performance-critical **Go machine binary** to execute microsecond-array parsing of repository configurations, streaming structured JSON error telemetry straight to native standard error (`stderr`) file descriptors.
*   **Agentic Orchestration & GitOps Lifecycle**: Integrated advanced AI orchestration graphs in **Python 3.12** via the Google GenAI SDK, commanding **Gemini 3.5 Flash** models to write, test, and patch Terraform HCL code blocks on disk before executing automated, native Bash Git lifecycle tracking routines under conventional commit standards.
*   **Defensive Test Matrix**: Fortified across all three application layers with dedicated multi-language unit test suites (**RSpec, Go Testing, Pytest**) validating cryptographic boundaries, data parsing streams, and exception fallbacks.

### 📊 LLM Evaluation Platform | [Repository](https://github.com/NadiaR96/llm-evaluation-platform)
A constraint-aware LLM evaluation, benchmarking, and decision-support control plane built with **FastAPI**, **Next.js (TypeScript)**, and **Hugging Face Transformers**.
*   **Multi-Objective Bounded Scoring**: Built an evaluation engine computing lexical (`BLEU`, `ROUGE`), semantic (`BERTScore`), and groundedness (`faithfulness`, `hallucination`) signals across five bounded `[0, 1]` utility strategies (`balanced`, `quality`, `cost_aware`, `latency_aware`, `rag`).
*   **Confidence-Gated Recommendations & Drift Monitoring**: Implemented reliability guardrails that surface structured failure-mode diagnostics (`LOW_SEPARATION`, `HIGH_VARIANCE`, `INSUFFICIENT_DATA`) and explicitly abstain when evidence is weak, paired with sliding-window live degradation tracking.
*   **Contract-Driven Control Room**: Engineered a typed Next.js + TypeScript web interface generated from FastAPI OpenAPI schemas with dynamic model registry CRUD (`GET`/`POST`/`DELETE /models`) and 107+ CI-verified unit tests.

### 🧹 Agent-GC: Memory-Bounded Task Governance Engine | [Repository](https://github.com/NadiaR96/agent-gc)
A lightweight, configuration-driven CLI governance engine that audits and reaps stale AI agent workflows while strictly enforcing a strict **15MB process memory delta ceiling (Δ RSS)** per task execution.
*   **Non-Intrusive Governance Boundaries**: Built runtime middleware decorators (`@enforce_governance_boundary`) wrapping agent execution loops to isolate heap allocation footprints without coupling resource limits to core business logic.
*   **OS-Level Memory & Zombie Process Auditing**: Utilized `psutil` kernel interfaces to sample live Resident Set Size (RSS), trigger forced cyclic garbage collection (`gc.collect`) when thresholds breach, and reap orphaned child subshells.
*   **Contract-Driven Task Ingestion**: Enforced strict schema validation via **Typer** and **Pydantic** (`ttl_days`, run metadata, ownership contracts) backed by an automated **Pytest** verification matrix.
  
## Other Work
- **Agent Orchestration & Evaluation Framework**  
  Built to explore how agent workflows can be executed and evaluated consistently rather than treated as one-off runs  

- **Multi-Tenant AI Platform**  
  RAG-based system with authentication and modular orchestration layers  

- **RAG Analytics System**  
  Reworked an existing analytics system into a more structured pipeline with AI integration in mind  

## Approach
I tend to focus on systems where:
- decisions need to be made under constraints (not just outputs generated)
- behaviour needs to be consistent and explainable
- the system is expected to run in production, not just as a demo

## Tech

**Cloud & Infrastructure:**
AWS (Lambda, SQS, DocumentDB, CloudWatch, Lex, Connect) | DevOps & Security (Terraform, HashiCorp Vault, SonarQube, Jenkins, GitHub Actions, env0, CDKTF)

**Backend & AI Systems:**
Python | FastAPI | Go | Ruby | Node.js | Java | Google ADK | Hugging Face

**Frontend, Tooling & UI:**
TypeScript | React | Next.js | Streamlit
