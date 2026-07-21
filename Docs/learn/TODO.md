# TODO — Datasquiz_LearnPlatform (satellite)

Updated: 2026-07-15T23:54Z (LEARN-NODE-01 eng prep + LEARN-SHOP-01 vehicle contract; verifier UX refreshed; EC2 still OPERATOR; external customer review in Web docs/archive/gpt.md re-confirmed Learn needs a continuous place, an alive companion, and strict age-band separation)

> **Canonical queue:** `web.datasquiz.net:/home/jglaine/Datasquiz_Web_AI/TODO.md`
> This repo is the **Learn deployment vehicle** only (engine = Datasquiz_Apps_AI learn mode).

Authority: `apps.datasquiz.net:/home/jglaine/Datasquiz_LearnPlatform`

## Repo-local status

| Pri | ID | Status | Acceptance | Blocker |
|---|---|---|---|---|
| — | **LEARN-VEHICLE-01** | **SHIPPED** | Bootstrap/redeploy scripts + CI validate-learn-vehicle; interim `learn.datasquiz.com` on shared apps host | — |
| P0 | **LEARN-NODE-01** | **ENG-PREP** (OPERATOR exec) | Runbook + invite template + cutover checklist + `verify-learn-cutover.sh`; live gate still Ready 200 + `learnMode:true` + Linked Servers after dedicated EC2 + DNS | Fresh EC2 + Script-0 |
| — | **LEARN-SHOP-01** | **VEHICLE-PREP** (product deferred) | `docs/ops/LEARN-SHOP-01-CONTRACT.md` — shopfront must mint same `dqinv_` family; no pay UI in this repo | Product + SEC-PAYMENT-LIVE-01 |
| Launch | **LEARN-LAUNCH-GATE-01** | OPERATOR | Legal/capacity/research pack before non-founder families | Legal + FC-06 |

## Product Learn work (not this repo)

COMPANION-IFACE-01 · E4A live proof · E4B-IMMERSIVE → Web STREAM-9 + Apps/APPS authorities.

## 2026-07-15 external customer review debts

- `LEARN-IMMERSION-01` still needs the Learn journey to feel like one persistent classroom with no page-jump breaks or scene resets.
- `LEARN-COACH-01` / `LEARN-COACH-ESSENTIAL-01` still need the companion to feel alive, continuous, and essential across the first-session journey.
- `LEARN-ONE-FLOW-01` still needs one flagship parent -> pay -> child -> first session path to feel effortless before anything else broadens.
- `LEARN-AGE-BANDS-02` / `LEARN-AGE-FLOW-01` still need hard age-band separation so under-7 flows stay caregiver-led and voice-first instead of reading-heavy.


## SHIPPED / prep evidence

- Vehicle seed + bootstrap/redeploy + CI validate-learn-vehicle.
- Interim `learn.datasquiz.com` on shared apps host.
- **2026-07-12:** LEARN-NODE-01 eng prep (`docs/ops/LEARN-NODE-01-*.md`, `scripts/verify-learn-cutover.sh`); local verifier now fails with a friendly preview-not-running message; LEARN-SHOP-01 vehicle-safe contract.

## Notes

- Do **not** point Learn at stopped ai2 (FC-06 on ai3 runbook only).
- Do not fork Apps engine code here.
- Do not provision EC2 from eng agents — prep only until operator.
