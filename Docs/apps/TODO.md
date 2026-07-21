# Datasquiz Apps Platform TODO (satellite)

Updated: 2026-07-21T00:20Z (pointer only, unchanged since 2026-07-16 -- canonical queue below has the real current state, including COMPANION-VOICE-INPUT-01 + COMPANION-DEPTH-01 shipped this session)

> **Canonical queue (wins on conflict):** `web.datasquiz.net:/home/jglaine/Datasquiz_Web_AI/TODO.md` — read **HANDOFF (2026-07-11)** first.
> Product: Web `docs/WORLD_CLASS_PRODUCT_PLAN_2026-07-09.md` · Gates: Web `docs/GATED_TESTS_MAP.md` · Loops: Web `docs/LOOPS.md`

Authority: `apps.datasquiz.net:/home/jglaine/Datasquiz_Apps_AI` · Tip: **`98c9e10`** (pushed, clean) · Gate: `npm test` (**never parallel**).

## HANDOFF pointer
- 2026-07-14 Playwright launch-shell fix shipped: the canonical browser fixture now renders a real `welcomeScreen` + `startButton` launch surface for `bedtime-story`, and the full Apps browser suite is back to 13/13 PASS. Browser proof: `npx playwright test test/browser/shopfront.spec.js test/browser/onboard.spec.js test/browser/manage.spec.js`.

- Local GHA browser parity 8/8 PASS at `654df4f` (Validate Browser UI + J-ONBOARD suites). Real GHA status still unconfirmed — **CI-GH-AUTH-01** is the sole remaining blocker (operator: provision `GH_TOKEN`, template at `~/.config/datasquiz/gh.env.example` on web). Live 2026-07-14 Playwright audit passed 13/13.
- 2026-07-14 product cleanup verified: the family onboarding nickname field now starts blank with a real placeholder, generated app shells no longer prefill `Friend`, and the story/family flows no longer ship canned learner defaults. Browser proof: `test/browser/onboard.spec.js` + `test/browser/shopfront.spec.js` + `node --test test/generated-app-scaffold.test.js test/demo-use-case.test.js test/wave-a-family-onboard.test.js`.
- 2026-07-14 public shopfront trust rule tightened: the public store surface now stays in `Preview mode` unless the browser is actually in a customer flow. Browser proof: `npx playwright test test/browser/shopfront.spec.js`.
- 2026-07-14 preview demo polish shipped: the shared preview/demo pipeline now prefers grounded curated art for `image-enhancer` and `kid-design-generator`, and the Play listing sheet gives `Maybe later` plus empty states a more deliberate treatment. Browser proof: `npx playwright test test/browser/shopfront.spec.js`.
- 2026-07-14 viewport/preview hardening shipped: FakeAI shopfront cards now point at the real photoreal challenge JPG for the mobile hero thumb, the preview-visuals contract keeps FakeAI app-owned while image-enhancer uses shared preview art, and the full Apps suite is green again. Test proof: `npm test`.
- Junk files (`apply-marketplace-caddy.sh` dup, `lib/*.backup`, stale root `server.test.js`, `test-results/`) deleted 2026-07-11 — tree is fully clean.
- **Eng queue: empty.** All STREAM-9 buildable IDs SHIPPED. Remaining rows are product (E10-SIGNOFF-01) or operator (Stripe/TLS/AWS/DNS/CI-GH-AUTH-01).
- Do not spawn new eng work here without re-reading Web HANDOFF first.

## 2026-07-16 shipped / open review debts

