# Gated Tests Map — all five repos

> **Canonical.** Cross-repo map of local pre-push gates + GitHub Actions workflows.
> **Policy:** zero error, zero regression — a red gate blocks push/merge; SHIPPED is forbidden
> while authoritative CI is red (or unauthenticated). Product/UX acceptance still lives in
> `docs/WORLD_CLASS_PRODUCT_PLAN_2026-07-09.md` §7 / E8; this file maps *where* gates run.
>
> **Authority hosts:** Web `web.datasquiz.net` · Apps/APPS/Learn `apps.datasquiz.net` ·
> AI `ai3.datasquiz.net`. Never clone sibling repos onto web. SSH only.
>
> **Live SHA stamp (2026-07-10):** Web tip `3ac9ab4`+ · Apps `92b476f` · APPS `06538a7` ·
> Learn `0254734` · AI `7f323b7`. Re-verify with `git rev-parse --short HEAD` on each authority
> before citing — this stamp is directional.

Related: `TESTING.md` (doctrine) · `docs/CI_GATE_ENFORCEMENT.md` (fail-closed history) ·
`docs/LOOPS.md` (agent pickup) · `docs/runbooks/CI_OPERATOR_SETUP.md` (GH auth / runners) ·
`PRD.md` (product/architecture) · `TODO.md` (CI-* operator rows).

---

## 0. Zero-error / zero-regression policy (binding)

| Rule | Meaning |
|------|---------|
| **Local fail-closed** | Pre-push hooks run the repo gate. Bare `SKIP_VERIFY_PREPUSH=1` is **ignored**. Downsize path requires `ALLOW_SKIP_VERIFY_PREPUSH=1` and still runs the unit suite. Never `--no-verify`. |
| **Zero fail** | Gate exit code must be 0. Any failing test blocks the push. |
| **Zero regression** | Do not delete, skip, or weaken an existing assertion to go green. Fix the product or retarget the assertion to the new owner. |
| **CI feedback loop** | After push: `npm run ci:wait-gha` / `scripts/wait-for-gha.sh` (Web + Apps). Do not stamp TODO **SHIPPED** or claim LOOP-03 success while authoritative GHA is red/timeout/unauth — unless `CI_GHA_WAIVER=<id>` is recorded. |
| **Experience > grep** | UI/journey claims close on machine-verifiable experience assertions (plan E8-S4) or recorded operator confirm — not string/attribute greps alone. |
| **Authority truth** | Run gates on the authority host for that repo. Local caches on web (`~/Datasquiz_Apps_AI`, `~/APPSPlatformAutomation`) are stale — do not edit or trust. |

---

## 1. Per-repo gate matrix

| Repo | Authority | Local pre-push | Authoritative GHA | Notes |
|------|-----------|----------------|-------------------|-------|
| **Datasquiz_Web_AI** | `web.datasquiz.net:~/Datasquiz_Web_AI` | `scripts/git-hooks/pre-push-web.sh` → `npm run verify:prepush` then LOOP-03 redeploy | **Verify prepush** (`.github/workflows/test.yml`) = `npm test` on ubuntu-latest / Node 22 | Full `verify:prepush` also runs diagrams, `ui:guard`, bootstrap parity, `test:gates`, Apps mobile parity — SSH-dependent pieces stay local (or self-hosted when runner exists) |
| **Datasquiz_Apps_AI** | `apps.datasquiz.net:~/Datasquiz_Apps_AI` | `scripts/git-hooks/pre-push-apps.sh` → `npm run check` + `npm test` (+ monorepo verify in `verify:prepush`) | **Validate Marketplace** (`validate-marketplace.yml`) + **Validate Browser UI** (`validate-browser-ui.yml`) + **J-ONBOARD** (`journey-onboard.yml`) | Never run Playwright on the 908 MB apps host (SRE-APPS-MEM-02). Needs `CROSS_REPO_PAT` for marketplace. |
| **APPSPlatformAutomation** | `apps:/mnt/apps/APPSPlatformAutomation` | `.githooks/pre-push` → `npm test` (`core.hooksPath=.githooks`) | **Validate Apps** (`validate-apps.yml`) | Also pulled into Apps `verify:prepush` via `scripts/verify-apps-monorepo.sh` |
| **AIPlatformAutomation** | `ai3.datasquiz.net:~/AIPlatformAutomation` | Manual / post-commit discipline: `node --test test/platform.test.js` + `bash -n scripts/*.sh` | **Validate Deployment Engine** (`validate-deployment-engine.yml`) | ai2 stopped — do not touch. Supply-chain: `release-sign.yml` / `sign-release.yml` (operator) |
| **Datasquiz_LearnPlatform** | `apps:~/Datasquiz_LearnPlatform` | No app code — script/doc contract locally: `bash -n scripts/*.sh` | **Validate Learn Vehicle** (`validate-learn-vehicle.yml`) | Engine behavior gated by **Apps** `npm test` / Validate Marketplace |

