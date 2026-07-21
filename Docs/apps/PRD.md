# Datasquiz Apps Platform — PRD

> **Cross-repo product/architecture authority:** `Datasquiz_Web_AI/PRD.md` +
> `docs/WORLD_CLASS_PRODUCT_PLAN_2026-07-09.md` + `docs/GATED_TESTS_MAP.md`.
> This file is the **Apps surface** product/architecture detail. When it conflicts with Web
> PRD / WORLD_CLASS / live SHAs, Web wins. Setup links use apex
> `apps.datasquiz.com/create-account?token=…&tenant=…` until TLS-WILDCARD-01 (E1-S1).

*Apps-local product/architecture reference for `Datasquiz_Apps_AI`. Absorbs `PRODUCT_GOLDENSTAR.md`, `ARCHITECTURE.md`, `PRODUCT_BLUEPRINT.md`, and the prior product-specific `PRD.md`.*

Canonical doc set for this repo: `README.md`, `CLAUDE.md`, `PRD.md` (this file), `TODO.md`, `TESTING.md`, `DEPLOYMENT.md`, `docs/UC_COMPOSER_INTEGRATION.md` (shipped — all phases complete). Cross-repo agent pickup, loop workflow, and live cross-repo status: `Datasquiz_Web_AI/docs/LOOPS.md`.

---

# PART A — Platform Product Spec

## A1. What this product is

Datasquiz Apps is the **consumer and vertical-app marketplace layer** that sits on top of the stable Datasquiz control plane and AI deployment framework.

It is not a replacement for `Datasquiz_Web_AI`, and it is not a fork of `AIPlatformAutomation`.

It is a modular product surface that:
- sells app subscriptions at `apps.datasquiz.com`
- provisions tenant app access at `tenantid.apps.datasquiz.net`
- loads app codebases from a dedicated app-library EBS mount
- routes AI work through linked Datasquiz AI infrastructure or approved standalone providers
- gives operators a lightweight control plane for app catalog, linked servers, billing sync, and app-runtime readiness

**Core claim:** the AI platform remains stable and reusable, while the apps layer becomes a modular marketplace that can sell many vertical apps without turning every app into its own infrastructure stack.

## A2. Platform positioning

### A2.1 Stable foundation

These systems are considered stable and must be preserved:
- `Datasquiz_Web_AI`
- `AIPlatformAutomation`
- the existing successful deployment framework and modular server model

The apps platform must therefore behave as a **new modular layer**, not a rewrite of the underlying platform.

### A2.2 Platform model (four surfaces, three repos)

```
web.datasquiz.com          apps.datasquiz.com          {tenant}.apps.datasquiz.net    learn.datasquiz.com
(AI Control Plane)         (App Marketplace)            (App Tenant Portal)           (Datasquiz Learn — SAME ENGINE)
──────────────────         ─────────────────            ──────────────────────────    ──────────────────────────────
• Manage AI infra          • Sell app subscriptions      • mum.apps.datasquiz.net      • host-aware learn mode
• Register AI tenants      • Serve app shopfront         • acme.apps.datasquiz.net     • (NSG_LEARN_MODE=1 or
• Deploy AI stacks         • Manage app catalog          • (any paying customer)          learn.* host)
• Link AI pool nodes       • Route AI generation                                       • kids shell, curriculum
• Billing / quotas         • Provision tenant portals                                    progression, parent report
```

`learn.datasquiz.com` is NOT a fourth codebase — it is this exact repo (`Datasquiz_Apps_AI`)
running host-aware in learn mode (`isLearnMode()` in `server.js`, LEARN-MODE-01/02). The
deployment shell around it (`Datasquiz_LearnPlatform`) contains zero application code; every
Learn behavior change is an engine change in this repo, gated by this repo's `npm test`. See
`TESTING.md` for the full LEARN-MODE/JOIN/SHELL/PROG/REPORT test suite and Web `TODO.md`'s
LEARN-* epic for live delivery state.

`Datasquiz_Web_AI` is the sovereign AI control plane for tenant AI infrastructure. `Datasquiz_Apps_AI` is the marketplace and app-access layer for packaged vertical products. It must:
- reuse the Datasquiz deployment philosophy
- respect the same storage, bootstrap, and audit discipline
- stay lightweight enough for a small web instance
- keep heavy inference and tenant AI infrastructure delegated to linked AI nodes where possible

## A3. Product surfaces

