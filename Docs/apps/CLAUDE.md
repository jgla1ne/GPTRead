# Datasquiz_Apps_AI — Codebase Guide

Updated: 2026-06-16
Validation gate: `npm test` + `npm run verify:prepush` when APPS manifests change (379 pass / 0 fail; runtime output is truth)

**APPS monorepo hook (once per clone on authority):** `git config core.hooksPath .githooks` in `/mnt/apps/APPSPlatformAutomation` — see `APPSPlatformAutomation/TESTING.md` and `docs/LOOPS.md` §3.

## Agent onboarding order

1. Read `PRD.md` — product spec, architecture, gate model
2. Read this file in full — implementation contract and live state
3. Read `TODO.md` — active backlog
4. Read `docs/LOOPS.md` — Apps-local pickup workflow
5. Read `Datasquiz_Web_AI/docs/LOOPS.md` — cross-repo status
6. Read `TESTING.md` — regression contract
7. Run `npm test` — must be green before any change; run `npm run verify:prepush` before push when APPS `datasquiz-app.json` or shared `app-frame` changes
8. Make one logical change per commit; update docs in the same commit

---

## Live deployment state (2026-06-07)

```
Host             apps.datasquiz.com  (IP: 32.236.129.8)
Caddy            apps.datasquiz.com HTTPS; *.apps.datasquiz.net HTTP fallback → 127.0.0.1:4177 (tenant TLS release blocker)
Repo             /home/jglaine/Datasquiz_Apps_AI  (root volume)
Service          datasquiz-app-marketplace.service (systemd, enabled)
Bridge           datasquiz-platform-bridge.service (active on 127.0.0.1:8787)
Heartbeat        datasquiz-app-heartbeat.timer (active)
Portal EBS       /dev/nvme1n1 → /mnt/portal  (98G)
Apps EBS         /dev/nvme2n1 → /mnt/apps    (98G)
App monorepo     /mnt/apps/APPSPlatformAutomation  (APPSPlatformAutomation)
Marketplace data /mnt/portal/app-marketplace/store.json (transitional); PostgreSQL schema startup is enabled by DATABASE_URL
AI mode          linked-server ready; AI pool pairing is a post-bootstrap operator step
Catalog          canonical apps loaded from APPSPlatformAutomation; activation is operator-controlled
```

---

## What this repo is

`Datasquiz_Apps_AI` is the apps marketplace and lightweight apps control plane.

Responsibilities:
- sell and provision app access via the shopfront
- auto-discover apps from `/mnt/apps/APPSPlatformAutomation/apps/`
- serve app static assets under `/apps/:slug/public/`
- route AI generation to linked Datasquiz AI infrastructure or standalone providers
- register with and heartbeat to `ai.datasquiz.com` control plane
- expose operator control plane at `/manage`

Not responsible for:
- AI model hosting — delegates to linked AI nodes
- Platform tenant management — handled by `Datasquiz_Web_AI`
- Full app-node bootstrap — delegated to `scripts/0-complete-cleanup.sh` from the control plane contract

---

## Core principles (non-negotiables)

1. **No persistent app repo under `/home/jglaine`** — apps live in `/mnt/apps/APPSPlatformAutomation`
2. **No browser-visible raw secrets** — `proxyllmKey`, API keys, and tokens are server-side only
3. **Catalog refresh is event-driven** — GitHub Actions fires on `apps/**` push to main
4. **`safeNode()` on all node API responses** — `proxyllmKey`, `nodeApiToken`, `platformApiToken` must never appear in any response
5. **Two-token model** — `dqna_` for heartbeat auth (Bearer), `dqpa_` for control-plane dispatch auth
6. **API-first** — operator state changes go through marketplace APIs, not direct file edits
7. **App code never calls AI providers** — all AI routing goes through `POST /api/stories` server-side
8. **Static assets served with `no-cache`** — `.js` and `.css` have `no-cache`; HTML routes have `no-store`; other assets `public, max-age=86400`. Never omit cache-control on mutable JS — stale browser JS crashes the entire app init.
9. **DOM `insertBefore` must use direct parent** — `element.insertBefore(node, ref)` requires `ref` to be a DIRECT child of `element`. Always use `ref.parentNode.insertBefore(node, ref)`. Failure silently crashes `bindManageEvents()` on every page load.
10. **App PRDs are app-owned** — root `PRD.md` owns the marketplace/platform contract only. Product-specific PRDs live beside app manifests in `/mnt/apps/APPSPlatformAutomation/apps/<slug>/PRD.md`.

---

## Storage layout

