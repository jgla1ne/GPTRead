# Datasquiz_Web_AI — Codebase Guide for Claude

## How to Continue Work (agent onboarding)

Any agent picking up this repo mid-flight MUST follow this sequence:

1. **Read `PRD.md` FIRST** — product context (what this platform is, gate model G0-G14/GA-GC), canonical user flows, all 4-repo invariants, deployment models, component map.
2. **Read `TODO.md`** — single source of truth for what's next.
3. **Read `docs/LOOPS.md`** — agent pickup order, survival-mode loop, test gates, live cross-repo status.
4. **Read this file (`CLAUDE.md`)** — architecture details, key files, critical invariants for this repo
5. **Run `npm run verify:prepush`** — must be green before touching anything
6. **Make change → run `npm run verify:prepush` → verify green → commit** — one logical change per commit
7. **Update docs in same commit** — any behavior change must update the relevant CLAUDE.md table row, PRD.md, docs/LOOPS.md, and TODO.md

**AIPlatformAutomation:** lives on AI GPU nodes (`ai3.datasquiz.net:~/AIPlatformAutomation`),
NOT on this server. **NO-CLONE-01:** never `git clone` it (or any sibling authority repo)
onto web — including `.cache/`, `~/`, or `/tmp`. Read and edit only over SSH:

```bash
export SSH_AUTH_SOCK=$(ls -t ~/.ssh/agent/s.* | head -1)
ssh jglaine@ai3.datasquiz.net 'cd ~/AIPlatformAutomation && …'
```

Same ban for Apps / APPS / Learn — authority hosts only (see `AGENTS.md`, `docs/LOOPS.md` §2).

**What NOT to do:**
- Do not clone sibling repos onto web.datasquiz.net (NO-CLONE-01)
- Do not change `create-app.js` API routes without an accompanying ARCH or SPEC test
- Do not hardcode container names, ports, or service URLs — use `lib/container.js` and `lib/service-registry.js`
- Do not merge stale doc content without verifying it matches current source code
- Do not commit architecture, routing, node pool, or gate changes without updating `docs/*.dot` + regenerating SVGs

**Validation gate:** `npm run verify:prepush` — go/no-go before every push

**Diagram gate (mandatory):** Any commit affecting API surface, node pool, routing, or product gates must include updated `docs/architecture.dot` + regenerated `docs/architecture.svg`. Regenerate with:
```bash
dot -Tsvg docs/architecture.dot -o docs/architecture.svg
dot -Tsvg docs/business-flow.dot -o docs/business-flow.svg
dot -Tsvg docs/processes.dot -o docs/processes.svg
```

---

## ⚠️ CORE PRINCIPLES — never violate these

These principles have been broken before. Read them before writing any code.

| Principle | Rule | Why it was violated before |
|-----------|------|---------------------------|
| **Zero hardcoding** | Ports, service names, container prefixes MUST come from `lib/service-registry.js` and `lib/container.js`. Never write `litellm:4000` or `ai-${tenantId}-litellm` inline — use `resolveRuntimeServiceUrl(tenantId, 'litellm')` for service URLs or `containerUrl(tenantId, svc, port)` for direct container URLs. The `PLATFORM_PREFIX` (defaults to `ai`) is set once in `lib/container.js` from env — changing prefix requires only setting `PLATFORM_PREFIX` in platform.conf. | Both `tenantLitellmUrl` and gateway proxy routes had hardcoded `ai--tenantId-svc` producing wrong container names. `lib/container.js` was added to centralize this. |
| **Fully modular service stack** | Any service can be absent. Before proxying to a service, `resolveRuntimeServiceUrl` validates it exists in `service_selection_json`. Never assume LiteLLM, Ollama, or Qdrant are always present. | Gateway routes assumed LiteLLM always there; 502 instead of 503 when stack was LiteLLM-free |
| **Nothing outside /mnt** | All persistent data lives under `/mnt/<tenant>/` on the AI server, or `/mnt/portal/` on the control plane. Never write Docker volumes without absolute bind paths. Never write to `/var/lib/docker` or `/tmp` for tenant data. | Suggested moving Docker data-root to `/var/lib/docker` (the default) which breaks the EBS isolation invariant |
| **AI images on AI server EBS** | Docker images and tenant AI stacks belong on the AI server's own EBS (`/mnt/<tenant>/docker`). The control plane (`ai.datasquiz.com`) is a **lightweight web server** — it must never host tenant Docker images or AI containers. | Portal EBS was incorrectly proposed for Docker image storage |
| **Nothing under root ownership** | All tenant files and containers run as `PUID:PGID` (non-root). Only 4 whitelisted sudoers helpers exist for elevated ops (`ebs-setup`, `docker-dataroot`, `tenant-cleanup`, `bridge-control`). Never `chown root` tenant data directories. | — |
| **Fully dockerized** | Every service runs in a Docker container. No systemd services for tenant workloads. The bridge (`datasquiz-platform-bridge`) is the only non-Docker service, and only because it orchestrates Docker. | — |
| **API first** | All operations (deploy, wipe, restart, rebuild) happen through the control plane API, a bridge job, or an official authority helper that executes the same backend path. SSH is allowed as transport/recovery; it is not the product behavior. If an operator needs to do it repeatedly, there must be an endpoint for it. | `docker compose up -d --build web` was suggested as a recovery step — rejected |
| **Container naming: `ai-<tenantId>-<service>`** | Every container: `${TENANT_PREFIX}-<service>` where `TENANT_PREFIX="${PLATFORM_PREFIX}-${TENANT_ID}"` (single dash). `PLATFORM_PREFIX` defaults to `ai` — NEVER `ai-` with trailing dash (causes `ai--tenant` double-dash). Result: `ai-datasquiz-litellm`. Scripts strip trailing dash: `PLATFORM_PREFIX="${PLATFORM_PREFIX%-}"`. | PLATFORM_PREFIX stored as `ai-` produced `ai--datasquiz-*` containers; broke network references and docker run commands throughout Script 3 |
| **Shared inherited services use super-tenant prefix** | For shared tenants, LiteLLM/Ollama/Qdrant run under the **super-tenant** container namespace. `ai-acme-litellm` does not exist — it's `ai-datasquiz-litellm`. `resolveRuntimeServiceUrl` handles this automatically. Script 3 derives the prefix via `${PLATFORM_PREFIX:-ai}-${_super_tenant_id}` — never hardcoded `ai--`. | Script 3 used literal `ai--${_super_tenant_id}` (double-dash) for network lookup and LiteLLM URL |

## Multi-server architecture

```
ai.datasquiz.com  (control plane — T2.micro, lightweight)
├── datasquiz-web-ai          ← Node.js app, port 3000 (behind Caddy HTTPS)
├── datasquiz-web-ai-postgres ← Postgres, bind mount /mnt/portal/control-plane-db
├── datasquiz-web-ai-caddy    ← Caddy, handles TLS termination
└── datasquiz-platform-bridge ← Bridge (systemd, port 8787)
    Handles: control_plane_rebuild_web, control_plane_update_web, git-pull, heartbeats

ai2.datasquiz.net  (AI GPU node — g4dn.xlarge, compute-heavy)
├── EBS /dev/nvme1n1 → /mnt/ai2 (1 TB) [TENANT_ID=ai2, DATA_DIR=/mnt/ai2]
├── datasquiz-platform-bridge ← Bridge (systemd, port 8787)
│   Handles: deploy jobs, wipe, ingest, test suite — all dispatched from control plane
└── ai-ai2-* containers ← Tenant AI stack (LiteLLM, Ollama, Plane, OpenWebUI…)
    Note: ai2 container prefix is ai-ai2-* because TENANT_ID=ai2, not ai-datasquiz-*

ai3.datasquiz.net  (additional AI GPU node — TENANT_ID='ai3', DATA_DIR=/mnt/ai3)
├── EBS /dev/nvme1n1 → /mnt/ai3 (1 TB)
├── datasquiz-platform-bridge ← Bridge (systemd, port 8787, runs as `jglaine` — never root, see TODO.md 2026-07-12)
└── ai-ai3-* containers ← Wipe command: --wipe --tenant ai3
    Note (2026-07-12): confirmed live via `platform.conf` on the host — this doc previously said
    TENANT_ID='datasquiz', which was stale. The shopfront-registration flow described below
    (tenant_id derived from root domain) already completed for this host at some point without
    the doc being updated; all Script 2/3 operator commands must use `--tenant ai3`.
```

**All servers run `datasquiz-platform-bridge` as a systemd service.** The bridge is not optional — it handles heartbeats, callbacks, and job execution on all nodes.

## Shopfront registration — one consistent flow for all nodes

**Every AI node under the same operator tenant goes through the same shopfront process.** This is non-negotiable for consistency and security.

