# LEARN-NODE-01 — DNS cutover checklist

Print or copy. Check every box before flipping `learn.datasquiz.com`.
**Authority verify script:** `scripts/verify-learn-cutover.sh`

---

## Pre-flight (new host, before DNS flip)

- [ ] Script-0 completed; `/mnt/portal` and `/mnt/apps` present
- [ ] `Datasquiz_LearnPlatform` bootstrap completed without error
- [ ] Engine `.env` has `NSG_LEARN_MODE=1` and `PUBLIC_HOST=learn.datasquiz.com`
- [ ] Local ready on new host: `curl -fsS http://127.0.0.1:4177/api/health/ready` → ok
- [ ] Local config: `curl -fsS http://127.0.0.1:4177/api/config` includes `"learnMode":true`
- [ ] Caddy site for `learn.datasquiz.com` installed on **new** host (cert may wait for DNS)
- [ ] Bridge heartbeat visible in Web Linked Servers
- [ ] AI pool paired (proxyllm / token); Instant Quiz path does **not** hard-code ai2
- [ ] Optional IP probe: `curl -fsSk --resolve learn.datasquiz.com:443:<NEW_IP> https://learn.datasquiz.com/api/health/ready`
- [ ] `bash scripts/verify-learn-cutover.sh --local` PASS on new host

## DNS flip

- [ ] TTL lowered in advance (if possible) ≥1h before flip
- [ ] Record A/CNAME → new host EIP/DNS
- [ ] Wait for propagation (`dig +short learn.datasquiz.com` shows new target)

## Post-flight (public)

- [ ] `bash scripts/verify-learn-cutover.sh` PASS (public HTTPS)
- [ ] Ready `gitSha` matches engine HEAD on Learn host
- [ ] `learnMode:true` on public `/api/config`
- [ ] Kids entry still only on Learn (Apps `/kids` 301 intact — Q34)
- [ ] Shared apps host still healthy for `apps.datasquiz.com` (no collateral)
- [ ] Evidence pasted to Web TODO (ready JSON excerpt + Linked Servers id)
- [ ] Rollback plan rehearsed: DNS back to apps host if any gate fails within 30m

## Abort criteria (do not proceed / revert immediately)

- Ready not ok or learnMode false after flip
- Linked Servers missing / heartbeat stale
- Apps shopfront or manage regresses on shared host
- Any child-safety / consent gate failure
