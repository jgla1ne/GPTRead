# AIPlatformAutomation — Deployment Engine

The execution layer for Datasquiz AI Platform. Five bash scripts that set up, deploy, configure, and test tenant AI stacks. Plus the HTTP bridge server that receives job dispatch from the control plane.

**Full deployment guide:** `Datasquiz_Web_AI/DEPLOYMENT_GUIDE.md`

---

## Architecture

```
ai.datasquiz.com  (control plane — manages everything)
ai-node.datasquiz.com  → CNAME → web (proposed single Apps/Learn AI entry)
      ↓ job dispatch (HTTP, PLATFORM_API_TOKEN)
bridge/server.js  (host-internal port 8787 on each AI node; Caddy terminates public TLS)
      ↓
scripts/1-4       (run on the AI node)
      ↓ callback
ai.datasquiz.com  (status updates, test reports)
```

**Node roles (target):** **ai3** `t3.large` non-GPU / starter (demo, cheap always-on);
**ai2** `g4dn.xlarge` / builder (paid GPU + **code-server + continue.dev** primary AI-dev host);
**ai** `g5.xlarge` / high (flagship models when stood up). Per-node LiteLLM is mandatory;
pool clients use Web `/api/apps/v1` (via `ai-node.datasquiz.com` once DNS exists).
Canonical matrix: `Datasquiz_Web_AI/docs/AI_NODE_TOPOLOGY.md`.
**Gates (all repos):** `Datasquiz_Web_AI/docs/GATED_TESTS_MAP.md` (zero-error / zero-regression; this repo = Validate Deployment Engine).
**Product/UX:** Web `PRD.md` · `docs/WORLD_CLASS_PRODUCT_PLAN_2026-07-09.md`.

---

## Zero-Command Bootstrap (new server)

```bash
# 1. Generate token from control plane:
#    ai.datasquiz.com/manage → Infrastructure → New Server
#    Fill: node name, region, capacity, GPU → Generate Bootstrap Command

# 2. On the new server — ONE command does everything:
git clone git@github.com:ds-jglaine/AIPlatformAutomation.git && cd AIPlatformAutomation
sudo bash scripts/0-complete-cleanup.sh --bootstrap --token dqinv_<token>
```

**What `--bootstrap` does automatically:**
- Installs Docker + Node.js (if missing)
- Installs EC2 operator tooling (`awscli`, `nvme-cli`, `growpart`/cloud utils)
- Configures sudoers helpers (`datasquiz-ebs-setup`, `datasquiz-docker-dataroot`, `datasquiz-tenant-cleanup`)
- Writes `.env.bridge` with fresh tokens
- Starts bridge on port 8787 as systemd service (auto-restarts on reboot)
- Registers with control plane using all metadata from the invite token
- Sets `auto_activate=true` — node activates automatically after first tenant deployment
- On NVIDIA nodes: validates `nvidia-container-runtime` + CUDA userspace visibility (`libcuda.so`) during bootstrap/setup

No Pending Activation step. No Setup Agent step. No second command.

**Optional flags:**
```bash
--name "My Node Label"    # Override display name (default: hostname)
--api-endpoint <url>      # Override bridge URL (default: auto-detected public IP)
--no-activate             # Skip auto-activation (manual activation from UI)
```

---

## Scripts

| Script | Purpose |
|--------|---------|
| `0-complete-cleanup.sh` | **Bootstrap** (`--bootstrap`) OR tenant stack wipe (default mode) |
| `1-setup-system.sh` | Mount EBS, generate docker-compose.yml, write platform.conf |
| `2-deploy-services.sh` | Start all containers, configure rclone. Shared tenants exit early with `DQ_STAGE=shared_guard_applied` |
| `3-configure-services.sh` | Health checks, ingestion, credentials. Shared tenants: `start_shared_tenant_containers()` → emits `DQ_STAGE=shared_containers_started` |
| `4-run-tests.sh` | T0-T72 automated post-deploy test suite, writes JSON report |

Scripts 1–4 are dispatched by the control plane automatically on job approval. Script 0 is called for bootstrap or wipe.

## Documentation + Test Sync Rule

- For every deployment-engine change, update in the same PR:
  - `AIPlatformAutomation/TESTING.md` (engine-level gates and commands),
  - `AIPlatformAutomation/TODO.md` (backlog status and evidence),
  - `Datasquiz_Web_AI/TESTING.md` if control-plane contract or UI behavior changes.
- Runtime truth commands:
  - `cd /home/jglaine/AIPlatformAutomation && node scripts/run-tests.js`
  - `cd /home/jglaine/Datasquiz_Web_AI && npm run verify:prepush`
- Do not treat hardcoded test counts in docs as authoritative; update docs only after re-running gates.

## Live Validation Scripts

| Script | Purpose |
|--------|---------|
| `scripts/test/test-plane-sync.sh` | Calls `/api/admin/control-plane/plane-sync` and asserts `ok=true` |
| `scripts/test/test-ai2-multiserver.sh` | Verifies ai2 DNS, node heartbeat/active status, ping + KPI through control-plane proxy |
| `scripts/test/test-ingestion-live.sh` | Runs tenant `stack-action: ingest` + `health-check`, asserts ingested files and Qdrant ingestion vectors |
| `scripts/test/test-wipe-cycle.sh` | Wipes a tenant, verifies `datasquiz` survives, then queues/approves redeploy and waits for `succeeded` |
| `scripts/test/test-all.sh` | Runs API + Caddy + all live checks (`--smoke` for preflight-only mode, `--live-strict` to fail on missing live credentials) |

