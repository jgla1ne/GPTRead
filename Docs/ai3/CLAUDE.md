# AIPlatformAutomation — Codebase Guide for Claude

## How to Continue Work (agent onboarding)

Any agent picking up this repo mid-flight MUST follow this sequence:

1. **Read `Datasquiz_Web_AI/PRD.md` FIRST** — product context, G0-G14 gate status, 4 canonical user flows, invariants, open P0/P1, live node state. Then `Datasquiz_Web_AI/docs/LOOPS.md` for agent pickup order, loop workflow, and live cross-repo status.
2. **Read this file (`CLAUDE.md`) in full** — AI execution layer specifics
3. **Read `../Datasquiz_Web_AI/CLAUDE.md`** — control plane contract (two repos are coupled). This repo lives on AI GPU nodes, not on the control plane server.
4. **Run `cd ../Datasquiz_Web_AI && npm test`** — must be green before touching anything
5. **Make change → run `npm test` → verify green → commit** — one logical change per commit
6. **Update docs in same commit** — any behavior change must update the relevant CLAUDE.md table row and TODO.md

**Critical model sizing rule:** Match model size to GPU VRAM — deepseek-r1:70b requires ~40GB; G4DN has 16GB T4 → OOM. Safe models for G4DN: gemma3:4b ✓, deepseek-r1:7b ✓ (≤10GB). T3.large CPU-only: deepseek-r1:1.5b only.

**What NOT to do:**
- Do not change scripts without running the test suite first — 420+ tests catch regressions
- Do not merge documentation changes from previous sessions without verifying against current code
- Do not assume stale docs are accurate — `git log` and read the source

**Validation gate:** `cd ../Datasquiz_Web_AI && npm run verify:prepush`

---

## ⚠️ CORE PRINCIPLES — never violate these

These principles have been broken before. Read them before editing any script.

| Principle | Rule | Why it was violated before |
|-----------|------|---------------------------|
| **Nothing outside /mnt** | All tenant data lives under `/mnt/<tenant>/` (dedicated) or `/mnt/<super>/<tenant>/` (shared). Docker data-root is `${DATA_DIR}/docker` where `DATA_DIR=/mnt/<tenant>`. Never use `/var/lib/docker` as data-root for tenant stacks. | Script 0 cleanup wrongly suggested moving data-root to `/var/lib/docker` (the Docker default), which breaks EBS isolation |
| **Containerd root must also be on EBS** | Docker's `data-root` in `daemon.json` moves Docker metadata, but the system containerd (`containerd.io`) stores actual overlay snapshot layers at `/var/lib/containerd` by default — on the ROOT disk, not EBS. Script 0 `datasquiz-docker-dataroot` helper MUST configure BOTH: `/etc/docker/daemon.json` (data-root) AND `/etc/containerd/config.toml` (root) to point to `${EBS_MOUNT}/containerd`. Restart containerd BEFORE restarting docker. Never touch only one. | Jobs failed with "no space left on device" at `/var/lib/containerd` — Docker images went to EBS but layer snapshots filled the 50GB root disk |
| **AI images on AI server EBS only** | The AI server (`ai2.datasquiz.net`) owns its own Docker daemon and EBS. Control plane (`ai.datasquiz.com`) is a separate lightweight web server — it must never run tenant AI containers or hold their images. | Docker data-root was proposed for portal EBS — rejected. Portal EBS is for Postgres + web container only |
| **Container naming: `<PLATFORM_PREFIX>-<tenantId>-<service>`** | All containers: `${TENANT_PREFIX}-<service>` where `TENANT_PREFIX="${PLATFORM_PREFIX}-${TENANT_ID}"`. PLATFORM_PREFIX defaults to `ai` (never `ai-` with trailing dash — that causes double-dash `ai--tenant` names). Result for ai2: `ai-ai2-litellm`, `ai-ai2-ollama`. Never derive container names from `PLATFORM_TENANT_ID`; that value may describe control-plane ownership, not the physical tenant being deployed. Never reference `${TENANT_ID}-<service>` directly. **Strip trailing dash from PLATFORM_PREFIX everywhere** via `PLATFORM_PREFIX="${PLATFORM_PREFIX%-}"` before building TENANT_PREFIX. | PLATFORM_PREFIX saved as `ai-` caused TENANT_PREFIX=`ai--datasquiz`; later ai2 used `PLATFORM_TENANT_ID=datasquiz` and generated `ai-datasquiz-*`. Script 1 now writes TENANT_PREFIX from TENANT_ID only; Script 2 defaults match it. |
| **Shared inherited services use super-tenant namespace** | For shared tenants, LiteLLM/Ollama/Qdrant are **not** started per-tenant. They run under the super-tenant's namespace (`ai-datasquiz-litellm`). Script 3 must look for `config_ai-${_super_tenant_id}-network`, not `config_ai-${TENANT_ID}-network`. | Script 3 used `config_${_super_tenant_id}-network` (missing `ai-`) for shared tenant network lookup |
| **No manual Docker operations for recovery** | All stack operations go through the bridge API → control plane. Never suggest `docker compose up -d --build web` or manual ssh recovery. If a component needs restarting, there must be an API endpoint for it. | `docker compose up -d --build web` was suggested as a control plane recovery step — rejected |
| **DQ_STAGE markers are mandatory for shared tenants** | Scripts 2 and 3 MUST emit `echo "DQ_STAGE=<code>"` at state transition points. Bridge parses stdout for these markers. Without them, control plane never advances beyond `deploying` for shared tenants. | Shared tenants were stuck in `deploying` indefinitely because scripts didn't emit DQ_STAGE markers |
| **API first, zero manual commands** | The bootstrap command (`--bootstrap --token`) is the ONLY manual step ever needed on a new server. Everything after that (deploy, config, activate, wipe) is driven by the control plane API. | — |
| **No duplicate default ports** | Every service must have a unique default host port. cAdvisor=9338, Plane=8200, Bifrost=8289. Never two services sharing the same `:-<port>` default. `allocate_host_port` only prevents conflicts between enabled services — if two disabled-by-default services share a default and both are enabled, compose up fails. | cAdvisor (hardcoded 8090), Plane (8090), Bifrost (8090) all shared port 8090 — any two enabled at once caused "port already allocated" error |

