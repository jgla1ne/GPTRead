> **Canonical docs (Web owns cross-repo truth):** `README.md` (quick-start) · `CLAUDE.md` (Web codebase/invariants guide) · `PRD.md` (this file — product/architecture reference for all 5 repos) · `docs/WORLD_CLASS_PRODUCT_PLAN_2026-07-09.md` (active product/UX blueprint + experience acceptance) · `docs/GATED_TESTS_MAP.md` (local pre-push + GHA map; **zero-error / zero-regression**) · `TODO.md` (live work queue) · `TESTING.md` (test doctrine) · `DEPLOYMENT_GUIDE.md` (deploy runbook) · `docs/LOOPS.md` (agent pickup + loop workflow) · `docs/AI_NODE_TOPOLOGY.md` (EC2 roles, `ai-node` → web gateway) · `docs/deprecations.yaml` (retirement registry) · `docs/PLATFORM_PRODUCT_REMEDIATION_MASTER_PLAN_2026-06-27.md` (governing reconstitution contract).
> **Sibling READMEs** point here + `GATED_TESTS_MAP.md` + `WORLD_CLASS`; repo-local PRDs are surface detail only and must not contradict this file.
> **Live architecture truth (2026-07-10):** AI entry = Web Apps Gateway (`ai.datasquiz.com/api/apps/v1/*`; `ai-node.datasquiz.com` CNAME→web **not cut over**). Nodes: **ai3** `t3.large` non-GPU (live) · **ai2** `g4dn.xlarge` STOPPED · **ai** `g5.xlarge` DEPLOY-01 held. Authority: web / apps / ai3. See `docs/AI_NODE_TOPOLOGY.md`.
> **Verification rule:** `npm run verify:prepush` + authoritative GHA per `docs/GATED_TESTS_MAP.md`. Do not treat static test counts or SHA stamps in prose as runtime truth — re-read authority `git rev-parse` + command output.

# Datasquiz AI Platform — Product & Architecture Reference (PRD)

This document is the single product-and-architecture reference across all 5 repos
(`Datasquiz_Web_AI`, `Datasquiz_Apps_AI`, `AIPlatformAutomation`, `APPSPlatformAutomation`,
`Datasquiz_LearnPlatform`).
It absorbs the former `PRODUCT_GOLDENSTAR.md` (strategic roadmap), `PRODUCT_MARKETING.md`
(positioning), and `docs/PLATFORM_REFERENCE.md` (cross-repo flows/invariants) — those files
have been retired in favor of this single doc. `docs/LOOPS.md` carries the agent-pickup /
loop-workflow / live-status content that used to live in `docs/AGENT_PICKUP_FRAMEWORK.md`,
`docs/LOOP_HELPERS.md`, and `docs/CROSS_REPO_STATUS.md`.

---

# Three-Product Model and Authority Contract
> Source of authority: `docs/PLATFORM_PRODUCT_REMEDIATION_MASTER_PLAN_2026-06-27.md`
> Absorbed: `docs/B2B_B2C_SURFACE_MATRIX.md` (retired 2026-06-28), `docs/AUDIENCE_UX_FRAMEWORK.md` (retired 2026-06-28), `docs/PORTAL_HOUSEHOLD_SCOPE.md` (retired 2026-06-28), `docs/APPS_B2C_PLAY_STORE_BRIEF.md` (retired 2026-06-29), `docs/PORTAL_DASHBOARD_DIGEST_SCOPE.md` (retired 2026-06-29), `docs/MEDIA_VIDEO_PLATFORM.md` → `docs/adr/media-video-adapter.md` (retired 2026-06-29), `docs/ARCH_API_PORTAL_SCOPE.md` (retired 2026-06-29), `docs/B2B_TEAM_SCOPE.md` (retired 2026-06-29), `docs/MARKETPLACE_FRAMEWORK_CONVERGENCE.md` (retired 2026-06-29)

## Three products

| Product | Customer promise | Primary surface |
|---|---|---|
| Datasquiz AI | Operate private, governed AI capabilities without becoming an infrastructure team | ai.datasquiz.com |
| Datasquiz Apps | Discover, buy, and use trustworthy AI utilities through a familiar marketplace | apps.datasquiz.com |
| Datasquiz Learn | Learn AI through coherent curriculum; Guided includes real-human classroom interaction on every guided day | learn.datasquiz.com |

The customer does not buy nodes, bridges, EBS mounts, generated cards, test counts, or a catalog of scaffolds. The customer buys a dependable outcome.

### Experience contracts per product (canonical; corrected against external review 2026-07-04)

> Reasoning and rejected alternatives for the Learn contract live in `TODO.md`'s "PRODUCT
> NORTH STAR" section (2026-07-04) — this is the settled statement, not the working notes.

**Datasquiz Learn — Companion contract, kids bands only (seedling/explorer/skeptic on
learn.datasquiz.com; never the parent portal, never B2B, never the adult Apps marketplace):**
a single persistent voice+face+gesture Companion is the primary interface, not decoration —
one shared component reused by every kids/family app, not a bespoke mascot per app. It greets,
instructs, and reacts to correct/incorrect; AI output is always converted to UI (story pages,
quiz buttons, spoken explanation), never shown raw. A technical failure is never shown to the
child as a raw error — it is a Companion-mediated retry moment — but this never extends to
inventing success: XP/streak/evidence events remain 100% truthful, and every parent-facing
surface (report, digest, insight card) always shows the real state. Ambient motion exists so
the screen never feels abandoned, but is stilled, not removed, under `prefers-reduced-motion`.
Local UI feedback is near-instant; AI-generated content follows the existing honest
queue/fallback contract (ARCH-APP-06) — capacity-gated, never a fake "instant" claim.

**Datasquiz AI (B2B) — trust-first control plane:** an operator or tenant owner never has to
guess platform state. Every dashboard fact is sourced, fresh, and tied to exactly one action.
The measure of "best-in-class B2B" here is not new UI, it's closing what `A6. Gate model`
below still marks partial: tenant isolation (G2), secrets (G4), quota enforcement (G7),
RBAC/audit depth (G8), real commerce (G9), and Agent Mesh (G13).

**Datasquiz Apps (B2C) — one flywheel, not 21 islands:** every app in the catalog earns the
same bar the flagships now meet — shared design tokens, one skill taxonomy, one recommendation
engine that can see every app's data. A milestone, a theme, or a recommendation that only works
for three apps is not the cross-app flywheel the platform's B2B-APPX-01 pitch depends on.

## Surface authority and forbidden vocabulary

| Surface | Audience | Language | FORBIDDEN in primary experience |
|---|---|---|---|
| ai.datasquiz.com marketing | B2B buyer | outcomes, operating model, trust, price | raw ports, service catalog dump |
| ai.datasquiz.com/dashboard | tenant owner, developer, team | health, work, usage, capability | raw fleet topology, deployment grid |
| ai.datasquiz.com/manage | fleet operator | risk, tenant, node, job, capacity, audit | consumer cart metaphors |
| apps.datasquiz.com | adult/parent buyer | app, outcome, preview, fit, safety, price | bridge, node, token, GEN QUEUE internals |
| apps.datasquiz.com/manage | marketplace operator | catalog, customer, revenue, incident, capability | node enumeration, volume, bootstrap token |
| learn.datasquiz.com | child/teen learner | Today, Classroom, App Lab, Projects, Progress | store admin, billing, infrastructure |
| learn parent portal | guardian | curriculum, schedule, evidence, safety, subscription | model/router details |

## One write authority per fact

| Fact | Write authority | Read projections |
|---|---|---|
| B2B organization, tenant, entitlement, billing, deployment lifecycle | Web PostgreSQL | tenant and operator APIs |
| AI node eligibility, routing policy, route event | Web PostgreSQL/gateway | Apps capability projection |
| Node runtime/service health | AI bridge probes with timestamps | Web sourced metrics |
| Public catalog, cart, checkout, household, child profile | Apps PostgreSQL | shop, family, Learn |
| Curriculum, cohort, lesson, attendance, facilitator | Apps Learn bounded schema | Learn learner/parent/facilitator DTOs |
| Commands and job types | Web canonical command schema | Web UI, bridge handler validation |
| Live cross-repo work | Web TODO.md | repo-local pointers only |

Rules: no UI owns mutable truth; no cross-repo direct DB write; a cache has an owner, TTL, source timestamp, invalidation rule, and unavailable behavior; reconciliation is an explicit command, never a GET side-effect.

## Apps audience tiers and vocabulary

| Audience | Age | Mental model | Forbidden terms in primary UI |
|---|---|---|---|
| Kids | 6–10 | "My app / my challenge" | API keys, LiteLLM, Bridge, GEN QUEUE |
| Teens | 11–16 | "My tools / my projects" | Admin, node, schema, endpoint |
| Adults | 17+ | "My utilities / my tasks" | Operator tabs, deployment grid |
| Family admin | Guardian | "Our subscription / safety" | LiteLLM, Shell.js, AI node |
| B2B tenant | Owner/team | "Our AI platform / capabilities" | Consumer cart, play store metaphors |
| Fleet operator | Super-admin | "Fleet health / deployments" | Consumer "Get" CTA, family billing |

Surface vocabulary contract (merged from `docs/B2B_B2C_SURFACE_MATRIX.md`):

| Surface | Allowed terms | APPS-B2C-TENANT-01 contract |
|---|---|---|
| `apps.datasquiz.com` shop | Apps, price, preview, reviews | catalog, cart, checkout |
| `{slug}.apps.*/portal` | Library, subscription, help | My apps, Launch |
| `{slug}.apps.*/` home | Usage, billing, support | **My apps** — not "Tenant Workspace" |
| `ai.datasquiz.com/manage` | Deployment tests, nodes, GPU | Fleet health, tenant lifecycle |

## B2C banned terms (APPS-B2C-LENS-01)

Absorbed from `docs/B2C_COPY_DECK.md` (retired 2026-06-28). Must not appear in primary consumer UI on `*.apps.*` hosts.

| Do say | Do not say |
|---|---|
| My apps | Tenant Workspace |
| Launch | Deploy / rebootstrap |
| Subscription / plan | Package type (except fine print) |
| All systems go | T0–T76 grid / Script 4 / TAP |

Banned from hero, nav, checkout, portal: LiteLLM, Shell.js, Zep, linked-node, GEN QUEUE, deployment engine, super-tenant, control plane, API keys, SMTP, Postgres, Ollama. Consumer surfaces show status pill only — full test grids are operator-only (`ARCH-TEST-REPORT-03`).

## Use Case Composer architecture contract (UC-COMPOSER-01)

Absorbed from `docs/USECASE_COMPOSER_REVIEW.md` (retired 2026-06-28).

Composer is a cross-repo composition plane, not a shopfront widget. All composition via `POST /api/use-cases/compose`. LiteLLM routing, plan inference, and AI merge run on ds-web only. Services selected from `lib/service-registry.js` + catalog packages — no fixed stack in client JS. Generated deploy artifacts land on tenant EBS via bridge jobs — same Script 1–4 path (master plan §11.1).

## §2.1 Marketplace framework convergence (MKT-CONTRACT-01)

> Merged from `docs/MARKETPLACE_FRAMEWORK_CONVERGENCE.md` (retired 2026-06-29). Machine manifest:
> `docs/generated/framework-modules.json` (regenerate via `node scripts/generate-framework-modules.js`).

**Baseline:** `mkt-convergence-1.1.0` · **Tag:** `mkt-convergence-baseline-1.1.0` · **Truth rule:** runtime command output and named test gates override prose in this section and the generated manifest.

**Objective:** API-first convergence so marketplace apps share framework behavior (shopfront, manage chrome, audience policy, checkout) with surface-specific differences. **Strict catalog enforcement is Apps-owned.** Web owns framework modules and billing APIs. APPS owns per-app package contracts. AI owns bridge/deployment compatibility.

### Authority split

| Repo | Role |
|---|---|
| Datasquiz_Web_AI | Framework module authority (`public/framework/*`), billing APIs, B2B manage state |
| Datasquiz_Apps_AI | Strict catalog, shopfront, manage proxy, checkout UX |
| APPSPlatformAutomation | App manifests, shared child runtime, preview assets |
| AIPlatformAutomation | Bridge heartbeat, deployment compatibility (no MKT shop/manage scope) |

### Shared UI framework modules (Web authority)

| Module | Path | Web shell | Apps proxy |
|---|---|---|---|
| `workspace-shell.js` | `public/framework/` | Loaded | `/framework/*` |
| `manage-chrome.js` | `public/framework/` | Loaded (`index.html`) | Loaded |
| `play-listing.js` | `public/framework/` | Authority (Apps shopfront primary) | Loaded |
| `checkout-payment.js` | `public/framework/` | Loaded | Loaded |
| `tenant-portal-shell.js` | `public/framework/` | Loaded | Loaded |
| `infra-node-card.js` | `public/framework/` | Served | Proxied |

Export signatures and compatibility live in `docs/generated/framework-modules.json`.

### Shared API contracts (path truth)

| Surface | Web route | Apps route | Notes |
|---|---|---|---|
| Manage state | `GET /api/admin/manage/state` | `GET /api/manage/state` | Same DTO shape; paths differ by design |
| Catalog strict mode | — | `GET /api/catalog` | `strictMode`, `strictExcluded`, per-app `frameworkCompliance` |
| Portal DTO | `lib/portal-dto.js` | consumed | `docs/generated/portal-dto.json` |
| Framework assets | `GET /framework/*` | proxied from Web | Apps never edits Web framework CSS |

### Strict catalog contract (Apps enforcement)

Active apps under `APPSPlatformAutomation/apps/<slug>` must satisfy rules computed by `frameworkComplianceForApp` in Apps `lib/marketplace-framework-contract.js`:

- `targetAudience` ∈ `kids|teens|adults|family|all`
- `contentRating` ∈ `kids-safe|family-safe|general-audience|mature-guidance`
- `previewScenarios` length ≥ 1 (APPS `test-apps.js` requires **2–5**)
- `public/index.html` imports `/shared/base.css` and `/shared/shell.js`
- `public/app.js` uses `DatasquizAppFrame` or `DatasquizShell.runApp`
- No `scaffold` tag while active; not `deprecated`

Non-compliant **active** apps are **hidden from public catalog and portal** (`strictMarketplaceCatalog`). Runtime generate/run APIs are **not** blocked — catalog visibility only. Legacy external `codebasePath` (outside canonical monorepo tree) remains eligible until migrated.

### MKT contract IDs (status matrix in manifest)

| ID | Primary owner | Gate authority |
|---|---|---|
| **MKT-CONTRACT-01** | All 4 | Matching IDs in four `TODO.md` + PRD §2.1 + `framework-modules.json`; `verify:4repo-docs` |
| **MKT-SHOP-CONTRACT-01** | Apps (+ Web authority) | Apps `server.test.js`; Web `play-listing.js` served |
| **MKT-MOBILE-GATE-01** | Web + Apps | Apps `MKT-MOBILE-GATE-01`; Web `UX-MOBILE-*` + `verify-apps-mobile-layout.sh` |
| **MKT-MANAGE-UX-01** | Web + Apps | Web `/api/admin/manage/state`; Apps `/api/manage/state` + provider-cards |
| **MKT-APP-RUNTIME-01** | Apps + APPS | Apps `marketplace-framework-contract.test.js`; APPS `test-apps.js` APP-FRAME-* |
| **MKT-CHECKOUT-PARITY-01** | Web + Apps | Shared `checkout-payment.js`; Apps T45–T48 E2E |

Per-repo truth status and known gaps: `docs/generated/framework-modules.json` → `mktContracts`, `knownGaps`.

### Automated test gates (runtime truth)

| Repo | Command | MKT coverage |
|---|---|---|
| Web | `npm test` | `MKT-MANAGE-UX-01`, `ARCH-FRAME-*`, `MANAGE-STATE-API-01`, `UX-MOBILE-*` |
| Apps | `npm test` | `test/marketplace-framework-contract.test.js`, `test/server.test.js` `MKT-*` |
| APPS | `npm test` | `APP-FRAME-*` via `test-apps.js` (not labeled MKT) |
| AI | `node --test test/platform.test.js` | Bridge/heartbeat only |

## Rejected anti-patterns

These are prohibited in all implementations (§2.2 of master plan):
- UI labels, DB status columns, old purchase JSON, or test-report rows as runtime truth
- A GET summary endpoint that reconciles or mutates authoritative state
- Apps knowing a node name, node token, bridge endpoint, volume, or raw routing target
- Visible actions without command, scope, handler, result, audit, idempotency rule, and test
- "AI-generated" labels on static, cached, or placeholder media
- Raw deployment stdout as the primary operator experience
- Source-grep tests as sole proof of an outcome
- Duplicate status ledgers, completed scratch plans, and generated reports as live truth

