# InfraGuidAI

**Cloud Infrastructure & Delivery Pipelines — an AI-powered DevOps & Platform-Engineering assistant running on Amazon EKS, provisioned end-to-end with Terraform and delivered through GitOps.**

InfraGuidAI answers infrastructure questions, generates Terraform from approved internal standards, walks engineers through runbooks, and surfaces incident history — all grounded in a curated knowledge base instead of model hallucination. Alongside the chat product, it ships an autonomous **Kubernetes Log Intelligence Agent**: an event-driven Lambda that investigates pod-log anomalies after deployments and emails the on-call engineer a root-cause analysis with a proposed fix.

| | |
|---|---|
| **AWS Account** | 901607650789 |
| **Primary region** | us-east-1 (Multi-AZ: us-east-1a + us-east-1b) |
| **DR region** | ap-south-1 (passive) |
| **EKS cluster** | `infraguidai-prod` (Kubernetes 1.30) |
| **Domain** | nutritrack360.in |

This repository (`infraguid-docs`) is the documentation hub. The platform is split across five repositories described below.

---

## Table of contents

- [Repository separation of concerns](#repository-separation-of-concerns)
- [Workloads](#workloads)
- [Application architecture](#application-architecture)
- [The RAG pipeline](#the-rag-pipeline)
- [Knowledge base](#knowledge-base)
- [Compute — Amazon EKS](#compute--amazon-eks)
- [Network topology](#network-topology)
- [Data layer](#data-layer)
- [Identity & access](#identity--access)
- [Security & encryption](#security--encryption)
- [Containerization](#containerization)
- [Infrastructure as Code](#infrastructure-as-code-infraguid-iac)
- [GitOps with ArgoCD](#gitops-with-argocd)
- [CI/CD pipelines](#cicd-pipelines)
- [Observability & log intelligence](#observability--log-intelligence)
- [Resilience & disaster recovery](#resilience--disaster-recovery)
- [FinOps](#finops)
- [Running locally](#running-locally)
- [Configuration](#configuration)
- [Infrastructure principles](#infrastructure-principles)

---

## Repository separation of concerns

| Repository | Responsibility |
|---|---|
| **infraguid-iac** | Terraform (IaC) — all AWS infrastructure across 15 modules. |
| **infraguid-argocd** | GitOps source of truth — ArgoCD app-of-apps + a Helm chart per workload. |
| **infraguid-microservices** | Application code — the services, Dockerfiles, the Lambda agent, the shared library, the knowledge base, and service-level CI workflows. |
| **infraguid-workflows** | Reusable CI building blocks — shared GitHub Actions (`_sast`, `_sca`, `_docker-build`, `_docker-publish`, `_version-check`, `_tag`, `_cd`, `_notify`, `_pr-comment`, `_lint`). |
| **infraguid-docs** | This documentation hub. |

---

## Workloads

Five containerized workloads run as pods on EKS (all in the `infraguid` namespace), plus a serverless Lambda agent. **Every service — including the frontend — is a Kubernetes Deployment.**

| Workload | Runtime | Role | Datastore / AI |
|---|---|---|---|
| **chat-service** | FastAPI :8000 | Public entry: auth, chat sessions, documents, admin | PostgreSQL + Redis |
| **agent-service** | FastAPI :8001 | LangGraph ReAct DevOps agent | Amazon Bedrock (Nova Pro) |
| **rag-service** | FastAPI :8002 | Retrieval-augmented generation | pgvector + Bedrock (Titan) |
| **ingestion-service** | FastAPI :8003 | DB schema owner + SQS consumer | RDS + S3 + SQS |
| **frontend** | nginx :80 | Static SPA (chat, login/signup, admin), served from a pod | — |
| **log-intel-lambda** | Lambda (serverless) | K8s log anomaly → LangGraph → SNS | Bedrock Nova Pro |

Redis also runs in-cluster (deployed as its own ArgoCD application) on port 6379 for sessions and cache. All services share a common Python library (`infraguid_common`) for configuration, secrets loading, the Postgres/pgvector store, Redis sessions, the Bedrock client, structured logging, and inter-service HTTP.

---

## Application architecture

```
        Route 53 ──▶ CloudFront (CDN, ACM/TLS 1.2+, HSTS) ──▶ Network Load Balancer (HTTPS)
                                                                        │
                                                                        ▼
┌──────────────────────────────── EKS cluster: infraguidai-prod ───────────────────────────────┐
│                                  Envoy Gateway (GatewayClass)                                   │
│                                                                                                │
│  namespace: infraguid                                                                          │
│   ┌──────────┐   ┌──────────────┐   REST  ┌──────────────┐  REST  ┌──────────────┐            │
│   │ frontend │──▶│ chat-service │───────▶ │ agent-service│──────▶ │  rag-service │            │
│   │ nginx:80 │   │ FastAPI:8000 │         │ FastAPI:8001 │        │ FastAPI:8002 │            │
│   └──────────┘   └──────┬───────┘         │ LangGraph    │        │ RAG pipeline │            │
│                         │ session         │ ReAct        │        └──────┬───────┘            │
│                         ▼                 └──────────────┘               │ similarity        │
│                     ┌───────┐                                            ▼  search           │
│                     │ Redis │                            ┌──────────────────────────┐        │
│                     │ :6379 │              ┌────────────▶│ PostgreSQL + pgvector     │        │
│                     └───────┘              │             │ (RDS, pg16 :5432)         │        │
│   ┌──────────────────┐   SQS job    ┌──────┴──────────┐  └──────────────────────────┘        │
│   │ ingestion-service│◀─────────────│ POST /ingest    │                                       │
│   │  (SQS worker)    │              └─────────────────┘                                       │
│   └──────────────────┘                                                                        │
│                                                                                               │
│  Pods ──▶ Fluent Bit (DaemonSet) ──▶ CloudWatch Logs ──▶ subscription filter ──▶ Lambda       │
└───────────────────────────────────────────────────────────────────│──────────────────────────┘
                                                                     ▼
   AWS managed: Bedrock (Nova Pro + Titan) · Cognito · S3 · SQS/DLQ │  Log Intelligence Agent
                Secrets Manager · KMS                               ▼  (LangGraph ReAct, Bedrock)
                                                          SNS ──▶ on-call admin email
```

### Request flow

1. The browser loads the **frontend** pod (nginx) and calls **chat-service** (`POST /api/chat`).
2. **chat-service** validates the Cognito JWT, resolves/creates a Redis session, loads recent history (last ~12 messages), and calls **agent-service**.
3. The **LangGraph ReAct agent** (Bedrock Nova Pro) reasons and calls tools (`search_knowledge_base`, `generate_terraform`, `list_document_catalog`, `lookup_runbook`); knowledge tools fan out to **rag-service**.
4. **rag-service** embeds the query with Titan, runs a similarity search over **pgvector**, and grounds the answer.
5. The answer, sources, tools used, and reasoning trace return to the browser; the turn is written back to the Redis session.

Document ingestion runs asynchronously: `ingestion-service` enqueues a job on **SQS**, its worker consumes the job, loads docs from **S3**, chunks and embeds them with Titan, and upserts vectors into pgvector. Failed jobs land in a **dead-letter queue**.

---

## The RAG pipeline

- **Chunking** — Markdown documents are split into overlapping chunks (default 1000 chars / 200 overlap).
- **Embeddings** — chunks are embedded with **Amazon Titan Text Embeddings V2** (`amazon.titan-embed-text-v2:0`) via Bedrock.
- **Vector store** — embeddings live in **PostgreSQL with the `pgvector` extension**; the embedding column is `Vector(1024)`, co-located with document and ingestion metadata in RDS.
- **Retrieval** — cosine similarity over pgvector, top-k (default 5), with source attribution returned to the caller.
- **Generation** — a grounded prompt is built from retrieved chunks and answered by Bedrock.

Conversation sessions and recent history are kept in **Redis** with a TTL (refreshed on every message; idle sessions expire).

---

## Knowledge base

Source documents live in `infraguid-microservices/knowledge-base/`, grouped by domain, each with a JSON metadata sidecar:

- `company/` — company profile, service catalog
- `security/` — security standards
- `aws/` — VPC, IAM, CloudFront, and Bedrock guides
- `platform/` — Terraform standards, AWS provider guide, module catalog, reference architectures, architecture standards, cost optimization, platform engineering handbook
- `operations/` — deployment runbook, incident-response SOP, production incident history, client-engagement lifecycle
- `metadata/` — one JSON file per document

In production the documents are synced to S3; the ingestion-service reads, chunks, embeds, and loads pgvector. The admin console exposes document inventory, chunk counts, and a chunk explorer.

---

## Compute — Amazon EKS

| | |
|---|---|
| Cluster | `infraguidai-prod` |
| Kubernetes | 1.30 |
| Node type | t3.large (2 vCPU, 8 GB), Amazon Linux 2 EKS-optimised |
| Node group | Managed (`infraguidai-prod-ng`) |
| Sizing | desired 2 / min 2 / max 6 |
| Control plane | AWS-managed, KMS-encrypted secrets |
| API endpoint | Restricted to authorised CIDR blocks |
| OIDC provider | Enabled (IRSA federation) |
| Namespaces | `kube-system` · `infraguid` · `argocd` · `monitoring` · `amazon-cloudwatch` |

**Cluster add-ons (ArgoCD-managed):** AWS Load Balancer Controller (IRSA), cluster-autoscaler v9.37.0, metrics-server, Envoy Gateway v1.4.0, Fluent Bit, kube-prometheus-stack, kubernetes-event-exporter, AWS EBS CSI Driver.

**Autoscaling:** a pending pod triggers an ASG scale-out; a CloudWatch alarm fires when node-group CPU ≥ 80% for 2 periods and notifies the admin via SNS on ALARM/OK transitions. Max 6 nodes caps runaway cost.

---

## Network topology

VPC `10.0.0.0/16` across two availability zones (us-east-1a, us-east-1b), with three subnet tiers per AZ:

- **Public** — NAT Gateway + Internet Gateway egress; the NLB lives here.
- **Private** — EKS worker nodes and the Envoy Gateway.
- **Isolated** — RDS PostgreSQL, with **no route to the internet**.

**Security groups:** ALB/NLB SG accepts 443/80 from the internet; node SG accepts traffic only from the gateway on app ports; RDS SG accepts 5432 only from the EKS node security group.

**Egress & HA:** private subnets egress via NAT (one NAT Gateway per AZ — no single point of failure); isolated subnets have no IGW route.

**VPC endpoints:** S3 Gateway endpoint (avoids NAT cost) plus interface endpoints for ECR, KMS, and Secrets Manager.

---

## Data layer

**RDS PostgreSQL + pgvector**
- PostgreSQL 16, `db.t3.micro`, 20 GB gp2
- `pgvector` extension for embedding storage
- KMS CMK encryption (`infraguidai-rds-key`)
- Multi-AZ optional (standby in us-east-1b)
- 7-day automated backup retention; optional cross-region backup → ap-south-1
- Deletion protection enabled by default

**Redis (in-cluster)** — deployed as an ArgoCD app, port 6379, sessions + cache for chat-service; ephemeral and in-memory (no EFS).

**Amazon SQS** — `infraguidai-ingestion-queue` + `infraguidai-ingestion-dlq`, KMS server-side encryption; consumed by the ingestion-service worker.

**Amazon S3 buckets** — `infraguidai-documents-<acct>` (uploaded docs + metadata), `infraguidai-knowledge-base-<acct>` (chunked knowledge), `infraguidai-tfstate-901607650789` (Terraform state), `infraguidai-artifacts-<acct>` (CI plan artifacts). All versioned, KMS-encrypted, no public access; optional cross-region replication to ap-south-1.

**Secrets Manager** — `rds-credentials`, `cognito-secrets`, `app-secrets`; KMS-encrypted, loaded into pods at startup and rotated independently of application restarts.

---

## Identity & access

**IRSA — per-workload pod identity.** The EKS OIDC provider federates to AWS STS (`AssumeRoleWithWebIdentity`); each Kubernetes service account is annotated with an IAM role ARN, and pods receive short-lived credentials. There is no broad node-level instance profile. Roles provisioned:

- `infraguidai-prod-app-irsa` — Bedrock, S3, SQS, Secrets
- `infraguidai-prod-alb-controller-irsa` — ALB/NLB API
- `infraguidai-prod-fluent-bit-irsa` — CloudWatch Logs write
- `infraguidai-prod-ebs-csi-irsa` — EBS volume management
- `infraguidai-prod-cluster-autoscaler-irsa` — ASG scaling

**Cognito — end-user auth.** User pool `infraguidai-users` with an app client for the SPA; chat-service validates the JWT on every request. Groups: `admin` / `user`; MFA optional. Cognito IDs are stored in Secrets Manager.

**GitHub OIDC — keyless pipelines.** GitHub Actions assume AWS roles via OIDC federation — no static `AWS_ACCESS_KEY_ID` in GitHub. The Terraform pipeline assumes `infraguidai-tf-deploy-role`; the app pipeline assumes `infraguidai-ecr-push-role`. Trust policies are scoped to repo + workflow path, and every assume-role is logged in CloudTrail.

---

## Security & encryption

Defence in depth, mostly enforced as code:

| Control | Scope |
|---|---|
| KMS customer-managed keys | EKS secrets, RDS, S3, ECR, SQS, Secrets Manager |
| DR KMS mirror key | Replicated CMK in ap-south-1 for failover decryption |
| IRSA / OIDC | Per-pod least-privilege IAM; no node instance profile |
| GitHub OIDC | Keyless pipeline auth, no static AWS credentials |
| Multi-stage Dockerfiles | Non-root runtime user |
| Trivy IaC scan | HIGH/CRITICAL gate on every Terraform PR |
| Trivy image scan | Container image scan on every app PR build |
| SonarCloud SAST | Static-analysis quality gate (PR) |
| Snyk SCA | Dependency vulnerability gate (CRITICAL blocks PR) |
| NetworkPolicy | Per-service deny-all-default policies in every Helm chart |
| EKS API endpoint | Restricted to authorised CIDR blocks |
| ECR | Scan-on-push + immutable tags |
| S3 | SSE-KMS + Block Public Access on all buckets |
| RDS | Deletion protection enabled by default |

---

## Containerization

Every Python service uses a **multi-stage Dockerfile** on `python:3.12-slim`: a `builder` stage creates a virtualenv and installs the shared library + service requirements, and a slim `runtime` stage copies the venv and runs as a **non-root user** (`appuser`, uid/gid 1001). Each image exposes its service port and starts `uvicorn`.

---

## Infrastructure as Code (`infraguid-iac`)

A single root module composes **15 modules**:

| Module | Provisions |
|---|---|
| `vpc` | VPC, subnets, IGW, NAT, security groups |
| `kms` | CMKs (EKS, RDS, S3, ECR, SQS, Secrets Manager) — also instantiated for the DR region via a provider alias |
| `s3` | docs + knowledge-base + artifacts + state buckets |
| `cognito` | user pool + app client |
| `rds` | PostgreSQL 16 + pgvector, backups |
| `sqs` | ingestion queue + DLQ (KMS) |
| `secrets` | Secrets Manager (RDS, Cognito, app) |
| `ecr` | KMS-encrypted repo per service |
| `eks` | cluster, node group, OIDC provider |
| `irsa` | OIDC-federated IAM roles |
| `dns` | Route 53 records + ACM certificate |
| `frontend` | CloudFront distribution + origin |
| `sns` | alerts topic → admin email |
| `cloudwatch` | log groups + metric alarms |
| `log-intel-lambda` | event-driven anomaly Lambda |

**State backend:** S3 bucket `infraguidai-tfstate-901607650789` with native S3 locking (`use_lockfile = true`), SSE-KMS, and versioning — no DynamoDB lock table needed. Providers: `hashicorp/aws ~> 5.0`, with a DR-region alias.

Copy `terraform.tfvars.example` to `terraform.tfvars` (gitignored) and fill in account, region, domain, and sizing before `terraform apply`.

---

## GitOps with ArgoCD

`infraguid-argocd` is the cluster's single source of truth. ArgoCD watches `main` and reconciles state with an **app-of-apps** pattern, with `prune` and `selfHeal` enabled so drift is corrected within seconds.

```
argocd-apps/
├── app-of-apps.yaml      # root Application → syncs apps/ and infra/
├── projects/             # ArgoCD AppProject
├── apps/                 # one Application per microservice
├── infra/                # cluster add-ons (ALB controller, autoscaler, metrics-server,
│                         #   kube-prometheus-stack, fluent-bit, redis, envoy-gateway,
│                         #   event-exporter, …)
├── infrastructure/       # bootstrap (namespace, RBAC, SAs), redis, gateway, monitoring
└── microservices/        # Helm charts per service (deployment, service, HPA, NetworkPolicy)
```

After `terraform apply`, the Terraform outputs (ECR registry, IRSA role ARNs, VPC id, ACM cert, Cognito ids, bucket names) are substituted into the manifests in place of `CHANGE_ME` placeholders.

---

## CI/CD pipelines

Two independent pipelines, each fronted by GitHub OIDC. **CI never runs `kubectl` — a Git commit to `infraguid-argocd` is the deployment trigger.**

### Pipeline 1 — Infrastructure (Terraform)

`fmt → validate → Trivy IaC → plan (+Infracost) → human approval → apply`. State lives in S3 with native locking; the plan is posted to the PR, a manual approval gate guards prod, and apply runs only after merge.

### Pipeline 2 — Application CI/CD + GitOps

Each service workflow calls the reusable workflows in `infraguid-workflows`:

- **Pull request → validate only:** SAST (SonarCloud) → SCA (Snyk) → image build + Trivy scan → a summary PR comment. Critical findings trigger a Brevo email notification. **Nothing is published.**
- **Merge to `main` → nothing runs** (no push trigger by design).
- **`workflow_dispatch` → the only publish path:** version guard → publish image to ECR → push git tag → `_cd.yml` bumps the image tag in the matching `infraguid-argocd` Helm `values.yaml` and opens a **deploy PR** (`branch: deploy/<svc>-vX.Y.Z`, `label: deploy`).

### GitOps handoff

A human reviews and merges the deploy PR. ArgoCD detects the `values.yaml` change, auto-syncs, pulls the new image from ECR, and performs a zero-downtime rolling update on EKS.

---

## Observability & log intelligence

**Observability stack:** kube-prometheus-stack (Prometheus + Grafana), metrics-server (HPA metrics), Fluent Bit DaemonSet (pod logs → CloudWatch), kubernetes-event-exporter (K8s events → CloudWatch), CloudWatch log group `/infraguid/prod/pod-logs`, and the `infraguidai-alerts` SNS topic → admin email.

**Log Intelligence Agent (CS-02, serverless):**
- **Trigger:** a CloudWatch Logs subscription filter matching anomaly keywords in pod logs — it runs only on an anomaly, never on the request path.
- **Runtime:** a LangGraph ReAct agent on Bedrock (`amazon.nova-pro-v1:0` via `ChatBedrockConverse`).
- **Tools (all read-only):** CloudWatch logs & metrics, Kubernetes API (describe/get/list, via an EKS access entry → `log-intel-readers` RBAC), and ArgoCD deployment correlation.
- **Output:** a typed `IncidentReport` → SNS → email with root cause and a suggested fix.
- **It never mutates the cluster** — remediation is always proposed for a human to approve. It runs in private subnets with an egress-only SG.

---

## Resilience & disaster recovery

**Primary (us-east-1):** EKS node group spans both AZs; RDS Multi-AZ failover < 60s; one NAT Gateway per AZ; the load balancer spans both AZs and health-checks targets; ArgoCD self-heals drift; CloudWatch alarms + SNS notify on threshold; 7-day RDS snapshot retention; S3 versioning on all buckets.

**DR (ap-south-1, passive):**

| Component | Mechanism |
|---|---|
| S3 | Cross-region replication to ap-south-1 replica buckets |
| RDS | Cross-region backup replication |
| KMS | Mirror CMK (kms DR instantiation) |
| RTO/RPO | RTO hours; RPO = backup interval |
| Activation | Manual — spin up EKS + restore from snapshot |
| Scope | Data plane only — no active ap-south-1 cluster |

---

## FinOps

`infraguid-iac/main.tf` computes a transparent `cost_breakdown` as Terraform locals so the run-rate is visible before apply, and **Infracost** posts the cost delta on every PR.

| Line item | Est./month |
|---|---|
| EKS control plane | $73 |
| EKS worker nodes (2 × t3.large) | $121 |
| RDS (db.t3.micro, 20 GB, single-AZ) | $13 |
| NAT gateways (2 AZs) | $66 |
| ALB/NLB | ~$16 |
| ECR | ~$5 |
| S3 | ~$3 |
| KMS (~8 CMKs) | ~$8 |
| Secrets Manager (~10 secrets) | ~$4 |
| Route 53 | ~$1 |
| CloudFront (optional) | ~$0 |
| **Total (baseline)** | **~$310/month** |

---

## Running locally

Everything except AWS-managed services runs from `docker-compose` in `infraguid-microservices`:

```bash
cd infraguid-microservices
cp .env.example .env          # fill in AWS creds / Bedrock access for local dev
docker compose up --build
./scripts/seed_ingest.sh      # seed the knowledge base once the stack is up
```

| Service | URL |
|---|---|
| Frontend | http://localhost:3000 |
| chat-service (API + docs) | http://localhost:8000 · /api/docs |
| agent-service | http://localhost:8001 |
| rag-service | http://localhost:8002 |
| ingestion-service | http://localhost:8003 |

Postgres (pgvector) and Redis run as containers; the five services build from their Dockerfiles. To run a single service outside compose: `pip install -r requirements.txt && uvicorn app.main:app --reload`.

---

## Configuration

Configuration is environment-driven (`.env.example` documents every variable):

- **Secrets** — set `AWS_SECRET_NAME` in production and the app loads `POSTGRES_URI`, `COGNITO_*`, and other sensitive values from Secrets Manager at startup; locally, set values directly in `.env`.
- **Sessions** — `SESSION_TTL_SECONDS` (default 7200) controls Redis session lifetime.
- **Ingestion** — set `SQS_INGESTION_QUEUE_URL` for async ingestion; leave empty for synchronous local ingestion.
- **RAG** — `CHUNK_SIZE`, `CHUNK_OVERLAP`, `RAG_TOP_K`.
- **Bedrock** — `BEDROCK_CHAT_MODEL_ID`, `BEDROCK_EMBEDDING_MODEL_ID`.
- **Service discovery** — `AGENT_SERVICE_URL`, `RAG_SERVICE_URL`, `INGESTION_SERVICE_URL` (Kubernetes service DNS in-cluster, localhost ports locally).

---

## Infrastructure principles

1. **IaC everything** — zero click-ops; all 15 modules in `infraguid-iac`, destroy and rebuild in minutes.
2. **GitOps single source** — `infraguid-argocd` is the cluster's desired state; sustained drift is impossible.
3. **OIDC keyless pipelines** — no `AWS_ACCESS_KEY_ID` in GitHub; short-lived, per-job-scoped tokens with full CloudTrail audit.
4. **Secure by default** — KMS on every data store, NetworkPolicies in every Helm chart, CRITICAL gates block merge.
5. **Multi-region DR** — S3 CRR, RDS cross-region backup, mirrored KMS key, passive failover to ap-south-1.
6. **FinOps in code** — `cost_breakdown` Terraform output + Infracost on every PR; no cost surprise goes unreviewed.

---

*InfraGuidAI — built to make platform engineering self-service, grounded, and observable.*
