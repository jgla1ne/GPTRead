# Datasquiz Apps Platform

Canonical docs (this repo): `PRD.md` · `CLAUDE.md` · `README.md` · `TODO.md` · `docs/LOOPS.md` · `TESTING.md` · `DEPLOYMENT.md`.
**Cross-repo authority (Web):** `Datasquiz_Web_AI/PRD.md` · `docs/WORLD_CLASS_PRODUCT_PLAN_2026-07-09.md` · `docs/GATED_TESTS_MAP.md` (zero-error / zero-regression) · `docs/AI_NODE_TOPOLOGY.md` · `TODO.md` · `docs/LOOPS.md`.

---

## Quick Start (new agent handover)

**Read in this order:**
1. `PRD.md` — product spec, architecture, deployment shape, release gates
2. `CLAUDE.md` — core principles and non-negotiables
3. `README.md` — repo overview and current runtime contract
4. `DEPLOYMENT.md` — deployment runbook
5. `TESTING.md` — regression gate and test contract
6. `TODO.md` — active execution backlog
7. `docs/LOOPS.md` — local Apps loop workflow
8. `Datasquiz_Web_AI/docs/LOOPS.md` — cross-repo status
9. `Datasquiz_Web_AI/docs/GATED_TESTS_MAP.md` — local + GHA gates (zero-error / zero-regression)
10. `Datasquiz_Web_AI/docs/WORLD_CLASS_PRODUCT_PLAN_2026-07-09.md` — experience acceptance

**Go/No-Go:** `npm test` · before push: `npm run verify:prepush`

### Before you push

| Repo | One-time hook setup | Pre-push gate |
|------|---------------------|---------------|
| **Datasquiz_Apps_AI** (this repo) | `bash ../Datasquiz_Web_AI/scripts/git-hooks/install-hooks.sh apps` | `npm run verify:prepush` (includes APPS `test-apps.js` when reachable) |
| **APPSPlatformAutomation** (manifests) | `git config core.hooksPath .githooks` in `/mnt/apps/APPSPlatformAutomation` | `npm test` (= GitHub **Validate Apps**) |

APPS contributors: see `APPSPlatformAutomation/TESTING.md`. Cross-repo matrix: `Datasquiz_Web_AI/docs/LOOPS.md` §3.

---

## What this repo is

This repo is the `apps.datasquiz.com` marketplace and control plane for Datasquiz apps —
and, host-aware in learn mode, it is also the engine behind `learn.datasquiz.com`
(Datasquiz Learn, a dedicated Kids-Play-style immersive learning destination for children;
see PRD.md §A3.4). Learn is never a fork — same codebase, same gate.

It:
- sells app subscriptions
- provisions tenant app access
- routes app execution to linked AI nodes or standalone providers
- loads app codebases from a git-versioned app library root
- serves the Learn kids space and curriculum-driven learning journey when running in learn mode

Bedtime Story Generator is the first marketplace app, not the thing the bootstrap script deploys. It lives inside the shared app monorepo at `/mnt/apps/APPSPlatformAutomation/apps/bedtime-story`, and its app-specific product contract lives at `/mnt/apps/APPSPlatformAutomation/apps/bedtime-story/PRD.md`.

Bootstrap now pulls from the upstream remote `Datasquiz_Apps_AI` and places it on disk as `APPSPlatformAutomation`.

Deployment follows the Datasquiz platform pattern:
- marketplace/control-plane repo under `/home/jglaine/Datasquiz_Apps_AI`
- shopfront and backend at `apps.datasquiz.com`
- app repositories under `/mnt/apps`
- tenant portal data under `/mnt/portal/<tenantid>`

## Marketplace Flow

1. Buyer adds one or more active apps to the marketplace cart and submits email, tenant slug, and payment details.
2. Payment creates a paid checkout, a pending tenant activation, purchased-app entitlements, and a one-time account-setup token.
3. The marketplace queues an account-setup email containing `https://apps.datasquiz.com/create-account?token=...&tenant=tenantid (apex until TLS-WILDCARD-01; E1-S1)`.
4. The buyer creates a password, then logs in at `tenantid.apps.datasquiz.net/login`.
5. The authenticated portal at `tenantid.apps.datasquiz.net/portal` shows the purchased apps ready to launch from their registered codebase paths.
6. The available AI node in the cluster handles app generation requests. The legacy trusted `/api/platform/payment-complete` handoff remains supported for external billing integrations.

## Architecture Intent

`apps.datasquiz.com` should be a product marketplace and app control plane, not a separate AI stack. The AI capability comes from the Datasquiz super tenant cluster or a standalone provider fallback.

