> Canonical cross-repo gate map: `Datasquiz_Web_AI/docs/GATED_TESTS_MAP.md`.

# Testing and Plane Output

Authoritative test contract for the deployment engine. This file is aligned with
`Datasquiz_Web_AI/TESTING.md` and the active backlog in `TODO.md`.

## SEC-SUPPLY-CHAIN-01 Phase 1 (2026-06-20)

- `node --test test/platform.test.js` rejects `latest`, `main`, and `main-stable` runtime image references in generated compose and shared-tenant fallback launches.
- Registry verification covered all 30 selected image versions/digests before commit. The LibreChat RAG API and AnythingLLM use verified digests because the proposed version tags did not exist; Bifrost uses the official `maximhq/bifrost:v1.5.12` image.
- Remaining release work: multi-architecture digest lock, SBOM generation, signature/provenance verification, and a signed release manifest.

## Core doctrine
- API-first is mandatory for mutating operations.
- Every deployment behavior change must ship with automated tests.
- Plane story sync is required for terminal deployment outcomes.
- Test counts in docs are advisory only; command output is runtime truth.

## Source-of-truth commands
- Control-plane gate: `cd /home/jglaine/Datasquiz_Web_AI && npm run verify:prepush`
- Deployment-engine gate: `cd /home/jglaine/AIPlatformAutomation && node scripts/run-tests.js`
- Script syntax gate: `bash -n scripts/{0-complete-cleanup,1-setup-system,2-deploy-services,3-configure-services,4-run-tests}.sh`

## Mandatory test layers
- Script architecture/invariant tests (`AIPlatformAutomation/test/*.test.js`).
- Control-plane ARCH/SPEC/SMOKE tests (`Datasquiz_Web_AI/test/*.test.js`).
- Post-deploy Script 4 checks with JSON artifacts (`deployment-test-report.json`).
- Live API-driven checks (`scripts/test/test-*.sh`) for multi-node, ingestion, wipe cycle, and plane sync.

## Critical regression gates

### Marketplace framework convergence (MKT-*)

**Baseline:** `mkt-convergence-1.1.0` · Authority: `Datasquiz_Web_AI/PRD.md` §2.1 + `framework-modules.json`.

AI bridge surfaces must remain compatible with Web control-plane callbacks. **Manage-state API is on Web** (`GET /api/admin/manage/state`), not this repo. No MKT-labeled tests in `test/platform.test.js`.

### Shared vs dedicated scope
- Shared tenants must not run full Script 2 compose path.
- Shared tenants inherit super-tenant infra stack (LiteLLM/Ollama/Qdrant/Hermes).
- Dedicated tenants own node-local shared stack and expose runtime via linked-node bridge APIs.

### Agent readiness
- Script 4 T65 validates Hermes health + LiteLLM wiring + startup/heartbeat log signal.
- Script 4 T65 also validates persisted Hermes `/opt/data/config.yaml` enforces `provider=custom` and LiteLLM `base_url`.
- Script 4 T66/T67 validate Telegram/Discord channel enablement in live OpenClaw config.
- Script 4 T66/T67 require Telegram/Discord channel heartbeat/connected signals from OpenClaw logs.
- Script 4 T71 validates OpenClaw startup health + startup/heartbeat log signal.
- Script 4 T72 validates Signal container-mode contract (`apiMode=container`, `signalbot:8080`) and OpenClaw→SignalBot reachability.
- Script 4 T72 requires Signal channel heartbeat/connected signal from OpenClaw logs.
- Script 4 T72 audits compose wiring for LLM-consuming services to ensure LiteLLM proxy usage.
- Remaining known gap (tracked in TODO): full message roundtrip assertions.

### Linked-node runtime observability
- Runtime checks must go through:
  - `GET /api/admin/deployment-engine/nodes/:nodeId/tenants/:tenantId/runtime-status`
  - proxied bridge endpoint `GET /v1/control-plane/tenants/:tenantId/runtime-status`
- Payload must include ProxyLLM wiring, channel readiness, heartbeat signal evidence.

### Storage + wipe invariants
- Script 1 Docker data-root is `${DATA_DIR}/docker` on AI-node tenant EBS.
- Script 0 never takes down control-plane Docker due to `PORTAL_MOUNT_DIR` guard.
- Wipe flow stays API-driven and preserves control-plane state.

### Image pull reliability (Gate PULL) — `ARCH: pull_images containerd snapshot recovery`
Three invariants enforced by `test/platform.test.js`:
1. **Wait loop must sleep** — after `datasquiz-docker-dataroot` restart, the wait loop uses `sleep 2` per iteration with a 60s hard timeout. Without sleep the loop burns through instantly and pulls start before containerd's bolt DB is ready → every pull corrupts the snapshot store.
2. **Blob/snapshot error retry must wipe+restart** — `docker system prune -f` does NOT remove orphaned containerd snapshot entries. On blob/`missing parent bucket` errors, `_wipe_and_restart_containerd()` must be called so the retry starts from a clean store.
3. **Hard-fail if all pulls fail** — `pull_images` must call `fail()` when `_total_ok == 0 && _total_fail > 0`. Without this, `mark_done("images_pulled")` fires, and the next redeploy silently skips pulling while containers start with no images.