Populate live-test env vars using `scripts/test/live.env.example` before running strict mode.

---

## DQ_STAGE Lifecycle Markers

Scripts emit machine-readable stage codes on stdout. The bridge parses these and includes them in the callback payload as `deploymentStage`. The control plane drives the tenant state machine from these signals.

| Stage code | Script | Control plane action |
|-----------|--------|---------------------|
| `shared_guard_applied` | Script 2, SHARED TENANT GUARD | `tenant.status = shared_attaching` (not deployed) |
| `shared_containers_started` | Script 3, after `start_shared_tenant_containers` | `tenant.status = deployed` |

---

## Bridge Endpoints

| Endpoint | Method | Auth | Purpose |
|----------|--------|------|---------|
| `/health` | GET | None | Liveness |
| `/v1/control-plane/jobs` | POST | `PLATFORM_API_TOKEN` | Receive + execute jobs |
| `/v1/node/kpi` | GET | `PLATFORM_API_TOKEN` or read-only `CP_NODE_TOKEN` | CPU/RAM/GPU/disk metrics |
| `/v1/jobs/:id/output` | GET | `PLATFORM_API_TOKEN` | Live log streaming |
| `/v1/control-plane/admin/wipe-tenant` | POST | `PLATFORM_API_TOKEN` | Wipe tenant filesystem |
| `/v1/control-plane/admin/setup-agent` | POST | `PLATFORM_API_TOKEN` | Re-run sudoers setup |
| `/v1/control-plane/admin/rotate-node-token` | POST | `PLATFORM_API_TOKEN` | Rotate `CP_NODE_TOKEN` on-node and persist to `.env.bridge` |

---

## Tokens

| Token | Direction | Env var | Used for |
|-------|-----------|---------|---------|
| `PLATFORM_API_TOKEN` (dqp1_) | Control plane → bridge | `.env.bridge` | All inbound job dispatch |
| `CP_NODE_TOKEN` (dqn1_) | Bridge → control plane; read-only node probes | `.env.bridge` | Heartbeat validation plus KPI/GPU reads only |
| `PLATFORM_CALLBACK_TOKEN` (dqcb_) | Bridge → control plane | `.env.bridge` | Job callbacks |

Heartbeat (every 60s): `POST https://ai.datasquiz.com/api/deployment-engine/nodes/:nodeId/heartbeat`  
Authorization: `Bearer <CP_NODE_TOKEN>`

## Inbound Bridge Boundary

Fresh bootstrap binds raw port `8787` to Docker's host gateway (normally
`172.17.0.1`) so Caddy and tenant containers can use
`host.docker.internal` without exposing the socket on the EC2 public
interface. Server-admin Caddy routes `/v1/control-plane/*`, `/v1/node/*`,
`/health`, and `/api/health` over HTTPS. Set a space-separated
`BRIDGE_TRUSTED_CIDRS` value in `platform.conf` to make every other source
receive `404`; the stored control-plane endpoint should be the TLS base URL,
for example `https://ai3.datasquiz.net`, with no `:8787` suffix.

---

## Git Push

```bash
eval "$(ssh-agent -s)" && ssh-add ~/.ssh/github_datasquiz
GIT_SSH_COMMAND="ssh -i ~/.ssh/github_datasquiz" git push origin main
```

## Bootstrap GitHub Sync Key (AI nodes)

`/v1/node/git-pull` needs GitHub auth on each AI node for private repos.

Preferred bootstrap-time provisioning:

```bash
sudo GITHUB_DEPLOY_KEY_PATH=/home/<user>/.ssh/github_datasquiz \
  bash scripts/0-complete-cleanup.sh --bootstrap --token <invite-token>
```

Alternative (CI-safe):

```bash
sudo GITHUB_DEPLOY_KEY_B64="$(base64 -w0 ~/.ssh/github_datasquiz)" \
  bash scripts/0-complete-cleanup.sh --setup-agent-user <deploy_user>
```

Script 0 installs/reuses `/home/<deploy_user>/.ssh/github_datasquiz` and bridge git-pull reports a remediation hint when key is missing.

---

Canonical docs: `CLAUDE.md` · `Datasquiz_Web_AI/DEPLOYMENT_GUIDE.md`

`Datasquiz_LearnPlatform` (learn.datasquiz.com) is a GPU-pool consumer, not a peer of this repo: its Instant Quiz generation and any other AI calls route through the same shared LiteLLM proxy on these nodes via the Apps Gateway (`ai.datasquiz.com/api/apps/v1/*`), exactly like `apps.datasquiz.com`. This repo never deploys or wipes Learn-specific state — Learn has zero tenant footprint on the AI nodes.

## GitHub Sync Token Rotation

`.github/workflows/sync-ai-node.yml` uses GitHub Actions variable `CONTROL_PLANE_URL=https://ai.datasquiz.com` and secret `CONTROL_PLANE_AUTH_KEY`. If the control-plane `dqcp_` token changes, update the GitHub Actions secret immediately. Until GitHub has the new value, workflow sync requests fail with HTTP `401` or `403`. The workflow prints that remediation directly in the failed run.