Datasquiz Apps has four first-class surfaces. They are not separate products — one product
with four intentionally different entry states, one of which (Learn) is host-aware rather
than path-aware.

### A3.1 Shopfront
- Host: `apps.datasquiz.com`
- Purpose: sell memberships and app subscriptions
- Audience: buyers, parents, operators validating public catalog UX

### A3.2 Tenant app portal
- Host pattern: `tenantid.apps.datasquiz.net`
- Purpose: launch entitled apps, manage tenant-facing app experience, store tenant app state under the mounted portal root
- Audience: paying customers

### A3.3 Apps control plane
- Path: `https://apps.datasquiz.com/manage`
- Purpose: manage app catalog, app deployments, linked servers, standalone-provider fallback, billing sync, and provisioning readiness
- Audience: operator/admin

### A3.4 Datasquiz Learn
- Host: `learn.datasquiz.com` (host-aware — same engine as A3.1, no path prefix)
- Purpose: a dedicated, immersive, Kids-Play-style learning destination — join journey,
  curriculum-driven Today view, evidence-only progression, kids shell, exact parent reports,
  Instant Quiz generation
- Audience: children (foundation-band, near-zero-reading) and their guardians
- `/manage` and `/checkout` are fenced off this host (302 to `apps.datasquiz.com`) — Learn
  never exposes operator or adult-commerce chrome

## A4. Server types and responsibilities

### A4.1 Apps marketplace server

This is the server running `Datasquiz_Apps_AI`. Responsibilities:
- serve shopfront, `/manage`, tenant portal shell
- serve static app packages from the mounted app library
- persist marketplace state and app metadata
- register itself with the control plane when bootstrap registration is enabled

This server is lightweight and should not become a heavy AI node.

### A4.2 Linked AI node

External Datasquiz AI infrastructure used by marketplace apps. Provides ProxyLLM/LiteLLM access, runtime AI capacity, health/heartbeat data, and supports multi-tenant app workloads indirectly.

### A4.3 App codebase repository mount

Not a server but a first-class operational asset:
- hosts git-versioned app repos under `/mnt/apps`
- allows app discovery, activation, versioning, and deploy-test
- survives reboots and host replacement without breaking tenant URLs

## A5. Storage and bootstrap contract

This contract is non-negotiable.

### A5.1 Repo/code layout

- Marketplace codebase lives at `/home/jglaine/Datasquiz_Apps_AI`
- Marketplace runtime state lives under `/mnt/portal/app-marketplace`
- Tenant portal/app data lives under `/mnt/portal/<tenantid>`
- Canonical app packages live under `/mnt/apps/APPSPlatformAutomation/apps/<slug>`

**The marketplace repo itself may live on the root volume. App repositories and persistent tenant portal data must not.**

### A5.2 Two-storage bootstrap requirement

1. `portal` EBS — target mount `/mnt/portal` — contains marketplace data and tenant portal data; may be initialized during first bootstrap
2. `apps` EBS — target mount `/mnt/apps` — contains app git repositories such as Bedtime Story; must support first-time initialization when empty and safe remount/reuse without wiping existing repos

### A5.3 Generated bootstrap command

The generated bootstrap command is part of the product contract. It must allow the operator to bootstrap a new apps server with: control plane URL, bootstrap token, portal root, apps root, portal device, apps device, and optional app repo bootstrap inputs.

The bootstrap flow must make it possible to: mount portal storage, mount or initialize app-library storage, register the server, install heartbeat, bring the marketplace online, and clone the first app repo onto the dedicated apps EBS.

Manual ad hoc installs to `/home/jglaine` are not an acceptable substitute for the intended bootstrap flow.

### A5.4 Storage layout (live)

```
apps server (32.236.129.8 → apps.datasquiz.com)
├── /home/jglaine/Datasquiz_Apps_AI    ← marketplace repo (root volume)
├── /mnt/portal/                        ← portal EBS (/dev/nvme1n1, 98G)
│   ├── app-marketplace/store.json      ← transitional marketplace state during PostgreSQL cutover
│   ├── app-marketplace-postgres/       ← planned durable PostgreSQL data root (ARCH-APPS-STATE-01)
│   ├── mum/                            ← tenant "mum" portal data
│   └── acme/                           ← tenant "acme" portal data
└── /mnt/apps/                          ← apps EBS (/dev/nvme2n1, 98G)
    └── APPSPlatformAutomation/              ← APPSPlatformAutomation monorepo
        └── apps/
            └── bedtime-story/
```