## Learn household and learner data model

> Merged from `docs/PORTAL_HOUSEHOLD_SCOPE.md` (retired 2026-06-28). Apps marketplace is write authority; PostgreSQL is the migration target — file paths below are the transitional layout under `DATA_DIR/learner/{tenantSlug}/`.

**Model:** one adult login per household (tenant). Adults manage kid profiles. Each kid sees only entitled apps matching their `ageBand` and `maxRating`. Apps read/write that kid's progress only. Parents see aggregated weekly usage.

| Netflix concept | Datasquiz equivalent |
|---|---|
| Account | Household tenant (`tenantSlug`, billing, entitlements) |
| Profile | Kid profile (`childId`, nickname, age band, max content rating) |
| Who's watching? | Profile picker after adult auth |
| Maturity rating | `maxRating` + `ageBand` → filters `app.ageRange`, `contentRating` |
| Watch history | Per-kid usage + skill store |
| Kids profile lock | Adult gate to switch profiles or open billing |

**Storage layout (Apps authority):**

```
household.json              # adult prefs, PIN hash, createdAt
profiles/{childId}.json     # COPPA-minimal kid profile
progress/{childId}/{appId}.json
events/{childId}/{yyyy-mm}.jsonl
weekly/{childId}/{yyyy-ww}.json
```

**Profile (`profiles/{childId}.json`):** `childId`, `nickname`, `avatar`, `ageBand`, `birthYear`, `maxRating`, `verbosityProfile`, `createdAt`, `updatedAt`. COPPA-minimal: nickname + birth year only; no legal name, email, or photo upload by default.

**Progress (`progress/{childId}/{appId}.json`):** `xp`, `level`, `streakDays`, `lastPlayedAt`, `skills` (mastery/uncertainty/exposures per skillId), `perks`, `league` (age-band pool), `weakness` map.

**Usage event (append):** `eventId`, `ts`, `childId`, `appId`, `challengeId`, `modality`, `verdict`, `userAnswer`, `correct`, `timeMs`, `clueChipsUsed`, `skillsTagged`, `source`.

**Age band defaults:**

| Band | Ages | `verbosityProfile` | `maxRating` | League pool |
|---|---|---|---|---|
| `seedling` | 2–4 | seedling | kids-safe | seedling |
| `explorer` | 5–10 | explorer | kids-safe | explorer |
| `skeptic` | 11–16 | skeptic | teen | skeptic |

**App visible to kid iff:** `app.active`, household purchased/entitled, age range compatible, `contentRating` ≤ profile `maxRating`, and `targetAudience` compatible.

**Household API (adult):** `GET|POST /api/household/profiles`, `PATCH|DELETE /api/household/profiles/:childId`, `POST .../activate`, `POST /api/household/adult-gate`, `GET|POST|DELETE /api/household/consent`.

**Learner API:** `POST /api/learner/events`, `GET /api/learner/progress`, `GET /api/learner/weekly`, `GET /api/learner/league`.

**Portal DTO extensions (`GET /api/tenant-portal`):** `household` (profiles, `activeChild`, adult gate), `apps` filtered per active child, `progressSummary`, `weeklyDigest`, `consent`, `accountDeletion`.

**Launch gate:** paid apps require membership + entitlement + valid `activeChildId`; preview mode (`?preview=1`) does not persist kid progress.

**Privacy:** kid events contain no email, full name, or geo; league shows nickname + rank only; profile delete purges that child's `progress/` and `events/`; rate-limit `/api/learner/events`; audit adult profile/PIN actions.

## §3.2 Datasquiz Apps — B2C Play Store marketplace contract

> Merged from `docs/APPS_B2C_PLAY_STORE_BRIEF.md` (retired 2026-06-29). Epic `APPS-PLAY-BRIEF-01` · informs `APPS-CHECKOUT-01` / `APPS-CHECKOUT-02` / all B2C CX. Reference UX: [Google Play Games](https://play.google.com/store/games) browse → listing → install → purchase.

**Product promise:** *"An AI app store that feels as familiar as Google Play — browse, preview, add to cart, check out once, get a tenant portal with your purchased apps."* Engineering, CX, and tests align catalog, listing sheet, cart, checkout, email, and tenant portal to these patterns — not admin-console forms embedded in a drawer.

| Play Store pattern | Datasquiz Apps equivalent |
|---|---|
| Store home (categories, featured, search) | Shopfront hero + category chips + featured card + catalog grid |
| App listing (icon, screenshots, rating, age, about, reviews) | `.play-store-sheet` preview modal (`renderPlayStoreListing`) |
| Sticky **Get** / **Install** bar | `.ps-sticky-bar` with price + **Get** → adds to cart |
| Cart / wishlist (review selections) | Cart drawer — line items + subtotal only; **Proceed to checkout** |
| Purchase / subscription checkout | Dedicated `/checkout` page — order → account → payment |
| Purchase confirmation email | SMTP account-setup email to billing email (not queue-only) |
| My apps / library | Tenant portal (`/portal`) with entitled app launches |

Checkout mirrors `ai.datasquiz.com` registration rhythm — clear steps, human copy, payment → email → password → portal redirect (Process 5 in `processes.dot`, `APPS-CX-02`).

**Customer journey:**

```mermaid
flowchart LR
  A[Store home] --> B[App card / featured]
  B --> C[Play listing sheet]
  C --> D[Get → cart]
  D --> E[Cart drawer review]
  E --> F["/checkout"]
  F --> G[Account + payment]
  G --> H[Account-setup email]
  H --> I["/create-account"]
  I --> J["/login"]
  J --> K["/portal library"]
```

| Stage | UX must feel like | Must not |
|---|---|---|
| **Browse** | Play store grid — icon, name, category, price chip | Operator metrics, deployment jargon |
| **Listing** | Full-screen sheet: screenshots, about, sample output, sticky Get | 4-step wizard, iframe embed, live GPU in preview |
| **Cart** | Side sheet: apps, descriptions, subtotal, edit/remove | Email, card fields, pay button |
| **Checkout** | Dedicated page, stepper, order summary with app icons | Inline pay inside cart drawer |
| **Post-pay** | Toast + redirect to portal; email with setup link | Success when email only queued/failed |
| **Portal** | Library grid — launch purchased apps | Raw API paths as primary CTA |

**Surface specifications:**

- **Store home (`/`):** hero value prop + featured app; category filter chips; app cards with accent color, category tag, optional content rating badge, price, **Preview** + **Add to cart**; platform ribbon (live AI node status, condensed chips only); header cart icon with count badge.
- **Play listing sheet (`renderPlayStoreListing`):** app icon initial, title, developer "Datasquiz", stars, age badge, category chip; screenshot strip from manifest demo scenarios (curated images for vision apps `APPS-PREVIEW-VISION-01`; text-only for prose apps `UX-DEMO-01`); **About this app** + selling points; **Ratings and reviews** carousel from manifest `parentReviews[]` (`SHOPFRONT-PLAY-REVIEWS-01`); collapsible **Sample output** with scenario chips; sticky bar with price, **Maybe later**, **Get · $X/mo**; **Get** → `toggleCart` + open cart drawer + close modal.
- **Cart drawer:** title "Your cart" / "Ready to launch"; line items with app name, description, category, audience, rating, quota, renewal, price, **Remove**; subtotal (monthly); primary **Proceed to checkout** → `window.location.href = "/checkout"` (disabled when empty); secondary **Continue browsing**; **no** email, tenant slug, or payment fields.
- **Checkout page (`/checkout`, `.play-checkout-sheet`):** three-step stepper — (1) **Review order** — cart line items, subtotal, monthly billing note; (2) **Your account** — email, tenant slug (`*.apps.datasquiz.net`); (3) **Payment** — test card (dummy `…9999` accepts); **Pay and send account email** on step 3 only; on success toast, clear cart, `window.location.assign(portalUrl)`; error mapping email → `#checkoutEmail`, slug → `#checkoutTenantSlug`, card → `#checkoutCard`.
- **Account setup email:** recipient = checkout email (must include `@`); subject `Set your password for {tenantName}`; body with setup link, portal URL, purchased app names; **API-first delivery:** Apps `POST /api/billing/pay` calls Web `POST /api/internal/notifications/send` with service token (`ARCH-API-EMAIL-01`); SMTP configured once on `ai.datasquiz.com`; Web `assertEmailDelivery` failure → Apps pay returns **502**; test/CI allows `test-queued` when `NODE_ENV=test`.
- **Tenant portal (`/portal`):** grid of entitled apps with launch paths; quota recovery copy when exceeded (402 path); matches "My apps" / Play library mental model.

**Segment overlays (kids / teens / adults):** same Play skeleton, segment-specific copy and assets — kids: mascot/parent-safe hero, **Get** CTA, "Parent email for account setup"; teens: customizable/peer tone, **Try free**, "Your email for portal access"; adults: ROI/problem statement, **Subscribe**, "Billing email + tenant workspace". Segment copy is CX-owned (`CX-AUDIT-01`); engineering ships structure and hooks.

**Checkout API spine:**

| Endpoint | Role |
|---|---|
| `GET/POST /api/cart` | Session cart persistence (`CX-A-01`) |
| `POST /api/billing/checkout` | Create `checkout_*` from cart + email + slug |
| `POST /api/billing/pay` | Dummy card `…9999`, create activation, send email, return `portalUrl` |
| `POST /api/account/setup` | Password from email token |
| `POST /api/tenant/login` | Portal session |
| `GET /api/tenant-portal` | Entitled apps |

Browser must call all routes (`T48d`, `APPS-CX-02`).

**Engineering gates:**

| ID | Repo | Asserts |
|---|---|---|
| UX-ALIGN-03 | Apps | `.play-store-sheet`; no walkthrough wizard |
| UX-B2C-01 | Apps | Listing has screenshot strip + sticky Get |
| UX-B2C-03 | Web gate | `play-checkout-sheet` on `/checkout`; cart drawer has no `#checkoutEmail` |
| APPS-CHECKOUT-01 | Apps | `lib/mailer.js` + pay fails when SMTP send fails (prod-like) |
| APPS-CHECKOUT-02 | Apps | Cart → `/checkout` stepper; pay → `portalUrl` redirect |
| APPS-CX-02 | Apps | Activation + `tenantActivations` after pay |
| CX-A-01 | Apps | Cart API seeds checkout |

**CX acceptance rubric:** (1) first-time parent/teen/professional completes browse → pay → portal without operator help; (2) listing sheet passes "screenshot test" beside a Play listing; (3) checkout never asks for deployment or API keys; (4) account-setup email arrives at step-2 address (production SMTP); (5) portal shows only purchased apps with obvious **Launch** affordance.

## §14 Parent and kid dashboards + digest composer

> Merged from `docs/PORTAL_DASHBOARD_DIGEST_SCOPE.md` (retired 2026-06-29). Extends `PORTAL-HOUSEHOLD-01` · composer `DIGEST-COMPOSER-01`. Surfaces: Web `tenant-portal-shell.js` · Apps `/portal` · Apps learner APIs.

**Two dashboards, one household:** adult mode (parent dashboard, profile manager, billing link) vs kid mode (`activeChildId`: kid dashboard, filtered app library, league + perks). Switching kid → parent requires adult gate (optional PIN); parent → kid shows profile picker.

| Dashboard | Who sees it | Primary job |
|---|---|---|
| **Parent** | Adult after login (or PIN) | Insight, coaching, weekly plan — not playing |
| **Kid** | Active child profile | Motivation, next challenge, streak, badges |

**Parent dashboard metrics:**

| Card / widget | Content | Source |
|---|---|---|
| **This week at a glance** | Attempts, minutes, success rate % | `learner-metrics` rollup |
| **Real vs AI accuracy** | Correct verdicts / total | events `correct` |
| **Active apps** | Per-app attempt count | group by `appId` |
| **Streak** | Days in a row | `progress.streakDays` |
| **Recent challenges** | Last 10: modality, prompt excerpt, answer, correct Y/N | events |
| **Skills touched** | Bar chart: hands, shadows, sources, video… | skill graph |
| **Opportunities** | Coaching copy from lowest mastery × exposure gap | derived signals |
| **Next week plan** | AI-composed structured JSON (headline, parentSummary, focusSkills, suggestedSchedule, celebration, disclaimer) | Digest Composer |

No full chat log — COPPA-minimal excerpts only. Weekly plan published weekly (email optional Phase 2); preview daily on dashboard.

**Kid dashboard principles:** fresh daily (rotating theme + mission); short wins (3-clue daily mission ~10 min); long-session safe (adaptive modality rotation, streak + badges); parent trust (skills touched + healthy pace copy). Widgets: hero (nickname + avatar), XP & level, streak flame, next challenge, badges, league (pseudonymous age band), app tiles (entitled only). Kid dashboard does **not** show billing, other kids' stats, or parent email.

**Digest Composer (`DIGEST-COMPOSER-01`):** extends UC-COMPOSER / `callGatewayLLM` pattern for parent-facing summaries.

| Period | Key | Rollup window | Refresh |
|---|---|---|---|
| `daily` | `yyyy-mm-dd` | Last 24h | On each parent dashboard load (cached 1h) |
| `weekly` | `yyyy-ww` | ISO week | Sunday night job + on-demand |
| `monthly` | `yyyy-mm` | Calendar month | 1st of month + on-demand |

Pipeline: `events.jsonl` → `learner-metrics.computeRollup()` → `learner-digest-composer.compose()` → `callGatewayLLM` (if membership + pool online) or deterministic template fallback → cache `summaries/{childId}/{period}/{key}.json` → `GET /api/learner/digest?period=weekly`.

**Digest API:**

| Method | Path | Role |
|---|---|---|
| `GET` | `/api/learner/digest?childId&period=daily\|weekly\|monthly` | Metrics + cached AI summary |
| `POST` | `/api/learner/digest/compose` | Regenerate summary (adult only) |
| `GET` | `/api/learner/dashboard/parent?childId` | Full parent dashboard DTO |
| `GET` | `/api/learner/dashboard/kid` | Kid dashboard DTO (active child) |

System prompt principles: kid-safe, no jargon, actionable for parents, cite numbers from metrics only, never invent attempts.

**Framework wiring:** `tenant-portal-shell.js` — `surface: b2c-household`; `renderParentDashboard`, `renderKidDashboard`, profile picker. Apps `lib/learner-*.js` — store, metrics, composer, route handlers. Apps `app.js` — `loadPortal()` → household mode, digest fetch.

**Test gates:** `DIGEST-METRICS-01` (rollup accuracy), `DIGEST-COMPOSER-01` (fallback when gateway offline), `DIGEST-COMPOSER-02` (AI summary includes metrics, strips secrets), `PORTAL-DASH-01` (parent DTO has weeklyPlan + weakSkills), `PORTAL-DASH-02` (kid dashboard hides billing), `PORTAL-DASH-03` (daily/weekly/monthly period keys distinct).

## §7.1 Platform contracts — sourced values and video capability

> Merged from master plan §7.1/§7.2 and `docs/MEDIA_VIDEO_PLATFORM.md` (retired 2026-06-29). Architecture decision record: `docs/adr/media-video-adapter.md` (`MEDIA-VIDEO-01`).

Every status and metric uses a **sourced value** envelope:

```json
{
  "value": 42,
  "source": "gateway",
  "observedAt": "2026-06-27T12:00:00Z",
  "freshForSeconds": 30,
  "state": "live",
  "quality": "measured"
}
```

`state` is `live`, `stale`, `unavailable`, or `estimated`. `quality` distinguishes `measured`,
`calculated`, `declared`, and `sampled`. Seeded/example values are forbidden from production
telemetry. Panels with mixed sources display field-level provenance — no global badge that launders
stale fields as live.

**Initial maximum staleness:**

| Value | Source | Maximum age |
|---|---|---:|
| routing eligibility | Web node pool | 30 s |
| text/image capability | bridge KPI plus route probe | 90 s |
| voice capability | bridge KPI plus TTS probe | 90 s |
| **video capability** | **media-video health adapter** | **300 s** |
| billing/entitlement | transactional authority | event-consistent; age displayed |
| learning aggregate | source event watermark | watermark displayed |

Stale capability is unavailable for new work unless a separately healthy fallback is explicitly
selected (FakeAI curated bank for video).

**Apps-safe capability (`GET /api/apps/v1/capability`):** returns product capability only — no node
ID/name, hostname, endpoint, token, volume, or bridge route. The `video` field uses
`source: "media-video"` and reflects the independent adapter probe, not chat-bridge heartbeat:

```json
{
  "capabilities": {
    "video": {
      "available": false,
      "source": "media-video",
      "state": "unavailable",
      "observedAt": "...",
      "freshForSeconds": 300,
      "reason": "no_eligible_capacity"
    }
  }
}
```

**Media video Apps API (v1):** browser apps call Apps only (`shared/video.js`); Apps relays through
Web internal relay to AI bridge. Hot path stays instant (curated bank). Generated clips are **async**
(target: job accepted in <2s, render 30s–5m depending on provider).

| Method | Path | Role |
|---|---|---|
| `POST` | `/api/apps/:appId/media/video` | Preview grant + kid-safety preflight → `202` + `jobId` |
| `GET` | `/api/apps/:appId/media/video/:jobId` | Poll status; `succeeded` returns signed `playbackUrl` |

Request body: `{ "brief", "durationSec", "audience", "preview" }`. Kid-safety: reject unsafe brief
at POST; block `succeeded` delivery if post-render scanner flags (phase 2). Internal relay:
`POST /api/internal/media-video/jobs` on Web (`CONTROL_PLANE_AUTH_KEY`) — Apps never calls AI bridge
directly (`SEC-BRIDGE-PRIVATE-01`).

**Test gates:** `CAP-01` (capability DTO, no topology), `MEDIA-VIDEO-WEB-01` (relay + tenant
`media_video` gate), `MEDIA-VIDEO-APPS-01`–`03`, `MEDIA-VIDEO-FRAME-01`, `MEDIA-VIDEO-E2E-01`.

## §7.2 Unified portal DTO (ARCH-API-PORTAL-01)

> Merged from `docs/ARCH_API_PORTAL_SCOPE.md` (retired 2026-06-29). Machine schema:
> `docs/generated/portal-dto.json` · OpenAPI `PortalResponse` / `PortalAppCard` ·
> `GET /api/openapi.json`.

One **normalized portal response** (`portalDtoVersion: 1`) so `DatasquizTenantPortal` and B2B
library surfaces read the same app-card and household fields whether data comes from Apps B2C
(`GET /api/tenant-portal`) or Web B2B (`GET /api/tenant/:tenantId/portal`).

B2B operator dashboards (`GET /api/tenant/:id/summary`) stay separate — they are not the app
library DTO.

**Normalizer:** `DatasquizPortalDto.normalizePortalResponse` (browser
`public/framework/portal-dto.js`) / `lib/portal-dto.js` (Web + Apps Node).

| `surface` | When |
|---|---|
| `b2c` | Adult Apps portal, no household profiles |
| `b2c-household` | Kid profile picker + parent/kid dashboards (`PORTAL-HH-*`) |
| `b2c-kids` | Kid-only portal surface |
| `b2b` | Web tenant app library |

Every entry in `apps[]` is a normalized app card (`appId`, `slug`, `name`, `category`,
`priceCents`, `launchPath`, `owned`, `featured`, `targetAudience`, `active`). `owned` derives
from `entitledApps` membership when not explicitly set.

**Cross-repo endpoints** (manifest `portalDto.endpoints[]`):

| Repo | Method | Path | Surfaces |
|---|---|---|---|
| `Datasquiz_Apps_AI` | `GET` | `/api/tenant-portal` | `b2c`, `b2c-household`, `b2c-kids` |
| `Datasquiz_Web_AI` | `GET` | `/api/tenant/:tenantId/portal` | `b2b` |

Optional envelope extensions (`household`, `progressSummary`, `weeklyDigest`, `recentActivity`,
`quotaByApp`, `engine`) — see Learn household data model and §14 parent/kid dashboards.

**Test gates:** `ARCH-API-PORTAL-01` in `test/portal-household-gate.test.js`,
`test/routes-tenant-portal.test.js`, Apps `test/server.test.js`; OpenAPI route + schema;
`docs/generated/api-manifest.json` `portalDto` cross-repo sync.

## §7.3 TenantSummaryV2 (SUMMARY-01, JOB-01)

> Merged from master plan §7.3.

The summary GET is pure read composition:

- BridgeServiceStatusAdapter: selected/runtime services and bridge KPI;
- GatewayRoutingEventAdapter: real routed requests from `platform_activity_log`;
- DeploymentJobRollupAdapter: deploy health, active job, terminal history;
- BillingStateAdapter: billing and entitlement authority;
- CapabilityAdapter: feature gating and fallback state.

It returns:

- `fourFacts`: health, currentWork, usage, nextAction;
- `deploymentHealth`: latest terminal deploy-class outcome plus current runtime health;
- `activeJob`: queued/running only, including classified phase;
- `recentHistory`: last ten terminal jobs, never used as current health;
- per-field `metricsSource` map.

Raw job history moves to a paginated endpoint. A failed historical stack action cannot mark a
currently healthy deployed tenant failed. A test spy must prove the summary GET performs zero
INSERT, UPDATE, DELETE, filesystem reconciliation, or template discovery.

## §7.4 Command contract (CMD-01)

> Merged from master plan §7.4.

Every visible state-changing action resolves to a canonical descriptor:

```json
{
  "schemaVersion": "1.0",
  "id": "customer.revoke",
  "scope": "tenant",
  "method": "POST",
  "hrefTemplate": "/api/manage/customers/{id}/revoke",
  "requiredScopes": ["customer:admin"],
  "requiresStepUp": true,
  "requiresApproval": false,
  "confirmation": "REVOKE {id}",
  "idempotency": "required",
  "bridgeJobType": null,
  "result": "refresh:customer-row"
}
```

The Web registry is canonical. A generated, versioned bridge command manifest is validated
against AI handlers at bridge startup; the bridge does not import a Web runtime file. Unknown
job types fail build/startup, not customer dispatch. Each command proves:

- route, method, schema, authorization, tenant scope, CSRF/step-up where relevant;
- idempotency, concurrency behavior, loading, success, partial, timeout, failure, retry;
- impact preview and typed confirmation for destructive operations;
- audit actor, reason, correlation ID, before/after references, and result;
- a UI state and a behavioral test.

The inventory test sends every emitted job payload end to end through bridge dispatch,
including `openclaw_pairs` and decommission. Deployment phases emit structured `DQ_STAGE` events
for shared and dedicated tenants. Failure classification uses an agreed versioned taxonomy
(including port conflict, disk full, Docker unreachable, authentication failure and test
failure) and callbacks carry `failedChecksSummary`; UI copy maps codes without exposing raw
secrets or stdout.

## §11.3 B2B team (B2B-TEAM-01)

> Merged from `docs/B2B_TEAM_SCOPE.md` (retired 2026-06-29). Dated manage UI audit portions
> discarded — live Apps manage IA below; open manage UX items in `TODO.md` §Deferred UX polish.
> Epic **`B2B-TEAM-01`** · Model: Slack / Google Workspace orgs (owner → admins → members).

**Problem:** Registration creates exactly one `users` row, one `organizations` row (with that
user as `owner_user_id`), and one `tenants` row — no second member, no invite, no
`organization_members` table. `admin_roles` (Gate 8) is global/operator-scoped and unrelated.
The schema is user/org/tenant-shaped (`control_sessions` ties `(user_id, tenant_id)`) but the
product cannot invite a teammate, assign a role, or attribute actions to individual employees.

**Target:** One organization can have **multiple human users**, each with a **role** that
scopes `{tenant}/dashboard` tabs and Gate 12 API-key scopes. Owner invites, re-roles, and
removes members. Single-member orgs behave exactly as today.

### Apps manage operator IA (MANAGE-DOCS-IA-01)

Per `PRD.md` §B1d, Apps `/manage` reuses Web's shared manage UX contract (`manage-unified-shell`,
`manage-tabs`, `metric-grid`, `infra-node-card`, etc.). **Live 8-tab model** (verified 2026-06-16;
`Linked Servers` lives inside the AI Node panel — not a separate tab).

