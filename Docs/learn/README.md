# Datasquiz_LearnPlatform — learn.datasquiz.com

The deployment vehicle for **Datasquiz Learn**, the kids-space e-learning portal for
home-schooled kids ("get ready for tomorrow's world, not yesterday's").

**This repository intentionally contains no application code.** The Learn product is the
`Datasquiz_Apps_AI` engine running in learn mode (`NSG_LEARN_MODE=1`, host-aware
`learn.*`), so B2C apps and the kids space always share one codebase and one behavior
(LEARN-MODE-01/02). This repo owns only what makes a **Learn node**: bootstrap, deploy,
environment contract, and the runbook.

## Canonical truth

- Cross-repo live queue and the LEARN epic: `ds-web:/home/jglaine/Datasquiz_Web_AI/TODO.md`
- Product/architecture: Web `PRD.md` · product/UX blueprint: Web `docs/WORLD_CLASS_PRODUCT_PLAN_2026-07-09.md`
- Governing reconstitution: Web `docs/PLATFORM_PRODUCT_REMEDIATION_MASTER_PLAN_2026-06-27.md` §14
- Engine and its gates: `Datasquiz_Apps_AI` (`npm test` / Validate Marketplace — behavior gate)
- Gate map (all repos): Web `docs/GATED_TESTS_MAP.md` (this vehicle: Validate Learn Vehicle)
- AI node EC2 topology / single entry: Web `docs/AI_NODE_TOPOLOGY.md` (`ai-node.datasquiz.com` → web gateway; Learn Instant Quiz uses same `/api/apps/v1` pool)

## Deployment shapes

| Shape | Mechanism | Status |
|---|---|---|
| Shared (interim) | `learn.datasquiz.com` → apps server; host-aware learn mode | **Live 2026-07-02** |
| Dedicated node (LEARN-NODE-01) | Web `/manage → Infrastructure → New Server → Apps server` Script-0 bootstrap (`dqinv_` token, zero-root, `/mnt/portal` + `/mnt/apps`, bridge heartbeat, `server_type='app-node'`), then `scripts/bootstrap-learn-platform.sh` | **Eng prep ready** — runbook/invite/cutover in `docs/ops/`; EC2+DNS still OPERATOR — see `DEPLOYMENT.md` |
| Shopfront-registered (future) | Learn node registered and paid through the AI shopfront exactly like apps, after the platform refresh | Vehicle-safe contract: `docs/ops/LEARN-SHOP-01-CONTRACT.md` (product deferred) |

## AI capacity (shared pool)

Learn does not run GPU stacks. Generation (e.g. Instant Quiz) uses the same Web Apps
Gateway / LiteLLM pool as Apps: prefer `ai-node.datasquiz.com` once DNS+Caddy exist;
until then `ai.datasquiz.com/api/apps/v1/*`. Defaults and failover:
`Datasquiz_Web_AI/docs/AI_NODE_TOPOLOGY.md`.

**ai2** is intentionally stopped (FC-06). Learn must not target `ai2.datasquiz.net`; use the shared pool via `ai-node` / `ai.datasquiz.com` only.

## Quick start (dedicated node)

```bash
# 1. On a fresh EC2, run the Web-issued app-node bootstrap once (from /manage):
#    sudo bash scripts/0-complete-cleanup.sh --bootstrap --token dqinv_<token> ...
# 2. Then:
git clone git@github.com:ds-jglaine/Datasquiz_LearnPlatform.git
bash Datasquiz_LearnPlatform/scripts/bootstrap-learn-platform.sh
# 3. Redeploys forever after:
bash Datasquiz_LearnPlatform/scripts/redeploy-learn.sh
# Cutover verify (public or --local):
bash Datasquiz_LearnPlatform/scripts/verify-learn-cutover.sh
```