```
1. Shopfront → Register (organizationName='Datasquiz', rootDomain='ai3.datasquiz.net', dedicated, custom/enterprise)
   → System derives tenant_id 'ai3' from root domain (datasquiz already exists — domain segment used)
   → New tenants record: tenant_id='ai3', package_type='super_admin', is_server_admin=true
   **NOTE (2026-07-12):** the currently-live ai3.datasquiz.net server has already completed this
   flow — TENANT_ID='ai3' confirmed live in `platform.conf`. Wipe: --tenant ai3. (Prior revisions
   of this doc said TENANT_ID='datasquiz'/"after rebuild" — that was stale; the rebuild already
   happened.)
2. Email verification link sent → customer clicks link
3. Payment flow → checkout
4. Dashboard opens on Bootstrap Server tab for tenant 'ai3'
5. Operator generates bootstrap command via dashboard (NOT in the registration response — token via email only)
6. On the GPU EC2:  sudo bash scripts/0-complete-cleanup.sh --bootstrap --token dqinv_<token>
7. Bridge heartbeat → Setup tab unlocks
8. Configure stack independently (own services, own models, own EBS)
9. Deploy → scripts 1-4 run → tests pass
10. /manage → Tenants shows both 'datasquiz' and 'ai3' as separate super_admin nodes
```

**Rule**: The bootstrap command is NEVER returned in the registration API response. It is only accessible after email verification + payment, via the dashboard Bootstrap Server tab. This prevents token exposure in browser sessions.

**Stack independence**: each node gets its own `platform.conf`, own EBS mount (`/mnt/<tenantId>`), own Docker network, own service selection. Nodes can run different packages (one running Vision, another running large models) — there is no inheritance between peer nodes.

**`/manage` view**: all super_admin tenants (datasquiz, ai3, etc.) appear in the Tenants panel. The operator can fold them into a view showing all nodes with their actions, package type, status, and deploy controls.

**Auto-default removed (2026-05-31)**: the first linked infrastructure node no longer auto-promotes to `is_default`. Default must be explicitly set by the operator via "★ Set Default" in the AI Tenants pane. "✕ Unset Default" clears the default without removing the node.

## Server inventory contract

`deployment_nodes` is no longer "AI nodes only". The control plane must treat server roles explicitly:

| `server_type` | Meaning | Notes |
|---------------|---------|-------|
| `control-plane` | This host's own bridge/runtime entry | `bootstrapAdminTenant()` must keep `datasquiz-local` present so local bridge actions stay routable after DB resets |
| `ai-node` | GPU/shared-runtime node that can host super-tenant or shared workloads | Eligible for deployment routing and shopfront-linked tenant flows |
| `app-node` | Marketplace/apps server (for `apps.datasquiz.com`, solutions catalogs, internal app stacks) | Bootstrap metadata must persist storage intent (`portal_root`, `apps_root`, EBS devices, repo targets) before registration |

Do not route tenant AI deploy selection through non-`ai-node` records. App-server bootstrap commands must remain storage-aware and must hand app repo placement off to the marketplace bootstrap script instead of pre-cloning onto `/mnt/apps` from the control plane.

**App-node bootstrap contract (2026-05-30):**
- `/manage → Infrastructure → New Server → Apps server` generates a one-shot Script 0 bootstrap command with `--token`, `--control-plane-url`, `--api-endpoint` (auto-derived from node name), `--portal-device`, `--apps-device`, `--apps-repo`.
- `--proxyllm-endpoint` is intentionally absent from bootstrap — operator sets the AI pool link post-deploy via `/manage → Linked Servers → set-proxyllm-key`.
- `node_invite_tokens` stores: `server_type='app-node'`, `portal_root`, `apps_root`, `portal_device`, `apps_device`, `clone_path`, `app_repo`, and a legacy `story_repo` column that now carries the generic apps monorepo target for backward compatibility.
- `deployment_nodes` seeds a first-class inventory row at invite generation time (`status='bootstrap_issued'`), updated to `active` on first heartbeat.
- Canonical marketplace runtime source is at `apps.datasquiz.net` — never create a local writable clone of `Datasquiz_Apps_AI` on this host; SSH to the authority host instead.

**App-node re-bootstrap (credential rotation / password change):**
- `POST /api/admin/deployment-engine/nodes/:nodeId/rebootstrap` — generates a new `dqinv_` invite token using stored metadata from `deployment_nodes` and returns a fresh Script 0 bootstrap command.
- Returns a new bootstrap command identical to the original, with a fresh token.
- Operator SSHs to the apps server and runs the command. The server re-registers with fresh auth.
- This is the correct path for: unix password change, admin token rotation, or recovering from a broken install.
- Linked Servers now expose node-scoped `🔐 Agent` / `⚡ Setup Agent` controls too, reusing `GET|POST /api/admin/deployment-engine/nodes/:nodeId/{agent-status|setup-agent}` for helper repair without a full re-bootstrap.

**Infrastructure panel — three-pane layout (2026-05-30):**
```
/manage → Infrastructure Nodes
├── Control Plane  — local bridge card + inline agent setup (collapsed <details>)
│   Inline fields: [deploy user] [sudo password] [Run Agent Setup] [Status] [Bridge]
│   No separate monolithic panel — agent setup is per-server inside its pane
├── AI Tenants     — remote AI nodes (remoteAiNodes); unlinked tenants activate inline
│   Per card: [Ping] [KPI] [Agent Status] [⚡ Setup Agent] [Set Default] [Remove]
└── Linked Servers — app-node records from deployment_nodes where server_type='app-node'
    Per card: [Ping] [🔐 Agent] [⚡ Setup Agent] [↺ Re-bootstrap] [✕ Revoke]
    Shows: heartbeat status, portal root, apps root, current status pill
    Appears automatically when apps server heartbeats after bootstrap
```

**"Link Node" removed:** The bootstrap flow auto-registers nodes. Quick-link (activate an already-deployed dedicated tenant as an AI infrastructure node) lives inline in the AI Tenants pane as a collapsible section.

**Event-driven catalog refresh:**
- `APPSPlatformAutomation` is the current upstream monorepo for marketplace apps. Older references to `story_repo` / `Datasquiz_Apps_AI` are legacy compatibility only.
- On merge to main, a GitHub Actions workflow calls the apps server's catalog refresh endpoint.
- Apps server runs `git pull` + rescan of `apps/*/package.json` → new app surfaces in the shopfront automatically.

## What this repo is
The **control plane** for Datasquiz AI Platform. A Node.js/Express app (port 3000 inside Docker) that manages multi-tenant AI stacks. It stores tenant config, drives the approval→deploy→test→rebuild flow via a bridge API, serves tenant dashboards, and holds the product catalog.

## Architecture in 60 seconds

```
Browser → Caddy (HTTPS) → datasquiz-web-ai (port 3000)
                                    ↓
                         postgres (bind: /mnt/portal/control-plane-db)
                                    ↓ operator approves job
              datasquiz-platform-bridge (port 8787, control plane)
                                    ↓ dispatches to AI node bridge
              datasquiz-platform-bridge (port 8787, ai2.datasquiz.net)
                                    ↓
              AIPlatformAutomation scripts 1→2→3→4 on ai2
                                    ↓
              ai-ai2-* containers on /mnt/ai2/ (TENANT_ID=ai2)
                                    ↓ bridge callback on success
              control plane marks tenant 'deployed'
                                    ↓ triggers web rebuild
              datasquiz-platform-bridge (control plane) rebuilds web container
```

## Complete deployment lifecycle

```
1. Tenant submits wizard → POST /api/tenant/:id/templates/:templateId/deploy
   → creates deployment_jobs row (status: pending_approval)

2. Operator approves in /manage:
   POST /api/admin/tenants/:tenant/jobs/:id/approve { ebsDevice, targetNodeId }
   → job status: running
   → control plane dispatches to ai2 bridge:
     POST http://ai2.datasquiz.net:8787/v1/control-plane/jobs
     Authorization: Bearer <platform_api_token>

3. Bridge on ai2 guards:
   - nodeIsActive check (billing enforcement)
   - storageReady check (Docker + containerd must both be on /mnt/)
   → executes scripts sequentially:
     Script 1: mount EBS, generate docker-compose.yml, write platform.conf
     Script 2: generate compose, start all containers
     Script 3 --health-check: configure services, verify health
     Script 4: run T0-T76 automated test suite

4. Bridge callbacks:
   POST https://ai.datasquiz.com/api/platform-bridge/jobs/:id/callback
   { status: "succeeded"|"failed", exitCode, outputTail, report, deploymentStage }

5. On success:
   - Control plane marks tenant 'deployed'
   - Triggers web rebuild: dispatches control_plane_rebuild_web to LOCAL bridge
     → bridge runs: cd Datasquiz_Web_AI && git pull && docker compose up -d --no-deps web

6. On failure:
   - Control plane marks tenant 'failed' or 'degraded'
   - If PLANE_API_KEY set: spawns scripts/plane-sync.js to create Plane issue
```

## Key files