---

## 2. Local pre-push detail

### 2.1 Web — `npm run verify:prepush`

```
docs:diagrams → ui:guard → test:parity:bootstrap → test:gates → test:parity:apps-mobile → npm test
```

| Step | What |
|------|------|
| `docs:diagrams` | Render `.dot` → `.svg` |
| `ui:guard` | UI contract guard |
| `test:parity:bootstrap` | Bootstrap parity |
| `test:gates` | SSH-dependent gate suite (`TEST_SCOPE=gate`) — needs Apps authority + `ec2-ai` in agent |
| `test:parity:apps-mobile` | Apps mobile layout parity (SSH) |
| `npm test` | Full unit suite (pg-mem; self-contained) |

Hook: `scripts/git-hooks/pre-push-web.sh` (install via `npm run install:git-hooks`).
Post-push: `scripts/git-hooks/post-push-web.sh` → `scripts/wait-for-gha.sh`.

**Downsize (documented only):** `ALLOW_SKIP_VERIFY_PREPUSH=1 SKIP_VERIFY_PREPUSH=1` still runs `npm test`.

### 2.2 Apps — `npm run verify:prepush`

```
docs:diagrams → check → npm test → bash scripts/verify-apps-monorepo.sh
```

Hook: `scripts/git-hooks/pre-push-apps.sh`. Post-push waits on GHA when auth present.
`SKIP_APPS_MONOREPO_VERIFY=1` only when APPS unreachable and manifests untouched.

### 2.3 APPS monorepo — `npm test`

```
node --test test/*.test.js → test-app-ideas.js → test-apps.js → verify-nonroot-ownership.sh
```

### 2.4 AI — CI + local equivalent

```
bash -n scripts/*.sh → node --test test/platform.test.js
```

### 2.5 Learn — vehicle only

```
bash -n scripts/*.sh · README/CLAUDE/DEPLOYMENT/TODO + learn.env.example contract
```

Live Learn behavior = Apps engine in learn mode — gated there.

---

## 3. GitHub Actions inventory

### Web (`Datasquiz_Web_AI`)

| Workflow | File | Trigger | Runner | Gate role |
|----------|------|---------|--------|-----------|
| **Verify prepush** | `test.yml` | push/PR → main | ubuntu-latest | **Authoritative** unit CI |
| Gate tests (self-hosted) | `gate-tests.yml` | **workflow_dispatch only** | self-hosted | SSH gates; dead until CI-SELF-HOSTED-RUNNER-01 |
| Render diagrams | `render-diagrams.yml` | path push | ubuntu-latest | Docs artifact, not a product gate |

### Apps (`Datasquiz_Apps_AI`)

