# Stateless HTTP MCP (`2026-07-28`) & Enterprise API Integration

Enterprise Context Scout is designed to run **headless** behind coding agents, IDE MCP clients (Cursor, Claude Desktop, VS Code, Antigravity), and internal enterprise chatbots—in addition to the optional air-gapped React Workbench (`web-ui/`).

---

## 1. Stateless Streamable HTTP MCP Endpoints (`2026-07-28`)

| Endpoint | Tools Exposed | Purpose |
| :--- | :--- | :--- |
| `POST /mcp/code/mcp` | `14` code tools (`assemble_verified_context_pack`, `search_code_trigram`, `lookup_ast_symbol`, `expand_ast_1hop_closure`, `slice_file_lines`, `search_github_issues`, `lookup_side_effects`, `get_repo_wiki`, etc.) | Multi-repo AST/SCIP code discovery, Zoekt search, CoW MR overlays, byte-exact slicing |
| `POST /mcp/docs/mcp` | `3` document tools (`search_hybrid_rrf`, `verify_citation_quote`, `get_document_section`) | Hybrid BM25 + `halfvec` HNSW + trigram document retrieval with NFKC quote verification |
| `GET /.well-known/mcp` | Discovery metadata | Stateless MCP server manifest & capabilities |

### Out-of-Band Identity & Security Guarantees (`OWASP ASI02` / `ASI03`)
- **Zero Identity Parameters in Tool Schemas:** Callers never pass `tenant_id`, `user_id`, or `allowed_scopes` as MCP tool arguments (`validate_tool_call_arguments` rejects any injection attempt). Identity is extracted strictly out-of-band from the verified `Authorization: Bearer ...` / Cloud IAP / OIDC header and bound to `PrincipalContext` (`ContextVar`), then enforced inside PostgreSQL 17 `FORCE ROW LEVEL SECURITY`.
- **Host & Origin Guardrails:** Configure `SCOUT_MCP_ALLOWED_HOSTS` and `SCOUT_MCP_ALLOWED_ORIGINS` in `.env` (defaults permit `127.0.0.1`, `localhost`, and `context-scout-api`). `GET /mcp/...` returns `405 Method Not Allowed` per Stateless Streamable HTTP MCP `2026-07-28`.

### Connecting an IDE MCP Client (Local Dev Example)

1. Mint a local dev Bearer token (see [[Getting Started]]):
   ```bash
   TOKEN=$(curl -sf -X POST http://127.0.0.1:8080/api/v1/auth/session \
     -H "Content-Type: application/json" \
     -d '{"user_id":"ide_dev","role":"engineer","allowed_scopes":["public","public_eng","public_docs","domain:code_architecture_scout","domain:enterprise_docs_scout"]}' \
     | python3 -c "import sys,json; print(json.load(sys.stdin)['access_token'])")
   ```

2. Add the Stateless Streamable HTTP servers to your IDE's MCP JSON config (Cursor `.cursor/mcp.json`, VS Code `.vscode/mcp.json`, or compatible Streamable HTTP MCP client):
   ```json
   {
     "mcpServers": {
       "enterprise-context-scout-code": {
         "type": "streamable-http",
         "url": "http://127.0.0.1:8080/mcp/code/mcp",
         "headers": {
           "Authorization": "Bearer ${SCOUT_DEV_TOKEN}"
         }
       },
       "enterprise-context-scout-docs": {
         "type": "streamable-http",
         "url": "http://127.0.0.1:8080/mcp/docs/mcp",
         "headers": {
           "Authorization": "Bearer ${SCOUT_DEV_TOKEN}"
         }
       }
     }
   }
   ```

3. Verify MCP tool listing over raw HTTP:
   ```bash
   curl -sf -X POST http://127.0.0.1:8080/mcp/code/mcp \
     -H "Authorization: Bearer ${TOKEN}" \
     -H "Content-Type: application/json" \
     -H "Accept: application/json, text/event-stream" \
     -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
   ```

