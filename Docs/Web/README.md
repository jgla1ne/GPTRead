# Datasquiz Web AI — Control Plane

Canonical docs: `PRD.md` (product map, architecture, gate model, invariants) · `docs/WORLD_CLASS_PRODUCT_PLAN_2026-07-09.md` (product/UX blueprint) · `docs/GATED_TESTS_MAP.md` (**zero-error / zero-regression** gate map for all 5 repos) · `CLAUDE.md` (implementation contract) · `README.md` · `TODO.md` (execution ledger) · `TESTING.md` · `DEPLOYMENT_GUIDE.md` · `docs/LOOPS.md` (agent pickup + loop workflow + cross-repo status) · `docs/AI_NODE_TOPOLOGY.md` (EC2 roles, `ai-node.datasquiz.com`, default models/services).

---

## Quick Start (new agent handover)

**Read in this order:**
1. `PRD.md` — product map, gate model, cross-repo invariants, Web operational architecture
2. `docs/WORLD_CLASS_PRODUCT_PLAN_2026-07-09.md` — experience acceptance + epics (why TODO rows exist)
3. `TODO.md` — active execution backlog (single source of truth)
4. `docs/GATED_TESTS_MAP.md` — local pre-push + GHA per repo; fail-closed CI feedback loop
5. `docs/LOOPS.md` — agent pickup order, survival-mode loop, cross-repo status
6. `CLAUDE.md` — non-negotiable implementation contract and invariants for this repo
7. `TESTING.md` — mandatory regression gates and Plane story/test contract
8. `DEPLOYMENT_GUIDE.md` — production deployment sequence (control plane → AI nodes → shared tenants)

**Go/No-Go:** `npm run verify:prepush` (local) then authoritative **Verify prepush** GHA green (`npm run ci:wait-gha`). Zero fail, zero regression — see `docs/GATED_TESTS_MAP.md`.

## Documentation Maintenance Protocol

- Any behavior change must update:
  1. `TESTING.md` (regression gate/invariant),
  2. `TODO.md` (status, evidence, rationale),
  3. relevant operator doc (`DEPLOYMENT_GUIDE.md`, `PRD.md`, or `CLAUDE.md`).
- Never rely on static test counts in docs as truth. Always treat command output as source of truth:
  - `npm run verify:prepush`
  - `npm test`
- Scope changes (shared vs dedicated, linked-node routing, registration gating) must include:
  - API contract update,
  - regression tests,
  - user-facing copy update if behavior is visible in UI.

---

## Non-Negotiable Execution Contract

**API-first is mandatory for every state-changing operation.**

**Zero-root is mandatory for every request-serving workload.** The Web image runs as the
non-root `appuser` (`PUID:PGID` `1001:1001` on this authority host), and compose must not
override that runtime user. Portal data under `/mnt/portal` must stay app-owned, never
root-owned.

Read this table before touching anything:

| Action | WRONG — never do this | CORRECT — always use this |
|---|---|---|
| Fix service status after deploy | `psql -c "UPDATE tenant_services..."` | `POST /api/admin/tenants/{id}/services/sync` |
| Reload Caddy | `docker exec caddy caddy reload` | `POST /api/admin/server/reload` |
| Rebuild web container | `docker compose up -d --build` | `POST /api/admin/server/redeploy-web` with `confirmText: "REDEPLOY WEB"`; SSH may invoke the official authority helper only as transport/recovery |
| Restart bridge | kill + start process | `POST /api/admin/server/restart` |
| Wipe tenant | `rm -rf /mnt/acme` | `POST /api/admin/server/wipe-tenant` |
| Read tenant config | read `/mnt/acme/config/platform.conf` | `GET /api/admin/tenants/{id}/credentials` (calls bridge) |
| Fix DB records | direct psql | add the missing API route, then use it |

**Investigation (read-only curl, docker logs, cat)** is acceptable. SSH to the authority server is acceptable for deploy transport and recovery, but the behavior must still be an API/control-plane action or an official helper that performs the same action.

If an API route doesn't exist for an operation: **add it first, then use it.**

---

## Local Validation

```bash
npm install
node --check app.js && node --check create-app.js && node --check lib/repository.js
npm test
```

Tests must pass before every commit that touches app logic.

---

## Environment Variables

**Required:**
- `DATABASE_URL` — PostgreSQL connection string
- `CONTROL_PLANE_AUTH_KEY` — Admin API bearer token

