# Enterprise Context Scout Wiki (`v1.2.0`)

Welcome to the operational handbook for **Enterprise Context Scout** — a 100% self-hosted, cloud- and model-agnostic **Enterprise Context Control Plane** for private VPCs and air-gapped Kubernetes clusters.

This Wiki contains step-by-step setup, model runtime, custom-domain training, IDE MCP integration, production deployment, and Day-2 operations guides. For architectural specifications, security threat models, and empirical qualification evidence, see the repository docs linked below.

---

## Choose Your Reading Path

| Who You Are | Start Here | Next |
|---|---|---|
| **First-Time Developer (Clean Clone)** | [[Getting Started]] *(Hardware matrix, `uv` extras, HF auth, Track 1 sandbox)* | [[MCP and API Integration]] |
| **Platform / ML Engineer (Local LLM & BYO Models)** | [[Local Models and BYO Open Weights]] *(`mlx-lm`, `vLLM v0.34.0+`, `Qwen3`/`Devstral`/`Llama 4`)* | [[Custom Domains and rsLoRA Training]] |
| **Domain Owner (Onboard Repos / Train LoRA)** | [[Custom Domains and rsLoRA Training]] *(`init-domain`, `sync`, `distill`, `train`, `migrate-base-model`)* | [[Troubleshooting and FAQ]] |
| **IDE / Coding Agent Integrator** | [[MCP and API Integration]] *(Stateless HTTP MCP `2026-07-28`, SSE, HITL handoff)* | [[Getting Started]] |
| **SRE / Security / Cloud Platform Engineer** | [[Operations Deployment and DR]] *(Enterprise Compose, GKE/EKS/AKS/On-Prem, `<60s` purge, PITR DR)* | [Security & Governance](https://github.com/himanshu2408/enterprise-context-scout/blob/main/docs/SECURITY_AND_GOVERNANCE.md) |

---

## Wiki Pages

1. **[[Getting Started]]** — Hardware sizing matrix, OS-specific `uv` extras, Hugging Face auth vs. ungated embedders, Track 1 CPU-only sandbox, dev Bearer tokens, and first queries.
2. **[[Local Models and BYO Open Weights]]** — Apple Silicon `mlx-lm` (`ProcessMLXModelCache`), NVIDIA GPU `vLLM v0.34.0+` / `SGLang`, `config/model_registry.yaml` governance, blue/green `embedding_spaces`, and optional keyless GCP Vertex AI handoff.
3. **[[Custom Domains and rsLoRA Training]]** — Authoring `domains/<id>/{domain,specialization,glossary}.yaml`, Git Merkle + Docling sync, teacher distillation, `rsLoRA` training (MLX & CUDA PEFT), `OWASP ASI06` 3-way split & `0/10` canary gates, and base-model migration.
4. **[[MCP and API Integration]]** — Stateless Streamable HTTP MCP (`2026-07-28`) setup for IDE clients, REST & SSE endpoints, Cloud IAP / OIDC / SCIM 2.0 auth, and `OWASP ASI05`-safe HITL handoff.
5. **[[Operations Deployment and DR]]** — Single-host `docker-compose.enterprise.yml`, 4-cloud Terraform & Helm (keyless GKE Workload Identity, AWS EKS, Azure AKS, On-Prem K8s), air-gapped bundles, `<60s` secret purge, PITR reconciliation, and 10-dimension baseline tracking.
6. **[[Troubleshooting and FAQ]]** — Diagnosing Hugging Face gating, Apple Silicon memory pressure, `ModelUnavailableError`, `$0` abstention diagnostics, MCP `Host`/`Origin` rejections, and `L11b` distroless base-image notes.

---

## Repository Reference Docs (`main`)

- **[`ARCHITECTURE_BLUEPRINT.md`](https://github.com/himanshu2408/enterprise-context-scout/blob/main/ARCHITECTURE_BLUEPRINT.md)** — Full `v1.2.0` architecture, 30-table PostgreSQL 17 `FORCE RLS` schema (`0001`–`0037`), 5-pillar + V3 whole-doc hybrid retrieval, and 3-graph ADK orchestration.
- **[`docs/SECURITY_AND_GOVERNANCE.md`](https://github.com/himanshu2408/enterprise-context-scout/blob/main/docs/SECURITY_AND_GOVERNANCE.md)** — Zero-trust IAP/OIDC/SCIM 2.0, `OWASP ASI01`–`ASI10`, WORM audit chain, EU BetrVG §87, and `<60s` purge.
- **[`reports/v1_ga_release_scorecard.md`](https://github.com/himanshu2408/enterprise-context-scout/blob/main/reports/v1_ga_release_scorecard.md)** — Authoritative `L1`–`L12` qualification scorecard (`v1.1.1` frozen snapshot + `v1.2.0` V3 notes) with 95% Wilson CIs.
- **[`reports/baselines/LATEST_BASELINE_COMPARISON.md`](https://github.com/himanshu2408/enterprise-context-scout/blob/main/reports/baselines/LATEST_BASELINE_COMPARISON.md)** — 10-dimension longitudinal baseline & SLA gate ledger.
- **[`TEST_INFRA.md`](https://github.com/himanshu2408/enterprise-context-scout/blob/main/TEST_INFRA.md)** — Zero-skip test architecture and statistical evaluation methodology.
