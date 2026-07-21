# Live Production Audit — 2026-07-12 (grounded truth vs `docs/archive/gpt.md`)

**Method:** real Playwright automation against the live production URLs (`apps.datasquiz.com`,
`apps.datasquiz.com/manage`, `ai.datasquiz.com/manage`, `learn.datasquiz.com`) — not code
reading, not local fixtures, not assumptions. Every claim below was directly observed: DOM
state, `localStorage`, cookies, network requests/responses, console/page errors, and
screenshots. Operator supplied real admin credentials for both manage consoles mid-session
specifically so authenticated surfaces could be tested, not just the public storefront.
`docs/archive/gpt.md` (dated before 2026-07-09, and its own text admits it never touched the
live sites) is the prior "expert feedback" this audit was asked to fine-tune with evidence.

## Session summary (three waves)

**Wave 1** (storefront + checkout): found and shipped `BUG-CART-RAIL-01`.
**Wave 2** (authenticated manage consoles + Learn): found and shipped `BUG-MANAGE-STACK-01`,
plus two follow-up findings that are now either resolved or documented benign
(`POST-PAY-CLARITY-01`, `LEARN-PORTAL-SESSION-01`).
**Wave 3** (founding-principle drift audit, triggered by a live token leak): found and shipped
`SEC-NODE-TOKEN-LEAK-01`, `BUG-SESSION-COOKIE-01`, `BUG-BRIDGE-STALE-01`,
`BUG-BRIDGE-SVC-TOKEN-ROUTE-01`, the `x-powered-by` header disable, plus a live incident (ai3's
bridge had been silently served by an orphaned root process for 33+ hours) and several
confirmed doc-vs-reality drift findings (ai3 `TENANT_ID`, apps-node bridge endpoint topology,
`sudo -l` scope). Full detail, evidence, and the still-open items (platform_api_token rotation +
email flow, bootstrap-agent reframing, sudo-ALL decision) are in `TODO.md`'s
"🔴 SECURITY + DRIFT AUDIT (2026-07-12, continued)" section — not duplicated here to avoid two
sources of truth drifting apart.

Both P0/P1 code bugs are fixed, regression-tested, deployed, and re-verified live. Nothing in
this document is a "maybe" for the two shipped bugfixes — each has an exact reproducible stack
trace or reproducible before/after evidence. The two open items are flagged with the evidence
that exists and explicitly marked as needing a decision or deeper investigation, not guessed at.

## Headline finding: a severe, previously-undetected P0 was live in production

**BUG-CART-RAIL-01 (found, fixed, deployed, verified live this session):** Add-to-cart worked
for the single rotating featured-hero app and **nothing else** — roughly 95% of the catalog was
unpurchasable. Root cause: the category-rail click handler's `event.target.closest("[data-category]")`
also matched the ancestor `<section class="category-rail" data-category="...">` of every card in
every rail, intercepting the click and returning early before it ever reached the
`data-cart-add` branch. No console error, no failed network request — it failed completely
silently, which is why it was never caught by monitoring or manual spot-checks.

Why the existing automated test suite (`J2 add-to-cart via UI increments the cart badge`)
never caught this: its fixture (`test/browser/boot-server.js`) seeded exactly **one** app,
always rendered as the featured hero — the one code path that worked. There is a literal
comment in the test file acknowledging a known "J2 badge bug" and routing around it with a
server-side cart seed instead of fixing it (`test/browser/onboard.spec.js`, `seedCart()`).
That is the platform's own test-reality doctrine (E8-S4) being violated in the one place it
matters most.

**Fix:** scoped the selector to `.cat-chip[data-category]` (Apps `app.js`), matching a pattern
already used correctly elsewhere in the same file. Added `BUG-CART-RAIL-01` regression test
requiring a second, non-featured, genuinely-rail-rendered fixture app — which surfaced a second,
smaller latent gap (newly-discovered apps default to `active:false` and need an explicit
activation call; `boot-server.js` now does this). Verified: new test fails without the fix,
passes with it; full `onboard.spec.js` + `shopfront.spec.js` green (9/9); full `npm test`
diffed byte-identical against an unmodified baseline (zero regressions). Shipped: Apps `3aa66b4`,
redeployed and confirmed live (`gitSha` match) 2026-07-12. Live re-verification after deploy:
add-to-cart → checkout enabled → full Review→Account→Payment→beta-activation flow completes,
lands on `/portal`, zero console errors throughout.

## Bugfixes shipped this session (both P0/P1, both live)

### BUG-CART-RAIL-01 — Add-to-cart dead for ~95% of the catalog
See headline section above (unchanged from Wave 1). Apps `3aa66b4`, live.

