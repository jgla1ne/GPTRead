# LEARN-NODE-01 — Dedicated Learn app-node runbook

**Status:** Eng prep complete (2026-07-11). **Execution is OPERATOR** — needs fresh EC2 + DNS.
**Authority:** `apps.datasquiz.net:~/Datasquiz_LearnPlatform`
**Do not:** provision EC2 from this runbook; do not flip DNS until the cutover checklist PASSes.

Companion artifacts:
- Invite / Script-0 request: `LEARN-NODE-01-INVITE-TEMPLATE.md`
- DNS cutover gates: `LEARN-NODE-01-CUTOVER-CHECKLIST.md`
- Vehicle deploy contract: `../../DEPLOYMENT.md`
- Future shopfront path: `LEARN-SHOP-01-CONTRACT.md`

---

## Goal

Stand up a dedicated Learn app-node so `learn.datasquiz.com` leaves the shared apps host, with:

| Gate | Pass condition |
|---|---|
| Ready | `GET https://learn.datasquiz.com/api/health/ready` → 200, `"ok":true` |
| Learn mode | `GET https://learn.datasquiz.com/api/config` includes `"learnMode":true` |
| Deployed SHA | ready `gitSha` == `Datasquiz_Apps_AI` HEAD on the Learn host |
| Linked Servers | Node visible in Web `/manage → Linked Servers` with healthy heartbeat |
| Kids entry | `learn.datasquiz.com` remains the only kid entry (Q34 sealed) |

---

## Preconditions (operator)

1. AWS capacity for one apps-node-class EC2 (t2.medium-class is enough; same sizing as apps).
2. DNS control for `learn.datasquiz.com` (Route53 or current registrar).
3. Web `/manage` access to issue Script-0 (`dqinv_` token) for **Apps server / app-node**.
4. SSH break-glass key for the new host (first bootstrap only).
5. AI pool reachable via `ai.datasquiz.com` / future `ai-node.datasquiz.com` — **do not** point Learn at stopped ai2 (FC-06).

Interim today: `learn.datasquiz.com` already serves host-aware learn mode on the shared apps host. Dedicated node is capacity/isolation, not a product rewrite.

---

## Procedure

### A. Issue invite (Web)

1. Open Web `/manage → Infrastructure → New Server → Apps server`.
2. Fill the invite using `LEARN-NODE-01-INVITE-TEMPLATE.md` (copy fields verbatim where marked).
3. Generate Script-0. Record token id + expiry in the operator log (never commit the token).

### B. Bootstrap host (new EC2)

```bash
# On the fresh EC2 (as the bootstrap user with sudo):
sudo bash scripts/0-complete-cleanup.sh --bootstrap --token dqinv_<token> \
  --control-plane-url https://ai.datasquiz.com --api-endpoint <this-host-public-dns-or-ip> \
  --portal-device <dev> --apps-device <dev> \
  --apps-repo git@github.com:ds-jglaine/APPSPlatformAutomation.git
```

Expect: `/mnt/portal` + `/mnt/apps` mounted, bridge heartbeat → control plane, `server_type='app-node'`.

### C. Learn vehicle

```bash
git clone git@github.com:ds-jglaine/Datasquiz_LearnPlatform.git
bash Datasquiz_LearnPlatform/scripts/bootstrap-learn-platform.sh
```

Pins `NSG_LEARN_MODE=1`, `PUBLIC_HOST=learn.datasquiz.com`, delegates to engine marketplace bootstrap, then verify-only.

### D. Pair AI pool

Same as apps: Web `/manage → Linked Servers → set-proxyllm-key` (or token pairing). Confirm Instant Quiz / companion paths use the shared pool — never a hard-coded ai2 host.

### E. Cutover DNS

Follow `LEARN-NODE-01-CUTOVER-CHECKLIST.md` exactly. Do **not** lower TTL / flip CNAME until checklist pre-flight is green on the **new** host via temporary host header or IP probe.

### F. Post-cutover

```bash
bash Datasquiz_LearnPlatform/scripts/redeploy-learn.sh --verify-only
# or full redeploy:
bash Datasquiz_LearnPlatform/scripts/redeploy-learn.sh
```

Record evidence (ready JSON, config learnMode, Linked Servers screenshot/id) on Web TODO under LEARN-NODE-01 → SHIPPED.

---

## Rollback

1. Point `learn.datasquiz.com` back at the apps host (interim shape).
2. Confirm ready + `learnMode:true` on shared host.
3. Leave the dedicated node registered but idle; do not delete until operator confirms.

---

## Out of scope

- LEARN-SHOP-01 shopfront pay/register flow (product deferred; contract only).
- LEARN-LAUNCH-GATE-01 legal pack.
- New GHA workflows / self-hosted runners.