| File | Purpose |
|------|---------|
| `server.js` | Entry point — connects to DB, bootstraps admin tenant, starts Express |
| `create-app.js` | Remaining API routes (~4616 lines). One file, one function `createApp()` — being split into `routes/*.js` per ARCH-API-REFACTOR-01; phases 01a-01e are already extracted. |
| `lib/ai-gateway-core.js` | ARCH-API-REFACTOR-01 Phase 00 — shared AI gateway: `resolveRuntimeServiceUrl`, `tenantLitellmUrl`, `proxyToLitellm`, `resolveAppsLitellmTarget`, `requireAppNodeAuth`, node selection/round-robin. Factory `createAiGatewayCore({ db, logOp })`, used by Apps Gateway + Corporate API Gateway routes. |
| `routes/tenant-api-gateway.js` | ARCH-API-REFACTOR-01 Phase 01a — Corporate API Gateway routes (`/api/tenant/:id/v1/*`, tenant OpenAPI/SDK, webhooks). `registerTenantApiGatewayRoutes(app, ctx)`, consumes `ctx.aiGateway`, `ctx.requireTenantAccess`, `ctx.requireScope`, and `ctx.catalogLoader`. |
| `routes/apps-gateway.js` | ARCH-API-REFACTOR-01 Phase 01b — Apps Gateway routes (`/api/apps/v1/chat/completions`, `/images/generations`, `/models`, `/gateway-info`). `registerAppsGatewayRoutes(app, ctx)`, consumes `ctx.aiGateway` (Phase 00). |
| `routes/admin-infrastructure.js` | ARCH-API-REFACTOR-01 Phase 01c — Admin infrastructure routes (~45): super-admin node registry (`/api/admin/super-admins/*`, `/api/admin/super-admin-nodes/*`), deployment-engine node lifecycle/bootstrap/adopt/heartbeat (`/api/admin/deployment-engine/nodes/*`), and `/api/admin/nodes/*` (sync-scripts, models, bulk-overview). `registerAdminInfrastructureRoutes(app, ctx)`, consumes `ctx.db`, `ctx.options`, `ctx.isAdminRequest`, `ctx.logOp`, `ctx.catalogLoader`, `ctx.resolveNodeBridge`. Heartbeat token rotation now falls back to the apps manage action when the raw bridge path is unreachable. |
| `routes/ci-webhooks.js` | CI-WEBHOOK-01 (2026-07-12) — GitHub Actions `workflow_run` webhook receiver (`POST /api/webhooks/github`, HMAC-SHA256 signature via `GH_WEBHOOK_SECRET`, `X-Hub-Signature-256`) and the canonical CI status read (`GET /api/admin/ci-status`). Replaces `gh` CLI polling (needs `GH_TOKEN` no host has — CI-GH-AUTH-01) and reading the operator's email inbox as CI-status sources. Persists latest status per `(repo, workflow, branch)` in `ci_workflow_status` (schema in `lib/schema.js`) plus a full history entry via `logOp("ci_workflow_completed", ...)`. `registerCiWebhookRoutes(app, ctx)`, consumes `ctx.db`, `ctx.options`, `ctx.isAdminRequest`, `ctx.logOp`. Requires `express.json({ verify })` raw-body capture (`create-app.js`) — GitHub's HMAC is computed over exact raw bytes. Setup: `docs/runbooks/CI_OPERATOR_SETUP.md` §CI-WEBHOOK-01. `scripts/wait-for-gha.sh` tries this endpoint first, falling back to `gh` CLI only if unconfigured. |
| `routes/admin-tenants.js` | ARCH-API-REFACTOR-01 Phase 01d — Admin tenant lifecycle routes (~48): use-case admin, `/api/admin/tenants/*`, `/api/admin/billing/*`, `/api/admin/packages/*`, `/api/admin/actions/*`, deploy approval/job flows, service sync, stack actions, analytics, and EBS snapshot admin. `registerAdminTenantsRoutes(app, ctx)`, consumes `ctx.db`, `ctx.options`, `ctx.isAdminRequest`, `ctx.logOp`, `ctx.catalogLoader`, `ctx.getServerInfo`, `ctx.assertLicenseActive`, `ctx.ensureNodePortalBootstrap`, `ctx.syncPackagesWithCatalogDefaults`, `ctx.serviceActions`, and `ctx.serviceKeyPattern`. |
| `routes/admin-system.js` | ARCH-API-REFACTOR-01 Phase 01e — Admin server/system routes (~42): `/api/admin/server*`, `/api/admin/system`, `/api/admin/control-plane/*` (redeploy-and-sync, plane-sync), `/api/admin/credentials/*`, `/api/admin/broadcast/*`, `/api/admin/support/*`, `/api/admin/service-lab/*`, routing-history, platform-activity, repair-schema. `registerAdminSystemRoutes(app, ctx)`, consumes `ctx.db`, `ctx.options`, `ctx.isAdminRequest`, `ctx.logOp`, `ctx.catalogLoader`, `ctx.getServerInfo` (shared with `routes/admin-tenants.js`), `ctx.reloadServerConfiguration`, `ctx.restartServerProcess`, `ctx.runPlaneSync`. |
| `routes/tenant-portal.js` | ARCH-API-REFACTOR-01 Phase 01f — Tenant portal self-service routes (~43): `/api/tenant/:tenantId/*` non-Gate-12 paths (billing, quota, plan, config-template, deployment-stream, jobs, credentials, metrics, model-inventory, configure-models, support, generate-node-token, etc.) plus `/api/tenant/access`. `registerTenantPortalRoutes(app, ctx)`, consumes `ctx.db`, `ctx.options`, `ctx.catalogLoader`, `ctx.getServerInfo`, `ctx.requireTenantAccess`, `ctx.requireScope`, `ctx.isAdminRequest`, `ctx.logOp`, `ctx.verifyLoginCaptcha`, `ctx.setCookie`, `ctx.http`, `ctx.baseDir`, `ctx.serviceActions`, `ctx.serviceKeyPattern`. |
| `routes/public-and-internal.js` | ARCH-API-REFACTOR-01 Phase 01g — Public shopfront + internal service routes (~40): `/api/platform-bridge/*`, `/api/use-cases/{generate,compose,deploy-ready}`, `/api/shopfront/*`, `/api/public/*`, `/api/register`, `/api/verify-email`, `/api/pay`, `/api/payment/*`, `/api/webhooks/*`, `/api/check-*`, marketplace billing, `/api/internal/*`, `/api/health/*`, `/api/deployment-router/*`. `registerPublicAndInternalRoutes(app, ctx)`, consumes `ctx.db`, `ctx.options`, `ctx.catalogLoader`, `ctx.isAdminRequest`, `ctx.logOp`, `ctx.verifyRegistrationCaptcha`, `ctx.assertLicenseActive`, `ctx.setCookie`, `ctx.loadPublishedUseCases`, `ctx.resolveAppsLitellmTarget`, `ctx.registrationAttempts`. Exports `syncServicesViaBridge`, `parseScriptOutputEvents`, `selectDeploymentNode` for reuse/tests. |
| `app.js` | All frontend UI (~12000 lines). SSR HTML + inline JS. No framework |
| `lib/catalog.js` | Product catalog: plans, services per plan, actions, quotas |
| `lib/service-registry.js` | Every service definition: eKey, port, routing, wizard fields |
| `lib/container.js` | **Single source of truth for `PLATFORM_PREFIX`** — exports `containerName(tenantId, svc)`, `containerUrl(tenantId, svc, port)`. All container DNS references MUST use these. Never hardcode `ai-tenantId-svc` inline. |
| `lib/repository.js` | All DB queries. No ORM. pg Pool + raw SQL |
| `lib/job-runner.js` | Executes approved deployment jobs (local legacy or HTTP bridge mode) |
| `lib/schema.js` | DB migrations — `initSchema()` runs on every startup (idempotent) |
| `lib/platform-bridge.js` | Bridge communication helpers |
| `scripts/plane-sync.js` | Syncs failed deployments to Plane as issues (spawned post-callback) |

## Tenant lifecycle

```
register → pending_email_verification
         → ready_to_deploy          (after email verify + payment)
         → deploying                (after operator approves in /manage)
         → shared_attaching         (shared only: Script 2 guard fired, waiting for Script 3 containers)
         → deployed                 (dedicated: bridge callback succeeded / shared: DQ_STAGE=shared_containers_started)
         → degraded                 (Script 4 failures — containers running but checks failed)
         → wiped                    (after wipe_clean job succeeds)
```

**Shared tenant lifecycle detail:**
- Script 2 exits at SHARED TENANT GUARD, emits `DQ_STAGE=shared_guard_applied` on stdout
- Bridge parses stdout for `DQ_STAGE=<code>` and forwards as `callback.deploymentStage`
- Control plane sets `shared_attaching` (not `deployed`) when `deploymentStage === "shared_guard_applied"`
- Script 3 `--health-check` calls `start_shared_tenant_containers()`, then emits `DQ_STAGE=shared_containers_started`
- Control plane advances from `shared_attaching` → `deployed` on that signal