## What this repo is
The **execution layer** of Datasquiz AI Platform. Five bash scripts that set up, deploy, configure, and test tenant AI stacks on the AI GPU server. Plus the HTTP bridge server that receives job dispatch from the control plane.

## Two-server architecture

```
ai.datasquiz.com  (control plane, T2.micro)
├── datasquiz-web-ai     ← Node.js app, port 3000 (behind Caddy HTTPS)
├── datasquiz-web-ai-postgres  ← Postgres, bind mount /mnt/portal/control-plane-db
├── datasquiz-web-ai-caddy    ← Caddy, handles HTTPS
└── datasquiz-platform-bridge ← Bridge (systemd, port 8787) — handles rebuild-web, heartbeat to self

ai2.datasquiz.net  (AI GPU server, g4dn.xlarge)
├── EBS mounted at /mnt/ai2 (1 TB)
├── datasquiz-platform-bridge ← Bridge (systemd, port 8787) — handles deploy jobs
└── ai-ai2-* containers ← Tenant AI stack after fresh wipe/redeploy (LiteLLM, Ollama, OpenWebUI, Plane, etc.)
```

Both servers run `datasquiz-platform-bridge`. Bridge on control plane handles `control_plane_rebuild_web` and `control_plane_update_web`. Bridge on AI node handles all tenant deploy/ingest/wipe jobs.

**`learn.datasquiz.com` (Datasquiz Learn) is not a third server in this diagram.** It is a host-aware mode of `Datasquiz_Apps_AI` running on the apps server, and it consumes this pool exactly like Apps does — via the Apps Gateway (`ai.datasquiz.com/api/apps/v1/*`), never a direct node connection. No script here treats Learn as a tenant.

## Script execution order

```
Script 0  0-complete-cleanup.sh   Wipe + bootstrap (--bootstrap --token registers node with control plane)
Script 1  1-setup-system.sh       Mount EBS, generate docker-compose.yml, write platform.conf
Script 2  2-deploy-services.sh    Generate compose, start all containers, configure rclone
Script 3  3-configure-services.sh Health check, ingestion, credentials, post-deploy config
Script 4  4-run-tests.sh          T0-T76 automated test suite (writes JSON report)
```

All scripts take `<tenant_id>` as `$1`. Scripts 1-4 source `platform.conf` for config.

## Bridge server

```
bridge/server.js          HTTP server on port 8787
  ├── POST /v1/control-plane/jobs        Receive + execute jobs
  ├── GET  /health                       Liveness check
  ├── GET  /v1/node/kpi                  Node KPI metrics (CPU, memory, GPU, disk)
  ├── GET  /v1/node/disks                Disk list with EBS usage stats (usedBytes, freeBytes, etc.)
  ├── GET  /v1/node/system               Storage readiness check — returns dockerOnEbs, containerdOnEbs, storageReady
  ├── POST /v1/node/git-pull             Pull latest scripts from GitHub (API-driven updates, no SSH needed)
  ├── GET  /v1/jobs/:id/output           Live output streaming
  └── GET  /v1/platform-config/:id       Read platform.conf for tenant
```

**`GET /v1/node/system` — pre-deploy storage verification:**
```json
{
  "runtime": {
    "dockerDataRoot": "/mnt/datasquiz/docker",
    "dockerOnEbs": true,
    "containerdRoot": "/mnt/datasquiz/containerd",
    "containerdOnEbs": true,
    "storageReady": true   ← only true when BOTH docker AND containerd are on /mnt/
  }
}
```
Always check `storageReady=true` before approving a deploy job. If false, bootstrap hasn't run yet.

