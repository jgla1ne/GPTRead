# Datasquiz AI Platform — Deployment Guide

**Scope:** Control plane + AI-node fleet + Apps/Learn marketplace deploy paths  
**Canonical topology:** `docs/AI_NODE_TOPOLOGY.md` (overrides any older instance-size prose here).  
**Gates:** `docs/GATED_TESTS_MAP.md` — run `npm run verify:prepush` before push; wait for GHA green.

**Live result (2026-07-10):** Control plane + Apps AI gateway at `ai.datasquiz.com` (web.datasquiz.net). Marketplace/Learn at `apps.datasquiz.com` / `learn.datasquiz.com` (apps.datasquiz.net). Always-on AI node **ai3** `t3.large` at `ai3.datasquiz.net`. **ai2** `g4dn.xlarge` STOPPED (FC-06). Flagship **ai** `g5.xlarge` held (DEPLOY-01). `ai-node.datasquiz.com` → web gateway **not DNS-cutover yet**.

Related:
- `apps.datasquiz.com` is a separate lightweight marketplace and app-control-plane stack that reuses the linked-node bootstrap pattern documented here. See `PRD.md` (five repos).

---

## Architecture Overview

```
ai.datasquiz.com / web.datasquiz.net   (always-on control plane + Apps AI gateway)
  ├── web container  — Express API + SSR UI (port 8080 → Caddy → :443)
  ├── postgres       — bind-mounted at /mnt/portal/control-plane-db
  └── caddy          — HTTPS termination + tenant route generation
  └── /api/apps/v1/* — pool router (lib/ai-gateway-core.js → per-node LiteLLM)

ai-node.datasquiz.com  (planned CNAME → ai.datasquiz.com — DNS/Caddy not cut over)

apps.datasquiz.com / apps.datasquiz.net  (marketplace + Learn host-aware engine)
learn.datasquiz.com                      (same Apps engine, learn mode)

ai3.datasquiz.net  (t3.large, NON-GPU, LIVE — cheap always-on / Apps cost default)
  ├── bridge         — private :8787; public via HTTPS origin only
  └── AI stack       — LiteLLM · Ollama (small CPU) · Qdrant · OpenWebUI · …

ai2.datasquiz.net  (g4dn.xlarge T4 GPU — STOPPED until operator power-on / FC-06)
  ├── bridge + builder stack (code-server + continue.dev when up)
  └── Do not SSH/wake while stopped

ai.datasquiz.net   (g5.xlarge A10G flagship — DEPLOY-01 held until backlog stable)
  └── Higher-capability local models when provisioned

Shared tenants inherit the linked AI node's LiteLLM/Ollama/Qdrant — heavy lifting stays off web/apps.
```

---

## Step 1 — Create t2.micro, point ai.datasquiz.com

**AWS:**
1. Launch EC2 `t2.micro` (Ubuntu 22.04 LTS recommended).
2. Attach a second EBS volume for the Postgres database (**20 GB minimum**, `gp3`).
   > AWS assigns devices sequentially: root OS is always `nvme0n1`, first attached EBS is `nvme1n1`. Verify with `lsblk` after launch and set `PORTAL_EBS_DEVICE=/dev/nvme1n1` in `platform.conf`.
3. Assign or allocate an **Elastic IP** — attach to the instance.
4. Security group inbound: `22` (SSH, your IP only), `80` (HTTP), `443` (HTTPS).

**DNS:**
```
A    ai.datasquiz.com        → <elastic-ip>
A    *.ai.datasquiz.com      → <elastic-ip>
```

> No manual software install needed — Script 0 `--bootstrap` handles `apt-get update`, Docker CE, and all base packages from scratch.

The same bootstrap model should be reused by the apps stack:
- one generated command
- token-based node registration
- systemd-managed heartbeat
- API-driven revoke and relink from `/manage`
- explicit storage choice for tenant portal data and app repositories

---

## Step 2 — Clone the repo

Clone to wherever you want — Script 0 detects the repo path from its own location.

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/github_datasquiz