**`ready_to_deploy` — dedicated tenants:** These tenants have NO server running at `dashboardHost` yet. Dashboard opens on Bootstrap Server tab by default (`firstTab="bootstrap"`) because the GPU node has not yet been registered. Setup tab has `pointer-events:none` until a bridge heartbeat confirms node registration. Apps tenants with `activation.status` starting with `pending` should show explicit account-setup copy instead of implying the purchase vanished.

Shared tenants: `deployment_type=shared`, `shared_hardware_node_id` → super-tenant DB id.

## Bridge communication model

**This repo (`ai.datasquiz.com`) is the control plane.** Nodes (`ai2.datasquiz.net`) run the AI stacks. All control plane URLs point to `ai.datasquiz.com`.

**Job dispatch to remote node:**
```
POST http://ai2.datasquiz.net:8787/v1/control-plane/jobs
Authorization: Bearer <platform_api_token>          ← from deployment_nodes.platform_api_token
{ jobId, tenantId, jobType, ebsDevice, context, callback: { url, token } }
```

**Multi-server shared tenant:**
- `executeHttpBridgeJob` looks up `tenants.shared_hardware_node_id`
- Joins to `platform_super_admins` to get `api_endpoint` + `platform_api_token`
- Calls bridge at `api_endpoint` with `platform_api_token` (not `node_api_token`)

**Bridge token model — two distinct tokens per node:**

| Token | Direction | Stored in | Used for |
|-------|-----------|-----------|----------|
| `PLATFORM_API_TOKEN` (dqp1_...) | Control plane → bridge | `deployment_nodes.platform_api_token` | Job dispatch, disk fetching, git-pull, admin commands |
| `CP_NODE_TOKEN` (dqn1_...) | Bridge → control plane | `deployment_nodes.node_api_token` | Heartbeat validation ONLY |

Do NOT confuse these tokens. Dispatch always uses `platform_api_token`.

**Callback security:**
- `deployment_jobs.callback_token` — random 32-byte hex per dispatch
- Callback endpoint validates per-job token; falls back to global `PLATFORM_CALLBACK_TOKEN`
- `/api/internal/quota/exceeded` and `/api/internal/quota/reinstated` also require `PLATFORM_CALLBACK_TOKEN` Bearer

**Bridge → Control plane heartbeat (every 60s):**
```
POST https://ai.datasquiz.com/api/deployment-engine/nodes/:nodeId/heartbeat
Authorization: Bearer <CP_NODE_TOKEN>
```
Heartbeat payloads now also include `bridgePid`, `bridgeUid`, and `managedBySystemd` so the control plane can detect unmanaged runtimes and emit a `node_offline` alert instead of relying on stale status alone.

**`datasquiz-local` node:** `bootstrapAdminTenant` always upserts `datasquiz-local` into `deployment_nodes`. This represents the bridge on the control plane host itself. If offline in UI, first use the server restart/API recovery path when the Web app is healthy; use `systemctl restart datasquiz-platform-bridge` only as break-glass SSH recovery when the bridge is too dead to accept API work. It handles `control_plane_rebuild_web` and `control_plane_update_web` — required on every server.

## Bridge guards (in order — each rejects before the next)

When bridge receives `POST /v1/control-plane/jobs`:
1. **Auth** — `requireAuth()` validates `PLATFORM_API_TOKEN` Bearer
2. **nodeIsActive** — `false` when billing suspended → 403
3. **storageReady** — Docker + containerd must both have data roots on `/mnt/` → 503 if not
4. **dispatchJob** → execute

## Automated testing

T0-T76 suite runs on every deploy via `AIPlatformAutomation/scripts/4-run-tests.sh`. Bridge reads the JSON report from `${DATA_DIR}/reports/deploy-tests-<timestamp>.json`. See `TESTING.md` for test domain doctrine.

Control plane gates:
```bash
npm test                # node:test suite; use the TAP summary as truth
npm run verify:prepush  # go/no-go gate before every push
```

## Plane integration

Plane (project management) is included in coder+ plans. Key config: `PLANE_API_URL`, `PLANE_API_KEY`, `PLANE_PROJECT_DE`. On failed deployment: `scripts/plane-sync.js` is spawned with `PLANE_DEPLOYMENT_JSON` env var — creates a Plane issue automatically. **If PLANE_API_KEY is empty, failure is silent** — no error, no issue. Pre-deploy validation of PLANE_API_KEY is a known gap (P2).

## Ingestion pipeline

Config in `platform.conf`: `ENABLE_INGESTION`, `INGESTION_METHOD=rclone`, `GDRIVE_SERVICE_ACCOUNT_JSON`, `GDRIVE_FOLDER_ID`, `RCLONE_POLL_INTERVAL`. Tenant actions: `sync-run` (rclone + embed + upsert), `ingest-existing` (skip sync), `test-pipeline` (probe only).

## Shared tenant service model

- **Isolated per-tenant** (own containers): OpenWebUI, code-server, rclone
- **Inherited from super-tenant** (shared infra): LiteLLM proxy, Qdrant, Ollama — container names `ai-datasquiz-litellm/qdrant/ollama`
- Caddy routes inherited services to super-tenant container via `refreshCaddyRoutes()` (reverse_proxy, not redirect)

## Configuration — platform.conf

All configuration lives in `platform.conf` (gitignored). `docker-compose.yml` loads it via `env_file: - ./platform.conf`. Never put secrets inline in `docker-compose.yml`.

| Variable | Purpose | Generated by |
|----------|---------|-------------|
| `CONTROL_PLANE_AUTH_KEY` | Admin auth token (dqcp_ prefix) | Script 0 --bootstrap |
| `PLATFORM_API_TOKEN` | Control plane → bridge job dispatch auth (dqp1_ prefix) | Script 0 --bootstrap |
| `PLATFORM_CALLBACK_TOKEN` | Bridge → control plane callback auth (dqcb_ prefix) | Script 0 --bootstrap |
| `AUDIT_SIGNING_KEY` | HMAC key for audit chain tamper-evidence | Script 0 --bootstrap |
| `SERVER_ADMIN_EMAIL` | Receives deploy success/failure notifications | Operator |
| `DATABASE_URL` | Postgres connection string — written by Script 1 | Script 1 persist_env() |
| `SMTP_*` | Email credentials | Operator |
| `STRIPE_*` | Payment keys | Operator |
| `LITELLM_GROQ_KEY` | Groq API key for LiteLLM external provider fallback | `POST /api/tenant/:id/configure-models` with `groqKey` (ARCH-WEB-04) |
| `LITELLM_GEMINI_KEY` | Gemini API key for LiteLLM external provider fallback | `POST /api/tenant/:id/configure-models` with `geminiKey` (ARCH-WEB-04) |
| `LITELLM_OPENROUTER_KEY` | OpenRouter API key for LiteLLM external provider fallback | `POST /api/tenant/:id/configure-models` with `openrouterKey` (ARCH-WEB-04) |

**ARCH-WEB-04 dispatch flow:** `configure-models` endpoint extracts `groqKey`, `geminiKey`, `openrouterKey` from request body → encodes them as params in the `platform://tenant_action` command hint → bridge `tenantActionCommand("configure-models", params)` exports `LITELLM_GROQ_KEY`, `LITELLM_GEMINI_KEY`, `LITELLM_OPENROUTER_KEY` via `export VAR=value && bash script3.sh ...`. Response exposes `externalProviders: ["groq",...]` (names only). UI: collapsible "External Provider Fallback Keys" section with 3 password inputs; inputs cleared + placeholder set to `[configured]` on success.

## GitHub tokens & PAT model (consolidated 2026-07-18)

Distinct from the platform's own bridge/admin tokens above — these authenticate *this repo's
automation* against GitHub itself (CI checkout, secret rotation, Actions polling). Two failure
incidents this platform has actually hit are folded into this section so the lesson isn't lost
in a TODO row again.

**GitHub fine-grained PAT permissions are separate axes, not a single "read/write" toggle:**

| Permission | Grants | Does NOT grant |
|---|---|---|
| `Contents: Read` | `git clone`/checkout of the repo in CI | Writing files, writing secrets |
| `Contents: Read+Write` | Above, plus pushing commits | Writing Actions secrets/variables |
| `Secrets: Write` | `PUT /repos/{owner}/{repo}/actions/secrets/{name}` (what `gh secret set` uses) | Nothing else — this is its own separate permission |
| `Actions: Read` | `gh run list`, polling workflow status | Triggering/cancelling runs |
| `Actions: Read+Write` | Above, plus `workflow_dispatch`, re-running jobs | — |

A token scoped `Contents:Read` only will `403 Resource not accessible by personal access token`
on any Actions-secrets write, even though the token is otherwise perfectly valid — this looks
like an auth failure but is a **scope** failure. Diagnose by checking the exact verb: `403` +
"Resource not accessible" = right token, wrong permission axis; `401` = wrong/expired token
entirely.

**Tokens in active use:**