| Workflow | File | Trigger | Runner | Gate role |
|----------|------|---------|--------|-----------|
| **Validate Marketplace** | `validate-marketplace.yml` | push/PR | ubuntu-latest | **Authoritative** `npm test` |
| **Validate Browser UI** | `validate-browser-ui.yml` | push/PR/dispatch | ubuntu-latest | **Authoritative** Playwright |
| **J-ONBOARD Journey** | `journey-onboard.yml` | push/PR | ubuntu-latest | Family acquisition journey |
| Gate Tests (self-hosted) | `gate-tests.yml` | (self-hosted) | apps-datasquiz-net | Dead until runner |
| Catalog Refresh | `catalog-refresh.yml` | path push | ubuntu-latest | Deploy notify, not a test gate |
| Render diagrams | `render-diagrams.yml` | push | ubuntu-latest | Docs |

### APPS (`APPSPlatformAutomation`)

| Workflow | File | Trigger | Runner | Gate role |
|----------|------|---------|--------|-----------|
| **Validate Apps** | `validate-apps.yml` | push/PR → main | ubuntu-latest | **Authoritative** `npm test` |
| Catalog refresh / app ideas / diagrams | sibling ymls | path/schedule | ubuntu-latest | Automation, not zero-regression product gates |

### AI (`AIPlatformAutomation`)

| Workflow | File | Trigger | Runner | Gate role |
|----------|------|---------|--------|-----------|
| **Validate Deployment Engine** | `validate-deployment-engine.yml` | push/PR/dispatch | ubuntu-latest | **Authoritative** platform tests + script syntax |
| sync-ai-node / sign-release / release-sign | sibling ymls | various | — | Deploy/supply-chain (operator) |
| Render diagrams | `render-diagrams.yml` | push | ubuntu-latest | Docs |

### Learn (`Datasquiz_LearnPlatform`)

| Workflow | File | Trigger | Runner | Gate role |
|----------|------|---------|--------|-----------|
| **Validate Learn Vehicle** | `validate-learn-vehicle.yml` | push/PR/dispatch | ubuntu-latest | Script + doc contract |

---

## 4. Cross-repo / optional heavy gates (Web)

| Script / npm | When | Role |
|--------------|------|------|
| `npm run verify:4repo-docs` | Doc/contract changes | LOOP-HELPER-01 alignment (may SSH Apps) |
| `npm run test:4repo-all` | Release / cross-repo | Full 4-repo suite + report |
| `npm run ci:wait-gha` | After every push | Fail-closed Actions poll (webhook-first; gh auth fallback) |

---

## 5. Operator blockers (gates cannot close alone)

| ID | Effect on this map |
|----|--------------------|
| **CI-GH-AUTH-01** | Without `gh` auth, `wait-for-gha` still fail-closes when webhook status is unavailable; provision PAT for fallback/debug |
| **CI-REQUIRED-CHECKS-01** | Until branch protection requires the authoritative workflows, local pre-push is the only hard stop at GitHub |
| **CI-SELF-HOSTED-RUNNER-01** | Self-hosted `gate-tests.yml` stay dispatch-only / dead |
| **SRE-APPS-MEM-02** | Playwright + full Apps suite stay on GitHub runners, never apps host |

---

## 6. Agent checklist (copy into every loop)

1. Edit only on the **authority** host for that repo (SSH for Apps/APPS/Learn/AI).
2. Run the **local pre-push gate** for that repo; fix until **0 fail**.
3. `git push` (hooks installed; no `--no-verify`).
4. `npm run ci:wait-gha` (or Apps equivalent) until green — or record `CI_GHA_WAIVER`.
5. Live-verify the changed flow; stamp `TODO.md` with SHA + evidence.
6. Do not start **ai2** / GPU nodes until operator policy says so.

---

## 7. Doc ownership

| Doc | Owner | Role |
|-----|-------|------|
| **This file** | Web | Canonical gated-test map |
| `TESTING.md` (per repo) | That repo | Doctrine + SPEC detail |
| `docs/CI_GATE_ENFORCEMENT.md` | Web (+ Apps pointer) | Fail-closed history + feedback loop |
| Repo `README.md` | Each repo | Points here + to `PRD.md` / `WORLD_CLASS` |
