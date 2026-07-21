# Live Product Audit — 2026-07-16 (Playwright, real surfaces, real clicks)

**Method:** headless Chromium (Playwright 1.61) driven against production URLs from the web host.
Every finding below was **observed live**, with screenshots in `~/audit/r2/` on web.datasquiz.net,
console/network capture, and API-level cross-checks on ai3/apps hosts. This is not a code review —
it is what a customer or operator actually saw today. Prior external review (`docs/archive/gpt.md`)
predicted most of these classes blind; this pass proves them with evidence and converts them to
executable TODO rows (IDs below are canonical in `TODO.md`).

**Surfaces driven:** `apps.datasquiz.com` (store + 3 app launches + preview sheets + workspace
shell), `learn.datasquiz.com` (kid first-contact, coach loop), `ai.datasquiz.com` (`/`, `/manage`),
ai3 LiteLLM + bridge KPI, APPS app manifests.

---

## P0 — production-down / trust-destroying (found live)

### BLANK-WEB-01 — control-plane `/` and `/manage` rendered a blank page in production ⚠️ FIXED SAME DAY
- **Observed:** `/manage` rendered **26 DOM nodes** (empty shell). Console: `service-port-validation.js`
  404 (`application/json`) → strict MIME check refused → `app.js` boot chain dead. `/` (shopfront)
  loads the same script → same blank. Live since the morning auto-redeploy of `b534c3f`.
- **Root cause:** PORT-VALIDATE-DRY-01 extracted the validator to
  `public/framework/service-port-validation.js` and referenced it from `index.html`, but never
  registered it in `frameworkJsAssets` (`routes/public-and-internal.js`). The gate only grepped
  `index.html` for the string — **test-theater**: green while production was blank.
- **Fix:** Web `d501488` — asset registered + new class-gate `FRAMEWORK-SCRIPT-SERVE-01`
  (every framework script referenced by `index.html` must be served 200 as JS by the real app).
- **Lesson (binding):** any extraction that adds a browser-loaded asset needs a served-route
  assertion, not a string grep. See TESTING.md §Framework script serving gate.

### MODEL-HINT-DEAD-01 — the only model routing hint in the whole marketplace points at a model that no longer exists
- **Observed:** ai3 LiteLLM serves 20 models including `ollama/gemma3:1b`, `ollama/moondream:1.8b`
  (vision), `ollama/nomic-embed-text:latest` (embedding), `gemini-1.5-flash/pro`. Exactly **one**
  APPS manifest declares `preferredModelTag` — `fakeai-trainer` — and it says `ollama/gemma3:4b`,
  which was **wiped in the ai3 model switch**. Every FakeAI request silently falls back
  (round-robin/cloud), the Apps-side twin of the MODEL-TRICKLE-01 pathology.
- **Fix shape:** correct the manifest to a live tag AND add a cross-repo gate: every
  `preferredModelTag` in APPS manifests must be present in the live capability set (or the gate
  fails with the wipe-vs-manifest drift named). Owner: APPS + Web.

### CAP-ADOPTION-01 — the new model mix is served but never used (operator's 1-day port battle + model switch produced zero product change)
- **Observed:** zero APPS apps reference moondream/vision, nomic-embed, or gemini in manifests or
  runtime calls. `fakeai-trainer` — an "is this photo real or AI-made?" app, the single most
  obvious vision-model consumer on the platform — does not use the vision model at all
  (static curated bank only). Web's CAP-VISION-ROUTE-01 / CAP-EMBED-01 fail-closed routing shipped
  and has **no consumer**.
- **Fix shape (product):** FakeAI photo challenge should call vision (`ollama/moondream:1.8b`) for
  "explain what gives this image away" coaching; Learn/Apps search + recommendations should use
  `nomic-embed`; gemini flash is the designated cheap-fast fallback tier. Each adoption needs its
  own row (see TODO) — this is the highest-leverage product work on the platform: the capacity is
  already paid for and idle.

---

## P1 — flagship-journey killers (customer-visible today)

### SHELL-TABS-DEAD-01 — shopfront "workspace preview" renders 8 tabs; all 8 do nothing
- **Observed:** `#apps-shopfront-workspace-shell` shows Dashboard / Services / Monitoring / Setup /
  Actions / Credentials / API Keys / Billing. Clicked 6 programmatically: `changedContent=false`
  every time. This is the operator's exact report ("clicking billing, monitoring does nothing —
  obvious to a customer"). Dead chrome on the landing page of the store.
- Also: the preview mock renders **two different tab bars** (pill row inside the fake browser +
  a second tab row below it) — duplicated navigation, both inert.
- **Fix shape:** either make tabs swap real preview panes (small static panes are fine — honesty
  rules apply) or remove the tab row entirely. Dead controls are worse than no controls.
- Screenshots: `s1-landing.png`, `s2-workspace-shell.png`, `s3-shell-after-tabs.png`.

### DEMO-CHROME-GHOST-01 — every `/apps/<slug>/` launch opens on a ghost-text panel
- **Observed (school-at-home, fakeai-trainer, bedtime-story):** the top "PREVIEW DEMO" panel paints
  dark-theme text colors on a white panel — headings and body are near-invisible (washed out).
  The mascot sticker overlaps the badge so it reads "REVIEW DEMO". The page below is dark-theme —
  the launch experience is two visibly different products stitched together. This is
  APPS-LAUNCH-CHROME-01 / APPS-THEME-LOSS-01 **live**, on the first screen after "launch".