| Tab | Contains |
|-----|----------|
| Overview | KPIs, workspace shell, risk strip, urgent centre |
| Customers | Marketplace tenant directory, subscriber list |
| AI Node | Gateway pairing (`/api/apps/v1/*`), AI pool selection, LiteLLM routing |
| Generation Queue | Pending jobs when AI pool unavailable |
| Monitoring | Activity log, test reports, deployment stream |
| Billing | Per-app / per-tenant quota tracking |
| Manage Apps | App activation, versioning, catalog table |
| Settings (→ Fallback AI after MANAGE-APPS-LABEL-01) | Engine routing settings |

### Roles and session model

| Role | Access |
|------|--------|
| **Owner** | `organizations.owner_user_id` — full access incl. billing, team management, tenant lifecycle (wipe, decommission). Exactly one; transferable. |
| **Admin** | Full `/dashboard` except billing/ownership transfer and removing the owner. |
| **Developer** | Overview/Monitoring read-only; Developer tab (own API keys, webhooks, SDK); no Billing or Credentials. |
| **Billing viewer** | Billing tab only. |

**Session:** `control_sessions(user_id, tenant_id)` unchanged. On login, resolve
`users.email` → `organization_members` for the tenant's org → attach `{role, organizationId}`.
`dq_tenant_session` cookie unchanged.

### Data model

```sql
CREATE TABLE organization_members (
  id SERIAL PRIMARY KEY,
  organization_id INTEGER NOT NULL REFERENCES organizations(id),
  user_id INTEGER NOT NULL REFERENCES users(id),
  role TEXT NOT NULL CHECK (role IN ('owner','admin','developer','billing_viewer')),
  status TEXT NOT NULL DEFAULT 'active',   -- active | suspended
  invited_by INTEGER REFERENCES users(id),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (organization_id, user_id)
);

CREATE TABLE organization_invites (
  id SERIAL PRIMARY KEY,
  organization_id INTEGER NOT NULL REFERENCES organizations(id),
  email TEXT NOT NULL,
  role TEXT NOT NULL CHECK (role IN ('admin','developer','billing_viewer')),
  token TEXT NOT NULL UNIQUE,           -- dqi_... single-use
  invited_by INTEGER NOT NULL REFERENCES users(id),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  expires_at TIMESTAMPTZ NOT NULL,
  accepted_at TIMESTAMPTZ
);
```

**Backfill:** for every existing `organizations` row, insert one `organization_members` row
`(organization_id, owner_user_id, 'owner', 'active')`. `tenant_api_keys.created_by` and audit
`actor_id` now resolve to individual members.

### Role → dashboard tab mapping

| `/dashboard` tab | owner | admin | developer | billing_viewer |
|-------------------|:---:|:---:|:---:|:---:|
| Overview / Monitoring / Services | ✅ | ✅ | 👁 read-only | ❌ |
| Actions | ✅ | ✅ | ❌ | ❌ |
| Credentials | ✅ | ✅ | ❌ | ❌ |
| Agents / Knowledge | ✅ | ✅ | ✅ | ❌ |
| Developer (API keys, webhooks, SDK) | ✅ | ✅ | ✅ (own keys only) | ❌ |
| Billing | ✅ | 👁 read-only | ❌ | ✅ |
| Team (new) | ✅ | ✅ | ❌ | ❌ |
| Setup/Configure, lifecycle | ✅ | ❌ | ❌ | ❌ |
| Operator Admin (super-admin tenants) | ✅ | ❌ | ❌ | ❌ |

Developer-role API keys are capped to developer-safe scopes (`llm:*`, `agent:invoke`,
`knowledge:search`, `workflow:execute`, `tenant:read`) — `billing:read`/`credentials:read`
require `admin`+.

### Team API contract

All under `/api/tenant/:tenantId/team/*`, session-authenticated (`dq_tenant_session`):

| Method | Path | Role required | Purpose |
|--------|------|---------------|---------|
| `GET` | `/api/tenant/:id/team/members` | any member | List org members |
| `POST` | `/api/tenant/:id/team/invites` | owner, admin | Create invite `{email, role}` |
| `GET` | `/api/tenant/:id/team/invites` | owner, admin | List pending invites |
| `DELETE` | `/api/tenant/:id/team/invites/:inviteId` | owner, admin | Revoke invite |
| `POST` | `/api/accept-invite` | token-bearer | Accept invite → `organization_members` |
| `PATCH` | `/api/tenant/:id/team/members/:userId` | owner, admin | Change role or suspend |
| `DELETE` | `/api/tenant/:id/team/members/:userId` | owner, admin | Remove member |
| `POST` | `/api/tenant/:id/team/transfer-ownership` | owner | `{toUserId}` atomic swap |

### UX flows

1. **First invite:** Owner opens Team tab → email + role → `dqi_...` token (7-day expiry) →
   `/accept-invite?token=...` → set password → land on role-scoped `/dashboard`.
2. **Multi-member login:** Member email/password → session resolves `organization_members.role`
   → tabs filtered per mapping above.
3. **Offboarding:** Removed member's existing `tenant_api_keys` remain valid but flagged
   `ownerless` with reassign/revoke action.
4. **SSO (Phase 3):** `organizations.sso_config_json` (OIDC) — JIT-provision on first login.

### Companion gaps

| ID | Gap | Notes |
|----|-----|-------|
| **B2B-WEBHOOK-UI-01** | Webhooks API has no console UI | Developer tab panel (same shape as API-keys) |
| **B2B-RELAY-AGENT-01** | `datasquiz-relay` outbound WebSocket relay | Separate epic — see §A11.2 |

### Implementation phases

- **Phase 1 (P0):** Tables + backfill; login role resolution; Team tab CRUD; `created_by` attribution.
- **Phase 2 (P1):** Webhooks UI; developer-scoped keys; audit actor email resolution.
- **Phase 3 (P2):** Ownership transfer UI; OIDC SSO.

### Test gates

| ID | Asserts |
|----|---------|
| `B2B-TEAM-01` | Invite → accept → `organization_members` row with correct role |
| `B2B-TEAM-02` | Developer role hides Billing/Credentials tabs |
| `B2B-TEAM-03` | Developer-minted keys cannot carry `billing:read`/`credentials:read` |
| `B2B-TEAM-04` | Admin cannot remove or demote owner |
| `B2B-TEAM-05` | Pre-migration tenant gets exactly one owner row, zero behavior change |
| `B2B-TEAM-06` | `transfer-ownership` swaps owner atomically |
| `B2B-TEAM-07` | Removed member's keys remain valid but flagged `ownerless` |
| `AI-TEAM-01` | 5 roles × 5 team actions authorization matrix (`test/ai-team-01-matrix.test.js`) |

### Security

- Invite tokens (`dqi_...`) single-use, 7-day expiry, scoped to one email
- Role changes and removal are `control_plane_audit_log` events
- Owner-only: ownership transfer, tenant wipe/decommission, billing plan changes
- Suspended members cannot authenticate; row kept for audit history

---

# PART A — Product Strategy & Map

## A1. What this platform is

A **three-product sovereign AI ecosystem** built on one shared kernel — an AI infrastructure
control plane, a Google-Play-style AI app marketplace, and a dedicated Kids-Play-style
immersive learning platform for children — deployable in three operating modes. The
architecture is fully modular: every AI node can be leveraged by the use case generator
(enterprise shopfront at `ai.datasquiz.com`), the apps generation pipeline
(`apps.datasquiz.com`), and the Learn kids-space (`learn.datasquiz.com`). The same GPU
pool and the same marketplace engine serve all three surfaces — Learn is not a fourth
codebase, it is `Datasquiz_Apps_AI` running host-aware in learn mode (`NSG_LEARN_MODE=1` /
`learn.*` host — LEARN-MODE-01/02) plus a thin deployment vehicle (`Datasquiz_LearnPlatform`)
that never forks the engine.

**The consistent product ask, stated plainly:**

1. **Datasquiz AI** (`ai.datasquiz.com`) — an enterprise control plane where a business gets
   governed, private AI capability without becoming an infrastructure team.
2. **Datasquiz Apps** (`apps.datasquiz.com`) — a consumer AI-app store that *feels* like
   Google Play: browse, preview, buy, get a library. See §3.2 for the full Play Store
   contract.
3. **Datasquiz Learn** (`learn.datasquiz.com`) — a dedicated, immersive, Kids-Play-style
   learning destination for children, sharing identity/billing/entitlements with Apps but
   presenting a foundation-band, near-zero-reading experience: enrollment into a real
   curriculum, a Today view with one clear goal, evidence-driven progression (only a correct
   answer for the current activity advances it — never client-declared), an XP/streak header,
   and a parent report that is exact against source events (engagement, favourites,
   strongest/weakest skills, course progress, one next step). See §14 for the full Learn
   product contract and `TODO.md`'s LEARN-* epic for live delivery state.

The customer does not buy nodes, bridges, EBS mounts, generated cards, test counts, or a
catalog of scaffolds. The customer buys a dependable outcome — and for a child, that outcome
is measurable learning evidence a parent can trust, not screen time.

- **Mode A — Operator-hosted SaaS (AI Platform / enterprise):** Datasquiz runs the control
  plane (`ai.datasquiz.com`) and a tiered GPU pool. Customers get a managed private AI
  stack — dedicated or shared, configurable through the use case wizard. Billing enforced
  by the operator.
