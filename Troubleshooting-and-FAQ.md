# Troubleshooting & Frequently Asked Questions

---

## 1. `401 Unauthorized` / `403 Forbidden` Downloading Optional `google/embeddinggemma-2` or `google/gemma-4-*`

**Cause:** Google's optional Gemma 4 and EmbeddingGemma-2 repositories on Hugging Face require accepting the Gemma license terms and authenticating your client. The default embedder (`Qwen/Qwen3-Embedding-0.6B`, `768d` MRL) is ungated and requires **no Hugging Face token**.

**Fix (Choose One):**
- **Use the zero-key default embedder:** Set both variables in `.env` (already default in `.env.example`):
  ```dotenv
  SCOUT_EMBEDDING_MODEL_ID=Qwen/Qwen3-Embedding-0.6B
  SCOUT_EMBEDDING_DIMENSIONS=768
  ```
- **Use optional Gemma models:** Accept the model license on Hugging Face, then run `uv run hf auth login` (or export `HF_TOKEN=hf_...` in your shell—never commit tokens into `.env` or Git).
- **Use alternative `BAAI/bge-m3` (`1024d`):** Set `SCOUT_EMBEDDING_MODEL_ID=BAAI/bge-m3` and `SCOUT_EMBEDDING_DIMENSIONS=1024`.
- **Air-gapped cluster:** Pre-stage weights into `HF_HOME` and export `HF_HUB_OFFLINE=1 TRANSFORMERS_OFFLINE=1`.

---

## 2. Port `54329` Already in Use or PostgreSQL Fails Readiness

**Cause:** Another container or local Postgres instance is bound to `54329`, or `docker compose up -d postgres` has not finished initializing.

**Fix:**
```bash
docker compose ps postgres
docker compose logs --tail=50 postgres
```
Wait until `pg_isready` reports `healthy`, then run `uv run context-scout seed-demo`.

---

## 3. Apple Silicon Out-of-Memory (OOM) or Metal GPU Contention During Live MLX

**Cause:** Running PyTorch embeddings on MPS at the same time as `mlx-lm` 4-bit Gemma 4 causes Metal buffer contention.

**Fix:**
1. Always keep `SCOUT_EMBEDDING_DEVICE=cpu` in `.env` when `CONTEXT_SCOUT_USE_LIVE_MLX=1`.
2. On **16–24 GB Macs**, switch from the 26B MoE model to the edge model:
   ```dotenv
   SCOUT_PRIMARY_MODEL_ID=mlx-community/gemma-4-e4b-it-4bit
   ```
3. Never raise `SCOUT_LOCAL_MAX_KV_TOKENS` above `32768` (`MAX_SAFE_KV_SIZE` enforces the hardware safety cap).

---

## 4. `ModelUnavailableError` or `degraded_extractive_reranked` During Queries

**Cause:** Enterprise Context Scout **never fabricates synthetic LLM prose** when no local LLM is running or `vLLM`/`mlx-lm` is unreachable.

**Fix:**
- For **Apple Silicon**, launch Uvicorn with `CONTEXT_SCOUT_USE_LIVE_MLX=1`.
- For **GPU `vLLM`/`SGLang`**, verify `curl http://127.0.0.1:8000/health` and confirm `SCOUT_LOCAL_MLX_ENDPOINT=http://127.0.0.1:8000/v1` in `.env`.
- If running **Track 1 (CPU-only retrieval sandbox)** without an LLM, deterministic retrieval, AST closure, MCP tools, and pre-flight verification work fully without GPU weights.

---

## 5. Query Returns `InsufficientContextDiagnostic` (`paid_tokens_spent: 0`)

**Cause:** This is fail-closed grounding working as intended. Either:
1. The corpus genuinely does not contain indexed evidence for the question (preventing hallucination and cloud token spend), **or**
2. The caller's `PrincipalContext.allowed_scopes` do not authorize the target domain/repo under PostgreSQL 17 `FORCE RLS`, **or**
3. A custom domain has not been indexed yet (`uv run context-scout sync --domain-id <id>`).

Check `missing_symbols` and `diagnostic_reason` in the JSON response, and verify visible domain counts via `GET /api/v1/workspace-config`.

---

## 6. Cloud Handoff Blocked (`ExternalCloudEgressDisabled`)

**Cause:** `SCOUT_ALLOW_EXTERNAL_CLOUD_EGRESS` defaults to `false` (air-gapped fail-closed default).

**Fix:** Only if your organization permits outbound Vertex AI calls, explicitly set:
```dotenv
SCOUT_ALLOW_EXTERNAL_CLOUD_EGRESS=true
SCOUT_USE_VERTEX_AI=true
SCOUT_GCP_PROJECT=your-gcp-project-id
SCOUT_GCP_LOCATION=europe-west3
```

---

## 7. MCP Endpoint Returns `400`, `403`, or `405`

- **`405 Method Not Allowed`:** Stateless Streamable HTTP MCP (`2026-07-28`) requires `POST` to `/mcp/code/mcp` or `/mcp/docs/mcp` with `Accept: application/json, text/event-stream` (`GET` is rejected by design).
- **`400` / `421` Invalid Host or Origin:** Add your client's host/origin to `SCOUT_MCP_ALLOWED_HOSTS` and `SCOUT_MCP_ALLOWED_ORIGINS` in `.env`.
- **`401` / `403` Auth or Scope Failure:** Ensure a valid `Authorization: Bearer <token>` header is attached, that the token's `allowed_scopes` authorize the domain, and that you are **not** passing `tenant_id`, `user_id`, or `allowed_scopes` inside MCP tool arguments (blocked by `OWASP ASI02`/`ASI03`).

---

## 8. FAQ: Why Does `L11b` Show Upstream Distroless OS CVEs?

All 4 frozen `v1.1.1` production images (`api` `1896.41 MiB`, `worker` `1871.67 MiB`, `sidecar` `349.18 MiB`, `webui` `96.55 MiB`, all `uid=65532`) shipped with **`0` Python application CVEs**, **`0` Alpine `webui` CVEs**, **`0` open Dependabot alerts**, and **`0` Gitleaks findings**. The `L11b` row transparently documents immutable upstream Debian 12.13 OS-layer CVEs inside `gcr.io/distroless/python3-debian12:nonroot`, which remain disclosed in Section 9 of [`reports/v1_ga_release_scorecard.md`](https://github.com/himanshu2408/enterprise-context-scout/blob/main/reports/v1_ga_release_scorecard.md) (current release is `v1.2.0`).