REPO=~/Datasquiz_Web_AI
git clone git@github.com:ds-jglaine/Datasquiz_Web_AI.git $REPO
```

The `$REPO` variable is used throughout this guide. Adjust if you clone elsewhere.

---

## Step 3 — Configure platform.conf

```bash
cp $REPO/platform.conf.example $REPO/platform.conf
nano $REPO/platform.conf
```

### Operator section — the only lines to fill in

| Variable | Required | Notes |
|----------|----------|-------|
| `MARKETING_HOST` | **Yes** | This server's domain — `ai.datasquiz.com` |
| `PORTAL_EBS_DEVICE` | **Yes** | Block device for Postgres data — check in AWS console (`lsblk`) |
| `SUPPORT_EMAIL` | **Yes** | Script 1 fails without it |
| `SMTP_HOST` | For email | e.g. `email-smtp.ap-southeast-2.amazonaws.com` |
| `SMTP_USERNAME` | For email | SES SMTP credential — NOT your IAM access key |
| `SMTP_PASSWORD` | For email | SES SMTP credential — NOT your IAM secret |
| `SMTP_FROM_EMAIL` | For email | Must be a verified SES identity |
| `STRIPE_SECRET_KEY` | For payments | `sk_live_...` — leave blank for built-in dummy processor |
| `STRIPE_PUBLISHABLE_KEY` | For payments | `pk_live_...` |
| `DATASQUIZ_LICENSE_KEY` | Optional | Reserved for future cross-tenant encryption |

> **SES SMTP credentials** are a separate keypair from your IAM keys. Generate at: **AWS Console → Amazon SES → SMTP Settings → Create SMTP Credentials**.

### What Script 0 generates — never set manually

| Variable | How it's set |
|----------|-------------|
| `CONTROL_PLANE_AUTH_KEY` | Generated: `dqcp_<random>` |
| `PLATFORM_API_TOKEN` | Generated: `dqp1_<random>` |
| `PLATFORM_CALLBACK_TOKEN` | Generated: `dqcb_<random>` |
| `AUDIT_SIGNING_KEY` | Generated: random hex-32 |
| `POSTGRES_PASSWORD` | Generated: random hex-20 |
| `POSTGRES_VOLUME` | Set to `/mnt/portal/control-plane-db` |
| `PLATFORM_API_BASE_URL` | Set to `http://host.docker.internal:8787` |
| `PLATFORM_CALLBACK_BASE_URL` | Set to `https://<MARKETING_HOST>` |
| `CONTROL_PLANE_BASE_URL` | Set to `https://<MARKETING_HOST>` |
| `DEPLOY_USER` | Derived from `$SUDO_USER` at bootstrap time |
| `WEB_REPO_DIR` | Derived from the script's own location |
| `TENANT_ROOT_BASE` | Set to `/mnt` |

**`TENANT_BASE_DOMAIN`** is left blank at bootstrap. It is auto-populated when the first AI node links via `/manage → Infrastructure`. The control plane works standalone (shopfront, admin, dedicated tenants) without it. In multi-node setups, each tenant's URL comes from its PSA node record — `TENANT_BASE_DOMAIN` is only used for shopfront URL preview defaults.

For the apps stack, the equivalent pattern is:
- shopfront host: `apps.datasquiz.com`
- tenant hostnames: `tenantid.apps.datasquiz.net`
- app repos mounted under `/mnt/apps`
- portal data mounted under `/mnt/portal/<tenantid>` or another operator-selected EBS path

Apps stack storage rule:
- Tenant portal EBS is deploy-owned and may be prepared like a tenant deployment.
- Apps EBS is repository-owned and should be mounted only; preserve git repos and app history.

---

## Step 4 — Bootstrap the control plane

Script 0 sources `platform.conf`, runs `apt-get update`, installs Docker CE, mounts the portal EBS, generates all tokens, then chains Script 1 → Script 2.

```bash
sudo bash $REPO/scripts/0-complete-cleanup.sh --bootstrap
```

**What happens (5 steps):**
1. `apt-get update` + base packages + Docker CE + portal EBS mount + postgres dir permissions
2. Repo sync: `git fetch origin main && git reset --hard origin/main`
3. Generates tokens + `POSTGRES_PASSWORD`, writes all structural values into `platform.conf` (preserves your operator values)
4. Runs `scripts/1-setup-system.sh` — validates env, generates `docker-compose.yml`, `site-config.json`, Caddy route stub
5. Runs the official control-plane deploy helper — rebuilds the Web container through the supported path and reloads Caddy routes

**Expected output:**
```
╔══════════════════════════════════════════════════════════════════╗
║  ✅ Control Plane Bootstrap Complete                            ║
╠══════════════════════════════════════════════════════════════════╣
║  Shopfront : https://ai.datasquiz.com
║  Admin     : https://ai.datasquiz.com/manage
╠══════════════════════════════════════════════════════════════════╣
║  Save these tokens — paste into AI node .env.bridge:           ║
║  CONTROL_PLANE_AUTH_KEY=dqcp_...
║  PLATFORM_API_TOKEN=dqp1_...
║  PLATFORM_CALLBACK_TOKEN=dqcb_...
╚══════════════════════════════════════════════════════════════════╝
```

**Verify:**
```bash
cd $REPO
docker compose ps        # 3 containers: web, postgres, caddy — all "running"
docker compose logs web  # Clean install: "[Bootstrap] No existing admin tenant — register via shopfront to create one"
                         # Existing install: "[Bootstrap] Server-admin tenant ready (root: ai.datasquiz.net)"
```

