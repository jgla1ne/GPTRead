# Datasquiz Apps Loop Contract

This file defines the process for work in the Apps authority checkout. Live state,
prior delivery evidence, and cross-repository sequencing are canonical in
`ds-web:/home/jglaine/Datasquiz_Web_AI/TODO.md`.

## 1. Authority

- Repository: `apps.datasquiz.net:/home/jglaine/Datasquiz_Apps_AI`
- Role: marketplace, customer portal shell, and Apps control plane
- App library: `apps.datasquiz.net:/mnt/apps/APPSPlatformAutomation/apps/<slug>`
- App product docs: `apps.datasquiz.net:/mnt/apps/APPSPlatformAutomation/apps/<slug>/PRD.md`

Do not clone or edit this repository on the Web authority. Work over SSH on
`apps.datasquiz.net`.

## 2. Pickup Order

Read these Apps-authority files in order:

1. `apps.datasquiz.net:/home/jglaine/Datasquiz_Apps_AI/README.md`
2. `apps.datasquiz.net:/home/jglaine/Datasquiz_Apps_AI/CLAUDE.md`
3. `apps.datasquiz.net:/home/jglaine/Datasquiz_Apps_AI/PRD.md`
4. `apps.datasquiz.net:/home/jglaine/Datasquiz_Apps_AI/TODO.md`
5. `apps.datasquiz.net:/home/jglaine/Datasquiz_Apps_AI/docs/LOOPS.md`
6. `apps.datasquiz.net:/home/jglaine/Datasquiz_Apps_AI/TESTING.md`
7. `ds-web:/home/jglaine/Datasquiz_Web_AI/TODO.md` for live cross-repository state

Read `apps.datasquiz.net:/home/jglaine/Datasquiz_Apps_AI/DEPLOYMENT.md` before any
shipping or redeploy operation.

## 3. Iteration Loop

1. Confirm the selected open item in the Web canonical TODO and the Apps-local TODO.
2. Confirm the authority checkout and inspect the existing worktree before editing.
3. Implement one scoped Apps item; preserve unrelated worktree changes.
4. Add or update focused tests for changed behavior.
5. Run the validation required by the changed surface.
6. Review the diff for scope, secrets, generated artifacts, and documentation drift.
7. Commit and push only when the task explicitly includes those operations.
8. Redeploy only when runtime behavior changed and the task explicitly includes it.
9. Update Apps-local open work and the Web canonical TODO without copying live SHAs or
   test totals into this file.

## 4. Validation

For Apps repository behavior changes, run:

```bash
npm test
```

When changing APPS monorepo manifests, shared app-frame assets, or package contracts,
run from the required authority checkout:

```bash
npm run verify:prepush
# or
bash scripts/verify-apps-monorepo.sh
```

Use the current command definitions and expected outcomes from
`apps.datasquiz.net:/home/jglaine/Datasquiz_Apps_AI/TESTING.md`; do not record mutable
pass counts here.

Ref: `Datasquiz_Web_AI/PRD.md` §2.1 + `framework-modules.json` — baseline `mkt-convergence-1.1.0`. MKT-* gates (`MKT-APP-RUNTIME-01`, `MKT-SHOP-CONTRACT-01`, `MKT-MANAGE-UX-01`, `MKT-CHECKOUT-PARITY-01`). **MKT-MOBILE-GATE-01** remains partial (no dedicated MKT test).
