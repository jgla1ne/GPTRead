# Learn Node Deployment — LEARN-NODE-01

Same mechanism as every other node. No special cases.

**Eng prep (no EC2):** `docs/ops/LEARN-NODE-01-RUNBOOK.md` ·
`docs/ops/LEARN-NODE-01-INVITE-TEMPLATE.md` ·
`docs/ops/LEARN-NODE-01-CUTOVER-CHECKLIST.md` ·
`scripts/verify-learn-cutover.sh`

## 0. Prerequisites (operator)

- Fresh EC2 host (apps-node sizing; t2.medium-class works like the apps server).
- DNS control for `learn.datasquiz.com`.
- Web-issued Script-0 invite — use the invite template above (do not invent flags).

## 1. Platform bootstrap (once, Web-issued)

Web `/manage → Infrastructure → New Server → Apps server` → generate the Script-0
command and run it on the new host:

```bash
sudo bash scripts/0-complete-cleanup.sh --bootstrap --token dqinv_<token> \
  --control-plane-url https://ai.datasquiz.com --api-endpoint <this-host> \
  --portal-device <dev> --apps-device <dev> --apps-repo git@github.com:ds-jglaine/APPSPlatformAutomation.git
```

This provisions `/mnt/portal` + `/mnt/apps`, the bridge (heartbeat → control plane),
zero-root runtime, and registers the host in `deployment_nodes` as `server_type='app-node'`.

## 2. Learn engine bootstrap (this repo)

```bash
git clone git@github.com:ds-jglaine/Datasquiz_LearnPlatform.git
bash Datasquiz_LearnPlatform/scripts/bootstrap-learn-platform.sh
```

Clones/updates the `Datasquiz_Apps_AI` engine, pins the learn environment
(`NSG_LEARN_MODE=1`, `PUBLIC_HOST=learn.datasquiz.com`), and delegates to the engine's
own marketplace bootstrap. Idempotent.

## 3. DNS + TLS

Point `learn.datasquiz.com` at the new host **only after**
`docs/ops/LEARN-NODE-01-CUTOVER-CHECKLIST.md` pre-flight PASSes.
Caddy issues the certificate via HTTP-01 (site block installed by the engine
bootstrap / `Caddyfile.example` pattern).

Verify:

```bash
bash Datasquiz_LearnPlatform/scripts/verify-learn-cutover.sh --local   # before flip
bash Datasquiz_LearnPlatform/scripts/verify-learn-cutover.sh           # after flip
```

## 4. AI pool link

Same as apps: pair the gateway (`/manage → Linked Servers → set-proxyllm-key` or token
pairing). GPU acceleration arrives automatically when ai2/G5 capacity joins the pool.
**Do not** target stopped ai2 directly (FC-06).

## 5. Redeploys (forever after)

```bash
bash Datasquiz_LearnPlatform/scripts/redeploy-learn.sh
```

or the same API path as apps (`redeploy-marketplace` via the deployment engine).
Verification is built in: readiness 200, deployed gitSha = engine HEAD, `learnMode:true`.

## Interim shape (live today)

Until the dedicated node exists, `learn.datasquiz.com` points at the apps server and the
engine serves it host-aware (LEARN-MODE-02) — identical behavior, zero config.

## Future: shopfront registration (LEARN-SHOP-01)

After the platform refresh, the Learn node registers through the AI shopfront
(register → verify → pay → dashboard-issued bootstrap token) exactly like apps.
Vehicle-safe contract: `docs/ops/LEARN-SHOP-01-CONTRACT.md` (product still deferred).
