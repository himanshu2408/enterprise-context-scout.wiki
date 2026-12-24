# Getting Started (Clean Clone to Running Control Plane)

Enterprise Context Scout is a multi-component enterprise control plane (PostgreSQL 17 `FORCE RLS`, 15-plugin AST/SCIP indexer, neural embeddings, optional local/VPC LLM serving, Stateless Streamable HTTP MCP, and an air-gapped React Workbench). Rather than pretending an entire local LLM + database + training stack installs in 5 minutes, this guide separates setup into clear, honest hardware tracks.

---

## 1. Hardware & Setup Track Matrix

| Track | What You Get Running | Minimum Hardware | Model Downloads & Auth | Realistic First-Run Time |
| :--- | :--- | :--- | :--- | :--- |
| **Track 1: Retrieval & Control Plane Sandbox** *(Start here)* | PostgreSQL 17 `30/30` `FORCE RLS`, `seed-demo` (4 domains + CoW MR overlay), `ingest-docs` (V3 whole-doc), FastAPI `:8080`, Stateless HTTP MCP, Air-Gapped React Workbench `:5173`, full retrieval & deterministic verification | Any macOS / Linux laptop (`8 GB+ RAM`), Docker, Python `3.11–3.13`, Node `20+` | Embedding model only: zero-key **`Qwen/Qwen3-Embedding-0.6B`** (`768d` MRL, Apache-2.0, **no HF token required**), optional `google/embeddinggemma-2` (`HF_TOKEN`), or `BAAI/bge-m3` (`1024d`) | **`~10–15 min`** (incl. `uv sync` + first embedder download + `seed-demo`) |
| **Track 2A: Live Apple Silicon LLM (`mlx-lm`)** | Track 1 + in-process Metal GPU `Gemma 4` generation (`ProcessMLXModelCache` singleton) | Apple Silicon Mac: **32–48 GB** unified RAM for `26B-A4B-4bit` (`~14 GB` active+cache); **16 GB** for `E4B-4bit` | `~14–15 GB` (`26B-A4B-4bit`) or `~4–5 GB` (`E4B-4bit`) from Hugging Face | **`~20–40 min`** (bandwidth-bound) |
| **Track 2B: Live Linux GPU LLM (`vLLM` / `SGLang`)** | Track 1 + self-hosted `Gemma 4` or BYO `Qwen3`/`Devstral`/`Llama 4`/`DeepSeek`/`Phi-4`/`Granite` + multi-LoRA serving | Linux x86_64 + NVIDIA GPU (`24 GB+ VRAM`, CUDA `12.8`) | Depends on chosen open-weights model (`15–60 GB`) | **`~25–60 min`** |
| **Track 3: Custom Repo/Docs + `rsLoRA` Training** | Onboard your own Git repos/docs, distill verified trajectories, train & audit domain `rsLoRA` adapters | Apple Silicon `32–48 GB` (`--mlx-native`) **or** NVIDIA CUDA GPU (`--extra gpu-train --extra cu128`) **or** GCP Vertex AI | Base weights + distilled JSONL | **`30–90 min`** |
| **Track 4: Enterprise Compose / K8s** | Full hardened multi-container stack (`Nginx -> Uvicorn -> Redis 7.4 -> PG17 -> Zoekt -> vLLM`) or GKE/EKS/AKS/On-Prem K8s | Docker Compose `v2` or Kubernetes `1.29+` | Pre-staged offline HF cache volume | **`15–30 min`** (images build `< 2.0 GiB`) |

---

## 2. Prerequisites & Platform-Specific Installation

