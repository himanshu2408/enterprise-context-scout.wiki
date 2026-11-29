# Production Deployment, Enterprise Compose & Day-2 Operations / DR

Enterprise Context Scout runs identically across **single-host Docker Compose**, **Google Cloud GKE** (keyless Workload Identity primary reference), **AWS EKS**, **Azure AKS**, and **air-gapped on-prem Kubernetes**.

---

## 1. Single-Host Enterprise Stack (`docker-compose.enterprise.yml`)

The enterprise Compose file launches the hardened production topology:
- **`postgres`** (`pgvector/pgvector:pg17`)
- **`redis`** (`redis:7.4-alpine`, non-root `65532:65532`, read-only rootfs, password-protected)
- **`zoekt`** (`sourcegraph/zoekt-webserver`, non-root `65532:65532`, read-only rootfs)
- **`vllm`** (`vllm/vllm-openai:v0.34.0`, offline HF cache mount, `--enable-lora --max-lora-rank 32 --structured-outputs-config.backend xgrammar --enable-prefix-caching`)
- **`db-migrate`** (one-shot Alembic upgrade `0001`–`0024` via `--from-postgres-env`; runtime pods **never** receive `SCOUT_DB_ADMIN_URL`)
- **`api`**, **`worker`**, **`adapter-sidecar`**, and **`webui`** (all non-root `uid=65532`, `< 2.0 GiB` slim images)
- Optional **`minio`** (`--profile minio`) for local `s3://` object storage.

### Required Environment Variables (Fail-Closed by Design)

Create a secure `.env.enterprise` (never commit):
```dotenv
POSTGRES_ADMIN_PASSWORD=replace-with-strong-admin-password
POSTGRES_APP_PASSWORD=replace-with-strong-app-password
REDIS_PASSWORD=replace-with-strong-redis-password
SCOUT_AUTH_HMAC_SECRET=replace-with-at-least-32-character-cryptographic-secret
MINIO_ROOT_USER=scout_minio_admin
MINIO_ROOT_PASSWORD=replace-with-strong-minio-password
```

Validate and launch:
```bash
docker compose -f docker-compose.enterprise.yml --env-file .env.enterprise config --quiet
docker compose -f docker-compose.enterprise.yml --env-file .env.enterprise --profile minio up -d --build
```

Run the automated **41-check 4-container + headless Chromium CDP live stack smoke test** (`Nginx -> Uvicorn -> Redis 7.4 -> PG17`):
```bash
uv run python scripts/smoke_e2e_live_stack.py
```

---

## 2. Multi-Cloud & Air-Gapped Kubernetes Deployment

| Platform | Terraform Module | Helm Values | Key Security & Storage Primitives |
| :--- | :--- | :--- | :--- |
| **Google Cloud GKE** *(Primary Reference)* | [`deploy/terraform/gcp-gke/`](https://github.com/himanshu2408/enterprise-context-scout/tree/main/deploy/terraform/gcp-gke) | [`values-gcp-gke.yaml`](https://github.com/himanshu2408/enterprise-context-scout/blob/main/deploy/helm/context-scout/values-gcp-gke.yaml) | Keyless GKE Workload Identity (`0` SA keys), Cloud SQL PG17 over Private Service Connect (`autoIamAuthn`), Memorystore Redis, CMEK GCS (`gs://`), Cloud Armor, Cloud IAP (`ES256`), optional keyless Vertex AI handoff |
| **AWS EKS** | [`deploy/terraform/aws-eks/`](https://github.com/himanshu2408/enterprise-context-scout/tree/main/deploy/terraform/aws-eks) | [`values.yaml`](https://github.com/himanshu2408/enterprise-context-scout/blob/main/deploy/helm/context-scout/values.yaml) | IRSA keyless IAM, `s3://` object store, KEDA worker scaling, `vllm-statefulset` + `AdapterSyncSidecar` |
| **Azure AKS** | [`deploy/terraform/azure-aks/`](https://github.com/himanshu2408/enterprise-context-scout/tree/main/deploy/terraform/azure-aks) | [`values.yaml`](https://github.com/himanshu2408/enterprise-context-scout/blob/main/deploy/helm/context-scout/values.yaml) | Azure Workload Identity, private networking, `NetworkPolicies` |
| **On-Prem / Air-Gapped K8s** | [`deploy/terraform/onprem-k8s/`](https://github.com/himanshu2408/enterprise-context-scout/tree/main/deploy/terraform/onprem-k8s) | [`values.yaml`](https://github.com/himanshu2408/enterprise-context-scout/blob/main/deploy/helm/context-scout/values.yaml) | MinIO/S3, Cosign-verified `AdapterSyncSidecar`, offline HF cache PVC, zero internet egress |

Validate all Helm charts, all 4 Terraform modules, and generate a CycloneDX `1.6` AI-BOM (`539` components):
```bash
make iac-verify
```

---

## 3. Day-2 Operations & Disaster Recovery CLI Runbooks

### Background Indexing Worker (`PostgreSQL SKIP LOCKED`)
```bash
uv run context-scout worker --poll-interval 1.0 --max-idle-backoff 5.0
# Or drain a single task in a CronJob/smoke check:
uv run context-scout worker --once
```

### Database Schema Migrations (`Squawk`-Safe Alembic `0001`–`0024`)
```bash
uv run context-scout db upgrade --revision head
# Rollback one revision:
uv run context-scout db downgrade --revision -1
# Lint all forward revisions against PostgreSQL 17 lock safety:
uv run python -m context_scout.db.migrations_runner --lint-squawk
# Audit 23/23 FORCE RLS & NOBYPASSRLS directly against pg_class/pg_roles:
uv run python .agents/skills/rls-pgtap-audit/scripts/check_rls_catalog.py
```

### Air-Gapped Bundle Creation & Import
```bash
# On staging host (creates manifest.json + archive):
bash deploy/airgap/create_airgap_bundle.sh /path/to/repo /tmp/scout_bundle.tar.gz

# Inside air-gapped VPC (verifies, scrubs secrets, indexes under FORCE RLS):
uv run context-scout import-bundle \
  --domain-id code_architecture_scout \
  --bundle-path /tmp/scout_bundle.tar.gz \
  --allowed-scope public_eng
```

### `<60s` Multi-Store Secret & Artifact Purge
Deletes a leaked file, commit, blob, Confluence page, Jira issue, or object-store key across **PostgreSQL 17**, derived **repo wiki / overlays / AST symbols**, **permission caches**, **Zoekt shards (`{tenant_id}::{repo_name}`)**, and **GCS/S3** with post-purge residue verification:
```bash
uv run context-scout purge-artifact \
  --domain-id code_architecture_scout \
  --repo-name payments-api \
  --file-path config/leaked_secret.yaml \
  --allowed-scope admin:purge
```

### Post-PITR Disaster Recovery Reconciliation (`StateReconciler`)
After restoring PostgreSQL 17 via Point-in-Time Recovery (PITR), heal cross-store watermark drift across PostgreSQL, Zoekt, and GCS/S3 (and optionally prune orphaned LoRA weights):
```bash
uv run context-scout reconcile-state \
  --domain-id code_architecture_scout \
  --prune-orphan-objects
```

### 10-Dimension Longitudinal Baseline & SLA Gate
Track quality, security, latency, concurrency, FinOps, footprint, DR, empirical M7 `rsLoRA`, Web-UI, and supply-chain metrics across every release:
```bash
# Capture a fresh baseline snapshot:
make baseline-capture

# Compare against previous release and enforce hard SLAs:
make baseline-compare
```
