# Custom Domains, Ingestion & ACL-Safe `rsLoRA` Training

Enterprise Context Scout is built around declarative **`DomainPack` manifests** (`domains/<domain_id>/{domain,specialization,glossary}.yaml`). You can onboard any internal codebase or engineering documentation corpus—and optionally train an ACL-safe `rsLoRA` cartridge—**with zero edits to core `src/` or `web-ui/` code**.

---

## 1. End-to-End Onboarding Workflow (Track 3)

```text
1. hardware          -> inspect host RAM/VRAM & KV budget
2. init-domain       -> scaffold domains/<id>/{domain,specialization,glossary}.yaml
3. sync / bundle     -> Git Merkle (<50ms) + 15-plugin AST/SCIP + Docling into PG17 FORCE RLS
4. distill           -> teacher-student trajectory synthesis + PreFlightValidator rejection sampling
5. train             -> rsLoRA training (--mlx-native on Mac OR CUDA PEFT / Vertex AI)
6. audit + benchmark -> check_splits_and_ceiling.py + 0/10 CanaryGate + benchmark-domain
```

### Step 1: Scaffold a New Domain Pack

```bash
uv run context-scout hardware

uv run context-scout init-domain \
  --domain-id platform_infra_scout \
  --kind code \
  --display-name "Platform Infrastructure Scout" \
  --source-dir /path/to/your/terraform-and-services
```

`--kind` accepts `code`, `knowledge`, `document`, or `research`. This generates `domains/platform_infra_scout/domain.yaml`, automatically discovered by `GET /api/v1/workspace-config` and `federated_all` routing.

### Step 2: Configure `domain.yaml`, `specialization.yaml` & `glossary.yaml`

Key fields in `domains/<domain_id>/domain.yaml`:
- **`base_model_id` / `embedding_model_id` / `embedding_dimensions`:** Must satisfy `config/model_registry.yaml`.
- **`default_scopes`:** PostgreSQL 17 `FORCE RLS` ACL scopes (e.g. `["public_eng", "domain:platform_infra_scout"]`).
- **`training_scope_ceiling` (in `specialization.yaml`):** Hard `OWASP ASI06` upper bound on which ACL scopes may enter distillation/training data. At inference time, `AdapterRouter` serves the LoRA cartridge **only** when `set(training_scope_ceiling) <= set(principal.allowed_scopes)`.
- **`lora_enabled`:**
  - Set **`true`** for **structured pointer / JSON contract domains** (`code_architecture_scout`, `polyglot_unseen_v2`, `custom_json_contract`).
  - Set **`false`** for **open-ended prose synthesis domains** (`enterprise_docs_scout`, `data_engineering_scout`)—empirical A/B testing proved frozen base `Gemma-4-26B-A4B-it` outperforms 4-bit LoRA on prose synthesis.
- **`glossary.yaml`:** Domain acronyms and synonyms expanded disjunctively (`OR`) in Pillar 4 lexical search.

### Step 3: Index Your Codebase or Document Corpus

**Live Git / Local Directory Sync:**
```bash
uv run context-scout sync --domain-id platform_infra_scout
```
- **Codebases (`GitMerkleIndexer`):** Diffs `git ls-tree -r HEAD` blob SHAs against `code_files.git_blob_sha` in `<50 ms`, overlays uncommitted working-tree changes, parses with **15 built-in `LanguagePlugin`s** (`6` Tree-sitter grammars + `9` structural/contract/SCIP extractors, failing closed on syntax errors), and links cross-boundary contracts.
- **Documents:** Parses `.md`, `.mdx`, `.pdf`, `.tex`, `.rst`, `.adoc`, `.html`, `.json`, `.csv` preserving LaTeX math and Markdown/Docling tables intact, prepends situated context breadcrumbs, and embeds into PG17 `halfvec(D)`.

**Air-Gapped Offline Bundle Import:**
```bash
uv run context-scout import-bundle \
  --domain-id platform_infra_scout \
  --bundle-path /path/to/offline_bundle.tar.gz \
  --allowed-scope public_eng
```

---

## 2. Distillation & `rsLoRA` Training

### Non-Negotiable Training Invariants
1. **Train Behavior, Never Dynamic Facts:** Adapters learn compact `CodeSlicePointer` JSON formatting, AST skeleton localization, and bounce-back recovery—never private code or document facts (which remain strictly in PostgreSQL 17 under `FORCE RLS`).
2. **RLS-Bounded Distillation:** `TeacherDistiller` queries PostgreSQL via `ingestion_pool` (`NOBYPASSRLS`) capped at `training_scope_ceiling`, scrubs secrets/PII with `PreIndexScrubber`, runs deterministic `PreFlightValidator` rejection sampling, includes 15–20% multi-turn bounce-back recovery examples, and mixes a 15% general replay buffer.
3. **3-Way SHA-256 Disjoint Splits + `0/10` Canary Gate:** `train.jsonl`, `valid.jsonl`, and `eval.jsonl` are guaranteed SHA-256 disjoint by module/doc prefix, and `CanaryMemorizationGate` aborts adapter promotion if even `1/10` injected synthetic canaries leak post-training.
4. **`rsLoRA` + `vLLM` Punica Compatibility:** Enforces `use_rslora=True`, `use_dora=False`, `rank in {8, 16, 32}`, `assistant_only_loss=True`, and frozen MoE router gates (`router.proj`) & Mamba SSM states.