Install [`uv`](https://docs.astral.sh/uv/), **Node.js `20+`**, and **Docker** (with Docker Compose `v2`), then clone the repository:

```bash
git clone https://github.com/himanshu2408/enterprise-context-scout.git
cd enterprise-context-scout
```

### Choose the Right `uv sync` Extras for Your Machine

`pyproject.toml` isolates heavy platform dependencies into explicit extras (`cpu` and `cu128` are mutually exclusive):

| Environment | Install Command | What It Installs |
| :--- | :--- | :--- |
| **macOS Apple Silicon (Recommended Dev)** | `uv sync --extra dev --extra retrieval-v3` | `api`, `worker`, `local-mlx` (`mlx`, `mlx-lm`), optional SQL-scoped `bm25s`, `pytest`, `ruff`, `mypy`, `squawk-cli`, `schemathesis`, `testcontainers` |
| **Linux x86_64 / arm64 (CPU-only / CI)** | `uv sync --extra api --extra worker --extra cpu` | Lean CPU-only PyTorch wheels (`pytorch-cpu` index) + API, worker, Tree-sitter, ADK, MCP |
| **Linux x86_64 NVIDIA CUDA 12.8 (GPU Training)** | `uv sync --extra api --extra worker --extra cu128 --extra gpu-train` | CUDA PyTorch + `transformers`, `peft`, `trl`, `datasets`, `accelerate`, `bitsandbytes` |
| **Minimal Sidecar Only (`AdapterSyncSidecar`)** | `uv sync --extra sidecar` | `httpx`, `boto3`, `cryptography`, `safetensors`, `jinja2` (no PyTorch or Tree-sitter) |

Install the air-gapped React Workbench dependencies:

```bash
npm --prefix web-ui ci
```

Inspect your auto-detected hardware and safe memory budget:

```bash
uv run context-scout hardware
```

---

## 3. Model Access & Embeddings Setup (Read This Before Running `seed-demo`!)

`context-scout seed-demo` and `context-scout ingest-docs` generate **real dense semantic embeddings** (never zero vectors or PRNG hashes in production/dev flows).

### Option A: Zero-Key Default `Qwen/Qwen3-Embedding-0.6B` (`768d` MRL, Apache-2.0)
`.env.example` sets both variables so `vector(768)` columns and `idx_doc_chunks_halfvec_768` match losslessly with **zero Hugging Face login required**:

```dotenv
SCOUT_EMBEDDING_MODEL_ID=Qwen/Qwen3-Embedding-0.6B
SCOUT_EMBEDDING_DIMENSIONS=768
```

### Option B: Optional `google/embeddinggemma-2` (`768d` Matryoshka) — Requires Hugging Face Auth
`google/embeddinggemma-2` and `google/gemma-4-*` are gated under the Gemma license on Hugging Face.
1. Accept the Gemma license terms on Hugging Face for `google/embeddinggemma-2` (and `google/gemma-4-26B-A4B-it` if using Track 2).
2. Authenticate locally once:
   ```bash
   uv run hf auth login
   # Or export HF_TOKEN=hf_... in your shell (never commit tokens to .env or git)
   ```
3. Set `SCOUT_EMBEDDING_MODEL_ID=google/embeddinggemma-2` and `SCOUT_EMBEDDING_DIMENSIONS=768` in `.env`.

### Option C: Alternative Ungated `BAAI/bge-m3` (`1024d`, MIT)
```dotenv
SCOUT_EMBEDDING_MODEL_ID=BAAI/bge-m3
SCOUT_EMBEDDING_DIMENSIONS=1024
```

> **Air-Gapped Environments:** Pre-stage model snapshots into your Hugging Face cache directory (`HF_HOME`) on an internet-connected staging host, copy the cache volume into the air-gapped environment, and set `HF_HUB_OFFLINE=1` and `TRANSFORMERS_OFFLINE=1`. `LocalSemanticEmbedder` always tries `local_files_only=True` first.

---

## 4. Track 1 Walkthrough: Local Control Plane & Retrieval Sandbox

### Step 1: Configure `.env` and Start PostgreSQL 17 (`pgvector` + `pg_trgm`)

```bash
cp .env.example .env
docker compose up -d postgres
```

Verify Postgres 17 is healthy on `127.0.0.1:54329`:

```bash
docker compose ps postgres
```

> **Note on Dual DB Roles:** `.env.example` configures `SCOUT_DB_ADMIN_URL` (used **only** by Alembic migrations and `seed-demo`) and `SCOUT_DB_APP_URL` (`scout_app_user`, strictly `NOSUPERUSER NOBYPASSRLS NOINHERIT` used by runtime API and worker pools).

### Step 2: Run Migrations (`0001`–`0037`) and Seed All 4 Real Demo Corpora

```bash
# Runs Alembic upgrade to head (0037_v3_doc_documents_conc_idx) and seeds 4 domains + CoW MR overlay
uv run context-scout seed-demo

# Optional: load your own docs folder into V3 whole-doc hybrid retrieval (doc_documents_v3)
uv run context-scout ingest-docs ./examples/sample_corpora/data_engineering --domain my_docs_v3
```

What `seed-demo` indexes into PostgreSQL 17 under `30/30` `FORCE ROW LEVEL SECURITY`:
1. **`code_architecture_scout`:** All `src/context_scout/**/*.py`, `deploy/terraform/**/*.tf`, `deploy/helm/context-scout/**/*.yaml`, plus a Copy-on-Write MR overlay (`mr/42`).
2. **`enterprise_docs_scout`:** Tracked public repository Markdown docs (root + `docs/**/*.md`).
3. **`data_engineering_scout`:** Sample data-engineering corpus (`examples/sample_corpora/data_engineering/` on clean clones).
4. **`polyglot_unseen_v2`:** Multi-language reference repos (`examples/sample_corpora/polyglot/` on clean clones).

*(Tip: `SCOUT_EMBEDDING_DEVICE=cpu` is set in `.env.example` so PyTorch embeddings never contend with Apple Silicon Metal GPU memory during live MLX serving.)*

### Step 3: Start the FastAPI Backend (`:8080`) and Air-Gapped React Workbench (`:5173`)

Terminal 1 (API + Stateless Streamable HTTP MCP servers):
```bash
uv run uvicorn context_scout.api.main:app --env-file .env --host 127.0.0.1 --port 8080
```

Terminal 2 (Air-Gapped React Workbench — `0` external CDN/font requests):
```bash
npm --prefix web-ui run dev
```

Open `http://127.0.0.1:5173` in your browser.

### Step 4: Verify Health, Mint a Local Dev Token & Run Your First Query

```bash
# 1. Check liveness and PG17 readiness
curl -sf http://127.0.0.1:8080/api/v1/health/live
curl -sf http://127.0.0.1:8080/api/v1/health/ready

# 2. Mint a local development Bearer token (only active when SCOUT_ENV=development & SCOUT_ALLOW_INSECURE_DEV_SECRET=true)
TOKEN=$(curl -sf -X POST http://127.0.0.1:8080/api/v1/auth/session \
  -H "Content-Type: application/json" \
  -d '{"user_id":"local_dev","role":"engineer","allowed_scopes":["public","public_eng","public_docs","domain:code_architecture_scout","domain:enterprise_docs_scout"]}' \
  | python3 -c "import sys,json; print(json.load(sys.stdin)['access_token'])")

# 3. Inspect dynamically discovered domains and PG17 RLS counts
curl -sf http://127.0.0.1:8080/api/v1/workspace-config \
  -H "Authorization: Bearer ${TOKEN}" | python3 -m json.tool | head -n 40

# 4. Run a grounded code architecture query ($0 cloud spend)
curl -sf -X POST http://127.0.0.1:8080/api/v1/scout/query \
  -H "Authorization: Bearer ${TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{"domain_id":"code_architecture_scout","prompt":"How does RLSConnectionManager enforce PostgreSQL 17 FORCE RLS?"}' \
  | python3 -m json.tool | head -n 50
```

> **Production Auth Guarantee:** When `SCOUT_ENV` is `production`, `prod`, `staging`, or `qa`, `SCOUT_ALLOW_INSECURE_DEV_SECRET` is strictly ignored and `/api/v1/auth/session` fails closed unless a `>= 32`-character `SCOUT_AUTH_HMAC_SECRET`, Google Cloud IAP (`ES256`), or an OIDC IdP is configured.

---

## 5. Run the Built-In Verification Gates

```bash
# 60-case headless backend & Stateless HTTP MCP middleware authenticity suite (against PG17)
make verify-backend

# Compact zero-skip quality gate (ruff, mypy --strict, squawk, pytest, web-ui lint/tsc/vitest/build)
bash .agents/skills/gate-verify/scripts/run_compact_gates.sh --scope fast

# Full zero-skip gate suite (all 1,138 non-live pytest + 83 vitest)
bash .agents/skills/gate-verify/scripts/run_compact_gates.sh --scope all
```

---

## 6. Next Steps

- **Attach a live local open-weights LLM (`mlx-lm` or `vLLM`/`SGLang`):** [[Local Models and BYO Open Weights]]
- **Connect Cursor / Claude Desktop / VS Code via MCP:** [[MCP and API Integration]]
- **Index your own repositories & train a custom `rsLoRA` cartridge:** [[Custom Domains and rsLoRA Training]]
- **Deploy with Enterprise Docker Compose or Kubernetes:** [[Operations Deployment and DR]]