```
/mnt/portal/                          portal EBS (deploy-owned)
  app-marketplace/store.json          transitional marketplace state
  app-marketplace-postgres/           planned PostgreSQL data root
  <tenantid>/                         per-tenant portal data

/mnt/apps/                            apps EBS (repo-owned — never format)
  APPSPlatformAutomation/                  Datasquiz_Apps_AI monorepo
    apps/
      bedtime-story/                  first reference app
        datasquiz-app.json            app metadata
        public/                       static assets served at /apps/bedtime-story/
      <new-app-slug>/                 future apps — see ADD_NEW_APP.md
    .github/workflows/
      catalog-refresh.yml             fires on apps/** push → calls this server
    ADD_NEW_APP.md                    agent guide for adding marketplace apps
```

---

## AI routing model

Target routing contract (`AUDIT_a61f554.md` — canonical reference):
```
1. If DATASQUIZ_API_* scoped tenant API is explicitly configured → platformStory()
2. Otherwise: Web /api/apps/v1 gateway with app-node token (primary path)
3. Web gateway round-robins healthy AI nodes (stale heartbeat > 5min → excluded)
4. Each AI node handles local/external provider selection through LiteLLM
5. If gateway/pool fails and standalone providers are configured → try them in order
6. If no provider works: return 503 in production. local-mock is DEV ONLY.
```

| Priority | Condition | Route | On failure |
|----------|-----------|-------|------------|
| 1 | `DATASQUIZ_API_*` env set | `platformStory()` | falls through |
| 2 | `nodeApiToken` configured | Web `/api/apps/v1` gateway → active heartbeat pool | falls through |
| 3 | `proxyllmKey` set (legacy) | Direct LiteLLM at `node.proxyllmEndpoint` | falls through |
| 4 | standalone provider keys configured | External providers (Groq/Gemini/OpenRouter) | falls through |
| 5 | **linked-node mode, all paths exhausted** | **throw 503 `aiOffline=true`** | client shows offline state |
| 6 | local-mock mode (no AI configured) | `localStory()` — dev/test ONLY | n/a |