**AI entry (target):** stacks should call the Web Apps Gateway at
`https://ai-node.datasquiz.com/api/apps/v1/*` (CNAME → always-on web / `ai.datasquiz.com`).
Today the live base remains `https://ai.datasquiz.com/api/apps/v1/*`. Node roles: **ai3**
`t3.large` non-GPU (cheap always-on / Apps cost default), **ai2** `g4dn.xlarge` paid GPU +
codeserver/continue.dev, **ai** `g5.xlarge` flagship. Routing is `default_first` then
failover — see Web `docs/AI_NODE_TOPOLOGY.md`. This apps host stays lightweight (`t3.micro`
target); it does not host the pool router.

The marketplace should:
- keep the buyer and tenant UX simple
- hide model and infrastructure details
- call the Datasquiz tenant API or ProxyLLM gateway with scoped tenant/API credentials
- tolerate node loss by routing to another linked node or to standalone provider mode
- store app catalog, entitlements, billing state, and app launch metadata in the app database
- load app codebases from `/mnt/apps` so EBS moves do not break serving
- auto-discover app folders from the mounted app library root and let operators enable, disable, or reload them after `git pull`

## Current Surfaces

Run the app:

```bash
npm start
```

Then open:

```text
http://127.0.0.1:4177
```

Product surfaces:
- `/` - marketplace shopfront
- `/app` - legacy route that now redirects to the featured mounted app
- `/apps/:appId/` - static app assets served from the discovered app repo
- `/manage` - backend control plane for linked nodes, app catalog, billing, and usage

Features included:
- cart checkout, dummy payment adapter, queued account-setup email, one-time password creation, tenant login, purchased-app portal entitlements, and backward-compatible external payment handoff
- admin login for `/manage`
- paid tenant-space activation flow
- bootstrap-link action for Datasquiz stack metadata
- app catalog primitives with codebase path and EBS location metadata
- linked-node / standalone engine selection groundwork
- dark and light theme
- protagonist name
- scenario prompt
- theme selector
- character selector
- photo upload
- story preview
- full-screen view mode
- read-aloud
- export via browser print
- API-backed story generation
- tracked generation jobs
- child-safe local story generator with variable page count
- saved story library
- local mock AI mode while super tenant deployment is pending
- backend tenant configuration form
- linked-node bootstrap invite generation
- headless node register and heartbeat endpoints
- systemd heartbeat timer templates for linked nodes
- auto-discovery of app repos from `NSG_APPS_ROOT`
- app reload path after `git pull`
- health check, billing sync, and usage summary APIs

State migration note: `/data/store.json` remains the live marketplace authority.
`ARCH-APPS-STATE-01` provides executable PostgreSQL schema initialization behind
`DATABASE_URL`; dual-write, read cutover, backup, and restore proof remain
required before PostgreSQL becomes authoritative.

Local admin setup:

```bash
cp .env.example .env
NSG_ADMIN_USERNAME=admin NSG_ADMIN_PASSWORD='replace-this' npm start
```

Open `/manage`, login, save linked tenant metadata, then use `Activate paid tenant` to simulate the purchase-to-tenant-space flow.

Bootstrap helper:

```bash
./scripts/bootstrap-app-marketplace.sh
```

The helper creates `.env`, generates an admin password, prepares `NSG_DATA_DIR`, prepares `NSG_PORTAL_ROOT`, prepares `/mnt/apps`, builds the marketplace web/backend container, installs the systemd unit, enables it, and starts the stack automatically.

`NSG_DATA_DIR` stores marketplace backend state. `NSG_PORTAL_ROOT` points at the mounted portal EBS root, normally `/mnt/portal`, and tenant folders are created as `/mnt/portal/<tenantid>`.

Linked-node bootstrap from `ai.datasquiz.com/manage`:

```bash
sudo bash scripts/0-complete-cleanup.sh --bootstrap \
  --token dqinv_xxx \
  --control-plane-url https://ai.datasquiz.com \
  --api-endpoint http://apps.datasquiz.net:8787 \
  --portal-root /mnt/portal \
  --apps-root /mnt/apps \
  --portal-device /dev/nvme1n1 \
  --apps-device /dev/nvme2n1 \
  --apps-repo git@github.com:ds-jglaine/APPSPlatformAutomation.git
```

