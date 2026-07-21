# Testing

All behaviors must have a passing automated test and an entry in this file before merging.

Run the full suite:

```bash
cd /home/jglaine/Datasquiz_Apps_AI
npm test
```

Before push (includes APPS monorepo gate — mirrors GitHub `validate-apps.yml`):

```bash
npm run verify:prepush
```

`verify:prepush` runs `scripts/verify-apps-monorepo.sh`, which executes `node scripts/test-apps.js` on `/mnt/apps/APPSPlatformAutomation` via SSH (or local `APPS_MONOREPO` if set). Skip with `SKIP_APPS_MONOREPO_VERIFY=1` only when APPS is unreachable and you are not touching manifests.

**ARCH-APPS-MONOREPO-01** (`test/server.test.js`): asserts `verify-apps-monorepo.sh` exists and is wired in `package.json` `verify:prepush`.

**GATE-PORTABLE-01:** `npm test` must remain runnable from a non-authority checkout path.
No test or runtime import may hardcode `/home/jglaine/Datasquiz_Apps_AI`; APPS monorepo
lookups must resolve through `APPS_PLATFORM_ROOT` or the shared root resolver in
`lib/apps-platform-root.js`.

APPS contributors must also run once per clone: `git config core.hooksPath .githooks` — see `APPSPlatformAutomation/TESTING.md`.

Shell validation for deployment helpers:

```bash
bash -n scripts/bootstrap-night-story.sh
bash -n scripts/bootstrap-app-marketplace.sh
bash -n scripts/linked-node-heartbeat.sh
bash -n scripts/test-purchase-flow-live.sh
bash -n scripts/test-live-payments-readiness.sh
```

Expected: all tests pass. Any failure blocks deployment.

Live payment preflight (operator support for `SEC-PAYMENT-LIVE-01`):

```bash
cd /home/jglaine/Datasquiz_Apps_AI
npm run test:live:payments
```

This probe verifies READY, `GET /api/config` `livePayments`, unsigned webhook rejection (`401` once `STRIPE_WEBHOOK_SECRET` is configured), and `create-intent` on a fresh pending checkout. It intentionally does **not** send a signed webhook or mark a tenant paid; final closure still requires a genuine Stripe-signed event and replay evidence.

---

## Test files

| File | Scope | Tests |
|------|-------|-------|
| `test/platform-core.test.js` | Pure functions: engine selection, bootstrap command, tenant host parsing | 12 |
| `test/app-library.test.js` | App discovery, metadata inference, catalog sync, nested Git provenance | 10 |
| `test/server.test.js` | Full HTTP integration: APIs, auth, nodes, heartbeat, purchase lifecycle, tenant portal, household/learner APIs (`PORTAL-HH-02`), stories, catalog refresh, AI-pool sync, readiness, manage UX + headerMetrics contract, image-generation gateway (APPS-VISION-01), checkout cart hydration (APPS-PLAY-CHECKOUT-HYDRATE-01), docs ownership (APPS-DOCS-PRD-01) | 306+ |
| `test/learner.test.js` | Learner store, metrics rollups, parent/kid dashboard DTOs (`PORTAL-HH-01`, `DIGEST-METRICS-01`, `PORTAL-DASH-01/02`); PIN set/verify/clear round trip + audit log (`PORTAL-HH-10`) | 8 |
| `test/learner-digest-publish.test.js` | Scheduled weekly digest publish: rollup + composed digest per household, opt-out/no-email/no-events skip paths, email smoke (`PORTAL-HH-09`) | 5 |
| `test/portal-household-gate.test.js` | Gate: learner libs wired in server + app (`PORTAL-HH-GATE`); adult PIN gate on profile create/delete/activate, `POST /api/household/adult-gate`, `POST /api/household/pin`, and `apiWithAdultGate()` prompt/retry wiring in `app.js` (`PORTAL-HH-08`, `PORTAL-HH-10`) | 9 |
| `test/cx-frame-gate.test.js` | Gate: ARCH-FRAME-06/07 shared framework scripts + portal mount | 5 |
| `test/marketplace-framework-contract.test.js` | Gate: MKT-APP-RUNTIME-01 strict catalog compliance contract | 4 |
| `test/learning-safety.test.js` | Server-owned child policy: audience/age bands, PII/length/unsafe/emergency input, output schema/injection/PII checks, sanitization, redaction and active-child incident persistence (`US-LEARN-13/14/19`) | 9 |

**Total: 959 pass / 0 fail** (`npm test`, authority run 2026-06-28). Production dependency audit: **0 vulnerabilities** (`npm audit --omit=dev`, authority run 2026-06-28). Ref: `Datasquiz_Web_AI/PRD.md` §2.1 + `framework-modules.json`.

### Stripe event truth (SEC-PAYMENT-TRUST-02)

- `test/payment-provider-webhook.test.js` proves completed sessions require an explicit
  `payment_status: "paid"` and a positive safe-integer `amount_total`.
- `test/server.test.js` signs real HTTP payloads with missing status, unpaid status,
  missing amount, zero amount, and fractional amount. Every case returns 400 and leaves
  the checkout pending with no activation or billing event.
- The accepted path compares the provider amount with server-owned checkout truth
  unconditionally; amount mismatch remains a 400.

### Privacy export and database startup (PRIV-EXPORT-01 / ARCH-APPS-STATE-01)

- Learner export tests prove anonymous denial, fresh guardian step-up, household and child scoping, complete event inclusion, and consent evidence.
- Schema tests execute the exact DDL through a query client, reject the former invalid double-quoted text default, enforce non-negative prices, and prove startup closes a failed pool.
- When `DATABASE_URL` is configured, server startup initializes PostgreSQL before opening the HTTP listener; a schema failure is fatal rather than silently falling back to file state.

### Durable audit, retention, and consent renewal (PRIV-CHILD-BOUNDARY-01 / PRIV-DELETE-01 / PRIV-CONSENT-01)

- `PRIV-CHILD-BOUNDARY-01: audit.jsonl entries are hash-chained` — verifies two sequential `appendAuditEntry` calls produce entries where the second entry's `prevHash` equals the first entry's `hash`, forming a SHA-256 chain.
- `PRIV-DELETE-01: POST /api/manage/retention/review is admin-only and returns flagged count` — verifies unauthenticated callers receive 401, authenticated admin receives `{ ok, tenantsReviewed, itemsFlagged, flaggedDetails, reviewedAt, note }`.
- `PRIV-CONSENT-01: POST /api/household/consent/renew updates renewedAt and nextRenewalDue` — verifies guardian-verified renew sets `renewedAt` and `nextRenewalDue` (~365 days) on the consent record.

### Learn API consent and today view (LEARN-CONSENT-01 / LEARN-DAY-01)

- `LEARN-CONSENT-01: POST /api/learn/v1/learners returns 401 when unauthenticated` — anonymous learner creation is denied.
- `LEARN-CONSENT-01: POST /api/learn/v1/learners returns consent_required without learning-data consent` — authenticated guardian without `learning-data` purpose receives `{ code: "consent_required" }`.
- `LEARN-CONSENT-01: POST /api/learn/v1/learners rejects learning_progress-only consent` — `learning_progress` grant does not satisfy the `learning-data` gate.
- `LEARN-CONSENT-01: POST /api/learn/v1/learners creates learner after learning-data consent grant` — PG-backed grant then 201 with `learnerId`.
- `LEARN-CONSENT-01: ARCH — resolveAccount + learning-data purpose check in server.js`.
- `LEARN-DAY-01: GET /api/learn/v1/today returns 401 when unauthenticated` — today view requires guardian session.
- `LEARN-DAY-01: ARCH — sourced-value fields (goal, resumeActivity, nextActivity, humanStudioTime) with freshForSeconds/quality`.

### Learn curriculum schema (LEARN-CURR-01)

- `test/learn-curriculum.test.js` — schema validation, missing rubric fails gate, invalid appId fails gate, seed course `ai-foundations-v1` passes suite.
- `LEARN-CURR-01: GET /api/learn/v1/curriculum/:courseId returns 401 when unauthenticated` — curriculum requires guardian session.
- `LEARN-CURR-01: GET /api/learn/v1/curriculum/:courseId returns validated curriculum` — `{ courseId, title, version, units[{ unitId, objectives[{ id, skillIds, rubric }], lessons[{ activityDefinitions }] }] }`.
- `LEARN-CURR-01: GET /api/learn/v1/curriculum/:courseId returns 404 for unknown course`.
- `LEARN-CURR-01: ARCH — curriculum route validates rubric and app referential integrity`.

### Server-owned child safety (LEARN-SAFETY-SERVER-01)

- `lib/learning-safety.js` is the trusted request/output boundary; APPS browser checks remain defense in depth.
- Child/family/teen app runtime and story input is checked before gateway calls, generation jobs, quota use, or persistence.
- Child AI output is rejected on missing required structure, injection, PII, or unsafe content and sanitized before response/persistence.
- Authenticated active-child server blocks create privacy-redacted incidents; `/api/learner/events` re-redacts caller previews rather than trusting browser minimization.
- Integration regressions prove PII never reaches the gateway, unsafe AI output never reaches the caller, blocked story input creates no job, and raw incident PII is not stored.

### Marketplace framework convergence (MKT-*)

**Baseline:** `mkt-convergence-1.1.0` · Authority: `Datasquiz_Web_AI/PRD.md` §2.1 + `framework-modules.json`.

| ID | File | Asserts |
|----|------|---------|
| MKT-APP-RUNTIME-01 | `test/marketplace-framework-contract.test.js` | Compliance rules + enforce-on-demand when field absent |
| MKT-SHOP-CONTRACT-01 | `test/server.test.js` | Strict catalog exclusion + shopfront exclusion copy |
| MKT-MANAGE-UX-01 | `test/server.test.js` | `/api/manage/state`, provider-cards, manage-chrome init |
| MKT-CHECKOUT-PARITY-01 | `test/server.test.js` | Checkout E2E portal/setup URLs (formerly T45–T48 only) |

**Partial / not claimed:** MKT-MOBILE-GATE-01 (use `SHOPFRONT-MOBILE-01`), runtime API blocking for non-compliant apps.

**PORTAL-HH-10 (adult PIN gate):** `household.json` (per tenant, under `learner/<tenant>/household.json`) gains optional
`pinHash`/`pinSalt` (scrypt, same pattern as `passwordDigest()` in `server.js`). `POST /api/household/adult-gate {pin}`
verifies the PIN and, on success, sets `session.adultUnlockedUntil = Date.now() + 5min`; if no PIN is set it always
succeeds. `POST /api/household/pin {newPin, currentPin?}` sets/changes/clears the PIN (requires `currentPin` once a PIN
exists) and appends an audit entry to `learner/<tenant>/events/household.jsonl`. When a PIN is set and the session is
not adult-unlocked, `POST /api/household/profiles`, `DELETE /api/household/profiles/:childId`, and
`POST /api/household/profiles/:childId/activate` (for a profile switch away from the active child) return
`403 {error: "adult_gate_required"}`. `app.js`'s `apiWithAdultGate()` catches that response, prompts for the PIN via
`POST /api/household/adult-gate`, and retries the original request once on success.

**Fixed this iteration (APPS-DOCS-PRD-01):** root `PRD.md` now owns only the Apps
marketplace/platform contract. App-specific product authority lives in the app
library next to the app package, starting with
`/mnt/apps/APPSPlatformAutomation/apps/bedtime-story/PRD.md`. `docs/LOOPS.md` now
exists locally for Apps pickup, while `Datasquiz_Web_AI/docs/LOOPS.md` remains the
cross-repo live-status authority. Regression coverage: `APPS-DOCS-PRD-01`.

