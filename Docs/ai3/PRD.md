# Deployment Engine — Operational PRD

## 1. What This Is

`AIPlatformAutomation` is the **bridge server + deployment scripts** that run on the EC2 host.
The control plane (`Datasquiz_Web_AI`) NEVER runs host commands directly — it always calls the bridge.

```
Control plane (container)  →  bridge HTTP API  →  host scripts  →  Docker/EBS
```

## 2. Components

### Bridge Server (`bridge/server.js`)

HTTP server on host-internal port 8787 (Docker gateway or loopback). Caddy is
the TLS and optional source-CIDR boundary for all inbound control-plane routes.
- Receives jobs from the control plane
- Executes deployment scripts as the host user
- Streams output back via callback URL
- Reads tenant `platform.conf` securely (host filesystem access)
- **Does NOT survive host reboot** — must be restarted

**Start command:**
```bash
source /home/jglaine/AIPlatformAutomation/.env.bridge
nohup node bridge/server.js >> /tmp/bridge.log 2>&1 &
```

### Bridge API Endpoints

All endpoints require `Authorization: Bearer $PLATFORM_API_TOKEN`.

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/v1/health` | Liveness check (returns 401 = up, connection refused = down) |
| `POST` | `/v1/control-plane/jobs` | Dispatch a deployment job (runs scripts) |
| `GET` | `/v1/control-plane/jobs/:id/output` | Poll live job output |
| `GET` | `/v1/control-plane/tenants/:id/platform-config` | Read platform.conf from host |
| `GET` | `/v1/control-plane/tenants/:id/credentials` | Read credentials from platform.conf |
| `POST` | `/v1/control-plane/tenants/:id/templates` | Write template file to /mnt/portal |
| `POST` | `/v1/control-plane/admin/wipe-tenant` | Stop containers + unmount EBS + rm data |
| `POST` | `/v1/control-plane/admin/agent-status` | Check helper script install status |
| `POST` | `/v1/control-plane/admin/setup-agent` | Install sudoers helpers |
| `POST` | `/v1/control-plane/admin/rotate-node-token` | Rotate `CP_NODE_TOKEN` in `.env.bridge` without SSH |
| `GET` | `/v1/control-plane/admin/agent-status` | List installed helpers |

### Deployment Scripts (executed in order)

| Script | Purpose |
|---|---|
| `scripts/1-setup-system.sh` | Mount EBS, write platform.conf, validate template |
| `scripts/2-deploy-services.sh` | `docker compose pull + up` for all enabled services |
| `scripts/3-configure-services.sh` | Health checks, service configuration, credential wiring |
| `scripts/4-run-tests.sh` | Run test suite, write `deployment-test-report.json`, send final callback |
| `scripts/0-complete-cleanup.sh` | Nuclear wipe: stop containers, unmount EBS, rm data |

---

## 3. platform.conf

Written by Script 1 to `/mnt/{tenant_id}/config/platform.conf`.
Also mirrored to portal: `/mnt/portal/tenants/{tenant_id}/templates/{timestamp}.control-plane-template.conf`.

### Key Variables

```bash
TENANT_ID="acme"
TENANT_PREFIX="ai-acme"           # Container name prefix
DEPLOYMENT_TYPE="shared"           # dedicated|shared

# Service enable flags (drives which containers are started)
ENABLE_POSTGRES="true"
ENABLE_REDIS="true"
ENABLE_OLLAMA="true"
ENABLE_LITELLM="true"
ENABLE_OPENWEBUI="true"
ENABLE_SEARXNG="true"
ENABLE_QDRANT="true"
ENABLE_ANYTHINGLLM="false"         # false = container not started
ENABLE_N8N="false"
# ... etc for every service

# AI model config
OLLAMA_MODELS="gemma3:4b,llama3.2:3b"
LITELLM_MASTER_KEY="..."

