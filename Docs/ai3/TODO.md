# TODO — AIPlatformAutomation (satellite)
Updated: 2026-07-21T00:20Z (pointer only, unchanged since 2026-07-15 -- canonical queue below has the real current state, including this session's OPENMONTAGE-GATEWAY-IMAGE-01 + EXTERNAL-PROVIDER-USAGE-01 work)

> **Canonical queue:** `web.datasquiz.net:/home/jglaine/Datasquiz_Web_AI/TODO.md`
> Topology: Web `docs/AI_NODE_TOPOLOGY.md` · FC-06: `docs/ops/FC-06-AI2-POWER-ON-RUNBOOK.md`
> Gate: `node --test test/platform.test.js` then `./scripts/test/test-all.sh --smoke`
> **ai2 is STOPPED — do not touch runtime.**

Authority: `ai3.datasquiz.net:/home/jglaine/AIPlatformAutomation`

## 2026-07-15 external customer review debts

- `CMD-FAILURE-TAXONOMY-01` / `PORT-ALLOC-VISIBILITY-01` / `T1-EXPORTER-HEALTH-01` still need structured failure and health signals so /manage can lead with next action instead of raw state.
- `MEDIA-VIDEO-01` / `ENG-ART-GPU-01` still need honest fallback behavior and visually strong curated assets so live-vs-curated capability is never muddled.

## Repo-local OPEN pickup

| Pri | ID | Status | Acceptance | Next |
|---|---|---|---|---|
| P1 | **AI-MSG-ROUNDTRIP-01** (live) | OPERATOR/live | Inbound → grounded answer + trace | Eng thin SHIPPED; needs live channel |
| P2 | **MEDIA-VIDEO-01** (capacity) | **SHIPPED** | Health probes pipeline; key-ready honesty; `fallback:curated_bank` | bridge + OpenMontage honesty doc |
| P2 | **ARCH-APPS-VERSION-01** | **SHIPPED** (AI assert) | `lib/apps-version-pin.js` shape/short-match assert | Pin authority remains on APPS host |
| P2 | **ENG-ART-GPU-01** | HELD (+prep deepened) | Live image path | Flags + `/v1/node/image/health` + curated tests; live still FC-06 |

**Eng queue empty** for buildable IDs (Batch C prep SHIPPED). Do not start ai2.

## OPERATOR blocked

| ID | Blocker | Runbook |
|---|---|---|
| **FC-06 / BOOT-AI2-01 / AI-WIPE-01** | No AWS StartInstances creds (**~38%** overall; conditional ~70–80% after power-on) | `docs/ops/FC-06-AI2-POWER-ON-RUNBOOK.md` + `fc06-ai2-health-probes.sh` / `fc06-ai2-rejoin.sh` |
| SEC-BRIDGE-PRIVATE-01 | AWS SG proof | Web verify script |
| SEC-SUPPLY-CHAIN-01 (op) | First cosign attestation | After first signed release |
| DEPLOY-01 | CapEx / policy held | After backlog stable |
| SEC-00 (LiteLLM keys) | Operator rotate | Pair E2-S5 |
| AI Sync secret | `DATASQUIZ_GITHUB_SYNC_KEY` | push skips with notice; dispatch fails clear |

## SHIPPED (Batch C 2026-07-11)

FC-06 deepen (dry-run / health probes / rollback) · ENG-ART-GPU-01 pipeline hooks + feature flags + curated fallback tests · MEDIA-VIDEO/OpenMontage key-ready honesty · Sync workflow secret-missing skip-noise (push) / hard fail (dispatch).

MEDIA-VIDEO-01 capacity · ARCH-APPS-VERSION-01 · E2-S1/S2/S4 · AI-MSG eng thin · SEC-BRIDGE-SCOPE/DEPLOY-LOG · supply-chain code · SRE-AI3-MEMORY · MKT-CONTRACT baseline.

## Pickup rule

Follow Web STREAM-9. **Eng empty.** **Never start ai2 while stopped.**