## A6. App library contract

Apps are modular codebases, not baked into the marketplace repo.

### A6.1 Required characteristics

- each app is a modular package in the canonical `APPSPlatformAutomation` monorepo
- each app lives under `/mnt/apps/APPSPlatformAutomation/apps/<slug>`
- each app includes `datasquiz-app.json`
- each app can be discovered by the marketplace
- each app can be enabled or disabled without changing tenant URLs

### A6.2 Bedtime Story as the first reference app

Reference production location: `/mnt/apps/APPSPlatformAutomation/apps/bedtime-story`.

Bedtime Story is the first app in the marketplace, not the marketplace itself. The marketplace must be able to discover it, activate it in the catalog, provision it to a tenant, serve it under `/apps/bedtime-story/`, and launch it from the tenant portal.

### A6.3 Catalog refresh (event-driven)

When any app folder merges to `APPSPlatformAutomation` main:
1. GitHub Actions fires on `apps/**` path change
2. Apps server receives `POST /api/manage/catalog/refresh` with `X-Catalog-Secret`
3. Server: `git pull --ff-only` on `/mnt/apps/APPSPlatformAutomation`
4. Rescan `apps/*/datasquiz-app.json` → new app visible in `/manage → Marketplace`
5. Operator activates → appears in shopfront cart within ~60s of merge

```
/mnt/apps/APPSPlatformAutomation/        ← APPSPlatformAutomation GitHub monorepo
  apps/
    bedtime-story/
      datasquiz-app.json             ← marketplace metadata (name, price, hero, etc.)
      public/                        ← static assets at /apps/bedtime-story/
    <next-app>/
      datasquiz-app.json
  ADD_NEW_APP.md                     ← agent guide for adding new apps
  .github/workflows/catalog-refresh.yml
```

## A7. AI routing model

The apps layer must hide infrastructure complexity from the buyer. The browser must never need raw provider or platform secrets.

### A7.1 Apps server engine modes

Per apps server, the operator must be able to choose:

1. `auto` — prefer linked AI node(s); fall back to standalone providers if configured
2. `linked-only` — apps unavailable unless a linked node is healthy
3. `standalone` — use configured external providers without linked AI infrastructure

This is required for development, disaster fallback, and staged rollout before the AI stack is online.

### A7.2 Mode 1: Linked AI Pool (primary)

The apps server connects to the Datasquiz AI infrastructure pool (ai2, ai3, ...) via ProxyLLM:

```
apps.datasquiz.com/manage → AI NODE ☑ → select pool entry point
  → Generation: POST /api/stories
  → linkedNodeStory() → node.proxyllmEndpoint → LiteLLM on ai2/ai3
  → Response returned to browser (no raw AI key ever exposed)
```

The pool is the set of active AI nodes registered in `ai.datasquiz.com`. The operator selects the pool entry point once via `/manage → AI Pool → Connect`. The `proxyllmKey` (LITELLM_MASTER_KEY) is stored server-side only.

### A7.3 Mode 2: Standalone External Providers (fallback)

When **no linked AI pool node is reachable**, the apps server falls back to external LLM providers configured by the operator:

```
apps.datasquiz.com/manage → Standalone □ → Gemini □ / Groq □ / OpenAI / Anthropic
  → standaloneStory() → external provider API
  → ONLY for external LLMs — local Ollama models NOT available in this mode
```

Purpose: allows apps to serve AI content before the Datasquiz AI pool is fully operational; operator configures Gemini or Groq as a temporary provider during deployment; once the AI pool is healthy, traffic automatically routes back via Mode 1.

### A7.4 AI routing decision logic

```
selectEngine(store):
  1. Linked AI pool node active + proxyllmKey set → "linked-node"
  2. No pool node reachable AND standalone.enabled → "standalone" (external LLM)
  3. Neither → local mock (development/testing only)
```

### A7.5 Full request flow

```
Buyer adds app(s) at apps.datasquiz.com → payment accepted
  → setup email queued → apps.datasquiz.com/create-account?token=...&tenant=mum (apex; E1-S1)
  → password created → mum.apps.datasquiz.net/login → authenticated portal
  ↓
Buyer opens mum.apps.datasquiz.net/portal → purchased app
  ↓
Browser → apps.datasquiz.com backend /api/stories
  ↓
selectEngine():
  ├── AI Pool healthy? → linkedNodeStory() → ProxyLLM → LiteLLM on ai2 → response
  └── AI Pool down?   → standaloneStory() → Gemini/Groq API → response
  ↓
Story returned to browser
(raw AI provider key never leaves the server)
```

