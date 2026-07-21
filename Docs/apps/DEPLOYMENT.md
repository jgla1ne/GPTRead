# Deployment

## Marketplace Server Deployment

Target host:
- `apps.datasquiz.com`

Target repo name:
- `Datasquiz_Apps_AI`

Temporary runtime:
- lightweight web server for marketplace + backend + control plane
- Docker compose marketplace container on `127.0.0.1:4177`
- Datasquiz platform bridge on `127.0.0.1:8787`
- Caddy reverse proxy from `apps.datasquiz.com` and `*.apps.datasquiz.net`
- separate mounted app library root at `/mnt/apps`
- static apps served from `/apps/:appId/`

Start locally (first-time dev setup only):

```bash
cd /home/jglaine/Datasquiz_Apps_AI
./scripts/bootstrap-app-marketplace.sh
# bootstrap-app-marketplace.sh is for first-time local dev setup only.
# For routine code rollouts (re-deploys), use:
#   # Preferred canonical key (4-key model):
#   bash scripts/2-deploy-services.sh
# Legacy helper (still supported; Script 2 wraps it):
bash scripts/redeploy-marketplace.sh
```

Minimum production-like environment:

```bash
PORT=4177
HOST=127.0.0.1
PUBLIC_HOST=apps.datasquiz.com
NSG_ADMIN_USERNAME=admin
NSG_ADMIN_PASSWORD=<strong-password>
NSG_DATA_DIR=/mnt/portal/app-marketplace
NSG_PORTAL_ROOT=/mnt/portal
NSG_APPS_ROOT=/mnt/apps
```

`ARCH-APPS-STATE-01` Phase 1 accepts an optional `DATABASE_URL`. When set, the
server initializes the transactional marketplace schema before binding the HTTP
listener and exits on connection or DDL failure. Do not enable it in production
until the Apps-host PostgreSQL data root, credentials, backup, and restore drill
are provisioned; `store.json` remains the live authority during Phase 1.

Low-memory host baseline (1 GB EC2 nodes):
- bootstrap now targets 3 GB total swap before Docker/Caddy/bridge start (`SWAP_SIZE_GB` overrides the default)
- `/etc/sysctl.d/99-datasquiz-memory.conf` sets `vm.swappiness=180` and `vm.vfs_cache_pressure=200`
- `ModemManager`, `udisks2`, and `fwupd` are stopped so headless Apps nodes do not waste RAM on desktop-class services
- `/etc/systemd/system/caddy.service.d/10-datasquiz-restart.conf` sets `Restart=on-failure`, `RestartSec=2s`, and `OOMPolicy=continue` so the public edge recovers automatically after memory pressure
- existing hosts can be remediated in place with `bash scripts/tune-low-memory-host.sh`

Use the same storage pattern as `Datasquiz_Web_AI`:
- the web app repo lives under `/home/jglaine/Datasquiz_Apps_AI`
- marketplace backend state lives in `NSG_DATA_DIR`
- tenant portal data lives under `NSG_PORTAL_ROOT/<tenantid>`, normally `/mnt/portal/<tenantid>`
- app code repos live under `/mnt/apps`

Health check:

```bash
curl http://127.0.0.1:4177/health
curl http://127.0.0.1:4177/api/health/ready
systemctl status datasquiz-app-marketplace --no-pager
```

Routes to verify:

```bash
curl -I http://127.0.0.1:4177/
curl -I http://127.0.0.1:4177/app  # legacy redirect -> /apps/bedtime-story/ (302)
curl -I http://127.0.0.1:4177/app  # legacy redirect -> /apps/bedtime-story/ (302)s/bedtime-story/
curl -I http://127.0.0.1:4177/manage
curl http://127.0.0.1:4177/api/manage/auth
```

Caddy routes:

```caddy
{
    email admin@datasquiz.com
}

apps.datasquiz.com {
    encode zstd gzip
    reverse_proxy 127.0.0.1:4177
}

# Bare host — stock Caddy ACME (HTTP-01). Fixes https://apps.datasquiz.net TLS alert.
apps.datasquiz.net {
    encode zstd gzip
    reverse_proxy 127.0.0.1:4177
}

# Tenant portals — HTTP until wildcard TLS is enabled (see below).
http://*.apps.datasquiz.net {
    encode zstd gzip
    reverse_proxy 127.0.0.1:4177
}
```