| Token | Lives in | Used for | Scope |
|---|---|---|---|
| `CROSS_REPO_PAT` | GitHub Actions repo secret on `Datasquiz_Apps_AI` (and mirrored to sibling repos as needed) | CI checkout of sibling repos (`APPSPlatformAutomation`, `Datasquiz_Web_AI`) during `Validate Marketplace`/`Validate Browser UI`/`journey-onboard` workflows | `Contents: Read` + `Actions: Read` across the 5 platform repos — **no** `Secrets: Write` |
| `datasquiz-ci-cross-repo-read` | `~/.config/datasquiz/gh.env` on web + apps hosts (`ci-gh-auth-setup.sh --write`) | Local `gh run list`/`gh api` polling from authority hosts (CI-GH-AUTH-01), fallback/debug only — the webhook-based `CI-WEBHOOK-01` path is primary and needs no token | Same as `CROSS_REPO_PAT` (same underlying PAT, different delivery mechanism) |
| `GH_WEBHOOK_SECRET` | Web `platform.conf` | HMAC-SHA256 verification of inbound GitHub Actions `workflow_run` webhooks (`routes/ci-webhooks.js`) | Not a GitHub-side token at all — this is Web's own shared secret with the webhook sender |

**A GitHub PAT is a *repo-owner-private* credential — it must never reach a customer/tenant node.**
No `node_invite_tokens` row, tenant `platform.conf` template, or `dqinv_`-token-driven bootstrap
command may ever interpolate a GH token/PAT value. This is enforced by convention today (see
`CI-PAT-DEPLOY-SCOPE-01` in `TODO.md` for the still-open backend-automation design that will make
it enforced by a regression test instead).

**Incident history (both closed, mechanism still manual — see `CI-PAT-DEPLOY-SCOPE-01`):**
1. `CROSS_REPO_PAT` silently went stale (~2 weeks unnoticed) after a fine-grained PAT
   regeneration never propagated to the Actions secret value — broke CI checkout on every push
   until the operator caught it via GitHub's own failure-notification emails, not this platform's
   own tooling. Root lesson: a hand-placed token in a GitHub secret has zero drift detection.
2. An agent attempt to `gh secret set` the regenerated value programmatically hit the exact
   `403 Resource not accessible` scope failure described above — confirmed the token was valid
   but lacked `Secrets: Write`, requiring a manual paste into GitHub's web UI. This is the
   concrete case the `CI-PAT-DEPLOY-SCOPE-01` backend-action design (a `/manage`-exposed,
   human-triggered secret-rotation action calling GitHub's REST API directly) exists to close.

**Rotating any of the above:** generate a new fine-grained PAT (GitHub → Settings → Developer
settings → Fine-grained tokens), scope it to exactly the repos + permissions in the table above,
paste the value into the relevant GitHub Actions secret via the web UI (no programmatic path
exists yet), and update `~/.config/datasquiz/gh.env` on any host using the local-polling fallback.

## Job types

| job_type | When dispatched | EBS required | Approval required |
|----------|----------------|--------------|-------------------|
| `deploy` | First-time full deployment | Yes | Yes (operator) |
| `deploy_config_template` | Tenant saves wizard template and requests deploy | Yes | Yes (operator) |
| `post_deploy_health_check` | Infrastructure health check (Script 3 `--health-check`) | No | No |
| `run_tests` | On-demand T0-T76 test suite (Script 4) — health check layer | No | No |
| `wipe_clean` | Tenant wipe | No | Yes (operator) |
| `ingest`, `ingest-skip-sync`, `test-pipeline`, `sync-run`, `wipe-ingestion` | Tenant actions | No | No (customer-initiated) |

`deploy_config_template` behaves identically to `deploy` — same EBS selection, approval flow, web rebuild on success.

`run_tests` dispatches Script 4 independently. Accessible via:
- `POST /api/admin/tenants/:tenantId/stack-action` `{ action: "run-tests" }` — per-tenant
- `POST /api/tenant/:superTenantId/run-tests-all` — all managed shared tenants (IS_SERVER_ADMIN only)
- UI: "Tests" button in super-tenant Managed Tenants table; "Run Tests — All Tenants" bulk button

## Wipe process — `wipe_clean` vs `portal_wipe`

`createAdminJob()` (`lib/repository.js`) silently picks BETWEEN two different job types when an
operator requests `wipe_clean`, based on the tenant's *current DB status* at request time:

```
if (jobType === "wipe_clean" && tenant.status NOT IN ["deployed","deploying","inactive","suspended"])
  → effectiveJobType = "portal_wipe"   // DB-record-only cleanup, no infra touched
else
  → effectiveJobType = "wipe_clean"    // real infra wipe via the bridge
```

`portal_wipe` exists for tenants that registered but never got real infrastructure — nothing to
wipe on disk, so only the control-plane DB rows need cleaning up. For a tenant that DOES have
real containers/data (the common case), this heuristic only works correctly if the tenant's
`status` column accurately reflects that — **confirmed live 2026-07-18 (`SHARED-WIPE-PATH-01`)
that this can be wrong**: a shared tenant whose deploy job reported overall `failed` (due to
unrelated check failures) reverted to `ready_to_deploy` status instead of the documented
`degraded`, which is NOT in the `wipe_clean`-eligible list above — so a tenant with real,
running containers got silently downgraded to a no-op `portal_wipe`, and the wipe reported full
success while every actual resource (container, data directory, Caddy route) was left behind.

**`wipe_clean`'s real dispatch path (HTTP bridge mode):** the bridge does not call
`AIPlatformAutomation/scripts/0-complete-cleanup.sh` directly — it calls a sudoers-whitelisted
helper, `sudo -n /usr/local/bin/datasquiz-tenant-cleanup <tenantId>` (root:root, NOPASSWD), which
in turn runs Script 0 with `--auto-confirm` and **no other environment variables at all**.

**Known gap, confirmed live, not yet fixed (`SHARED-WIPE-PATH-01` in `TODO.md`):** Script 0
resolves every path (`platform.conf`, `BASE_DIR`, `DATA_DIR`, container search) from
`/mnt/<tenantId>/...` unconditionally. For a SHARED tenant, this path never existed — the real
data lives at `/mnt/<superTenantId>/<tenantId>/...` (Scripts 1-3 already handle this correctly
via `SHARED_EBS_MOUNT`/`_super_tenant_id` derivation; Script 0 never adopted the same logic).
Script 0 finds nothing at the wrong path, logs a WARN, and reports **full success regardless** —
a false-success confirmation, not a clean failure. It also has zero awareness of the per-tenant
Caddy route fragment shared tenants get (`${SHARED_EBS_MOUNT}/config/caddy/conf.d/tenant-<id>.caddy`,
written entirely outside any tenant's own directory tree), so even a path-corrected Script 0
still wouldn't remove that route. The full 3-part fix (self-contained shared-path discovery,
name-prefix container fallback since shared-tenant containers carry no compose-project label,
and Caddy-fragment removal) is fully designed and traced against ai3's real source but not yet
applied — see the `SHARED-WIPE-PATH-01` row in `TODO.md` for the exact patch.

**Until fixed, wiping a real shared tenant needs manual verification:** after any `wipe_clean` on
a shared tenant reports success, SSH-confirm directly (`docker ps -a --filter name=ai-<id>`,
`ls /mnt/<superTenantId>/<id>`, `ls /mnt/<superTenantId>/config/caddy/conf.d/tenant-<id>.caddy`)
before trusting the UI's success state. This is exactly the class of gap `DUAL-LAYER-TRUTH-01`
(below) exists to catch systematically instead of by luck.

## Node enrollment — two distinct paths into `deployment_nodes` vs `platform_super_admins`

There are two genuinely different ways a node becomes known to the platform, and they populate
**different, only-partially-overlapping tables** — conflating them causes real confusion (this
cost significant investigation time on 2026-07-18 chasing what looked like a heartbeat bug).

1. **Standard bootstrap/invite flow** (app-nodes, dedicated AI nodes provisioned via the
   Infrastructure panel's "New Server" flow): generates a `dqinv_` token → operator runs Script 0
   `--bootstrap` on the EC2 instance → node registers itself → a row is created in
   `deployment_nodes` (`node_id`, `api_endpoint`, `node_api_token`, `platform_api_token`,
   `last_heartbeat`, ...). This is the table `POST /api/deployment-engine/nodes/:nodeId/heartbeat`
   reads and writes — **a node with no `deployment_nodes` row cannot have a heartbeat recorded by
   this endpoint at all**, regardless of whether its bridge is alive and sending them.
2. **Shopfront/PSA registration flow** (super-admin AI nodes like ai3, `datasquiz`): the node
   registers through the shopfront registration flow described above and gets a row in
   `platform_super_admins` (PSA) instead — `api_endpoint`, `platform_api_token`, `is_default`,
   etc. live there. `GET /api/admin/super-admins` reports `lastHeartbeatAt` via a JOIN
   (`routes/admin-infrastructure.js`) against `deployment_nodes.last_heartbeat` — **which only
   resolves if that PSA-registered node ALSO happens to have a `deployment_nodes` row**.

**Resolved (`AI3-HEARTBEAT-INTERMITTENT-01`, 2026-07-18):** a PSA-only node's `deployment_nodes`
row does NOT flicker in and out of existence via any lifecycle bug in the node's own enrollment —
it gets soft-deleted (`status='removed'`) as **collateral damage from purging an unrelated SHARED
tenant**. `deleteTenantCascade()` marked `deployment_jobs.target_node_id` as removed on every
tenant purge, correct for a dedicated tenant (owns its node) but wrong for a shared tenant, whose
target node is the super-tenant's shared/pooled node (e.g. `ai3`) running as a guest. Confirmed
without needing DB access: the heartbeat endpoint's row lookup (`routes/deployment-engine.js`,
`SELECT ... WHERE node_id = $1`) has **no status filter**, so heartbeats kept succeeding and
logging `node_came_online` against the removed row, while every status-filtered view (node
listing, PSA `lastHeartbeatAt` join) correctly excluded it — exactly the "healthy bridge, node
missing everywhere" split this note used to describe. Fixed: the removal now only runs when the
purged tenant's own `deployment_type` is not `shared`. See `TODO.md` for the fix + regression
tests. ai3's own already-broken row still needs a one-time live fix (direct DB update or a
re-bootstrap cycle) — flagged there as the concrete next operator step.