- **Mode B — Operator-hosted SaaS (App Marketplace / consumer):** Datasquiz runs
  `apps.datasquiz.com`. Customers purchase AI-powered vertical apps. Apps route generation
  through the same GPU pool as Mode A, using the Web gateway (`/api/apps/v1`). App creation
  via the composer (AI-first → queue when AI unavailable — see ARCH-APP-06).
- **Mode C — Self-hosted + licensed (Enterprise):** A corporation runs the entire platform
  on their own infrastructure. License heartbeat to `api.datasquiz.com`. Can run their own
  AI nodes, app marketplace, and use case generator on their domain.

All modes share one codebase and one AI pool. The GPU nodes serve use-case deployments,
shared tenant stacks, AND app generation — the tier (High/Medium/Low) determines which
workloads are routed where.

**Core claim:** Every organisation gets a private AI on hardware they control, encrypted
with keys they hold, configurable in hours not months, embeddable in every system they
already use. Apps are delivered on top of this infrastructure — buying an app is buying a
managed AI-powered experience, not a stack. When AI nodes are at capacity, generation
queues rather than fails.

**App quality standard:** Every production app must be audience-tethered, multi-modal, and
personalized. This means TTS/STT for voice, audience-specific visual styles, playful
interactions for kids, and dynamic AI content. FakeAI Trainer is the flagship reference
implementation. No AI node is decommissioned until it passes this bar.

**Kids-safe portal — live, not future:** `kidsMode` (`/kids` on Apps; the full experience on
`learn.datasquiz.com`) is shipped — analogous to Google Play for Kids. Only apps with
`targetAudience: "kids"` are visible; foundation-band navigation (icon tiles, spoken labels,
48px+ targets, no reading required to choose); parental purchase controls via the adult PIN
gate; content policy enforced server-side (`lib/learning-safety.js`); guardian consent gates
child-profile creation (`LEARN-JOIN-01`); a child-scoped session is server-blocked from every
commerce route (`CUST-DELETE-PG-01`-adjacent guard). `ARCH-APP-07` tracked the original
ambition; it is closed by the live LEARN-* epic, not superseded by it.

## A2. Full product map

```
ai.datasquiz.com (AI Control Plane)
├── Shopfront: packages (shared/hosted/dedicated)
│   └── Use case generator → platform.conf + N8N workflow artifact (Gate 11)
├── /manage: Tenants / Infrastructure / Actions / Monitoring / Billing / Support
│   ├── AI Tenants — THREE-TIER GPU POOL:
│   │   ├── ai.datasquiz.net  (G5  — HIGH  tier · DEPLOY-01 · Deepseek 70B + Gemma 60B)
│   │   ├── ai2.datasquiz.net (G4DN — MED   tier · Gemma 15B + Deepseek R1)
│   │   └── ai3.datasquiz.net (T3   — LOW   tier · Deepseek 1.5B + Vision 1B)
│   └── Linked Servers: apps.datasquiz.com (bootstrapped via New Server → Apps)
├── Register Shared → {tenant}.ai2.datasquiz.net (shared on chosen GPU tier)
├── Register Hosted → {tenant}.datasquiz.net (dedicated AI stack)
└── Public API: GET /api/public/infrastructure/nodes (pool discovery; tier-aware)

apps.datasquiz.com (App Marketplace — B2C, Google-Play-style)
├── Shopfront: apps catalog, purchase, ✨ preview (ARCH-APP-02), per-app quota
├── App composer: APP_IDEAS → AI-first generation → queue when no AI available (ARCH-APP-06)
├── /manage (operator):
│   ├── AI NODE ☑ → Web /api/apps/v1 gateway → tier-matched AI pool
│   │   X-Preferred-Model (exact tag) / X-Model-Tier (high/medium/low)
│   │   nodeModelCache shows installed models per node (ARCH-WEB-06)
│   ├── Standalone □ → Gemini / Groq / OpenRouter (fallback when pool down)
│   ├── Generation queue: pending jobs when pool + external both unavailable (ARCH-APP-06)
│   ├── Marketplace: enable/disable apps, pricing, catalog refresh
│   └── Billing: per-app per-tenant quota tracking
├── Kids space (`/kids`): foundation-band icon-tile launcher, spoken labels, no reading
│   required — same engine, `kidsMode` gate, entitled-only catalog
└── Tenant portals: {tenant}.apps.datasquiz.net → customer portal with purchased apps

learn.datasquiz.com (Datasquiz Learn — dedicated Kids-Play-style immersive learning)
├── SAME ENGINE as apps.datasquiz.com — `Datasquiz_Apps_AI` running host-aware in learn
│   mode (`NSG_LEARN_MODE=1` or `learn.*` host — LEARN-MODE-01/02); never a forked codebase
├── Join journey: guardian consent → child profile (ageBand only, never DOB) → child-scoped
│   session → entitled app launch (LEARN-JOIN-01); child session server-blocked from every
│   commerce route
├── Today: enrollment into a versioned curriculum, goal + next activity derived from real
│   curriculum position minus completed evidence (LEARN-PROG-01); ONLY a correct answer for
│   the current activity advances it — never client-declared, never replay-duplicated
├── Kids shell: choose-by-icon tiles, spoken tile names on focus, XP/streak header, one-tap
│   launch into today's activity (LEARN-SHELL-01)
├── Parent report: exact per-child engagement/favourites/skills/course-progress/next-step
│   from real source events (LEARN-REPORT-01); weekly digest leads with the same insight
│   delta, idempotent per household per week (ENG-RET-01)
├── Kid entry: APPS is the parent-facing shopfront; child "login as" redirects into Learn,
│   which is the kid-only UI/backend and the zero-trust authoring playground (Q34)
├── Instant Quiz: topic in, three-question quiz out, gateway-first with an honestly-labelled
│   curated-bank fallback (ENG-MAG-01) — the platform's literal namesake feature
└── Deployment: `Datasquiz_LearnPlatform` is the deployment vehicle (bootstrap/redeploy/env
    contract only, zero app code) — dedicated app-node via the standard Script-0 bootstrap,
    or host-aware on the shared apps instance during the interim (LEARN-NODE-01)

Shared GPU Pool — same nodes serve all three products:
├── ai.datasquiz.com use case deployments        → /api/apps/v1 gateway → LiteLLM per node
├── ai.datasquiz.com shared tenant stacks        → inherited super-tenant LiteLLM
├── apps.datasquiz.com app generation            → /api/apps/v1 gateway → tier routing
└── learn.datasquiz.com Instant Quiz generation  → same /api/apps/v1 gateway, same tier
    routing — no separate capacity reservation; curated-bank fallback when the pool has
    no eligible capacity (honest, never fake "instant AI")

Standalone Enterprise (e.g. northwind.net)
├── Self-hosted Datasquiz_Web_AI + AIPlatformAutomation + apps
├── Own tiered GPU pool + own app marketplace + own use case generator
├── License heartbeat → api.datasquiz.com
```

## A3. Five repos and their roles

| Repo | Where it runs | What it does |
|------|--------------|-------------|
| `Datasquiz_Web_AI` | `ai.datasquiz.com` (T2.micro) | Control plane: shopfront, /manage, tenant dashboards, bridge dispatcher, DB, Web AI gateway |
| `Datasquiz_Apps_AI` | `apps.datasquiz.com` (apps EC2) — also serves `learn.datasquiz.com` host-aware | Apps marketplace + Datasquiz Learn engine: catalog, purchase, app AI routing adapter, /manage, learn mode (kids space, curriculum progression, parent reports) |
| `AIPlatformAutomation` | `ai2.datasquiz.net`, `ai3.datasquiz.net` | Scripts 1-4: EBS mount, stack deploy, health, tests — runs ON the GPU nodes; the shared pool that also serves Learn's Instant Quiz generation |
| `APPSPlatformAutomation` | `/mnt/apps/` on apps server | App packages: `datasquiz-app.json` + `public/` per app, shared framework (voice/visuals/shell/session-end), shared child-safety runtime — hosts the kids/learning apps (fakeai-trainer, bedtime-story, school-at-home, instant-quiz, kid-companion) that make up the Learn catalog |
| `Datasquiz_LearnPlatform` | `apps.datasquiz.net` (interim, shared); own EC2 for the dedicated node | Deployment vehicle only, zero app code — bootstrap/redeploy scripts + env contract for a dedicated Learn app-node via the standard Script-0 mechanism; the product itself is the `Datasquiz_Apps_AI` engine in learn mode |

## A4. Domain map (NEVER confuse these)

| Domain | What it is |
|--------|-----------|
| `ai.datasquiz.com` | Control plane web app (`Datasquiz_Web_AI`) — operator/manage UI |
| `apps.datasquiz.com` | Apps marketplace engine — also runs the bridge on port 8787 |
| `apps.datasquiz.net:8787` | Apps bridge (same physical machine as `apps.datasquiz.com`) |
| `app.datasquiz.net` | Customer shopfront (separate domain, `Datasquiz_Apps_AI` serves) |
| `*.apps.datasquiz.net` | Customer tenant subdomains (e.g. `acme.apps.datasquiz.net`) |
| `learn.datasquiz.com` | Datasquiz Learn — same `Datasquiz_Apps_AI` engine, host-aware learn mode; deployment vehicle is `Datasquiz_LearnPlatform` |
| `ai2.datasquiz.net` | GPU AI node (G4DN.xlarge) |
| `ai3.datasquiz.net` | GPU AI node (T3.large) |
| `ai.datasquiz.net` | Planned G5 HIGH-tier node (DEPLOY-01, not yet live) |

## A5. Target customers & positioning

- Teams needing private AI infrastructure with operator governance.
- Enterprises requiring controllable routing, observability, and auditability.
- Builders who need code workspace + AI stack on owned infrastructure.
- B2C consumers buying AI-powered vertical apps via the marketplace.

**Product positioning:**
- API-first private AI control plane with tenant lifecycle management.
- Super-tenant/shared-tenant architecture for centralized infra with scoped tenant autonomy.
- Deployment approvals, monitoring, and policy controls in one platform.

**Package matrix (commercial):** Starter AI · Chat AI · Automation AI · Agent AI ·
Enterprise AI · Custom AI.

**Core use cases:**
- Internal AI assistant and knowledge retrieval.
- Workflow automation and agent orchestration.
- Secure multi-tenant AI hosting with quota and policy controls.
- Developer platform with code-server + model gateway.
- Consumer AI-powered apps (marketplace).

**Pricing model:**
- Shared/on-demand tiers for managed capacity.
- Dedicated-host surcharge for customer-owned infrastructure.
- Custom plans for bespoke service mix and envelope.

## A6. Gate model (G0-G14, GA-GC)

Read this before implementing any feature — it tells you what's built, what's partial, and
what's not started. Status markers are directional; validate with `npm run verify:prepush`
and `TODO.md`.

| Gate | Name | Status | Blocking for |
|------|------|--------|-------------|
| G0 | Deployment Integrity | ✅ Complete | Script 4 exits 1 on failure; degraded state; T0-T76 suite |
| G1 | Architecture Separation | ✅ Complete | CONTROL_PLANE_ONLY; node health; Script 0; command centre |
| G2 | Tenant Isolation (Tier 2 EBS) | ⚠ Partial | Docker network ✓; Hermes/Zep/Letta on shared Tier 1 EBS (gap) |
| G3 | BYOK (customer key) | ✅ Complete | Schema ✓ (`customer_kms_key_arn`); `encryptForTenant()`/`decryptForTenant()` ✓ (`lib/repository.js`); `persistManagedSecrets` writes ciphertext to `tenant_managed_secrets` |
| G4 | Secrets Management | ⚠ Partial | Tenant-managed secrets ✓ (`tenant_managed_secrets`, AWS Secrets Manager backend via `DATASQUIZ_SECRETS_BACKEND`, `rotate-credentials` action); `platform.conf` encryption CLI ✅ shipped G4-T3 (`scripts/encrypt-platform-conf.js` AES-256-GCM opt-in; `restart-web.sh` decrypt-on-read); N8N key remains plaintext until operator runs the CLI |
| G5 | Licensing Engine | ✅ Complete | `validateLicense` ✓; middleware ✓; heartbeat revocation ✓ |
| G6 | Multi-Cluster Control Plane | ✅ Complete | Redis distributed lock ✓ (`acquireJobLock` in `lib/job-runner.js`, SET NX EX + Lua release, graceful no-op fallback without `REDIS_URL`) |
| G7 | Monitoring & Quota Enforcement | ⚠ Partial | Prometheus ✓; `assertQuotaHeadroom` ✓; quota webhook ✓; full enforcement incomplete |
| G8 | RBAC & Audit | ⚠ Partial | `admin_roles` ✓; `hasRole` ✓; wipe gate ✓; HMAC audit chain ✓; mTLS/full audit depth pending |
| G9 | Commerce Pipeline | ⚠ Partial | Stripe ✓; invoice ✓; plan upgrade ✓; real payment (currently dummy) |
| G10 | Service Lab | ⚠ Partial | discover+publish+hot-reload ✓; Script 2/4 compose-fragment sourcing pending |
| G11 | Use Case → Executable BPM | ⚠ Partial | LiteLLM generation ✓; import-workflow ✓; wizard prefill + N8N auto-import ✓ |
| G12 | Corporate API | ✅ Complete | All proxies ✓; webhooks ✓; per-tenant spec ✓; SDK ✓; relay agent ✓ |
| G13 | Agent Mesh | ❌ Not started | Initial mesh routing/governance not defined |
| G14 | Launch Readiness | ❌ Awaiting G13 | G3/G4-T3/G6 cleared 2026-06-15 |
| GA | Apps Platform Layer | ⚠ Partial | Routing ✓; catalog runtime ✓; Play Store preview ✓; manage parity ✓ |
| GB | Platform Decoupling | ✅ Shipped | web-node type ✓; `datasquiz-local` survives Full Reset ✓ |
| GC | Shopfront Correctness | ⚠ Partial | dedicated-nodes filter ✓; hosted gated on AI nodes ✓; jargon scrub + ribbons/Play Store preview live |
| GD | Datasquiz Learn Platform Layer | ⚠ Partial | Engine composition (learn mode, host-aware routing), join journey, curriculum progression, kids shell, parent report all shipped; graduation/rubric-mastery depth and dedicated-node cutover still open — live status is `TODO.md`'s LEARN-* epic, not this table |

**Gate 10 remaining work (Script modularity):**
- Script 2: add `for f in generated/compose-fragments/*.yml; do cat "$f" >> docker-compose.yml; done`
- Script 4: add `[[ -f generated/test-cases.sh ]] && source generated/test-cases.sh`
- Script 0: read `generated/service-catalog.json` `envVars[].generate` to auto-write platform.conf entries for new services

## A7. Deployment models

### A7.1 Multi-Cluster Control Plane (Operator's own HA — Gate 6)

```
Route 53 (health-checked GeoDNS)
    └── AWS ALB (multi-AZ, SSL termination)
         ├── web container (us-east-1a)
         ├── web container (us-east-1b)
         └── web container (eu-west-1)

Shared state:
  Aurora PostgreSQL Multi-AZ    — replaces /mnt/portal/control-plane-db
  ElastiCache Redis              — distributed job dispatch lock
  EFS mount                      — portal templates, generated catalog, audit staging
  S3                             — audit log archive, SDK artifacts
```

Sessions are already Postgres-backed — zero code change for session clustering. Only
addition needed: Redis distributed lock in `lib/job-runner.js` to prevent two instances
dispatching the same job.

### A7.2 Self-Hosted Licensing (Gate 5)

```
License states:
  active      Full operation
  grace       Full operation, daily warning banner (7-day window)
  suspended   No new deploys, no new tenants. Existing stacks run.
  restricted  Read-only. No deploys, no config changes.
  revoked     Maintenance mode. Data export only.

Heartbeat: customer control plane → api.datasquiz.com/v1/licensing/heartbeat (hourly)
Response carries: license status + tenantRevocations[] + platformUpdate{}
Offline tolerance: 72h cached status before restricted mode

New table: platform_license
  id, license_key_prefix, license_status, license_expires_at,
  entitlements_json, last_validated_at, offline_grace_until, node_fingerprint

Entitlements (from licensing server):
  maxTenants, maxNodes, maxApiKeys, allowedPlans, features{byok, multiCluster, agentMesh}
```

Remote revocation flow (even for self-hosted):
1. Datasquiz marks license `suspended` in licensing API
2. Customer control plane heartbeat receives `status: suspended`
3. Platform updates `platform_license`, middleware blocks new deploy/register
4. Existing tenant stacks continue running
5. After 7 days non-payment → `restricted`. After 30 days → `revoked`

## A8. Tenant isolation model & BYOK (Gates 2-3)

### A8.1 Three EBS tiers

