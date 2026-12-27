# IMB Labs v5.0 — Verified Performance & Adversarial Proof Report

All figures below were measured directly on the live IMB Labs v5.0 Enterprise Control Plane (`PostgreSQL 16.16` with `FORCE ROW LEVEL SECURITY` + `Redis 7.0.15` + `FastAPI` + `StrataStack BFF`).

## Live Latency Telemetry (`n=25` per endpoint)

| Endpoint | p50 | p95 | Notes |
|---|---:|---:|---|
| `GET /v1/health` | **3.70 ms** | **4.11 ms** | `O(1)` incremental tip-hash verification + live pooled PG16 + Redis `PING` |
| `GET /v1/milestones` | **3.50 ms** | **3.91 ms** | Live backend status & unit-economics telemetry |
| `GET /v1/ledger/recent` (PG16 RLS) | **3.07 ms** | **3.65 ms** | Pooled `ThreadedConnectionPool` under `imblabs_app_runtime` `FORCE RLS` |
| `POST /api/imblabs/command` (BFF -> Kernel) | **4.97 ms** | **5.72 ms** | End-to-end prompt-injection / governance gate through guarded Express BFF |
| `GET /api/imblabs/ledger` (BFF -> PG16 RLS) | **4.72 ms** | **5.18 ms** | Same-origin server-side BFF proxying tenant-scoped PG16 rows |

## Automated Adversarial Verification (`176 / 176` Passing)

- **Control-Plane Authentication**: Constant-time `hmac.compare_digest` verification blocks unauthenticated callers (`401`) on all privileged endpoints (`/v1/tokens/mint`, `/v1/quorum/settle`, `/v1/a8/dispatch`, `/v1/a8/reconcile`, `/v1/bitemporal/correct`, `/v1/ledger/recent`, `/v1/console/command`).
- **SSRF Egress Isolation (`13/13` vectors blocked)**: Enforces HTTPS-only, rejects embedded credentials, loopback, RFC1918 private networks, IPv6/IPv4-mapped metadata IPs (`169.254.169.254`, `metadata.google.internal`), optional host allowlists, and outbound HTTP redirects before claiming any A8 action or entity lock.
- **PostgreSQL 16 Multi-Tenant Isolation (`7` `FORCE ROW LEVEL SECURITY` policies)**: Least-privilege `NOBYPASSRLS` role (`imblabs_app_runtime`) fails closed (`0` rows) when `app.current_tenant_id` is unset or mismatched; `BEFORE UPDATE OR DELETE` triggers enforce append-only immutability on `imblabs_decision_ledger` and `imblabs_transparency_anchors`.
- **Single-Use Capability Tokens & Replay Defense**: Payload-bound A-JWT v2 tokens + Redis 7 atomic `SET NX PX` JTI claim block cross-replica replays while preserving R3 idempotent replay (`IDEMPOTENT_REPLAY`).
- **Deterministic Numeric & Prompt-Injection Gates**: Rejects IEEE 754 floats, `NaN`/`Inf`, and sub-cent precision (`$100.005`) via exact integer minor units; recursively decodes Base64/Hex/URI obfuscation to block policy-override injections.
- **HITL Quorum & A8 Crash Recovery**: Enforces Separation of Duties (`approver_id != requester_agent_id`, `reconciler_id != approver_id`) and locks `entity_lock_key` (`409 Conflict`) on ambiguous provider timeouts (`504`) until two-person admin reconciliation completes.
- **Hardened MCP JSON-RPC 2.0**: `strict_mcp_auth=True` rejects unsigned `tools/call` attempts to self-mint privileges via `_meta`.
