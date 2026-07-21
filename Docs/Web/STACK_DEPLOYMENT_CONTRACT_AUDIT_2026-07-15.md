# Stack Deployment Contract + Deep Audit — 2026-07-15

**Trigger:** Operator attempted ai2 deploy; Setup Save was blocked by a phantom port-conflict
banner; a "redeploy" then silently shipped nothing. Operator ordered a full-stack deep audit of
the AI-stack deployment process (registration → deploy, master + shared tenants) across all
5 repos / 3 live hosts before ai2 is powered on again.

**Method:** Full documentation read (Web PRD/CLAUDE/LOOPS/AGENTS/TESTING/DEPLOYMENT_GUIDE +
AIPlatformAutomation CLAUDE/TODO/TESTING/README on ai3 + Apps/APPS/Learn docs on apps host),
plus live verification on web (container env, DB audit trail, bridge logs) and ai3 (Script 2
source). Every finding below cites its evidence. Actionable IDs are mirrored in `TODO.md`.

---

## 1. The deployment contract (as verified, end to end)

This is the pattern that MUST hold for any AI stack (dedicated/master or shared) to deploy.
Each step names its authority and its honesty signal. Anything not listed here is not part of
the contract.

### 1.1 Registration → ready_to_deploy (Web authority)

```
Shopfront register (rootDomain → tenant_id derivation; unique admin email per node)
  → email verification (SMTP on web; assertEmailDelivery)
  → payment (Stripe or dummy card 9…s/09-29/999)
  → tenants.status = ready_to_deploy
  → dashboard opens on Bootstrap Server tab (dedicated) / config wizard (shared)
```
- Bootstrap token (`dqinv_`) is generated ONLY from the dashboard post-email+payment
  (invariant 1.10) — never in a registration response.

### 1.2 Node bootstrap (AIPlatformAutomation Script 0, one manual command ever)

```
sudo bash scripts/0-complete-cleanup.sh --bootstrap --token dqinv_<token>
  → installs Docker/Node/EC2 tooling; 4 sudoers helpers ONLY
    (ebs-setup, docker-dataroot, tenant-cleanup, bridge-control)
  → writes .env.bridge (PLATFORM_API_TOKEN, PLATFORM_CALLBACK_TOKEN, CP_NODE_ID/TOKEN)
  → starts datasquiz-platform-bridge (systemd, :8787 private bind, runs as deploy user)
  → registers with control plane; heartbeat every 60s unlocks Setup tab
```
- Honesty signal: `GET /v1/node/system` → `storageReady` must be true (docker AND containerd
  data roots on /mnt) before any deploy approval. **Gap: bridge does not enforce this on job
  acceptance — see F6.**

### 1.3 Setup wizard → Save & Request Deployment (Web authority)

```
Config wizard → values (ENABLE_* flags + overrides) → saveTenantConfigTemplate()
  → alignEnableFlagsWithServiceSelection (never force-enables unselected services)
  → port validation (PORT-CONTRACT-01: ONLY two explicit same-port pins block; defaults
    never conflict — the engine auto-allocates)
  → deployment_jobs row (pending_approval)
```

### 1.4 Approval → dispatch (Web → node bridge)

```
POST /api/admin/tenants/:t/jobs/:id/approve { ebsDevice, targetNodeId }
  → assertEbsDeviceNotInUseByAnotherTenant; portal EBS always reserved
  → assertQuotaHeadroom
  → dispatch POST <node>:8787/v1/control-plane/jobs (Bearer platform_api_token)
  → bridge guards IN ORDER: auth → nodeIsActive (billing) → storageReady → dispatchJob
  → buildCommand(): `export VARS && script1 && script2 && script3 --health-check && script4`
```

### 1.5 Scripts 1–4 (on the node)