```
Tier 0 — Control Plane EBS  (/mnt/portal)
  Owner: Platform operator
  Contains: control-plane-db, Caddy certs, portal templates
  Protected by: PORTAL_EBS_DEVICE invariant ✓

Tier 1 — AI Stack EBS  (/mnt/{tenant})
  Owner: Super-admin tenant
  Contains: LiteLLM, Ollama models, Qdrant shared, Redis, Postgres, compose configs
  Isolation: EBS device exclusivity, assertEbsDeviceNotInUseByAnotherTenant ✓

Tier 2 — Agent & Comms EBS  (/mnt/{tenant}/agent)  [Gate 2 — NOT YET BUILT]
  Owner: TENANT — not the platform
  Contains: Zep memory, Letta state, Hermes message history,
            N8N credential store, per-tenant Qdrant collection data
  Current gap: all on Tier 1, operator-readable at filesystem level
```

**Current isolation violations (to be fixed in Gates 2-3):**
- Hermes: one instance per node, all tenants share one data directory
- Zep + Letta: use super-tenant Postgres — all agent memories in same DB
- N8N encryption key stored in plaintext in platform.conf on Tier 1 EBS
- Shared tenant Docker containers on same bridge network

### A8.2 BYOK — Customer-Held Decryption Key (Gate 3)

```
Tenant provides: AWS KMS Customer Master Key ARN (or Vault Transit key)

At EBS provisioning:
  aws ec2 create-volume --encrypted --kms-key-id {tenant-cmk-arn}
  → EBS encrypted at AWS layer with tenant CMK

At application layer (Tier 2 services):
  Before write to Zep/Letta/Qdrant/N8N:
    ciphertext = encrypt(data, tenantKey)  → store ciphertext
  Platform stores ciphertext only. Never holds the key.

Tenant exit: revoke CMK → data permanently unreadable = true deletion

New schema columns: customer_kms_key_arn, customer_kms_provider on tenants
New lib/repository.js: encryptForTenant(tenantId, data) / decryptForTenant() — pluggable
```

**Status (2026-06-15): ✅ Complete.** `encryptForTenant`/`decryptForTenant`/`getTenantCryptoKey` are
implemented in `lib/repository.js` (AES-256-GCM, per-tenant key derived from `customer_kms_key_arn`
when set) and `persistManagedSecrets`/`getManagedSecrets` use them to write/read
`tenant_managed_secrets.ciphertext`. EBS-layer KMS volume provisioning (the infra half of this
gate) is unchanged/out of scope for this app-layer gate. Remaining Tier 2 isolation gap (Zep/Letta
on shared super-tenant Postgres, N8N key in `platform.conf`) is tracked under G2/G4-T3, not G3.

## A9. Monitoring & quota enforcement (Gate 7)

**Current state (brittle):** `tenant_quota_policies` defines quotas.
`tenant_usage_snapshots` stores JSON blobs. `computeQuotaUsage()` calculates utilisation.
Tenant summaries must treat missing snapshots as `metricsSource: "unavailable"` with empty
metric cards. Catalog/demo metrics are allowed in shopfront previews only; they must never
be inserted as tenant usage snapshots or rendered as live tenant telemetry.

**Target architecture:**

```
Per farm node (mandatory on super-admin, Gate 7):
  Prometheus (9090) ← scrapes all containers + cAdvisor + node-exporter
                    ← labels every metric: tenant_id, service, node_id, plan_code
  Alertmanager (9093) — alert rules:
    storage_used_bytes / quota_storage_gb > 0.8  → WARNING email
    storage_used_bytes / quota_storage_gb > 1.0  → HARD BLOCK via webhook
    proxy_requests_rate[1m] > proxy_requests_per_minute  → THROTTLE in LiteLLM
    container_restarts[5m] > 3  → SERVICE_DEGRADED event
  Loki (3100) — log aggregation per tenant_id + service
  Grafana — pre-built dashboards (tenant view / node view / operator view)

Control plane:
  POST /api/internal/quota/exceeded {tenantId, dimension, value}
    → suspends new ingest actions
    → sends quota exceeded email
    → sets quota_status = 'exceeded'
    → blocks job approval

Pre-deploy enforcement (Gate 7):
  assertQuotaHeadroom(tenantId, jobType, ebsDevice)
    reads tenant_quota_policies + last snapshot + pending allocations
    rejects with specific dimension if over limit
```

## A10. Security architecture (Gate 4, Gate 8)

### A10.1 Layer stack

| Layer | Current | Target Gate |
|-------|---------|------------|
| Secrets | Tenant secrets ✓ (`tenant_managed_secrets`, AWS Secrets Manager backend); operator `platform.conf` still plaintext | platform.conf → Secrets Manager (Gate 4-T3) |
| Transport | Bearer token HTTP | mTLS via Smallstep CA (Gate 8) |
| RBAC | Single `is_server_admin` boolean | viewer/operator/approver/admin/superadmin (Gate 8) |
| Audit | Job-level events only | HMAC-chained config-level audit trail (Gate 8) |
| Network | Shared Docker bridge | Per-tenant network + shared-infra-bridge (Gate 2) |
| Encryption at rest | `encryptForTenant`/BYOK ✓ (app layer, Gate 3 complete); EBS KMS volumes (infra layer) pending | EBS KMS volumes |
| Credential rotation | `rotate-credentials` action ✓ (writes to AWS Secrets Manager when configured) | mTLS cert rotation (Gate 8) |
| Breakglass | None | TOTP + SMS gated emergency session (Gate 8) |

### A10.2 Eight non-negotiable isolation invariants (current — enforced)

1. Script 2 exits immediately when `DEPLOYMENT_TYPE=shared` — prevents port conflicts
2. EBS device exclusivity — `assertEbsDeviceNotInUseByAnotherTenant` on every approval
3. Portal EBS always `reserved=true` — never selectable as tenant target
4. Super-tenant EBS never selectable for other tenants after first deployment
5. Container names namespaced: `ai-{tenant}-*` (single dash)
6. Shared tenant data at `/mnt/{super-tenant}/{tenant}/` — never mixed with super-tenant app data
7. Script 1 skips `configure_docker_dataroot` for shared tenants
8. Script 0 wipes only `BASE_DIR` — never `/mnt/portal` or super-tenant EBS

## A11. Corporate API generation (Gate 12)

### A11.1 Existing surface

```
/api/tenant/:id/v1/chat/completions  → proxied to tenant LiteLLM (OpenAI-compatible) ✓
/api/tenant/:id/v1/models            → proxied ✓
/api/tenant/:id/v1/completions       → proxied ✓
/api/tenant/:id/v1/embeddings        → proxied ✓
/api/docs                            → Swagger UI with OpenAPI 3.0 spec ✓
tenant_api_keys                      → dqk_ prefix, scopes_json, requireScope() ✓
```

### A11.2 Method gateway, webhooks, relay, SDK

```
Agent gateway:
  POST /api/tenant/:id/v1/agents/:agentId/chat     ← stateful, proxied to Letta
  GET  /api/tenant/:id/v1/agents                   ← list Letta agents

Knowledge gateway:
  POST /api/tenant/:id/v1/knowledge/:col/search    ← proxied to Qdrant
  POST /api/tenant/:id/v1/knowledge/:col/upsert

Workflow gateway:
  POST /api/tenant/:id/v1/workflows/:id/run        ← trigger N8N webhook
  GET  /api/tenant/:id/v1/workflows/:id/status/:runId

Method gateway (composable business methods):
  POST /api/tenant/:id/v1/methods/:id              ← orchestrates pipeline steps
  GET  /api/tenant/:id/v1/methods                  ← list with schemas
```

A **method** is a named, versioned, composable AI capability. Internal steps (Qdrant +
LiteLLM + N8N) hidden from caller. Caller sees: named endpoint + typed input/output schema
+ scoped API key.

```
table tenant_methods
  id, tenantId, name, version, description, definition{type, steps[]},
  inputSchema, outputSchema, authScope, maxConcurrency, timeoutMs, status
  status: draft | published | deprecated
```

**Webhook push events:**

```
tenant_webhooks table: url, secret (HMAC key), events[], filter
Platform delivers: HMAC-SHA256 signed POST to corporate endpoint
Events: workflow.completed, agent.task.done, method.result.ready,
        quota.warning, process.approval.required, service.degraded

process.approval.required: BPM human-in-loop gate pushes to corporate
  endpoint (Teams/Slack/SAP inbox). Approver acts. Platform resumes. Zero UI needed.
```

**Corporate network relay:**

```
datasquiz-relay (Docker ~50MB, runs inside corporate network):
  Opens ONE outbound WebSocket to api.datasquiz.com/v1/relay
  Token: dqr_... relay token (new type, non-expiring, rotatable)
  Corporate systems call: http://localhost:4443/{same API paths}
  Works behind any corporate firewall. Zero inbound ports.
```

**Per-tenant SDK:**

```
GET /api/tenant/:id/openapi.json         → branded OpenAPI 3.0 spec (methods + agents only)
GET /api/tenant/:id/sdk?lang=python      → auto-generated SDK via openapi-generator-cli
GET /api/tenant/:id/sdk?lang=typescript
```

## A12. Service Lab — fast service integration (Gate 10)

**Problem:** Integrating a new AI service requires editing 5 files across 2 repos. Takes
days. Stacks evolve weekly.

**Discovery to deployed in < 1 hour:**

```
Step 1 — Discovery
  Input: Docker image name + source URL (GitHub/DockerHub)
  Platform:
    docker inspect {image} → parse ENV, EXPOSE, VOLUME
    Fetch README from source URL
    LiteLLM call → generates service-registry.js entry JSON

Step 2 — Review & Configure
  Operator sees: draft service name, port, wizard fields, compose snippet
  Port conflict guard: rejects if hostPort already registered
  "Validate": spins up service in sandbox on test node

Step 3 — Publish
  Writes to: /mnt/portal/generated/service-catalog.json
  Catalog hot-reloads: immediately in wizard (no restart)
  compose-fragment: written to generated/compose-fragments/{service}.yml
  Script 2: sources all compose-fragments/ at deploy time
  test-case: written to generated/test-cases.sh
  Script 4: sources generated/test-cases.sh at test time
```

**LiteLLM service discovery prompt** outputs JSON matching the service-registry schema:
`serviceKey, selectorName, displayName, category, tier, port, hostPort (auto-assigned),
healthEndpoint, dataVolume, requiredEnvVars[], optionalEnvVars{}, wizardFields[],
compatiblePlans[], caddyRoute, composeTemplate`. Validated against schema before saving.
Port conflict checked against all registered `hostPort` values.

## A13. Use case generator → executable BPM (Gate 11)

```
Phase 1 (existing): Pattern-matching → platform.conf JSON ✓

Phase 2 (Gate 11): LLM-assisted workflow generation
  POST /api/tenant/:id/use-cases/generate
    → calls tenant's LiteLLM (litellm_proxy_url from platform_super_admins)
    → system prompt engineers N8N workflow JSON
    → returns workflowArtifact { engine: "n8n"|"flowise"|"dify", json: {...} }
    → stored in tenant_config_templates.artifact_json

Phase 3: import-workflow action
  POST /api/tenant/:id/v1/workflows/:id/run (new)
    → POSTs to N8N /api/v1/workflows (import JSON)
    → POSTs to N8N /api/v1/workflows/:id/activate
    → tracked in tenant_processes table

Phase 4: Living process
  BPM process runs → collects outcomes → feeds back to Letta agent
  Agent proposes improvements → operator approves → new version
```

New schema: `tenant_methods`, `tenant_processes`, `artifact_json` column on
`tenant_config_templates`.

`lib/use-cases.js` — pattern-matching, industry-specific, ROI-framed,
`buildTemplateConfig()` outputs platform.conf JSON. LLM-assisted workflow generation is
complete (Gate 11). See `docs/USECASE_COMPOSER_REVIEW.md` for the cross-repo compose API
contract.

## A14. Component map

```
Control Plane (ai.datasquiz.com)
├── server.js              Startup, license validation (Gate 5), bootstrap
├── create-app.js          API routes — being split into routes/*.js per ARCH-API-REFACTOR-01
│   ├── POST /api/admin/super-admin-nodes/invite   AI node OR Apps server bootstrap generation
│   ├── POST /api/admin/deployment-engine/nodes/:id/rebootstrap   Re-sync apps server (credential rotation)
│   └── POST /api/admin/nodes/sync-scripts         Git pull on all active AI nodes
├── routes/                ARCH-API-REFACTOR-01 extracted route modules (registerXRoutes(app, ctx))
├── app.js                 ~13k lines SSR UI
│   └── Infrastructure panel → three-pane layout:
│       ├── Control Plane — local bridge + inline agent setup
│       ├── AI Tenants    — AI node grid + pending activation + inline quick-link
│       └── Linked Servers — app-node cards with Re-bootstrap + Revoke
├── lib/
│   ├── schema.js          Idempotent DB migrations
│   │   └── deployment_nodes: server_type, proxyllm_endpoint, portal_root, apps_root,
│   │       portal_device, apps_device, clone_path, app_repo, story_repo (app-node columns)
│   ├── repository.js      All DB queries (no ORM)
│   ├── catalog.js         Plans + actions + hot-reload from generated/
│   ├── service-registry.js 31 services + port map + wizard fields
│   ├── ai-gateway-core.js Shared AI gateway core (ARCH-API-REFACTOR-01 Phase 00)
│   ├── use-cases.js       Pattern engine → config + narrative (LLM extension: Gate 11)
│   ├── job-runner.js      Dispatch (local legacy | HTTP bridge)
│   ├── platform-bridge.js Bridge communication
│   └── openapi.js         OpenAPI 3.0 spec builder
└── generated/             Hot-reload overrides (no restart needed)
    ├── service-catalog.json    Service Lab output (Gate 10)
    ├── action-catalog.json
    ├── use-cases.json
    ├── compose-fragments/      Service Lab compose blocks (Gate 10)
    └── test-cases.sh           Service Lab Script 4 tests (Gate 10)

Farm Nodes (ai.datasquiz.net, ai2.datasquiz.net, ai3.datasquiz.net, ...)
├── bridge/server.js       HTTP bridge port 8787
│   ├── POST /v1/node/git-pull         Pull AIPlatformAutomation scripts (GitHub Actions trigger)
│   ├── POST /v1/control-plane/jobs    Execute deploy jobs (Scripts 1-4)
│   └── POST /v1/control-plane/jobs    control_plane_rebuild_web / control_plane_update_web
└── scripts/ (AIPlatformAutomation)
    ├── 0-nuke.sh          Teardown + wipe (+ --mode control-plane-only: Gate 1)
    ├── 1-setup-system.sh  OS, Docker, EBS, TENANT_PREFIX
    ├── 2-deploy-services.sh  Compose generation + startup
    ├── 3-configure-services.sh  Post-deploy wiring
    └── 4-run-tests.sh     Validation — T0-T76, MUST exit 1 on FAIL

Apps Platform (apps.datasquiz.com)
├── Datasquiz_Apps_AI/server.js   Node.js marketplace (port 4177, Docker)
│   ├── POST /api/manage/catalog/refresh    GitHub webhook → git pull + rescan
│   ├── POST /api/manage/nodes/:id/set-proxyllm-key   ProxyLLM AI pairing (post-deploy)
│   └── POST /api/node/register / heartbeat  Registration and health reporting
├── scripts/bootstrap-app-marketplace.sh   Full bring-up: EBS mount, repo clone, npm, systemd
└── /mnt/apps/APPSPlatformAutomation/      App monorepo (APPSPlatformAutomation)

Licensing Service (api.datasquiz.com — Gate 5)
├── POST /v1/licensing/validate    Key → status + entitlements
├── POST /v1/licensing/heartbeat   Periodic + push revocations
└── POST /v1/licensing/activate    New key activation
```

## A15. Port contract (RESOLVED 2026-07-15 — PORT-CONTRACT-01)

The former "known port conflicts" here (OpenWebUI+Code Server on 8080; Dify+Flowise+Grafana+
Plane on 3000) were a **Web-side phantom**: the validator computed collisions from container
ports, while host bindings are auto-allocated by Script 2 `allocate_host_port` (walks to the
next free port, persists to `config/port-allocations`). Any service mix deploys.

Contract now enforced by `lib/service-registry.js` + `lib/service-port-validation.js` + gate
`test/lib-service-port-validation.test.js`:
- `svc.port` = container port (Caddy routing truth, fixed by image — never change to dodge a
  host collision);
- `svc.hostPort` = preferred host default, mirroring Script 2; wizard `*_PORT` placeholders
  show this value;
- validation surfaces ONLY two services explicitly pinned to the same host port by the
  operator; defaults never block Save or deploy.

Full audit + evidence: `docs/STACK_DEPLOYMENT_CONTRACT_AUDIT_2026-07-15.md`. Service Lab
(Gate 10) `hostPort` uniqueness remains the doctrine for NEW service registration.

---