**Fixed this iteration (APPS-B2C-SHELL-01):** public/customer routes now receive route-scoped HTML from `serveStatic()`, so `/`, `/checkout`, `/create-account`, `/login`, and `/portal` do not ship hidden Manage DOM or operator-only implementation copy (`control-plane admin token`, `ProxyLLM`, `LiteLLM`, `Shell.js`). `/manage` keeps the operator shell and excludes public/customer views. The app-wide theme storage key was renamed from the first-app-specific `nightstory-theme` to `dq-apps-theme`. Regression coverage: `P1-APPS-B2C-SHELL-01`, `P1-APPS-B2C-SHELL-02`, and `P1-APPS-B2C-THEME-01`.

**B2C copy deck gates:** `B2C-LENS-01` + `B2C-PORTAL-02` in `test/b2c-lens-gate.test.js` — banned-term grep on shop/checkout/portal HTML plus parent-friendly portal quota recovery copy in `app.js`.

**Deploy fix in the same loop:** `scripts/redeploy-marketplace.sh` exposed stale deleted-doc `Dockerfile` COPY sources (`ARCHITECTURE.md`, `PRODUCT_BLUEPRINT.md`, `USER_STORIES.md`). The Dockerfile now copies only existing top-level docs, and `ARCH: Dockerfile COPY sources exist in the Apps repo` fails the gate if future doc cleanup leaves build inputs stale.

**Fixed this iteration (244/244, was 224/243):** the 19 previously-failing tests
(T37-T42, T45-T48, T48a/b, APPS-CX-02, CX-A-01, T54-T60, T79c, SPEC generate-app
ProxyLLM fallback) all shared one root cause -- `test/server.test.js` never set
`process.env.NODE_ENV = "test"`, so `assertEmailDelivery` (`lib/email-delivery.js`),
`preferControlPlaneBilling` (`lib/control-plane-billing.js`), and
`allowOutageGenerationFallback` (`server.js`) all took their production branches in
the test harness. `bootstrapLinkedTenant` -> `deliverActivationMessage` ->
`assertEmailDelivery` threw because SMTP isn't configured and `NODE_ENV !== "test"`,
500-ing T37/T38 (cascading to T39-T42); `/api/billing/checkout`'s
`preferControlPlaneBilling` check likewise diverged. T45-T48/T48a/b/APPS-CX-02/CX-A-01
failed on the same email-delivery path, and T54-T60/T79c/the SPEC ProxyLLM
test all depend on `sessionCookie` set by T45-T48, so they cascaded too. Fix: set
`process.env.NODE_ENV = "test"` once at the top of `test/server.test.js`, before
`require("../server")` -- matching the convention already used by
`allowOutageGenerationFallback`, `preferControlPlaneBilling`, and the
`/api/manage/run-tests` spawn (`server.js:3653`).

---

**Fixed this iteration (APPS-GATEWAY-PAIRING-01):** `/api/manage/ai-pool/connect`
now supports token-only Web gateway pairing: an Apps operator can persist the
app-node `nodeApiToken` on a selected AI pool node without providing a legacy
ProxyLLM key. The response exposes only `tokenConfigured`/`proxyllmKeyConfigured`
booleans, never raw tokens, and the regression proves `/api/stories` reaches the
`/api/apps/v1/chat/completions` gateway instead of returning `local-mock` after
pairing.

## Core testing principles

1. Bootstrap is a product contract, not a shell convenience
2. Storage paths and device flags must be test-covered when they affect generated commands or registration state
3. App-library discovery must always assume mounted external repos, not in-repo app code
4. Tenant provisioning must prove multi-tenant path correctness, not just happy-path UI state
5. Docs and tests move together when the contract changes

---

## Gate entries
### Kids launcher tiles (LEARN-SHELL-01 slice 1, 2026-07-02)

| LEARN-SHELL-01c | kids Today strip | XP + honest household day-streak from `portal.learningMastery`; Today goal hydrated from `/api/learn/v1/today`; renders nothing without data |
| LEARN-SHELL-01b | learn host routing | client maps learn-host `/` to the kids surface (empty-shell fix); `/manage` + `/checkout` 302 to apps.datasquiz.com; brand swaps to Datasquiz Learn with adult nav hidden |


| ID | Test | Pass criteria |
|----|------|---------------|
| LEARN-SHELL-01a | kids surface ARCH | category icon per tile, `data-spoken-name` + focus speech (silent degrade), 132px tiles, reduced-motion-safe CSS |

### Seedling-band voice greeting + auto-start (LEARN-SHELL-02, 2026-07-03)