**`POST /v1/node/git-pull` — API-driven script updates:**
```bash
curl -X POST http://ai2.datasquiz.net:8787/v1/node/git-pull \
  -H "Authorization: Bearer <platform_api_token>"
```
Pulls `origin/main` using the `GIT_SSH_COMMAND` with `~/.ssh/github_datasquiz`. No SSH access needed for code updates after bootstrap. SSH is debug-only; all code changes flow: git push → bridge git-pull API.

**Critical: env vars on startup** — bridge reads from `.env.bridge`:
```bash
PLATFORM_API_TOKEN=dqp1_...            # Auth token: control plane → bridge (inbound jobs)
PLATFORM_CALLBACK_TOKEN=...            # Auth token: bridge → control plane callbacks
DATASQUIZ_CONTROL_PLANE_URL=https://ai.datasquiz.com  # Control plane URL (baked in bridge/config.js)
CP_NODE_ID=<uuid>                      # This node's ID (from control plane registration)
CP_NODE_TOKEN=<token>                  # This node's auth token for heartbeat calls
DOCKER_HOST=unix:///var/run/docker.sock
TENANT_ROOT_BASE=/mnt
PORTAL_MOUNT_DIR=/mnt/portal
DEPLOY_USER=jglaine
```

**Live deployment log streaming (WEB-P1-04, bridge-side, 2026-06-10):** while a job's
spawned bash process runs, `dispatchJob()` batches stdout/stderr via
`queueDeploymentStreamChunk()` (flush on newline boundary, ~2000-byte threshold, or a 1.5s
timer) and POSTs `{tenantId, jobId, stream, chunk, at}` to
`${apiBase}/api/tenant/${tenantId}/deployment-stream` via `sendDeploymentStream()` — same
`apiBase`/token derivation as `sendCallback()` (`callback.url` host + `Bearer ${callback.token}`).
`flushDeploymentStreamBuffers()` drains any remainder when the job finishes. Feeds the Web
admin `wireAdminLiveDeploymentStream()` poller (`GET /api/tenant/:tenantId/deployment-stream/latest`).

**Bridge restart (systemd):** `systemctl restart datasquiz-platform-bridge`

## Multi-node auth tokens

Each bridge has two tokens in `.env.bridge`:
- `PLATFORM_API_TOKEN` — validates all privileged inbound requests (control plane → bridge)
- `CP_NODE_TOKEN` — sent in heartbeat Authorization header and accepted inbound only for explicit read-only KPI/GPU probes; never for jobs, credentials, Git, rotation, tenant actions, or wipe

Control plane stores both at bootstrap registration:
- `deployment_nodes.platform_api_token` = PLATFORM_API_TOKEN (used for job dispatch, /v1/node/disks)
- `deployment_nodes.node_api_token` = CP_NODE_TOKEN (used for heartbeat validation)

Do NOT confuse these tokens — they serve opposite directions.

## Node → Control plane communication

**`bridge/config.js`** bakes `https://ai.datasquiz.com` as the default control plane URL. It exports:
- `CONTROL_PLANE_URL` — always `https://ai.datasquiz.com` (NOT `ai.datasquiz.net`)
- `NODE_ID` — from `CP_NODE_ID` env var
- `NODE_TOKEN` — from `CP_NODE_TOKEN` env var
- `HEARTBEAT_INTERVAL_MS` — 60000 (60 seconds)

**Heartbeat loop (every 60s):**
```
POST https://ai.datasquiz.com/api/deployment-engine/nodes/:nodeId/heartbeat
Authorization: Bearer <CP_NODE_TOKEN>
```
Response includes `nodeStatus`. If `suspended`, bridge sets `nodeIsActive=false` — new deployments are blocked (existing tenant containers are unaffected).

**nodeIsActive guard:** Bridge rejects all incoming jobs with HTTP 403 when `nodeIsActive=false`. This is how billing enforcement works.

## Bootstrap (new server)

```bash
sudo bash scripts/0-complete-cleanup.sh --bootstrap --token <token>
```

Get `<token>` from: `ai.datasquiz.com → /manage → Operator Admin → Add Node`

This installs sudoers helpers, starts bridge on port 8787, registers this node with the control plane, and configures systemd for auto-start on reboot.

**Sudoers helpers installed (only 4 whitelisted):**
1. `datasquiz-ebs-setup` — EBS mount, validates device + mount point via regex
2. `datasquiz-docker-dataroot` — Docker + containerd root config (configures BOTH)
3. `datasquiz-tenant-cleanup` — Runs Script 0 wipe, validates tenant ID via regex
4. `datasquiz-bridge-control` — Bridge process management