# PART B — Cross-Repo Canonical Flows & Invariants

## B1. Canonical user flows

**Flow 1 — Operator adds a new GPU AI node:**
```
1. ai.datasquiz.com/shopfront → Register (rootDomain=ai2.datasquiz.net, dedicated, Enterprise)
   → tenant_id derived from rootDomain label (ai2)
   → unique admin email required per node (e.g. ai2@datasquiz.net)
2. Email verification → payment → dashboard opens on Bootstrap Server tab
3. Dashboard → "Generate bootstrap command" → one-shot dqinv_ token
4. SSH to GPU EC2:  sudo bash scripts/0-complete-cleanup.sh --bootstrap --token dqinv_<token>
5. Bridge heartbeat → Setup tab unlocks
6. Configure wizard → Save & Request Deploy
7. Operator approves in /manage → Scripts 1-4 run on GPU node → T0-T76 pass
8. /manage → Infrastructure → AI Tenants → "⭐ Set as Default" to enable shared hosting
9. Optional: "⭐ Set as Apps default" on a low-tier node (e.g. ai3) for marketplace cost routing — independent of shared default
```

**Flow 2 — Customer deploys a shared AI stack:**
```
1. shopfront → On-demand (requires default AI node to be set)
2. Register → verify email → pay → dashboard opens
3. Dashboard shows shared config wizard (LiteLLM/Qdrant/Ollama inherited from super-tenant)
4. Configure services (OpenWebUI, code-server, rclone optional)
5. Save → operator approves → Script 3 starts tenant containers on super-tenant EBS
6. Dashboard → deployed state → {tenant}.ai2.datasquiz.net
```

**Flow 3 — Customer buys and uses a marketplace app:**
```
1. apps.datasquiz.com → browse catalog → click app → Play Store listing sheet preview (static demo API, no iframe)
2. Add to cart → checkout (email + account name)
3. Email link → set password → log in
4. {tenant}.apps.datasquiz.net → app portal → use app
5. App generates content via POST /api/stories:
   → gatewayStory() → Web /api/apps/v1 → round-robin AI pool → LiteLLM → response
   → fallback: linkedNodeStory() → direct ProxyLLM
   → fallback: standaloneProviderStory() → Groq/Gemini/OpenRouter
   → if all fail: 503 (never localStory() in linked-node mode)
```

**Flow 4 — Operator deploys apps server as Linked Server:**
```
1. /manage → Infrastructure → New Server → Apps server → fill storage paths → Generate command
2. SSH to apps EC2: sudo bash scripts/0-complete-cleanup.sh --bootstrap --token dqinv_<token>
3. Bridge heartbeat → appears in Linked Servers pane
4. Linked Servers → set ProxyLLM key via set-proxyllm-key API
5. GitHub push to APPSPlatformAutomation → catalog-refresh.yml → POST /api/manage/catalog/refresh
6. /manage → Apps → activate new app → live in shopfront within ~60s
```

**Flow 4b — Redeploy apps marketplace after code change (API-first, no SSH):**
```
Trigger:  Web AI Linked Servers pane → "Pull & restart" button (or POST /api/admin/deployment-engine/nodes/<nodeId>/redeploy-marketplace)
Flow:
  Web AI create-app.js
    → POST http://apps.datasquiz.net:8787/v1/control-plane/jobs   (Authorization: Bearer {PLATFORM_API_TOKEN})
    → body: { jobType: "redeploy_marketplace" }

  Apps bridge (bridge/server.js — runs on HOST as datasquiz-platform-bridge systemd service)
    → classifies redeploy_marketplace as a control-plane job (no tenantId required)
    → bypasses storageReady EBS guard (apps server has no EBS mount)
    → runs: bash scripts/redeploy-marketplace.sh

  redeploy-marketplace.sh (on host, with Docker socket)
    → git pull origin main (ssh -i ~/.ssh/github_datasquiz)
    → docker compose build --no-cache marketplace
    → docker compose up -d --no-deps --force-recreate marketplace

  Marketplace container starts, hits /api/health/ready gate, bridge reports success.
```

**Key architecture invariants for apps server redeploy:**
- Container CANNOT self-rebuild — it has no Docker socket and no git credentials.
  All rebuilds must be dispatched to the BRIDGE running on the HOST.
- Bridge `isControlPlaneJob` must include `redeploy_marketplace` or `dispatchJob` requires tenantId.
- Bridge `storageReady` guard must be skipped for `redeploy_marketplace` (apps server uses no EBS).
- Machine-to-machine auth: Web AI sends `Authorization: Bearer {PLATFORM_API_TOKEN}` to bridge;
  apps marketplace accepts the same token via `x-platform-token` header for direct calls.
- CSS load order in `index.html`: `/framework/styles.css` (tokens from Web AI) → `./styles.css`
  (full marketplace layout) → `./styles.app.css` (extensions). All three must be present.

**Flow 4c — Routine re-bootstrap after code gap / fresh EC2:**
```
Same as Flow 4 step 2: re-run the bootstrap script with a fresh invite token.
The bootstrap script handles: git clone, docker build, service registration, heartbeat.
SSH key ~/.ssh/github_datasquiz must be in the SSH agent before running.
```

**Flow 4d — Apps /manage infrastructure bootstrap (API-first, no DevTools):**
```
Operator goal: configure apps.datasquiz.com → ai.datasquiz.com control-plane admin actions,
linked-server status, and AI pool discovery entirely via documented APIs.

1. Admin login (session cookie):
   POST https://apps.datasquiz.com/api/manage/login
   { "username": "admin", "password": "…" }

2. Set control-plane admin token (choose one source):
   • CONTROL_PLANE_AUTH_KEY from ai.datasquiz.com platform.conf (dqcp_…)
   • githubSyncKey from GET https://ai.datasquiz.com/api/admin/github-config
     (Authorization: Bearer dqcp_… — API-first, no browser DevTools)
   POST https://apps.datasquiz.com/api/manage/actions/set-control-plane-token
   { "token": "dqcp_…" }

   Env alternative (containers): DATASQUIZ_CONTROL_PLANE_ADMIN_TOKEN=dqcp_…

3. Verify operator posture:
   GET https://apps.datasquiz.com/api/manage/actions/status
   GET https://apps.datasquiz.com/api/manage/linked-servers

4. Discover AI pool nodes:
   GET https://apps.datasquiz.com/api/manage/ai-pool

5. Connect selected node (gateway token first; ProxyLLM key optional migration fallback):
   POST https://apps.datasquiz.com/api/manage/ai-pool/connect
   { "tenantSlug": "ai3", "nodeApiToken": "dqna_...", "modelTier": "low", "routingStrategy": "balanced" }

   Apps generation must resolve model tags from app preference, then the selected linked
   node, before platform defaults; placeholder values such as `local` must never be sent
   to the Web gateway.

6. Control-plane ops (ping / sync / rebuild):
   POST https://apps.datasquiz.com/api/manage/actions/control-plane-rebuild
   { "action": "ping" | "sync" | "update-web" | "rebuild-web" | "redeploy" }

UI (/manage → AI Pool/Routing) is a thin client over these endpoints — status pills must
reflect API responses; errors must surface instead of infinite Loading/Discovering states.
```

**Flow 5 — Family joins Datasquiz Learn (live, LEARN-JOIN-01):**
```
1. learn.datasquiz.com → guardian registers own account → verifies email
2. Guardian grants learning-data consent (POST /api/household/consent or the portal's
   consent-then-retry flow — add-profile catches guardian_consent_required and walks the
   guardian through granting consent before retrying, never a dead-end error)
3. Guardian creates a child profile: ageBand only — never a date of birth
4. Guardian issues a child-scoped session (POST /api/family/child-session) — a distinct
   cookie from the guardian's own session
5. Child launches an entitled kids/family app; the server blocks the child-scoped cookie
   from every /api/billing/* and /api/cart* route (403 child_scope_blocked) even if the
   guardian's cookie is also present in the same browser
6. Child sees the foundation-band kids shell: choose-by-icon tiles, spoken labels, XP/streak
   header, one-tap launch into today's curriculum activity (LEARN-PROG-01 auto-enrolls into
   the pilot course on first Today view)
7. Guardian sees the exact parent report (LEARN-REPORT-01) in the portal and the weekly
   digest (ENG-RET-01) — never a fabricated metric; insufficient_data is stated honestly
   when there is not yet enough evidence
```

## B1a. Apps AI routing fallback & catalog refresh (detail)

**AI routing fallback priority chain** (story generation, app generation, app refactor —
all Apps AI features use this same chain):

```
1. gateway     → nodeApiToken set + Web /api/apps/v1 accessible
                  → Web round-robins healthy AI nodes
                  → public LiteLLM URL when present, otherwise AI bridge litellm-proxy with node platform token
2. direct-node → proxyllmKey set + node proxyllmEndpoint accessible (migration only)
                  → apps server calls node LiteLLM directly
3. standalone  → all pool paths failed + standalone.enabled
                  → Gemini / Groq / OpenAI / Anthropic external provider
4. unavailable → no provider → 503 (dev only: local mock stub)
```

Response always includes a `source` field: `"datasquiz-gateway"` |
`"linked-node:direct"` | `"standalone:<provider>"`. Operator configures fallback in
`/manage → AI Pool → Standalone` (provider, key reference, model alias — keys never
returned by API).

Operational note: every stream must keep a non-GPU path. If an external LLM is configured,
treat that provider as an offline AI node until its tokens are exhausted, then fall back to
static curated examples until a GPU/CPU node or refreshed provider tokens are available. If a
GPU is part of the linked node, use that fallback path in production mode.

**Public AI pool discovery** — `GET https://ai.datasquiz.com/api/public/infrastructure/nodes`
(no auth, sanitized):
```json
{ "nodes": [ { "name": "ai2", "tenantSlug": "datasquiz", "region": "ap-southeast-2",
  "gpuEnabled": true, "isDefault": false, "apiEndpoint": "http://ai2.datasquiz.net:8787",
  "litellmProxyUrl": "http://ai2.datasquiz.net:4000/v1", "maxSharedTenants": 50,
  "lastHeartbeatAt": "..." } ] }
```
`litellmProxyUrl` is preferred only when the node deliberately exposes a public LiteLLM URL.
If absent, Web routes through the authenticated AI bridge LiteLLM proxy. Apps direct-node
ProxyLLM keys remain migration fallback only.

**Catalog refresh automation** (GitHub Actions on `apps/**` push to APPSPlatformAutomation):
```
PR merged → catalog-refresh.yml fires
  → POST https://apps.datasquiz.com/api/manage/catalog/refresh
       Header: X-Catalog-Secret: <CATALOG_REFRESH_SECRET>
  → git pull --ff-only /mnt/apps/APPSPlatformAutomation
  → rescan apps/*/datasquiz-app.json → new app in /manage → Marketplace within ~60s
```
Required GitHub secrets (apps monorepo): `CATALOG_REFRESH_SECRET` (from apps server `.env`),
`APPS_SERVER_URL` (variable, `https://apps.datasquiz.com`).

## B2. Never-violate invariants (all 5 repos)

### Datasquiz_Web_AI (Control Plane)