Extracted from the grounded 2nd Product Audit round: the seedling band (the
codebase's youngest, near-zero-reading age band) never needs to read a tile
to start — one voiced greeting names the next curriculum activity, then a
dismissible countdown auto-navigates. explorer/skeptic bands are untouched.

| ID | Test | Pass criteria |
|----|------|---------------|
| LEARN-SHELL-02a | seedling auto-start ARCH | dedicated `startSeedlingAutoLaunch` function; gated on `ageBand === "seedling"` sourced from `portal.household.activeChild.ageBand` (never client-guessed); speechSynthesis idiom matches LEARN-SHELL-01 (silent degrade); dismissible `#kidsAutoStart` overlay with an explicit "Wait" action that `clearInterval`s before navigating; idempotent (no double-fire on re-render); navigates via the same `launchPath` a tap would use; 44px+ dismiss target |

### Learn join journey (LEARN-JOIN-01, 2026-07-02)

| ID | Test | Pass criteria |
|----|------|---------------|
| LEARN-JOIN-01 | end-to-end journey | guardian consent → child profile (ageBand only) → child session → entitled kids app launch 200; child cookie alone gets 403 `child_scope_blocked` on `/api/billing/*` and `/api/cart*`; parent with both cookies unaffected |

### Customer delete reaches PostgreSQL (CUST-DELETE-PG-01, 2026-07-03)

| ID | Test | Pass criteria |
|----|------|---------------|
| CUST-DELETE-PG-01 | `test/operator-customer-wipe-pg.test.js` (standalone) | account/session/guardian/consent/order/billing/household rows purged from PG in FK-safe order (children before `accounts`); no account found still clears tenant-scoped rows; `stripe_events`/`outbox_events` ledgers untouched; wipe route awaits the async purge |

### Service worker cache-bust (SW-CACHE-BUST-01, 2026-07-03)

Root cause of an operator-reported bug: the Customers panel appeared to be missing its
already-shipped Revoke/Wipe actions. The buttons were live in `app.js` — the browser's
service worker was serving a pre-deploy cached copy forever, because `sw.js`'s
`CACHE_NAME` was a hardcoded literal that never changed across deploys, so the browser
never detected a byte-diff and never reinstalled the worker (cache-first strategy for
`.js`/`.css` then served the stale shell indefinitely).

| ID | Test | Pass criteria |
|----|------|---------------|
| SW-CACHE-BUST-01 | `test/server.test.js` | `/sw.js` response embeds a deploy-specific `CACHE_NAME` suffix (`GIT_SHA` or `dev`), never the bare pre-fix literal `'datasquiz-apps-v1'` |

### Resend customer setup link (CUST-RESEND-01, 2026-07-03)

Operator gap: Revoke/Wipe existed for suspending or fully deleting a customer, but there
was no way to unstick an account still `pending_account_setup` (expired 24h token, email
never arrived) without a full wipe + re-purchase.

| ID | Test | Pass criteria |
|----|------|---------------|
| CUST-RESEND-01 | `test/server.test.js` | unauthenticated → 401; unknown tenant → 404; admin resend mints a fresh token (distinct from the original) that itself completes `/api/account/setup` |

### Cross-app XP ledger (LEARN-XP-01, 2026-07-03)

Grounded gap: `createActivityAdapter` (shared/session.js, APPS monorepo) was used by all
20 active apps for BKT-adaptive challenge fetching, but only 5 of them ever emitted an
XP-bearing learner event — 16 apps silently earned zero XP despite completing activities,
and the one client-side idempotency mechanism (`eventId`) was never actually sent by any
emitter, leaving server-side replay dedup (`lib/learner-store.js:recordEvent`) unreachable
dead code. Fixed at the shared-adapter layer, not per-app: `complete()` now emits the XP
event itself with a stable `eventId` derived from the activity's own start time, so every
app using the adapter contributes uniformly and a duplicate `complete()` call for the same
attempt cannot double-award XP. The 4 apps that previously emitted XP manually
(bedtime-story, kid-companion, kid-design-generator, school-at-home) were consolidated
onto the same path so they contribute exactly once, not twice.

| ID | Test | Pass criteria |
|----|------|---------------|
| LEARN-XP-01 | `test/learner-mastery.test.js` (Apps, standalone) | two different apps for one child sum into one `totalXp` via `buildCrossAppMastery`; a repeated `eventId` is detected as `duplicate:true` and adds zero XP |
| LEARN-XP-01 (rollout) | `scripts/test-apps.js` (APPS monorepo) | kid-companion/bedtime-story/school-at-home assert the real post-consolidation contract (`question_asked`/`story_completed`/`recordSelAdaptiveUpdate(complete,`) instead of a literal `emitLearningEvidence` string that a stray comment could false-pass |

### Personal shelves (ENG-PERS-01, 2026-07-03)

| ID | Test | Pass criteria |
|----|------|---------------|
| ENG-PERS-01 | `test/server.test.js` | anonymous 401 (discovery unchanged); two members with different histories get different `continueLearning` rails; `becauseYouUse` anchored on the latest-used app, excludes it, bounded ≤6; client renders server rails only |

### Parent report (LEARN-REPORT-01, 2026-07-03)

| ID | Test | Pass criteria |
|----|------|---------------|
| LEARN-REPORT-01 | `test/parent-report.test.js` (standalone) | insufficient_data honesty; attempts/accuracy/favourite exactly match seeded events; strongest/weakest skills + course progress + one next step; family route parent-scoped; portal card + digest line wired |

### Learn progression spine (LEARN-PROG-01, 2026-07-03)

| ID | Test | Pass criteria |
|----|------|---------------|
| LEARN-PROG-01 | `test/learn-progression.test.js` (standalone) | auto-enroll into `ai-foundations-v1`; goal + next activity derive from curriculum position; ONLY correct evidence for the current activity advances (wrong app / incorrect / replay never advance); course completes honestly; events-ingestion + Today + kids-shell wiring ARCH |

### Weekly digest publisher (ENG-RET-01, 2026-07-02)

| ID | Test | Pass criteria |
|----|------|---------------|
| ENG-RET-01 | `test/learner-digest-publish.test.js` | one digest per household per periodKey (replay-safe); email leads with the ENG-INSIGHT-01 delta + next action; hourly scheduler wired, gated off in tests and by `NSG_DIGEST_PUBLISH=0` |

### Parent insight (ENG-INSIGHT-01, 2026-07-02)

| ID | Test | Pass criteria |
|----|------|---------------|
| ENG-INSIGHT-01 | `test/parent-insight.test.js` (standalone, monolith-free) | insufficient_data honesty; trend/strongest/working-on/next-action composition; parent-scoped route + portal card ARCH |

### Instant Quiz (ENG-MAG-01 slice 1, 2026-07-02)

| ID | Test | Pass criteria |
|----|------|---------------|
| ENG-MAG-01a | `POST /api/engagement/instant-quiz` anonymous | 401 |
| ENG-MAG-01b | member session, no live AI | 200 with `provenance:"curated_bank"`, 3 valid questions each with `why` |
| ENG-MAG-01c | PII in topic | 400 structured safety code (server-side child-input pipeline) |

### Learn mode (LEARN-MODE-01, 2026-07-02)

| ID | Test | Pass criteria |
|----|------|---------------|
| LEARN-MODE-01a | `GET /` with `NSG_LEARN_MODE=1` | kids/customer scoped shell; no shopfront or manage views; flag off restores shopfront |
| LEARN-MODE-01b | `GET /api/catalog` with flag | only `kids`/`family` audiences; adult apps excluded; flag off unchanged |
| LEARN-MODE-01c | `GET /api/config` | `learnMode` reflects the flag |
| LEARN-MODE-02 | learn host header (`learn.datasquiz.com`) | kids scope + locked catalog + `learnMode:true` without the env flag; apps host unaffected |
| ENG-MOM-02 | resume everywhere ARCH | one `fetchNextAction()` client decision feeds home hero, library banner, and the hydrated portal CTA; no client-derived duplicates |

### Engagement momentum layer (ENG-MOM-01, 2026-07-02)

| ID | Test | Pass criteria |
|----|------|---------------|
| ENG-MOM-01a | `GET /api/engagement/next-action` anonymous | 200 `{action:"explore", reason:"featured"}` with non-empty `href` |
| ENG-MOM-01b | active member with story history | `{action:"resume", reason:"recent_session"}` targeting the most recent app |
| ENG-MOM-01c | entitled member without history | `{action:"start", reason:"entitled_unused"}` targeting the entitlement |
| ENG-MOM-01d | shopfront ARCH | `#nextActionHero` mount above rails; client renders resume/start only, never invents a recommendation |


### Authority gate truth restore (GATE-TRUTH-02, 2026-07-02)

| ID | Test | Pass criteria |
|----|------|---------------|
| GATE-TRUTH-02a | `APP-PARENT-01: handleFamilyApi returns a truthy handled signal for matched family routes` | `json()` returns `true`; matched `/api/family/*` routes report handled and never fall through to the 404 writer (double `writeHead` regression) |
| GATE-TRUTH-02b | `US-LEARN-14: Apps child output schemas align with APPS learning contracts` | `lib/child-output-schemas.js` mirrors every APPS `shared/child-output-policies.js` entry, including `birthday-party-generator`, `chores-calculator`, `kid-design-generator` |
| GATE-TRUTH-02c | `US-PRIV-02` pair | `server.js` contains no `dateOfBirth` field anywhere, including unused destructures |
| GATE-TRUTH-02d | `T36b` / `SPEC generated fallback` | catalog-truth gate orphans rows without a codebase on disk; the generated-fallback fixture provides a real frontend-less codebase outside the discovery root |


### Health & public config (T01-T05)

| ID | Test | Pass criteria |
|----|------|---------------|
| T01 | `GET /health` | 200, `ok: true`, `service: "datasquiz-app-marketplace"` |
| T01b | `GET /api/health/ready` before linked bootstrap env exists | 503, `linkedNodeConfigured: false` |
| T01c | `GET /api/health/ready` after linked bootstrap env exists | 200, all readiness checks true |
| T02 | `GET /api/config` | 200, returns platform/engine/usage/billing; sets `nsg_session` cookie |
| T03 | `GET /api/catalog` | 200, all returned apps have `active: true`; top-level `updatedAt` ISO string present (max app `updatedAt` for shopfront freshness chip) |
| T04 | `GET /api/tenant-portal` | 200, returns session, tenant context, apps list, entitledApps |
| T05 | `GET /api/manage/auth` without session | 200, `authenticated: false` |

### Admin authentication (T06-T12)

| ID | Test | Pass criteria |
|----|------|---------------|
| T06 | Login with correct credentials | 200, `ok: true`, sets `nsg_admin` cookie |
| T07 | Login with wrong password | 401 |
| T08 | Login with wrong username | 401 |
| T09 | Protected route without session | 401 |
| T10 | `GET /api/manage/summary` with valid session | 200, full dashboard payload incl. `headerMetrics` |
| T11 | `GET /api/manage/auth` with valid session | `authenticated: true`, username returned |
| T12 | Logout invalidates session | Session no longer authenticates after logout |

### Node invite & registration (T13-T22)

| ID | Test | Pass criteria |
|----|------|---------------|
| T13 | Generate invite | Token matches `dqapp_[hex48]`; bootstrap command includes `--bootstrap --token` |
| T14 | Bootstrap command with devices | Includes `--portal-device`, `--apps-device`, `--portal-root`, `--apps-root` |
| T15 | Register with valid invite | 200, `ok: true`, nodeId returned |
| T16 | Registration returns `nodeApiToken` | Matches `dqna_[hex48]` |
| T17 | Registration returns `platformApiToken` | Matches `dqpa_[hex48]` |
| T18 | Register with invalid token | 401 |
| T19 | Re-registration is idempotent | No duplicate node records created |
| T20 | Registered node state | `active: true`, `status: "linked"`, both tokens stored |
| T21 | Toggle node active/inactive | Flips `active` and `status`; restores on second toggle |
| T22 | Revoke node | `status: "revoked"`, `active: false` |

### Heartbeat (T23-T28)

| ID | Test | Pass criteria |
|----|------|---------------|
| T23 | Heartbeat with valid `dqna_` Bearer token | 200, `ok: true`, nodeId and lastHeartbeatAt returned |
| T24 | Heartbeat with invalid Bearer token | 401 |
| T25 | Heartbeat stores metrics on node | cpuPercent, memoryPercent, diskPercent, activeApps persisted |
| T26 | Heartbeat `nodeStatus` for active node | `"active"` |
| T27 | Heartbeat `nodeStatus` for disabled node | `"suspended"` |
| T28 | Heartbeat updates `lastHeartbeatAt` | Timestamp ≥ time before call |

### App catalog management (T29-T36)

| ID | Test | Pass criteria |
|----|------|---------------|
| T29 | List apps (admin) | All apps including inactive returned |
| T30 | Create app | New app present in catalog with correct fields |
| T31 | Update existing app | Fields updated in place, no duplicate |
| T32 | Toggle app active flag | Flips; restores on second toggle |
| T33 | Deploy-test records deployment | Entry with `id`, `status`, `createdAt` in deployment history |
| T34 | Discover apps | Rescans `NSG_APPS_ROOT`, returns updated catalog |
| T35 | Deployment history endpoint | Returns list of deployment records |
| T36 | Public catalog only active apps | No inactive app visible at `/api/catalog` |

### Tenant provisioning (T37-T44)

| ID | Test | Pass criteria |
|----|------|---------------|
| T37 | Activate tenant | Returns activation with `id`, email, tenantSlug, `status: "active"` |
| T38 | Activation includes portalPath + accessLink | `*.apps.datasquiz.net/apps/bedtime-story/` URL; portal directory created on disk |
| T39 | Billing event `tenant.activated` recorded | Event with positive `amountCents`, `tenantSlug`, `appId` |
| T40 | Outbound activation message created | `type: "tenant_access"`, `accessLink` present |
| T41 | Activation with inactive app rejected | 4xx error response |
| T42 | List tenant activations | All activations returned |
| T43 | List outbound messages | Messages returned |
| T44 | Bootstrap-link saves platform config | `tenantId`, `apiKeyRef`, `model` persisted |

### Billing & payment (T45-T52)

| ID | Test | Pass criteria |
|----|------|---------------|
| T45-T48 | Cart-to-portal parity lifecycle | Checkout remains `pending_payment`; dummy payment queues setup email; weak password fails; one-time setup token activates account; bad login fails; valid login exposes exactly the purchased apps in the tenant portal |
| T48a | Paid tenant subdomain session | Matching logged-in tenant session receives portal data |
| T48b | Invalid dummy payment | Rejected with HTTP 402 |
| T48c | Trusted external Datasquiz payment handoff | Existing `/api/platform/payment-complete` redirect and session contract remain compatible |
| T48d | Browser lifecycle wiring | Browser source calls checkout, pay, setup, login, and portal APIs |
| T49 | Billing summary | Returns `activeMemberships` (number), `mrrCents` (≥0), `events` array |
| T50 | Billing sync records `billing.sync` event | Event with `status: "synced"` |
| T51 | MRR calculation | `mrrCents ≥ 0`, `activeMemberships ≥ 0` |
| T52 | Usage metrics | All fields present: storiesThisMonth, tenantActivations, linkedNodes, publishedApps, usagePercent, monthKey |

### Cart-to-checkout API and live /checkout render (APPS-CX-02, CX-A-01, APPS-PLAY-CHECKOUT-HYDRATE-01)

| ID | Test | Pass criteria |
|----|------|---------------|
| APPS-CX-02 | Checkout pay creates tenantActivation | `/api/billing/pay` returns `portalUrl`/`setupUrl`; `/api/manage/summary` lists a `tenantActivations` entry with matching `checkoutId` and `status: "pending_account_setup"` |
| APPS-CX-02 (shopfront redirect) | `app.js` source check | Checkout success redirects via `window.location.assign`, preferring `payment.portalUrl` |
| CX-A-01 | Server-side cart API | `GET`/`POST /api/cart` persist `itemIds`/`items` (with `portalPromise`, `quotaLimit`, `renewalDate`) across requests via `nsg_session` cookie; `/api/billing/checkout` seeds from the server cart |
| APPS-PLAY-CHECKOUT-HYDRATE-01 | `/checkout` route hydration | `bindCheckoutWizard()` is async and calls `hydrateCatalogAndCart()` (populating `catalogApps`/`shopCart` via `/api/catalog` + `/api/cart`) BEFORE `renderCheckoutOrder()` and the empty-cart redirect check; with a populated server cart, `/checkout` HTML still serves `#checkoutOrderItems` mount + `app.js`, and `/api/cart` returns the item so the client can render it. Fixes the live bug where `/checkout` always rendered an empty order summary because `loadShopfront()` (which hydrates `catalogApps`/`shopCart`) only ran for `route === "shopfront"`, never for `route === "customer"` (`/checkout`). |

### Per-app model preference routing (ARCH-APP-01)

| ID | Test | Pass criteria |
|----|------|---------------|
| MM-01 | `/api/stories` with app that has `preferredModelTag` | `X-Preferred-Model` header sent to gateway with matching value |
| MM-02 | `/api/stories` with app without `preferredModelTag` | `X-Preferred-Model` header absent from gateway call |
| MM-03 | `generateStory` with no options | Accepts `options = {}` default without error; `preferredModelTag` defaults to undefined |

### Pre-purchase preview endpoint (ARCH-APP-02)

| ID | Test | Pass criteria |
|----|------|---------------|
| PREV-01 | `POST /api/preview/bedtime-story` with active app | 200, `{ ok, appSlug, preview: { title, excerpt }, source }` |
| PREV-02 | `POST /api/preview/nonexistent-slug` | 404 |
| PREV-03 | Preview response contains no secret fields | `proxyllmKey`, `nodeApiToken`, `platformApiToken` absent from response |
| PREV-04 | IP rate limit: 4th request in same window | 429 with `{ error: "Too many preview requests", retryAfter }` |

### Marketplace card preview is per-app, not hardcoded bedtime-story (APPS-PREVIEW-FIX-01)

Root cause: `appPreviewMarkup(app, mode)` and `previewCaption(app)` in `app.js` had a
special-cased branch for `app.appId === "bedtime-story"` that rendered a hardcoded
`.market-preview.bedtime` card with fake "Mila and the Brave Little Door" storybook
content. Every other app fell through to `.market-preview.generic`. The featured-app
hero spotlight (`#featuredSpotlight .featured-preview`, rendered via
`appPreviewMarkup(featured, "hero")`) always shows the first `featured: true` catalog
app — which is `bedtime-story` — so this hardcoded branch made the dominant preview
element on the shopfront permanently render fake bedtime-story content regardless of
catalog state, contributing to "marketplace look and feel is inexistent" / "bedtime
stories has a different preview card than others".

Fix: removed the `bedtime-story` special case entirely from both `appPreviewMarkup` and
`previewCaption`. All apps — including bedtime-story — now render
`.market-preview.generic`, driven entirely by that app's own `name`, `hero`/`description`,
`category`, and `tags` from the catalog (zero hardcoding).

| ID | Test | Pass criteria |
|----|------|---------------|
| APPS-PREVIEW-FIX-01a | `appPreviewMarkup`/`previewCaption` source no longer special-case `bedtime-story` | `app.js` contains no `"Mila and the Brave Little Door"`, no `market-preview bedtime`, no `appId === "bedtime-story"` branch in either function |
| APPS-PREVIEW-FIX-01b | `appPreviewMarkup` evaluated (via `vm`) against bedtime vs fakeai | Bedtime without screenshot → `.market-preview.generic`; fakeai → `.market-preview.visual-card` with shop PNG |
| APPS-PREVIEW-FIX-01c | `previewCaption` evaluated against two different app objects | Caption is `"<Category> app preview"` for every app — no bedtime-specific "Personalized storybook preview" string |
| APPS-PREVIEW-FIX-01d | `triggerAppPreview(appSlug)` resolves the clicked app | `catalogApps.find((a) => a.appId === appSlug || a.slug === appSlug)` with a slug-derived (not `"bedtime-story"`-hardcoded) fallback; each `appCardHtml` preview button carries `data-preview-slug="${app.slug || app.appId}"` |

### Google Play shop UX (2026-06-16)

| ID | Test | Pass criteria |
|----|------|---------------|
| ARCH-APPS-HERO-ROTATE-01 | Featured hero carousel | `featuredAppsList`, `startFeaturedHeroRotation`, `data-featured-dot` / prev/next in `app.js` |
| UX-B2C-04 | Rich listing popup | `play-store-sheet--rich`, filmstrip `data-ps-shot`, `renderPlayStoreExperience`, `playListingVoiceChip`, `bindPlayStoreListing`, viewport CSS (`min(920px`) — Web `ux-align-gate` + Apps `server.test.js` + `cx-frame-gate` |
| FAKEAI-PREVIEW-LIVE-03 | Live preview eligibility | `isLivePreviewApp(fakeai)` true; `isImagePreviewApp(fakeai)` false (dedicated branch) |

Implemented in `test/server.test.js` as two `node:test` cases using `node:vm` to evaluate
the extracted helper functions against a `bedtime-story`-shaped app object and a
different (`fakeai-trainer`-shaped) app object — no new dependencies (jsdom not
available in this environment).

### Default-app fallback no longer hardcodes bedtime-story (APPS-DEFAULT-APP-01)

Root cause of "cart defaults to bedtime stories": several call sites hardcoded the
literal `"bedtime-story"` as the default/fallback app whenever no app was explicitly
selected:

- `app.js` `checkout()` — `fallbackApp = items[0] || catalogApps[0] || { appId: "bedtime-story" }`
- `server.js` `/app` route — `resolvePrimaryApp(store, "bedtime-story")`
- `server.js` `/api/billing/checkout` — `findApp(store, cleanText(body.appId, "bedtime-story", ...))`
- `server.js` `bootstrapLinkedTenant` — `cleanText(body.appId, "bedtime-story", ...)`
- `server.js` `/api/platform/payment-complete` — `resolvePrimaryApp(store, cleanText(body.appId, "bedtime-story", ...))`
- `server.js` `appLaunchPath(app)` — `cleanText(app?.appId, "bedtime-story", ...)`

(`/api/cart`, `/api/cart/clear`, and `cartSummary`/`writeSessionCart` were already
correct — a fresh session's `cartAppIds` defaults to `[]`, so `/api/cart` returns an
empty cart with no pre-population. Those paths were fixed by the prior
`APPS-PLAY-CHECKOUT-HYDRATE-01` iteration.)

Fix: added `getDefaultApp(store)` (server, exported from `server.js`) and a mirrored
client-side `getDefaultApp()` in `app.js`, both resolving:
`activeApps.find(a => a.featured) || activeApps[0] || null`. `resolvePrimaryApp(store,
preferredAppId)` now delegates its no-preferred-id branch to `getDefaultApp(store)`. All
6 call sites above now derive their fallback from `getDefaultApp(...)?.appId || ""`
(or `resolvePrimaryApp(store)` / `resolvePrimaryApp(store, "")`) instead of the
`"bedtime-story"` literal. Catalog seed data (the `storyResultLabel` map keyed by
`appId`, including its `"bedtime-story": "story"` entry) and the bedtime-story app's own
demo/seed content are untouched — those are legitimate references to the bedtime-story
app, not default-app fallbacks.

As of this writing `getDefaultApp(store)` still resolves to `bedtime-story` (it is
genuinely the only `featured: true` + `active: true` app in the live catalog), so no
user-visible default changes today — but the fallback is no longer hardcoded and will
follow the catalog (e.g. if bedtime-story is deactivated or another app becomes
featured).

| ID | Test | Pass criteria |
|----|------|---------------|
| APPS-DEFAULT-APP-01a | Fresh session `/api/cart` | `cart.itemIds` and `cart.items` are `[]`, `subtotalCents === 0` — cart is never pre-populated |
| APPS-DEFAULT-APP-01b | `getDefaultApp(store)` against the live-shaped catalog | Resolves `bedtime-story` (the current featured+active app) |
| APPS-DEFAULT-APP-01c | `getDefaultApp(store)` after deactivating `bedtime-story`, with another active app present | Resolves the other active app (not `bedtime-story`, not inactive); `/app` redirect no longer points at `/apps/bedtime-story/`; reactivating `bedtime-story` reverts the default back to it |
| APPS-DEFAULT-APP-01d | `app.js` `checkout()` source | Defines `getDefaultApp()`; `checkout()` does not contain `appId: "bedtime-story"`; uses `getDefaultApp()` for its fallback |
| APPS-DEFAULT-APP-01e | `server.js` source for `/app`, `bootstrapLinkedTenant`, `/api/platform/payment-complete`, `/api/billing/checkout` | Defines `getDefaultApp(store)`; none of these handlers contain the `"bedtime-story"` literal; `/app` uses `resolvePrimaryApp(store)` |

### Admin node/notification routes covered (ARCH-API-TESTS-P1)

Closes the last two P1 gaps from `docs/API_FIRST_AUDIT.md` ("Apps: notify-admin,
notifications, mark-linked") — `notify-admin` already had a test; `mark-linked` and
the `GET /api/manage/notifications` list endpoint did not.

| ID | Test | Pass criteria |
|----|------|---------------|
| ARCH-API-TESTS-P1a | `POST /api/manage/nodes/:nodeId/mark-linked` without admin session | `401` |
| ARCH-API-TESTS-P1b | `POST /api/manage/nodes/:nodeId/mark-linked` on a revoked node, with admin session | `200`; node `status === "linked"`, `active === true` |
| ARCH-API-TESTS-P1c | `GET /api/manage/notifications` without admin session | `401` |
| ARCH-API-TESTS-P1d | `GET /api/manage/notifications` with admin session, after `POST /api/manage/notify-admin` | `200`; `notifications[]` includes the just-queued subject |

### Per-app per-tenant quota (ARCH-APP-03)

| ID | Test | Pass criteria |
|----|------|---------------|
| QT-01 | `/api/stories` increments `quotaByApp.used` after success | `used` count increases by `creditCostPerGeneration` (default 1) |
| QT-02 | `/api/stories` returns 402 when tenant is at quota limit | `{ error: "quota_exceeded", appSlug, used, limit, renewalDate: null }` |
| QT-03 | `/api/stories` skips quota check when `limit === 0` | Generation succeeds regardless of `used` count |
| QT-04 | `POST /api/manage/tenants/:id/quota-grant` sets limit | Quota record updated with `limit` and `used: 0`; works with both `id` and `tenantSlug` as path param |
| QT-05 | `GET /api/tenant-portal` includes `quotaByApp` | Response has `quotaByApp` object field |

### App generation queue (ARCH-APP-06)

| ID | Test | Pass criteria |
|----|------|---------------|
| GQ-01 | `POST /api/manage/generate-app` when AI unavailable returns 202 `{ ok: true, queued: true, jobId }` | HTTP 202; `ok: true`; `queued: true`; `jobId` starts with `genjob_`; `appSlug` and `message` present |
| GQ-02 | `GET /api/manage/generation-queue` returns queue with counts | HTTP 200; `queue` is array; `pendingCount`, `runningCount`, `failedCount`, `doneCount` match queue entries |
| GQ-03 | `POST /api/manage/generation-queue/:jobId/retry` resets failed job to pending | HTTP 200; `status: "pending"`; store entry has `attempts: 0` |
| GQ-04 | `generationQueue` persists across store read/write | Queue entry written and re-read from `store.json` intact |
| GQ-05 | Background runner does not dequeue when no AI node reachable | `selectEngine` returns unavailable; runner skips pending jobs; job status remains `pending` |

### AI-generated app screenshot carousels (APPS-SCREENSHOT-COMPOSER-01)

Spec: `docs/APPS_SCREENSHOT_COMPOSER.md`. Reuses `generateImage()` / `applyImageAudienceGuardrails()` (APPS-VISION-01) and `buildLiveImagePrompt()` (`lib/preview-live.js`).

| ID | Test | Pass criteria |
|----|------|---------------|
| SC-01 | `POST /api/manage/apps/:slug/regenerate-screenshots` (admin) | HTTP 202; `{ ok: true, queued: true, jobId }`; `jobId` starts with `genjob_`; queue entry has `jobType: "screenshots"`, `status: "pending"` |
| SC-02 | Same, no admin session | HTTP 401 |
| SC-03 | `runQueuedScreenshotsJob` for a kids/teens-tier app whose prompt matches the explicit/NSFW pattern | Rejects with `statusCode: 403`; no `imageUrl`/`previewMediaSource` written; no `preview-assets` dir created |
| SC-04 | `runQueuedScreenshotsJob` when the images-generations gateway returns a non-2xx | Rejects with `statusCode` from `generateImage()`; existing `previewScenarios[].imageUrl` left untouched |
| SC-05 | `runQueuedScreenshotsJob` on a successful gateway response | Writes `apps/<slug>/public/preview-assets/screenshot-N.png` for each scenario; sets `previewScenarios[N].imageUrl`/`.imageAlt`/`previewMediaSource: "generated"`; stamps `app.previewMediaHash` to `computePreviewMediaHash(app)` |
| SC-06 | `enqueueScreenshotsRefreshJobs(store)` after catalog refresh | Enqueues exactly one `genjob_*` (`jobType: "screenshots"`) per app whose `hero`/`description`/`previewScenarios[].staticOutput` changed since its stored `previewMediaHash`; unchanged apps get no job; changed app's `previewMediaHash` is stamped to the new value |

### Deploy verification (DEPLOY-VERIFY-01)

`/api/health/ready` exposes `gitSha` from the `GIT_SHA` build arg, baked in by
`scripts/redeploy-marketplace.sh` (`docker compose build --build-arg GIT_SHA=$(git rev-parse HEAD)`).
Lets an operator/redeploy script prove the running image matches the pushed commit — see the
2026-06-15 `Datasquiz_Web_AI` stale-build-context incident this guards against
(`Datasquiz_Web_AI/docs/LOOPS.md`).

| ID | Test | Pass criteria |
|----|------|---------------|
| DEPLOY-VERIFY-01 | `GET /api/health/ready` with `process.env.GIT_SHA` set | Response `gitSha` equals the env value (falls back to `"unknown"` when unset) |

### Story generation (T53-T60)

| ID | Test | Pass criteria |
|----|------|---------------|
| T53 | Generate without active membership | 402 with `checkoutUrl` |
| T54 | Generate with active session (local mock) | 200, `story.id` starts with `story_`, `jobId` returned |
| T55 | Clean input passes safety check | `safety.status: "passed"`, `source: "local-mock"` |
| T56 | Harmful input blocked by safety filter | 422, `error` contains "blocked" |
| T57 | Library returns session-scoped stories | All stories belong to current session |
| T58 | Story structure complete | title, pages (≥3), each page has title+text, safety object, cover object |
| T59 | Fetch story by id | Returns correct story for session |
| T60 | Export story | `content-disposition: attachment`, `content-type: application/json` |

### Health checks & config (T61-T65)

| ID | Test | Pass criteria |
|----|------|---------------|
| T61 | Run health check | Returns `health.status`, `health.checks` array (≥5 items), `health.id` |
| T62 | Health check completeness | Includes: app, membership, data_store, ai_mode, admin_password, tenant_activations, engine_resolution, app_catalog |
| T63 | Update platform config | model and monthlyStoryLimit persisted, `updatedAt` updated |
| T64 | Standalone config GET | Returns `providerKeys` array, `fallbackOrder`, `engine` |
| T65 | Standalone config POST | mode, preferredProvider, providerKeys persisted |

### AI routing offline/online contract (AUDIT_a61f554.md — Finding #2)

These gates enforce the target routing contract: `local-mock` is dev-only; linked-node mode must surface 503 when all AI paths fail.

| ID | Test | Pass criteria |
|----|------|---------------|
| OR-01 | `ARCH: generateStory() throws 503 in linked-node mode` | `offlineErr.statusCode = 503` and `offlineErr.aiOffline = true` present in source; local-mock guard comes AFTER the throw |
| OR-02 | `ARCH: standalone block throws 503 when all providers fail` | `standaloneErr.statusCode = 503` and `standaloneErr.aiOffline = true` present in source |
| OR-03 | `ARCH: /api/stories response includes aiAvailable field` | `aiAvailable` and `story.source !== "local-mock"` logic present in source |
| OR-04 | `ARCH: /api/manage/ai-status endpoint exists` | `/api/manage/ai-status` route exists; `aiAvailable`, `activeNodeCount`, `queueLength` in response |
| OR-05 | `ARCH: /api/manage/ai-pool nodeStatus per node` | `nodeStatus`, `heartbeatAgeMs`, `STALE_THRESHOLD_MS`, `onlineCount` all present in source |
| OR-06 | `SPEC: GET /api/manage/ai-status requires admin` | 401 without session |
| OR-07 | `SPEC: GET /api/manage/ai-status with admin` | 200; `aiAvailable` boolean; `engine` string; `activeNodeCount` number; `queueLength` number |
| OR-08 | `SPEC: /api/stories local-mock sets aiAvailable: false` | When `source === "local-mock"`, response `aiAvailable: false` |

**Invariant:** `generateStory()` must never call `localStory()` when `engine.resolved === "linked-node"`. A 503 with `aiOffline: true` is the correct signal for apps to show graceful offline state.

### Platform-core unit tests

| ID | Test | Pass criteria |
|----|------|---------------|
| PC01 | Default marketplace config domain | `shopHost: "apps.datasquiz.com"`, `tenantDomain: ".apps.datasquiz.net"` |
| PC02 | Default app catalog codebases | All under `/mnt/apps/` |
| PC03 | parseTenantHost marketplace host | `isMarketplaceHost: true`, `tenantId: ""` |
| PC04 | parseTenantHost tenant subdomain | `isMarketplaceHost: false`, `tenantId: "acme"` |
| PC05 | selectEngine prefers linked node (auto) | `resolved: "linked-node"` when active node exists |
| PC06 | selectEngine falls back to standalone | `resolved: "standalone"` when no active node |
| PC07 | selectEngine unavailable (linked-only, no nodes) | `resolved: "unavailable"` |
| PC08 | buildNodeBootstrapCommand flags | All storage and repo flags present in output |
| PC09 | buildNodeBootstrapCommand omits bootstrap-time proxy pairing | Command must not emit `--proxyllm-endpoint` |

### Manage UX framework contract (P0-APPS-05 — `e2ec5c6`)

| ID | Test | Pass criteria |
|----|------|---------------|
| MH-01 | ARCH: manage heartbeat polling (`T80c`) | `MANAGE_HEARTBEAT_MS = 5000`; `startManageHeartbeat` interval; `#manageFreshnessFooter` shows seconds-since-update |
| MH-02 | ARCH: manage `?panel=` deep links (`T80c`) | `resolveManagePanelFromUrl` reads `panel` query param; `VALID_MANAGE_PANELS` includes overview/apps/tenants/infrastructure/billing/monitoring/issues/settings |
| CAT-01 | SPEC: catalog `updatedAt` (`T03`) | `GET /api/catalog` returns `{ ok, apps, updatedAt }`; `updatedAt` is ISO-8601 |
| UX-05 | ARCH: toast after catalog pull (`ARCH: shared toast`) | `#actionRefreshCatalog` success path calls `showToast("Catalog refresh requested")`; failure path calls `showToast(error.message, "error")` |

### App library unit tests

| ID | Test | Pass criteria |
|----|------|---------------|
| AL01 | slugifyAppKey normalises names | "Bedtime Story" → "bedtime-story"; "" → "app" |
| AL02 | inferAppRecordFromRepo reads package.json | appId, name, version, codebasePath, staticDir extracted |
| AL03 | syncDiscoveredApps preserves operator state | active flag and priceCents kept; version updated from disk |
| AL04 | syncDiscoveredApps replaces seeded path | Discovered real path replaces catalogue seed path |
| AL05 | syncDiscoveredApps discovers nested monorepo apps | `apps/*` folder with app metadata is discovered without treating monorepo root as an app |

---

## Alignment with AIPlatformAutomation / Datasquiz_Web_AI

| Pattern | Source | Applied here |
|---------|--------|-------------|
| Two-token node auth (`dqna_` + `dqpa_`) | AIPlatformAutomation bridge | `POST /api/admin/super-admin-nodes/register` persists both; heartbeat validates `dqna_` via Bearer |
| Invite token prefix (`dqapp_` ≡ `dqinv_`) | Datasquiz_Web_AI node_invite_tokens | `createNodeInvite()` in server.js |
| Heartbeat metrics payload | AIPlatformAutomation bridge/server.js | cpuPercent, memoryPercent, diskPercent, activeApps stored on node via `/api/deployment-engine/nodes/:nodeId/heartbeat` |
| Heartbeat `nodeStatus` response | Datasquiz_Web_AI heartbeat endpoint | Returns `"active"` or `"suspended"` |
| Idempotent EBS mount | AIPlatformAutomation Script 1 | `findmnt` check before mount in bootstrap |
| Idempotent registration | AIPlatformAutomation Script 0 | Checks NODE_ENV_FILE for existing CONTROL_PLANE_URL + NODE_ID match |
| Token persistence after registration | AIPlatformAutomation Script 0 | `register_node()` saves `NODE_API_TOKEN` / `PLATFORM_API_TOKEN` to env file |
| Linked-server bridge parity | Datasquiz_Web_AI linked-server contract | App-node bootstrap installs `datasquiz-platform-bridge` on `:8787`; marketplace stays on `:4177` |

## Linked-server bootstrap invariants

- `scripts/0-complete-cleanup.sh --bootstrap` is the canonical linked-server bootstrap entrypoint.
- Bootstrap must only establish server reachability and registration; AI-pool pairing happens afterward from product configuration.
- Bootstrap must install both:
  - `datasquiz-platform-bridge.service` on port `8787`
  - `datasquiz-app-heartbeat.timer`
- `/etc/datasquiz-app-node.env` must contain:
  - `CONTROL_PLANE_URL=https://ai.datasquiz.com`
  - `NODE_ID=<claimed control-plane node id>`
  - `NODE_API_TOKEN=dqna_*`
  - `PLATFORM_API_TOKEN=dqpa_*`
- `scripts/linked-node-heartbeat.sh` must post to:
  - `/api/deployment-engine/nodes/:nodeId/heartbeat`
- Agent-only repair must be:
  - `sudo bash scripts/0-complete-cleanup.sh --setup-agent-user <deploy-user>`

---

## Deployment verification checklist

Use this after a real server deployment:

1. `systemctl status datasquiz-app-marketplace --no-pager`
2. `curl -fsS http://127.0.0.1:4177/health`
3. `curl -fsS http://127.0.0.1:4177/api/health/ready`
4. Confirm `/mnt/portal` is mounted
5. Confirm `/mnt/apps` is mounted
6. Confirm `APPSPlatformAutomation` exists at `/mnt/apps/APPSPlatformAutomation`
7. Confirm the expected app folder exists under `/mnt/apps/APPSPlatformAutomation/apps/<slug>`
8. Confirm `/api/catalog` includes Bedtime Story as active when enabled
9. Confirm tenant activation creates `/mnt/portal/<tenantid>`

## Release smoke checklist

1. `ai.datasquiz.com/manage` generates the Apps bootstrap command with `scripts/0-complete-cleanup.sh --bootstrap`.
2. Running that command on the apps host results in:
   - `systemctl is-active datasquiz-platform-bridge` = `active`
   - `curl -fsS http://127.0.0.1:8787/health` = success
   - `systemctl is-active datasquiz-app-heartbeat.timer` = `active`
   - `curl -fsS http://127.0.0.1:4177/api/health/ready` = success
3. `ai.datasquiz.com/manage → Infrastructure → Linked Servers` shows:
   - heartbeat is fresh
   - Ping succeeds
   - Agent Status returns `ready`
4. Only after step 3, operator configures AI Pool and verifies `/api/stories` leaves `local-mock` mode.
5. Ground-truth AI validation:
   - generate a real story request through the marketplace backend,
   - confirm the response source is linked/gateway instead of `local-mock`,
   - confirm a real model/provider answered the request,
   - when multiple AI nodes are active, record which node/gateway handled the request.

## Ground-Truth Validation Rule
Automated tests prove the contract. Live smoke must prove the infrastructure.

Treat these as separate required truths for scenario 7:

1. Programmatic truth:
   - `npm test`
   - `T79c` proves `/api/stories` routes through the linked AI gateway after pairing.
2. Live infrastructure truth:
   - a real AI node answers from the current pool,
   - the response does not fall back to `local-mock`,
   - the selected gateway/node path is observable from logs, response source, or runtime metadata.

If live truth disagrees with the test suite, the deployment is not complete until a regression test is added or corrected.

---

## ProxyLLM key management and catalog refresh (T66-T75)

| ID | Test | Pass criteria |
|----|------|---------------|
| T66 | `GET /api/manage/nodes` security | `proxyllmKey`, `nodeApiToken`, `platformApiToken` NOT in response; `proxyllmKeyConfigured` flag IS present |
| T67 | `POST /api/manage/nodes/:id/set-proxyllm-key` without admin | 401 |
| T68 | `POST /api/manage/nodes/:id/set-proxyllm-key` with admin | 200, `proxyllmKeyConfigured: true`, model persisted; raw key absent from subsequent GET |
| T69 | `POST /api/manage/nodes/unknown/set-proxyllm-key` | 404 |
| T70 | `POST /api/manage/catalog/refresh` without auth | 401 |
| T71 | `POST /api/manage/catalog/refresh` with admin session | 200, `ok: true`, `catalogChanged` boolean, `appsRoot` string, `apps` array |
| T72 | `POST /api/manage/catalog/refresh` with matching `x-catalog-secret` | 200 (webhook path — no admin cookie needed) |
| T73 | `POST /api/manage/catalog/refresh` with wrong secret | 401 |
| T74 | Summary `linkedNodes` strips raw keys | `proxyllmKeyConfigured: true`, no `proxyllmKey` or `nodeApiToken` |
| T75 | ARCH: server.js code invariants | `linkedNodeStory`, `safeNode`, catalog refresh, set-proxyllm-key, `CATALOG_REFRESH_SECRET` all present |


## Image generation gateway (APPS-VISION-01)

| ID | Test | Pass criteria |
|----|------|---------------|
| APPS-VISION-01a | `POST /api/apps/:id/run` with `mode: "image"` | Calls `${gatewayBaseUrl}/api/apps/v1/images/generations` with `Bearer dqna_*` token; returns `images: [{url, b64Json, revisedPrompt}]`, `source: "datasquiz-gateway-image"`, `sourceMetadata.gatewayRoute: "/api/apps/v1/images/generations"` |
| APPS-VISION-01b | Same, app with `targetAudience: "kids"` / `contentRating: "kids-safe"` | Prompt gets child-safe style constraints appended; `X-Model-Tier: low` forced; `X-Preferred-Model` stripped |
| APPS-VISION-01c | Same, app with `targetAudience: "teens"`, prompt matches explicit/NSFW pattern | 403, `error` matches `/not permitted/i`; gateway is **not** called |
| APPS-VISION-01d | Same, `targetAudience: "teens"`, safe prompt | 200; prompt gets teen-safe style constraints appended |
| APPS-VISION-01e | Gateway returns non-2xx (e.g. 502) | Response status mirrors upstream (502); `error` matches `/image generation unavailable/i`; no `images`, no `local-mock` in response (invariant 3.7 — no silent fallback) |
| ARCH | `generateImage`, `applyImageAudienceGuardrails` exist; call `/api/apps/v1/images/generations`; reuse `resolveGatewayNodeToken`; failures say "Image generation unavailable" | `grep` assertions on `server.js` |

`generateImage(prompt, store, preferredNode, options)` mirrors `callGatewayLLM()`: same `resolveGatewayNodeToken()`, `gatewayBaseUrl()`, `gatewayRoutingHeaders()`. Request: `POST {gatewayBaseUrl}/api/apps/v1/images/generations` with `{model, prompt, size?, n?}` and `Authorization: Bearer <nodeApiToken>`. Expected response: `{ data: [{url|b64_json, revised_prompt}] }` (OpenAI images/generations shape). On failure (network error, non-2xx, empty `data[]`, missing token), throws with `statusCode` (502 default, or upstream status) and message prefixed `"Image generation unavailable: "` — never falls back to local/offline image generation.

## AI integration contract

| Path | When used | Auth |
|------|-----------|------|
| `DATASQUIZ_API_BASE_URL/api/tenant/DATASQUIZ_TENANT_ID/v1/chat/completions` | All three env vars set | Bearer `DATASQUIZ_API_KEY` (`dqk_` prefix) |
| `node.proxyllmEndpoint/v1/chat/completions` | Linked node registered with `proxyllmKey` set via `/manage` | Bearer `node.proxyllmKey` |
| Local mock | Neither env vars nor proxyllmKey configured | None |

Priority: `isPlatformConfigured()` → linked-node proxyllmKey → local mock.

Security invariant: `proxyllmKey`, `nodeApiToken`, `platformApiToken` must never appear in any API response. `safeNode()` must be used for all node serialization.

## Catalog refresh verification

```bash
# Admin trigger
curl -X POST http://127.0.0.1:4177/api/manage/catalog/refresh -H "Cookie: nsg_admin=<session>"

# Webhook trigger (GitHub Actions)
curl -X POST http://127.0.0.1:4177/api/manage/catalog/refresh -H "X-Catalog-Secret: <CATALOG_REFRESH_SECRET>"

# Live webhook truth gate on apps.datasquiz.net
# Fails when the token is blank, the mounted repo is missing, API READY is false,
# or the real webhook cannot pull and rescan the catalog.
./scripts/test-catalog-refresh-live.sh
```

## ProxyLLM key wiring verification

```bash
# Set ProxyLLM key after registering an AI node
curl -X POST http://127.0.0.1:4177/api/manage/nodes/<nodeId>/set-proxyllm-key \
  -H "Content-Type: application/json" -H "Cookie: nsg_admin=<session>" \
  -d '{"proxyllmKey": "<litellm-master-key>", "model": "ollama/gemma3:4b"}'

# Verify engine resolves to linked-node
curl -s http://127.0.0.1:4177/api/manage/nodes -H "Cookie: nsg_admin=<session>" | jq '.engine'
```

## Operator Go/No-Go Smoke Checklist

Programmatic tests are necessary but not sufficient for release. On `apps.datasquiz.net`, verify:

1. `curl -fsS http://127.0.0.1:4177/api/health/ready`
2. `./scripts/test-catalog-refresh-live.sh`
3. `APPS_SERVER_URL=https://apps.datasquiz.com ./scripts/test-purchase-flow-live.sh` proves the deployed READY endpoint and customer account routes without creating production tenants.
4. AI-pool discovery and gateway authorization from `/manage`
5. A real tenant purchase and portal activation
6. A real app response with source `linked-node` or `datasquiz-gateway`, not `local-mock`
7. Responding model/provider plus selected node or gateway metadata, including the serving path when multiple nodes are active

## Linked-server live truth gate

Run `bash scripts/test-linked-server-live.sh` on `apps.datasquiz.net`. It verifies the platform bridge service, heartbeat timer, a real heartbeat POST, and public API READY linked-node identity. Run `APPS_SERVER_URL=https://apps.datasquiz.com bash scripts/test-catalog-refresh-live.sh` to prove the private Git key, catalog pull, canonical provenance, and public refresh route.

### Manage header metrics (METRICS-01)

| ID | Test | Pass criteria |
|----|------|---------------|
| METRICS-01a | `buildManageHeaderMetrics` unit contract | Generations from successful `usageLog` rows this month; memberships/MRR from `tenantActivations.status === "active"` only |
| METRICS-01b | `GET /api/manage/summary` includes `headerMetrics` | T10 asserts `headerMetrics.generationsThisMonth` and `activeMemberships` numbers |
| METRICS-01c | ARCH: `renderManageHeaderMetrics` | Hero cards hydrate from `summary.headerMetrics`; `renderUsage` must not overwrite `#metricStories` / `#metricAiMode` |
| METRICS-01d | ARCH: manage ribbon order | `#apps-manage-platform-ribbon` renders above `.manage-metric-grid` in `index.html` |
- **APPS-PREVIEW-DEFAULT-REGRESSION-01** (`test/server.test.js`): app preview demos resolve per scenario index (each chip shows distinct content), non-bedtime apps never fall back to bedtime sample copy, and the use-case-generator preview returns its own content — not the bedtime story.
- **APPS-PREVIEW-VISION-01** (`lib/preview-visuals.js`, `test/server.test.js`): vision/multimodal apps surface curated `imageUrl` screenshots in `GET /api/public/apps/:slug/demo` and the Play Store listing sheet (`renderPreviewMediaBlock`). FakeAI Trainer maps challenge SVGs; image apps map shared `/shared/preview-assets/*` art. Still static (no live GPU in shopfront preview).
- **APPS-PREVIEW-LIVE-02** (`lib/preview-live.js`, `POST /api/public/apps/:slug/demo/live-sample`, `app.js`): rate-limited live gateway samples (2/IP/5min, 15min cache) for vision apps when AI pool linked. Image apps call `/api/apps/v1/images/generations`; FakeAI Trainer gets live coaching text/sceneHtml. Falls back to curated static art on failure. Client hydrates after static demo loads.
- **APPS-REGISTER-DUPLICATE-EMAIL-01** (`test/server.test.js`): a checkout for an email that already has an account is rejected up front with `409` + a `loginUrl` (no fresh create-account token / "set your password" email is ever minted), and all customer-facing links (create-account, portal, login, accessLink) use the resolvable marketplace host `apps.datasquiz.com` via `customerSiteBaseUrl()` instead of the NXDOMAIN per-tenant `<slug>.apps.datasquiz.net` subdomain.
- **APPS-CHECKOUT-UX-01** (`test/server.test.js`): the customer-facing checkout panel keeps the Review → Account → Payment journey but uses B2C copy — no "Tenant URL" label, no unresolvable `.apps.datasquiz.net` hint, a customer-friendly "Workspace name" field, and "customer portal" wording; the logged-in account pill reads "Customer portal".
- **UX-P-04** (`test/server.test.js`): vision-input apps (`requiresVision`) in `vision` mode get an image-understanding system prompt (description + styleSuggestions), and the uploaded image rides as an OpenAI-style `image_url` content part — never stringified into the prompt text (keeps the body under the 1MB cap). Frontend contract (upload input + `type:"vision"` routing) is gated in `APPSPlatformAutomation/scripts/test-apps.js`.
- **ARCH-APP-07 / APP-FRAME-04** (`test/server.test.js`, `test/portal-household-gate.test.js`, `test/cx-frame-gate.test.js`): … **Routing:** kids-only checkout auto-enables `kidsMode` and `/kids` portalUrl; `/portal` client-redirects to `/kids` when `kidsMode` (parent view exempt); manage customer directory toggles kids portal.
- **APPS-CONTEXT-01** (`test/server.test.js`): generated stories are tagged with `appSlug` + `tenantSlug` when persisted (`POST /api/stories`). `GET /api/library` now surfaces tenant memory — for an active member (`session.membershipStatus === "active"`), stories generated by the same tenant under *any* session/device are included (de-duplicated), not just the current browser session; an optional `?appId=<slug>` query param filters history to one app. `GET /api/tenant-portal` exposes `recentActivity` (`{ appSlug, appName, createdAt }` or `null`) reflecting the tenant's most recently generated story, surfaced in the portal "Activity" summary card (`renderPortal()` in `app.js`).
- **DEPLOY-API-01** (`test/server.test.js`): `POST /api/manage/actions/redeploy-marketplace` is the API-first replacement for SSH + `bash scripts/redeploy-marketplace.sh`. Requires an admin session (401 without) and `confirmText: "REDEPLOY MARKETPLACE"` (403 without). On success, it dispatches `{jobType: "redeploy_marketplace", working_dir: <repo root>}` to the local bridge at `PLATFORM_API_BASE_URL` (default `http://host.docker.internal:8788` (not `:8787` — Caddy on 8787 is IP-restricted for SEC-BRIDGE-PRIVATE-01), requires `docker-compose.yml`'s `extra_hosts: host.docker.internal:host-gateway`) using `PLATFORM_API_TOKEN`, which runs the existing `scripts/redeploy-marketplace.sh` (git pull + build with `GIT_SHA` + restart + gitSha self-verification). A `409` from the bridge (a control-plane job already in flight — see bridge `dispatchJob()`'s `controlPlaneJobInFlight` lock) is passed through unchanged. UI: `/manage` → Infrastructure → "Marketplace operations" → "Redeploy marketplace" button (fulfills the `app.js` "redeploy marketplace... without SSH" promise).

### PORTAL-HH-09 — Scheduled digest publish (Email smoke)

`lib/learner-digest-publisher.js` exports `runWeeklyDigestPublish(dataDir, store, deps)`:

- Iterates every tenant directory under `data/learner/{tenant}/`. For each kid profile
  with `computeRollup(events, "weekly").attempts > 0`, composes the weekly digest via
  `lib/learner-digest-composer.js` (AI summary with deterministic fallback) and caches
  it (`learnerStore.saveCachedSummary`).
- Resolves the household's email from `data/learner/{tenant}/household.json`'s
  `digestEmail`, falling back to `store.tenantActivations[].parentEmail` for that
  `tenantSlug`.
- Skips (no crash, recorded in `householdsSkipped`) when: no profiles, no email on
  file, `household.json` has `digestEmailOptOut: true` (default is opt-in), or no
  child had any attempts in the past week.
- Sends one weekly summary email per household via the existing `lib/mailer.js`
  `sendMail` + `lib/email-delivery.js` `assertEmailDelivery` contract (same as
  `deliverActivationMessage`/`sendLocalActivationEmail`) — HTML + text body with
  attempts, accuracy, top weak skill, and the AI parent summary per kid.

**Email smoke gate** (`test/learner-digest-publish.test.js`, `PORTAL-HH-09a`-`e`):
mocks `sendMailFn` and asserts the captured message has the expected `to`/`recipient`,
a subject containing the kid's nickname, and a body/HTML containing the computed
attempts/accuracy figures — plus the opt-out, no-email, and no-events-this-week skip
paths run without throwing.

**Scheduling:** `scripts/run-weekly-digest.js` is the CLI entrypoint, intended for a
systemd timer alongside `datasquiz-app-heartbeat.timer` (see `CLAUDE.md` "Live
deployment state"). Suggested unit names: `datasquiz-app-weekly-digest.service`
(oneshot, `ExecStart=/usr/bin/node <repo>/scripts/run-weekly-digest.js`) +
`datasquiz-app-weekly-digest.timer` (`OnCalendar=Sun *-*-* 20:00:00`). Manual run:
`node scripts/run-weekly-digest.js`; dry run (logs instead of sending):
`DIGEST_DRY_RUN=1 node scripts/run-weekly-digest.js`. Operator installs the systemd
units — not done by this change.

- **PAYMENTS-STRIPE-01** (Apps half — `test/server.test.js`): `GET /api/config` now includes `livePayments: { enabled, stripePublishableKey }`, mirroring Web's `ENABLE_LIVE_PAYMENTS` gate (`livePaymentsConfig()` in `server.js` reads `process.env.ENABLE_LIVE_PAYMENTS`/`STRIPE_PUBLISHABLE_KEY` directly — Apps and Web share a deploy host, so both env vars live in the same `platform.conf`). New `POST /api/billing/marketplace/checkout/:checkoutId/create-intent` proxies to the control plane's identically-named public route (`gatewayBaseUrl(store)`) and is `404` when the flag is off. Client (`app.js`): `mountCheckoutPaymentStep()` branches on `appConfig.livePayments.enabled` — when on, `mountStripeCheckout()` creates the checkout session, calls `create-intent`, lazily loads `js.stripe.com/v3` (`loadStripeJs()`), and mounts a Stripe Elements Payment Element into the existing `#checkout-payment-mount`; on submit it runs `stripe.confirmPayment` then calls `/api/billing/pay` with `{ checkoutId, paymentIntentId }`. When the flag is on but no `stripePublishableKey` is configured, the dummy form is hidden and a "Card payments are temporarily unavailable" notice is shown instead of crashing. When the flag is off (default), the existing `9999.../09/29/999` dummy-card flow (`bindDummy`/`payCheckout`) is unchanged. Tests `PAYMENTS-STRIPE-01a`–`f`: (a) flag-off config shape + dummy flow still 200, (b) flag-on + key configured exposes the publishable key, (c) flag-on + no key returns `stripePublishableKey: null` without error, (d) create-intent is `404` with the flag off, (e/e2) create-intent proxies a mocked `clientSecret` success and passes through a mocked Stripe-not-configured `503`, (f) static source assertions for the Stripe Elements wiring and graceful no-key fallback message. `npm test` 367/0/0.


- **FAKEAI-OFFLINE-01**: Asserts all image/video FALLBACK_CHALLENGES use imageUrl (real photo assets), never bare sceneHtml CSS blobs. Also asserts shared challenge.js checks imageUrl before sceneHtml and guards sceneHtml with !challenge.imageUrl. Apps monorepo npm test 80/0.

- **MOBILE-PWA-01**: PWA manifest served at GET /manifest.json. index.html head includes manifest link and theme-color meta. Touch swipe on hero carousel (featuredSpotlight touchstart/touchend, passive, 40px threshold). 480px CSS breakpoint adds .app-catalog single-column, .featured-preview min-height, hero-title clamp, mobile-hero-thumb max-height. Marketplace npm test 450/2 (2 pre-existing failures: UX-DS-PARITY-01, UX-MC-01).


## ARCH-APPS-STATE-01 Phase 2d — Backup + Restore Drill

### How to run a backup

```bash
bash scripts/backup-marketplace-db.sh
# or specify a custom backup directory:
bash scripts/backup-marketplace-db.sh /mnt/portal/app-marketplace-backups
```

The script dumps `datasquiz_apps` from the `datasquiz-app-marketplace-postgres` container,
compresses with gzip, sets permissions to 600, and prunes old backups keeping the last 7.

### How to restore

```bash
gunzip -c /mnt/portal/app-marketplace-backups/marketplace-<TIMESTAMP>.sql.gz | \
  docker exec -i datasquiz-app-marketplace-postgres psql -U datasquiz datasquiz_apps
```

### Schedule

Operator should run weekly (or set up a cron entry):

```cron
0 3 * * 0  jglaine  bash /home/jglaine/Datasquiz_Apps_AI/scripts/backup-marketplace-db.sh >> /var/log/datasquiz-backup.log 2>&1
```

### MANAGE-CUSTOMERS-SCALE-01: Customer list scalability (2026-06-26)

**Problem:** Customer card grid did not scale to 1000+ users — full card render, no filtering.

**Fix:**
- `GET /api/manage/tenants` now accepts `?q=` search param filtering by email, slug, and name.
- `renderTenants()` in `app.js` replaced card grid with compact table (email | plan | status | last-activity | actions) with client-side search input.
- CSS classes added to `styles.app.css` for the new table structure.

**Gate:** `test/server.test.js`:
- `MANAGE-CUSTOMERS-SCALE-01: GET /api/manage/tenants?q= filters by email`
- `MANAGE-CUSTOMERS-SCALE-01: GET /api/manage/tenants?q= returns empty for no match`

### MANAGE-MONITORING-METRICS-01: Monitoring metrics dashboard (2026-06-26)

**Problem:** Monitoring panel showed health/action log only, not consumption metrics.

**Fix:**
- Added `GET /api/manage/metrics` endpoint returning `{ dailyActiveUsers, appLaunchesThisMonth, topApps: [{appId, launches}], quotaUsage: [{tenantSlug, used, limit}], computedAt }` computed from `store.usageLog`.
- Added metric stat cards (DAU, launches, top 3 apps) at the top of the monitoring panel.
- Action log moved into collapsible "Audit log" sub-section (loads on expand).

**Gate:** `test/server.test.js`:
- `MANAGE-MONITORING-METRICS-01: GET /api/manage/metrics returns required shape`
- `MANAGE-MONITORING-METRICS-01: topApps entries have appId and launches`

### SHOPFRONT-PLAY-SHELVES-01: Play-style horizontal category shelves (2026-06-26)

**Problem:** Shopfront used flat category chips + grid layout, not Play Store-style horizontal shelf browsing.

**Fix:**
-  in  updated: each category renders as a  section with  (title + See all → link) and  wrapping the  horizontal scroll container.
-  updated to use  /  /  classes.
- Added Popular on Datasquiz discovery shelf (top 6 by  + trend score) as the first rail on the unfiltered shopfront.
-  gains , , and  rules.

**Gate:** :
- 
- 
- 

### SHOPFRONT-PLAY-SHELVES-01: Play-style horizontal category shelves (2026-06-26)

**Problem:** Shopfront used flat category chips + grid layout, not Play Store-style horizontal shelf browsing.

**Fix:**
- `renderCategoryRails()` in `app.js` updated: each category renders as a `shop-shelf` section with `shop-shelf-header` (title + "See all →" link) and `shop-shelf-track` wrapping the `ds-scroll-rail` horizontal scroll container.
- `marketplaceRailHtml()` updated to use `shop-shelf-header` / `shop-shelf-track` / `shop-shelf-see-all` classes.
- Added "Popular on Datasquiz" discovery shelf (top 6 by `activeInstalls` + trend score) as the first rail on the unfiltered shopfront.
- `styles.app.css` gains `.shop-shelf-header`, `.shop-shelf-see-all`, and `.shop-shelf-track` rules.

**Gate:** `test/server.test.js`:
- `SHOPFRONT-PLAY-SHELVES-01: index.html has shop-shelf region for category rails`
- `SHOPFRONT-PLAY-SHELVES-01: app.js renders shop-shelf sections for horizontal category shelves`
- `SHOPFRONT-PLAY-SHELVES-01: styles.app.css defines .shop-shelf styles`


### Third audit round -- real operator testing evidence, grounded (2026-07-04, BEDTIME-STORY-IMG-01, VOICE-ICON-STYLE-01, AI-CONTENT-SYNC-HEARTBEAT-01, CAROUSEL-NAV-01)

A 21-page first-hand operator testing document (screenshots, dated 2026-06-27) plus five
AI-generated "product audit" documents were re-read and every specific claim verified
against live code (not assumed true). Most complaints were already fixed by work shipped
between June 27 and July 3 (Customers panel scale, search autofill, AI Composer heartbeat,
fallback-provider card reuse). Four genuinely open items were found and fixed here; a fifth
(BRIDGE-STACK-ACTION-01) is tracked in Web's TESTING.md since the fix lives there.

| ID | Test | Pass criteria |
|----|------|---------------|
| BEDTIME-STORY-IMG-01 | `apps/bedtime-story/test/app.test.js` (APPS monorepo) | `generateScene()` recovers `imageUrl` from the server's real `images[]` array response shape -- previously silently dropped every successfully generated (and billed) illustration; a VM-sandboxed behavioral test proves the parsing, not just that `generateScene` is called |
| VOICE-ICON-STYLE-01 | `apps/school-at-home/test/app.test.js` (APPS monorepo) | `#voiceInputBtn` carries `.voice-input-btn` and `styles.css` defines real chrome for it -- previously a bare unstyled default browser button next to fully-styled controls |
| AI-CONTENT-SYNC-HEARTBEAT-01 | `test/server.test.js` | App Content Sync panel applies the same `effectiveHeartbeat` AI-pool fallback as its sibling AI Composer panel (`UX-AI-COMPOSER-HEARTBEAT-01`) -- previously only the Composer panel was fixed, this one kept showing stale/offline even when the pool was actually live |
| CAROUSEL-NAV-01 | `test/server.test.js` | Trending Now (and Popular/Fresh) carousels render `data-carousel-nav="prev"/"next"` buttons wired to `scrollBy()` on the sibling track, hidden below 720px where touch scroll already works -- previously the only affordance was the OS-native scrollbar, invisible-until-hover on most browsers |

Rejected as already-fixed or unfounded (verification agent findings, not carried into backlog):
Letta 502 (fixed by `AGENT-01`), "10/25 healthy services" (not reproducible in current code),
`/manage` app list scale (fixed by `UX-MANAGE-APPS-LIST-01`), search autofill (fixed
`APPS-SEARCH-AUTOFILL-01`, predates the complaint), AI Composer heartbeat (fixed
`UX-AI-COMPOSER-HEARTBEAT-01`), Fallback AI card duplication (fixed `UX-FALLBACK-AI-CARD-01`),
FakeAI media hover-hide (not reproducible in current code). Logged as backlog research, not
implemented here (need product/design decision, not a bug fix): kids-apps theme
inconsistency (systemic, no theme toggle exists platform-wide), shopfront hero "cycling
actions" being decorative-only by construction (no click handlers were ever wired).


### User lifecycle state (ENG-STATE-01, 2026-07-04)

Pure projection over existing events (story generations + usage log) -- no new mutable
store. Classifies a member as `new`/`active`/`at_risk`/`dormant` from event recency; the
classification changes hero/nudge COPY (tone), never the underlying action/href decision
already made by ENG-MOM-01. Thresholds: active <=7d since last activity, at_risk 7-30d,
dormant >30d (or never engaged and account older than 3 days -- a fresh signup with zero
activity is `new`, not `dormant`).

| ID | Test | Pass criteria |
|----|------|---------------|
| ENG-STATE-01 | `test/lifecycle-state.test.js` (standalone, 8 fixtures) | new/active/at_risk/dormant transitions at each threshold boundary; the most recent of stories/usage wins over the first array entry; malformed timestamps degrade to dormant without throwing |
| ENG-STATE-01 | `test/server.test.js` | `/api/engagement/next-action` carries `lifecycleState` alongside the existing action/href for active and at_risk fixtures; `nextActionKicker()` branches on `lifecycleState` without changing action/href; server calls the pure classifier, not inline recency logic |

Correction to ENG-MOM-02's TODO.md status line during ENG-STATE-01 scoping: it claims
delivery across "library page, app detail/preview pages, and the post-session end screen,"
but only three mount points actually exist (shopfront hero, library banner, portal CTA) --
there is no app-detail or post-session-end hero anywhere in app.js/index.html. ENG-STATE-01
only extends the three real mount points; building a fourth is separate, new UI work, not
covered by this ticket's "reuse existing surfaces" scope.


### Full skill-map projection, parent + child views (ENG-SKILL-01, slices 1 and 2, 2026-07-04)

Scoping found the full per-skill projection was already computed server-side
(`buildMasteryExportSnapshot().skills` — every skill with evidence, numeric mastery %,
domain, band) but never exposed beyond parent-report's/parent-insight's top-3/top-1
truncation, and never rendered as a list anywhere (parent or child). Slice 1 exposed the
existing computation and upgraded the parent view; it added zero new mastery-computation
logic.

Slice 2 (child-facing "My progress" view; skill-gap-anchored recommendation reason on
`/api/engagement/shelves`) reuses the identical `buildMasteryExportSnapshot()` call and the
identical `APP_PRIMARY_SKILLS` reverse-lookup already used for suggestion copy — no second
computation, no new taxonomy. The child view reuses the parent's own row markup: `hydrateSkillMap`'s
inline template was extracted into a shared `skillMapRowsHtml(skills, kicker)` so the parent
skill map and the kids "My progress" strip cannot visually diverge into two renderers, the same
discipline the ENG-PERS-01-CARD-01 grounded fix established for shelf cards. Band-gated to
explorer/skeptic (seedling stays voice+icon only, per LEARN-SHELL-01/02 — no numeric list a
non-reading band can't use). The skill-gap shelf rail reuses the exact same `rail()`/`appCardHtml()`
renderer as every other shelf, not a bespoke card.

| ID | Test | Pass criteria |
|----|------|---------------|
| ENG-SKILL-01 | `test/server.test.js` | `GET /api/family/skills` requires a parent session (401 without); malformed `childId` rejected (400) before touching the filesystem; a fixture with 2 tagged skills returns all of them with numeric `mastery`, not just top-1; parent portal's `hydrateSkillMap()` is additive (never blocks `hydrateParentInsight`) and renders nothing without live data |
| ENG-SKILL-01 slice 2 | `test/server.test.js` | `GET /api/learn/v1/today` carries a full `skills[]` (reusing `buildMasteryExportSnapshot`), empty array (not invented rows) with no `activeChildId`; kids shell's `hydrateKidsTodayGoal` gates "My progress" to explorer/skeptic and calls the shared `skillMapRowsHtml()` (structural: asserts the parent hydrator also calls the same shared function, so the two views cannot diverge); `/api/engagement/shelves` adds `becauseYoureLearning` anchored on the weakest tracked skill, bounded to 6 apps, `null` (not omitted/invented) with no `activeChildId` |


### Operator-reported live bugs, built not deferred (ENG-PERS-01-CARD-01, WS-ACTION-NAV-01, 2026-07-04)

Operator directive, verbatim: "NOTHING IS open or for research or for validation: it's a
scope of work and needs to be built, period. Without this work there CANNOT be operator
testing." Both items below were confirmed live via a real operator screenshot and fixed
immediately, not logged as backlog research.

**ENG-PERS-01-CARD-01:** the "Continue learning"/"Because you use X" shelf cards (ENG-PERS-01)
reused the bare `.app-card` class but only ever render an icon + name + category -- `.app-card`
is a 4-row, `min-height:460px` grid built for the full hero+body+foot catalog card, so the
shelf cards rendered as a title floating over a large empty box. Fixed with a dedicated
`.shelf-card` CSS override (`min-height:0`, `grid-template-rows:none`, its own compact flex
layout) plus an icon so the card isn't just bare text.

**WS-ACTION-NAV-01:** the shopfront hero and manage workspace "action cards" (and the Billing
pill inside the shared `DatasquizWorkspaceShell`) looked exactly like real clickable controls
(same classes, same hover states) but had zero click handling anywhere -- confirmed via the
shared component (`Datasquiz_Web_AI/public/framework/workspace-shell.js`), fixed there since
Apps proxies this file live. Apps' own configs now wire real targets: shopfront Browse →
`#categoryRails`, Purchase → `click:#openCart` (opens the real cart); manage Configure →
the real Infrastructure tab, Compose → the real AI Composer panel, Operate → the real
Marketplace tab.

| ID | Test | Pass criteria |
|----|------|---------------|
| ENG-PERS-01-CARD-01 | `test/server.test.js` | shelf cards carry `.shelf-card` + an icon; `styles.css` overrides `.app-card`'s `min-height`/`grid-template-rows` for `.shelf-card` rather than inheriting the 460px catalog-card grid |
| WS-ACTION-NAV-01 | `test/server.test.js` | Apps' shopfront and manage action-card configs carry real `target` values (`#categoryRails`, `click:#openCart`, `manage-tab:infrastructure`, `#aiComposerPanel`, `manage-tab:apps`) — see `Datasquiz_Web_AI/TESTING.md` for the shared-component behavioral tests (`navigateWorkspaceAction`, button rendering, `bind()` wiring) |

Full suite: 712/712 + 438/438 pass, 0 fail.

---

## E8-S2 Anti-theater rules (TEST-REALITY-01) — binding

A UX / experience contract **may not close** on attribute or copy presence alone.

Allowed close evidence (any one):

1. **Computed-style / layout assertion** via the E8-S4 UX Assertion Engine
   (`shared/ux-assert.js` / Playwright): CTA dominance (area+contrast), focus uniqueness,
   zone reality (non-zero rendered area), font truth (`document.fonts`), feedback latency.
2. **Behavioral event assertion**: companion acknowledgment, TTS/utterance fired, animation
   transform delta, click → state change.
3. **Operator confirm** recorded in the Web `TODO.md` SHIPPED row (who/when/what observed).

Rejected as sole evidence: `grep` for `data-app-zone`, class names, static copy strings,
empty `aria-hidden` markers, or “code path exists”.

### E8-S2 retro-audit note (2026-07-08 Learn rows)

Rows closed on structural evidence on 2026-07-08 remain in the SHIPPED ledger for history,
but experience acceptance is **re-opened** until they pass E8-S4 assertions or an operator
confirm is recorded. Reopening is expected and healthy (plan §1 / matrix test-theater exhibits).

### E8-S3 Unwired-action sweep

Every visible actionable control on shop / portal / learn / manage must have a wired handler.
Harness: `test/unwired-action-sweep.test.js` (structural + optional Playwright crawl).
A no-op click fails the gate.

### CAP-ADOPTION-01: semantic shopfront search (IMPLEMENTED 2026-07-16)

First real consumer of the CAP-EMBED-01 embedding capability — that work shipped fail-closed
routing detection (`GET /api/apps/v1/capability` exposes an honest `embedding` key) but no
endpoint ever actually called an embedding model. Two-repo build:

- **Web** (`routes/apps-gateway.js`): `POST /api/apps/v1/embeddings` proxies to LiteLLM's
  `/v1/embeddings` on an active embedding-carrying node, reusing `resolveAppsLitellmTarget`'s
  existing fail-closed capability routing (mirrors `chat/completions`/`images/generations`).
  Live-verified against ai3: `ollama/nomic-embed-text:latest` returns 768-dim vectors.
- **Apps** (`server.js`): `POST /api/shopfront/semantic-search` — additive fallback ONLY, never
  replaces the existing fast substring search (`shopMatches()` in `app.js`). Embeds the query +
  each active app's searchable text (name/description/tags/sellingPoints, cached in-memory keyed
  by a content hash so unchanged apps are not re-embedded per request), ranks by cosine
  similarity, returns top matches above a 0.35 similarity floor. Fails closed to
  `{ok:true, provenance:"unavailable", suggestions:[]}` (never a 500) if the embedding gateway
  is unreachable — client falls back to the plain empty-search copy.

**Invariants:**
- Public route, no session required (shopfront search is anonymous-safe).
- `query` required (400 otherwise).
- Never fabricates suggestions when the gateway is down — `provenance` field is honest.
- One app's embedding failure does not fail the whole search (skipped, not fatal).

**Regression tests (test/server.test.js):**
- `CAP-ADOPTION-01: semantic search is public (no session required) and requires a query`
- `CAP-ADOPTION-01: semantic search fails closed to an honest empty result when the embedding gateway is unreachable (test env has no live AI pool)`