*(In production behind Nginx or GKE Ingress + Cloud IAP / OIDC, point the URL to your internal VPC HTTPS endpoint using your enterprise IdP OIDC Bearer token or IAP credential—never a static dev secret.)*

---

## 2. REST & SSE Enterprise Chatbot API

| Method & Path | Purpose | Security / Governance Behavior |
| :--- | :--- | :--- |
| `GET /api/v1/health/live` | Process liveness probe | No DB dependency |
| `GET /api/v1/health/ready` | Readiness probe | Verifies PG17 `scout_app_user` connectivity & migrations |
| `GET /api/v1/workspace-config` | Dynamic domain catalog & PG17 RLS counts | Scoped to caller's `PrincipalContext` |
| `POST /api/v1/scout/query` | Synchronous grounded discovery (`ImplementationContextPack`, `DomainKnowledgeBrief`, or `$0` `InsufficientContextDiagnostic`) | Guardrails (`ASI01`), 3-graph ADK, `PreFlightValidator`, `ClaimVerifier` |
| `POST /api/v1/scout/stream` | Server-Sent Events (SSE) streaming discovery | Emits stage telemetry, Mermaid graphs, side effects, and WORM audit events on guardrail blocks |
| `POST /api/v1/handoff/preview` | Generates 5-format IDE/CI handoff bundle & single-use HITL confirmation token | Rejects failed pre-flight packs (`OWASP ASI09`) |
| `POST /api/v1/handoff/apply` | Consumes atomic tenant+user HITL confirmation token and exports verified bundle | Strictly blocks `custom_patch` (`HTTP 400 ASI05`) and host `pytest` execution; logs WORM audit chain |
| `POST /api/v1/admin/purge` | `<60s` multi-store secret/artifact purge | Requires `admin:purge` scope; rejects cross-tenant `tenant_id` (`HTTP 403`) |
| `POST/PATCH /scim/v2/{Users,Groups}` | Enterprise IdP SCIM 2.0 provisioning | `active=false` immediately revokes active Bearer sessions (`ECS-210`) |

### Streaming SSE Example

```bash
curl -N -X POST http://127.0.0.1:8080/api/v1/scout/stream \
  -H "Authorization: Bearer ${TOKEN}" \
  -H "Content-Type: application/json" \
  -H "Accept: text/event-stream" \
  -d '{"domain_id":"federated_all","prompt":"Explain how WORM audit events are chained and exported to SIEM"}'
```

---

## 3. Production Authentication Modes

| Mode | Configuration | Behavior |
| :--- | :--- | :--- |
| **Google Cloud IAP (`ES256`)** | `SCOUT_ENV=production`, Cloud IAP JWT audience + JWKS (`deploy/helm/context-scout/values-gcp-gke.yaml`) | Verifies `X-Goog-IAP-JWT-Assertion` signature & claims; ignores untrusted `X-Principal-Tenant-Id` |
| **Enterprise OIDC + SCIM 2.0** | OIDC issuer/JWKS + `/scim/v2/*` sync | Maps IdP groups to PG17 `allowed_scopes`; `active=false` revokes sessions immediately |
| **Internal Service HMAC** | `SCOUT_AUTH_HMAC_SECRET` (`>= 32` random chars) | Signed HS256 tokens for service-to-service callers |
| **Local Dev Only** | `SCOUT_ENV=development` + `SCOUT_ALLOW_INSECURE_DEV_SECRET=true` | Enables `/api/v1/auth/session` on `127.0.0.1`; ignored in `production`/`staging`/`qa` |

---

## 4. Verify the Entire Headless Middleware Surface

Run the permanent **60-case, 5-category** backend & Stateless Streamable HTTP MCP authenticity suite:

```bash
# Against live PostgreSQL 17
make verify-backend

# With live Apple Silicon Gemma 4 Metal execution
uv run context-scout verify-backend --postgres --live-mlx

# Against a live vLLM / SGLang endpoint
uv run context-scout verify-backend --postgres --vllm-url http://127.0.0.1:8000/v1
```
