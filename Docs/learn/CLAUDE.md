# Datasquiz_LearnPlatform — Agent Guide

## Pickup order (survival mode)

1. `ds-web:/home/jglaine/Datasquiz_Web_AI/TODO.md` — the LEARN epic is the live queue.
2. Web `docs/PLATFORM_PRODUCT_REMEDIATION_MASTER_PLAN_2026-06-27.md` §14 — product contract.
3. This repo's `README.md` + `DEPLOYMENT.md`.
4. The engine: `Datasquiz_Apps_AI` `CLAUDE.md` (all app behavior lives there).

## Invariants — never violate

- **Never fork the engine.** Kids-space behavior is `Datasquiz_Apps_AI` under
  `NSG_LEARN_MODE=1` / `learn.*` host (LEARN-MODE-01/02, tested in the engine suite).
  A Learn behavior change is an engine change with tests, gated by the engine's `npm test`.
- This repo holds deployment logic only: scripts, env contract, runbook, repo-local TODO.
- Storage follows the app-node contract: `/mnt/portal` (marketplace state) and `/mnt/apps`
  (APPSPlatformAutomation library) — same mounts, same zero-root runtime as the apps node.
- The node registers through the platform (Script-0 `dqinv_` token, `server_type='app-node'`);
  SSH is break-glass only. Recurring operations use the same APIs as apps
  (`redeploy-marketplace`, catalog refresh, heartbeats).
- Child-safety, consent, and band contracts are engine + master-plan territory
  (LEARN-JOIN-01, LEARN-SHELL-01, LEARN-LAUNCH-GATE-01). Nothing in this repo may
  weaken them.

## Gates

- Engine behavior: `cd ~/Datasquiz_Apps_AI && npm test` (includes LEARN-MODE tests).
- This repo: `bash -n scripts/*.sh` plus a live verify via `scripts/redeploy-learn.sh`
  (readiness + `learnMode:true`).