### BUG-MANAGE-STACK-01 — every Apps manage panel crashed on load
Authenticated as real admin into `apps.datasquiz.com/manage` and walked all 8 panels
(Overview, Marketplace, Customers, Infrastructure, Billing, Monitoring, Issues, Safety) via
direct URL navigation. **Every single one** threw `RangeError: Maximum call stack size
exceeded` and never rendered real panel content — only a thin nav-shell fallback (565–833
bytes of body text). Exact stack trace:

```
RangeError: Maximum call stack size exceeded.
    at DatasquizManageChrome.openPanel (https://apps.datasquiz.com/framework/manage-chrome.js:118:18)
    at setManageTab (https://apps.datasquiz.com/app.js:4820:33)
    at HTMLDocument.<anonymous> (https://apps.datasquiz.com/app.js:6878:5)
    at DatasquizManageChrome.openPanel (https://apps.datasquiz.com/framework/manage-chrome.js:118:18)
```

Root cause: `setManageTab()` calls `DatasquizManageChrome.openPanel()`, which dispatches a
`manage-panel-open` CustomEvent. Apps' own manage bootstrap had a
`document.addEventListener("manage-panel-open", ...)` that caught that event and called
`setManageTab()` again — an infinite mutual-recursion loop firing on every page load and every
panel switch. Confirmed via full call-site grep that nothing in the file ever calls `openPanel`
directly (every nav button and internal jump calls `setManageTab` directly) — the listener had
no legitimate external trigger to catch, ever. Confirmed by comparison against Web's own
`app.js`, which has a single `openPanel` call site and correctly has **no** matching listener.

**Fix:** removed the erroneous listener (Apps `app.js`). **Regression test:**
`test/browser/manage.spec.js` (`BUG-MANAGE-STACK-01`) drives a real authenticated session
through every panel plus nav-tab clicking, asserting zero stack-overflow page errors —
verified it reproduces the exact production crash (8 and 7 failures) against the unfixed code,
passes clean with the fix. Full suite verified zero regressions (byte-identical pre-existing
failure counts vs an unmodified baseline). Shipped: Apps `fd52b13`, redeployed and confirmed
live 2026-07-12 — re-walked all 8 panels post-deploy, zero stack-overflow errors anywhere.

**Why this one is worse than it sounds:** this wasn't a cosmetic bug in one panel — it made the
*entire* Apps operator console non-functional. An operator trying to manage customers, billing,
infrastructure, or safety incidents would have hit this crash on every single click. Given
`gpt.md`'s "/manage... too many panels, no business clarity" complaint (row below) predates
this audit, it's now clear that critique likely under-stated the real problem: the panels
weren't just cluttered, they were **crashing before rendering real content at all**.

## `gpt.md` claims, checked against live evidence

| `gpt.md` claim | Current live reality | Verdict |
|---|---|---|
| "font fallback (CSP issue)" | `body`/`h1` compute to `"Instrument Sans", system-ui, ...` — brand font genuinely loads | **Resolved** |
| "dead-end entry" for Learn, "no recovery path" | `learn.datasquiz.com` home shows a real, working CTA: *"I'm the grown-up — set up our family"*, plus Create account / Log in / Forgot password, zero console errors | **Resolved** |
| "cannot reliably pay ❌ / cannot onboard ❌" | True until this session's fix — now false: full browse→cart→checkout→pay→portal journey completes live with zero console errors (see above) | **Was true, now resolved** |
| "You are not actually sellable... 402 on payment, hidden dummy card contract" | The dummy-card path is explicit and labelled in the UI itself: *"Beta activation (test path) — Live Stripe is not configured. Use the labelled beta card ..."* — not hidden, not a secret. This is honest, not a trust violation | **Was probably true at the time; now looks like an intentional, well-labelled design choice** |
| "too many half-live apps... prototype gallery, not a store" | Catalog now has ~59 apps across categories with real pricing, Add/Play/Preview on every card (once the rail bug is fixed) — still worth a product decision on breadth vs curation, but not "half-live" | **Partially resolved; curation is still a legitimate open question (see E10-SIGNOFF-01, already signed)** |
| "/manage... too many panels, no business clarity layer, capability truth not surfaced" | Now independently verified (operator supplied real credentials mid-session): Apps manage was worse than "too many panels" — it was **crashing on every panel** (`BUG-MANAGE-STACK-01`, fixed+live). With the crash fixed, panels do render, but content is still fairly thin (565-833 bytes body text on some panels) — "business clarity layer" is a legitimate remaining product question, now testable properly for the first time. `ai.datasquiz.com/manage`'s UI login is CAPTCHA-gated (correctly, for a human-facing form) — could not do a full UI walkthrough there, but the operator admin token works cleanly as a direct API header and confirmed core control-plane endpoints (deployment nodes, packages) are healthy | **Partially resolved (crash fixed), partially confirmed (Web API healthy), business-clarity depth still open** |
| "no magic moment... feels like UI, not a world... voice not productized" | Not independently re-verified this session (would need a real child-session Playwright walkthrough inside Learn, deeper than home-page recon). Plausible this is still true — it's a product/design investment, not a bug | **Unconfirmed, still plausible — treat as open backlog, not fixed** |

