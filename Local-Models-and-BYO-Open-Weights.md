# Local Models & Governed BYO Open-Weights Runtime Guide

Enterprise Context Scout uses zero-key **`Qwen/Qwen3-Embedding-0.6B`** (`768d` MRL, Apache-2.0) paired with `SCOUT_EMBEDDING_DIMENSIONS=768` as its default embedder and preserves **Gemma 4** (`google/gemma-4-26B-A4B-it`, `mlx-community/gemma-4-26b-a4b-it-4bit`, optional `google/embeddinggemma-2`, `google/shieldgemma-2-2b-it`) as `$0` defaults while supporting any enterprise's approved open-weights models (`Qwen3`/`Qwen3-Coder`, `Mistral`/`Devstral`, `DeepSeek-V3`/`R1`, `Llama 4`, `Phi-4`, `Nemotron-H`, `IBM Granite-3.3`, `BAAI/bge-m3`) via **`mlx-lm`**, **`vLLM`**, or **`SGLang`**.

By default, **`SCOUT_ALLOW_EXTERNAL_CLOUD_EGRESS=false`**: zero code or document chunks leave your host or private VPC.

---

## 1. Track 2A: Apple Silicon Local Inference (`mlx-lm` Metal GPU)

Best for local engineering laptops and evaluation workstations on macOS `arm64`.

### Memory Sizing on Apple Silicon

| Unified Memory | Recommended Model (`config/model_registry.yaml`) | Active + Cache Footprint | Notes |
| :--- | :--- | :--- | :--- |
| **32–48 GB** *(e.g. M3/M4/M5 Pro/Max)* | `mlx-community/gemma-4-26b-a4b-it-4bit` *(default)* | `~14.0 GiB` active+cache (`~19.6 GB` during 4-bit QLoRA training) | Measured **`67.67 tok/s`** on M5 Pro 48 GB; `~34.3 GB` free headroom |
| **16–24 GB** | `mlx-community/gemma-4-e4b-it-4bit` *(edge tier)* | `~4–6 GiB` | Set `SCOUT_PRIMARY_MODEL_ID=mlx-community/gemma-4-e4b-it-4bit` |

### Running Live MLX Generation

1. Ensure macOS dev dependencies (`mlx`, `mlx-lm`) are installed:
   ```bash
   uv sync --extra dev
   ```
2. Keep embeddings on CPU (`SCOUT_EMBEDDING_DEVICE=cpu`) so PyTorch MPS does not compete with Metal GPU buffers used by `mlx-lm`.
3. Launch FastAPI with `CONTEXT_SCOUT_USE_LIVE_MLX=1`:
   ```bash
   CONTEXT_SCOUT_USE_LIVE_MLX=1 SCOUT_EMBEDDING_DEVICE=cpu \
     uv run uvicorn context_scout.api.main:app --env-file .env --host 127.0.0.1 --port 8080
   ```
4. Run the 60-case live Metal GPU authenticity suite or 10-dimension baseline comparison:
   ```bash
   uv run context-scout verify-backend --postgres --live-mlx
   make baseline-compare
   ```

**How `ProcessMLXModelCache` Works (`v1.1.0+`):** `LocalGemmaClient` shares a process-level single-slot LRU Metal cache (`src/context_scout/agents/mlx_process_cache.py`) protected by `/tmp/context_scout_gpu.lock`. Across `v1.0.1 -> v1.1.1`, this cut live MLX SSE Time-to-First-Event (TTFE) by **`-65.72%`** (`5,671 ms -> 1,944–2,019 ms`) and dropped Python peak RSS from `13,140 MiB` to `1,368 MiB`.

---

## 2. Track 2B: Linux NVIDIA GPU (`vLLM v0.34.0+` / `SGLang`) & BYO Models

Best for shared enterprise clusters, multi-tenant GPU serving, and hot-swapping multiple domain `rsLoRA` cartridges simultaneously.

### Step 1: Launch `vLLM v0.34.0+` with Structured Outputs & Multi-LoRA

Example with default **Gemma 4 26B-A4B**:
```bash
VLLM_ALLOW_RUNTIME_LORA_UPDATING=True \
vllm serve google/gemma-4-26B-A4B-it \
  --port 8000 \
  --enable-lora \
  --max-lora-rank 32 \
  --structured-outputs-config.backend xgrammar \
  --enable-prefix-caching
```

Example with BYO **Qwen3-Coder** or **Mistral Devstral** (add `--structured-outputs-config.enable_in_reasoning=True` whenever a reasoning parser is enabled):
```bash
VLLM_ALLOW_RUNTIME_LORA_UPDATING=True \
vllm serve Qwen/Qwen3-Coder-30B-A3B-Instruct \
  --port 8000 \
  --enable-lora \
  --max-lora-rank 32 \
  --structured-outputs-config.backend xgrammar \
  --enable-prefix-caching
```

### Step 2: Point Enterprise Context Scout at Your Endpoint

Update `.env`:
```dotenv
SCOUT_LOCAL_MLX_ENDPOINT=http://127.0.0.1:8000/v1
SCOUT_PRIMARY_MODEL_ID=Qwen/Qwen3-Coder-30B-A3B-Instruct
# Optional bearer auth to vLLM/SGLang:
# SCOUT_VLLM_API_KEY=your-internal-vllm-token
```

