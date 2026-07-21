# LEARN-SHOP-01 — Shopfront registration contract (vehicle-safe prep)

**Status:** Product deferred. This file is **eng prep only** — no pay/register UI, no Stripe, no new EC2.
**Owner when unblocked:** Product + Apps shopfront (same path as apps node registration).

---

## Intent

After platform refresh, a Learn node registers through the **AI shopfront** exactly like an apps node:

`register → verify → pay → dashboard-issued bootstrap token (dqinv_) → Script-0 → Learn vehicle bootstrap`

Until then, LEARN-NODE-01 uses Web `/manage` Script-0 invites (`LEARN-NODE-01-INVITE-TEMPLATE.md`).

---

## Vehicle-safe invariants (do not violate when implementing)

1. **No engine fork.** Learn remains `Datasquiz_Apps_AI` + `NSG_LEARN_MODE=1`.
2. **Same app-node mounts.** `/mnt/portal` + `/mnt/apps`; zero-root runtime.
3. **Same invite primitive.** Shopfront must mint the same `dqinv_` Script-0 token family apps already use — do not invent a Learn-only bootstrap protocol.
4. **Host pin.** Post-bootstrap `PUBLIC_HOST=learn.datasquiz.com` and `NSG_LEARN_MODE=1` stay owned by this vehicle's `bootstrap-learn-platform.sh`.
5. **Kids entry sealed (Q34).** Shopfront is parent/operator facing; kid entry stays `learn.datasquiz.com` only.
6. **Payments.** Live Stripe remains `SEC-PAYMENT-LIVE-01` (operator) — LEARN-SHOP must not ship a dummy-pay path in production.

---

## Acceptance (when product unblocks)

| Check | Evidence |
|---|---|
| Shopfront offers "Learn node" (or apps-server with learn plan) | UI + API |
| Paid order issues `dqinv_` usable by Script-0 | Token redeems once |
| Vehicle bootstrap unchanged except env source | `bootstrap-learn-platform.sh` still pins learn mode |
| Ready + learnMode + Linked Servers | Same gates as LEARN-NODE-01 |
| No second kids portal on apps host | Q34 still holds |

---

## Vehicle polish already in place (this prep)

- Runbook + invite + cutover checklist for the manage-issued path (LEARN-NODE-01).
- `scripts/verify-learn-cutover.sh` shared by manage-issued and future shopfront-issued nodes.
- `learn.env.example` documents the env contract shopfront-issued nodes must still satisfy.

## Explicit non-goals for this prep commit

- Checkout / cart / Stripe wiring
- New manage panels
- DNS or EC2 changes