## Critical invariants

1. **Postgres bind mount** — ALWAYS `/mnt/portal/control-plane-db`, NEVER a named Docker volume
2. **Secrets in platform.conf ONLY** — NEVER inline in `docker-compose.yml`
3. **Web deploy** — `POST /api/admin/server/redeploy-web` (admin-gated, `confirmText: "REDEPLOY WEB"`, DEPLOY-API-01) dispatches `control_plane_redeploy_web` to the local bridge, which runs `scripts/restart-web.sh` on the host: git pull + `DOCKER_BUILDKIT=0 docker build` + recreate + gitSha self-verification. The `datasquiz-web.service` unit grants a 15-minute startup budget because the host rebuild path can exceed five minutes on a cold image build. SSH-based `sudo systemctl restart datasquiz-web` / `redeploy-stack.sh web` remain as break-glass fallbacks. **`POST /api/admin/control-plane/redeploy` does NOT ship new code** — it runs inside the container and rebuilds from the container's own stale `/app`, never the host repo (2026-06-15 incident, see `docs/LOOPS.md` LOOP-03). Verify any redeploy by checking `/api/health/ready`'s `gitSha` matches `git rev-parse HEAD`.
4. **Bridge restart** — API/server restart path first; `systemctl restart datasquiz-platform-bridge` only for break-glass recovery
5. **Service registry** — `selectorName` must exactly match the string in catalog `services[]`
6. **bootstrapAdminTenant** — runs maintenance-only when the `datasquiz` tenant already exists. Auto-corrects `ready_to_deploy` → `deployed` only when a NON-LOCAL PSA record exists. Also seeds a local-bridge PSA (`api_endpoint = PLATFORM_API_BASE_URL`, `is_default = TRUE`) — but this PSA is excluded by `getDefaultSuperAdmin` and `getAvailableSharedHosts` (local-endpoint filter). It never enables shared tenant routing; use `adopt-as-super-admin` to point the PSA at a real remote node.
7. **Multi-node dispatch token** — use `psa.platform_api_token` (not `node_api_token`) for dispatch
8. **PLATFORM_CALLBACK_TOKEN** — required by `/api/internal/quota/exceeded` and `/api/internal/quota/reinstated` Bearer auth
9. **Container naming** — `ai-<tenantId>-<service>` (single dash). Scripts strip trailing dash from PLATFORM_PREFIX. Caddy routes reference the same names.

## Port allocation (AI node defaults)

**PORT-CONTRACT-01 (2026-07-15 — supersedes the earlier PORT-CONFLICT-01 note, which was wrong):**
ports have TWO meanings and one field must never carry both:

- **Container port** (`svc.port` in `lib/service-registry.js`) — fixed by the image. Both Caddies
  proxy to it (Web `refreshCaddyRoutes` emits `ai-<t>-<svc>:{port}`; Script 2
  `generate_caddyfile` hardcodes the same). Changing it to dodge a host collision 502s the route.
- **Host port** (`*_PORT` in platform.conf → `svc.hostPort` default in the registry) — the
  127.0.0.1 binding on the node. Script 2 `allocate_host_port` AUTO-BUMPS collisions to the next
  free port and persists outcomes to `${DATA_DIR}/config/port-allocations`. Default host ports can
  therefore never hard-conflict; the Web validator surfaces ONLY two services explicitly pinned to
  the same port by the operator (`lib/service-port-validation.js`).

| Service | Container port (`svc.port`) | Preferred host default (`hostPort` / Script 2) |
|---------|------|------|
| LiteLLM | 4000 | 4000 |
| OpenWebUI | 8080 | **3000** |
| Ollama | 11434 | 11434 |
| Qdrant | 6333 | 6333 |
| N8N | 5678 | 5678 |
| Grafana | **3000** | 3002 |
| Prometheus | 9090 | 9090 |
| cAdvisor | — | **9338** (not 8090) |
| Plane web | 3000 (`plane-web:3000` customRoute) | **8200** (not 8090) |
| Bifrost | — | **8289** (not 8090) |
| Hermes | 9119 (+8642 API) | 8642 |
| AnythingLLM | 3001 | 3001 |
| LibreChat | 3080 | 3080 |
| Dify | **3000** | **3040** |
| Flowise | 3000 | **3003** |
| Code Server | 8080 | **8081** |
| SignalBot | 8080 | 8080 |
| Weaviate | — (noRoute) | **8082** |
| Zep | 8000 | 8000 |
| Letta | 8283 | 8283 |
| SearXNG | 8888 | 8888 |
| Authentik | 9000 | 9000 |
| OpenClaw | 18789 | 18789 |

Wizard `*_PORT` placeholders must show the HOST default. Gate:
`test/lib-service-port-validation.test.js` (`CONTAINER_PORT_TRUTH` + `HOST_PORT_DEFAULT_TRUTH`
maps, zero-conflict-on-defaults, explicit-pin collision detection). Full contract + audit:
`docs/STACK_DEPLOYMENT_CONTRACT_AUDIT_2026-07-15.md`.

Never hardcode port numbers in compose blocks — use `${SERVICE_PORT}` variables set by `allocate_host_port`.

## Open issues

Open issues live in `TODO.md`. Operator-note hazards:
- T3.large deploy requires external provider API key (routing sim fails when no GPU + no external key) — `routes/admin-tenants.js:simulatePreDeployRouting()`
- Each AI node needs a unique admin email (ai@datasquiz.net, ai2@, ai3@) — `lib/repository.js:1729`
- `tenant_id` derived from `rootDomain` when taken — ai2.datasquiz.net → tenant `ai2` — `lib/repository.js:1680`

## Dashboard URL model

**The control plane (`ai.datasquiz.com`) is the operator admin panel — NOT the tenant dashboard.**