**Tier 1 (stock Caddy):** install the snippet above on the Apps host:

```bash
bash scripts/apply-marketplace-caddy.sh
curl -fsS https://apps.datasquiz.net/api/health/ready
```

**Tier 2 (wildcard tenant HTTPS — `TLS-WILDCARD-01`):** requires Route53 IAM creds on the Apps host (`AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` or instance role) plus `go` for `xcaddy`:

```bash
bash scripts/enable-wildcard-tenant-tls.sh
curl -fsS https://<tenant>.apps.datasquiz.net/api/health/ready
```

This script UPSERTs `*.apps.datasquiz.net` → host public IP, builds `/usr/local/bin/caddy-route53` with the Route53 DNS-01 module, and restarts Caddy with HTTPS wildcard tenant routing. `{tenant}.apps.datasquiz.net/kids` then works over TLS once DNS propagates.

For the current Datasquiz control-plane Caddy layout, place the snippet in the generated/imported Caddy config directory used by the running Caddy container, then reload Caddy through the existing API-first control-plane path.

Routine marketplace code redeploy:

```bash
bash scripts/redeploy-marketplace.sh
```

## Cold bootstrap (one SSH command)

Operator path: `ai.datasquiz.com/manage` → **New Server** → **Apps server** → copy the generated SSH line.

```bash
git clone 'git@github.com:ds-jglaine/Datasquiz_Apps_AI.git' '/home/jglaine/Datasquiz_Apps_AI' || (cd '/home/jglaine/Datasquiz_Apps_AI' && git pull --ff-only) && cd '/home/jglaine/Datasquiz_Apps_AI' && sudo bash scripts/0-complete-cleanup.sh --bootstrap --token dqinv_xxx
```

Storage paths, control-plane URL, and app monorepo targets are embedded in the invite token — no manual Flow 4d DevTools paste. Script 0 resolves metadata from the control plane, registers the node, installs bridge + heartbeat, and verifies API readiness.

Post-bootstrap verification (no DevTools):

```bash
systemctl status datasquiz-platform-bridge --no-pager
systemctl status datasquiz-app-heartbeat.timer --no-pager
curl -fsS http://127.0.0.1:4177/api/health/ready
```

Done when `/api/health/ready` returns `ok=true` and heartbeat is fresh in `ai.datasquiz.com/manage → Infrastructure → Linked Servers`.

Fresh linked-server bootstrap remains `scripts/0-complete-cleanup.sh --bootstrap --token <invite>`. The release deployer performs the routine local server rebuild:
- writes `.env` if needed
- creates the data directory
- creates the portal root
- creates the shared app library root
- runs syntax checks
- builds the marketplace web/backend image with docker compose
- installs the systemd unit
- enables and starts the service
- verifies `/health`
- verifies `/api/health/ready`

Apps marketplace `/manage` invite commands use the same token-only Script 0 contract:

```bash
sudo bash scripts/0-complete-cleanup.sh --bootstrap --token dqapp_xxx
```

Linked-server bootstrap verification:

1. `systemctl status datasquiz-platform-bridge --no-pager`
2. `curl -fsS http://127.0.0.1:8787/health`
3. `systemctl status datasquiz-app-heartbeat.timer --no-pager`
4. `curl -fsS http://127.0.0.1:4177/health`
5. `curl -fsS http://127.0.0.1:4177/api/health/ready`
6. In `ai.datasquiz.com/manage → Infrastructure → Linked Servers` confirm:
   - Ping succeeds
   - Agent Status returns `status: "ready"`
   - heartbeat timestamp is fresh on the `apps-datasquiz-net` row

Release smoke gate for the linked-server phase:

1. Generate the Apps bootstrap command from `ai.datasquiz.com/manage`.
2. Run Script 0 on the target host.
3. Confirm bridge health on `127.0.0.1:8787`.
4. Confirm `http://127.0.0.1:4177/api/health/ready` is green.
5. Confirm heartbeat is fresh and `/manage` shows Ping + Agent ready.
6. Only then move to apps product configuration:
   - AI Pool discovery
   - AI Pool connect
   - catalog refresh
   - tenant purchase / first story generation

Agent-only repair for an already-running apps server:

```bash
sudo bash scripts/0-complete-cleanup.sh --setup-agent-user jglaine
```