- Screenshots: `g-bedtime-story-3-after-generate.png`, `g-fakeai-trainer-3-after-generate.png`.

### GREETING-EMPTY-NAME-01 — FakeAI greets every anonymous kid with "Hey , is this real or AI-made?"
- **Observed:** dangling comma, empty name slot, in the header bubble of the flagship-candidate
  app. The canned-name removal (APPS-STATIC-NAMES-01) left the template printing an empty slot.
- **Fix shape:** nameless variant ("Hey! Is this real or AI-made?") + gate banning `"Hey ,"`-class
  empty-slot rendering in app greeting templates.

### LEARN-DEAD-LOOP-01 — Learn's only CTA answers "I do not know yet which option is best" and changes nothing
- **Observed:** the sole primary CTA ("Show me the next step") clicked 3× → companion banner says
  *"I do not know yet which option is best, so let's choose a safe next step."* — and the page
  state does not change. The core companion interaction of the core product is an AI shrug-loop.
- **Also observed on the same screen:** Coach Bee prints six stacked filler lines including the
  literal duplicate *"I'm here when you're ready."* twice in a row (LEARN-COACH-DUP-01);
  the Learner name field is pre-filled `player` (LEARN-NAME-PREFILL-01); total art on the kid
  landing is one 🐝 and one 🧸 emoji; the kid path dead-ends into "Ask a grown-up to set up your
  profile" with no kid-side activity at all (violates the 10-second engagement bar, gpt.md §4).
- Screenshots: `l1-landing.png`, `l1b-scroll1.png`, `l-next-1..3.png`.

### PREVIEW-ART-LETTERBOX-01 — flagship preview sheet shows tiny portrait screenshots floating in huge white cards
- **Observed:** "Opening scene" and every "Worlds" card on the My School at Home sheet: a ~90px
  portrait thumbnail centered in a full-width white rectangle (broken aspect handling), on a dark
  sheet — blinding white boxes with postage stamps inside. World cards below are raw unstyled
  rectangles with concatenated label text ("Class mood check mood reflection").
- Screenshots: `s4-preview-open.png`, `s5-after-generate.png`.

---

## P2 — identity and copy (customer-visible)

### SHOP-IDENTITY-01 — the parent-facing store introduces itself as "Shared adult workspace / premium app workspace"
- **Observed:** header identity "Datasquiz Apps — Shared adult workspace"; hero H1 "premium app
  workspace"; preview tabs offer parents "Credentials" and "API Keys". A parent landing here is
  told they're in an infrastructure product. (The mapAppsShop live path is cleaner than the local
  fallback I fixed earlier today — but the header identity + workspace-shell tab labels still leak
  B2B grammar into B2C. `defaultTabs("dashboard")` is operator IA, not shopper IA.)
- Ties to: BRAND-PROMISE-01, B2B-B2C-MESSAGING-SPLIT-01 (both already in TODO).

### FLAGSHIP-DILUTION-01 — hero badge says "FLAGSHIP APP · 1 OF 4"
- Four rotating flagships = no flagship (gpt.md §14 verbatim). Pick one. The other three are
  "featured", not flagship.

---

## Operator side (/manage) — deferred re-audit
`/manage` was blank all session (BLANK-WEB-01), so monitoring weight, tenant deploy truth, and
action-button verification could not be measured this pass. **MANAGE-REAUDIT-01:** re-run
`~/audit/r2/a4-manage.js` after the `d501488` redeploy and file findings (page weight, monitoring
DOM size, ai2 deploy queue state, stack-action buttons) as follow-up rows. The operator's open
reports remain: ai2 deploy still not executable, ai3 reconfiguration untested from dashboard,
OpenMontage untested (OPENMONTAGE-REDEPLOY-01 row already open).

## What worked (credit where due)
- Store landing loads fast (~3.5s networkidle, 1.07MB, 31 reqs) with zero console errors.
- Learn loads fast (1.4s), zero console errors; the age-band copy intent is visible.
- ai3 model plumbing is genuinely fixed: LiteLLM serves the full 20-model mix including embedding
  + vision + gemini (MODEL-TRICKLE-01 / KPI-MODELS-EMPTY-01 held up).
- Preview grant → demo → run API chain returns 200s (school-at-home) — the pipe works; the
  experience around it doesn't.

## Standing conclusions (bind these to process)
1. **String-grep gates are not experience gates.** BLANK-WEB-01 shipped through a green suite.
   Every UI-boot-path asset and every primary CTA needs a served/behavioral assertion
   (FRAMEWORK-SCRIPT-SERVE-01 pattern; plan E8-S4 assertion engine is the umbrella).
2. **A Playwright pass against production must be part of the release loop** — `~/audit/r2/*.js`
   are reusable; wire them as a post-deploy smoke (AUDIT-LOOP-01).
3. **Capability shipping ≠ capability leverage.** Cross-repo adoption rows must be opened in the
   same wave as any new node capability, or the GPU/model work is dead weight (CAP-ADOPTION-01).
