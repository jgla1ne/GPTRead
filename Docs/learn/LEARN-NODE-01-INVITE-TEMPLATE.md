# LEARN-NODE-01 — Script-0 invite template

Paste into Web `/manage → Infrastructure → New Server → Apps server`.
**Never commit real `dqinv_` tokens.** Replace angle-bracket fields at issue time.

---

## Invite fields

| Field | Value |
|---|---|
| Purpose | Dedicated Learn app-node (LEARN-NODE-01) |
| Server type | Apps server / `app-node` |
| Public hostname (target) | `learn.datasquiz.com` |
| Interim note | DNS stays on shared apps host until cutover checklist PASS |
| Control plane URL | `https://ai.datasquiz.com` |
| API endpoint | `<NEW_EC2_PUBLIC_DNS_OR_EIP>` |
| Portal device | `<portal block device, e.g. /dev/nvme1n1>` |
| Apps device | `<apps block device, e.g. /dev/nvme2n1>` |
| Apps library repo | `git@github.com:ds-jglaine/APPSPlatformAutomation.git` |
| Engine (post Script-0) | `Datasquiz_Apps_AI` via Learn vehicle bootstrap |
| Vehicle repo | `git@github.com:ds-jglaine/Datasquiz_LearnPlatform.git` |
| Operator contact | `<pager / email>` |
| Expiry | `<ISO-8601; prefer ≤24h>` |
| Ticket / change id | `<CHANGE-…>` |

## Generated command shape (do not invent flags)

```bash
sudo bash scripts/0-complete-cleanup.sh --bootstrap --token dqinv_<TOKEN> \
  --control-plane-url https://ai.datasquiz.com \
  --api-endpoint <NEW_EC2_PUBLIC_DNS_OR_EIP> \
  --portal-device <dev> --apps-device <dev> \
  --apps-repo git@github.com:ds-jglaine/APPSPlatformAutomation.git
```

## After Script-0 succeeds

```bash
git clone git@github.com:ds-jglaine/Datasquiz_LearnPlatform.git
bash Datasquiz_LearnPlatform/scripts/bootstrap-learn-platform.sh
```

## Operator log (local only)

```
issued_at:
token_id:          # not the secret
expires_at:
ec2_instance_id:
eip_or_dns:
script0_exit:
bootstrap_learn_exit:
linked_servers_id:
```