No arbitrary sudo commands. Each helper validates its own inputs.

## buildCommand() — the critical function

```javascript
// bridge/server.js
function buildCommand(payload) {
  // Always uses `export VAR=val && ...` NOT `VAR=val cmd1 && cmd2`
  // Inline prefix only applies to cmd1 — export propagates to whole chain
  const envPrefix = `export SHARED_EBS_MOUNT=... DEPLOYMENT_TYPE=... && `;
  return `${envPrefix}bash script1 && bash script2 && bash script3 && bash script4`;
}
```

**Why export?** `VAR=val cmd1 && cmd2` only sets VAR for cmd1. Script 2 needs DEPLOYMENT_TYPE from Script 1's invocation.

**Shared tenant detection:** `inferTenantMetadata()` reads platform.conf and defaults non-server-admin tenants to `DEPLOYMENT_TYPE=shared`.

## Shared tenant deployment contract

When `DEPLOYMENT_TYPE=shared`:
- Script 1: skips EBS formatting, uses `SHARED_EBS_MOUNT` as data root
- Script 2: exits 0 at **SHARED TENANT GUARD** before `generate_compose()`
  - No independent full stack generated (would conflict with super-tenant on same ports)
  - Emits `DQ_STAGE=shared_guard_applied` on stdout (bridge parses this)
