# APPS Catalog Uplift Matrix — generated 2026-07-09

> Generated evidence (audit of `apps:/mnt/apps/APPSPlatformAutomation`), not a status ledger.
> Regenerate with the checklist in `docs/WORLD_CLASS_PRODUCT_PLAN_2026-07-09.md` §9.4 whenever
> an app changes. Gates epic E3 (ONE-EXPERIENCE-01). 24 packages + `_template` at audit time.
> Legend: 4Z REAL = zones on real layout; MARKER = attribute markers incl. empty aria-hidden
> divs; Tokens LOCAL = hardcoded local palette (hex count in styles.css); SHARED = `--surface/--text` remap.

> **2026-07-10 uplift slice:** `fun-fact-generator` + `kid-companion` received companion mount + honesty/narration/XP (APPS `3b56782`). Re-audit grades on next matrix regen.


| App | Audience/rating | Active/CX | 4Z | Companion | Tokens | Voice | Image | Video | Loop | Grade | Uplift (one line) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| fakeai-trainer | kids/kids-safe | active/grad | REAL | shared + own Shield = 2 chars | SHARED (29 hex, phantom Inter) | speaks + STT | live+bank | prefetch + honest bank | full loop + XP HUD + confetti | **B** | single companion identity; token/type alignment; fix preview hover-invisibility |
| bedtime-story | family/kids-safe | active/grad | REAL | shared + text panel + story chars = 3 identities | SHARED (19 hex) | raw speechSynthesis (manifest says enableVoice:false) | live per-page | none | create→read→aloud→library | **B-** | one voice stack; one companion; cinematic mode; generated illustrations |
| school-at-home | kids/kids-safe | active/grad | REAL | shared mounted | SHARED (14 hex) | canned+mic | none | none | real ENTER→…→FINISH phases | **B-** | sensory layer, kid-interactive results, XP parity, immersion pass (E4) |
| image-enhancer | all/kids-safe | active/grad | MARKER | none | LOCAL (13) | none | real vision via runApp | none | upload→enhance→share | **B-** | reward visibility + character |
| image-cartoon-kids | teens/kids-safe | active/grad | MARKER | none | LOCAL (5) | none | real vision via runApp | none | transform + source label | **C+** | reward + character + zones real |
| instant-quiz | kids/kids-safe | **inactive** | NO | none | none | speaks + STT topic | none | none | real loop + celebrate | **C+** | visual shell + graduation (E5-S3, namesake) |
| kid-design-generator | kids/kids-safe | active/grad | MARKER | none | LOCAL (7) | canned+mic | CSS-drawn card (no real image) | none | studio→design→gallery | **C+** | real image gen (E2-S3); reward visibility |
| stay-or-go | adults/general | inactive/grad(!) | NO | none | LOCAL (16) | none | none | none | real charts/reports | **C+** | re-skin to tokens; activate or retire |
| use-case-generator | adults/general | active/grad | NO | none | LOCAL (19) | none | DOM blueprint | none | form→blueprint | **C** | tokens + zones |
| kid-companion | kids/kids-safe | active/grad | MARKER | **none despite name** | LOCAL (12) | canned+mic | none | none | ask→cards→journal | **C-** | become the companion flagship: character w/ memory + spoken answers |
| sd-video-kids | kids/kids-safe | active/grad | MARKER | none | LOCAL (24) | none | static PNGs | fails into jargon ("preview manifest but no playable clip") | brief→steps→clip-or-fallback | **C-** | capacity preflight; kid-worded states; real clip path (E2-S4) |
| birthday-party-generator | family/kids-safe | active/grad | MARKER | none | LOCAL (8) | canned+mic | none | none | one-shot form | **C-** | full scaffold uplift or demote |
| meal-planner | adults+kids-safe (contradiction) | active/grad | MARKER | none | LOCAL (7) | none | none | none | one-shot | **D+** | fix manifest; scaffold uplift or demote |
| career-generator / deep-reflection / property-value / resume-builder / single-mum-companion / spam-master / chores-calculator | adults·family/general | active/grad | NO/MARKER | none | LOCAL (7–24) | none | none | none | identical one-shot skeletons; raw "API error" | **D+** | build the audited journey OR set scaffold:true + strip "graduated" (E10) |
| homework-helper | teens/kids-safe | active/grad | MARKER | none | LOCAL (7) | none | none | none | answer dump, no pedagogy | **D** | multi-turn hint→attempt→verify loop on runApp |
| fun-fact-generator | all (kids UI 5–12)/kids-safe | active/grad | MARKER (2 empty aria-hidden divs) | none | LOCAL (7) | **dead "Read aloud" pill** | none | none | XP invisible+unconditional; "API error: 500" to children; typing wipes result | **D** | worst offender: runApp path, real narration, visible XP, child error copy |
| my-calculator | all/general | active/grad | NO | none | LOCAL (12) | none | none | none | static form; **CX audit promises sliders/PDF/share that don't exist** | **D** | build audit's journey or demote; re-derive cxAuditStatus |
| should-i-stay | adults/general | inactive/grad(!) | NO | none | LOCAL (13) | none | none | none | 4KB scaffold | **D** | retire or merge with stay-or-go (E10) |

## Shared-runtime verdicts (fix once, all apps benefit)

- **Companion** (`shared/companion.js`): emoji div + text bubble + sine "breathing"; 3 canned
  strings/band; auto-greets pre-gesture (speech swallowed by autoplay policy); no memory/name;
  collides with per-app mascots → 2–3 characters per flagship screen. → E4-S3 + E3-S6.
- **Tokens** (`shared/base.css`): color aliases only — no spacing/type/motion scale;
  `--font-body/--font-display` not in base.css (copy-pasted in 19 apps); **"Instrument Sans"
  and "Inter" are never loaded anywhere** — brand typography is fictional platform-wide. → E3-S2.
- **Four-zone CSS** (`.screen-container` etc. with order:1..4): used by **zero** apps; adoption
  is `data-app-zone` attributes, often on empty invisible divs. → E3-S1/S6.
- **Safety path**: `runApp()` guards cover only vision apps + flagships; 16 scaffolds POST to
  bespoke `/api/<slug>` and bypass client-side child-safety + honest errors. → E3-S6 (shell lock).
- **XP**: visible HUD only in fakeai-trainer; scaffolds award XP invisibly & unconditionally;
  session-end panel in only 4 apps. → E3-S3.
- **Voice**: three divergent speechSynthesis stacks (shared voice.js personalities, bedtime raw
  utterances, companion.js's own path); English-only by construction. → E2-S2 + E3.

## Test-theater exhibits (drives E8-S2 retro-audit)

1. Zone contract passes on empty `aria-hidden` divs (fun-fact index.html:14,131); the CSS the
   test asserts is used by no app.
2. Companion test matches optional-chained source text — passes even when companion never loads;
   asserts the literal comment "degrading silently".
3. APP-GRADUATION-02 passes any app whose source *contains the string* `DatasquizShell.runApp`
   → 13 scaffolds ship a cargo-cult no-op call; OM-IMPL-01 "implementation" = app.js ≥ 100 bytes.
4. Graduation "evidence" = self-authored manifest fields incl. marketing-quote `parentReviews`;
   AI-signed CX audits describe nonexistent features (my-calculator).
5. Video gates assert strings (`waitForClip`, `status:"fallback"`) — a catalog where no video
   ever plays stays green.