# Routing
DASHBOARD_HOST="acme.ai.datasquiz.net"
```

### ENABLE_* to service_key mapping

Source of truth: `Datasquiz_Web_AI/lib/service-registry.js` (29 entries with eKey+serviceKey, 31 total).
The control plane reads ENABLE_* flags from bridge (`GET /platform-config`) to set `tenant_services` statuses.

**Services with Caddy routes:**

| ENABLE key | service_key | Container port | Subdomain prefix |
|---|---|---|---|
| `ENABLE_LITELLM` | `litellm` | 4000 | `litellm` |
| `ENABLE_QDRANT` | `qdrant` | 6333 | `qdrant` |
| `ENABLE_OPENWEBUI` | `openwebui` | 8080 | `openwebui` |
| `ENABLE_LIBRECHAT` | `librechat` | 3080 | `librechat` |
| `ENABLE_ANYTHINGLLM` | `anythingllm` | 3001 | `anythingllm` |
| `ENABLE_DIFY` | `dify` | 3040 | `dify` |
| `ENABLE_N8N` | `n8n` | 5678 | `n8n` |
| `ENABLE_FLOWISE` | `flowise` | 3000 | `flowise` |
| `ENABLE_CODE_SERVER` | `code-server` | 8080 | `code-server` |
| `ENABLE_CONTINUE_DEV` | `continue-dev` | — (custom) | `code` (routes to code-server:8080) |
| `ENABLE_PROMETHEUS` | `prometheus` | 9090 | `prometheus` |
| `ENABLE_GRAFANA` | `grafana` | 3000 | `grafana` |
| `ENABLE_SEARXNG` | `searxng` | **8888** | `searxng` |
| `ENABLE_ZEP` | `zep` | 8000 | `zep` |
| `ENABLE_LETTA` | `letta` | 8283 | `letta` |
| `ENABLE_PLANE` | `plane` | 3000 | `plane` |
| `ENABLE_OPENCLAW` | `openclaw` | 18789 | `openclaw` |
| `ENABLE_SIGNALBOT` | `signalbot` | 8080 | `signalbot` |
| `ENABLE_AUTHENTIK` | `authentik` | 9000 | `authentik` |
| `ENABLE_HERMES` | `hermes` | 9119 | `hermes` (+ `hermes-api` on 8642) |

**Services with NO Caddy route (noRoute or API-key only):**

| ENABLE key | service_key | Notes |
|---|---|---|
| `ENABLE_POSTGRES` | `postgres` | Internal DB |
| `ENABLE_REDIS` | `redis` | Internal cache |
| `ENABLE_OLLAMA` | `ollama` | Internal model host |
| `ENABLE_BIFROST` | `bifrost` | Gateway alternative |
| `ENABLE_WEAVIATE` | `weaviate` | Vector store alternative |
| `ENABLE_CHROMA` | `chroma` | Vector store alternative |
| `ENABLE_MILVUS` | `milvus` | Vector store alternative |
| `ENABLE_SERPAPI` | `serpapi` | API key injection only |
| `ENABLE_BRAVESEARCH` | `bravesearch` | API key injection only (alias: `ENABLE_BRAVE`) |

**Key routing rules:**
- SearXNG MUST use port 8888 (not 8080).
- `continue-dev` host prefix is `code` (not `continue-dev`). Routes to `code-server:8080`.
- Route generation reads only `tenant_services.status = 'active'` rows — never `siteConfig.tenantBaseDomains`.

---

## 4. Deployment Callback Contract

Script 4 sends the final callback to the control plane:

```
POST {PLATFORM_CALLBACK_BASE_URL}/api/platform-bridge/jobs/{jobId}/callback
Authorization: Bearer {PLATFORM_CALLBACK_TOKEN}
{
  "status": "succeeded"|"failed",
  "tenantId": "{tenant_id}",
  "exitCode": 0,
  "outputTail": "...",
  "report": { "status": "PASS"|"FAIL", "summary": { "pass": N, "fail": N, "skip": N }, ... }
}
```

On receipt, control plane:
1. Updates `deployment_jobs.status` → `succeeded`/`failed`
2. Updates `tenants.status` → `deployed` (on success) or `ready_to_deploy` (on failure)
3. Calls bridge `GET /v1/control-plane/tenants/:id/platform-config` to read ENABLE_* flags
4. Updates `tenant_services` (active/inactive per ENABLE_*)
5. Regenerates and reloads Caddy routes

---

## 5. EBS and Filesystem Layout

```
/mnt/{tenant_id}/           ← Tenant EBS mount point (nvme1n1 for datasquiz, nvme3n1+ for others)
  config/
    platform.conf           ← Runtime config (read by bridge + scripts)
    docker-compose.yml      ← Generated compose file for tenant's stack
    litellm/config.yaml     ← Per-service config overrides
  logs/

/mnt/portal/                ← Portal EBS (nvme2n1 — Caddy infrastructure only, intentionally small ~20GB)
  control-plane-db/         ← Postgres bind mount → /var/lib/postgresql/data
  tenants/
    {tenant_id}/
      templates/            ← Saved setup templates (.control-plane-template.conf)
  (Caddy TLS certs managed via Caddy Docker volumes, also on portal EBS)