**Bridge/runtime:**
- `PLATFORM_BRIDGE_MODE` — `http` (production) | `manual` | `local_legacy`
- `PLATFORM_API_BASE_URL` — Bridge URL (e.g. `http://172.17.0.1:8787`)
- `PLATFORM_API_TOKEN` — Bridge bearer token
- `PLATFORM_CALLBACK_TOKEN` — Token bridge uses to call back control plane
- `TENANT_ROOT_BASE` — `/mnt` (host base for tenant EBS mounts)
- `PORTAL_MOUNT_DIR` — `/mnt/portal`

**Docker context:**
- `CADDY_CONTAINER_NAME` — `datasquiz-web-ai-caddy` (default)
- `DOCKER_HOST` — `unix:///var/run/docker.sock`

**Optional:**
- `STRIPE_SECRET_KEY`, `STRIPE_PUBLISHABLE_KEY`
- `SMTP_HOST`, `SMTP_USERNAME`, `SMTP_PASSWORD`, `SMTP_PORT`, `SMTP_SECURE`

---

## Target Architecture

The full five-repo product map (Datasquiz AI / Datasquiz Apps / Datasquiz Learn, shared GPU
pool, node tiers) lives in `PRD.md` §A2. **EC2 roles, single entry DNS, and default
models/services** are canonical in `docs/AI_NODE_TOPOLOGY.md` (2026-07-10).

```
ai.datasquiz.com (control plane + Apps AI gateway)   always-on · target t3.micro
ai-node.datasquiz.com  → CNAME → ai.datasquiz.com     proposed single AI entry
apps.datasquiz.com (+ learn host-aware)              always-on · target t3.micro
ai3.datasquiz.net   t3.large  LOW  non-GPU           cheap always-on / demo
ai2.datasquiz.net   g4dn.xlarge MED GPU              paid GPU + codeserver/continue (start/stop)
ai.datasquiz.net    g5.xlarge HIGH GPU               flagship (DEPLOY-01 when provisioned)
```

**Every AI-capable service on a node calls its node's LiteLLM — never provider APIs directly.**
Pool routing for Apps/Learn is Web `/api/apps/v1/*` (`lib/ai-gateway-core.js` +
`lib/routing-policy.js`, default strategy `default_first`). Live inventory and power state
are operational — see `TODO.md` and `/manage → Infrastructure`, not a static diagram here.

---

## Canonical Tenant Lifecycle

```
pending_email_verification → pending_payment → ready_to_deploy
  → deploying → shared_attaching (shared) → deployed
                                          → degraded (Script 4 failures)
```

Rejection/cancel returns to `ready_to_deploy`. Shared tenants pass through `shared_attaching` while Script 3 starts their isolated containers.

---

## Shared Hosting Node Contract

1. Deploy dedicated tenant (datasquiz) to green health checks
2. `/manage → Infrastructure → Add Node` — link deployed tenant
3. Set as default node
4. Shopfront shows shared/on-demand option
5. Shared tenants register + deploy → get `{tenant_id}.{node-domain}` and service subdomains

## Repeatable Multi-Node Bootstrap (Server 2, 3, N)

All steps are API-driven, with manual approval by operator only:

1. Register node in Infrastructure (gets `deployment_nodes.node_id`, endpoint, token).
2. Verify bridge helper status:
   - `GET /api/admin/deployment-engine/nodes/:nodeId/agent-status`
3. Install/repair helper on that node (idempotent):
   - `POST /api/admin/deployment-engine/nodes/:nodeId/setup-agent`
4. Bootstrap remote portal mount permissions (idempotent):
   - `POST /api/admin/deployment-engine/nodes/:nodeId/bootstrap-portal`
5. Submit deploy request (tenant setup/template deploy).
6. Operator approves job manually in Approvals UI/API.

Approval flow now auto-runs remote portal bootstrap when `targetNodeId` is provided, so remote deploys no longer stall on `/mnt/portal/tenants/*` permission errors.

---

## Caddy Route Contract

- Routes generated only for `tenant_services.status = 'active'`
- `planned`, `inactive`, `wiped` → no route generated
- Caddy refreshed automatically after every bridge callback completion
- Manual refresh: `POST /api/admin/server/reload`
- Fix stale service states: `POST /api/admin/tenants/:id/services/sync`
- SearXNG internal port is **8888** (not 8080)
- continue-dev routes to code-server container (not a redirect loop)

---

## Monitoring Contract

- During deployment: live script output is the primary panel (full-width)
- After deployment: deployment history + service logs accessible
- Tenant is never blind during `pending_approval|queued|deploying`
- Super-tenant dashboard (`ai.datasquiz.net`) shows pending approvals for all managed tenants

---

## Git Push
```bash
eval "$(ssh-agent -s)"; ssh-add ~/.ssh/github_datasquiz
npm run verify:prepush
git fetch origin
git status --short
git push origin main
```

`verify:prepush` runs `ui:guard` + full test suite and is required before sync/push.