### Re-bootstrap (existing install)
Safe to re-run: EBS already mounted (skips format), `platform.conf` preserved, tokens regenerated only if empty.

### Updates (API-first; SSH is transport/recovery only)
```
/manage → Operator Admin → Infrastructure → "Redeploy Web"
```
Or:
```bash
curl -s -X POST https://ai.datasquiz.com/api/admin/server/redeploy-web \
  -H "Authorization: Bearer <CONTROL_PLANE_AUTH_KEY>" \
  -H "Content-Type: application/json" \
  -d '{"confirmText":"REDEPLOY WEB"}'
```

---

## Step 5 — Verify the shopfront

Open `https://ai.datasquiz.com`.

- Shopfront loads — packages visible.
- On-demand card shows "Launching soon" — correct, no AI node linked yet.
- Registration form renders with live URL preview.

**If Caddy cert hasn't issued yet** (< 2 min): try `http://ai.datasquiz.com:8080` directly.

---

## Step 6 — Verify backend admin

Open `https://ai.datasquiz.com/manage` — log in with `CONTROL_PLANE_AUTH_KEY`.

- Mission Control loads.
- On a **clean install**: Tenants list is empty — correct. The `datasquiz` super-tenant is created via shopfront registration (Step 9), not at bootstrap time.
- On an **existing install**: `datasquiz` super-tenant is visible.
- Server Resources panel shows `/dev/nvme1n1` as mounted portal device.
- Infrastructure Nodes — empty, expected.

**Run the test suite:**
```bash
cd $REPO && npm run verify:prepush
# Expected: all tests pass, 0 fail
```

---

## Step 7 — Portal EBS visible in backend

Mission Control → Server Resources should show:
```
/dev/nvme1n1   100G  portal  mounted   /mnt/portal
```
If not: click **↻ Refresh**. The panel fetches disk state from the host via the bridge.

> Never edit `docker-compose.yml` directly — it is generated by Script 1 from `platform.conf`.

---

## Step 8 — Control plane ready

- Live at `https://ai.datasquiz.com`
- Postgres on persistent EBS at `/mnt/portal/control-plane-db`
- Admin at `/manage`, shopfront accepting registrations
- Test suite green

---

## Step 9 — Register and bootstrap the super-tenant (AI node)

**AWS first:**
1. Launch EC2 — GPU or CPU-only:
   - **GPU** (`g4dn.xlarge`, Ubuntu 22.04 LTS) — Ollama runs with GPU acceleration; local inference is fast.
   - **CPU-only** (`t3.large` / `m5.xlarge` minimum, Ubuntu 22.04 LTS) — Ollama runs on CPU (slow; use small models like `llama3.2:1b`, `gemma:2b`). **Recommended: set at least one cloud API key** (`OPENAI_API_KEY` or `ANTHROPIC_API_KEY`) so LiteLLM routes to cloud when Ollama is too slow. T70 (completion smoke test) passes instantly with cloud keys.
2. Attach EBS (`/dev/nvme1n1`, 100 GB+, `gp3`).
3. Assign Elastic IP.
4. Security group: `22`, `80`, `443` only on the public internet. **Do not** expose bridge `:8787` to `0.0.0.0/0` — the raw bridge binds loopback or Docker gateway, while remote control-plane traffic uses the source-restricted HTTPS origin on `:443`. Run `bash scripts/verify-bridge-port-exposure.sh` on the target node and set `BRIDGE_PUBLIC_PROBE_HOST=<node-dns>` for the external probe.

**DNS** (replace `ai3` with your chosen tenantId domain):
```
A    ai3.datasquiz.net      → <elastic-ip-of-AI-server>
A    *.ai3.datasquiz.net    → <elastic-ip-of-AI-server>
```

**Self-service shopfront registration flow:**

1. Go to `https://ai.datasquiz.com` (shopfront).
2. Register with:
   - **tenantId:** `ai3-datasquiz` (or your chosen tenant slug; the root domain remains independently configured)
   - **rootDomain:** `ai3.datasquiz.net`
   - **Deployment:** Dedicated
   - **Plan:** Custom / Enterprise
3. Verify email.
4. Complete payment.
   > **Stripe test card:** `4242 4242 4242 4242` / exp `12/34` / CVC `123`
5. You are redirected to `/tenant/ai3-datasquiz/dashboard`.
6. The dashboard opens on the **Bootstrap Server** tab by default. The Setup tab is locked until a bridge heartbeat is confirmed.
7. Enter bridge endpoint: `https://ai3.datasquiz.net` (HTTPS origin only — no `http://`, no `:8787`; raw bridge port stays private per SEC-BRIDGE-PRIVATE-01)
   - **GPU server:** check only if the EC2 has an NVIDIA GPU (installs nvidia-container-toolkit)
   - **CPU-only:** leave unchecked — no GPU toolkit needed; scripts auto-detect and configure CPU mode