- Script 3 `--health-check`: calls `start_shared_tenant_containers()` for **isolated** per-tenant containers:
  - `ai-<tenant>-openwebui` (isolated UI per tenant; connects to super-tenant's LiteLLM proxy)
  - `ai-<tenant>-code-server` (isolated workspace per tenant, coder plan)
  - `ai-<tenant>-rclone` (ingestion agent, when ENABLE_INGESTION=true)
  - Emits `DQ_STAGE=shared_containers_started` (bridge forwards to control plane callback)
- **Inherited shared-infra** (run by super-tenant, NOT duplicated per shared tenant):
  - LiteLLM proxy (`ai-datasquiz-litellm`) — shared GPU compute entry point
  - Qdrant (`ai-datasquiz-qdrant`) — shared vector DB (tenant-isolated via collection namespacing)
  - Ollama (`ai-datasquiz-ollama`) — GPU inference engine
- Caddy routing for inherited services: `litellm.acme.domain → ai-datasquiz-litellm:4000` (reverse_proxy, not redirect)

## Port allocation — default host ports

Services bind to `127.0.0.1:<host_port>:<container_port>`. Each must have a unique default:

| Service | Default host port |
|---------|------------------|
| LiteLLM | 4000 |
| OpenWebUI | 8080 |
| Ollama | 11434 |
| Qdrant | 6333 |
| N8N | 5678 |
| Grafana | 3002 |
| Prometheus | 9090 |
| cAdvisor | **9338** |
| Plane web | **8200** |
| Bifrost | **8289** |
| Hermes | 8642 |

`allocate_host_port` auto-increments if a port is taken. But if a port isn't registered in the `allocate_host_port` call (e.g., hardcoded), it bypasses the mechanism. **Never hardcode a port number in a compose block** — always use the `${SERVICE_PORT}` variable set by `allocate_host_port`.

## Service Integration Contract

**ProxyLLM (LiteLLM) is the central hub on every node.** All AI traffic routes through it — never call OpenAI, Ollama, or any provider directly from service config.

Container-to-container addresses (always use these in compose env vars):
```
LiteLLM:  http://${TENANT_PREFIX}-litellm:4000/v1
Qdrant:   http://${TENANT_PREFIX}-qdrant:6333
Ollama:   http://${TENANT_PREFIX}-ollama:11434
```

Host-level addresses (for Script 3/4 running on the host, NOT inside containers):
```
LiteLLM:  http://127.0.0.1:${LITELLM_PORT:-4000}
Qdrant:   http://127.0.0.1:${QDRANT_PORT:-6333}
```

**Shared-tenant ingestion:** Script 3 `resolve_ingestion_service_urls()` targets super-tenant LiteLLM/Qdrant via container DNS; `ingestion_curl()` routes HTTP through the super-tenant Docker network when `DEPLOYMENT_TYPE=shared`.

**Learn (learn.datasquiz.com) traffic:** Instant Quiz generation and any other Learn AI calls arrive through the Apps Gateway round-robin, indistinguishable from Apps marketplace traffic at the node level — no Learn-specific routing, container, or credential exists on this repo's nodes.

## Ingestion pipeline (Script 2 + Script 3)

**Two independent data paths — both write to Qdrant but different collections:**

1. **rclone ingestion** (Script 2 setup + Script 3 `--ingest`):
   - Script 2: write `rclone.conf`, start `ai-<tenant>-rclone` container
   - Script 3: `rclone sync gdrive: /data` → embed via LiteLLM → upsert to Qdrant collection `ingestion`
   - This data is available to OpenWebUI RAG and LiteLLM-connected search

2. **AnythingLLM workspace** (Script 2 compose, Script 3 upload step ~line 4388):
   - AnythingLLM creates its own workspace-scoped Qdrant index (separate from `ingestion` collection)
   - Script 3 optionally uploads ingested files to AnythingLLM via API
   - **These are NOT automatically connected** — a document in `ingestion` does not appear in AnythingLLM unless Script 3 also uploads it

**EMBED_MODEL** defaults to `text-embedding-3-small` everywhere but is NOT persisted to platform.conf. TODO P0: add `EMBED_MODEL` to Script 2's platform.conf write.

## EBS device convention

```
/dev/nvme*  → dedicated EBS: format, mount at /mnt/<tenant>, configure Docker data-root
/mnt/*      → shared EBS: already mounted, create tenant subdir only → SHARED_EBS_MOUNT
```

Bridge `buildCommand()` detects via `payload.ebsDevice.startsWith("/mnt/")`.

## Platform.conf — key variables

```bash
TENANT_ID=datasquiz        # Tenant slug (used for container names: ai-datasquiz-*)
PLATFORM_PREFIX=ai         # Container prefix — NEVER with trailing dash (ai- causes ai--datasquiz)
TENANT_PREFIX=ai-datasquiz # Set by Script 1: ${PLATFORM_PREFIX}-${TENANT_ID}
DATA_DIR=/mnt/datasquiz    # Or /mnt/datasquiz/acme for shared
DEPLOYMENT_TYPE=dedicated  # or shared
SHARED_EBS_MOUNT=/mnt/datasquiz  # Set by bridge for shared deployments

# External LLM provider fallback (ARCH-AI-01 — optional, collected interactively in Script 1)
LITELLM_GROQ_KEY=          # Groq API key; Script 2 adds groq/llama3-70b-8192 to fallback_models when set
LITELLM_GEMINI_KEY=        # Gemini API key; Script 2 adds gemini/gemini-1.5-flash when set
LITELLM_OPENROUTER_KEY=    # OpenRouter API key; Script 2 adds openrouter/auto when set
                           # Absence is valid — fallback block not written if all three are empty

# Ingestion
ENABLE_INGESTION=true
INGESTION_METHOD=rclone    # Always 'rclone'; GDRIVE uses RCLONE_REMOTE=gdrive
RCLONE_REMOTE=gdrive
GDRIVE_FOLDER_ID=1BxiMVs0...
GDRIVE_CREDENTIALS_FILE=/mnt/datasquiz/config/service-account.json
GDRIVE_SERVICE_ACCOUNT_JSON='{"type":"service_account",...}'  # Inline blob

# LiteLLM external fallback keys (ARCH-AI-01 — priority-3 cloud fallback)
# These are NOT added to model_list; they go into router_settings.fallback_models.
# LiteLLM uses them automatically when GPU/Ollama cannot serve a request.
LITELLM_GROQ_KEY=gsk_...      # Groq: fallback via groq/llama3-70b-8192
LITELLM_GEMINI_KEY=AIza...    # Gemini: fallback via gemini/gemini-1.5-flash
LITELLM_OPENROUTER_KEY=sk-or-...  # OpenRouter: fallback via openrouter/auto

# User isolation (non-root)
PUID=1001                  # Deploy user UID
PGID=1001                  # Deploy user GID
```

## Script 3 dispatch table

```
--health-check       show_health_status() [+ shared tenant container start]
--ingest             run_ingestion_pipeline(skip_sync=false)
--ingest --skip-sync run_ingestion_pipeline(skip_sync=true)
--wipe-ingestion     wipe_ingestion_folder()
--test-pipeline      test_full_pipeline()
--show-credentials   show_credentials()
--refresh-caddy-routes  refresh Caddy config via control plane API
--backup             backup_tenant_data()
```

## T0-T76 test suite (Script 4)

| Suite | What it checks |
|-------|---------------|
| T0 | platform.conf exists, TENANT_ID matches, EBS device is not portal |
| T1 | All tenant containers running and healthy |
| T2 | HTTPS routes (topology-aware: shared vs dedicated) |
| T4 | LiteLLM endpoint reachable, embedding model available |
| T6 | Docker compose config validates |
| T55 | IS_SERVER_ADMIN flag |
| T57 | MCP gateway disabled explicitly |
| T58 | LLM provider flags readable |
| T62 | Continue.dev config.json exists |
| T63 | Qdrant ingestion collection |
| T65 | Hermes gateway checks |
| T66 | Telegram bot identity (`getMe`) |
| T67 | Discord bot identity (`users/@me`) |
| T68 | N8N `/healthz` with Basic Auth |
| T69 | Dify `/v1/info` health |
| T70 | LiteLLM model execution (test completion, not just health) |
| T71 | OpenClaw channel workers — running + no EACCES startup errors |
| T74 | Bot startup channel heartbeat sent (Telegram/Discord/Signal sentinel file, fallback to log scan) |

## Critical invariants

1. **POSTGRES_VOLUME in .env.bridge** — must be absolute path like `/mnt/portal/control-plane-db`, NEVER a Docker volume name string
2. **Script 1 guard** — `generate_compose()` rejects POSTGRES_VOLUME that doesn't start with `/`
3. **envPrefix** — always `export VAR=val && cmd` not `VAR=val cmd` (inline only applies to first command)
4. **Shared tenant Docker network** — `config_ai-datasquiz-network` (note single dash, not double)
5. **Container naming** — `${TENANT_PREFIX}-<service>` = `ai-<tenant_id>-<service>` (single dash)
6. **PLATFORM_PREFIX** — store without trailing dash. Always strip: `PLATFORM_PREFIX="${PLATFORM_PREFIX%-}"`

## Three-tier GPU model (2026-06-06)

| Tier | Node | Instance | VRAM | Safe models | OLLAMA_WIPE_OLD |
|------|------|----------|------|-------------|-----------------|
| HIGH | ai.datasquiz.net | G5 (A10G) | 24GB | deepseek-r1:32b, gemma2:27b | configure-models wipeOld=true |
| MED | ai2.datasquiz.net | G4DN (T4) | 16GB | gemma3:4b, deepseek-r1:7b | configure-models wipeOld=true |
| LOW | ai3.datasquiz.net | T3.large | CPU | deepseek-r1:1.5b | configure-models wipeOld=true |

**Model rotation (API-first via control plane):**
```
POST /api/tenant/:tenantId/configure-models
Body: { "models": ["gemma3:4b", "deepseek-r1:1.5b"], "wipeOld": true }
Auth: IS_SERVER_ADMIN tenant session
```
This dispatches a bridge job: `OLLAMA_MODELS_NEW=gemma3:4b,deepseek-r1:1.5b && OLLAMA_WIPE_OLD=true && script3 --ollama-update → script3 --health-check → script4`

**Do NOT load 70B+ models on G4DN (16GB VRAM) — Ollama will crash on inference (OOM). T76 FAIL confirmed 2026-06-06.**

## OpenMontage video worker (media-video, added 2026-07-19/21)

Optional GPU-node worker for AI-generated video (used by marketplace apps like fakeai-trainer).
Gated by `ENABLE_MEDIA_VIDEO=true` in platform.conf; installed by Script 1 via
`workers/media-video/install-openmontage.sh`.

**OpenMontage itself (`github.com/calesthio/OpenMontage`) is a vendored third-party checkout —
we do not own it and must never push customizations upstream to it.** The installer clones/checks
it out fresh into `${OPENMONTAGE_REPO:-$HOME/OpenMontage}`. Any Datasquiz-side customization to
it (new tools, config, etc.) instead lives in this repo's own tracked
`workers/media-video/openmontage-overlay/` directory, mirroring OpenMontage's own internal
directory layout (e.g. `openmontage-overlay/tools/graphics/foo.py` →
`$OPENMONTAGE_REPO/tools/graphics/foo.py`). The installer copies the overlay's contents into the
checkout via `cp -rv` **after** `git checkout`, never before — so a fresh clone or a
`git checkout` reset always gets overwritten by our overlay, not the other way around. This is
the only way a Datasquiz customization to OpenMontage survives a fresh install; anything
hand-patched directly into `$OPENMONTAGE_REPO` without a matching overlay file is lost on the
next reinstall.

**`datasquiz_gateway_image` (`openmontage-overlay/tools/graphics/datasquiz_gateway_image.py`,
added 2026-07-21, `OPENMONTAGE-GATEWAY-IMAGE-01`):** OpenMontage's own image-generation tools
(`image_gen`, `local_diffusion`, `openai_image`, etc.) each want a separate standalone provider
credential — none configured on any node by default, so OpenMontage's `image_selector` (which
auto-discovers any tool declaring `capability="image_generation"`) had nothing real to pick,
falling back to `diagram_gen` (a flowchart tool) for character illustration and silently
producing no actual image. This tool instead calls the node's OWN local LiteLLM
(`http://localhost:4000/v1/images/generations`, `LITELLM_MASTER_KEY` read straight from
`platform.conf`) — reusing whatever local/external routing and fallback LiteLLM's own
`model_list`/`router_settings` already provide, rather than inventing a second credential system.
Reports every call (provider, model, success, latency, usage units) to the control plane's
`gateway.external.provider.usage.v1` domain event (`POST /api/internal/events`, needs
`PLATFORM_CALLBACK_TOKEN` + `CONTROL_PLANE_URL` in this node's `platform.conf` — PSA-registered
nodes like ai3 do NOT get these by default, since they're normally only used for inbound
control-plane→node dispatch; added by hand to ai3 for this feature, should be part of the
standard bootstrap for any node running this worker).