### Step 4: Distill Verified Trajectories

```bash
uv run context-scout distill \
  --domain-id platform_infra_scout \
  --source-dir /path/to/your/repos \
  --num-samples 200
```

### Step 5: Train the Adapter (Apple Silicon OR NVIDIA CUDA OR Vertex AI)

**Option A — Apple Silicon (`mlx-lm`, 4-bit QLoRA, freezes all 128 MoE `router.proj` gates):**
```bash
uv run context-scout train \
  --domain-id platform_infra_scout \
  --steps 400 \
  --mlx-native
```

**Option B — Linux NVIDIA CUDA (`PEFTRsLoRATrainer`, requires `gpu-train` + `cu128` extras):**
```bash
uv sync --extra api --extra worker --extra cu128 --extra gpu-train
uv run context-scout train \
  --domain-id platform_infra_scout \
  --steps 400
```

**Option C — GCP Vertex AI CustomJob Spec (`NVIDIA_L4` / `A100` in `europe-west3` with GCS export):**
```bash
uv run python -m context_scout.tuning.train_vertex_peft --dry-run
```

### Step 6: Audit Splits, Scope Ceiling & Benchmark the Domain

```bash
# Audit 3-way SHA-256 split disjointness, rsLoRA policy & ASI06 training_scope_ceiling
uv run python .agents/skills/byo-lora-dryrun/scripts/check_splits_and_ceiling.py

# Benchmark your new domain (add --live-mlx on Apple Silicon)
uv run context-scout benchmark-domain \
  --domain-id platform_infra_scout \
  --max-queries 60 \
  --output-json reports/platform_infra_benchmark.json \
  --output-md reports/platform_infra_benchmark.md
```

---

## 2.5 Fast V3 Whole-Document Ingestion (`ingest-docs`)

For document-only folders (`.md`, `.pdf`, `.html`, `.txt`, ...), load directly into PostgreSQL 17 `doc_documents_v3` (`30/30` `FORCE RLS`) without authoring YAML manifests or requiring a Hugging Face token:

```bash
uv run context-scout ingest-docs ./examples/sample_corpora/data_engineering --domain my_docs_v3
# Optional SQL-scoped bm25s index (requires --extra retrieval-v3):
uv run context-scout ingest-docs /path/to/docs --domain my_docs_v3 --build-bm25s
```

---

## 3. Empirical `v1.1.1` Metal GPU M7 Benchmark Reference *(Historical Snapshot)*

Measured on `Apple M5 Pro` (`48 GB` unified memory, `mlx-community/gemma-4-26b-a4b-it-4bit`, `N = 12` held-out samples, [`reports/m7_qlora_benchmark_report.md`](https://github.com/himanshu2408/enterprise-context-scout/blob/main/reports/m7_qlora_benchmark_report.md)):

| Metric | Base Model | Tuned `rsLoRA` | Delta / Trade-Off |
| :--- | :---: | :---: | :--- |
| **Zero-Shot Pydantic Schema Validity** | `0.0%` | **`100.0%`** | `+100.0%` (base needed `2,018` few-shot tokens) |
| **AST Skeleton Recall@5** | `100.0%` *(few-shot)* | **`100.0%`** *(0-shot)* | Preserved zero-shot |
| **Prompt Tokens per Call** | `2,018.0` | **`162.0`** | **`-1,856.0` tokens (`-91.97%`)** |
| **P50 / P95 Generation Latency** | `4,813 ms` | `5,105 ms` / `6,488 ms` (`67.67 tok/s`) | Honest `0.94x` unmerged `x @ A @ B` decode overhead traded for `-91.97%` KV bloat & `100%` zero-shot schema validity |
| **Adapter Size & In-Memory Swap** | N/A | **`9.51 MiB`** / **`0.018 ms`** | Active+cache peak `14,003.79 MiB` (`34.32 GB` free) |

---

## 4. Migrating Adapters to a New Base Model

When upgrading base weights (e.g. `google/gemma-4-26B-A4B-it` -> `Qwen/Qwen3-Coder-30B-A3B-Instruct`), replay the 3-source distillation/rsLoRA DAG and atomically promote only after passing the eval F1 and canary gates:

```bash
uv run context-scout migrate-base-model \
  --target-base-model-id Qwen/Qwen3-Coder-30B-A3B-Instruct \
  --domain-id platform_infra_scout \
  --steps 16 \
  --dpo-steps 4 \
  --min-eval-f1 0.85 \
  --activate
```
