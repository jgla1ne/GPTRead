> **Canonical gate map (all 5 repos):** `Datasquiz_Web_AI/docs/GATED_TESTS_MAP.md`.
> This file keeps Apps-specific incident notes; do not fork a second matrix.

# CI gate enforcement (Apps)

## What broke (2026-07-10)

1. **Validate Marketplace** failed because `app.js` regressions landed on `main`:
   - E5-S1 nested `listingSheetHtml` inside `appCardHtml`, breaking the function
     and removing SHOPFRONT-MOBILE-01 `play-now-btn` / `featured.launchPath` CTAs.
   - Checkout panel copy lost the "customer portal" phrase (APPS-CHECKOUT-UX-01).
2. **Authority host had no `pre-push` hook**, so agents could `git push` with
   failing `npm test` and rely solely on GitHub — broken `main` already existed
   before runners finished.
3. Web agents used `SKIP_VERIFY_PREPUSH=1` heavily; CI is the backstop for Web
   `npm test`, but Apps previously had **no local equivalent**.

## What is now enforced

| Layer | Mechanism | Fail-closed behaviour |
|-------|-----------|------------------------|
| Authority pre-push | `scripts/git-hooks/pre-push-apps.sh` → `.git/hooks/pre-push` | Blocks push if `npm run check` or `npm test` fails. **Ignores** `SKIP_VERIFY_PREPUSH`. |
| Validate Marketplace | `.github/workflows/validate-marketplace.yml` | Full `npm test` on ubuntu-latest; fails immediately if `CROSS_REPO_PAT` missing. |
| Validate Browser UI | `.github/workflows/validate-browser-ui.yml` | Playwright on GH runners only. |
| J-ONBOARD Journey Gate | `.github/workflows/journey-onboard.yml` | Real-browser family journey; red until E1-S2 cart/Pay CTA contracts hold (anti-theater). |