**LiteLLM image-model config:** `MAMMOUTH_MODELS`/`OPENROUTER_MODELS` in platform.conf (Script 2
template defaults, `scripts/2-deploy-services.sh`) now include an image-capable model
(`gpt-image-2` via Mammouth, `google/gemini-3-pro-image` via OpenRouter) for every new node.
Image-generation calls need a longer per-model `timeout` in `config.yaml` (150s) than the
router's global default (25s) — real image generation routinely takes 30-90+ seconds.

## Known open issues (backlog)

| Priority | Issue | Impact |
|----------|-------|--------|
| ✅ Fixed | Script 3 shared-tenant ingestion used host loopback | `resolve_ingestion_service_urls()` + `ingestion_curl()` use super-tenant container DNS on the Docker network when `DEPLOYMENT_TYPE=shared` |
| ✅ Fixed | T4 LiteLLM health check missing from Script 4 | Added T4: /health/liveliness + /v1/models count check |
| ✅ Fixed | HERMES_URL not wired to OpenClaw compose env | Added `HERMES_URL: http://${TENANT_PREFIX}-hermes:8642` to OpenClaw service block |
| ✅ Fixed | EMBED_MODEL not persisted to platform.conf | Added to persist_generated_secrets() in Script 2, alongside LITELLM_UI_PASSWORD |
| ✅ Fixed | **ARCH-AI-01** LiteLLM external provider fallback missing from Script 2 | Script 2 generate_litellm_config() writes router_settings.fallback_models when LITELLM_GROQ_KEY/GEMINI_KEY/OPENROUTER_KEY are set; Script 1 collects keys interactively (e7491c6) |
| ✅ Fixed (WEB-G-01) | AnythingLLM and rclone write to separate Qdrant collections by design | `configure_anythingllm()` uses `ANYTHINGLLM_QDRANT_COLLECTION:-anythingllm_knowledge`, distinct from `INGESTION_COLLECTION`; T63 FAILs if they collide and reports vector counts for both |
| ✅ Fixed | T63 only tested host-port Qdrant access, not container-to-container | Added docker exec AnythingLLM → Qdrant:6333/healthz check in T63 |
| ✅ Fixed | OpenClaw home dir ownership drift after redeploy — EACCES on /home/node/.openclaw/telegram | `sudo chown -R 1000:1000 /mnt/<tenant>/openclaw/home` then restart container |
| ✅ Fixed | SignalBot SSE proxy only handled `/api/v1/events`; OpenClaw calls `/v1/events` → "Signal API not reachable" | sse-proxy.py do_GET/do_POST now accept both path prefixes |
| ✅ Fixed | SignalBot data dir owned by root — signal-cli (uid 1000) could not write account data | `sudo chown -R 1000:1000 /mnt/<tenant>/signalbot/data` |
| ✅ Fixed | **TENANT_ID=NOT SET in platform.conf after deploy_config_template** | Script 1 now unconditionally exports TENANT_ID=$1 before run_interactive_collection(). Script 4 T0 captures _conf_tenant_id from sourced conf, re-asserts TENANT_ID=$1, hard-fails (JSON+exit 1) on mismatch — no downstream tests run. |
| ✅ Fixed | **LITELLM_PORT=3000 collision with OpenWebUI/Flowise** | Script 1 now unsets all 30 port vars (LITELLM_PORT, OPENWEBUI_PORT, etc.) before run_interactive_collection() — allocate_host_port always runs fresh. |
| ✅ Fixed | **Multiple 8080 port conflicts (BIFROST, CODE_SERVER, SIGNALBOT, WEAVIATE)** | Same fix as LITELLM_PORT. |
| ✅ Fixed | **T57 falsely PASS "MCP disabled" when ENABLE_MCP=true** | T57 now greps raw platform.conf for ENABLE_MCP= before reporting disabled. T0 hard-fail prevents downstream tests when TENANT_ID is wrong. |
| ✅ Fixed | **tenant_services table empty after deploy — dashboard shows no service status** | Root cause: syncServicesViaBridge called LOCAL bridge (control plane host can't read AI node's /mnt). Fix: deploy callback resolves target_node_id → deployment_nodes.api_endpoint and passes AI node bridge URL to syncServicesViaBridge. syncTenantServiceStatusFromConfig now INSERT ON CONFLICT before UPDATE — seeds rows even when table is empty. Schema migration adds UNIQUE(tenant_id, service_key). |
| ✅ Fixed | **GPU not detected on g4dn (nvidia-smi in sudo-restricted PATH)** — `command -v nvidia-smi` returns false even though `/usr/bin/nvidia-smi` exists; Scripts 0 and 1 now explicitly check `/usr/bin/nvidia-smi` when `command -v` fails. GPU_TYPE correctly set to `nvidia` on g4dn instances. | Scripts 0 + 1 |
| ✅ Fixed | **CONTROL_PLANE_AUTH_KEY not delivered to AI node** — key only existed in control plane's platform.conf; never sent to AI node; Script 2 dynamic policy fetch silently skipped on every deploy; quota limits (storage_gb, ingestion_gb, RPM) used platform.conf defaults instead of operator-set policies. Fix: job-runner.js injects key into dispatch payload; bridge exports to script env. | job-runner.js + bridge/server.js |
| ✅ Fixed | **Plane compose network mismatch on ai2** — Plane services derived network as `${TENANT_PREFIX}-network` while the compose file declared `${DOCKER_NETWORK}` (`ai-ai2-network` on ai2); Script 2 validation failed with undefined `ai-datasquiz-network`. Fix: Plane API/web/worker/beat use `DOCKER_NETWORK` in generated compose. | scripts/2-deploy-services.sh + test/platform.test.js |
| ✅ Fixed | **Hermes lock ownership after restart** — configure_hermes chowned `/opt/data` to deploy-user UID 1001 before restart, while the image writes as UID 10000; gateway lock creation failed for Telegram/Discord and Script 4 T65 failed. Fix: cleanup preserves `10000:10000`. | scripts/3-configure-services.sh + test/platform.test.js |
| ✅ Fixed (ARCH-AI-01) | LiteLLM config had no `router_settings.fallback_models` — shared tenants got hard failure when GPU busy | Script 1 collects `LITELLM_GROQ_KEY` / `LITELLM_GEMINI_KEY` / `LITELLM_OPENROUTER_KEY`; Script 2 `generate_litellm_config()` appends `fallback_models:` under `router_settings:` when any key is set |
| ✅ Fixed `24f7af1` | **configure-models bridge command missing** — control plane sent `actionKey=configure-models` with params (models, wipeOld, groqKey) but bridge only had `update-models` (no params); all model rotation jobs failed with "Unsupported tenant action" | `bridge/server.js` `tenantActionCommand()` now accepts `params={}` third arg; `configure-models` special case exports `OLLAMA_MODELS_NEW`, `OLLAMA_WIPE_OLD`, `LITELLM_GROQ_KEY`, `LITELLM_GEMINI_KEY`, `LITELLM_OPENROUTER_KEY` and chains: `script3 --ollama-update → script3 --health-check → script4` |
| **P0 KNOWN** | **deepseek-r1:70b OOM on G4DN 16GB VRAM** — model requires ~40GB VRAM; T76 inference FAIL on ai2 (2026-06-06) | Use models ≤7B on G4DN (gemma3:4b ✓, deepseek-r1:7b ✓); wipe old 70B via configure-models `wipeOld=true` before rebuild |
| ✅ Fixed (ARCH-AI-02) | NODE_TIER auto-detection | Script 1 `detect_system()` persists NODE_TIER to platform.conf; bridge KPI/heartbeat expose `nodeTier` (platform.conf first, else runtime GPU probe); ARCH tests in platform.test.js |
| P2 | `storageReady=false` does not block bridge from accepting deploy jobs | Deploy runs before EBS configured |
| P2 | Plane sync not tested end-to-end (silent failure if PLANE_API_KEY missing) | Failed deployments don't create Plane issues |
| P2 | Bridge `classifyFailure()` not implemented — failure taxonomy not surfaced to operator | Operators must SSH to diagnose deploy failures |
| P3 | Live Docker pull logs not forwarded to control plane — only script stdout stored | Control plane shows stale logs until manual browser refresh |

## Common mistakes

- Not restarting bridge after `server.js` changes — old process keeps running (check PID)
- Using `docker compose up -d` without `-f` flag — reads wrong compose file
- `POSTGRES_VOLUME="datasquiz-web-ai-postgres-data"` in .env — creates named volume, wipes data on recreate
- Forgetting that shared tenants skip Script 2 entirely — post-deploy container setup must be in Script 3
- Inline env prefix `VAR=val cmd1 && cmd2` — VAR not available to cmd2
- Saving `PLATFORM_PREFIX=ai-` (with trailing dash) — causes all container names to have double dash `ai--tenant`
- Hardcoding `127.0.0.1` in Script 3 for LiteLLM/Qdrant calls — fails inside shared tenant containers; use container DNS
- Pointing a service directly at Ollama or OpenAI instead of LiteLLM — bypasses the proxy; model routing breaks
- Setting `LITELLM_PORT` to anything other than 4000 — all compose service wiring uses `:4000` internally regardless of host port

## Git push
```bash
GIT_SSH_COMMAND="ssh -i ~/.ssh/github_datasquiz" git push origin main
```