8. Click **Generate bootstrap command**. Copy the one-time command (contains a `dqinv_` token) and run it on the EC2:
   ```bash
   git clone git@github.com:ds-jglaine/AIPlatformAutomation.git ~/AIPlatformAutomation
   # then paste the generated command — it includes the --token automatically
   ```
9. Dashboard polls for heartbeat every 15 s. Once the server is live, the dot goes green and the **Setup** tab unlocks automatically.
10. Fill the Setup wizard → **Save & Request deployment** → job queued in Approvals.

Bootstrap handles GPU detection automatically — NVIDIA Container Toolkit and Docker GPU passthrough are installed only if **GPU server** was checked. Zero manual bash beyond the one-liner.

**Expected after bootstrap runs:**
```
✅ Node registered with https://ai.datasquiz.com
✅ Bridge running as systemd service
✅ Heartbeat visible on dashboard within 30 s
✅ Setup tab unlocked
```

> **If the tenant already exists** (e.g. was pre-created): shopfront registration will detect `dashboard_host` is owned and return `existingTenant: true`. The frontend redirects directly to the existing tenant dashboard — nothing is re-created.

---

## Step 10 — Approve and deploy

`/manage` → Approvals → tenant job → select EBS `/dev/nvme1n1` → **Approve**

Live progress in the tenant's **Monitoring** tab and in `/manage → Monitoring`.

```
Script 1 — EBS formatted, docker-compose.yml generated
Script 2 — All containers started: LiteLLM, Qdrant, Ollama, OpenWebUI, Grafana, Caddy
Script 3 — Health checks, ingestion configured, credentials generated
Script 4 — T0-T65 tests: HTTPS routes, LiteLLM, Qdrant, containers, config
```

### Self-service refresh (no operator approval)

| Action | Where | What runs |
|--------|-------|-----------|
| **health-check** | Dashboard → Actions | Script 3 `--health-check` — restarts stopped containers, rebuilds Caddy routes |
| **run-tests** | Dashboard → Actions | Script 4 T0-T65 suite — on-demand test run without full redeploy |
| **ingest** | Dashboard → Actions | Script 3 `--ingest` — syncs Drive → embeds → Qdrant |
| **show-credentials** | Dashboard → Actions | Script 3 `--show-credentials` |
| **Config update** | Dashboard → Setup → Save & Request | Full redeploy — requires operator approval |

---

## Step 11 — Approve the deployment

`/manage` → Approvals → datasquiz job → EBS: `/dev/nvme1n1` → **Approve**

Job transitions: `queued` → `running` immediately.

---

## Step 12 — Deployment runs

Live progress in `/tenant/datasquiz/dashboard` → Monitoring and in `/manage` → Monitoring.

```
Script 1 — EBS formatted (/dev/nvme1n1 → /mnt/datasquiz), docker-compose.yml generated
Script 2 — All containers started: LiteLLM, Qdrant, Ollama, OpenWebUI, Grafana, Caddy, ...
Script 3 — Health checks, ingestion configured, credentials generated
Script 4 — T0-T65 tests: HTTPS routes, LiteLLM, Qdrant, containers, config
```

---

## Step 13 — Stack up, all services green

- All T0-T65 pass → `deployed`; partial failures → `degraded` (check job card)
- OpenWebUI: `https://ai.datasquiz.net`
- LiteLLM: `https://litellm.ai.datasquiz.net`
- Grafana: `https://grafana.ai.datasquiz.net`

**Verify:**
```bash
curl -s https://ai.datasquiz.net/api/health
curl -s https://litellm.ai.datasquiz.net/health/liveliness
curl -s https://qdrant.ai.datasquiz.net/healthz
```

---

## Step 14 — Node activates, shopfront unlocks

`auto_activate=true` means the successful deployment callback automatically:
1. Creates `platform_super_admins` record for `datasquiz`
2. Sets `is_active = TRUE`

