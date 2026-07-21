# Doc inventory — stale / conflicting (STREAM-3, 2026-07-10)

> One-time inventory for the docs realign. Actions below are applied in the same change set.
> Canonical set: `PRD.md` · `docs/WORLD_CLASS_PRODUCT_PLAN_2026-07-09.md` ·
> `docs/GATED_TESTS_MAP.md` · `docs/AI_NODE_TOPOLOGY.md` · `TODO.md`.

| Doc | Repo | Issue | Action |
|-----|------|-------|--------|
| `DEPLOYMENT_GUIDE.md` §Architecture | Web | Claimed ai=`g4dn`, ai2=`T3.2xlarge`, two-server only | **Fixed** → match `AI_NODE_TOPOLOGY` (ai3 t3.large, ai2 g4dn STOPPED, ai g5 held) |
| `docs/CI_GATE_ENFORCEMENT.md` | Web | "Verdict: no" feedback loop; stale workflow table | **Fixed** → eng-SHIPPED + pointer to `GATED_TESTS_MAP` |
| `docs/archive/ARCHIVE_README.md` | Web | Claimed empty; `gpt.md` present | **Fixed** — list `gpt.md` as archived |
| Apps `README.md` marketplace flow | Apps | Setup link still `tenantid.apps…/create-account` (E1-S1 apex) | **Fixed** on authority → apex + `tenant=` |
| Apps `PRD.md` banner | Apps | Claimed sole canonical without Web pointer | **Fixed** — Web PRD / WORLD_CLASS / GATED_TESTS_MAP authority |
| Apps `docs/CI_GATE_ENFORCEMENT.md` | Apps | Duplicate matrix drift risk | **Pointer** → Web `GATED_TESTS_MAP` + keep Apps-specific incident notes |
| Learn `README.md` | Learn | Cited deleted `docs/archive/evidence/PRODUCT_ENGAGEMENT_AUDIT_…` | **Fixed** — drop dead link; point to Web PRD / GATED / WORLD_CLASS |
| APPS `README.md` | APPS | No pointer to Web gate map / PRD | **Fixed** — add canonical pointers |
| AI `docs/AI_NODE_TOPOLOGY.md` | AI | Already a pointer | Keep |
| AI `PRD.md` "g5.2xlarge planned" | AI | Size drift vs topology `g5.xlarge` | **Note** in AI README; topology wins |
| Web `TODO.md` live SHAs | Web | Stale (a8d4ad5 / 862b765) | **Fixed** to live authority SHAs |
| Web local `~/Datasquiz_Apps_AI`, `~/APPSPlatformAutomation` | Web | Stale caches | **Do not edit** (LOOPS / WORLD_CLASS §9) |
| `docs/PLATFORM_PRODUCT_REMEDIATION_MASTER_PLAN_2026-06-27.md` | Web | Still governing reconstitution | Keep; product/UX day-to-day = WORLD_CLASS |
| `docs/archive/gpt.md` | Web | External review | Keep archived; do not cite as live |

## Future product vision (grounded)

Unchanged north star from WORLD_CLASS §2–4: world-class kids AI e-learning marketplace
(Play Kids / Khan Kids / Duolingo ABC / Netflix Kids bar) on self-hosted GPU-capable fleet.
Near-term truth: family journey eng SHIPPED; operator Stripe/TLS/GH-auth/ai2 still block full
live G1+G2; media honest on curated/non-GPU paths; GPU lights up via capability probes when
ai2/ai join — no client DNS change once `ai-node` CNAME exists.
