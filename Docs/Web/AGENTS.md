# Datasquiz agent instructions (Web authority)

This repository is the **only** product git checkout allowed on `web.datasquiz.net`.

## NO-CLONE-01 (binding)

**Never** `git clone`, worktree, or copy these authority repos onto web (including
`~/`, `~/Datasquiz_Web_AI/.cache/`, `/tmp`, agent sandboxes, or Cursor worktrees):

| Repo | Authority (SSH write target) |
|---|---|
| Datasquiz_Web_AI | `web.datasquiz.net:/home/jglaine/Datasquiz_Web_AI` (this tree) |
| Datasquiz_Apps_AI | `jglaine@apps.datasquiz.net:~/Datasquiz_Apps_AI` |
| APPSPlatformAutomation | `jglaine@apps.datasquiz.net:/mnt/apps/APPSPlatformAutomation` |
| Datasquiz_LearnPlatform | `jglaine@apps.datasquiz.net:~/Datasquiz_LearnPlatform` |
| AIPlatformAutomation | `jglaine@ai3.datasquiz.net:~/AIPlatformAutomation` |

If a sibling checkout appears on web, **delete it** — do not edit it. Read/edit
siblings only over SSH on the authority host. Export a live agent socket first:

```bash
export SSH_AUTH_SOCK=$(ls -t ~/.ssh/agent/s.* 2>/dev/null | head -1)
```

Keys required in the agent: `github_datasquiz` + `ec2-ai`.

## Read order

1. `PRD.md`
2. `TODO.md`
3. `docs/LOOPS.md`
4. `docs/WORLD_CLASS_PRODUCT_PLAN_2026-07-09.md` (§9 protocol)
5. `CLAUDE.md` / `TESTING.md` for the active lane

## Hard rules

- One reviewable TODO id per loop; docs + tests + commit aligned.
- Never touch `ai2.datasquiz.net` while stopped (cost).
- Never force-push `main`. Never `--no-verify`.
- Apps host: never parallel `npm test` (OOM).
- Cursor project metadata under `~/.cursor/projects` is not a product clone — leave it.
