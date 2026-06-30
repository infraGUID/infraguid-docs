# InfraGuidAI

**An AI-powered DevOps & Platform-Engineering assistant — a retrieval-augmented, multi-agent chat platform running on AWS EKS, provisioned end-to-end with Terraform and delivered through GitOps.**

InfraGuidAI answers infrastructure questions, generates Terraform from approved internal standards, walks engineers through runbooks, and surfaces incident history — all grounded in a curated knowledge base instead of model hallucination. On top of the chat product, the platform ships an autonomous **Kubernetes Log Intelligence Agent** that investigates pod-log anomalies after every deployment and emails the on-call engineer a root-cause analysis with a proposed fix.

This repository (`infraguid-docs`) is the documentation hub for the whole system. The platform itself is split across five sibling repositories described below.

---

## Table of contents

- [What it does](#what-it-does)
- [System architecture](#system-architecture)
- [Repository map](#repository-map)
- [Microservices](#microservices)
- [The RAG pipeline](#the-rag-pipeline)
- [Knowledge base](#knowledge-base)
- [Log Intelligence Agent (CS-02)](#log-intelligence-agent-cs-02)
- [Cloud infrastructure (Terraform)](#cloud-infrastructure-terraform)
- [GitOps with ArgoCD](#gitops-with-argocd)
- [CI/CD](#cicd)
- [Tech stack](#tech-stack)
- [Running locally](#running-locally)
- [Configuration](#configuration)
- [Deploying to AWS](#deploying-to-aws)
- [Security model](#security-model)
- [Cost](#cost)

---

## What it does

- **Grounded Q&A** over an internal knowledge base of AWS guides, Terraform standards, security policies, platform handbooks, and operational runbooks.
- **Terraform generation** that pulls from an approved module catalog and reference architectures rather than inventing resources.
- **A ReAct DevOps agent** that decides which tools to call (knowledge-base search, runbook lookup, Terraform generation, document catalog) and chains them to answer multi-step questions.
- **Conversation sessions** with short-lived history kept in Redis — no chat content is ever persisted to long-term storage.
- **Authentication** via Amazon Cognito, with an admin console for document and user management.
- **Autonomous log triage**: an event-driven Lambda agent investigates Kubernetes anomalies and proposes (never applies) remediations to a human.

---

## System architecture

```
                                   ┌──────────────────────────────┐
                                   │            Browser            │
                                   │   static frontend (nginx)     │
                                   └───────────────┬──────────────┘
                                                   │ HTTPS (ALB / Gateway API)
                                                   ▼
┌───────────────────────────────────────────────────────────────────────────────┐
│                              EKS cluster (private)                              │
│                                                                                 │
│   ┌──────────────┐   REST   ┌──────────────┐   REST   ┌──────────────┐          │
│   │ chat-service │────────▶ │ agent-service│────────▶ │  rag-service │          │
│   │ (public API) │          │ (ReAct/LLM)  │          │ (retrieval)  │          │
│   └──────┬───────┘          └──────────────┘          └──────┬───────┘          │
│          │ session                                           │ pgvector         │
│          ▼                                                   ▼                  │
│      ┌───────┐                                        ┌──────────────┐          │
│      │ Redis │                            ┌──────────▶│  PostgreSQL  │          │
│      └───────┘                            │           │ (RDS+pgvector)│         │
│                                           │           └──────────────┘          │
│   ┌──────────────────┐   SQS job   ┌──────┴───────────┐                         │
│   │ ingestion-service│◀────────────│  ingestion API   │                         │
│   │   (SQS worker)   │             └──────────────────┘                         │
│   └──────────────────┘                                                          │
│                                                                                 │
│   Pods ──▶ Fluent Bit ──▶ CloudWatch Logs ──▶ subscription filter ──▶ Lambda    │
└──────────────────────────────────────────────────────────────│────────────────┘
                                                                ▼
                                                  ┌───────────────────────────┐
                                                  │  Log Intelligence Agent    │
                                                  │  (LangGraph ReAct, Bedrock) │
                                                  │  → SNS → on-call email      │
                                                  └───────────────────────────┘

   Bedrock (LLM + embeddings)   ·   Cognito (auth)   ·   S3 (docs)   ·   KMS   ·   Secrets Manager
```

Every service shares a common Python library (`infraguid_common`) for configuration, secrets loading, the Postgres/pgvector store, Redis sessions, the Bedrock client, structured logging, and inter-service HTTP.

---

## Repository map

The platform is intentionally split into five repositories, each with a single responsibility:

| Repository | Responsibility |
|---|---|
| **infraguid-microservices** | All application code — the five microservices, the Lambda agent, the shared library, the knowledge base, and `docker-compose` for local dev. |
| **infraguid-iac** | Terraform that provisions the entire AWS footprint (VPC, EKS, RDS, S3, Cognito, ECR, KMS, Secrets, SQS, SNS, CloudWatch, CloudFront, the Lambda agent). |
| **infraguid-argocd** | GitOps source of truth: ArgoCD `Application`s and Helm charts that reconcile the cluster to `main`. |
| **infraguid-workflows** | Reusable GitHub Actions workflows (SAST, SCA, build, publish, tag, CD, notify) called by every service pipeline. |
| **infraguid-docs** | This documentation hub. |

---

## Microservices

All services are **FastAPI** apps (except the static frontend) and talk to each other over synchronous REST inside the cluster.

| Service | Port | Role |
|---|---|---|
| **chat-service** | 8000 | Public entry point. Auth (Cognito), chat sessions, document references, admin operations. Owns the Redis-backed session store; delegates all reasoning to the agent-service. |
| **agent-service** | 8001 | LangGraph **ReAct agent** over Amazon Bedrock. Exposes LangChain tools (`search_knowledge_base`, `generate_terraform`, `list_document_catalog`, `lookup_runbook`) and returns the answer plus a full reasoning trace and sources. |
| **rag-service** | 8002 | Retrieval-augmented generation. Embeds the query, retrieves the most relevant chunks from `pgvector`, builds a grounded prompt, and generates the answer via Bedrock. |
| **ingestion-service** | 8003 | Owns the database schema (creates tables + the `pgvector` extension on startup). Runs an SQS consumer alongside the API to process document-ingestion jobs asynchronously. |
| **frontend** | 80 | Static HTML/CSS/JS client served by nginx — chat UI, login/signup, and an admin console. |

### Request flow

1. The browser calls `chat-service` (`POST /api/chat`).
2. `chat-service` resolves/creates a Redis session, loads recent history, and calls `agent-service`.
3. The **ReAct agent** reasons and calls tools; knowledge tools fan out to `rag-service`.
4. `rag-service` embeds the query, pulls the top-k chunks from `pgvector`, and grounds the response.
5. The answer, sources, tools used, and reasoning trace flow back to the browser; the turn is appended to the Redis session (with a TTL — never to durable storage).

---

## The RAG pipeline

- **Chunking** — every Markdown document is split into overlapping chunks (default 1000 chars / 200 overlap).
- **Embeddings** — chunks are embedded with **Amazon Titan Text Embeddings V2** (`amazon.titan-embed-text-v2:0`, 1024 dimensions) via Bedrock.
- **Vector store** — embeddings live in **PostgreSQL with the `pgvector` extension** (`Vector(1024)`), co-located with document and ingestion metadata in RDS.
- **Retrieval** — cosine similarity over `pgvector`, top-k (default 5), with source attribution returned to the caller.
- **Generation** — a grounded prompt is built from retrieved chunks and answered by a Bedrock chat model.

> Conversation history is **Redis-only** with a TTL. The schema deliberately has no `ChatSession`/`ChatMessage` tables — message content is never written to long-term storage.

---

## Knowledge base

The source documents live in `infraguid-microservices/knowledge-base/`, grouped by domain, each with a JSON metadata sidecar:

- `company/` — company profile, service catalog
- `security/` — security standards
- `aws/` — VPC, IAM, CloudFront, and Bedrock guides
- `platform/` — Terraform standards, AWS provider guide, module catalog, reference architectures, architecture standards, cost optimization, platform engineering handbook
- `operations/` — deployment runbook, incident-response SOP, production incident history, client-engagement lifecycle
- `metadata/` — one JSON file per document

In production the documents are synced to S3; the ingestion-service reads them, chunks, embeds, and loads `pgvector`.

---

## Log Intelligence Agent (CS-02)

An event-triggered AWS **Lambda** (not an in-cluster service) that analyzes Kubernetes pod-log anomalies after deployments and notifies the on-call engineer over SNS. It is a **LangGraph ReAct agent** running on Bedrock (Amazon Nova Pro via `ChatBedrockConverse`).

```
Pods → Fluent Bit (DaemonSet) → CloudWatch Logs (/infraguid/prod/pod-logs)
     → subscription filter (anomaly pattern) → Lambda
     → ReAct agent ──tools──▶ CloudWatch logs / K8s API / metrics / ArgoCD
     → typed IncidentReport → SNS → on-call email (root cause + suggested action)
```

- Runs **only** when a matching anomaly line is logged — it never sits on the request path.
- All of its tools are **read-only** (`search_pod_logs`, `k8s_get_pod`, `k8s_list_events`, `k8s_list_pods`, `k8s_describe_node`, `get_metric`, `get_argocd_history`). The agent **proposes** remediation for a human to approve; it never mutates the cluster.
- Detects a curated ~30-signature set across image, container-config, scheduling/capacity, volume, node/eviction, network/CNI, probe, and app-level failures.
- Dependencies (`langgraph`, `langchain-core`, `langchain-aws`, `pydantic`) ship as a **Lambda layer** built with Linux wheels by Terraform; `boto3` comes from the runtime.

Provisioned by `infraguid-iac/modules/log-intel-lambda`.

---

## Cloud infrastructure (Terraform)

`infraguid-iac` provisions the full production footprint in `us-east-1` with an S3-backed, lock-enabled remote state and a DR region. Every module is independently composed in `main.tf`:

| Module | Provisions |
|---|---|
| `vpc` | VPC, public/private/isolated subnets, NAT, security groups |
| `eks` | EKS cluster + managed node group, OIDC provider, EBS CSI add-on |
| `rds` | PostgreSQL (pgvector) in isolated subnets, KMS-encrypted, optional Multi-AZ + cross-region backup replication |
| `cognito` | User pool + app client for authentication |
| `s3` | Document, knowledge-base, and Lambda-artifact buckets (optional cross-region replication) |
| `ecr` | One repository per service |
| `kms` | Customer-managed keys (primary + DR) |
| `secrets` | Secrets Manager entry consumed by the apps at startup |
| `sqs` | Ingestion queue + DLQ |
| `sns` | Alert topic for CloudWatch + the Log Intelligence Agent |
| `cloudwatch` | Alarms and dashboards |
| `irsa` | IAM Roles for Service Accounts (app role, ALB controller, Fluent Bit, EBS CSI) |
| `dns` | Route 53 records + ACM certificate |
| `frontend` | Optional CloudFront distribution |
| `log-intel-lambda` | The CS-02 agent: Lambda, layer, EKS access entry, subscription filter |

Copy `terraform.tfvars.example` to `terraform.tfvars` (gitignored) and fill in account, region, domain, and sizing before `terraform apply`.

---

## GitOps with ArgoCD

`infraguid-argocd` is the cluster's source of truth. ArgoCD watches `main` and reconciles state with an **app-of-apps** pattern:

```
argocd-apps/
├── app-of-apps.yaml      # root Application → syncs apps/ and infra/
├── projects/             # ArgoCD AppProject
├── apps/                 # one Application per microservice
├── infra/                # cluster add-ons (ALB controller, autoscaler,
│                         #   metrics-server, kube-prometheus-stack, fluent-bit,
│                         #   redis, envoy-gateway, event-exporter, …)
├── infrastructure/       # bootstrap (namespace, RBAC, SA), redis, gateway, monitoring
└── microservices/        # Helm charts for each service (deployment, service,
                          #   HPA, NetworkPolicy)
```

After `terraform apply`, the Terraform outputs (ECR registry, IRSA role ARNs, VPC id, ACM cert, Cognito ids, bucket names) are substituted into the manifests in place of `CHANGE_ME` placeholders.

---

## CI/CD

Each service has its own workflow (e.g. `chat-service.yml`) that calls the **reusable workflows** in `infraguid-workflows`. The pipeline is deliberately split between validation and release:

- **Pull request → validate only:** SAST (SonarCloud) → SCA (Snyk) → image build + Trivy scan → a summary PR comment. Critical findings trigger an email notification. **Nothing is published.**
- **Merge to `main` → nothing runs** (no push trigger by design).
- **`workflow_dispatch` → the only path that publishes:** version guard → the same validation → push image to ECR → push a git tag → trigger CD (ArgoCD sync).

Reusable workflows: `_sast`, `_sca`, `_docker-build`, `_docker-publish`, `_version-check`, `_tag`, `_cd`, `_notify`, `_pr-comment`, `_lint`.

---

## Tech stack

- **Languages:** Python 3 (FastAPI services + Lambda), HTML/CSS/JS (frontend)
- **AI / LLM:** Amazon Bedrock — Titan Text Embeddings V2, a chat model for RAG, Amazon Nova Pro for the log agent; LangChain + LangGraph (ReAct)
- **Data:** PostgreSQL + `pgvector` (RDS), Redis (sessions)
- **Async:** SQS (ingestion jobs), SNS (alerts)
- **Cloud:** AWS EKS, ECR, S3, Cognito, KMS, Secrets Manager, CloudWatch, Lambda, CloudFront, Route 53
- **Infra & delivery:** Terraform, ArgoCD (GitOps), Helm, GitHub Actions, Docker, nginx, Fluent Bit
- **Security tooling:** SonarCloud (SAST), Snyk (SCA), Trivy (image scanning)

---

## Running locally

Everything except AWS-managed services runs from `docker-compose` in `infraguid-microservices`. Postgres (pgvector) and Redis are containers; the five services are built from their Dockerfiles.

```bash
cd infraguid-microservices
cp .env.example .env          # fill in AWS creds / Bedrock access for local dev
docker compose up --build
```

| Service | URL |
|---|---|
| Frontend | http://localhost:3000 |
| chat-service (API + docs) | http://localhost:8000 / http://localhost:8000/api/docs |
| agent-service | http://localhost:8001 |
| rag-service | http://localhost:8002 |
| ingestion-service | http://localhost:8003 |

Seed the knowledge base once the stack is up:

```bash
./scripts/seed_ingest.sh
```

To run a single service outside compose:

```bash
cd services/chat-service
pip install -r requirements.txt
uvicorn app.main:app --reload
```

---

## Configuration

Configuration is environment-driven (`.env.example` documents every variable). Highlights:

- **Secrets** — set `AWS_SECRET_NAME` in production and the app loads `POSTGRES_URI`, `COGNITO_*`, and other sensitive values from Secrets Manager at startup. Locally, leave it empty and set values directly in `.env`.
- **Sessions** — `SESSION_TTL_SECONDS` (default 7200) controls Redis session lifetime; refreshed on every message.
- **Ingestion** — set `SQS_INGESTION_QUEUE_URL` for async ingestion; leave empty for synchronous local ingestion.
- **RAG** — `CHUNK_SIZE`, `CHUNK_OVERLAP`, `RAG_TOP_K`.
- **Bedrock** — `BEDROCK_CHAT_MODEL_ID`, `BEDROCK_EMBEDDING_MODEL_ID`.
- **Service discovery** — `AGENT_SERVICE_URL`, `RAG_SERVICE_URL`, `INGESTION_SERVICE_URL` (Kubernetes service DNS in-cluster, localhost ports locally).

---

## Deploying to AWS

High-level order:

1. **Provision infra** — `cd infraguid-iac && terraform init && terraform apply` (after filling `terraform.tfvars`).
2. **Bootstrap the cluster** — apply the ArgoCD bootstrap manifests (namespace, RBAC, service accounts) from `infraguid-argocd`.
3. **Wire outputs** — substitute Terraform outputs into the ArgoCD manifests (`CHANGE_ME` → real ARNs/ids/buckets).
4. **Publish images** — run each service's `workflow_dispatch` with a release version; CI builds, scans, pushes to ECR, tags, and triggers CD.
5. **Reconcile** — ArgoCD's app-of-apps syncs the add-ons and microservices to the cluster.

---

## Security model

- **Least privilege** via IRSA — each workload assumes a scoped IAM role; no static cloud credentials in the cluster.
- **Encryption everywhere** — KMS customer-managed keys for RDS, S3, SQS, SNS, and Secrets Manager.
- **No secret sprawl** — sensitive config is pulled from Secrets Manager at runtime; `terraform.tfvars` and `.env` are gitignored.
- **Network isolation** — RDS lives in isolated subnets reachable only from the EKS node security group; NetworkPolicies constrain pod-to-pod traffic.
- **Read-only autonomy** — the Log Intelligence Agent can investigate but never mutate; remediation always needs human approval.
- **No durable chat history** — conversations exist only in Redis with a TTL.
- **Shift-left scanning** — SAST, SCA, and image scanning gate every pull request; publishing is a separate, deliberate action.

---

## Cost

`infraguid-iac/main.tf` computes a transparent monthly cost estimate (EKS control plane + workers, RDS, NAT, ALB, ECR, S3, KMS, Secrets Manager, Route 53) as Terraform locals, so the rough run-rate is visible before apply and scales with node count, RDS sizing, and AZ count.

---

*InfraGuidAI — built to make platform engineering self-service, grounded, and observable.*