## A8. Tenant provisioning model

The marketplace provisions app access, not a full AI stack per customer.

### A8.1 Apps marketplace tenant flow (buyer)

1. Buyer adds one or more active apps to cart and pays.
2. Marketplace creates purchased-app entitlements and queues a one-time account-setup email.
3. Buyer creates a password and logs in at `tenantid.apps.datasquiz.net/login`.
4. Tenant portal directory is created under `/mnt/portal/<tenantid>`.
5. Authenticated tenant portal at `tenantid.apps.datasquiz.net/portal` shows purchased apps ready to launch.

Example:
```
Customer "mum" purchases Bedtime Story subscription
→ Tenant: mum | Portal: mum.apps.datasquiz.net
→ My Apps: [Bedtime Story]
→ Billing: $10/month

Customer "acme" purchases multiple apps
→ Tenant: acme | Portal: acme.apps.datasquiz.net
→ My Apps: [Bedtime Story, App2, ...]
→ Billing: stacked subscriptions
```

### A8.2 Multi-tenant app delivery

The marketplace must support: many tenants entitled to the same app, shared marketplace infrastructure, isolated tenant portal/app state under the portal EBS, and app code served from the shared app library EBS.

### A8.3 Datasquiz AI Platform tenants (completely separate)

These are registered via `ai.datasquiz.com` shopfront, NOT the apps marketplace:

```
AI tenant "acme" on ai.datasquiz.com:
→ acme.ai1.datasquiz.net — their AI portal (OpenWebUI, LiteLLM, Qdrant, etc.)
→ Managed by ai1 super-tenant infrastructure
→ DIFFERENT from acme.apps.datasquiz.net (apps marketplace portal)
```

`acme.ai1.datasquiz.net` ≠ `acme.apps.datasquiz.net`:
- AI platform tenant: manages their own AI stack, configures models, etc.
- Apps marketplace tenant: buys app subscriptions, uses AI through the apps layer
- A customer can be both — the two systems are independent

### A8.4 Datasquiz AI integration

Where linked Datasquiz AI infra is used: app requests go through a server-side adapter, app/API credentials stay server-side, and routing remains infrastructure-agnostic from the buyer's perspective.

### A8.5 Payment truth boundary

A valid provider signature proves who sent an event; it does not prove that a customer
paid. `checkout.session.completed` activates access only when all of these are true:

- `payment_status` is explicitly `paid`;
- `amount_total` is a positive safe integer in cents;
- `amount_total` exactly equals the server-owned checkout amount;
- `metadata.checkoutId` resolves to a pending server-owned checkout; and
- the provider event ID has not already been processed.

Missing, zero, fractional, unsafe, mismatched, or unpaid values fail before activation,
billing-event persistence, email delivery, or entitlement mutation. Unknown Stripe event
types remain acknowledged and ignored.

## A9. Operator experience requirements

The `/manage` surface must show operational truth, not just forms.

### A9.1 Fleet visibility

Operators need visibility into: marketplace server identity, linked node inventory, bootstrap command/invite inventory, auth and heartbeat status, portal/apps root assignments, last registration state.

### A9.2 Bootstrap visibility

Generated bootstrap commands must not be buried in an opaque panel. The operator should be able to see: pending bootstrap invites, linked hosts, which storage choices were used, whether re-registration or re-auth is required.

### A9.3 App library visibility

Operators need to manage: discovered repos, active/inactive apps, codebase path, tests command, app deployment checks.

## A10. Standalone enterprise path

The full Datasquiz platform can be self-hosted on a customer's own infrastructure (Gate 5: self-hosted licensing). In this scenario:

```
northwind.net (customer self-hosted Datasquiz platform)
├── NOT linked to apps.datasquiz.com pool
├── Customer provisions tenants independently (acme.northwind.net)
├── Customer manages their own app catalog and shopfront
├── Custom UI/frontend — NOT the standard Datasquiz shopfront
└── Datasquiz API still tracks usage for billing and quota:
    → api.datasquiz.com/v1/licensing/heartbeat (license validation)
    → api.datasquiz.com/v1/billing (usage/quota enforcement)
```

The standalone enterprise customer runs their own AI pool (not shared with the Datasquiz pool), serves AI-powered apps through their own apps layer, can use any external LLM provider or their own AI infrastructure, and Datasquiz maintains oversight via licensing heartbeat only.