Test from the CLI or run the 60-case verification suite against your `vLLM` server:
```bash
uv run context-scout query \
  --domain-id code_architecture_scout \
  --prompt "Trace how AdapterRouter checks training_scope_ceiling"

uv run context-scout verify-backend --postgres --vllm-url http://127.0.0.1:8000/v1
```

### Multi-Tenant Prefix-Cache & Graceful Degradation Guarantees
- **KV Prefix-Cache Salting (`OWASP ASI06`):** Every `vLLM` request carries `X-Prefix-Cache-Salt = sha256(tenant_id + sorted_scopes)` so KV prefix-cache blocks never cross tenant or ACL boundaries.
- **No Fake Fallbacks:** When `vLLM` is overloaded (`429`/`503`) or unreachable, Scout never fabricates model prose—it degrades explicitly to `degraded_extractive_reranked` (pure deterministic verified slices/citations) or raises `ModelUnavailableError` with `paid_tokens_spent=0`.

---

## 3. Model Governance Policy (`config/model_registry.yaml`)

Every model ID is validated at startup and request time by `ModelGovernancePolicy` (`src/context_scout/config.py`):

| Policy Rule | Enforced Setting | Purpose |
| :--- | :--- | :--- |
| **Weight Format** | `require_safetensors_only: true` | Rejects `.bin`/`.pt`/`.ckpt` pickle deserialization attacks (`OWASP ASI04`) |
| **Remote Code** | `trust_remote_code: false` | Blocks arbitrary Python execution from model repos |
| **SPDX Licenses** | `Apache-2.0`, `MIT`, `BSD-2/3`, `ISC`, `CC-BY-4.0`, `gemma`, `llama4`, `qwen`, `deepseek` | Blocks non-compliant or unlicensed weights |
| **External Egress** | `allow_external_cloud_egress: false` | Fail-closed air-gap default |
| **Blocked Retired Models** | `gemini-2.5-*`, `codegemma*`, `text-embedding-004`, `gemma-1/2/3-*`, `gemini-ultra*` | Always rejected |

### Pre-Approved BYO Open-Weights Families (`config/model_registry.yaml`)
- **Chat & Code:** `google/gemma-4-*`, `mlx-community/gemma-4-*`, `Qwen/Qwen3-*`, `Qwen/Qwen3-Coder-*`, `mistralai/Devstral-*`, `mistralai/Mistral-*`, `deepseek-ai/DeepSeek-V3*`, `deepseek-ai/DeepSeek-R1*`, `meta-llama/Llama-4-*`, `microsoft/Phi-4*`, `nvidia/Nemotron-H-*`, `ibm-granite/granite-3.3-*`
- **Embeddings:** `Qwen/Qwen3-Embedding-0.6B` (`768d` MRL, zero-key default with `SCOUT_EMBEDDING_DIMENSIONS=768`), optional `google/embeddinggemma-2` (`768d`, `HF_TOKEN`), `BAAI/bge-m3` (`1024d`), `Qwen/Qwen3-Embedding-*`
- **Rerankers:** `BAAI/bge-reranker-v2-m3`, `Qwen/Qwen3-Reranker-*`
- **Guardrails:** `google/shieldgemma-2-2b-it`, `meta-llama/Llama-Prompt-Guard-2-*`, `Qwen/Qwen3Guard-*`, `ibm-granite/granite-guardian-*`

To approve an internal fine-tuned model ID (e.g. `acme-corp/qwen3-coder-internal`), add its glob pattern under `byo_open_weights` in `config/model_registry.yaml`.

---

## 4. Zero-Downtime Embedding Model Migrations (`768d <-> 1024d / 2560d`)

Switching embedding models (for example, `google/embeddinggemma-2` `768d` -> `BAAI/bge-m3` `1024d` or `Qwen3-Embedding`) does **not** require downtime or dropping live vectors:
1. PostgreSQL 17 tracks active and shadow vector spaces in the `embedding_spaces` table using `halfvec(D)` FP16 HNSW indexes with `SET LOCAL hnsw.iterative_scan = 'relaxed_order'` under `FORCE RLS`.
2. Background workers backfill the shadow `embedding_space_id` while live queries continue reading the active space.
3. Once backfill completes, flipping the active `embedding_space_id` atomically cuts queries over to the new embedding dimension.

---

## 5. Optional Keyless Cloud Frontier Handoff (GCP Vertex AI)

Local discovery and deterministic verification always run at `$0`. If you want to hand off a verified, compact `ImplementationContextPack` (`2K–8K` tokens) to a frontier cloud model (such as `gemini-3.8-flash` or `gemini-4-hydrogen`):

```dotenv
SCOUT_ALLOW_EXTERNAL_CLOUD_EGRESS=true
SCOUT_USE_VERTEX_AI=true
SCOUT_GCP_PROJECT=your-gcp-project-id
SCOUT_GCP_LOCATION=europe-west3
SCOUT_FRONTIER_MODEL_ID=gemini-3.8-flash
```

Authenticate keylessly (zero static service-account JSON keys):
```bash
# Local workstation:
gcloud auth application-default login

# GKE production:
# Bound automatically via GKE Workload Identity Federation (deploy/terraform/gcp-gke/)
```

All frontier token pricing is read from `config/model_pricing.yaml`, and every handoff respects `SessionBudgetTracker` token caps and abstains at **`$0.00` paid tokens** whenever `PreFlightValidator` fails.