| # | Rule | Why |
|---|------|-----|
| 1.1 | Zero hardcoding: ports, service names, container prefixes use `lib/container.js` + `lib/service-registry.js` | `containerName(tenantId, svc)` / `containerUrl()` — double-dash bug history |
| 1.2 | Validate service existence before proxying via `resolveRuntimeServiceUrl()` | Any service can be absent |
| 1.3 | All persistent data under `/mnt/<tenant>/` or `/mnt/portal/` only | EBS isolation — never `/var/lib/docker` or `/tmp` for tenant data |
| 1.4 | AI images + tenant stacks on AI server EBS; control plane is lightweight web server only | Portal EBS = Postgres + web container only |
| 1.5 | All tenant files + containers run as PUID:PGID (non-root); 4 sudoers helpers only. The Web control-plane image runs as `appuser` (`1001:1001` on the authority host), and `docker-compose.yml` must not override that runtime UID:GID. | No `chown root` tenant dirs; mismatched Web runtime UIDs regress `/mnt/portal/tenants/*/metadata.json` writes during payment/access-link flows |
| 1.6 | Every service runs in Docker; bridge is ONLY non-Docker service | Fully dockerized — no systemd for tenant workloads |
| 1.7 | API-first: all ops (deploy, wipe, restart, rebuild) via control plane API or authority helper | SSH = transport/recovery only; never the product behavior |
| 1.8 | Container naming: `ai-<tenantId>-<service>` single dash; strip trailing dash from PLATFORM_PREFIX | `ai-datasquiz-litellm` ✓ · `ai--datasquiz` ✗ |
| 1.9 | Shared inherited services use super-tenant prefix (`ai-datasquiz-litellm` for acme's LiteLLM) | `resolveRuntimeServiceUrl()` handles automatically |
| 1.10 | Bootstrap command NEVER in registration response; only via dashboard after email+payment | Token via email only |
| 1.11 | Postgres bind mount ALWAYS `/mnt/portal/control-plane-db`; NEVER named Docker volume | Survives all container restarts |
| 1.12 | Secrets in `platform.conf` ONLY; never inline in `docker-compose.yml` | git-ignored |
| 1.13 | Web deploy via `POST /api/admin/server/redeploy-web` with `confirmText: "REDEPLOY WEB"`; host-side `scripts/restart-web.sh` builds with host repo as context and verifies authenticated `/api/internal/health/ready.gitSha` matches `HEAD` | `POST /api/admin/control-plane/redeploy` does NOT ship new code — runs inside the container against its own stale `/app` (2026-06-15 incident, `docs/LOOPS.md`) |
| 1.14 | Bridge restart: API first; `systemctl restart datasquiz-platform-bridge` = break-glass only | |
| 1.15 | No raw secrets in API responses; `safeNode()` strips all credentials | proxyllmKey / nodeApiToken / platformApiToken never exposed |
| 1.16 | EBS device exclusivity — one device per tenant; `assertEbsDeviceNotInUseByAnotherTenant` on approval | |
| 1.17 | Local-bridge PSA excluded from `getDefaultSuperAdmin` + `getAvailableSharedHosts` | host.docker.internal / 172.17.0.x / 127.0.0.1 patterns excluded |
| 1.18 | Public readiness uses exact `PublicReadinessV1` body `{ok,status,checkedAt}` with no build metadata in body or headers; node/check/tenant detail and `gitSha` are available only from authenticated `/api/internal/health/ready` | Public health must not serialize database rows, internal endpoints, or deployment fingerprints |

### AIPlatformAutomation (AI Execution Layer)

| # | Rule | Why |
|---|------|-----|
| 2.1 | All tenant data under `/mnt/<tenant>/` (dedicated) or `/mnt/<super>/<tenant>/` (shared) | Docker data-root = `${DATA_DIR}/docker` |
| 2.2 | Containerd root MUST be on EBS: configure BOTH `daemon.json` AND `/etc/containerd/config.toml` | Restart containerd BEFORE Docker |
| 2.3 | Container naming: `ai-<tenantId>-<service>`; PLATFORM_PREFIX never has trailing dash | `PLATFORM_PREFIX="${PLATFORM_PREFIX%-}"` everywhere |
| 2.4 | `DQ_STAGE` markers mandatory for shared tenants in Scripts 2 & 3 | Without markers: stuck in `deploying` indefinitely |
| 2.5 | T0 hard-fail when TENANT_ID mismatch; no downstream tests run | JSON exit 1 |
| 2.6 | ProxyLLM/LiteLLM is central hub on every node; all AI traffic through it | Never call OpenAI/Ollama directly from tenant code |

### Datasquiz_Apps_AI (Apps Platform)

| # | Rule | Why |
|---|------|-----|
| 3.1 | No persistent app repo under `/home/jglaine`; apps live in `/mnt/apps/APPSPlatformAutomation` | Apps EBS — never format |
| 3.2 | No browser-visible secrets; `safeNode()` on all node API responses | `proxyllmKeyConfigured: Boolean` flag only |
| 3.3 | Catalog refresh event-driven — GitHub Actions fires on `apps/**` push | No manual catalog updates |
| 3.4 | App code NEVER calls AI providers — all routing via `POST /api/stories` server-side | Browser never receives raw keys |
| 3.5 | Static assets correct cache-control: `.js`/`.css` = `no-cache`; HTML = `no-store` | Stale browser JS crashes app init |
| 3.6 | DOM `insertBefore` must use direct parent: `ref.parentNode.insertBefore(node, ref)` | Silently crashes `bindManageEvents()` |
| 3.7 | Routing contract: gateway → linkedNode → standalone → 503 | NEVER call `localStory()` in linked-node mode |
| 3.8 | Framework CSS: `index.html` loads `/framework/styles.css` → proxied from Web AI `/api/public/framework/styles.css`; local fallback via `X-Framework-Source: local-fallback` | One source of truth for `/manage` UI; Apps never edits Web framework CSS |

#### Shared manage UX contract

**Web `/manage` is the source of truth.** Apps `/manage` must reuse the same class
vocabulary and DOM shape; Apps extends only with marketplace-specific panels (catalog, app
runtime, linked-server routing). Do not invent parallel class names or restyle framework
tokens locally.

| Class | Purpose |
|-------|---------|
| `manage-unified-shell` | Root wrapper for unified manage/dashboard layout |
| `manage-tabs` | Tab bar container grouping manage panel switches |
| `tab-btn` | Individual tab button (`.active`, `.tab-btn-urgent` modifiers) |
| `metric-grid` | Responsive grid row for KPI tiles |
| `metric-card` | Single KPI / metric summary tile |
| `access-card` | Access, roles, or permission summary card |
| `infra-node-card` | Infrastructure / linked-server node status card |
| `manage-command-centre` | Mission-control header strip (overview actions) |
| `manage-risk-strip` | Urgent issues / risk summary strip |
| `advc-section` | Advanced config section (collapsible via `<details>`) |
| `status-pill` | Colored status badge (`.ok`, `.warn`, `.danger`, etc.) |
| `mini-btn` | Compact secondary action button |

Optional machine-readable manifest: `GET /api/public/framework/components.js` (JSON class
list + one-line purpose; no auth, no secrets).

### APPSPlatformAutomation (App Library)

| # | Rule | Why |
|---|------|-----|
| 4.1 | Every app: `base.css` → `voice.js` → `visuals.js` → `personalization.js` → `shell.js` → `app.js defer` | No defer on shared modules |
| 4.2 | `targetAudience`, `modelSizeClass`, `enableVoice`, `enableVisuals`, `contentRating`, `previewScenarios` mandatory | CI: `scripts/test-apps.js` enforces all |
| 4.3 | `enableVoice: true` → import `/shared/voice.js` synchronously AND reference `DatasquizVoice` in code | CI assertion |
| 4.4 | FakeAI Trainer is flagship reference; must prove all APP-FRAME capabilities | Voice, visuals, personalization, fallback bank |

### Datasquiz_LearnPlatform (Learn Deployment Vehicle)

| # | Rule | Why |
|---|------|-----|
| 5.1 | Never fork the engine — Learn behavior changes are `Datasquiz_Apps_AI` engine changes with tests, gated by the engine's `npm test` | Learn and Apps must share one codebase and one behavior (LEARN-MODE-01/02); a fork guarantees drift |
| 5.2 | This repo owns bootstrap, redeploy, env contract, and the runbook only — zero application code | Keeps the "one engine, host-aware" invariant mechanically true, not just documented |
| 5.3 | Storage follows the app-node contract: `/mnt/portal` + `/mnt/apps`, zero-root runtime, Script-0 `dqinv_` bootstrap | Same registration path as apps.datasquiz.com — no special-cased infrastructure |

---

# PART C — Web Control Plane Operational Architecture

## C1. Target Architecture

Two git repos, three server tiers:

| Repo | Role | Entry point |
|---|---|---|
| `Datasquiz_Web_AI` | Control plane (web, DB, Caddy) | `create-app.js` → Express |
| `AIPlatformAutomation` | Deployment engine (bridge + scripts) | `bridge/server.js` → HTTP |

```
ai.datasquiz.com (T3.micro — control plane)
├── Shopfront + /manage operator console
├── Postgres /mnt/portal (control plane DB — portal EBS, never wiped)
└── Bridge (systemd :8787) — handles control_plane_rebuild_web, git-pull

        ↓ API dispatch via Bridge ↓

ai.datasquiz.net (G5.xlarge — Node 1, ai2 primary)
├── EBS /mnt/tenant1 (super-tenant datasquiz — Docker data-root, all ai-datasquiz-* containers)
├── EBS /mnt/tenant2 (shared tenant — e.g. acme, per-tenant isolated containers)
├── ProxyLLM API (ai-datasquiz-litellm :4000) ← ALL services route through this
├── VectorDB (ai-datasquiz-qdrant :6333)
├── Local LLMs (ai-datasquiz-ollama :11434)
└── Gateway → cloud providers (OpenAI, DeepSeek, Anthropic, Claude)

ai2.datasquiz.net (G4DN.xlarge — Node 2)
├── EBS /mnt/tenant1, /mnt/tenant2 (northwind), /mnt/tenant3 (johndoe)
├── ProxyLLM API (ai-datasquiz-litellm :4000) ← own LiteLLM instance per node
├── VectorDB (Qdrant), Local LLMs (Ollama)
├── rsync — data sync between nodes
└── Gateway → cloud providers (shared via Gateway Load Balancer)

Gateway Load Balancer (planned):
└── Balances compute between linked tenants across Node 1 ↔ Node 2
```

**ProxyLLM (LiteLLM) is the central integration hub on each node.** Every service that
needs AI (OpenWebUI, AnythingLLM, OpenClaw, LibreChat, Continue.dev, Hermes, rclone
ingestion) calls `http://ai-{tenant}-litellm:4000`. Never hardcode OpenAI/Ollama endpoints
directly in service config — always route via LiteLLM.

### Control Plane Containers (always expected on ai.datasquiz.com)

| Container | Port | Role |
|---|---|---|
| `datasquiz-web-ai` | host:8083→3000 | Control plane web app |
| `datasquiz-web-ai-postgres` | internal | Control plane DB |
| `datasquiz-web-ai-caddy` | 80/443 | Reverse proxy for all domains |

### Platform Bridge
- Runs as `systemd` service: `datasquiz-platform-bridge` — survives reboot
- Port: 8787 (private bind on the Docker gateway/loopback path; reachable from containers via `host.docker.internal:8787`)
- Restart: `systemctl restart datasquiz-platform-bridge`
- Bridge is the ONLY component that runs host-level commands (docker, EBS, filesystem)

### Domain Layout

| Domain | Serves |
|---|---|
| `ai.datasquiz.com` | Shopfront (registration, billing, package selection) |
| `ai.datasquiz.net` | Node 1 super-tenant dashboard + admin `/manage` |
| `ai2.datasquiz.net` | Node 2 super-tenant dashboard + admin `/manage` |
| `acme.ai.datasquiz.net` | Shared tenant `acme` dashboard (on Node 1) |
| `northwind.ai2.datasquiz.net` | Shared tenant `northwind` dashboard (on Node 2) |
| `{svc}.{tenant}.{node-domain}` | Tenant service subdomains (all TLS via Let's Encrypt) |

### EBS Partition Map (Invariant — never break this)

| Device | Mount | What lives here | Wipeable? |
|---|---|---|---|
| `/dev/nvme0n1` | `/` | OS, system packages | Never |
| `/dev/nvme2n1` | `/mnt/portal` | **Portal files only**: Caddy-served tenant portal files, TLS certs, control-plane postgres data, portal templates | Never |
| `/dev/nvme1n1` | `/mnt/datasquiz` | **Entire super-tenant application**: Docker data-root, all AI service containers, Ollama models, service data | Yes — full format+unmount |
| `/dev/nvme3n1+` | `/mnt/{tenant}` | **Entire shared-tenant application**: AI service containers, service data | Yes — full format+unmount |

### Portal EBS (`/mnt/portal`) — small volume, Caddy infrastructure only

**What belongs here** (small, permanent):
- Caddy config and TLS certificates → served by Caddy reverse proxy
- Postgres data: `/mnt/portal/control-plane-db` → bind-mounted into control-plane postgres container
- Portal templates: `/mnt/portal/tenants/{id}/templates/` → configuration templates for tenant deployments

**What does NOT belong here**:
- Docker data-root — Docker images and layer data are large (15-50GB) and belong on the tenant EBS
- AI service data — belongs on the tenant EBS
- Ollama models — belong on the tenant EBS

Portal EBS is **intentionally small** (20GB is sufficient). It only stores config files,
certs, and the control-plane DB.

### Tenant EBS (`/mnt/{tenant}`) — large volume, entire application

**What lives here** (for the super-tenant `datasquiz`):
- Docker data-root: `/mnt/datasquiz/docker` — all Docker images and layer data
- AI service container data: per-service subdirectories (`/mnt/datasquiz/n8n`, `/mnt/datasquiz/qdrant`, etc.)
- Ollama models: `/mnt/datasquiz/ollama`
- Platform config: `/mnt/datasquiz/config/platform.conf`
- Docker Compose files: `/mnt/datasquiz/config/docker-compose.yml`

**Wipe behaviour** (Script 0):
- Stop all `ai-{tenant}-*` containers
- Check if Docker data-root is on THIS EBS → if yes, stop Docker daemon too
- Format and unmount the EBS
- For **shared-tenant wipe** (e.g. acme on nvme3n1): Docker data-root is on the super-tenant EBS (nvme1n1) — Docker keeps running, control plane stays up ✓
- For **super-tenant wipe** (datasquiz on nvme1n1): Docker stops intentionally — control plane restarts from fresh image pulls on next deploy ✓

**No special cases**: every tenant wipe runs the same Script 0 logic.

### Control-plane data locations (what must survive any wipe)
- **Postgres data**: `/mnt/portal/control-plane-db` (portal EBS, bind-mounted, survives all tenant wipes)
- **Portal templates**: `/mnt/portal/tenants/{id}/templates/` (portal EBS)
- **TLS certs**: managed by Caddy, stored in portal EBS Docker volumes

New tenant EBS devices are assigned at approval time via the admin UI (admin selects `/dev/nvme*`).

### Critical: Docker Compose rebuild rules (read before every build)

**NEVER run `docker compose up -d web` or `docker compose up -d` without `--no-deps` when postgres is running.**

Reason: Docker Compose evaluates all service dependencies on `up -d`. If it detects a
config mismatch between the running postgres container and the compose file (e.g.
bind-mount vs named volume), it silently recreates postgres with the wrong volume —
wiping all tenant data.

**Safe rebuild pattern** (the ONLY correct way):
```bash
DOCKER_HOST=unix:///var/run/docker.sock docker compose build web
DOCKER_HOST=unix:///var/run/docker.sock docker compose up -d --no-deps web
```

`--no-deps` tells Docker Compose to bring up only the named service, never touching
running dependencies (postgres, caddy).

**Auto-bootstrap**: `server.js` calls `bootstrapAdminTenant()` on every startup. This is
idempotent — it only creates the `datasquiz` admin tenant if it doesn't exist. It never
deletes other tenants. This means a fresh postgres cluster is automatically seeded without
manual intervention.

**If postgres data is lost**: The bind mount at `/mnt/portal/control-plane-db` always
survives container restarts. If data appears missing:
1. Check: `docker inspect datasquiz-web-ai-postgres` → Mounts → must show `type: bind, source: /mnt/portal/control-plane-db`
2. If it shows `type: volume`, an orphan named volume is overriding the bind mount. Fix:
   `docker compose stop postgres && docker compose rm -f postgres && docker volume rm datasquiz_web_ai_datasquiz-web-ai-postgres-data && docker compose up -d --no-deps postgres`

---

## TENANT ISOLATION INVARIANTS (NON-NEGOTIABLE)

The following rules were established after a P0 incident on 2026-05-16 where a shared
tenant deployment took down the super-tenant's 33-container AI stack. These are
non-negotiable architectural invariants. Any change that violates them must be rejected at
code review.

1. **Script 2 MUST NOT run for shared tenants** — Script 2 exits 0 immediately after
   sourcing platform.conf when `DEPLOYMENT_TYPE=shared`. Shared tenants inherit all
   infrastructure from the super-tenant. Running Script 2's full compose generation on a
   shared Docker daemon causes port conflicts (both stacks bind `127.0.0.1:5432`,
   `127.0.0.1:6379`, `127.0.0.1:4000`) that take down all tenants on the server.

2. **EBS device exclusivity** — each `/dev/` EBS device is assigned to exactly one tenant
   in `deployment_jobs.ebs_device` and `tenant_quota_policies.ebs_volume_id`. The
   server-info endpoint cross-references the DB to mark assigned devices as
   `reserved=true`, `selectable=false`. The approval endpoint calls
   `assertEbsDeviceNotInUseByAnotherTenant` before approving any `/dev/` device.

3. **Control plane EBS is never a deployment target** — `/dev/nvme2n1` (or
   `PORTAL_EBS_DEVICE`) is always `reserved=true` in server-info. It contains Caddy config,
   postgres data, and portal templates. Formatting it destroys the entire control plane.

4. **Super-tenant EBS is never selectable for other tenants** — recorded in
   `deployment_jobs` after first deployment. `server-info` marks it as `role="assigned"`.
   The approval UI shows it as grayed out.

5. **Docker daemon is shared on the same host** — container names are namespaced by tenant
   prefix (`ai-<tenant>-*`). Port bindings on `127.0.0.1` are shared across all tenants. A
   new tenant MUST NOT bind any port already used by the super-tenant or another tenant.

6. **Shared tenant data isolation** — shared tenant data lives at
   `/mnt/<super-tenant>/<tenant>/` (host EBS mode) or `/mnt/<tenant>/` (dedicated EBS). It
   is NEVER mixed with the super-tenant's application data at `/mnt/<super-tenant>/`.

7. **Script 1 Docker data-root rule** — ONLY dedicated tenants that own their EBS
   reconfigure Docker data-root. Shared tenants ALWAYS skip `configure_docker_dataroot`.
   Changing Docker data-root restarts the Docker daemon and kills ALL running containers on
   the host.

8. **Wipe isolation** — Script 0 ONLY wipes the EBS device recorded in `BASE_DIR` for the
   target tenant. It never touches `/mnt/portal` (control plane EBS) or the super-tenant's
   EBS.

---

## C2. Tenant Types

### Dedicated Tenant (super-admin)
- Has its own EC2 + EBS. Runs FULL AI service stack.
- Identified by `is_server_admin = true` in DB.
- `datasquiz` is the only super-admin tenant. It backs the control plane.
- Dashboard at `ai.datasquiz.net`. Admin panel at `ai.datasquiz.net/manage`.

### Shared Tenant (on-demand)
- Shares the super-admin's EBS for its AI containers.
- Gets a subdomain: `{tenant_id}.ai.datasquiz.net`
- Service subdomains: `{svc}.{tenant_id}.ai.datasquiz.net`
- Linked to super-admin via `shared_hardware_node_id` FK in tenants table.
- `acme` is the active shared tenant.

---

## C3. Complete Deployment Flow

### C3a. Super-Tenant (dedicated) Deploy
```
Admin: POST /api/admin/tenants/datasquiz/templates/1/deploy
  → creates deployment_jobs row (status: pending_approval)

Admin: POST /api/admin/tenants/datasquiz/jobs/{id}/approve  (body: ebsDevice=/dev/nvme1n1)
  → applyPlatformJobUpdate → status: queued
  → executeJob → bridge POST /v1/control-plane/jobs
  → bridge builds command: EBS_DEVICE=... bash script1 datasquiz && script2 && script3 --health-check && script4
  → bridge streams output to stdout; control plane polls GET /v1/control-plane/jobs/{id}/output

Script 1: mount EBS, write platform.conf to /mnt/{tenant_id}/config/
Script 2: docker compose pull + up (starts AI service containers ai-datasquiz-*)
Script 3: health checks, configure services
Script 4: run test suite, write deployment-test-report.json

Bridge callback: POST /api/platform-bridge/jobs/{id}/callback  (status: succeeded/failed)
  → applyPlatformJobUpdate: tenant.status → deployed
  → syncServicesViaBridge: calls GET /v1/control-plane/tenants/{id}/platform-config on bridge
    → bridge reads /mnt/{tenant_id}/config/platform.conf
    → returns ENABLE_* flags
    → DB: tenant_services → active for ENABLE_X=true, inactive for ENABLE_X=false
  → refreshCaddyRoutes: writes datasquiz-services.caddy, reloads Caddy
```

### C3b. Shared Tenant (on-demand) Deploy
```
Prerequisites:
  - Super-admin tenant (datasquiz) is deployed and linked as Infrastructure Node
  - /manage → Infrastructure → Node linked + set as default
  - Shopfront shows "On-demand / Shared" option

User: Register at ai.datasquiz.com
  → email verification → payment → status: ready_to_deploy

User/Admin: Save template + Request deploy
  → POST /api/tenant/{id}/setup → creates deployment_jobs (status: pending_approval)

Admin: POST /api/admin/tenants/{id}/jobs/{id}/approve  (body: ebsDevice=/dev/nvme3n1)
  → Same bridge flow as dedicated BUT:
    - Script 2 skips Caddy (ports 80/443 already taken by control plane)
    - Containers named ai-{tenant_id}-{service}
    - Deployed on tenant-specific EBS at /mnt/{tenant_id}/

Bridge callback → service sync → Caddy refresh → service subdomains go live
```

---

## C4. Service Container Naming Convention

All tenant service containers follow: `ai-{tenant_id}-{service_key}` (**single dash
throughout**).

Source of truth: `lib/container.js` — `containerName(tenantId, svc)`. Never hardcode
inline.

Examples:
- `ai-acme-openwebui` — OpenWebUI for acme tenant
- `ai-datasquiz-litellm` — LiteLLM for datasquiz super-tenant
- `ai-acme-postgres` — Postgres for acme (internal, no web route)

Container network: `config_{tenant_id}-network` (Docker Compose project name = `config`)

Control-plane Caddy is auto-connected to tenant networks during route refresh.

---

## C5. Service Registry

`lib/service-registry.js` is the **single source of truth** for all 31 AI platform
services.

It drives every consumer automatically:
- `ENABLE_KEY_TO_SERVICE` — maps `ENABLE_*` platform.conf flags to DB `service_key` values
- `servicePortByKey` — maps service keys to container ports for Caddy route generation
- `CUSTOM_SERVICE_SELECTOR` — setup wizard picker options
- `ADVC_SERVICES` — configurator cards (config fields, hints)
- `SERVICE_CATALOG` — dashboard/setup catalog cards
- `CORE_OVERRIDE_CARDS` — core service override UI

**Adding a new service = edit ONLY `lib/service-registry.js`.** No other file needs changes.

---

## C5a. Service Integration Contract

**ProxyLLM (LiteLLM) is the mandatory AI gateway on every node.** All services that call an
LLM or embedding model MUST route through LiteLLM container DNS — never call OpenAI,
Ollama, or any provider directly.

| Service | Calls LiteLLM at | Calls Qdrant at | Notes |
|---|---|---|---|
| OpenWebUI | `http://ai-{t}-litellm:4000/v1` | `http://ai-{t}-qdrant:6333` | RAG + chat |
| AnythingLLM | `http://ai-{t}-litellm:4000` | `http://ai-{t}-qdrant:6333` | Own workspace index |
| LibreChat | `http://ai-{t}-litellm:4000/v1` | via RAG-API sidecar | |
| LibreChat RAG API | `http://ai-{t}-litellm:4000/v1` | `http://ai-{t}-qdrant:6333` | |
| OpenClaw | `http://ai-{t}-litellm:4000/v1` | — | Messaging bot |
| Hermes | `http://ai-{t}-litellm:4000/v1` | — | Shared agent gateway on infra node; must never bypass LiteLLM |
| Zep | `http://ai-{t}-litellm:4000/v1` | — | Memory |
| Continue.dev | `http://ai-{t}-litellm:4000/v1` | — | Code assistant |
| rclone ingestion (Script 3) | `http://127.0.0.1:${LITELLM_PORT}` ⚠ | `http://127.0.0.1:${QDRANT_PORT}` ⚠ | **Breaks for shared tenant container context — TODO P0** |

⚠ **Known gap**: Script 3 ingestion uses host loopback. This fails when called from inside
a shared tenant container. Fix tracked in TODO P0.

### C5b. Tenant scope and linked-node routing contract

The platform has two runtime scopes and they must stay explicit in code, UI, and tests:

- **Dedicated / super-admin tenant scope**
  - Owns the node-local shared stack: LiteLLM, Ollama, Qdrant, Hermes, Caddy, bridge.
  - Can be linked into the control plane as a candidate infrastructure node.
  - Serves as the runtime entrypoint for hosted/shared tenants assigned to that node.

- **Shared / hosted tenant scope**
  - Owns isolated tenant apps and data paths only.
  - Inherits shared infra services from the linked super-admin node.
  - Must not pretend to own tenant-local LiteLLM/Ollama/Qdrant/Hermes containers.

**Server link contract**
- `deployment_nodes` is the authoritative backend link between control plane and farm node.
- All multi-entrypoint queries must route through the stored node link and token:
  - control plane resolves node via `resolveNodeBridge()`
  - node bridge answers tenant-scoped runtime APIs
- This is the bridge primitive that future linked-node load balancing builds on. Do not
  bypass it with direct host inference or hardcoded domains.

**Required runtime-status API**
- `GET /api/admin/deployment-engine/nodes/:nodeId/tenants/:tenantId/runtime-status`
  - proxies to node bridge `GET /v1/control-plane/tenants/:tenantId/runtime-status`
  - returns ProxyLLM base, Hermes LiteLLM wiring state, OpenClaw live channel status, and `heartbeatReady`
- This API is the operator-safe replacement for SSH-based validation when checking whether
  a linked node is actually ready to receive tenant traffic.

**Vector data flow:**
- rclone sync → Script 3 embeds via LiteLLM → writes to Qdrant collection `ingestion`
- AnythingLLM → separate workspace index in Qdrant (NOT the `ingestion` collection)
- These are two independent data paths. A document ingested via rclone appears in
  LiteLLM-powered chat (OpenWebUI RAG) but NOT automatically in AnythingLLM Knowledge Base
  unless Script 3 also uploads to AnythingLLM (line ~4388 in Script 3).

---

## C6. Caddy Route Publication

Routes are stored in two files inside the Caddy container (`/etc/caddy/conf.d/`):

| File | Contents |
|---|---|
| `control-plane.caddy` | Dashboard routes: `{tenant_id}.ai.datasquiz.net → web:3000` |
| `datasquiz-services.caddy` | Service routes: `{svc}.{domain} → ai-{id}-{svc}:{port}` (active only) |

**Only `tenant_services.status = 'active'` rows generate routes.**
`planned`, `inactive`, `wiped` rows are excluded. `tenant_services.public_url` is a route
publication fact, not a prediction: planned rows keep `public_url = NULL`, and Caddy route
generation stamps `https://{svc}.{domain}` only for active routeable services that were
written into `datasquiz-services.caddy`.

Routes are refreshed automatically:
1. On bridge callback completion (deploy success or failure)
2. On `POST /api/admin/server/reload`
3. On `POST /api/admin/tenants/:id/services/sync`

Caddy connects to `config_{tenant_id}-network` during refresh so container names resolve.

### Service Port Map (canonical)

Source of truth: `lib/service-registry.js`. All 31 services are defined there.

Services with Caddy routes (`noRoute` is false):

| Service key | Container port | Subdomain prefix |
|---|---|---|
| `litellm` | 4000 | `litellm` |
| `qdrant` | 6333 | `qdrant` |
| `openwebui` | 8080 | `openwebui` |
| `librechat` | 3080 | `librechat` |
| `anythingllm` | 3001 | `anythingllm` |
| `dify` | 3000 (host default 3040) | `dify` |
| `n8n` | 5678 | `n8n` |
| `flowise` | 3000 | `flowise` |
| `code-server` | 8080 | `code-server` |
| `continue-dev` | — (custom) | `code` — reverse_proxies to `code-server:8080` |
| `prometheus` | 9090 | `prometheus` |
| `grafana` | 3000 | `grafana` |
| `searxng` | **8888** | `searxng` |
| `zep` | 8000 | `zep` |
| `letta` | 8283 | `letta` |
| `plane` | 3000 | `plane` |
| `openclaw` | 18789 | `openclaw` |
| `signalbot` | 8080 | `signalbot` |
| `authentik` | 9000 | `authentik` |
| `hermes` | 9119 | `hermes` |
| `hermes` (API) | 8642 | `hermes-api` (extra route) |

Services with NO Caddy route (`noRoute: true` — infrastructure or API-key only):

| Service key | Notes |
|---|---|
| `postgres` | Internal DB — no web route |
| `redis` | Internal cache — no web route |
| `ollama` | Internal model host — no web route |
| `bifrost` | Gateway alternative — no route currently |
| `weaviate` | Vector store alternative — no route currently |
| `chroma` | Vector store alternative — no route currently |
| `milvus` | Vector store alternative — no route currently |
| `serpapi` | API key injection only — no container |
| `bravesearch` | API key injection only — no container |

**Key routing rules:**
- SearXNG MUST use port 8888 (not 8080).
- `continue-dev` host prefix is `code` (not `continue-dev`). Routes to `code-server:8080`.
- Route generation reads only `tenant_services.status = 'active'` rows — `siteConfig.tenantBaseDomains` does NOT add routes.
- UI service links read `tenant_services.public_url`; they must not guess service URLs from a tenant hostname.

---

## C7. Operator API Reference

**All state changes MUST use these APIs. Direct bash (psql, docker exec, file edits) is
prohibited.**

| Operation | API call |
|---|---|
| Reload Caddy / config | `POST /api/admin/server/reload` |
| Sync services from platform.conf | `POST /api/admin/tenants/:id/services/sync` |
| Rebuild web container | `POST /api/admin/server/rebuild-web-container` body: `{confirmText:"REBUILD WEB CONTAINER"}` |
| Wipe tenant filesystem | `POST /api/admin/server/wipe-tenant` body: `{tenantId:"acme"}` |
| Orphan-purge tenant | `POST /api/admin/tenants/:id/action/orphan-purge` |
| Approve deployment | `POST /api/admin/tenants/:id/jobs/:jobId/approve` body: `{ebsDevice:"/dev/nvme3n1"}` |
| Reject/cancel job | `POST /api/admin/tenants/:id/jobs/:jobId/reject` |
| Check bridge status | `GET /api/admin/server/agent-status` |
| Restart bridge | `POST /api/admin/server/restart` |
| Setup bridge helpers | `POST /api/admin/server/setup-agent` |
| Remote node agent status | `GET /api/admin/deployment-engine/nodes/:nodeId/agent-status` |
| Remote node setup-agent | `POST /api/admin/deployment-engine/nodes/:nodeId/setup-agent` |
| Remote node portal bootstrap | `POST /api/admin/deployment-engine/nodes/:nodeId/bootstrap-portal` |
| List services for tenant | `GET /api/admin/tenants/:id/services` |

All admin endpoints require `Authorization: Bearer $CONTROL_PLANE_AUTH_KEY`.

### Why services/sync exists
After a partial or manually-recovered deployment, `tenant_services` may show stale
`planned` status. `POST /api/admin/tenants/:id/services/sync`:
1. Calls bridge `GET /v1/control-plane/tenants/:id/platform-config` — bridge reads platform.conf from host
2. Sets services to `active` (ENABLE_X=true) or `inactive` (ENABLE_X=false)
3. Triggers Caddy refresh
**Never use psql or file edits to fix service status.**

---

## C8. Wipe and Revoke Flow

### Wipe shared tenant (e.g. acme)
```
POST /api/admin/server/wipe-tenant   body: {tenantId:"acme"}
  → bridge: sudo /usr/local/bin/datasquiz-tenant-cleanup acme
    → Script 0: docker stop + rm (ai-acme-*), umount /mnt/acme, rm data dirs
  → control plane: purgeTenantCompletely (removes DB records)
  → control plane: Caddy refresh (removes service routes)
```

After wipe: tenant filesystem at `/mnt/acme` is removed, EBS is unmounted, DB records
deleted.

### What wipe preserves
- Control plane postgres data at `/mnt/portal/control-plane-db/` — on the portal EBS, untouched
- Portal templates at `/mnt/portal/tenants/` — untouched
- Other tenants — wipe is scoped to the named tenant's EBS only

### What wipe destroys (for the named tenant)
- All AI service containers (stopped + removed)
- All AI service config and data dirs on the tenant EBS
- EBS is formatted and unmounted (ready for detach or reallocation)
- Tenant DB records (cascade purge — includes `tenant_services`, `credential_challenges`, `broadcast_messages`, `tenant_service_snapshots`)
- Caddy routes for that tenant's service subdomains

### No special cases
Every tenant wipe, including `datasquiz`, runs identical Script 0 logic.
The postgres data safety comes from being on the portal EBS, not from wipe exceptions.
Script 0 checks `PORTAL_MOUNT_DIR`: if data-root is on portal EBS it never stops Docker.

### Filesystem-DB drift detection
The lifecycle sweep checks deployed tenants whose `platform.conf` does not exist on disk
and auto-purges their DB records. This handles Docker-crashed-mid-wipe scenarios without
manual intervention.

---

## C9. Troubleshooting

### Bridge is down
```
curl http://localhost:8787/v1/health  →  {"error":"Unauthorized"}  means up
                                      →  connection refused         means down
```
Restart: `POST /api/admin/server/restart` (queues bridge restart job)
Or directly on host: `systemctl restart datasquiz-platform-bridge`

### Service subdomain returns 502
1. Check container is running: `docker ps | grep ai-{tenant}-{svc}`
2. Check Caddy has route: `docker exec datasquiz-web-ai-caddy cat /etc/caddy/conf.d/datasquiz-services.caddy`
3. Check tenant_services status: `GET /api/admin/tenants/:id/services`
4. If status is `planned`: call `POST /api/admin/tenants/:id/services/sync`
5. If route uses wrong port (searxng MUST be 8888): rebuild container + reload

### Service subdomain says "domain not configured"
The service has no Caddy route. Either:
- Service not in `tenant_services` table → `services/sync` will add it
- Service status is not `active` → `services/sync` will fix it

### Tenant stuck in `deploying` state
Check bridge logs: `docker logs datasquiz-web-ai | grep bridge`
Check job output: `GET /api/admin/tenants/:id/jobs/:jobId/output`
If bridge crashed mid-job: manually send callback via bridge (or reject job to reset state)

### Caddy has ghost routes for non-running containers
Run `POST /api/admin/server/reload` — route generation only includes `active` services.
If services are wrong state: `POST /api/admin/tenants/:id/services/sync` first.

### host-ready endpoint returns false when containers are up
The `host-ready` endpoint reads the Caddy config file directly (not via HTTP probe).
Containers cannot reach their own external IP (hairpin NAT). HTTP probes from within a
container to the external domain will time out — the endpoint uses file inspection
instead.

---

## C10. Security Principles

1. **Zero direct filesystem access from container.** Web container reads host files via
   bridge API only.
2. **Bridge authenticates all calls** with `PLATFORM_API_TOKEN` (Bearer).
3. **Cleanup helper is sudoers-whitelisted** — only `/usr/local/bin/datasquiz-tenant-cleanup`
   can run as root, and only for alphanumeric tenant IDs.
4. **Never mount `/mnt` read-write into the web container.** Use bridge for host filesystem
   operations.
5. **Wipe guardrails:** server-admin tenant cannot be wiped via the tenant wipe endpoint;
   requires explicit dangerous confirmation.

---

## C11. Success Criteria

- Fresh tenant registers, verifies email, pays, saves template, requests deploy, observes live logs ✓
- Admin approves with EBS device selection, observes live output ✓
- Service subdomains resolve for all `ENABLE_X=true` services within seconds of deploy completion ✓
- `POST /api/admin/tenants/:id/services/sync` repairs any service status without bash ✓
- Wipe clears all tenant data (containers + EBS + DB records) cleanly ✓
- Control plane stays up throughout any tenant wipe ✓
- Test suite passes: `npm run verify:prepush` (runtime truth — do not use static counts) ✓

---

## C12. Multi-Node Deployment Contract (implemented)

- Node metadata is stored in `deployment_nodes` (`node_id`, `api_endpoint`, `node_api_token|platform_api_token`).
- Approval payload may include `targetNodeId`; dispatch and output polling are routed to that node.
- EBS `/dev/*` collision checks are scoped by `target_node_id` for remote approvals.
- Remote preflight is API-driven:
  - `GET /api/admin/deployment-engine/nodes/:nodeId/agent-status`
  - `POST /api/admin/deployment-engine/nodes/:nodeId/setup-agent`
  - `POST /api/admin/deployment-engine/nodes/:nodeId/bootstrap-portal`
- Approval path runs remote portal bootstrap preflight automatically when `targetNodeId` is
  set to prevent `/mnt/portal/tenants/*` permission failures.

---

## INCIDENT LOG

### 2026-05-16 — P0: Shared tenant deployment took down super-tenant stack

**What happened**: Approving acme (shared tenant, DEPLOYMENT_TYPE=shared) deployment job
triggered Script 2 which generated a full infrastructure compose file including
postgres:127.0.0.1:5432, redis:127.0.0.1:6379, litellm:127.0.0.1:4000.
Port conflicts with the running datasquiz (super-tenant) containers caused all 33
ai-datasquiz-* containers to crash. The control plane (datasquiz-web-ai, caddy, postgres)
survived because they are on a separate compose project.

**Recovery**: `docker compose -f /mnt/datasquiz/config/docker-compose.yml up -d`

**Root cause**: Script 2's generate_compose() had no DEPLOYMENT_TYPE=shared guard.

**Fix**: Script 2 now exits 0 immediately after sourcing platform.conf when DEPLOYMENT_TYPE=shared.

**Tests added**: ISOLATION test suite (15 tests) in app.test.js.

**Never again**: Any change to Script 2's main() must not move the shared tenant guard below generate_compose().