Portal data is deploy-owned and may use a fresh EBS volume. Apps data is repository-owned and the bootstrap script only mounts a prepared filesystem for it.

## App Codebases

Bootstrap does not deploy Bedtime Story or any other individual app.

- Store app repositories on the dedicated apps EBS mount, typically `/mnt/apps/<RepoName>`.
- Marketplace apps live inside the shared `Datasquiz_Apps_AI` monorepo mounted at `/mnt/apps/APPSPlatformAutomation`.
- Keep each app git-versioned in its own repo or worktree.
- Include `datasquiz-app.json` in each app repo.
- Register the app in the marketplace backend with:
  - codebase path
  - tests command
  - EBS location
  - version
  - active/inactive status
- The backend can also auto-discover repos on `NSG_APPS_ROOT`, then operators can enable, disable, reload, and deploy-test them from `/manage`.
- The marketplace backend loads app metadata and serves/launches the app through API-first routes.
- If the apps EBS volume moves, remount it to `/mnt/apps` or update the configured codebase path; tenant URLs remain stable under `tenantid.apps.datasquiz.net`.

For the first production shape on `t3.micro`, keep the app repos static and avoid local builds. The marketplace container should only serve assets, manage billing/auth/catalog state, and proxy generation calls to linked AI infrastructure.

## Portable App Contract

This marketplace is intentionally portable:
- no hard dependency on local GPU
- no direct provider keys in browser code
- one server process
- all AI calls go through server-side adapter code
- local mock generation works until Datasquiz AIPlatform linkage is ready
- shopfront, tenant portal, and backend are served from one process for the test deployment
- individual app codebases stay external to the bootstrap process

## AIPlatform Integration

When the linked super tenant is ready, set:

```bash
DATASQUIZ_API_BASE_URL=https://ai.datasquiz.com
DATASQUIZ_TENANT_ID=<tenant-slug>
DATASQUIZ_API_KEY=<scoped-dqk-key>
DATASQUIZ_MODEL=<model-alias>
```

The `/manage` backend can store the non-secret linked node metadata, app registry metadata, and key references. The actual keys should still come from environment variables, a vault, or the Datasquiz platform secret store.

Bootstrap-link flow:
- Login to `/manage`.
- Save `DATASQUIZ_API_BASE_URL`, tenant ID, model alias, and key reference.
- Click `Bootstrap link` to record local stack linkage.
- When the main stack exposes provisioning, set `DATASQUIZ_BOOTSTRAP_URL` and `DATASQUIZ_BOOTSTRAP_TOKEN`.
- Use `Activate paid tenant` to simulate or call the purchase-to-space activation path.

Expected route:

```text
Night Story browser
  -> Night Story server /api/stories
  -> Datasquiz tenant API
  -> cluster route resolver / LiteLLM
  -> healthy GPU or CPU-backed provider route
```

If the GPU server is off, the platform should route text-only story generation to a healthy CPU node using external provider routing through LiteLLM.

## Future Move to Another Server

Move requirements:
- clone repo
- copy `.env`
- copy or migrate `NSG_DATA_DIR`
- update DNS if needed
- point Caddy or another reverse proxy to the new app port
- keep Datasquiz API credentials server-side only

The browser app does not need to know where the AI is running.

---

## AI Integration (2026-05-30)

Two routing paths are supported. Option B (direct ProxyLLM) requires no `dqk_` key.

### Option A — Control plane API proxy

1. Get a `dqk_` tenant API key from `ai.datasquiz.com` → API Keys → Create (chat scope).
2. In `.env`:
   ```bash
   DATASQUIZ_API_BASE_URL=https://ai.datasquiz.com
   DATASQUIZ_TENANT_ID=datasquiz
   DATASQUIZ_API_KEY=dqk_...
   DATASQUIZ_MODEL=ollama/gemma3:4b
   ```
3. Story generation calls `https://ai.datasquiz.com/api/tenant/datasquiz/v1/chat/completions`.

### Option B — Direct ProxyLLM pairing (no dqk_ key needed)