| Script | Dedicated | Shared |
|---|---|---|
| 1 | mount EBS, docker data-root+containerd on EBS, write platform.conf, **unset all 30 *_PORT vars** | skip EBS format + skip docker data-root; SHARED_EBS_MOUNT as data root |
| 2 | `allocate_host_port` per enabled service (auto-bump, persisted to `config/port-allocations`), generate compose (`127.0.0.1:${X_PORT}:<container-port>`), generate node Caddyfile (container-DNS:container-port), start stack | **exits 0 at SHARED TENANT GUARD**, emits `DQ_STAGE=shared_guard_applied` |
| 3 | health checks, service config, ingestion | `start_shared_tenant_containers()` (openwebui/code-server/rclone only), emits `DQ_STAGE=shared_containers_started` |
| 4 | T0–T76 suite; **T0 hard-fails on TENANT_ID mismatch**; exits 1 on failure → tenant `degraded` | same |

### 1.6 Callback → truth propagation (node → Web)

```
POST /api/platform-bridge/jobs/:id/callback { status, deploymentStage, report }
  → tenant status: deployed / shared_attaching→deployed (DQ_STAGE) / degraded / failed
  → syncServicesViaBridge (reads node platform.conf via TARGET node bridge)
  → refreshCaddyRoutes (active services only → public_url stamped)
  → web rebuild via LOCAL bridge (control_plane_rebuild_web)
```

### 1.7 Port contract (PORT-CONTRACT-01 — the ai2 blocker, root-caused)

- `svc.port` (Web registry) = **container-internal port**, fixed by image. Both Caddies
  (Web `refreshCaddyRoutes` and Script 2 `generate_caddyfile`) proxy to it.
- `*_PORT` in platform.conf = **host binding** (`127.0.0.1:${X_PORT}:<container>`); Script 2
  `allocate_host_port` auto-bumps collisions and persists outcomes to
  `${DATA_DIR}/config/port-allocations` (sourced at compose time; NOT in platform.conf — this
  split is intent-vs-outcome by design, see F8).
- Therefore default host ports can never hard-conflict. The only surfaced conflict is two
  services **explicitly pinned** to the same port by the operator.
- History: "cannot select OpenWebUI+Code Server / Dify+Flowise+Grafana+Plane" (former PRD
  §A15) was a Web-side phantom computed from container ports; engine-side collisions
  (LITELLM_PORT=3000, multiple 8080s) were fixed in Script 1/2 (port-var unset + allocation).

---

## 2. Findings (evidence-cited; IDs mirror TODO.md)

### F1 — P0 (SHIPPED 2026-07-15): Web port validator phantom-blocked deploys
Web validators (server `lib/service-port-validation.js`, duplicate client copy in `app.js`)
hard-blocked Save/deploy on "conflicts" computed from container-port defaults — a constraint
the engine self-heals (`allocate_host_port`). This blocked ai2's Setup Save and previously
shopfront registration. First fix attempt (`8eeb9d8`) was itself wrong: it mutated `svc.port`
(container truth) and would have 502'd Grafana/Dify/Flowise/code-server/SignalBot Caddy routes
had it been deployed. Superseding fix `e4b9040` (PORT-CONTRACT-01): container truth restored,
`hostPort` field added mirroring Script 2, validators now surface explicit-pin collisions only,
tests assert the real contract. **Residual doc alignment in this commit** (PRD §A15/§C6,
CLAUDE.md port table).