| URL | What it is |
|-----|-----------|
| `https://ai.datasquiz.com/manage` | Operator admin panel — 6 top-level tabs (📊 Overview, ⚡ Operations, 👥 Customers, 🖥️ Infrastructure, 💳 Billing, ⚙️ Settings), requires `dq_admin_session` cookie. **Confirmed live 2026-07-18** (`MANAGE-NAV-LABEL-DOC-DRIFT-01`) — this corrects a stale 11-item flat list that no longer matches the live UI; Monitoring/Actions/Approval-queue now live as sub-lanes inside the Operations tab. Tabs are NOT wrapped in semantic `<nav>`/`role=tablist` markup (a11y gap, not fixed) |
| `https://ai.datasquiz.net/manage` | Redirects to `/dashboard?tab=operator-admin` (super-tenant's domain — no admin cookie available cross-domain). **This domain resolves to an EC2 host in `ap-southeast-2` that is currently unreachable on any port — expected, not a bug: this is the planned high-powered GPU node, not yet provisioned. Sequencing per operator: ai2 power-on first, then this node** |
| `https://ai.datasquiz.net/dashboard` | Super-tenant (datasquiz) dashboard — OpenWebUI, LiteLLM, services, Operator Admin tab. Same currently-unreachable caveat as above until the node is provisioned |
| `https://<tenantId>.ai.datasquiz.net/dashboard` | Shared tenant dashboard (hosted on super-tenant's AI node) |

`/dashboard` resolves the tenant from the HTTP `Host` header. `/manage` on a tenant domain redirects to the Operator Admin tab in the dashboard — no admin cookie needed.

**Super-tenant managing shared tenants from dashboard:**
- `summary.managedApprovalQueue` and `summary.tenants` are fetched automatically for IS_SERVER_ADMIN tenants
- Approval queue shown in Operator Admin tab → "Approve & Deploy" calls `POST /api/tenant/:id/managed-jobs/:jobId/approve` (tenant session auth)
- No admin cookie or operator intervention required for shared tenant deploys on their own node

**Credential validation:**
- `POST /api/tenant/:id/validate-credentials` — call before deploying to test: OPENAI_API_KEY, ANTHROPIC_API_KEY, TELEGRAM_BOT_TOKEN, DISCORD_BOT_TOKEN, N8N_BASIC_AUTH_PASSWORD
- "🔍 Validate connections" button in config wizard triggers this automatically
- **Telegram**: The control plane T2.micro cannot reach `api.telegram.org` directly. Expect: `"Telegram API unreachable from control plane... token format looks valid; connectivity will be confirmed at deploy time on the AI node"`. This is normal — T66 on ai2 confirms the real token at deploy time. Only fail if the control plane *can* reach Telegram but returns a non-ok response (invalid token).
- **Discord**: Token MUST be the base64 `MTQ...` format from Discord Developer Portal → Bot → Reset Token. Hex strings (e.g. 64-char `c9c5ce...`) are NOT valid Discord bot tokens — they will return HTTP 401 immediately.
- **N8N**: Password length ≥ 8 validated at control plane; actual Basic Auth confirmed by T68 on ai2 at deploy time.
- Final confirmation of all bot/service reachability happens at T66–T71 in Script 4, not at validate-credentials time.

**Node activation required:** After a successful deploy, the GPU node appears under Infrastructure Nodes → "Pending Activation". Click Activate before the node can serve shared tenants.

**Post-deploy one-time manual steps (Signal):**
Signal requires the bot phone number to be linked before it can send/receive messages. This is a one-time step — not automated by scripts:
```bash
# On ai2, after deploy succeeds:
curl http://127.0.0.1:8080/v1/qrcodelink?device_name=Datasquiz-AI > /tmp/qr.png
# Open /tmp/qr.png, scan with Signal mobile app on the bot phone number
# Fix data dir ownership if never linked before:
sudo chown -R 1000:1000 /mnt/<tenant>/signalbot/data
```
Without linking, OpenClaw will show "Signal API not reachable" indefinitely even if the SSE proxy and containers are healthy.

## Super-admin node lifecycle

Deploy → activate: `deploy_config_template` approved → scripts 1-4 → callback → PSA created `is_active=FALSE` → Operator clicks "Activate Node" → `POST /api/admin/super-admins/:tenantId/activate`.

**ARCH-WEB-03 — N8N workflow auto-import:** config-template saved with `workflowArtifact` → persisted to `tenant_config_templates.artifact_json` (secrets stripped). On successful deploy callback, `autoImportWorkflowArtifact()` (`lib/repository.js`) queues `import-workflow` action and stamps `artifact_imported_at` so it never re-imports.

Bootstrap: shopfront register → verify email → pay → Bootstrap Server tab → generate `dqinv_` token → `sudo bash scripts/0-complete-cleanup.sh --bootstrap --token dqinv_<token>` on GPU EC2 → heartbeat → Setup tab unlocks → configure → deploy.

Adoption (node bootstrapped outside job flow): `/manage → Infrastructure → "Registered — Pending Deployment" → ⭐ Set as Default AI Node → POST /api/admin/deployment-engine/nodes/:nodeId/adopt-as-super-admin`. `bootstrapAdminTenant` seeds a local-bridge PSA that is **intentionally excluded** from `getDefaultSuperAdmin` and `getAvailableSharedHosts`.

Node removal:

| Action | Where | Removes | Use when |
|--------|-------|---------|----------|
| **✕ Remove** | Infrastructure Nodes | PSA record + deployment_node ('removed') | Maintenance, region move |
| **✕ Discard** | Pending Activation cards | PSA record + deployment_node ('removed') | Abandon failed activation |
| **☠ Full Reset** | Tenants panel | Everything + remote filesystem via bridge | Server decommissioned |

**Node reactivation (API-only, 2026-07-18):** `POST /api/admin/deployment-engine/nodes/:nodeId/reactivate`
flips a wrongly-removed node's `status` back to `active` — added as the recovery path for
`AI3-HEARTBEAT-INTERMITTENT-01` (a genuinely healthy node soft-deleted as collateral damage
from an unrelated tenant purge, root cause fixed separately). Deliberately never touches
`api_endpoint`/tokens — only flips `status`, trusting the row's existing values, since the
row itself was never actually wrong. 404s if the node isn't currently `status='removed'`.
No dedicated UI yet — a wrongly-removed node is invisible in every listing by definition, so
there's nothing to attach a button to; call directly via the admin API.

## Common mistakes

- **Bootstrap Server tab JS must be in `bindTenantControls()`** — inline scripts inside `innerHTML` are silently ignored by browsers
- **`bindAdminActions()` must never call itself** — a trailing recursive self-call causes `Maximum call stack size exceeded` when Customers → Hosting tenants lazy-loads; wire new admin handlers with `:not([data-*-wired])` guards instead (gate: `WEB-MANAGE-BIND-01`)
- **Full Reset / purge FK violations** — `deleteTenantCascade` must NULL or delete every FK into `tenants.id` before deleting the tenant row. Always add a regression test when adding a new FK.
- **`node_id` fallback in register-node must match `claimed_node_id`** — `node_invite_tokens.claimed_node_id = nodeId || apiEndpoint`; `deployment_nodes.node_id` must use the same fallback
- **`completeStripePayment` must return `deploymentType`** — without it, Stripe-paying dedicated tenants get sent to a dead external URL
- **Bootstrap command must include `--control-plane-url`** — GPU server needs the control plane URL to register back
- Adding a service to catalog but not to `service-registry.js` → wizard won't show it
- Setting `POSTGRES_VOLUME` to a name (not path) in `platform.conf` → Script 1 rejects with fail() guard
- Forgetting `--no-deps` after web rebuild — postgres gets recreated fresh
- Using `wipe_clean` job on a server that's already been nuked → bridge is gone, job hangs. Use **☠ Full Reset** instead
- Container names in routes/URLs must be `ai-<tenantId>-<service>` (single dash) — never `ai--`
- **Discord bot token format** — must be `MTQ...` base64 (from Developer Portal → Bot → Reset Token). Hex strings look plausible but return HTTP 401 immediately. If validate-credentials shows "Discord returned HTTP 401", the token format is wrong, not the permissions.
- **Telegram from control plane** — T2.micro cannot reach `api.telegram.org` directly. `validate-credentials` will always show the "API unreachable" message for Telegram. This is expected. Do not attempt to "fix" control plane networking — T66 on ai2 is the real gate.
- **`/manage` on tenant AI node Caddy** — MUST redirect to absolute URL `${_cp_url}/tenant/${TENANT_ID}/dashboard?tab=operator-admin`. A relative redirect (`/dashboard?tab=operator-admin`) is intercepted by Caddy's own `/dashboard*` block, which strips the query param. An absolute redirect to `ai.datasquiz.com/manage` requires an admin cookie that is never available cross-domain.

## Shopfront package visibility

- Switching to **Dedicated** → only Enterprise/Custom shown
- Switching back to **On-demand** → all plans shown; auto-Enterprise reverts to first shared plan
- `updateHostingPackageAvailability()` hides (not just disables) incompatible options in dropdown

## CI — GitHub Actions

`.github/workflows/sync-ai-node.yml` — triggers on push to main:
- Calls `POST https://ai.datasquiz.com/api/admin/nodes/sync-scripts` (control plane proxies to all active nodes)
- Control plane looks up each node's current `platform_api_token` from `deployment_nodes` and forwards the git-pull
- Uses `vars.CONTROL_PLANE_URL` and `vars.CONTROL_PLANE_AUTH_KEY` — **neither rotates on bootstrap**
- Required GitHub repo variables (AIPlatformAutomation repo → Settings → Variables):
  - `CONTROL_PLANE_URL` = `https://ai.datasquiz.com`
  - `CONTROL_PLANE_AUTH_KEY` = value from control plane `platform.conf` (dqcp_ prefix)
- Old variables `AI2_BRIDGE_URL` and `AI2_PLATFORM_API_TOKEN` are no longer used — can be deleted
- Scales to multiple nodes automatically: every `active` node in `deployment_nodes` is synced in parallel

## Git push
```bash
GIT_SSH_COMMAND="ssh -i ~/.ssh/github_datasquiz" git push origin main
```

## Apps Gateway (ARCH-WEB-02)

```
POST /api/apps/v1/chat/completions      → round-robin across active AI nodes
POST /api/apps/v1/images/generations    → proxies to LiteLLM /v1/images/generations (APPS-VISION-01)
POST /api/apps/v1/embeddings            → proxies to LiteLLM /v1/embeddings
POST /api/apps/v1/agents/:agentId/chat  → proxies to Letta agent messages (SHOPFRONT-COMPANION-AGENT-01 transport, no agent provisioned yet — see TODO.md)
GET  /api/apps/v1/models                → models from selected node
GET  /api/apps/v1/capability            → capability probe for a given model/route
GET  /api/apps/v1/gateway-info          → active node count + pool metadata
```

**2026-07-21 doc-drift fix:** this table previously listed only 3 of the 7 live routes in
`routes/apps-gateway.js` — confirmed via direct grep, not assumption.

**X-Preferred-Model routing hint (optional header):**
- Apps server can send `X-Preferred-Model: ollama/gemma3:4b` on any gateway request.
- The gateway fetches each node's model list from `GET <node>/v1/node/kpi` (cached 60s per node).
- Nodes whose `kpi.models` array includes the exact tag go first; others remain available as fallback.
- If no node matches (or KPI fetch fails), the gateway falls back to standard round-robin.
- This header is optional — omitting it leaves behaviour unchanged (pure round-robin).

**Implementation notes (create-app.js):**
- `nodeModelCache: Map<nodeId, { models: string[], fetchedAt: number }>` — module-level, TTL `NODE_MODEL_CACHE_TTL_MS = 60_000`.
- `fetchNodeModels(nodeId, kpiEndpoint)` — 3s abort timeout; returns `kpi.models[]` or `null` on error.
- `resolveAppsLitellmTarget(req)` — `req` parameter is now required; reads `x-preferred-model` header.

### Apps' relationship to Web, end to end (consolidated 2026-07-18)

Web (this repo) and Apps (`Datasquiz_Apps_AI`, `apps.datasquiz.com`) are separate deployments with
a narrow, specific integration surface — Apps is a **consumer** of Web's AI gateway, never a peer
or a second control plane. Four distinct mechanisms, easy to conflate:

1. **AI capability (the gateway above).** Apps calls `POST /api/apps/v1/chat/completions` etc. on
   Web with a single bearer token (`NODE_API_TOKEN`, read from `process.env` or
   `/etc/datasquiz-app-node.env` via `resolveGatewayNodeToken()`/`readNodeEnvValue()`). Web
   internally round-robins across whichever AI nodes are healthy and holds their real per-node
   LiteLLM credentials itself — **Apps never needs to know or configure anything about individual
   nodes.** This is the "one URL no matter what's enabled behind it" invariant
   (`AI-NODE-SINGLE-URL-DISCOVERY-01`, fixed 2026-07-17): `selectEngine()`
   (`Datasquiz_Apps_AI/platform-core.js`) now correctly recognizes a configured `NODE_API_TOKEN`
   alone as sufficient for `"linked-node"` AI availability, with zero dependency on the legacy
   per-node `linkedNodes` registry described in (2).
2. **Legacy direct-connect registry (`linkedNodes`), now vestigial.** An older mechanism where an
   operator manually pastes a specific node's LiteLLM proxy key into Apps via "Discover AI pool
   nodes → Connect." Confirmed live 2026-07-17 that nothing real depends on this path anymore —
   the gateway token in (1) is the one thing that actually works today. The "Discover & pair ai3"
   CTA implying this was still required was removed from Apps' Infrastructure UI
   (`AI-NODE-LINKED-UI-CLEANUP-01`, fixed 2026-07-18) with honest copy explaining the registry is
   legacy-only. Do not build new features against `linkedNodes` — it has no current purpose.
3. **Catalog refresh (event-driven, one-way Web/authority-repo → Apps).** `APPSPlatformAutomation`
   is the current upstream monorepo for marketplace apps. On merge to that repo's main, a GitHub
   Actions workflow calls Apps' catalog-refresh endpoint; Apps runs `git pull` + rescans
   `apps/*/package.json`, and new apps surface in the shopfront automatically. This is entirely
   independent of the AI gateway — an app can exist in the catalog with zero AI capability wired
   up, and a node can be perfectly healthy with zero apps referencing it.
4. **Node bootstrap/infrastructure registration (Web → Apps, one-time).** Apps itself, as a host,
   is registered as a `server_type='app-node'` row in Web's `deployment_nodes` via the same
   bootstrap/invite flow as AI nodes (see "Node enrollment" above) — this is about Apps *as
   infrastructure Web needs to reach* (heartbeat, deploy dispatch for Apps' own updates), a
   completely separate concern from Apps *consuming* the AI gateway in (1).

**When debugging "Apps says AI is unavailable":** check (1) first — `NODE_API_TOKEN` presence and
validity — before assuming anything about (2), which is very likely a red herring today.

## Corporate API Gateway (Gate 12)

```
Model:    POST /api/tenant/:id/v1/chat/completions  → LiteLLM
          POST /api/tenant/:id/v1/completions       → LiteLLM (legacy completions shape)
          POST /api/tenant/:id/v1/embeddings        → LiteLLM
          GET  /api/tenant/:id/v1/models
          GET  /api/tenant/:id/v1/health
          GET  /api/tenant/:id/v1/spend             → tenant's own LiteLLM spend
Agent:    POST /api/tenant/:id/v1/agents/:agentId/chat  → Letta :8283
          GET  /api/tenant/:id/v1/agents               → list configured agents
Knowledge:POST /api/tenant/:id/v1/knowledge/:col/search  → Qdrant :6333
          GET  /api/tenant/:id/v1/knowledge              → list collections
Workflow: POST /api/tenant/:id/v1/workflows/:id/run      → N8N :5678
          GET  /api/tenant/:id/v1/workflows              → list workflows
Method:   POST /api/tenant/:id/v1/methods/:id            → orchestrated pipeline
          GET  /api/tenant/:id/v1/methods                → list methods
Webhooks: POST/GET /api/tenant/:id/webhooks              → corporate push events
          DELETE /api/tenant/:id/webhooks/:webhookId
SDK spec: GET /api/tenant/:id/openapi.json               → branded per-tenant spec
          GET /api/tenant/:id/sdk                        → generated SDK download
Ops:      GET  /api/tenant/:id/relay/status              → gateway relay health
          POST /api/tenant/:id/dev/first-call             → guided first-API-call helper
```

**2026-07-21 doc-drift fix:** this table previously listed 8 of the 20 live routes in
`routes/tenant-api-gateway.js` — confirmed via direct grep, not assumption.

## RBAC (Gate 8)

`hasRole(req, db, options, requiredRole)` in `create-app.js`:
- Role hierarchy: viewer < operator < approver < admin < superadmin
- `admin_roles` table: `actor_id + role + scope` with CHECK constraint

## Platform Activity Log

All platform operations are persisted to `platform_activity_log` (Postgres) via `logOp()` which writes asynchronously (fire-and-forget, never blocks callers).

**Table schema:** `id, created_at, action, category, level, tenant_slug, node_id, actor, details_json`

**Categories:** `deploy` | `node` | `auth` | `quota` | `billing` | `lifecycle` | `integration` | `system`

**Sources:**
- All `logOp()` calls in create-app.js (deploy lifecycle, node events, auth, quota, billing)
- `parseScriptOutputEvents()` — parses bridge callback `outputTail` for WARN/FAIL lines from scripts (e.g. "service catalog cannot communicate") and creates `script_output_event` entries
- Node heartbeat: `node_came_online` when gap > 3 min; `node_first_heartbeat` on bootstrap; `node_offline` when a heartbeat comes from an unmanaged bridge runtime

**API:** `GET /api/admin/platform-activity?category=&level=&tenant=&nodeId=&since=&search=&limit=&offset=`
- Admin-only (x-admin-token / admin session)
- Returns: `{ events: [...], total, limit, offset }`

**UI:** `/manage → Monitoring → Platform Activity Log`
- Filter bar: category, level (error/warn/info), tenant, free-text search
- Rich rows: icon per action type, context chips (👤 tenant, 🖥 node, Job #ID), color-coded borders
- Auto-refresh every 30s; pagination 50/page
- Also shown in super-tenant dashboard → Monitoring tab (compact 20-event view)

## Routing Audit (ARCH-WEB-01)

AI gateway routing events are persisted to `platform_activity_log` via `logOp("ai_route_success"|"ai_route_failed", ...)` in `proxyToLitellm()`.

**API:** `GET /api/admin/routing-history?tenant=&nodeId=&gateway=&success=&since=&limit=&offset=`
- Admin-only (x-admin-token / admin session)
- Filters: `tenant` (slug), `nodeId`, `gateway` (path), `success` (true/false), `since` (ISO timestamp)
- Returns: `{ ok: true, events: [{ id, createdAt, tenantSlug, nodeId, node, appNodeId, gateway, model, statusCode, success, latencyMs, fallbackUsed, attempts, error }], total, limit, offset }`

**UI:** `/manage → Monitoring → Routing Audit`
- Table: date, tenant, node, model, latencyMs, success (checkmark)
- Shows last 20 routing events; refreshes on demand via "↻ Refresh" button
- Lazy-initialized when the Monitoring panel is first opened

## Quota enforcement (Gate 7)

`assertQuotaHeadroom(db, tenantSlugValue, jobType)` in `lib/repository.js`:
- Called in `executeJob()` for deploy + ingest jobs
- Reads `tenant_quota_policies` and last live `tenant_usage_snapshots`
- Missing usage snapshots render as `metricsSource: "unavailable"`; never seed or display catalog/demo metrics as tenant telemetry
- Throws with specific dimension (storage/ingestion) if over quota
- `/api/internal/quota/exceeded` and `/api/internal/quota/reinstated` require PLATFORM_CALLBACK_TOKEN Bearer