Bridge/agent contract for linked apps nodes:
- `scripts/0-complete-cleanup.sh --bootstrap` is the canonical entrypoint from `ai.datasquiz.com/manage`.
- The bootstrap must:
  - register through `POST /api/admin/super-admin-nodes/register` using the invite token,
  - persist `NODE_API_TOKEN` (`dqna_`) and `PLATFORM_API_TOKEN` (`dqpa_`) to `/etc/datasquiz-app-node.env`,
  - install `datasquiz-platform-bridge` on port `8787`,
  - install the app heartbeat timer,
  - verify `http://127.0.0.1:4177/api/health/ready` before declaring success,
  - leave the marketplace app itself on `127.0.0.1:4177`.
- After first bootstrap, agent-only repair is:

```bash
sudo bash scripts/0-complete-cleanup.sh --setup-agent-user jglaine
```

This mode registers the node with the marketplace control plane and installs a systemd heartbeat timer so the node can keep reporting status headlessly.

The bootstrap goal is intentionally narrow and matches the proven Datasquiz framework:
- install bridge on `:8787`
- persist `dqna_` + `dqpa_` tokens to `/etc/datasquiz-app-node.env`
- start heartbeat back to `ai.datasquiz.com`
- prove `API READY` on `http://127.0.0.1:4177/api/health/ready`
- leave AI-pool pairing and product configuration for the next operator step after heartbeat is green

Storage-aware bootstrap:
- `--portal-root` controls tenant portal data, normally `/mnt/portal`
- `--apps-root` controls app git repos, normally `/mnt/apps`
- `--portal-device` may be used for a fresh tenant portal EBS device
- `--apps-device` may be used for the dedicated app-library EBS device
- the bootstrap contract must support first-time initialization on a fresh apps server and safe reuse on subsequent mounts

## App Library Contract

Apps are not deployed by the bootstrap script.

- The canonical app library is a git-versioned monorepo at `/mnt/apps/APPSPlatformAutomation`.
- Each app lives in its own folder, for example `/mnt/apps/APPSPlatformAutomation/apps/bedtime-story`.
- App discovery supports either `datasquiz-app.json` or `package.json` with `datasquizApp` metadata in each app folder.
- Static browser apps are served from the app manifest's `staticDir`, normally `public`.
- The marketplace backend stores only metadata: codebase path, version, tests command, EBS location, active/inactive state.
- The backend can discover new app folders automatically and refresh repo metadata after `git pull`.
- If the EBS volume moves, updating the mounted `/mnt/apps` path is sufficient; the marketplace still serves through the same backend contract.

## Lightweight Deployment Shape

Keep the initial apps server lightweight:

- one Node process in one Docker container
- no app build pipeline on the server
- static app repos mounted read-only from `/mnt/apps`
- persistent marketplace state in `NSG_DATA_DIR`
- tenant portal data in `NSG_PORTAL_ROOT/<tenantid>`
- AI work delegated to linked nodes or standalone provider fallback

This keeps `apps.datasquiz.com` suitable for a small web instance while the heavy work remains on `ai.datasquiz.net` or provider-backed routes.

## Recommended First Implementation

Keep the MVP lightweight:

- Static or Node/Express app for the parent UI
- Postgres for users, subscriptions, storybooks, and generated API key references
- Redis for generation jobs, request throttling, and cache
- Datasquiz AIPlatform tenant API key for generation
- LiteLLM routing through the selected super tenant or cluster node
- Stripe membership at `$10/month`

Local GPU is not required for the MVP if story generation uses external models through LiteLLM. A GPU node becomes valuable for private local inference, high-volume margin control, or future illustrated story generation.

## Repo Map

- `index.html` - interactive product mockup
- `styles.css` - Datasquiz-inspired dark/light visual system
- `app.js` - browser client for shopfront, tenant app, backend, generation, library, upload, and view mode
- `server.js` - portable Node HTTP app, billing stub, management APIs, and AIPlatform adapter
- `DEPLOYMENT.md` - test deployment and future move notes
- `scripts/bootstrap-night-story.sh` - local/server bootstrap helper for the marketplace server and linked-node mode
- `scripts/0-complete-cleanup.sh` … `scripts/4-run-tests.sh` — canonical 4-key automation (see `docs/FOUR_KEY_ARCHITECTURE.md`)
- `scripts/bootstrap-app-marketplace.sh` - thin wrapper → Script 0 `--bootstrap`
- `docker-compose.yml` - container runtime for the web stack
- `Dockerfile` - production image build for the marketplace/control plane
- `deploy/night-story-generator.service.example` - systemd unit that manages the compose stack
- `Caddyfile.example` - marketplace and tenant reverse proxy snippet for `apps.datasquiz.com`
- `PRD.md` - product requirements, architecture, membership/key handoff and cluster routing design