**Invariant: `localStory()` is never called in linked-node mode.** If the gateway fails and no standalone provider is configured, `generateStory()` throws HTTP 503 with `aiOffline: true`. This ensures clients receive a truthful signal rather than mock content (`AUDIT_a61f554.md` finding #2).

**Online/offline detection:**
- `/api/manage/ai-pool` response includes `nodeStatus: "online"|"offline"` and `heartbeatAgeMs` per node, matching the Web gateway's 5-minute stale threshold
- `/api/manage/ai-status` returns `{ aiAvailable, engine, activeNodeCount, standaloneProviderCount, queueLength }`
- `/api/stories` response includes `aiAvailable: false` when `story.source === "local-mock"`

**Per-app model routing hint (ARCH-APP-01):** `/api/stories` reads `app.preferredModelTag` from `store.appCatalog` (looked up by `body.appId`) and passes it as the `X-Preferred-Model` request header to the Web gateway. The gateway (Datasquiz_Web_AI) uses this header to prefer nodes with the matching model installed; it round-robins when no match or when the header is absent. The `preferredModelTag` is an optional field in `datasquiz-app.json` (e.g. `"ollama/gemma3:4b"`). Header is forwarded in both `gatewayStory()` and `callGatewayLLM()`.

**ARCH-APP-04 (P1 — not yet shipped):** `modelSizeClass` from app manifest is not yet forwarded as `X-Model-Tier` to the gateway. See `Datasquiz_Web_AI/TODO.md` ARCH-APP-04 section for implementation spec.

**APPS-VISION-01 (Shipped) — Gateway image generation:** `/api/apps/:id/run` (and the legacy `/api/<route>` aliases via `APP_API_ROUTE_MAP`) accept `{ "mode": "image" }` (or `"image-generation"` / `"type": "image"`) to generate a real image instead of a JSON/sceneHtml description. `generateAppCompletion()` routes this to `generateImage(prompt, store, preferredNode, options)`, which POSTs `{model, prompt, ...}` to `${gatewayBaseUrl}/api/apps/v1/images/generations` using the same `resolveGatewayNodeToken()` bearer token, `gatewayBaseUrl()`, and `gatewayRoutingHeaders()` (`X-Model-Tier`/`X-Preferred-Model`) as `callGatewayLLM()`. The response's `data[]` (OpenAI images-generations shape: `{url|b64_json, revised_prompt}`) is mapped to `response.images[]`. `sourceMetadata.gatewayRoute` is `/api/apps/v1/images/generations` and `source` is `datasquiz-gateway-image` for this path.

- **Audience-tier gating (`applyImageAudienceGuardrails`)**: based on `app.targetAudience`/`app.contentRating` (same fields used in `appRuntimeSystemPrompt()`). `kids`/`family`/`kids-safe` apps get an appended child-safe style constraint, are forced to `X-Model-Tier: low`, and have any `preferredModelTag` stripped. `teens` apps get an appended teen-safe style constraint and have `preferredModelTag` stripped only if it references an "adult" model. For `kids`/`teens` tiers, prompts matching an explicit/NSFW pattern (nudity, gore, weapons, drugs, etc.) are blocked outright with HTTP 403 before any gateway call.
- **Invariant 3.7 compliance**: on any gateway failure (network error, non-2xx, empty `data[]`, or no node token configured), `generateImage()` throws an `Error("Image generation unavailable: ...")` with `statusCode` set (502 for gateway/network failures, or the upstream status if 4xx/5xx). `generateAppCompletion()` does not catch this for the image path — there is no `localStory()`-style placeholder image. `handleAppRuntimeRequest` surfaces it as `{ error: "Image generation unavailable: ..." }` with the matching HTTP status.
- This is wired generically at the routing layer — any app can opt in by sending `mode: "image"` to its run endpoint; no per-app manifest field is required.


**Wire Option 2 (direct ProxyLLM, no dqk_ key needed):**
```bash
curl -X POST http://127.0.0.1:4177/api/manage/nodes/<nodeId>/set-proxyllm-key \
  -H "Content-Type: application/json" -H "Cookie: nsg_admin=<session>" \
  -d '{"proxyllmKey": "<LITELLM_MASTER_KEY from ai2>", "model": "ollama/gemma3:4b"}'
```

---

## Event-driven catalog refresh

```
Merge to Datasquiz_Apps_AI main (apps/** path change)
  → GitHub Actions catalog-refresh.yml fires
  → POST https://apps.datasquiz.com/api/manage/catalog/refresh
       X-Catalog-Secret: <CATALOG_REFRESH_SECRET>
  → server: git pull --ff-only /mnt/apps/APPSPlatformAutomation
  → rescan apps/*/datasquiz-app.json
  → new app visible in /manage → Apps within ~60s
  → operator toggles active → live in shopfront
```

Required in APPSPlatformAutomation GitHub settings:
- **Secret**: `CATALOG_REFRESH_SECRET` = value from this server's `.env`
- **Variable**: `APPS_SERVER_URL` = `https://apps.datasquiz.com`

---

## Security invariants

- `safeNode(node)` strips `proxyllmKey`, `nodeApiToken`, `platformApiToken` from all API responses
- Returns `proxyllmKeyConfigured: Boolean` flag instead of raw key
- `POST /api/manage/catalog/refresh` excluded from global `/api/manage/` admin gate — accepts admin session OR `X-Catalog-Secret` header
- `POST /api/manage/nodes/:id/set-proxyllm-key` requires admin session

---

## Key API surface

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/health` | None | Service health + aiMode |
| GET | `/api/health/ready` | None | Deployment/readiness contract for Script 0 and operator smoke checks |
| GET | `/api/catalog` | None | Active apps (public); response includes top-level `updatedAt` (latest app catalog timestamp) for shopfront freshness chip |
| GET | `/api/config` | None | Platform config + engine |
| POST | `/api/preview/:appSlug` | None (IP rate-limited: 3/min) | Short AI preview for catalog app; no purchase or login required |
| POST | `/api/billing/checkout` | None | Pending cart checkout for active apps |
| POST | `/api/billing/pay` | Checkout | Dummy payment adapter; queues account-setup email and app entitlements |
| POST | `/api/account/setup` | One-time token | Create tenant password |
| POST | `/api/tenant/login` | Credentials | Paid tenant session |
| GET | `/api/tenant-portal` | Paid tenant session on tenant host | Purchased-app portal payload |
| POST | `/api/stories` | Session | AI-routed story generation |
| POST | `/api/manage/login` | Credentials | Admin session |
| GET | `/api/manage/summary` | Admin | Full dashboard payload |
| POST | `/api/manage/catalog/refresh` | Admin or webhook secret | git pull + rescan |
| POST | `/api/manage/nodes/invite` | Admin | Generate bootstrap command |
| POST | `/api/manage/nodes/:id/set-proxyllm-key` | Admin | Store ProxyLLM key |
| POST | `/api/manage/tenants/:tenantId/quota-grant` | Admin | Set per-app generation quota for a tenant (resets used to 0) |
| POST | `/api/node/register` | Invite token | Headless node registration |
| POST | `/api/node/heartbeat` | Bearer `dqna_` | Node heartbeat + metrics |
| POST | `/api/preview/:appSlug` | None | Pre-purchase AI preview; 3 req/min/IP; 8s timeout; falls back to app.sellingPoints[0] |
| GET | `/api/manage/generation-queue` | Admin | Generation queue status with pending/running/failed counts |
| POST | `/api/manage/generation-queue/:jobId/retry` | Admin | Reset a failed/stuck generation job to pending |
| POST | `/api/manage/tenants/:tenantId/quota-grant` | Admin | Set per-app quota limit; resets used count to 0 |
| GET | `/api/manage/generation-queue` | Admin | App generation queue with pending/running/failed/done counts (ARCH-APP-06) |
| POST | `/api/manage/generation-queue/:jobId/retry` | Admin | Reset a failed/stuck queued generation job back to pending (ARCH-APP-06) |
| POST | `/api/manage/apps/:slug/regenerate-screenshots` | Admin | Enqueue AI screenshot carousel regeneration for one app (APPS-SCREENSHOT-COMPOSER-01) |
| POST | `/api/manage/actions/redeploy-marketplace` | Admin + `confirmText` | API-first self-redeploy — dispatches the bridge's `redeploy_marketplace` job (git pull + build + restart + gitSha verify), no SSH (DEPLOY-API-01) |

---

## Manage operator UX (`/manage`)

- **Panel deep links:** `/manage?panel=<id>` opens a specific tab on load (`overview`, `apps`, `tenants`, `infrastructure`, `billing`, `monitoring`, `issues`, `settings`). Falls back to `localStorage` tab preference, then `overview`.
- **5s heartbeat polling:** authenticated manage view polls `/api/manage/summary` (and linked-servers on infrastructure tab) every **5 seconds** on overview/infrastructure/issues/monitoring panels. `#manageFreshnessFooter` shows seconds since last fetch.
- **Toast feedback:** mutating actions (catalog refresh/pull, AI-pool connect, config save) call `showToast()` — catalog refresh success toast: `"Catalog refresh requested"`.

---

## Automated testing contract

```bash
npm test   # currently 224 tests, 0 fail
bash -n scripts/bootstrap-app-marketplace.sh
bash -n scripts/bootstrap-night-story.sh
bash -n scripts/linked-node-heartbeat.sh
bash -n scripts/test-purchase-flow-live.sh
```

All new behavior requires a passing test in `test/server.test.js` AND a gate entry in `TESTING.md`.

---

## 4-key automation (canonical)

| Key | Script | Use |
|-----|--------|-----|
| 0 | `scripts/0-complete-cleanup.sh` | Bootstrap / wipe |
| 1 | `scripts/1-setup-system.sh` | Validate `/mnt/apps` + intake paths |
| 2 | `scripts/2-deploy-services.sh` | Deploy marketplace (wraps `redeploy-marketplace.sh`) |
| 3 | `scripts/3-configure-services.sh` | Caddy / TLS / bridge / health |
| 4 | `scripts/4-run-tests.sh` | Test gates |

See `docs/FOUR_KEY_ARCHITECTURE.md`. Prefer numbered keys over ad-hoc helpers.

## Deployment

```bash
cd /home/jglaine/Datasquiz_Apps_AI && git pull --ff-only
npm test
bash scripts/redeploy-marketplace.sh
curl http://127.0.0.1:4177/health
curl http://127.0.0.1:4177/api/health/ready
```

**Deploy verification (DEPLOY-VERIFY-01):** `/api/health/ready` includes `gitSha` — the
commit baked into the running image via Docker `ARG GIT_SHA` (set by
`redeploy-marketplace.sh` from `git rev-parse HEAD` at build time). After redeploy, confirm
`gitSha` matches local `HEAD`; `redeploy-marketplace.sh` does this automatically and prints
a `WARNING` if they diverge. This script already runs `git pull` + `docker compose build`
**on the host** (correct build context) — Apps does NOT have the
self-referential-stale-build-context bug found in `Datasquiz_Web_AI`'s
`/api/admin/control-plane/redeploy` endpoint (see `Datasquiz_Web_AI/docs/LOOPS.md`
2026-06-15 incident); Apps has no analogous in-container self-rebuild endpoint.

---

## Adding a new app

See `Datasquiz_Apps_AI/ADD_NEW_APP.md` for the complete agent guide.

Short version:
1. Create `apps/<slug>/datasquiz-app.json` in `Datasquiz_Apps_AI`
2. Create `apps/<slug>/public/index.html`
3. Merge PR to `main` — catalog refreshes automatically within ~60s
4. Operator activates in `/manage → Apps`
