# Datasquiz Five-Repo Loops

This file defines agent pickup, authority hosts, validation, and deployment workflow.
Product/architecture authority is `PRD.md`; product/UX blueprint is
`docs/WORLD_CLASS_PRODUCT_PLAN_2026-07-09.md`; live work authority is `TODO.md`;
gate map is `docs/GATED_TESTS_MAP.md` (zero-error / zero-regression); test doctrine is
`TESTING.md`. Do not copy live SHAs or backlog tables into this file.

## 1. Read order

1. Repository `README.md`.
2. Repository `CLAUDE.md`.
3. Web `PRD.md` (canonical across all five repos).
4. Web `docs/WORLD_CLASS_PRODUCT_PLAN_2026-07-09.md` (experience acceptance).
5. Web `TODO.md` top open item.
6. Web `docs/GATED_TESTS_MAP.md` (local pre-push + GHA).
7. This file.
8. Repository `TESTING.md`.
9. Active epic/spec referenced by the TODO.
10. `DEPLOYMENT_GUIDE.md` only when deploying.

## 2. Authority hosts

| Repository | Role | Authority checkout |
|---|---|---|
| Datasquiz_Web_AI | B2B control plane and canonical docs | ds-web `/home/jglaine/Datasquiz_Web_AI` |
| Datasquiz_Apps_AI | B2C marketplace | `apps.datasquiz.net:~/Datasquiz_Apps_AI` |
| AIPlatformAutomation | AI node bridge/runtime | `ai3.datasquiz.net:~/AIPlatformAutomation` (ai2 when online) |
| APPSPlatformAutomation | App packages/runtime assets | `apps.datasquiz.net:/mnt/apps/APPSPlatformAutomation` |
| Datasquiz_LearnPlatform | learn.datasquiz.com deployment vehicle (engine = Datasquiz_Apps_AI in learn mode; no app code) | `apps.datasquiz.net:~/Datasquiz_LearnPlatform` |

ds-web hosts **only** `Datasquiz_Web_AI`. **NO-CLONE-01:** never create clones,
worktrees, or `.cache/` copies of the other repositories on ds-web (including
`~/Datasquiz_Apps_AI`, `~/APPSPlatformAutomation`, `~/AIPlatformAutomation`,
`/tmp/*`, or agent sandboxes). If a non-authority copy appears, delete it — do
not edit it. Read and edit siblings on their authority hosts through SSH only.

## 3. Survival-mode iteration

Every iteration is one reviewable TODO item:

1. Confirm the top TODO against live code/runtime truth.
2. Align canonical docs before implementation if they are stale.
3. Implement through an existing API/framework path; no recurring SSH-only fix.
4. Add automated behavior coverage.
5. Run the repository gate.
6. Commit one logical change.
7. Push with fresh authorization.
8. Deploy through the platform framework when runtime behavior changed.
9. Verify live readiness and the changed business flow.
10. Update `TODO.md` and relevant docs to the resulting evidence.

If interrupted, leave a clean commit or an explicit dirty-worktree handoff naming files,
tests, blockers, and the next command. Never advance a status merely because code exists.

## 4. Parallel work

Parallelize only disjoint write sets:

- Separate authority repositories are safe parallel lanes.
- New isolated modules/tests are safe when they do not edit shared aggregators.
- Shared files such as Web `app.js`, `TODO.md`, and Apps `server.js` integrate sequentially.
- One agent owns each file set. Agents must preserve unrelated dirty changes.
- Full tests on the Apps host run sequentially to avoid memory pressure.

Use parallel draft, sequential integration: each lane returns changed paths, test evidence,
and risks; the integrating agent reviews before commit.

## 5. Gates

**Canonical map:** `docs/GATED_TESTS_MAP.md` (local pre-push + GHA; zero-error / zero-regression).
Summary:

| Repository | Required local gate | Authoritative GHA |
|---|---|---|
| Datasquiz_Web_AI | `npm run verify:prepush` (+ `verify:4repo-docs` when docs change) | Verify prepush |
| Datasquiz_Apps_AI | `npm run verify:prepush` / `npm test` | Validate Marketplace (+ Browser UI / J-ONBOARD) |
| AIPlatformAutomation | `node --test test/platform.test.js` | Validate Deployment Engine |
| APPSPlatformAutomation | `npm test` (`test-apps.js`) | Validate Apps |
| Datasquiz_LearnPlatform | `bash -n scripts/*.sh` (+ redeploy `--verify-only` live) | Validate Learn Vehicle |

Web `verify:prepush` is finite but the git pre-push hook runs it again. After an identical
manual gate passes on the exact commit, **never** `git push --no-verify` — use `ALLOW_SKIP_VERIFY_PREPUSH=1` only for documented downsize, then `scripts/wait-for-gha.sh` — avoids duplicate
execution. It never substitutes for the manual gate.

Generated Graphviz sources (`docs/architecture.dot`, `docs/processes.dot`, and business-flow
sources) must render before push. Generated SVG is evidence, not editable authority.

## 6. Loop helpers

| Helper | Command | Contract |
|---|---|---|
| LOOP-HELPER-01 | `npm run verify:4repo-docs` | Validate canonical docs, then run Apps `npm test` and APPS package contracts on the Apps authority; any nested failure makes the parent fail. |
| LOOP-HELPER-02 | `npm run test:4repo-all` | Run authority-host gates and write the generated report. |
| LOOP-HELPER-03 | `npm run redeploy:stack` | Redeploy after local green. Not Actions proof — post-push `ci:wait-gha` before SHIPPED. |
| CI-MONITOR-01 | `npm run ci:wait-gha` | Poll Actions to green/timeout; fail-closed without auth (`docs/runbooks/CI_OPERATOR_SETUP.md`). |

The Web repository owns helper scripts. Reports under `docs/generated/` are generated
evidence and must not become a second status ledger.

## 7. Git and hooks

- Every push needs fresh authorization and inline `SSH_AUTH_SOCK` / `GIT_SSH_COMMAND`.
- Never force-push `main`.
- Never revert unrelated worktree changes.
- APPS may use a repository-local `core.hooksPath`; verify it before relying on hooks.
- `post-commit` and pre-push automation are convenience controls, not evidence by themselves.
- Commit messages reference the TODO ID.

## 8. Deployment and live proof

Use API/framework deployment paths. Current examples:

- Web: authenticated `POST /api/admin/server/redeploy-web`.
- AI node sync: authenticated `POST /api/admin/nodes/sync-scripts`.
- AI bridge restart: authenticated deployment-engine `bridge-control` action.
- Apps: marketplace redeploy bridge/script documented in its repository.

After deployment, verify the public readiness endpoint, the deployed Git SHA through
authenticated `/api/internal/health/ready`, and the exact changed user flow. Public
readiness is the exact `{ok,status,checkedAt}` DTO and exposes no deployment fingerprint.
A healthy container does not prove checkout, generation,
routing, or operator behavior.

## 9. Test truth rules

- A behavior change requires a regression test.
- Source greps supplement but do not replace API/behavior coverage.
- Nested tools must propagate failures. If `test-apps.js` prints `FAIL`, a parent verifier
  must exit non-zero; this is tracked as `DOCS-GATE-TRUTH-01` in `TODO.md`.
- Runtime metrics must identify source and freshness. Missing data renders unavailable,
  never catalog/demo values.
- Secrets must never appear in logs, generated reports, fixtures, or documentation.

## 10. Cross-repo contracts

- Web owns tenant identity, billing authority, deployment orchestration, and shared schemas.
- Apps owns B2C catalog, cart, checkout UX, household portal, and entitlements.
- AI owns node bootstrap, bridge execution, service runtime, and deployment tests.
- APPS owns app manifests, app code, shared child runtime, previews, and app-level PRDs.
- Marketplace convergence IDs are defined in `PRD.md` §2.1 and `docs/generated/framework-modules.json`.
- App package validation is `node scripts/test-apps.js`; do not replace it with manifest-only
  checks.

## 11. Current state

Do not maintain a snapshot here. Read the `TODO.md` Live state table and verify it against
authority-host `git rev-parse`, worktree status, public readiness, and current gate output.