```

**Portal EBS holds Caddy portal files and control-plane DB only — never Docker images.**
Portal EBS is intentionally small. Docker data-root (images are 15-50GB+) lives on the TENANT EBS.

**Tenant EBS is the entire application:**
- Docker data-root: `/{mount}/docker` — all Docker images for the stack
- AI service data: `/{mount}/{service}/` — per-service persistent data
- Ollama models: `/{mount}/ollama/`
- Platform config: `/{mount}/config/platform.conf`

### EBS Partition Map (Invariant)

| Device | Mount | Role | Wipeable? |
|---|---|---|---|
| nvme0n1 | `/` | Root filesystem | Never |
| nvme2n1 | `/mnt/portal` | **Portal only**: Caddy files, TLS certs, control-plane postgres, portal templates | Never |
| nvme1n1 | `/mnt/datasquiz` | **Full super-tenant app**: Docker data-root + AI stack + models | Yes — full format+unmount |
| nvme3n1+ | `/mnt/{tenant}` | **Full shared-tenant app**: Docker data + AI stack | Yes — full format+unmount |

---

## 6. Wipe Flow

`POST /api/admin/server/wipe-tenant  {tenantId: "acme"}` triggers:

```
Control plane → bridge POST /v1/control-plane/admin/wipe-tenant
Bridge → sudo /usr/local/bin/datasquiz-tenant-cleanup acme
Cleanup helper → echo "DELETE acme" | bash scripts/0-complete-cleanup.sh acme --auto-confirm
Script 0:
  1. docker stop + rm all containers with label compose.project=acme
  2. docker network rm acme-network (if exists)
  3. docker compose down (removes named volumes)
  4. umount /mnt/acme
  5. rm -rf /mnt/acme/*
  NOTE: Script 0 checks if Docker data-root is on the EBS being wiped.
        - Shared-tenant wipe: data-root is on super-tenant's EBS (different device) → Docker keeps running
        - Super-tenant wipe: data-root IS on the EBS being wiped → Docker stops intentionally
        - In both cases the control-plane postgres (portal EBS) survives.
Control plane → purgeTenantCompletely (removes DB records)
  Cascade purge includes: tenant_services, credential_challenges,
                          broadcast_messages, tenant_service_snapshots
Control plane → Caddy refresh (removes routes)
```

**No special cases.** Every tenant wipe — including `datasquiz` — runs this identical Script 0 path.
Postgres data safety comes from being on portal EBS (bind mount), not from wipe exceptions.

**Safety guards:**
- Server-admin tenant cannot be wiped via this endpoint
- Tenant ID must match `^[a-z0-9-]{2,40}$`
- Script 0 requires typed confirmation `DELETE {tenant_id}` (auto-injected for bridge calls)

### Filesystem-DB drift detection
The control plane lifecycle sweep checks deployed tenants whose `platform.conf` does not exist on disk and auto-purges their DB records. This handles Docker-crashed-mid-wipe scenarios without manual intervention.

---

## 7. Installed Host Helpers (sudoers-whitelisted)

| Helper | Purpose |
|---|---|
| `/usr/local/bin/datasquiz-tenant-cleanup` | Calls Script 0 non-interactively |
| `/usr/local/bin/datasquiz-ebs-setup` | Formats + mounts EBS device |
| `/usr/local/bin/datasquiz-docker-dataroot` | Moves Docker data-root to EBS |
| `/usr/local/bin/datasquiz-bridge-control` | Start/stop bridge process |

All run with `sudo -n` (passwordless). Only whitelisted in `/etc/sudoers.d/datasquiz`.

---

## 8. Bridge Environment Variables (.env.bridge)

```bash
PLATFORM_API_TOKEN=dqp1_...         # Bearer token for control plane to call bridge
PLATFORM_CALLBACK_TOKEN=dqcb_...    # Token scripts use for bridge→control-plane callbacks
PLATFORM_CALLBACK_BASE_URL=http://127.0.0.1:8083
TENANT_ROOT_BASE=/mnt
PORTAL_MOUNT_DIR=/mnt/portal
PLATFORM_BRIDGE_BIND=172.17.0.1  # detected Docker host gateway; loopback fallback
PLATFORM_BRIDGE_PORT=8787
SERVER_ADMIN_TENANT_ID=datasquiz
```

The node endpoint stored by the control plane is the Caddy TLS origin (for
example `https://ai3.datasquiz.net`), never the raw `:8787` socket. Set
`BRIDGE_TRUSTED_CIDRS` in the server-admin `platform.conf` to the Web control
plane's stable private/public source CIDRs.

---

## 9. Success Criteria

- All 4 scripts run to completion without manual shell intervention
- Script 4 sends `status: "succeeded"` callback
- All `ENABLE_X=true` containers are healthy in `docker ps`
- Health probe: `curl https://{svc}.{tenant-domain}/` returns 200 for each active service
- `deployment-test-report.json` written to `/mnt/{tenant_id}/` and portal
- Control plane stays up throughout any tenant wipe (Docker never stops)

---

## 10. P1 — Remote Node Architecture (planned, not yet built)

The following is planned for g5.xlarge (see Web docs/AI_NODE_TOPOLOGY.md; DEPLOY-01 held) GPU server migration. Nothing below is implemented yet.

- `--enable-api` flag on Script 0 starts bridge on port 8787 and registers with the shopfront
- Bridge token printed at setup time → admin pastes into control plane `/manage → Infrastructure → Add Node`
- `GET /v1/control-plane/admin/agent-status` returns disk info — to be wired into the approval UI for remote EBS selection
- Bridge URL stored per infrastructure node in `platform_super_admins.api_endpoint`
- `approveDeploymentJob` must forward EBS device selection to the correct bridge (not always localhost)