> `TENANT_BASE_DOMAIN` is set by Script 1 on the AI node (written into the tenant's `site-config.json`), not by the control plane callback. The control plane reads tenant domain from the PSA `api_endpoint` record — `TENANT_BASE_DOMAIN` in `platform.conf` on the control plane is never written by the callback.

**Result:** Shopfront On-demand card activates. `/manage` → Infrastructure shows node as green.

---

## Step 15 — Spin ai2.datasquiz.net (second node)

> **Operator note (2026-07-08):** ai2 is currently **stopped for cost** — BOOT-AI2-01 deferred. EBS state and pending jobs (#88/#89) are preserved; resume when the instance is powered on again.

**AWS:** T3.2xlarge, attach EBS, Elastic IP.

**DNS:**
```
A    ai2.datasquiz.net      → <elastic-ip>
A    *.ai2.datasquiz.net    → <elastic-ip>
```

`/manage` → Infrastructure → New Server → bridge: `https://ai2.datasquiz.net` (HTTPS origin only — no `http://`, no `:8787`; raw bridge port stays private per SEC-BRIDGE-PRIVATE-01) → Generate → copy.

```bash
AI_REPO=~/AIPlatformAutomation
git clone git@github.com:ds-jglaine/AIPlatformAutomation.git $AI_REPO
sudo bash $AI_REPO/scripts/0-complete-cleanup.sh --bootstrap --token dqinv_<token>
```

Register + deploy `ai2` through the same Steps 10–13 (shopfront registration → Bootstrap Server tab → bootstrap command → heartbeat → Setup wizard → approve).

**After deployment:** Shopfront node picker shows both nodes with heartbeat health. Offline nodes show "Offline — start server first" badge.

---

## Step 16 — Deploy shared tenant ACME

**Register via shopfront:**
1. `https://ai.datasquiz.com` → On-demand → Chat plan → node: `ai.datasquiz.net — GPU`
2. tenantId=`acme`, fill registration → verify email → pay → dashboard
3. Configure wizard → Save & Request deployment

**Operator approves:**
`/manage` → Approvals → `acme` job → EBS: `/mnt/datasquiz` (shared mount, no format) → Approve

**What happens:**
```
Script 2 — SHARED TENANT GUARD → emits DQ_STAGE=shared_guard_applied → exits 0
           Control plane: status = shared_attaching
Script 3 — start_shared_tenant_containers()
           ai-acme-openwebui starts → connects to ai-datasquiz-litellm:4000
           Caddy: acme.ai.datasquiz.net → ai-acme-openwebui:3000
           Emits DQ_STAGE=shared_containers_started
           Control plane: shared_attaching → deployed
Script 4 — HTTPS check for acme.ai.datasquiz.net
```

Result: `https://acme.ai.datasquiz.net` live.

---

## Step 17 — ACME inference via super-tenant

```
ACME browser → acme.ai.datasquiz.net → Caddy → ai-acme-openwebui:3000
             → OpenWebUI → http://ai-datasquiz-litellm:4000/v1 → Ollama/GPU
```

Caddy routes (generated by control plane):
```caddy
acme.ai.datasquiz.net            { reverse_proxy ai-acme-openwebui:3000 }
litellm.acme.ai.datasquiz.net    { reverse_proxy ai-datasquiz-litellm:4000 }
qdrant.acme.ai.datasquiz.net     { reverse_proxy ai-datasquiz-qdrant:6333 }
```

If ACME were on `ai2`, it would connect to `ai-ai2-litellm:4000` instead.

---

## CPU-only deployment wizard recommendations

When the AI node has **no GPU**, configure the wizard as follows for best results:

| Setting | Recommendation | Why |
|---------|---------------|-----|
| **LiteLLM** | Enable | Required for all model routing |
| **OPENAI_API_KEY** | Set | Cloud inference; T70 passes in < 10s |
| **ANTHROPIC_API_KEY** | Set (alternative to OpenAI) | Same as above |
| **Ollama** | Optional — enable with small models only | Runs on CPU but is slow; `llama3.2:1b`, `gemma:2b` are usable |
| **Ollama models** | `llama3.2:1b` or `gemma:2b` | Larger models (7B+) take minutes per inference on CPU |
| **AnythingLLM / OpenWebUI** | Enable as normal | No GPU dependency |
| **Qdrant** | Enable if using RAG | No GPU dependency |
| **N8N** | Enable if using automation | No GPU dependency |
| **Plane** | Enable if using project management | No GPU dependency |

**T70 behavior on CPU-only:**
- With cloud key: T70 passes — LiteLLM routes to OpenAI/Anthropic (< 10s response)
- With Ollama CPU + no cloud key: T70 uses 120s timeout (vs 30s on GPU). First request loads the model into RAM which can take 60-90s on a t3.large. After first load, responses are faster.
- Without any model provider enabled: T70 is SKIPped

**LiteLLM routing on CPU-only:**
Script 2 automatically sets `router_settings.routing_strategy = latency-based-routing` (vs `simple-shuffle` on GPU) and adds a 25s Ollama timeout with cloud fallback. No manual config needed.

---

## Full wipe and re-register a fresh node

Use this when retiring an old node and bringing up a new one (e.g. moving from GPU to CPU-only):

```
1. /manage → Tenants → <old-tenant> → ☠ Full Reset
   → wipes DB records + sends wipe command to old bridge
   → old bridge deletes /mnt/<tenant> and reports back

2. DNS: point new domain at new EC2 Elastic IP
   (A ai3.datasquiz.net → new IP, A *.ai3.datasquiz.net → new IP)

3. Shopfront → Register with new tenantId (e.g. `ai3-datasquiz`) + new rootDomain (`ai3.datasquiz.net`)

4. Follow Steps 9–14 above with the new EC2
```

> If the old EC2 is already terminated, the Full Reset bridge call will fail (bridge unreachable), but the **control plane records are still wiped**. The DB row is gone — registration of a new tenantId proceeds normally. If the same tenantId is re-used, registration detects it and returns the existing dashboard.

---

## Verification Checklist

```
Control plane
□ https://ai.datasquiz.com loads shopfront
□ /manage loads, Mission Control shows all tenants
□ Infrastructure nodes: ai.datasquiz.net green; ai2.datasquiz.net green when online (currently deferred — stopped for cost)
□ npm run verify:prepush — 0 fail

Super-tenant (ai3.datasquiz.net — CPU-only example)
□ https://ai3.datasquiz.net → OpenWebUI
□ https://litellm.ai3.datasquiz.net/health/liveliness → {"status":"healthy"}
□ https://grafana.ai3.datasquiz.net → Grafana (if enabled)
□ GPU: nvidia-smi (GPU only) — skip on CPU-only nodes

Shared tenant ACME
□ https://acme.ai.datasquiz.net → OpenWebUI
□ Chat routes via ai-datasquiz-litellm
□ /manage → Tenants → acme: status=deployed, type=shared

Second node (ai2.datasquiz.net)
□ Heartbeat green in Infrastructure Nodes
□ Node picker shows ai2 as available

Resilience
□ POST /api/admin/server/redeploy-web with confirmText `REDEPLOY WEB`, or the official SSH authority helper during recovery → all tenants still deployed
□ npm test — 0 fail
```

---

## Quick Reference

### Control plane bootstrap (first time)

```bash
# 1. Clone
eval "$(ssh-agent -s)" && ssh-add ~/.ssh/github_datasquiz
REPO=~/Datasquiz_Web_AI
git clone git@github.com:ds-jglaine/Datasquiz_Web_AI.git $REPO

# 2. Fill in operator values (MARKETING_HOST, PORTAL_EBS_DEVICE, SUPPORT_EMAIL, SMTP_*, STRIPE_*)
cp $REPO/platform.conf.example $REPO/platform.conf
nano $REPO/platform.conf

# 3. Bootstrap — one command, no flags
sudo bash $REPO/scripts/0-complete-cleanup.sh --bootstrap
```

### Authority-host git push (ds-web)

Push from the web authority host with an inline agent socket — do not rely on a stale forwarded agent:

```bash
eval "$(ssh-agent -s)" && ssh-add ~/.ssh/github_datasquiz
SSH_AUTH_SOCK=$SSH_AUTH_SOCK GIT_SSH_COMMAND="ssh -o BatchMode=yes" \
  git -C ~/Datasquiz_Web_AI push origin main
```

Run `npm run verify:prepush` on the exact commit before push. If the gate already passed on that commit and you need the documented downsize path (GATE-FAIL-CLOSED-01), use `ALLOW_SKIP_VERIFY_PREPUSH=1 SKIP_VERIFY_PREPUSH=1 git push origin main` (bare SKIP ignored; never `--no-verify`; then `scripts/wait-for-gha.sh`) (SSH rate-limit recovery only — document in the commit message).

Docs-only commits do not require a web container rebuild when the running image already matches the last code deploy.

### Control plane operations

```bash
# Redeploy (API-first; SSH is transport/recovery only)
curl -s -X POST https://ai.datasquiz.com/api/admin/server/redeploy-web \
  -H "Authorization: Bearer <CONTROL_PLANE_AUTH_KEY>" \
  -H "Content-Type: application/json" \
  -d '{"confirmText":"REDEPLOY WEB"}'

# Or: /manage → Operator Admin → Infrastructure → "Redeploy Web"

# Run test suite
cd $REPO && npm run verify:prepush
```

### AI node

```bash
# Bootstrap (token contains all metadata — no flags needed)
sudo bash $AI_REPO/scripts/0-complete-cleanup.sh --bootstrap --token dqinv_<token>

# Bridge verification; restart through API when possible, systemctl only for break-glass recovery
systemctl status datasquiz-platform-bridge
journalctl -u datasquiz-platform-bridge -n 50 --no-pager
systemctl restart datasquiz-platform-bridge

# Container logs
docker logs ai-datasquiz-litellm --tail 100
docker logs ai-acme-openwebui --tail 100
```

### Tenant self-service (dashboard, no SSH)

```
Dashboard → Actions → "health-check"    # Restart containers, rebuild Caddy routes
Dashboard → Actions → "ingest"          # Sync Drive → embed → Qdrant
Dashboard → Setup → Save & Request      # Full redeploy (operator approval required)
```

### Operator (all via /manage)

```
/manage → Approvals                                              # Approve deploy jobs
/manage → Operator Admin → Infrastructure → "Redeploy Web"      # Git pull + rebuild web container
/manage → Tenants → <tenant> → ☠ Full Reset                     # Remove records + wipe /mnt/<tenant>
/manage → Infrastructure Nodes                                   # Add nodes, heartbeats, activate
```

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|-------------|-----|
| `POSTGRES_VOLUME is not an absolute path` | Named volume in `platform.conf` | Re-run bootstrap — Script 0 sets this correctly |
| Web container: `could not open file "global/pg_filenode.map": Permission denied` | Postgres data dir has wrong ownership after re-bootstrap | `postgres:16-alpine` runs as UID 70 (not 999 used by the Debian image). Script 0 runs `chown -R 70:70 /mnt/portal/control-plane-db` — re-run bootstrap to fix |
| Bootstrap: `local: can only be used in a function` | Shell variable declared with `local` outside a function | Already fixed in Script 0 — pull latest and re-run |
| Bootstrap: `_setenv: command not found` | Helper function called before it's defined | Already fixed in Script 0 — pull latest and re-run |
| Bootstrap: `git pull failed (local changes?)` | Auto-generated files blocking pull | Already fixed — bootstrap now uses `git fetch + reset --hard origin/main` |
| `SUPPORT_EMAIL is required` | Missing from `platform.conf` | Add `SUPPORT_EMAIL=ops@your.domain` to platform.conf operator section |
| Emails queued, not sent | `SMTP_USERNAME`/`SMTP_PASSWORD` blank | Use SES SMTP credentials (not IAM keys) — generate in AWS SES console |
| Shopfront on-demand shows "Launching soon" | No active PSA node | Complete Steps 9–14; node auto-activates on first deployment |
| Tenant stuck at `shared_attaching` | Script 3 health-check not run | `/manage` → Tenants → \<tenant\> → Actions → health-check |
| Bridge returns 401 | Stale dispatch token after bootstrap rotation | Token self-heals via heartbeat (bridge sends current `platformApiToken`; CP updates DB). Also: sync-scripts retries with `node_api_token` on 401. If neither helps, re-bootstrap to regenerate tokens. |
| Super-tenant dashboard shows DNS error (`ai2.datasquiz.net` NXDOMAIN) | Client DNS cache — browser can't resolve AI node vanity domain | Use `ai.datasquiz.com/tenant/datasquiz/dashboard` — the 🛠 Admin button in `/manage → Tenants` opens the super-tenant dashboard via control-plane-relative URL, bypassing AI node DNS entirely. Also: flush browser DNS cache at `chrome://net-internals/#dns`. |
| Deployment `degraded` — HTTPS tests fail | Caddy cert pending or DNS not propagated | Wait 2–5 min; re-run health-check |
| ACME OpenWebUI can't reach LiteLLM | Docker network mismatch | Verify ACME container is on `config_ai-datasquiz-network`; check bridge logs |
| Web change not taking effect | Ran `docker compose up -d` directly | Use `/manage → Operator Admin → Infrastructure → Redeploy Web` or `POST /api/admin/server/redeploy-web` with `confirmText: "REDEPLOY WEB"`; SSH helper is only the authority transport/recovery path |
| Portal DB lost after reboot | EBS not in `/etc/fstab` | Script 0 adds it automatically — verify with `grep nvme /etc/fstab` |
| Bridge callback connection refused | `PLATFORM_CALLBACK_BASE_URL` set to internal address | Must be `https://ai.datasquiz.com` — Script 0 sets this; verify in `platform.conf` |

---

## Apps Marketplace — Billing Integration with Control Plane

**Source:** Absorbed from retired billing control-plane runbook (ARCH-API-BILLING-01 phase 2)

The Apps marketplace routes checkout/pay through the Web control plane when `preferControlPlaneBilling` is true (token is set and `NODE_ENV != test`).

**Web internal API endpoints (Apps calls these):**
- `POST /api/internal/billing/marketplace/checkout` — creates checkout row
- `POST /api/internal/billing/marketplace/pay` — completes payment and activates

### Wire the Apps → Web billing link

**1. Obtain a control-plane service token (on ai.datasquiz.com):**

Use the `dqcp_*` value from `platform.conf` (`CONTROL_PLANE_AUTH_KEY`) or an admin-generated key from `/manage → Actions → Generate admin key`.

**2. Store it on the Apps server:**

```
Apps /manage → Actions → Set control plane token
```

Or via API:
```bash
curl -X POST https://apps.datasquiz.com/api/manage/actions/set-control-plane-token \
  -H "Cookie: <manage_session>" \
  -H "Content-Type: application/json" \
  -d '{"token":"<control-plane-service-token>"}'
```

Do not commit tokens. Use the manage UI or sealed env injection on the Apps authority host only.

**3. Verify:**

```bash
npm run verify:billing-control-plane-prod   # from ds-web
# or: bash scripts/verify-billing-control-plane-prod.sh  # on Apps authority
```

**Rollback:** Set `APPS_BILLING_LOCAL=1` on the marketplace container to revert to local billing (emergency only).

**Gate:** `ARCH-API-BILLING-01` — `verify-billing-control-plane-prod.sh` must pass.

## GitHub Actions secrets and variables (canonical registry)

Single source of truth for every CI credential across the five repositories.
Secret VALUES never appear in Git — this registry describes names, purpose, and
where to configure them. Update this table in the same commit as any workflow
change that adds or removes a secret/variable.

| Repository | Workflow | Kind | Name | Purpose | Must match |
|---|---|---|---|---|---|
| Datasquiz_Apps_AI | `validate-marketplace.yml` | secret | `CROSS_REPO_PAT` | Read-only checkout of `APPSPlatformAutomation` + `Datasquiz_Web_AI` so GitHub runners execute the full marketplace gate (authoritative gate per SRE-APPS-MEM-02) | — |
| Datasquiz_Apps_AI | `catalog-refresh.yml` | secret | `CATALOG_REFRESH_SECRET` | Authorizes `POST /api/manage/catalog/refresh` on the apps server | `CATALOG_REFRESH_SECRET` in the apps host `~/Datasquiz_Apps_AI/.env` |
| Datasquiz_Apps_AI | `catalog-refresh.yml` | variable | `APPS_SERVER_URL` | Target marketplace base URL (`https://apps.datasquiz.com`) | — |
| APPSPlatformAutomation | `catalog-refresh.yml`, `generate-app-ideas.yml` | secret | `CATALOG_REFRESH_SECRET` | Same as above — post-merge catalog refresh + ideas drain | apps host `.env` |
| APPSPlatformAutomation | `catalog-refresh.yml`, `generate-app-ideas.yml` | variable | `APPS_SERVER_URL` | Same as above | — |
| AIPlatformAutomation | `sync-ai-node.yml` | variable | `CONTROL_PLANE_URL` | `https://ai.datasquiz.com` — post-merge script sync fan-out | — |
| AIPlatformAutomation | `sync-ai-node.yml` | secret | `DATASQUIZ_GITHUB_SYNC_KEY` | Auth for `POST /api/admin/nodes/sync-scripts` | control-plane `platform.conf` |
| AIPlatformAutomation | `sync-ai-node.yml` | secret | `CONTROL_PLANE_AUTH_KEY` | Legacy fallback auth for the same call | control-plane `platform.conf` (`dqcp_`) |
| AIPlatformAutomation | `sign-release.yml` / `release-sign.yml` | none | (OIDC / `GITHUB_TOKEN`) | Keyless cosign supply-chain signing | — |
| Datasquiz_Web_AI | `test.yml` (Verify prepush) | none | — | Full `npm test` on GitHub runners for every push/PR | — |
| Datasquiz_Web_AI | `gate-tests.yml` (self-hosted) | secret | `APPS_EC2_KEY` | SSH key loaded into ssh-agent by workflow (CI-APPS-EC2-KEY-WIRE-01); runner must be online (CI-SELF-HOSTED-RUNNER-01) — see `docs/runbooks/CI_OPERATOR_SETUP.md` | `~/.ssh/ec2-ai` |
| AIPlatformAutomation | `validate-deployment-engine.yml` | none | — | Platform suite + script syntax on GitHub runners for every push/PR | — |
| Datasquiz_LearnPlatform | `validate-learn-vehicle.yml` | none | — | Script syntax + doc/env contract on GitHub runners; engine behavior gates run in Datasquiz_Apps_AI CI; live-contract verify stays host-side | — |

### Creating `CROSS_REPO_PAT` (one-time, ~2 minutes)

1. GitHub → your avatar → **Settings → Developer settings → Personal access
   tokens → Fine-grained tokens → Generate new token**.
2. Name: `datasquiz-ci-cross-repo-read`. Expiration: 90 days (add a rotation
   reminder; regenerating and re-pasting the secret is the whole rotation).
3. Resource owner: `ds-jglaine`. Repository access: **Only select
   repositories** → `APPSPlatformAutomation` and `Datasquiz_Web_AI`.
4. Permissions → Repository permissions → **Contents: Read-only**
   (Metadata: Read is added automatically). Nothing else.
5. Generate and copy the token (shown once).
6. Repo `Datasquiz_Apps_AI` → **Settings → Secrets and variables → Actions →
   Secrets → New repository secret** → Name `CROSS_REPO_PAT` → paste → Add.
7. Verify: Actions → **Validate Marketplace** → Re-run → the two cross-repo
   checkout steps and the full `npm test` gate go green.

A classic PAT with `repo` scope also works but grants far more than needed —
prefer the fine-grained token above.
