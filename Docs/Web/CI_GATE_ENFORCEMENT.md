# CI gate enforcement (Web + Apps)

> **Canonical gate map:** `docs/GATED_TESTS_MAP.md` (all five repos, zero-error / zero-regression).
> This file is the fail-closed history + feedback-loop contract. Do not fork a second matrix here.

## What broke (2026-07-10)

- Agents pushed many commits with `SKIP_VERIFY_PREPUSH=1`, which skipped the
  local heavy `npm test` suite and relied on GitHub **Verify prepush**.
- That left a window where broken `main` could land before CI finished, and
  trained operators to treat red **Verify prepush** as "expected noise".
- **CI-LOCAL-GHA-DRIFT-01:** two repair rounds stayed locally green because full-history
  clones masked `HEAD~1` pin checks that fail under GHA `fetch-depth: 1`, and authority
  hosts supplied `/mnt/apps` shared assets absent from hosted Playwright. Product-test and
  messaging fixes did not model either environment. Pin checks now deepen shallow clones;
  browser workflows/fixtures explicitly provide shared assets, and local browser parity is
  opt-in via `RUN_BROWSER_GHA_PARITY=1` on a host with sufficient memory.

## What is now enforced (local push)

| Layer | Mechanism | Fail-closed behaviour |
|-------|-----------|------------------------|
| Authority pre-push (Web) | `scripts/git-hooks/pre-push-web.sh` | Full `verify:prepush` by default. `SKIP_VERIFY_PREPUSH=1` alone is **ignored**. Downsize path requires `ALLOW_SKIP_VERIFY_PREPUSH=1` and still runs `npm test`. |
| Authority pre-push (Apps) | `scripts/git-hooks/pre-push-apps.sh` on apps.datasquiz.net | `npm run check` + `npm test`; bare `SKIP_VERIFY_PREPUSH` **ignored**. Playwright stays on GH runners (SRE-APPS-MEM-02). |
| Verify prepush (Web GHA) | `.github/workflows/test.yml` | Self-contained `npm test` on ubuntu-latest / Node 22. |
| Validate Marketplace (Apps GHA) | `.github/workflows/validate-marketplace.yml` | Full `npm test` on ubuntu-latest; needs cross-repo checkout PAT (`CROSS_REPO_PAT`). |
| Validate Browser UI (Apps GHA) | `.github/workflows/validate-browser-ui.yml` | Playwright on ubuntu-latest only. |
| Gate tests (self-hosted) | Web/Apps `gate-tests.yml` | Web: **workflow_dispatch only** until runner exists. Runner **not installed** (CI-SELF-HOSTED-RUNNER-01). |

`SKIP_LOOP_03=1` still skips redeploy after a green local gate; it does **not** skip tests.

## Feedback-loop status (2026-07-10) — webhook-first live poll wired, operator auth remains fallback

**Verdict: eng half SHIPPED; live poll is webhook-first, with CI-GH-AUTH-01 remaining as fallback/debug auth.**

```
local pre-push (fail-closed) → git push → GHA fires
        ↓                         ↓
  LOOP-03 redeploy         post-push → wait-for-gha.sh
  TODO SHIPPED only when   fail-closed on red / timeout / no auth
  GHA green (or waiver)
```

| Check | Truth |
|-------|-------|
| `scripts/wait-for-gha.sh` + `npm run ci:wait-gha` | **Present** — fail-closed, webhook-first |
| Post-push hooks (Web/Apps) | **Wired** — call wait-for-gha |
| LOOP-HELPER-03 | Warns / waits when HEAD on origin + webhook status or fallback auth / `REQUIRE_GHA_GREEN` |
| `gh` auth on web + apps | **Missing** — CI-GH-AUTH-01 (operator fallback/debug) |
| Self-hosted runner | **Absent** — Web `gate-tests.yml` dispatch-only |
| Full workflow matrix | **`docs/GATED_TESTS_MAP.md`** |

Required branch-protection checks: **unverified** without API auth → CI-REQUIRED-CHECKS-01.
Until required, local pre-push is the only hard stop at the GitHub layer.

### Systemic agent anti-pattern (CI-FEEDBACK-01) — forbidden

1. Run local tests (or skip via outdated docs).
2. `git push` and stamp **SHIPPED** / redeploy without reading Actions.
3. Treat red **Verify prepush** / **Validate Marketplace** as noise.

## Fix IDs (canonical TODO)

| ID | Owner | Severity | Status |
|----|-------|----------|--------|
| **CI-GH-AUTH-01** | operator | P0 | Open — fallback/debug auth, not the primary wait-for-gha path |
| **CI-REQUIRED-CHECKS-01** | operator | P0 | Open |
| **CI-SELF-HOSTED-RUNNER-01** | operator | P1 | Open (eng: Web gate-tests dispatch-only) |
| **CI-MONITOR-01** | eng | P0 | **eng-SHIPPED** |
| **CI-FEEDBACK-01** | eng | P0 | **eng-SHIPPED** |
| **CI-GATE-DOC-DRIFT-01** | eng | P1 | **eng-SHIPPED** |
| **CI-APPS-EC2-KEY-WIRE-01** | eng | P2 | **eng-SHIPPED** (secret still operator) |
| **CI-JOURNEY-WF-01** | eng | P2 | **eng-SHIPPED** |

## Operator / agent protocol

```bash
# Webhook-first: use the webhook-fed status when available; GH auth is fallback/debug only.
npm run ci:wait-gha
# waiver only: SKIP_WAIT_FOR_GHA=1 CI_GHA_WAIVER=<id>
```

Do **not** stamp SHIPPED until authoritative hosted checks are green (Web: Verify prepush;
Apps: Validate Marketplace + Validate Browser UI when UI changed). Missing auth → fail-closed.
Operator AC: `docs/runbooks/CI_OPERATOR_SETUP.md`. Full matrix: `docs/GATED_TESTS_MAP.md`.