### F2 — P0 SHIPPED eng (REDEPLOY-HONESTY-01) — not yet live
Live evidence (2026-07-15): operator performed a "redeploy" after F1's fix was committed —
web container `StartedAt` remained `2026-07-14T16:39:58Z`, zero `web_redeploy_queued` audit
rows, zero bridge `control_plane_redeploy_web` jobs, `deployment_jobs` has nothing since
06-23. `/manage` exposed BOTH: "🚀 Redeploy Web" → `/api/admin/server/redeploy-web` (correct,
host rebuild + gitSha self-verify) AND a "Control-plane redeploy" button →
`/api/admin/control-plane/redeploy` (`app.js:16800`) — the endpoint documented since the
2026-06-15 incident (PRD invariant 1.13, LOOPS.md) as **not shipping code**. Deeper than
documented: the web container has no `.git` checkout (`.dockerignore`) and no Docker socket
mounted (`docker-compose.yml` web service has no `/var/run/docker.sock` volume) — so even the
`docker compose up -d --build` step inside that script **cannot reach a daemon**, and the old
handler spawned it fire-and-forget (`child.unref()`) with an unconditional `ok:true` response
regardless of what the subprocess did. It reports success while structurally unable to ship
anything; it burned the operator twice.
**Shipped:** both in-container endpoints (`redeploy`, `redeploy-and-sync`) now refuse with
`410 endpoint_retired` + `useInstead` pointers outside test/dryRun mode (unchanged there — no
regression to existing gate coverage); buttons relabeled `⛔ …(retired)` with an explanatory
tooltip. `redeploy-web` now returns a `jobId` the UI polls via new
`GET /api/admin/server/redeploy-web/status?jobId=` — proxies the local bridge's ad-hoc job
output and parses `restart-web.sh`'s own authoritative `OK: authenticated deployed gitSha
matches HEAD (…)` / `ERROR: authenticated deployed gitSha=… expected=…` lines into
`{verified, failed, deployedSha, expectedSha, reason}`. The dashboard no longer blindly
`setTimeout(reload, 120000)`s — it polls to a real verified/failed outcome and shows a
persistent red banner on failure or timeout, never silence. Gate tests: 8 new cases in
`test/routes-admin-system.test.js` (production-mode 410, status parsing for OK/mismatch/still-
running, auth/param guards) + updated `test/app.test.js` button-label assertion. **Not yet
live** — needs a web redeploy to ship, same as F1.

### F3 — P0 PARTIALLY SHIPPED (CRED-DRIFT-01) — detector live-capable; verified rotation remains an operator-present runbook step
Live evidence (2026-07-15, fingerprints only, no secrets): `platform.conf` on disk holds
rotated `CONTROL_PLANE_AUTH_KEY` (fp `e8d4dcde…`) and `PLATFORM_API_TOKEN` (fp `77948728…`).
Deeper than first measured: there are **three** independent copies of `PLATFORM_API_TOKEN`,
not two — `platform.conf` (fp `77948728…`), `bridge/.env.bridge` on disk (fp `a64d43f0…`, which
the web container's live env also matches — the container was built before the most recent
rotation), and the bridge **process's own live memory** (fp `805d259c…`, from
`/proc/<MainPID>/environ`) — a *third, older* value, meaning `.env.bridge` was itself rotated
at least once without a bridge restart. Despite this, a direct probe
(`GET /v1/node/system` from inside the container using its live token) returned **200** —
dispatch currently works, but only via the bridge's documented `runtimeNodeToken` fallback
(`bridge/server.js:158`, "control plane fall back to node_api_token when PLATFORM_API_TOKEN has
rotated") landing on the container's token by coincidence of an unrelated token, not because
rotation was done correctly. This is more fragile than a clean outage: it currently *looks*
fine and will silently break the moment any one of those three values is regenerated again.
**Shipped (detector only):** `GET /api/admin/server/credential-drift` — the container cannot
read `platform.conf` at all (not mounted; `env_file` only injects at container start), so
instead of a risky new privileged bridge endpoint or a file diff, it does the one functional
probe that matters: does this container's *live* `PLATFORM_API_TOKEN` currently authenticate
to the local bridge (`GET /v1/node/system`)? Returns `dispatchAuthWorking: true/false/null`
plus SHA-256 fingerprints only (test-asserted to never leak raw values) and an actionable
warning. Surfaced in `/manage → Monitoring → 🔑 Credential drift`, on-demand check button. Gate
tests: 4 cases in `test/routes-admin-system.test.js` (healthy, broken, bridge-unreachable, auth
gate; leak assertion).
**Deliberately NOT shipped in this pass:** actually rotating the live `CONTROL_PLANE_AUTH_KEY`/
`PLATFORM_API_TOKEN` end-to-end (enumerate consumers → update `platform.conf` +
`bridge/.env.bridge` → restart bridge → recreate web container → verify via the new detector).
Executing that now would log the operator out mid-session and requires them to re-enter the
new admin key in their own browser — an operator-present action, not something to automate
blind. **Runbook (operator-executed):** (1) generate new `CONTROL_PLANE_AUTH_KEY`/
`PLATFORM_API_TOKEN`/`PLATFORM_CALLBACK_TOKEN`, write to `platform.conf`; (2) copy the new
`PLATFORM_API_TOKEN` into `bridge/.env.bridge`; (3) `sudo systemctl restart
datasquiz-platform-bridge`; (4) `sudo systemctl restart datasquiz-web` (or `redeploy-web`) to
pick up all three from `platform.conf`; (5) re-login to `/manage` with the new
`CONTROL_PLANE_AUTH_KEY`; (6) run the credential-drift check — `dispatchAuthWorking` must be
`true`. A future pass could OTP-gate and API-automate steps 1-4 mirroring the existing
`rotate-platform-token` challenge/confirm flow for remote AI nodes
(`routes/admin-infrastructure.js`) — tracked as follow-up, not blocking.

### F4 — P1 OPEN: No failure taxonomy (CMD-01 partial; classifyFailure absent)
PRD §7.4 requires versioned failure classification (port conflict, disk full, Docker
unreachable, auth, test failure) with `failedChecksSummary` in callbacks. AI repo TODO admits
`classifyFailure()` was never implemented. Operators diagnose deploy failures by reading raw
stdout (explicitly a rejected anti-pattern, PRD §Rejected). This is the top "operator can't
self-serve a failed deploy" gap.

### F5 — P1 OPEN: Doc drift on port truth (fixed in this commit for Web docs)
PRD §A15 declared the conflicts unresolved product truth; §C6 listed Dify container port as
3040 (that's its host default; container is 3000); Web CLAUDE.md port table mixed host and
container values (OpenWebUI "host 8080" — Script 2's host default is 3000). One field
(`svc.port`) carried three meanings across four documents. Fixed: CLAUDE.md table is now
two-column (container/host) sourced from Script 2; PRD §A15 rewritten as resolved; §C6 Dify
corrected. AI-repo CLAUDE.md port table row for OpenWebUI still says 8080-host — align on
next AI-repo touch (tracked in TODO row).

### F5b — P1 SHIPPED (WIPE-CONTAINERD-STOP-01, AIPlatformAutomation `273ffd2`)
Operator side-note (2026-07-15): wiping ai2 needs `scripts/0-complete-cleanup.sh --wipe`
run **twice** to fully clear `/mnt/<tenant>` — and the control-plane's own wipe button
(`POST /api/admin/server/wipe-tenant`) "always leaves stack traces," forcing the manual
double-run via SSH. Traced to the same script both paths share (the API wipe dispatches to
the bridge's `datasquiz-tenant-cleanup` sudoers helper, which runs this exact script with
`--auto-confirm` — confirmed identical code path, not two implementations). Root cause: the
dedicated-tenant wipe stopped `docker.service` before unmounting but never `containerd.service`
— a separate systemd unit whose snapshot store lives on the same EBS
(`${EBS_MOUNT}/containerd`, per the docker-dataroot helper's own dual-root doctrine). Left
holding open file handles, the `umount` silently fell back to a lazy unmount (detaches the
mount table entry immediately without releasing the underlying files), so the following
`rm -rf` raced containerd's still-open handles and left a partial directory; the second run
succeeded once containerd had quietly let go. **Fixed:** stop `containerd.service` alongside
`docker.service`, same wait-then-proceed pattern, before the unmount attempt. Regression test
`ARCH: WIPE-CONTAINERD-STOP-01` in `test/platform.test.js`; `docs/sbom-scripts.json`
regenerated (SEC-SUPPLY-CHAIN-01 digest gate). Both wipe paths (manual `--wipe` and the
control-plane API button) now share the fix automatically — same script.

### F6 — CORRECTED, not actually open (STORAGE-GATE-01): finding was stale
Original finding (this doc, earlier pass) claimed the bridge accepts deploy jobs regardless of
`storageReady`, sourced from the AI repo's own local `TODO.md` P2 note rather than reading the
live bridge code. Re-verified 2026-07-15 while picking up backlog: `bridge/server.js`
(`POST /v1/control-plane/jobs` handler) already has a real guard, commit `bc3ef1d`, live on ai3
— reads `/etc/docker/daemon.json` + `/etc/containerd/config.toml` before dispatch; for
`deploy`/`deploy_config_template` jobs with storage not ready it auto-configures via the
sudoers `datasquiz-docker-dataroot` helper (making wipe→redeploy fully automated), and for any
other job type it hard-blocks with 503 `storageReady:false`. This is stronger than what F6
originally asked for. **No action taken — closing as already-resolved.** Lesson: trust live
code over a sibling repo's own backlog notes when they can drift out of sync with what's
actually shipped.

### F7 — P2 SHIPPED + LIVE (PORT-DEFAULTS-UNIQ-01, AIPlatformAutomation `c94b0f3`)
AI CLAUDE.md doctrine says "no duplicate default host ports," yet Script 2 preferred
flowise=openwebui=3000 and signalbot=code-server=weaviate=8080 (self-healing via auto-bump, but
order-dependent). Fixed: flowise→3003, code-server→8081, weaviate→8082; mirrored into Web
`hostPort`/placeholders/`CLAUDE.md`. New regression test parses every `allocate_host_port` call
in Script 2 and asserts pairwise-unique defaults (excluding two documented mutually-exclusive
pairs), replacing a hand-maintained list — self-enforcing against future additions.

**Found while fixing this (OPENCLAW-PORT-DRIFT-01, same commit):** Script 2's OpenClaw default
was `3001` — not just a duplicate of anythingllm's default, but a genuine mismatch with the
`18789` every other reference in the codebase (Script 1, Script 3 health-check/Caddy/display,
Web's registry) assumed. Since Script 2's `allocate_host_port` call is what actually determines
the bound port on a fresh deploy, this was a live functional bug: OpenClaw could silently bind
to a port its own health checks were never told to expect. Fixed to 18789; cross-script
regression test added so this class of drift can't reappear silently.

**Residual, flagged not fixed (AI-REPO-ROOT-FILE-01):** `scripts/1-setup-system.sh` on ai3 is
unexpectedly root-owned (every sibling numbered script is `jglaine`-owned), which blocked
syncing weaviate's matching consistency fix there (5 stale display/persist-string occurrences of
the old `8080` remain, not a live/health-check path). A `chown` was attempted for both that file
and `datasquiz-bridge-control.sh` together and correctly auto-refused: the latter is one of the
4 sudoers-whitelisted privileged helpers, and changing it to a regular-user-owned file would be
a real privilege-escalation regression, not a fix. `1-setup-system.sh`'s ownership has no such
justification and is worth the operator's direct look.

### F8 — P2 OPEN: Allocated ports invisible to control plane (PORT-ALLOC-VISIBILITY-01)
Effective host ports live only in node-local `config/port-allocations`. platform.conf carries
operator intent; the control plane never learns the outcome. Enhancement: bridge
`GET /v1/control-plane/tenants/:id/platform-config` should merge allocations so /manage and
tenant dashboards can display real ports (and future conflict UX can say "requested 3000,
allocated 3001").

### F9 — P2 OPEN: Duplicated port-conflict logic (client app.js vs lib) (PORT-VALIDATE-DRY-01)
`app.js findServicePortConflicts` re-implements `lib/service-port-validation.js`. They drifted
once already (this incident). Consolidate: serve the lib to the browser or validate via API.

### F10 — P2 NOTED: platform.conf coverage
Verified fixed engine-side: EMBED_MODEL persistence, TENANT_ID unconditional export,
CONTROL_PLANE_AUTH_KEY delivery to node (job-runner injection). Open intent-vs-outcome split
documented in F8. No other unrecorded-variable violations found in this pass.

### F11 — P1 OPEN: Shared-tenant path untested live (SHARED-DRYRUN-01)
Operator has never exercised the shared-tenant flow end-to-end (stated 2026-07-15). All the
machinery exists (DQ_STAGE staging, guard, isolated containers, inherited-infra Caddy routing,
T-suite). Before selling shared: run one scripted dry-run on ai3 — register throwaway shared
tenant → wizard → approve (ai3 as default PSA) → verify DQ_STAGE transitions,
`shared_attaching→deployed`, service subdomains, then wipe via API. Produce a runbook with
evidence. No GPU required — ai3 qualifies today.

### F12 — non-root / mounts / API-first spot-check (PASS with notes)
- Non-root: 4 sudoers helpers only; bridge as deploy user (ai3 rogue-root incident closed with
  alerting); web image runs as appuser 1001 (invariant 1.5). PASS.
- /mnt isolation: docker+containerd dual-root config enforced by helper; portal EBS guards in
  Script 0/1; wipe scoping rules documented + tested. PASS (subject to F6 enforcement gap).
- API-first: deploy/wipe/rotate/redeploy all have endpoints; SSH documented as
  transport/recovery only. PASS — F2's broken endpoint variant now refuses honestly (410)
  instead of lying, pending a web redeploy to go live.
- Email flows: registration/verification/setup emails asserted via `assertEmailDelivery`
  (Apps pay returns 502 on SMTP failure — honest). PASS.

### F13 — P1 SHIPPED + LIVE (QDRANT-TENANT-SCOPE-01, AIPlatformAutomation `92ff3b3`, ai3)
Follow-up pass (operator ask 2026-07-15: "ensure the vectordb is wired to all services and
vectors can be queried... zero error"). Traced Script 2/3's actual compose/DB-generation code
for Zep, Letta, Qdrant, AnythingLLM, and confirmed via `start_shared_tenant_containers()`
(`scripts/3-configure-services.sh`) that shared tenants get exactly two isolated containers —
`openwebui` and `code-server` — and nothing else. Every other selectable service (AnythingLLM,
Zep, Letta, ingestion) is Caddy-routed to the **super-tenant's own container** per
`refreshCaddyRoutes`'s inherited-service branch (`lib/repository.js` — anything outside
`SHARED_TENANT_ISOLATED = {openwebui, code-server, rclone}` routes to the super-tenant).
Within that, `INGESTION_COLLECTION` and `ANYTHINGLLM_QDRANT_COLLECTION` both defaulted to fixed
literal names (`ingestion`, `anythingllm_knowledge`) with **no tenant scoping anywhere upstream**
— not in Script 1's platform.conf generation, not at point of use. Every shared tenant enabling
ingestion or AnythingLLM would read and write the SAME Qdrant collection as every other shared
tenant on that node — a real cross-tenant document/vector leak, not a documented tradeoff (the
PRD's only isolation note covers Zep/Letta memory, not this).
**Shipped:** `default_tenant_collection_name()` helper appends `_${TENANT_ID}` to the default
when `DEPLOYMENT_TYPE=shared`; both real call sites (AnythingLLM's WEB-G-01 collision guard, the
rclone ingestion embed/upsert path) route through it. Dedicated tenants (own physical Qdrant
instance — a fixed name never collides) are byte-identical to the prior default, so no migration
is needed for already-embedded vectors. Gate: `ARCH: QDRANT-TENANT-SCOPE-01` in
`test/platform.test.js`.

### F14 — P0 SHIPPED + LIVE (SHARED-ISOLATION-GAP-01) — re-escalated by operator to P0
Initially recorded as a product-framing decision (operator chose "fix collection scoping only"
in F13, keep the wizard/dashboard copy as-is). Operator subsequently re-escalated this to **P0
from a security and platform-promise standpoint** and ordered "full steam ahead." Live-exposure
check first (2026-07-15): confirmed **zero live shared tenants currently have any of these
services active** — no incident, pure prevention.
**Shipped:** server-side enforcement in `saveTenantConfigTemplate` (`lib/repository.js`) —
`stripSharedTenantNoIsolationServices()` unconditionally forces `ENABLE_ANYTHINGLLM`,
`ENABLE_ZEP`, `ENABLE_LETTA`, `ENABLE_INGESTION` to `false` for any tenant with
`deployment_type=shared`, regardless of what the client POSTs — this is the actual security
boundary (works even against a direct API call bypassing the wizard entirely, not just a hidden
UI control). The response now returns `strippedNoIsolationServices: [...]` so the caller can
tell the customer why their selection didn't persist, instead of a silent drop; the tenant
config-template save handler in `app.js` surfaces this as an inline notice. Dedicated tenants
(own physical instances — real isolation exists) are provably unaffected: the strip function is
gated on `isSharedTenant` and dedicated saves return an empty stripped list.
Gate: two tests in `test/app.test.js` — shared tenant attempting all four is stripped and
reported (checked at the API response, the in-memory config, and the authoritative on-disk
`platform.conf`); dedicated tenant enabling Zep is honored, stripped list empty.
Session/auth model checked separately and is clean: OpenWebUI (the one service that IS isolated
per shared tenant) uses its own container and own local data volume with no shared Redis
dependency — no cross-tenant session leakage found.
**Still open (unchanged from before, tracked separately):** this closes the *access* gap
(shared tenants can no longer reach a shared AnythingLLM/Zep/Letta/ingestion at all) but does not
build real per-tenant isolation for these services — that remains Gate 2 / Tier 2 EBS work not
started. The wizard/dashboard "Inherited from the linked infrastructure node" copy at
`app.js:7560` is now technically stale for these four services specifically (they're no longer
offered/inherited at all for shared tenants, not just silently non-functional) — low-priority
copy cleanup, not a security item.

### F15 — P1 SHIPPED + LIVE (live UX bugs found operating the real ai3 tenant dashboard)
Operator drove the actual live ai3 tenant dashboard while this audit was in progress and hit
three more issues, traced and fixed in the same pass:
- **BRIDGE-STACK-ACTION-01** (context, already shipped by a parallel TODO pass, commit `063cafe`,
  already an ancestor of the `0406cac` redeploy): every non-run-tests stack action dispatched
  `job_type='stack_action'`, which the bridge's `buildCommand()` never had a case for — always
  "Unsupported job type: stack_action". Already fixed and live; what the operator saw in a
  screenshot was a stale 3-week-old job entry, not a live recurrence (see next item).
- **STALE-JOB-DISPLAY-01** (open, not fixed): the Deployment Console's "Recent jobs" shows the
  most recent job with no staleness signal, so a 3-week-old failure reads as current. Low-risk
  polish, deferred.
- **PAL-DASH-SPIN-01** (shipped + live): the tenant dashboard's own Monitoring → Platform
  Activity panel spun forever for super-tenant admins on their own dashboard. Root cause:
  `GET /api/admin/platform-activity` requires an admin-session cookie (`isAdminRequest`); a
  tenant dashboard viewer only has a tenant session, so the call 401s with
  `{error:"Admin login required"}`. `loadPalInto`'s friendly-fallback branch matched only on
  message substrings ("401"/"Unauthorized"/"Forbidden"/"403") — none of which appear in that
  exact string — so it fell through with no resolution and the spinner never cleared. Fixed:
  branch on `err.status` (reliably set by the shared `api()` helper) first.
- **LLM-CONFIG-LIVE-PROGRESS-01** (shipped + live): the model-reconfigure checklist
  ("Pulling models.../Reconfiguring.../Running tests...") flipped all three steps to
  spinning simultaneously the instant the combined bridge job (pull→reconfigure→test, chained
  in one shell command per AI CLAUDE.md) was queued, and only resolved them retroactively when
  the *entire* chain finished — giving zero real signal of which stage was actually executing.
  Operator: "if it's truly API-first this shouldn't happen" — and they were right that the
  infrastructure to fix this properly already existed: the bridge already streams every job's
  stdout into `monitoring_events`/`deployment-stream` regardless of job type (used elsewhere by
  `wireAdminLiveDeploymentStream`), it just wasn't wired into this specific UI. Fixed: `pollJob`
  now polls `GET /api/tenant/:id/deployment-stream/latest` alongside the terminal-status check,
  renders the real latest output line, and only activates steps 2/3 when their actual marker
  text (image pull completion, LiteLLM/Hermes reconfig, `DQ_CHECK=`/test-suite lines) appears in
  the live stream.

### F16 — P0 SHIPPED + LIVE (MODEL-TRICKLE-01 + KPI-MODELS-EMPTY-01) — model modularity deep dive
Operator drove a real configure-models on ai3 (gemma3:1b + nomic-embed-text + moondream:1.8b,
wipeOld) and reported contradictory state. Root causes, both live-verified then fixed:
- **MODEL-TRICKLE-01** (AI `53a6bae`): configure-models updated `OLLAMA_MODELS` + Ollama weights
  but **never regenerated LiteLLM** — model_list kept only the two wiped models,
  `OLLAMA_DEFAULT_MODEL` stayed on wiped gemma3:4b, all local requests silently answered by
  cloud fallback while T70/T76 stayed green (fallback-masked). Fixed end-to-end: Script 2
  `--regen-litellm` partial mode; Script 3 persists first-selected model as default (UI
  contract); bridge chain `ollama-update → regen-litellm → health-check → tests`; Script 4
  conf↔LiteLLM coherence gate + T70 local-presence honesty guard. ai3 live-repaired: LiteLLM now
  serves all three new models, default `gemma3:1b`, T59/T70/T76 honestly PASS.
- **KPI-MODELS-EMPTY-01** (AI `95479cd`): found verifying the above — the bridge read config
  keys off `readTenantPlatformConf`'s `{path,config,raw}` wrapper, so the KPI `models` list was
  **permanently empty on every node since inception**: Web's `X-Preferred-Model` routing and
  vision-capability detection were silent production no-ops. One-line destructure fix ×2
  (also fixes N8N import-workflow port/API-key). Live-verified: ai3 now advertises all 20
  models incl. `ollama/moondream:1.8b` — a CPU node's vision model is finally visible to
  gateway capability routing, directly enabling the operator's "leverage vision without GPU"
  requirement.
Remaining honest fails on ai3 after repair: T-OPENMONTAGE (service never installed — operator
path now trustworthy, see OPENMONTAGE-REDEPLOY-01), T77 heartbeatReady (pre-existing), T1
exporter healthchecks (pre-existing, T1-EXPORTER-HEALTH-01).

### F17 — SHIPPED eng (UI-DASHBOARD-IA-01, partial) — dashboard information architecture
Operator: Monitoring too crowded to read, Overview repeats Monitoring's cards, test grid should
be compact by default. Shipped in this pass: (a) the full T0-T76 grid now collapses behind a
`<details>` (closed by default) with failed checks rendered in their own always-visible grid
above it — all checks stay in the DOM untruncated (ARCH-TEST-REPORT-01 preserved); (b) the
Overview tab no longer duplicates the full test report for server admins — it always gets the
compact health chip, Monitoring is the single owner of the full report (ARCH-TEST-REPORT-03
retargeted accordingly). Remaining scope (Monitoring section headers, below-fold lazy-load)
stays in the UI-DASHBOARD-IA-01 TODO lane for parallel pickup.

---

## 3. Verdict

The deployment engine (Scripts 0–4 + bridge) is in materially better shape than the Web
control plane's honesty about it. Every incident in this audit chain — the phantom port
blocker, the wrong first fix, the no-op redeploy, the ineffective rotation — is a **truth
propagation failure on the Web side**, not a deployment-engine failure. The engine
self-heals ports, hard-fails honest (T0, exit-1 doctrine), and stages shared tenants
correctly per its tests.

**Update (same day, 2026-07-15T14:08Z):** web redeployed (`sudo systemctl restart
datasquiz-web`, break-glass path since it was pre-fix), gitSha-verified against `0406cac`.
F1/F2/F3(detector) are now **live**, not just shipped-in-code. Post-deploy checks: gitSha
matches `origin/main` ✓; `GET /api/admin/server/credential-drift` → `dispatchAuthWorking:true`
✓ (no rotation currently required). F13 (QDRANT-TENANT-SCOPE-01) and F15's two live UX fixes
(PAL-DASH-SPIN-01, LLM-CONFIG-LIVE-PROGRESS-01) landed in the same web checkout and are covered
by the next redeploy of that commit — confirm gitSha again after pushing/deploying those.

Priority order to guarantee a clean ai2 (or any node) deploy:
1. **Full `--wipe` on ai2 with the WIPE-CONTAINERD-STOP-01 fix (F5b) before the next deploy
   attempt.** ai2 previously hit the double-wipe bug, so `/mnt/ai2` may hold partial state from
   an incomplete prior wipe — deploying on top of that is not the same as a clean node. Wipe
   first, confirm it completes in one pass now, then deploy.
2. Run the CRED-DRIFT-01 rotation runbook (F3) if the drift check ever goes red — enumerate →
   restart bridge → restart web → re-login → verify `dispatchAuthWorking:true`.
3. F6 + F4 — make the bridge refuse what it can't honor and classify what fails.
4. F11 — prove shared tenants live on ai3 before any customer does.
5. F14 — revisit the AnythingLLM/Zep/Letta shared-tenant isolation gap before selling those
   features to a shared-tier customer.