## A11. Verified current state (2026-06-01)

Current repo already includes: marketplace HTTP server, `/manage` admin auth, app catalog persistence, linked-node invite + register + heartbeat basics, standalone provider config, app discovery from `/mnt/apps`, Bedtime Story catalog seed, bootstrap script for marketplace and linked-node modes, and automated tests covering bootstrap command generation, registration, heartbeat, app catalog, billing, and generation flow.

Current gaps:
- live Stripe credentials/webhook delivery and a signed production checkout proof remain operator gates; the dummy adapter remains available only while live payments are disabled
- queued account-setup messages still need the production email delivery adapter
- one operator-controlled purchase plus real linked-node model response remains a release-evidence gate

## A12. Release gates

### Gate A — Documentation contract
- `PRD.md` (this file) exists and is current
- `CLAUDE.md` defines repo non-negotiables
- `TODO.md` is the single active backlog
- `TESTING.md` reflects the real regression contract

### Gate B — Bootstrap correctness
- generated bootstrap command includes storage parameters
- bootstrap can bring up marketplace server on a fresh host
- portal EBS mounts successfully
- apps EBS mounts successfully
- `APPSPlatformAutomation` monorepo can be cloned to `/mnt/apps/APPSPlatformAutomation`

### Gate C — Marketplace readiness
- `/health` passes
- `/manage` login works
- app discovery sees Bedtime Story from mounted EBS
- Bedtime Story can be activated in catalog

### Gate D — Tenant readiness
- a tenant can be activated
- tenant portal path is created under `/mnt/portal/<tenantid>`
- Bedtime Story launches under `tenantid.apps.datasquiz.net`

## A13. Non-goals

Not in scope for this repo:
- rebuilding or destabilizing the already-stable `Datasquiz_Web_AI` control plane
- replacing `AIPlatformAutomation`
- moving app repos back onto the root volume
- exposing raw API keys in browser runtime
- turning the marketplace server into a heavy AI compute host by default

## A14. What this repo is NOT

- Not an AI model host — delegates inference to the AI pool or external providers
- Not the AI control plane — that is `web.datasquiz.com` (`Datasquiz_Web_AI`)
- Not the standalone enterprise platform — that is self-hosted `Datasquiz_Web_AI` on a customer domain
- Not a heavy orchestration stack — the Node marketplace runs in Docker Compose behind Caddy; host systemd owns bridge and heartbeat services
- Tenant wildcard HTTPS is not yet production-ready: current Caddy serves `http://*.apps.datasquiz.net`; add DNS-challenge wildcard automation or guarded on-demand tenant TLS before onboarding

---

# PART B — App-Owned Product Specs

Root `PRD.md` owns the Apps marketplace and control-plane contract only. Individual
apps own their product-specific PRDs in the app library repo, next to their manifests
and browser code.

## B1. Reference app ownership

Bedtime Story Generator is the first reference app and remains the canonical proof that
Datasquiz Apps can sell, entitle, launch, and AI-route a customer-facing app. Its
product contract now lives with the app package:

```text
/mnt/apps/APPSPlatformAutomation/apps/bedtime-story/PRD.md
```

The Apps marketplace may reference Bedtime Story in architecture examples, test data,
and current catalog defaults, but it must not treat Bedtime Story as the marketplace
product itself. Future app-specific PRDs follow the same pattern:

```text
/mnt/apps/APPSPlatformAutomation/apps/<slug>/PRD.md
```

## B2. Marketplace/app boundary

`Datasquiz_Apps_AI` owns:
- shopfront, checkout, tenant account setup, tenant portal shell, and `/manage`
- app discovery from `/mnt/apps/APPSPlatformAutomation/apps/<slug>`
- catalog activation, billing records, entitlements, AI routing, and readiness
- shared route/shell behavior and public/customer/operator separation

Each app package owns:
- audience, UX, and product promise
- app-specific controls, preview promise, safety constraints, and success metrics
- `datasquiz-app.json`, static app assets, app tests, README, and optional PRD

## B3. ClaudeAudit closure

This section closes the `ClaudeAudit.md` P2 finding: root Apps `PRD.md` is the
platform product/architecture reference; Bedtime Story product detail is app-owned in
APPSPlatformAutomation; `docs/LOOPS.md` records the local Apps pickup workflow while
delegating cross-repo live status to `Datasquiz_Web_AI/docs/LOOPS.md`.