### Bootstrap platform prerequisites
- Script 0 bootstrap must install EC2 operator tooling (`awscli`, `nvme-cli`, `growpart`/cloud utils).
- On NVIDIA nodes, bootstrap/setup must validate:
  - `nvidia-container-runtime` availability
  - CUDA userspace visibility (`libcuda.so` via `ldconfig`)
- **0f2 CloudWatch metrics** (`ARCH: Script 0 installs opt-in CloudWatch metrics timer`): `setup_cloudwatch_metrics()` installs `/usr/local/bin/datasquiz-cloudwatch-metrics.sh` + a systemd timer (`datasquiz-cloudwatch-metrics.timer`, every 5 min) that pushes `DiskUsedPercent`, `MemoryUsedPercent`, and (when `nvidia-smi` is present) `GPUUtilizationPercent` to CloudWatch namespace `Datasquiz/Node` via `aws cloudwatch put-metric-data`. Gated on `ENABLE_CLOUDWATCH_METRICS=true` and `aws` CLI availability — no-op otherwise.
- Script 0 setup-agent-user must provision or reuse GitHub deploy key (`github_datasquiz`) from
  `GITHUB_DEPLOY_KEY_PATH` or `GITHUB_DEPLOY_KEY_B64` for bridge `git-pull` on private repos.
- Bridge `/v1/node/git-pull` must return actionable remediation when key is missing.

### Plane sync enforcement
- Plane sync executes only on terminal deployment statuses.
- Missing Plane config must skip gracefully (not hard-fail deploy callback).
- `CONTROL_PLANE_AUTH_KEY` must flow control plane → dispatch payload → bridge env.

## Plane integration
How sync works:
1. `node scripts/plane-sync.js load` pulls Plane stories.
2. `node scripts/plane-sync.js update-tests` maps test names/results to Plane issues.
3. Operator trigger: `/manage` → Operator Admin → Sync Plane Stories.

## Live test commands

Bridge liveness:
```bash
curl -s http://localhost:8787/health
```

Bridge network-boundary proof (run from the node, the trusted Web host, and an
untrusted host respectively):

```bash
ss -lnt | grep ':8787'                    # Docker gateway/loopback only
curl -fsS https://<node-domain>/health   # trusted source: {"ok":true}
curl -sS -o /dev/null -w '%{http_code}' \
  https://<node-domain>/v1/node/kpi      # untrusted source: 404
```

Plane sync live check:
```bash
cd /home/jglaine/AIPlatformAutomation
CONTROL_PLANE_API_URL=https://ai.datasquiz.com \
CONTROL_PLANE_API_TOKEN=<CONTROL_PLANE_AUTH_KEY> \
PLANE_SYNC_INCLUDE_TEST_STATUS=true \
./scripts/test/test-plane-sync.sh
```

ai2 multi-server live check:
```bash
cd /home/jglaine/AIPlatformAutomation
CONTROL_PLANE_API_URL=https://ai.datasquiz.com \
CONTROL_PLANE_API_TOKEN=<CONTROL_PLANE_AUTH_KEY> \
AI2_DOMAIN=ai2.datasquiz.net \
AI2_NODE_ID=<deployment_nodes.node_id> \
./scripts/test/test-ai2-multiserver.sh
```

Ingestion live check:
```bash
cd /home/jglaine/AIPlatformAutomation
CONTROL_PLANE_API_URL=https://ai.datasquiz.com \
CONTROL_PLANE_API_TOKEN=<CONTROL_PLANE_AUTH_KEY> \
INGEST_TENANT_ID=acme \
MIN_INGESTED_FILES=1 \
MIN_QDRANT_VECTORS=1 \
./scripts/test/test-ingestion-live.sh
```

Wipe + redeploy live cycle:
```bash
cd /home/jglaine/AIPlatformAutomation
CONTROL_PLANE_API_URL=https://ai.datasquiz.com \
CONTROL_PLANE_API_TOKEN=<CONTROL_PLANE_AUTH_KEY> \
WIPE_TENANT_ID=acme \
GUARDIAN_TENANT_ID=datasquiz \
REDEPLOY_EBS_DEVICE=/mnt/datasquiz \
REDEPLOY_TARGET_NODE_ID=<optional-node-id> \
./scripts/test/test-wipe-cycle.sh
```

Full live suite:
```bash
cd /home/jglaine/AIPlatformAutomation
set -a && source scripts/test/live.env.example && set +a
./scripts/test/test-all.sh
./scripts/test/test-all.sh --smoke
./scripts/test/test-all.sh --live-strict
```

Smoke mode includes ai2 bridge health checks (ping + KPI) and, when the node is GPU-enabled, the GPU runtime probe (`gpuDetected`, `cudaVisible`, `dockerRuntimeRegistered`, `dockerGpuReady`).

## GitHub Sync Token Rotation Gate

The `sync-ai-node.yml` architecture test requires an actionable HTTP `401`/`403` warning. After a real token rotation, update AIPlatformAutomation GitHub Actions secret `CONTROL_PLANE_AUTH_KEY`, keep variable `CONTROL_PLANE_URL=https://ai.datasquiz.com`, and dispatch the workflow or call the sync endpoint to prove the new value works.