- 2026-07-16 shipped note: the storefront preview now leads with a launch-first path, the search box is editable and autofill-hardened, the hero headline stays in premium app-workspace language, and the seedling shell exposes a visible voice rail. Browser proof: `npx playwright test test/browser/shopfront.spec.js`; repo gate: `npm test`. **Superseded same day by `SHOP-IDENTITY-01` below** -- "premium app-workspace language" read like a SaaS admin console to parents; it is now shop language.
- `SHELL-TABS-DEAD-01` (P1, 2026-07-16 live-audit) is SHIPPED: `buildAppsShopWorkspaceConfig()` no longer hands the public storefront's decorative preview mockup the 8 operator admin tabs (Dashboard/Services/Monitoring/Setup/Actions/Credentials/API Keys/Billing) -- those tabs had no `onTabChange` wiring and did nothing when clicked, most alarmingly "Credentials" and "API Keys". Both branches now pass `tabs: []`; the operator `buildAppsManageWorkspaceConfig()` keeps its real 8-tab set untouched. Gate: 2 new tests in `test/server.test.js`. Commit `98c9e10`. Suite green: `npm test`, 515 tests, 0 failures.
- `SHOP-IDENTITY-01` (P2, 2026-07-16 live-audit) is SHIPPED: the adult storefront's "Shared adult workspace" / "A premium app workspace for adults" copy (brand label, hero H1, document title, shop-preview statusLine) read like SaaS/admin infrastructure instead of a family shop. Replaced with shop language ("Family shop - separate from kids apps", "A premium app shop for your family.") across `index.html` and all `app.js` JS-literal duplicates, keeping the intentional adult/kids surface separation. Gate: 1 new test in `test/server.test.js`. Commit `98c9e10`. Suite green: `npm test`, 515 tests, 0 failures.
- `DEMO-CHROME-GHOST-01` (P1, 2026-07-16 live-audit) is SHIPPED (server.js portion; see `APPSPlatformAutomation` TODO.md for the companion-avatar-overlap portion of the same bug): every `/apps/<slug>/` launch page showed an illegible "PREVIEW DEMO / STATIC SAMPLE - NO GPU" banner on what looked like a white panel. Root cause: `mountedAppEnhancementCss()` injected `body { background-image: <grad>, <grad>, inherit; }` -- `inherit` is invalid as one item inside a comma-separated `background-image` list, and because the declaration used `var(--dq-app-accent)` the invalidity is only caught at computed-value time, which resets the whole property to `none` instead of falling back to any earlier rule. That silently erased every mounted app's own dark-theme body background, leaving `body` transparent over the browser's white default canvas. Confirmed live via Playwright screenshot + computed-style dump against `apps.datasquiz.net`. Fixed by dropping the invalid `inherit` and adding an explicit `background-color: var(--surface-2, #0d1a2e)` dark-theme-token fallback. Gate: 1 new test in `test/server.test.js`. Commit `98c9e10`. Suite green: `npm test`, 515 tests, 0 failures.
- `CAP-ADOPTION-01` (first embedding consumer, 2026-07-16) is SHIPPED (backend): `POST /api/shopfront/semantic-search` is an additive fallback for zero-substring-match searches -- never replaces the fast existing substring search. Embeds the query + catalog via new Web gateway route `POST /api/apps/v1/embeddings` (routes/apps-gateway.js, reuses resolveAppsLitellmTarget's existing fail-closed capability routing), ranks by cosine similarity, fails closed to an honest empty result (never a 500) when no node carries an embedding model. Live-verified the underlying LiteLLM call: `ollama/nomic-embed-text:latest` returns 768-dim vectors. Gate: 2 new tests in `test/server.test.js`. Suite green: 515/515. **Still open:** client-side wiring so the storefront actually calls this on a zero-results search (backend-only so far, not yet user-visible).
- `APPS-PREVIEW-DASHBOARD-01` is shipped: the preview dashboard now leads with the launch-first path instead of equal-effort browse cards.
- `APPS-LAUNCH-CHROME-01` is shipped: the dark shell survives launch and does not fall back to washed-out default chrome.
- `APPS-VOICE-INPUT-01` is shipped: the seedling shell now shows a visible voice rail and the learner name remains editable.
- `SHOP-SEARCH-01` is shipped: the shop search is editable, uses `autocomplete="new-password"`, and resists autofill noise.
- `ACCOUNT-STATE-01` is shipped: logged-out users stay in Preview mode and no longer see `$10 membership active`.
- `APPS-AGE-VOICE-01` remains open: the under-7 caregiver-led flow still needs deeper interaction design beyond the visible voice rail.
- `APPS-ART-DIRECTION-01` still needs richer grounded art so the weaker apps read like real products, not placeholder demos.
- `APP-FLAGSHIP-01` still needs one app to become the unmistakable flagship so the catalog turns into something people remember.
- `APPS-RECOMMENDATIONS-01` / `NONFLAGSHIP-CATALOG-01` still need the ecosystem to feel like one coherent product instead of a bundle of isolated apps.

## OPERATOR (do not eng-fake)

SEC-PAYMENT-LIVE-01 · TLS-WILDCARD-01 · ENG-MAG-01 · SRE-APPS-MEM-02 · BOOT-APPS-01 · ENG-RET-01 · CI-GH-AUTH-01 · CI-SELF-HOSTED-RUNNER-01 · FC-06 · `CROSS_REPO_PAT` secret.

## Pickup rule

One Web HANDOFF item per loop. Update **Web** TODO with SHA + evidence after push. Never clone Web onto this host.