1. Leave `DATASQUIZ_API_KEY` empty.
2. Register the AI node via `/manage` → Nodes (invite or bootstrap).
3. Set ProxyLLM key — get `LITELLM_MASTER_KEY` from ai2's `platform.conf`:
   ```bash
   curl -X POST http://127.0.0.1:4177/api/manage/nodes/<nodeId>/set-proxyllm-key \
     -H "Content-Type: application/json" -H "Cookie: nsg_admin=<session>" \
     -d '{"proxyllmKey": "<litellm-master-key>", "model": "ollama/gemma3:4b"}'
   ```
4. Engine resolves to `linked-node` and calls LiteLLM on ai2 directly.

**Security:** `proxyllmKey` stored server-side only; never returned by any API endpoint.

### Revocation and re-sync

Revoke the AI server on `ai.datasquiz.com` → ProxyLLM key becomes invalid → update via `/manage` → Nodes → set-proxyllm-key with new key.

---

## Event-Driven Catalog Refresh

### How it works

1. Developer adds `apps/<slug>/datasquiz-app.json` and merges to `APPSPlatformAutomation` main.
2. GitHub Actions fires `catalog-refresh.yml`.
3. Workflow calls `POST /api/manage/catalog/refresh` with `X-Catalog-Secret` header.
4. Apps server runs `git pull --ff-only` on `/mnt/apps/APPSPlatformAutomation`.
5. Backend rescans `apps/*/datasquiz-app.json` — new app appears in catalog.
6. Operator enables it via `/manage` → Apps.

### GitHub repo setup (`APPSPlatformAutomation`)

Required GitHub variables and secrets:
- Variable: `APPS_SERVER_URL` = `https://apps.datasquiz.com`
- Secret: `CATALOG_REFRESH_SECRET` = value from apps server `.env`

Token rotation rule:
- If `CATALOG_REFRESH_SECRET` changes on the apps server, immediately update the `APPSPlatformAutomation` GitHub Actions secret with the new value.
- Until GitHub has the matching value, pushes to `apps/**` cannot refresh the marketplace catalog.
- `/api/manage/catalog/webhook-secret` exposes the current value and an explicit rotation warning to an authenticated operator.

Verify the real webhook contract with `./scripts/test-catalog-refresh-live.sh`.

The canonical workflow is `.github/workflows/catalog-refresh.yml` in `APPSPlatformAutomation`.

## Operator Go/No-Go Smoke Checklist

Run this after bootstrap, catalog token rotation, AI-pool changes, and production updates:

1. `curl -fsS http://127.0.0.1:4177/api/health/ready` returns `ok=true`.
2. `./scripts/test-catalog-refresh-live.sh` proves the real webhook can pull `/mnt/apps/APPSPlatformAutomation` and rescan apps.
3. `APPS_SERVER_URL=https://apps.datasquiz.com ./scripts/test-purchase-flow-live.sh` proves public READY plus deployed account-setup, login, and portal routes without creating production tenants.
4. `/manage` AI Pool discovers the expected active node and gateway info reports authorized access.
5. Complete a tenant purchase and activate the tenant portal.
6. Generate a real app response and confirm the response source is `linked-node` or `datasquiz-gateway`, never `local-mock`.
7. Capture the responding model/provider and selected node or gateway metadata. With multiple nodes active, record which serving path answered.

## Learn node (learn.datasquiz.com) — LEARN-MODE-01 / LEARN-NODE-01

The Learn e-learning portal is this same repository deployed as a **second app-node**
through the standard platform mechanism — no special-case infrastructure:

1. Provision a new EC2 host (operator) and point `learn.datasquiz.com` DNS at it.
2. Web `/manage → Infrastructure → New Server → Apps server` → generate the Script 0
   bootstrap command (`dqinv_` token) and run it once on the new host (zero-root,
   own EBS/portal roots, bridge + heartbeat, `server_type='app-node'`).
3. Set in the node environment before the marketplace starts:
   - `NSG_LEARN_MODE=1` — serves the kids space at `/`, locks the public catalog to
     kids/family audiences, and reports `learnMode: true` in `GET /api/config`.
   - `PUBLIC_HOST=learn.datasquiz.com`
4. Link the AI pool exactly like the apps node (gateway pairing / set-proxyllm-key).
5. Redeploys use the same API path as apps (`redeploy-marketplace`); verify
   `https://learn.datasquiz.com/api/health/ready` and `learnMode` in `/api/config`.

Flag off (default) keeps apps.datasquiz.com behavior unchanged.
