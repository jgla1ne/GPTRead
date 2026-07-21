# Apps marketplace — 4-key script architecture

## Verdict

The Apps linked node drifted from the platform's simple **Script 0–4** model into
many one-off helpers (`redeploy-marketplace.sh`, `apply-marketplace-caddy.sh`,
`test-*.sh`, etc.). The bridge already dispatched `1-setup-system.sh` …
`4-run-tests.sh`, but those files were missing — a live incompatibility risk for
control-plane job chains and for AI intake tooling that assumes the same skeleton
as Web/AI nodes.

## Target model

| Key | Script | Responsibility |
|-----|--------|----------------|
| 0 | `scripts/0-complete-cleanup.sh` | Bootstrap / wipe / agent helpers |
| 1 | `scripts/1-setup-system.sh` | Validate `/mnt/apps`, `/mnt/portal`, APPS monorepo + intake paths |
| 2 | `scripts/2-deploy-services.sh` | Deploy marketplace (wraps `redeploy-marketplace.sh`) |
| 3 | `scripts/3-configure-services.sh` | Caddy / TLS / bridge / health |
| 4 | `scripts/4-run-tests.sh` | Unit/gate/live test entry |

Helper scripts may remain as **implementation details** called by the keys.
Operators and the bridge should prefer the numbered entrypoints.

## Authority paths

```text
apps.datasquiz.net:/mnt/apps/APPSPlatformAutomation/   # app packages (GitHub)
  apps/<slug>/public/index.html                        # ONLY place for app HTML
  apps/<slug>/datasquiz-app.json
  shared/                                              # shared browser runtime

apps.datasquiz.net:/home/jglaine/Datasquiz_Apps_AI/    # marketplace runtime (GitHub)
  scripts/0..4-*.sh                                    # 4-key automation
  server.js / bridge/                                  # marketplace + bridge

apps.datasquiz.net:/mnt/portal/app-marketplace/        # runtime state (not git)
```

Container mounts `NSG_APPS_ROOT=/mnt/apps` read-only. Catalog refresh and
AI-generated scaffolds **must** write under
`/mnt/apps/APPSPlatformAutomation/apps/<slug>/` only.

## Forbidden drift

- App `index.html` / assets under `$HOME`, `fakeai-assets/`, or the marketplace repo
- A second `Datasquiz_Apps_AI` git checkout under `/mnt/apps`
- New top-level operator scripts that duplicate Script 0–4 without wrapping them

## Intake compatibility

AI intake / `generate-app` / `APP_IDEAS` scaffolds use
`lib/generated-app-scaffold.js` → bridge `write-app-files` →
`/mnt/apps/APPSPlatformAutomation/apps/<slug>/`.
Script 1 validates that contract before deploy/test keys run.