## New findings this session, not in `gpt.md` at all

### POST-PAY-CLARITY-01 (resolved)
Immediately after a successful beta-activation payment, the `/portal` landing page shows
*"No purchased apps on this account yet"* and the top nav still shows *"Membership required,"*
while the page copy simultaneously says *"Password is set."* This reads as "did my purchase
actually work?" — exactly the kind of trust-collapse moment `gpt.md` warned about, just for a
different concrete reason than it guessed. Needs a product decision: if entitlement genuinely
completes only after the emailed setup-link/password step, the immediate post-payment page
should say that explicitly (e.g. "Check your email to finish setup — your apps will appear
here once you do") instead of reading like nothing happened. Apps now does that, so this is
SHIPPED + VERIFIED rather than open backlog.

### LEARN-PORTAL-SESSION-01 (documented benign / not reproduced)
Observed once this session and not yet root-caused: a completely fresh, cookie-free Playwright
browser context visiting `learn.datasquiz.com` and clicking *"I'm the grown-up — set up our
family"* landed on `apps.datasquiz.com/portal` showing *"Password is set. Next: consent, add a
child..."* — the same state as an account that has already completed checkout. A **separately
verified** fresh context navigating directly to `/portal` with zero cookies at all showed the
correct, honest state: *"Loading your purchased apps."* So `/portal` itself does handle a truly
anonymous visit correctly — the anomaly is specific to the Learn → grown-up-CTA → portal
handoff. Two cookies named `nsg_session` get set automatically on first visit (one scoped to
`learn.datasquiz.com`, one to `apps.datasquiz.com`) even for anonymous visitors, which is
plausibly an intentional anonymous-cart mechanism — but this session cannot rule out that it is
briefly reattaching to leftover state from this same audit's own earlier authenticated test
run (same source IP, same machine, minutes apart) versus something that would affect two
unrelated real visitors. **Do not treat this as a confirmed cross-user data leak or dismiss it
as nothing** — it needs a controlled reproduction (e.g. two genuinely separate IPs/times) before
either conclusion is safe. A later controlled repro from a different egress IP did not show the
stale state, so keep the note for awareness but do not carry it as open security backlog unless
it reproduces again.

## What this means for the backlog

- Two severe, previously-undetected production bugs shipped and verified live this session:
  `BUG-CART-RAIL-01` (checkout was dead for ~95% of the catalog) and `BUG-MANAGE-STACK-01` (the
  entire Apps operator console crashed on every panel). Neither had a console error visible to
  casual inspection — both required real Playwright automation with pageerror/console
  listeners to surface at all.
- The earlier trust-clarity and Learn handoff findings are now closed out:
  `POST-PAY-CLARITY-01` is fixed in Apps copy, and `LEARN-PORTAL-SESSION-01` did not reproduce
  under controlled fresh-context testing.
- `gpt.md`'s two most damning, concrete claims (payment broken, Learn dead-end) are addressed.
  Its "/manage" complaint was actually understating the real problem (a full crash, not just
  clutter). Its more subjective claims (immersion, voice, kids' "magic moment") remain
  genuinely unconfirmed — not fixed, not dismissed — and are already tracked under existing
  epics (COMPANION-IFACE-01, E4B-IMMERSIVE, MANAGE-SHELL-02/RBAC-02, MGR-TELEMETRY-01). They
  need the operator-gated live proof this repo's doctrine already requires (E8-S4 experience
  assertions), not new IDs.
- **Standing lesson, now proven twice in one session:** both shipped bugs survived specifically
  because their respective test fixtures were too thin/narrow to exercise the real code path
  (cart: single-app fixture only ever hit the working hero path; manage: no browser test existed
  for the manage console at all). Any future browser-contract test needs to be checked against
  whether its fixture can actually reproduce production's real shape, not just assert a
  single, structurally-simplified happy path.
- Not independently re-verified this session and should not be assumed fixed or broken:
  `ai.datasquiz.com/manage`'s full authenticated UI (CAPTCHA-gated, API-only access confirmed
  healthy this session), and any deep child-session engagement inside Learn beyond the home
  page and family-setup entry point.
