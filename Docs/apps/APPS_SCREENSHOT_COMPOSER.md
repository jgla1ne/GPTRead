# APPS-SCREENSHOT-COMPOSER-01 — AI-generated app screenshot carousels

**Status:** ✅ Shipped end to end (§3-6): backend (§3-5, tests SC-01..06) plus Manage UI — regenerate-all-missing button + per-app regenerate action in app.js/server.js.
**Owner repo:** `Datasquiz_Apps_AI` (server-side; reuses Web-linked AI gateway, no new cross-repo API)

## Problem

`GET /api/catalog` returns 21 active apps. Today only 3 of them
(`image-enhancer`, `image-cartoon-kids`, `kid-design-generator`, plus
`fakeai-trainer`'s curated challenge SVGs) carry `visualAssets` /
`previewScenarios[].imageUrl` — see `lib/preview-visuals.js`
(`SHARED_PREVIEW_ASSETS`, `FAKEAI_SCENARIO_ASSETS`). Every other app's
Play Store sheet (`renderPlayStoreScreenshots()` in `app.js`) falls back to
`sceneHtml`/plain text, so the shopfront looks static and "not worth the $".

The rendering side (`ps-screenshots`, `renderPreviewMediaBlock`,
`renderPlayStoreScreenshots`, sample chips) already works correctly once
`previewScenarios[].imageUrl` is populated — **this spec is data-generation
only**, not a new UI component.

## Goal

For every active catalog app, generate 2-3 static screenshot images via the
linked AI gateway (reusing `generateImage()` / APPS-VISION-01), store them
as versioned static assets, and write `imageUrl`/`imageAlt` into each app's
`previewScenarios[]`. Regenerate automatically when the app's manifest
changes (catalog refresh) or on operator demand from `/manage`.

## Design

### 1. Storage location

```
apps/<slug>/public/preview-assets/screenshot-1.png
apps/<slug>/public/preview-assets/screenshot-2.png
apps/<slug>/public/preview-assets/screenshot-3.png
```

Served today via the existing `/apps/:slug/public/` static route — no new
route needed. Committed to `APPSPlatformAutomation` like any other app
asset, so they survive catalog refresh / redeploy and are reviewable in PRs.

### 2. Prompt construction

Reuse `buildLiveImagePrompt(app, demo)` from `lib/preview-live.js` as the
base (already produces a "Marketplace shopfront preview illustration for
<name>. <brief>. Bright, polished, kid-safe when applicable. No text, logos,
or watermarks." prompt). For each of the 2-3 `previewScenarios`, append the
scenario's `scenarioTitle`/`outputTitle` so each generated image is distinct
rather than 3 copies of the same hero shot.

### 3. Generation job

New operator-triggered endpoint, modeled on the existing generation queue
(`POST /api/manage/generate-app` → `genjob_*`, see `GQ-01..03` in
`TESTING.md`):

```
POST /api/manage/apps/:slug/regenerate-screenshots   (admin)
  -> enqueues a genjob_* entry { type: "screenshots", appSlug }
  -> worker calls generateImage(prompt, store, preferredNode, {
       n: 1, size: "1024x1024"
     }) once per previewScenario (sequential, not parallel — gateway
       concurrency budget)
  -> applyImageAudienceGuardrails(app, prompt, ...) runs first, exactly as
     APPS-VISION-01 does for live `mode: "image"` requests — kids/teens
     tiers get the safe-style suffix + forced X-Model-Tier: low, and
     explicit prompts are blocked (403) before any gateway call
  -> on success: decode data[].b64_json (or fetch data[].url), write to
     apps/<slug>/public/preview-assets/screenshot-N.png
  -> on success: PATCH datasquiz-app.json previewScenarios[N].imageUrl =
     "/apps/<slug>/public/preview-assets/screenshot-N.png"
  -> on ANY failure (502/403/network/no node token): leave existing
     imageUrl untouched — lib/preview-visuals.js fallback (SVG / sceneHtml)
     continues to apply. Never block catalog rendering on this job
     (Invariant 3.7, same as APPS-VISION-01).
```

### 4. Automatic regeneration on app update

Hook into the existing catalog-refresh path
(`POST /api/manage/catalog/refresh`, `CLAUDE.md` "Event-driven catalog
refresh"): after `rescan apps/*/datasquiz-app.json`, diff each app's
`hero`/`description`/`previewScenarios[].outputBody` against the last
generation's stored hash (`app.previewMediaHash` — new manifest field). If
changed, enqueue a `screenshots` generation job for that app only. This
keeps the "any app update means shopfront screens update" contract from the
operator's request without regenerating all 21 apps on every refresh.

### 5. Manifest additions (`datasquiz-app.json`)

```jsonc
{
  // existing fields unchanged
  "previewMediaHash": "sha256:...",       // new — hash of hero+description+previewScenarios outputBody
  "previewScenarios": [
    {
      "scenarioTitle": "...",
      "imageUrl": "/apps/<slug>/public/preview-assets/screenshot-1.png", // new — written by job
      "imageAlt": "...",                                                  // new — derived from scenarioTitle
      "previewMediaSource": "generated"                                   // new — distinguishes from "manifest"/"curated-challenge"/"shared-preview"
    }
  ]
}
```

`lib/preview-visuals.js` already has an `enrichDemoScenario()` precedence
chain (`manifest` explicit `imageUrl` > `visualAssets` > curated fallback).
`"generated"` slots into the existing `explicitUrl` branch — no change to
the precedence logic needed, just a new `previewMediaSource` label so
`previewSourceLine()` / `sampleHintCopy()` in `app.js` can show "AI-generated
preview" instead of "Pre-generated sample from the app manifest".

### 6. Manage UI

- `/manage → Apps` per-app row: "Regenerate screenshots" button →
  `POST /api/manage/apps/:slug/regenerate-screenshots`, shows queue status
  via existing `GET /api/manage/generation-queue` (already polled).
- Bulk action: "Regenerate all missing" — enqueues jobs only for apps where
  every `previewScenarios[].previewMediaSource !== "generated"`.

## Tests (new, additive — see `TESTING.md`)

| ID | Test | Pass criteria |
|----|------|---------------|
| SC-01 | `POST /api/manage/apps/:slug/regenerate-screenshots` (admin) | 202, `{ ok: true, queued: true, jobId }` starting with `genjob_` |
| SC-02 | Same, no admin session | 401 |
| SC-03 | Generation job applies `applyImageAudienceGuardrails` for `kids`/`teens` apps | explicit-content prompt → job marked `failed` with 403 reason, no asset written |
| SC-04 | Gateway failure (502/no token) | job marked `failed`, existing `previewScenarios[].imageUrl` unchanged, catalog still renders via `lib/preview-visuals.js` fallback |
| SC-05 | Successful job writes `previewMediaSource: "generated"` and a resolvable `imageUrl` under `apps/<slug>/public/preview-assets/` | manifest round-trip + file existence check |
| SC-06 | `previewMediaHash` change on catalog refresh enqueues exactly one job for the changed app, none for unchanged apps | queue diff before/after refresh |

## Non-goals (this slice)

- No new cross-repo API — everything routes through the existing
  `gatewayBaseUrl()` / `generateImage()` / `resolveGatewayNodeToken()` used
  by APPS-VISION-01.
- No client-side image generation or per-visitor personalization — images
  are generated once (operator/catalog-refresh-triggered) and served static,
  per the operator's "rendered static on the shopfront" requirement.
- No carousel UI changes — `ps-screenshots` / `renderPlayStoreScreenshots`
  already iterate `previewScenarios` and render whatever `imageUrl` is set.

## Related

- `lib/preview-visuals.js` — `enrichDemoScenario()` precedence chain
- `lib/preview-live.js` — `buildLiveImagePrompt()`, audience-aware prompt style
- `server.js` `generateImage()` / `applyImageAudienceGuardrails()` (APPS-VISION-01)
- `TESTING.md` GQ-01..03 — existing generation-queue contract this job type extends
