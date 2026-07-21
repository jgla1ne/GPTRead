# Testing Specification

## Testing Doctrine
- Every platform behavior change must be validated by automated tests.
- No SPEC is complete without passing test evidence.
- API-first compliance is testable behavior, not a guideline.
- UI/visual/interaction changes must be tested on the *effective, structural* claim (does this
  code path call the real, known-good renderer/component; is the shared instance actually
  shared), never on whether a string/class name merely appears in source — see TODO.md's
  STANDING RULE (2026-07-04). This applies in full to COMPANION-01 and the other Learn
  experience-contract tickets in TODO.md's PRODUCT NORTH STAR section: a test that would still
  pass if four apps each grew their own independent look-alike companion is not a real gate.

## API-First Compliance Matrix
For any mutating workflow test, assert:
1. API endpoint accepts request.
2. Job is created/updated in control-plane state.
3. Bridge callback/status is persisted.
4. Tenant/admin UI summary reflects resulting state.

Direct shell-driven mutations are out of contract for agent automation tests.

## SPEC Domains
- `SPEC-1.*` bootstrap/discovery
- `SPEC-2.*` admin auth
- `SPEC-3.*` tenant registration/verification/payment
- `SPEC-4.*` deployment lifecycle and approvals
- `SPEC-5.*` tenant actions pipeline
- `SPEC-6.*` service actions
- `SPEC-7.*` bridge callbacks
- `SPEC-8.*` tenant isolation
- `SPEC-9.*` routing/caddy — service subdomains must resolve for `active` services only
- `SPEC-10.*` infra node handling
- `SPEC-11.*` agent bootstrap/update endpoints
- `SPEC-12.*` wipe/purge guardrails

API-first coverage:
- `admin restart endpoint supports bearer auth and is api-first bridge dry-run in test mode`
- `admin restart endpoint submits bridge job in production mode`
- `server and control-plane action endpoints are callable in test mode`
- `platform bridge callback updates remote deployment job state and report`
- `services sync endpoint reads platform.conf and reconciles tenant_services status`
- `remote node output polling uses target_node_id bridge endpoint`
- `approval queue excludes terminal jobs and supports node-scoped deploy approvals`

## ARCH-API-REFACTOR-01 coverage
- Phase 00 shared gateway core: `test/lib-ai-gateway-core.test.js`
- Phase 01a tenant API gateway extraction: `test/routes-tenant-api-gateway.test.js`
- Phase 01b Apps gateway extraction: `test/routes-apps-gateway.test.js`
- Phase 01c admin infrastructure extraction: `test/routes-admin-infrastructure.test.js`
- Phase 01d admin tenants extraction: `test/routes-admin-tenants.test.js`
- Cross-file follow-up source assertions for extracted routes stay in `test/app.test.js`; when route ownership moves, those assertions must be retargeted instead of weakened.

## Plane Integration and Story Tracking
- Plane is the project management tool deployed in the super-tenant stack.
- Each SPEC domain maps to Plane stories/issues.
- Test pass/fail output (deployment-test-report.json) is the machine-readable artifact that feeds Plane issue transitions via bridge callbacks.
- **Before marking a story done**: the corresponding `SPEC-*.test.js` pattern must pass.
- Agents should reference SPEC IDs in commit messages when fixing issues found by automated tests.

## Mandatory Regression Gates
### ENG-B2B-02 decision-intelligence gate
- `test/eng-b2b-02.test.js`: usage delta derives only from real two-period `ai_route_*`
  telemetry (up/down/steady with `quality: calculated`; no prior-period data → no delta
  field, never an estimate; tenant-isolated), every `platform_alerts` type carries a
  `recommendedCommand` from the command registry, and the manage alert list renders as a
  severity-then-age ordered action queue from server-provided commands (no hardcoded hrefs).

### ENG-B2B-03 first-model-call gate
- `test/app.test.js` `ENG-B2B-03`: `POST /api/tenant/:id/dev/first-call` dry-runs in test mode
  (200 `{ok, dryRun}`), denies unauthenticated callers, and returns structured 503 with
  `prerequisite: "litellm"` when the gateway is absent; Developer tab renders the first-call
  panel with a `<YOUR_API_KEY>` placeholder curl (never a real secret) and the live test button.

### ENG-B2B-01 fourFacts first-viewport gate
- `test/app.test.js` `ENG-B2B-01`: `app.js` must render `data-fourfacts-strip` as the first
  block of the tenant Overview panel, consume `summary.fourFacts` (never client-derived truth),
  carry a provenance state chip per fact, and map every `nextAction.value`
  (`tenant.deploy`, `tenant.deploy.approve`, `platform.monitor`, `nothing_required`) to an
  executable tab command. Pairs with the `AI-OVERVIEW-01` API behavioral test.

### SEC-00 credential evidence gate
- Use `node scripts/generate-sec-00-report.js --write` with a non-committed
  `SEC00_PATTERN_FILE` containing compromised exact values and/or recognizable prefixes.
- The report must scan tracked content, Git history, and any operator-supplied log or
  artifact exports without echoing raw secret values back into Git.
- `SEC00_TOKEN_PROBES_FILE` probes old tokens against live endpoints and must record only
  reject statuses (`401`/`403`) as acceptable evidence.
- `SEC00_LOG_PATHS`, `SEC00_ACCESS_LOG_REVIEWED_AT`, `SEC00_ACCESS_LOG_REVIEWER`, and
  `SEC00_INCIDENT_RECORD` are required for TODO-level closure because `SEC-00` includes
  access-log review and incident-record evidence, not just codebase scanning.
- The CLI also accepts `--patterns`, `--probes`, `--log-paths`, and `--artifact-paths`
  for one-off runs when exporting secure env vars is inconvenient.
- The report exits non-zero while findings or required operator attestations remain.
- Pair the JSON report with `docs/templates/SEC_00_INCIDENT.md` to satisfy the
  master-plan incident record requirement.

### Operator blocker snapshot
- Use `node scripts/generate-operator-blockers-report.js --write` to capture the current
  operator-only blockers that engineering cannot close from Git alone.
- The report records ds-web host hygiene, Web public/authenticated readiness, Apps
  readiness plus `livePayments` config and unsigned-webhook fail-closed status, and ai3
  raw-bridge exposure evidence including HTTPS `:443` health, instance security-group IDs,
  and AWS rule-inspection availability when the node can describe its own SGs.
- The report also summarizes the latest generated `SEC-00` evidence status, the current
  wildcard tenant-host readiness probe (`datasquiz.apps.datasquiz.net` by default), and a
  simple `ai2` HTTPS health probe so the broader operator backlog is reflected in one file.
- The report exits non-zero while operator blockers remain; that is expected until live
  payment credentials, AWS security-group proof, and similar external-state work are closed.

### Service routing gate (SPEC-9) — MANDATORY REGRESSION
- After deploy success, `tenant_services.status = 'active'` for ENABLE_X=true services only.
- `datasquiz-services.caddy` contains routes only for `active` services.
- `tenant_services.public_url` is null for planned/unpublished services and is populated only from generated active Caddy routes.
- Tenant/customer dashboards must not guess service links from `{service}.{tenant-host}`; clickable links require `tenant_services.public_url`.
- Service subdomains (`{svc}.{tenant-domain}`) return HTTP 200 for deployed services.
- Non-deployed services return 502/no-route (not "domain not configured").
- SearXNG proxy MUST use port 8888 (not 8080).
- `continue-dev` host prefix MUST be `code` (not `continue-dev`). Routes to `code-server:8080` — no self-redirect loop.
- Bridge callback triggers Caddy refresh — no manual reload required after deployment.
- Routes are generated from `tenant_services.status = 'active'` DB rows ONLY. `siteConfig.tenantBaseDomains` MUST NOT add routes.

### Tenant telemetry truth gate (P0)
- Catalog/demo metrics are for shopfront preview only.
- Payment/onboarding must not insert catalog metrics into `tenant_usage_snapshots`.
- `GET /api/tenant/:id/summary` returns `metricsSource: "unavailable"` and empty metric card arrays when no live usage snapshot exists.
- Tenant dashboards must not render demo values such as `12.9k`, `$238`, `24/26`, or `12/27` as live service/LLM/spend telemetry.
- Overview **healthy services** must count **active / selected** (`configuredServiceKeys` / `service_selection_json`), not active / full catalog (~27).
- Overview infra strip (Gateway, Memory, AI Host, Automation) and OpenWebUI quick-action must appear only for services in the product selection.
- `saveTenantConfigTemplate()` must not force-enable optional services (e.g. OpenWebUI, MCP, Ingestion) when absent from `service_selection_json`; use `alignEnableFlagsWithServiceSelection()`.
- Actions tab local-model UX must reuse `renderOllamaModelPicker()` (same grid as product configurator Setup), not a separate chip/inventory pane.

### Wipe/cascade gate (SPEC-12) — MANDATORY REGRESSION
- `POST /api/admin/server/wipe-tenant {tenantId}` triggers Script 0 via bridge.
- Script 0 stops AI service containers but NEVER stops Docker daemon (data-root is on portal EBS).
- After wipe: EBS is unmounted, `/mnt/{tenant}` is cleared.
- DB cascade purge removes ALL related rows: `tenant_services`, `credential_challenges`, `broadcast_messages`, `tenant_service_snapshots`.
- Caddy routes for that tenant's service subdomains are removed.
- Control plane stays up throughout: postgres data at `/mnt/portal/control-plane-db` is untouched.
- Server-admin tenant (datasquiz) cannot be wiped via this endpoint without explicit dangerous confirmation.
- Every tenant wipe runs identical Script 0 logic — no special cases.

### Service sync API gate
- `POST /api/admin/tenants/:id/services/sync` must return `{ ok: true, sync: { updated: N } }`.
- Operator must never need bash/psql to fix deployment state; API endpoint must exist.

### Infrastructure node gate (SPEC-10)
- `deployment_nodes.server_type` distinguishes `control-plane`, `ai-node`, and `app-node`.
- Control-plane node inventory must remain visible even when no AI node is linked.
- App-node invite flow must persist storage/bootstrap metadata in `node_invite_tokens` and seed a first-class `deployment_nodes` inventory row (`status='bootstrap_issued'`) before registration.
- App-node bootstrap command MUST include `--token` (registration would silently skip without it).
- App-node bootstrap command MUST use `scripts/0-complete-cleanup.sh --bootstrap --token` (same token bootstrap contract as AI nodes).
- App-node bootstrap command MUST use `--apps-repo` (not `--story-repo`) for the monorepo flag.
- New docs and fixtures should speak in generic apps-monorepo terms; `storyRepo` / `story_repo` are legacy compatibility names only.
- App-node bootstrap command MUST NOT include `--proxyllm-endpoint` — ProxyLLM is set post-deploy via `/manage`.
- App-node bootstrap command MUST NOT pre-clone tenant app repos directly onto the apps mount before the bootstrap script handles storage setup.
- App-node bridge endpoint MUST be auto-derived from node label/name when not explicitly provided.
- AI node selection for shared-tenant deployment must exclude non-AI server types.
- App-node `deployment_nodes` row status transitions: `bootstrap_issued` → `active` on first heartbeat.
- App-node bootstrap MUST install a reachable node bridge; marketplace app runtime staying healthy on `:4177` is not sufficient for `/manage`. Raw `:8787` is host-internal only; the control plane stores a source-restricted HTTPS Caddy origin.
- AI-node invite, self-service token generation, and registration MUST reject public `http://...:8787` endpoints. Accepted endpoints are normalized HTTPS origins without credentials, paths, query strings, or fragments, and validation occurs before a single-use invite token is consumed.
- Privileged bridge job scope MUST classify `wipe_clean`, `portal_wipe`, and `decommission` as tenant-bound `wipe` operations; lifecycle aliases cannot bypass short-lived service-token validation.
- App-node heartbeat MUST target `POST /api/deployment-engine/nodes/:nodeId/heartbeat` with the persisted `dqna_` token.
- App-node agent recovery mode MUST be `scripts/0-complete-cleanup.sh --setup-agent-user <deploy-user>` on the apps repo.

### Tenant/node ghost reconciliation gate (GHOST-SYNC-01)
- Incident: Infrastructure Nodes → Remove only deletes the `deployment_nodes` / `platform_super_admins` registration; it never touches the `tenants` row. The tenant's owner email stays "active" indefinitely and silently blocks shopfront re-registration with no error explaining why.
- `GET /api/admin/reconciliation/report` (admin-gated) MUST report `ghostTenants` — active `is_server_admin` tenants with no matching `platform_super_admins` row — each with `ownerEmail` and a `fix` pointing at Tenants → Full Reset.
- MUST also report `orphanedNodeRegistrations` (active `deployment_nodes` with no matching tenant/PSA) and `duplicateEndpoints` (multiple active nodes sharing one `api_endpoint`).
- Report-only: no auto-repair route. Repair stays on the existing tested paths (Full Reset / Remove) named in each finding.
- `tenant_services.updated_at` MUST exist in schema — `lib/repository.js` has written to it since introduction but the column was never migrated in, silently failing every Caddy-route-refresh-adjacent update.
- Infrastructure Nodes "Remove" confirm dialog MUST explicitly state the tenant record and owner email are NOT freed by Remove, and name Full Reset as the actual fix.
- Tests: `test/routes-admin-infrastructure.test.js` (`GHOST-SYNC-01: ...`).

### Control-plane bootstrap readiness gate (SPEC-1 extension)
- `GET /api/health/ready` MUST exist and return machine-checkable readiness state for first-time bootstrap.
- The unauthenticated response body MUST match `PublicReadinessV1` exactly:
  `{ok, status, checkedAt}`. It MUST NOT contain check names, node/tenant rows,
  hostnames, endpoints, tokens, paths, or `gitSha`.
- `GET /api/internal/health/ready` MUST require internal/admin authentication and is
  the only readiness route that returns detailed checks, nodes, admin tenant, and
  `gitSha`.
- Readiness MUST require:
  - API responding,
  - `datasquiz-local` control-plane node present and active,
  - one `web-node` present and active,
  - `datasquiz` tenant exists,
  - `datasquiz` tenant is `package_type='super_admin'`,
  - `datasquiz` tenant status is `ready_to_deploy` or `deployed`.
- `scripts/0-complete-cleanup.sh --bootstrap` MUST call `POST /api/admin/bootstrap-admin-tenant` through the local API unless explicitly skipped.
- Script 0 MUST wait for `/api/health/ready` before declaring bootstrap complete.

### Infrastructure panel — three-pane gate (SPEC-10 extension)
- `/manage → Infrastructure` MUST render three named sections: **Control Plane**, **AI Tenants**, **Linked Servers**.
- **"Link Node" button must NOT exist** — bootstrap flow auto-registers; quick-link lives inline in AI Tenants.
- **Control Plane pane**: must contain the agent setup controls (`agent-setup-btn`, `agent-deploy-user`, `agent-sudo-password`). Must NOT be a separate standalone `<details>` panel.
- **Linked Servers pane**: renders `deployment_nodes WHERE server_type='app-node'`. Each card must have: `data-app-node-rebootstrap`, `data-app-node-remove`, `data-app-node-ping`, `data-app-node-agent-status`, `data-app-node-setup-agent`.
- **Re-bootstrap endpoint**: `POST /api/admin/deployment-engine/nodes/:nodeId/rebootstrap` branches on `server_type` (BOOTSTRAP-AGENT-AI-NODE-01, 2026-07-12): for `app-node`, generate new `dqinv_` token, persist to `node_invite_tokens`, return `bootstrapCommand` with `scripts/0-complete-cleanup.sh --bootstrap --token`, `--apps-repo`, no `--proxyllm-endpoint`. For `ai-node`, generate new `dqinv_` token and return `bootstrapCommand` with `scripts/0-complete-cleanup.sh --enable-api --token`, `--control-plane-url` (repair-registration form — invalidates a stale/compromised bootstrap agent without touching storage or tenant deployments). 404 only for an unknown `node_id`.
- **AI Tenants pane** "🔁 Rebootstrap" button calls the same endpoint and shows the returned command inline (see `psa-node-agent-*` panel).
- Re-bootstrap command must be displayable inline in the card (no page reload needed).
- Linked-server agent recovery must use the same node-scoped remote helper endpoints as AI nodes:
  - `GET /api/admin/deployment-engine/nodes/:nodeId/agent-status`
  - `POST /api/admin/deployment-engine/nodes/:nodeId/setup-agent`
- Tests: ARCH and SPEC tests in `test/app.test.js` covering all above invariants.

### Operator manage IA gate
- `https://ai.datasquiz.com/manage` MUST use the same dashboard shell mental model as the super-tenant dashboard: top header, primary tab row, and panel-per-tab navigation.
- Primary `/manage` tabs MUST include at minimum: `Overview`, `Monitoring`, `Actions`, `Billing`, `Tenants`, `Infrastructure`.
- `Billing` must be reachable from the main tab row, not just as a lazily-rendered hidden panel.
- Overview should expose jump-card affordances into `Monitoring`, `Actions`, `Billing`, and `Infrastructure`.
- Operator Actions copy must explicitly cover API-first platform controls such as rebuilding the control plane, syncing the product catalog, and running the test suite.

### AI node adoption gate (SPEC-10 extension — IMPLEMENTED)

Covers two tightly related invariants: (1) local-bridge PSA records must never route shared tenants, and (2) an operator must be able to promote a heartbeating deployment_node to the default PSA without running a full deploy job.

**Business context:** `bootstrapAdminTenant` seeds a `platform_super_admins` record for the `datasquiz` tenant on every server startup, pointing to `PLATFORM_API_BASE_URL` (typically `http://host.docker.internal:8787`; the bridge process itself binds privately on the Docker gateway or loopback). Without an explicit guard, this local-bridge record appeared as the default shared hosting node, making on-demand tenant registration available even when no real GPU node was linked — leading to deployments queued against a bridge that cannot serve AI workloads.

**Invariants:**
- `getDefaultSuperAdmin` MUST exclude PSA records whose `api_endpoint` matches local-bridge patterns (`host.docker.internal`, `172.17.0.x`, `127.0.0.1`). A local-bridge PSA, even if `is_default=TRUE`, MUST NOT surface as `bootstrap.defaultSuperAdmin`.
- `getAvailableSharedHosts` MUST apply the same local-bridge exclusion. Shared-tenant registration MUST throw "No default infrastructure node is configured" when only local-bridge PSAs exist.
- `POST /api/admin/deployment-engine/nodes/:nodeId/adopt-as-super-admin` is the admin override path: promotes a heartbeating `deployment_node` (visible in "Registered — Pending Deployment") to the default PSA without requiring a full deploy job. It: updates `platform_super_admins.api_endpoint` to the node's live endpoint, sets `is_default=TRUE`, `is_active=TRUE`, clears other defaults, and advances the tenant from `ready_to_deploy` → `deployed`.
- The adopt endpoint MUST reject unknown nodeIds with a 400-level error.
- The adopt endpoint MUST require admin authentication.
- The "⭐ Set as Default AI Node" button MUST appear on `ai-node` pending cards (NOT on `control-plane` or `app-node` cards).

**Regression tests (all in `test/app.test.js`):**
- `SPEC: local-bridge PSA (host.docker.internal) is excluded from defaultSuperAdmin and shared hosting`
- `SPEC: adopt-as-super-admin — promotes pending deployment_node to default PSA and marks tenant deployed`
- `SPEC: adopt-as-super-admin — 404 on unknown nodeId`
- `SPEC: adopt-as-super-admin — requires admin auth`

**Adoption flow (operator runbook):**
```
1. Node heartbeats → appears in /manage → Infrastructure → "Registered — Pending Deployment"
2. Click ⭐ Set as Default AI Node → enter tenant slug (default: datasquiz)
3. POST /api/admin/deployment-engine/nodes/:nodeId/adopt-as-super-admin fires
4. PSA api_endpoint updated → tenant status = 'deployed'
5. Page reloads → node appears in Registered Nodes as ★ Default
6. bootstrap.defaultSuperAdmin now resolves → shared tenant registration enabled
```

**Full job-flow path (normal):**
```
Register → deploy job approved with EBS → scripts 1-4 → callback → PSA auto-created
```
The adoption path is the override for nodes bootstrapped outside the job flow.

### Deploy lock gate
- Setup tab/button hidden or blocked during active deploy states.
- Configure navigation blocked while active deploy exists.

### Monitoring gate
- Active deploy job appears in monitoring stream.
- Tenant and admin can read running output tail.
- Tenant monitoring heartbeat labels output source (`target-node-bridge`, fallback bridge, database snapshot) instead of generic "script output".
- Stack Activity card grouping must remain semantically correct:
  - Query volume = QPM + success rate + latency + Ollama requests
  - Most targeted models = top model query
  - Query routing = top provider query
- Prometheus card rendering must guard non-finite values and show top-k label context (`model/provider`).

### Metrics data-source gate (METRICS-LABEL-01)
- `renderMonitoring` must emit `data-metrics-source="estimated"` (amber) when `summary.metricsSource !== "live"` and no active deploy job.
- `renderMonitoring` must emit `data-metrics-source="live"` (green) when `metricsSource === "live"`.
- `renderMonitoring` must emit `data-metrics-source="deploying"` (info) when `activeDeployJob` is present.
- Gate: `METRICS-LABEL-01` in `test/app.test.js`.

### Monitoring collapse gate (MONITORING-COLLAPSE-01)
- Deployment test reports (T0–T76) must be wrapped in a `<details id="admin-deployment-test-reports-wrap">` element.
- That element must NOT have the `open` attribute (collapsed by default).
- Summary must include a `data-test-report-chip` span with report count.
- Gate: `MONITORING-COLLAPSE-01` in `test/app.test.js`.

### Manage session refresh gate (MANAGE-SESSION-01)
- `POST /api/manage/auth/refresh` must be registered and re-issue the `dq_admin_session` cookie when the existing session is valid.
- `app.js` client must call `/api/manage/auth/refresh` before redirecting to the admin login page on a 401/403 error.
- If refresh succeeds, `doLoad()` must be retried without showing the login screen.
- Gate: `MANAGE-SESSION-01 Web` in `test/app.test.js`.

### Manage admin action wiring gate (WEB-MANAGE-BIND-01)
- `bindAdminActions()` must not call itself recursively — doing so crashes `/manage` with `Maximum call stack size exceeded` when Customers → Hosting tenants lazy-loads.
- Admin/monitoring/reset-access handlers inside `bindAdminActions()` must use `:not([data-*-wired])` guards so heartbeat re-renders do not stack duplicate listeners.
- Gate: `WEB-MANAGE-BIND-01` in `test/app.test.js`.

### Catalog gate
- Hermes/DeepSeek/SerpAPI presence validated across:
  - package catalog
  - setup collectors
  - rendered service mapping

### Service registry gate
- All service keys, ports, and ENABLE_* flags must be sourced from `lib/service-registry.js`.
- `ENABLE_KEY_TO_SERVICE`, `servicePortByKey`, `CUSTOM_SERVICE_SELECTOR`, `ADVC_SERVICES`, `SERVICE_CATALOG`, `CORE_OVERRIDE_CARDS` must all be derived from the registry — no hardcoded maps elsewhere.

### URL canonicalization gate
- OpenClaw and Continue.dev use canonical runtime routing keys.
- `continue-dev` → host prefix `code`. All other services: prefix = serviceKey.

### Template gate
- Template save/load/deploy (specific id and latest) passes.

### Static asset caching gate (PERF-MANAGE-01)
- `index.html` is always served `no-store, no-cache, must-revalidate, proxy-revalidate` (operator session safety).
- `app.js` and `styles.css` are served `public, max-age=300, must-revalidate` — they are cache-busted via `index.html`'s `?v=N` query param, so a short cache window is safe and avoids re-downloading ~1.3MB (uncompressed) on every `/manage` page load.
- Test: `nested tenant routes load absolute frontend assets` (cache-control assertion) and `PERF-MANAGE-01: index.html itself remains no-store but app.js/styles.css are cacheable` in `test/app.test.js`.

### N8N workflow auto-import gate (ARCH-WEB-03)
- `config-template` save with a `workflowArtifact` persists `tenant_config_templates.artifact_json` (secrets stripped) with `artifact_imported_at = NULL`.
- A `deploy`/`deploy_config_template` job that reaches `succeeded`/`degraded` via `POST /api/platform-bridge/jobs/:jobId/callback` auto-queues a `tenant_action` job (`actionKey: "import-workflow"`, `requested_by: "system-auto-import"`, status `queued`) carrying that artifact's JSON.
- `tenant_config_templates.artifact_imported_at` is stamped on import; a subsequent successful deploy callback for the same tenant must NOT queue a second import job for the same artifact.
- Test: `ARCH-WEB-03: successful deploy_config_template auto-imports a saved workflow artifact` in `test/app.test.js`.

### Continue config gate
- `CONTINUE_CONFIG_JSON` malformed payload rejected.
- valid payload accepted and persisted.

### Super-tenant managed-job approval gate (SPEC-4 extension)
- `POST /api/tenant/:id/managed-jobs/:jobId/approve` requires tenant session cookie (no admin cookie).
- Non-IS_SERVER_ADMIN tenant → 403.
- Job not hosted by calling super-tenant → 404.
- Job not in `pending_approval` state → 400.
- Valid approve call → job dispatched, returns `{ ok: true, job, execution }`.
- `POST /api/tenant/:id/managed-jobs/:jobId/reject` → job moved to `rejected`, returns `{ ok: true, job }`.
- Unauthenticated calls → 403 (session missing).
- `handleInlineApprove` in dashboard JS detects `is_server_admin=true` and routes to tenant-scoped endpoint (not admin endpoint).
- **Server-side redirect**: `GET /manage` with `Host: <tenant_dashboard_host>` → HTTP 302 to `/dashboard?tab=operator-admin`.
  The redirect is server-side (in `create-app.js`), not client-side JS — fires before any HTML is sent.
  Test: SPEC `GET /manage from tenant dashboard_host → 302` verifies this at the HTTP level.

### Credential validation gate (pre-deploy)
- `POST /api/tenant/:id/validate-credentials` — callable with tenant session cookie, returns `{ ok, results }`.
- Each result row: `{ service, status: "ok"|"fail", message }`.
- OPENAI_API_KEY tested via GET `/v1/models` to api.openai.com.
- ANTHROPIC_API_KEY tested via GET `/v1/models` to api.anthropic.com.
- TELEGRAM_BOT_TOKEN tested via GET `getMe` to api.telegram.org.
- DISCORD_BOT_TOKEN tested via GET `/api/v10/users/@me` (Bot prefix) to discord.com.
- N8N_BASIC_AUTH_PASSWORD validated as length ≥ 8.
- Missing/empty token → `status: "fail"` with "not configured" message.
- Unauthenticated call → 403.
- "🔍 Validate connections" button in config wizard triggers this before save/request-deploy.

### Dashboard redirect loop prevention gate (SPEC — IMPLEMENTED)
- `GET /tenant/:id/dashboard` with `Host: ai.datasquiz.com` MUST return 200 (serve dashboard) — no redirect to canonicalHost.
- Root cause: control plane redirected to `canonicalHost/dashboard`, which Caddy on ai2 redirected back → `ERR_TOO_MANY_REDIRECTS`.
- Fix: `isOnControlPlane` guard in `create-app.js` — skip canonical redirect when `requestHost === marketingHost` (`ai.datasquiz.com`).
  The `/tenant/:id/dashboard` URL is unambiguous; serving directly from the control plane is correct.
- Test: `SPEC: GET /tenant/:id/dashboard from control plane host does NOT redirect to canonicalHost (loop prevention)`

### AI node /manage redirect gate (ARCH — IMPLEMENTED)
- Script 2 `generate_caddyfile()` for super-tenant Caddy block MUST redirect `/manage*` to `/dashboard?tab=operator-admin` (relative — same domain).
- **MUST NOT** redirect to `${_cp_url}/manage` (= `ai.datasquiz.com/manage` — requires `dq_admin_session` cookie which is never available cross-domain on the tenant node).
- Root cause: original redirect sent `ai2.datasquiz.net/manage` → `ai.datasquiz.com/manage` → admin cookie check fails → blank page.
- Fix: `redir ${_cp_url}/tenant/${TENANT_ID}/dashboard?tab=operator-admin 302` — bypasses the `/dashboard*` Caddy block (which would strip the query param) and goes directly to the correct URL.
- **Why not a relative redirect**: `/manage*` → `/dashboard?tab=operator-admin` would be caught again by Caddy's `/dashboard*` block → redirect to `${_cp_url}/tenant/${TENANT_ID}/dashboard` (query param lost).
- Live Caddy config at `/etc/caddy/conf.d/tenant-datasquiz.caddy` must also reflect this. Patch immediately; persistent on next redeploy.
- Test: `ARCH: Script 2 generate_caddyfile /manage* redirects to /dashboard?tab=operator-admin (not control plane /manage)`

### Signal channel runtime contract gate (ARCH — IMPLEMENTED)
- OpenClaw signal config MUST use container contract:
  - `httpUrl=http://ai-<tenant>-signalbot:8080`
  - `apiMode=container`
- SignalBot service MUST run with `MODE=json-rpc`.
- Root cause (resolved): custom `:9999` SSE shim contract drifted from OpenClaw channel expectations and caused recurrent "Signal API not reachable" loops.
- Tests:
  - `ARCH: Signal channel contract uses container mode on signalbot:8080`
  - `ARCH: Script 4 enforces Hermes config.yaml and Signal contract at runtime`
- Signal still requires one-time phone linking in signal-cli (QR or SMS). Empty `data/` dir means no linked account. Ownership guard remains: `sudo chown -R 1000:1000 /mnt/<tenant>/signalbot/data`.

### Capability-aware routing gate (CAP-VISION-ROUTE-01 — IMPLEMENTED)
Tracked in `TODO.md`. Design context: `docs/AI_NODE_TOPOLOGY.md` §3.1. The live assertions below
now pass and guard the shipped behavior.
- `GET /api/apps/v1/capability` includes a `vision` key (image-understanding, distinct from the
  existing `image` generation key) reporting `available`/`state` honestly from live node
  capability data.
- When `X-Preferred-Model`/`X-Model-Tier` names a capability (vision or video) whose only
  carrying node is unreachable (stale heartbeat / down), `resolveAppsLitellmTarget` fails closed
  instead of silently falling back to a node that lacks that model.
- Regression coverage now includes: single-node-carries-capability + that node down → 503 (not a
  200 from a node without the model); capability DTO `vision.available === false` in that state.
- Passing tests:
  - `CAP-VISION-ROUTE-01: capability DTO exposes vision key with honest availability`
  - `CAP-VISION-ROUTE-01: preferred-model fallback fails closed when no node carries the requested capability`

### Bot/channel integration gate (Script 4 T65-T72 — IMPLEMENTED)
Post-deploy tests that verify bots are actually reachable, not just containers up:
- **T65 Hermes shared gateway** — verifies Hermes container health, confirms `OPENAI_BASE_URL=http://ai-<tenant>-litellm:4000/v1`, confirms model/API key wiring, validates persisted `/opt/data/config.yaml` provider/base URL, and requires recent Hermes startup/heartbeat signal.
- **T66 Telegram** — `getMe` confirms bot token identity, verifies `channels.telegram.enabled=true` in live OpenClaw config, and requires Telegram heartbeat/connected signal evidence in OpenClaw logs.
- **T67 Discord** — `users/@me` confirms bot token identity, verifies `DISCORD_GUILD_ID` + `channels.discord.enabled=true`, and requires Discord heartbeat/connected signal evidence in OpenClaw logs.
- **T68 N8N** — `GET /healthz` with Basic Auth. FAIL = 401 (wrong credentials) or 000 (container down).
- **T69 Dify** — `GET /v1/info` confirms Dify API is serving.
- **T70 LiteLLM model execution** — picks first model from `/v1/models`, sends a test completion. FAIL ≠ container up; FAIL = cannot actually generate.
- **T71 OpenClaw channel workers** — checks container running + scans logs for EACCES/startup errors, and now requires a recent OpenClaw startup/heartbeat log signal.
- **T72 Signal + full LLM wiring audit** — validates Signal container-mode contract, OpenClaw→SignalBot reachability, Signal heartbeat/connected signal, and compose-level LiteLLM wiring for LLM-consuming services.

Gates: each test is SKIPped when the corresponding service is disabled (`TELEGRAM_BOT_TOKEN` unset, `N8N_ENABLED=false`, etc.). Only fails when the service is enabled but not working.
Limitation: this still does not prove full message roundtrip through Telegram/Discord/Hermes; it closes the false-green gap where token identity passed but the live OpenClaw channel was absent or disabled, and where containers were "up" without liveness evidence.

**Credential validation UX gates (ARCH — IMPLEMENTED)**
- `validate-credentials` Telegram probe MUST distinguish network failure (control plane can't reach `api.telegram.org`) from invalid token. Network errors get a descriptive message: "Telegram API unreachable from control plane... token format looks valid; connectivity will be confirmed at deploy time on the AI node."
- `populateFormFromConfig` MUST fire `change` events after setting checkbox state so `onchange` handlers run (MCP card visibility, `BRAVE_API_KEY` field, provider toggle cards).
- `populateFormFromConfig` MUST sync Ollama model chip checkboxes from `OLLAMA_MODELS` hidden input (chips and hidden input are separate DOM elements).
- Tests: `ARCH: validate-credentials Telegram distinguishes network failure from invalid token` + `ARCH: populateFormFromConfig fires change events after setting checkboxes`

**T4 LiteLLM models auth gate (ARCH — IMPLEMENTED)**
- T4 `/v1/models` check MUST pass `Authorization: Bearer ${LITELLM_MASTER_KEY}` header.
- Root cause: T4 called unauthenticated → empty model list → FAIL, even though T70 (model execution) passed because T70 already used LITELLM_MASTER_KEY.
- Fix: T4 now uses `_t4_key="${LITELLM_MASTER_KEY:-}"` pattern, same as T70.
- Test: `ARCH: Script 4 T4 LiteLLM models check uses LITELLM_MASTER_KEY auth header`

### Plane sync enforcement gate (ARCH — IMPLEMENTED)

Plane sync fires only on terminal statuses and only when config keys are present. All 6 ARCH tests live in `test/app.test.js`.

**Invariants:**
- `runPlaneSync` MUST only fire for `succeeded`, `failed`, or `degraded` status — never for `deploying`, `pending_approval`, etc.
- `runPlaneSync` MUST check `PLANE_API_KEY` + at least one project key before executing `plane-sync.js`; if keys are missing it returns `{ skipped: true }` (HTTP 200), never a 4xx
- `PLANE_DEPLOYMENT_JSON` env var passed to `plane-sync.js` MUST contain full triage context: `tenantId`, `status`, `jobId`, `exitCode`, `outputTail`
- `spawn('create-from-deployment')` MUST be inside the `terminalForPlane` guard block (not unconditional)
- `controlPlaneAuthKey` MUST be present in the job dispatch payload from `job-runner.js`
- Bridge `buildCommand()` MUST export `CONTROL_PLANE_AUTH_KEY` from `payload.controlPlaneAuthKey` into script env

**ARCH tests:**
- `ARCH: runPlaneSync only fires for terminal statuses (succeeded/failed/degraded)`
- `ARCH: runPlaneSync checks PLANE_API_KEY and project key before executing`
- `ARCH: PLANE_DEPLOYMENT_JSON contains full triage context`
- `ARCH: runPlaneSync skips gracefully (not 400) when plane config keys are missing`
- `ARCH: job-runner dispatch payload includes controlPlaneAuthKey`
- `ARCH: bridge buildCommand exports CONTROL_PLANE_AUTH_KEY from payload`

### Test-suite redeploy-safety gate (ARCH — IMPLEMENTED)

The test suite must never be able to trigger a real production deploy/restart on the live web server, regardless of the caller's shell environment.

**Invariants:**
- `scripts/run-tests.js` MUST spawn the `node --test` process with `env: { ...process.env, NODE_ENV: "test" }` (hardcoded) — `npm test` / `npm run verify:prepush` / the git `pre-push` hook can never run tests without `NODE_ENV=test`.
- `/api/admin/control-plane/redeploy`, `/api/admin/control-plane/redeploy-and-sync`, and `runPlaneSync` (`/api/admin/control-plane/plane-sync`) MUST check `process.env.NODE_ENV === "test" || req.body?.dryRun` BEFORE any DB/script-prerequisite check, returning `{ ok:true, dryRun:true, message }` without spawning.
- Tests that need to exercise "production mode" behavior of these routes MUST pass `{ dryRun: true }` in the request body rather than relying on environment-dependent "skipped" fallback branches (those fallbacks assume an empty/unconfigured box).

**ARCH tests:**
- `ARCH: npm test always forces NODE_ENV=test for the spawned test process`
- `plane-sync endpoints return actionable dry-run response in production mode` (covers redeploy-and-sync + plane-sync dryRun)

### DEPLOY-API-01 — API-first Web self-redeploy gate (IMPLEMENTED 2026-06-15)

Operators must be able to ship new code to the Web control plane without SSH, mirroring
the Apps marketplace `redeploy-marketplace` flow (`Datasquiz_Apps_AI` DEPLOY-API-01a-d).

**Invariants:**
- `POST /api/admin/server/redeploy-web` requires an admin session/token (401 otherwise).
- Requires `confirmText === "REDEPLOY WEB"` (403 with instructions otherwise).
- Returns 503 if `PLATFORM_API_BASE_URL` is not configured.
- On success, dispatches `{ tenantId: "datasquiz", jobType: "control_plane_redeploy_web", confirm, working_dir }` to `${PLATFORM_API_BASE_URL}/v1/control-plane/jobs` with `Authorization: Bearer ${PLATFORM_API_TOKEN}`, and records a `web_redeploy_queued` control-plane audit entry.
- A 409 from the bridge (another control-plane job in flight) is passed through unchanged to the client.
- Bridge: `control_plane_redeploy_web` → `bash scripts/restart-web.sh` (git pull + rebuild with `GIT_SHA` + recreate + authenticated gitSha self-verification against `/api/internal/health/ready`, mirroring `scripts/redeploy-marketplace.sh`).
- Bridge `dispatchJob()` serializes control-plane jobs via a module-level in-flight flag: a second `control_plane_*`/`bridge_control` dispatch while one is running returns 409 instead of spawning a concurrent job.
- UI: `/manage → Infrastructure → Control Plane` has a "🚀 Redeploy Web" button (confirm dialog + `confirmText: "REDEPLOY WEB"`) alongside "Rebuild Web Container"/"Update Web".

**Tests:** `test/routes-admin-system.test.js` (admin-gated route list, confirmText guard, 503 when bridge unconfigured), `test/app.test.js` (successful dispatch posts `control_plane_redeploy_web` to bridge; 409 passthrough).

### GPU detection gate (ARCH — IMPLEMENTED)

Scripts 0 and 1 MUST detect NVIDIA GPUs on instances where `nvidia-smi` is installed at `/usr/bin/nvidia-smi` but not on `$PATH` (e.g. sudo-restricted PATH on g4dn instances).

**Invariant:** Both Script 0 bootstrap block and Script 1 GPU detection MUST check `/usr/bin/nvidia-smi` explicitly when `command -v nvidia-smi` fails. `GPU_TYPE` must be set to `nvidia` (not `none`) when the binary exists and responds.

**ARCH tests:**
- `ARCH: Script 1 GPU detection checks /usr/bin/nvidia-smi fallback when command -v fails`
- `ARCH: Script 0 bootstrap hardware detection checks /usr/bin/nvidia-smi fallback`

### CONTROL_PLANE_AUTH_KEY dispatch gate (ARCH — IMPLEMENTED)

The control plane auth key must flow from control plane → dispatch payload → bridge env → script env on every deploy.

**Invariant:**
- `job-runner.js` buildDispatchPayload MUST include `controlPlaneAuthKey`
- Bridge `buildCommand()` MUST export `CONTROL_PLANE_AUTH_KEY=<value>` when `payload.controlPlaneAuthKey` is present
- Scripts can then call `fetch_dynamic_policy()` — quota limits (storage_gb, ingestion_gb, RPM) are applied at deploy time

**ARCH tests:** covered by Plane sync enforcement gate tests (items 5 and 6 above)

### CPU-only T70 timeout gate (ARCH — IMPLEMENTED)

Script 4 T70 (LiteLLM model execution) MUST use an extended timeout when `GPU_TYPE=none`.

**Invariant:** `_t70_timeout` MUST be **300** when `GPU_TYPE=none` (CPU cold start can take several minutes) and **60** when GPU is present. Hard-coding 30s causes false `degraded` status on CPU-only nodes.

**Model-selection invariant (FC-06-T70-01):** T70 MUST try `ollama/${OLLAMA_DEFAULT_MODEL}` and the bare default model **before** the arbitrary first `/v1/models` entry — matching T76. Otherwise nodes like ai2 can pass T76 via `ollama/gemma3:12b` while T70 fails on a non-executable first catalog model.

**ARCH tests:**
- `FC-06-T70-01: Script 4 T70 prefers OLLAMA_DEFAULT_MODEL like T76 before first /v1/models entry` (`AIPlatformAutomation/test/platform.test.js`)

### Current suite baseline
- `npm test` emits the current automated control-plane TAP summary. Do not copy a fixed count forward as a release gate.
- Treat the command output as source of truth if the count changes again; update this doc in the same change.

### Shopfront registration scope gate (ARCH + SPEC — IMPLEMENTED)

Shopfront registration must respect infrastructure scope on first render and after capability hydration.

**Invariants:**
- Shared/on-demand registration is available only when a linked infrastructure node is explicitly marked default.
- Hosted registration remains available even when no default shared node exists.
- Hosted package scope is constrained to `enterprise` and `custom`.
- Shared package scope remains the full shared-visible plan set.
- Initial render and hydrated `/api/shopfront/registration-capabilities` state must agree; no first-render scope drift.
- Public hosted candidate-node selection must use a sanitized public endpoint, never an admin-only infrastructure endpoint.
- Hosted node selection in the public form must be described as registration intent; final deployment node assignment is confirmed during operator approval.

**Regression tests:**
- `SPEC: linked shared nodes without a default do not expose on-demand registration`
- `SPEC: /api/register rejects shared tenants when no default infrastructure node is configured`
- `SPEC: GET /api/shopfront/dedicated-nodes is public and returns sanitized candidate server metadata`
- `SPEC: registration capabilities keep package scope aligned across shared and hosted modes`
- `SPEC: no default shared node keeps hosted scope available without exposing shared scope`
- `SPEC: default-node fallback exposes live ai3 pool but keeps shared packages gated until default is moved`
- `ARCH: hosted deployment uses node selector — tenant ID stays the same org, domain is the node`
- `shopfront source enforces initial package scope from hosting availability`
- `shopfront source records hosted-node selection as registration intent, with final node confirmed later`

**ai2/ai3 fallback contract (2026-06-03):**
- Public pool discovery may fall back to any active, heartbeating AI node when the default node is stale.
- Shared/on-demand package availability still requires an explicit default node. A non-default fallback node may be selectable for Apps AI routing, but it must not silently enable shared tenant registration.
- Operator action after a default outage: mark the healthy fallback node as default, then shared package availability returns.

### Node registration isolation gate — MANDATORY REGRESSION
- Registering a new node with an existing tenant's tenantId (e.g. tenantId='datasquiz', rootDomain='ai3.datasquiz.net') MUST create a new independent tenant derived from the root domain ('ai3'), NOT return addNodeToExistingTenant.
- The new tenant MUST have package_type='super_admin' and is_server_admin=true for dedicated deployments.
- The registration API response MUST NOT contain a bootstrapCommand or addNodeToExistingTenant flag.
- Verification email MUST be queued to the submitted email address.
- SPEC test: "shopfront registration with existing datasquiz tenant on new node creates independent super_admin tenant"

### Wizard defaults gate — MANDATORY REGRESSION
- ENABLE_HERMES MUST be in wizard base defaults (pre-checked for all plans).
- ENABLE_INGESTION MUST NOT be in wizard universal base defaults — it is opt-in per user's custom service selection.
- ARCH test: "wizard plan defaults include ENABLE_HERMES but not ENABLE_INGESTION"

### Shopfront security gate — MANDATORY REGRESSION
- app.js MUST NOT contain response.addNodeToExistingTenant or response.bootstrapCommand — bootstrap tokens are only accessible via the dashboard Bootstrap Server tab after email verification + payment.
- ARCH test: "shopfront registration handler does not expose bootstrapCommand in response"

### Tenant scope and linked-node routing gate (ARCH + SPEC — IMPLEMENTED)

Shared and dedicated tenants do not own the same runtime surface. Tests must pin the scope boundary and the bridge path used to query it.

**Invariants:**
- Shared tenants inherit the shared stack from the explicitly linked default infrastructure node; they do not own tenant-local LiteLLM/Ollama/Qdrant/Hermes instances.
- Dedicated super-admin tenants own the node-local shared stack and expose it to hosted/shared tenants through linked-node bridge APIs.
- Linked-node runtime queries must resolve through the backend node link (`deployment_nodes` + `resolveNodeBridge()`), never by inferring a host from shopfront copy or dashboard state.
- Operator-visible runtime status for a tenant must be API-first: control plane → linked node bridge → tenant runtime-status payload.
- The runtime-status payload must make the shared-stack boundary visible:
  - ProxyLLM base URL
  - Hermes LiteLLM wiring state
  - Hermes/OpenClaw heartbeat signal evidence
  - Hermes/OpenClaw latest message evidence from timestamped bridge logs
  - OpenClaw channel enablement
  - deployment heartbeat readiness
- Multi-entrypoint/load-balanced server linking depends on this route contract remaining node-scoped and token-authenticated.

**Regression tests:**
- `shared tenant config-template enforces super-tenant model inheritance and litellm gateway defaults`
- `SPEC: linked shared nodes without a default do not expose on-demand registration`
- `SPEC: GET /api/shopfront/dedicated-nodes is public and returns sanitized candidate server metadata`
- `node runtime-status: requires admin auth`
- `node runtime-status: proxies linked-node tenant runtime state through bridge API`
- `ARCH: Bridge exposes tenant runtime-status for linked-node scope and heartbeat readiness`
- `runtime-evidence: parseDockerTimestampedLine keeps timestamp and signal`
- `runtime-evidence: extractRecentLogEvidence returns the latest matching timestamped line`
- `ARCH: Hermes shared gateway is explicitly wired to LiteLLM proxy`

Runtime-status now carries both heartbeat and latest message evidence for Hermes and OpenClaw. The live inbound message roundtrip is still the remaining gap until Hermes ingress is fully proven.

### Model-size-aware node routing gate (ARCH-WEB-02 — IMPLEMENTED 2026-06-05)

When the Apps server sends `X-Preferred-Model: ollama/gemma3:4b` on a gateway request, the gateway prefers nodes whose KPI model list includes that tag.

**Invariants:**
- `resolveAppsLitellmTarget(req)` reads `req.headers['x-preferred-model']`.
- When present, fetches each candidate node's model list from `GET <node>/v1/node/kpi` (TTL 60s, `nodeModelCache` Map).
- Nodes with a matching model in `kpi.models` go first; non-matching nodes remain as fallback.
- If all KPI fetches fail or no node matches, falls back to standard round-robin (gateway never rejects the request based on model mismatch).
- Omitting `X-Preferred-Model` leaves existing round-robin behaviour unchanged.

**Regression tests:**
- `ARCH: gateway resolveAppsLitellmTarget prefers node with matching X-Preferred-Model over round-robin order`
- `ARCH: gateway falls back to round-robin when no node model list matches X-Preferred-Model`
- `SPEC: Apps gateway returns safe route metadata on chat responses` (existing — covers baseline routing)

### Apps gateway routing gate (Gate 1 — IMPLEMENTED 2026-06-04)

Apps AI features must use the Web gateway (`/api/apps/v1`) as their primary route, with direct ProxyLLM key access as migration fallback only.

**Invariants (Datasquiz_Web_AI):**
- `GET /api/apps/v1/models` and `POST /api/apps/v1/chat/completions` only select active `ai-node` records with a recent heartbeat (< 5m).
- The proxy forwards the request to the selected node's LiteLLM endpoint and adds safe `datasquizRoute` metadata (source, gateway, node, model — no secrets).
- If a selected AI node has no public `litellm_proxy_url`, the Web gateway MUST route through the node bridge at `/v1/control-plane/tenants/:tenantId/litellm-proxy/*` using the stored node platform token. It MUST NOT derive or call raw `http://<node>:4000` directly from Web.
- Bridge-auth headers are upstream-only. They must never appear in `datasquizRoute`, routing history, or API responses.
- If all nodes are unreachable, the gateway returns `503`; it does not fall back internally.

**Regression tests (commit `66ea0f8`):**
- `SPEC: Apps gateway /api/apps/v1/models returns 401 without node-api-token`
- `SPEC: Apps gateway /api/apps/v1/models returns active model list from pool with valid token`
- `SPEC: Apps gateway /api/apps/v1/chat/completions requires auth`
- `SPEC: Apps gateway uses authenticated AI bridge LiteLLM proxy when node has no public LiteLLM URL`
- `SPEC: default-node fallback exposes live ai3 pool but keeps shared packages gated until default is moved`

**Invariants (Datasquiz_Apps_AI):**
- `POST /api/manage/generate-app` and `POST /api/manage/apps/:id/refactor` must try the gateway first when a node with `nodeApiToken` is configured, before falling to direct ProxyLLM key.
- Direct ProxyLLM (`proxyllmKey`) is migration fallback only. Standalone external providers are used only when both gateway and direct paths fail.
- Response never exposes `proxyllmKey` or `nodeApiToken` in any code path.

**Regression tests (commit `deab050` on apps.datasquiz.net):**
- `T108: SPEC: generate-app uses gateway endpoint with node API token when linked-node nodeApiToken is set`
- `T109: SPEC: generate-app falls back to direct ProxyLLM when gateway returns 503`
- `T110: SPEC: generate-app and refactor responses never expose proxyllmKey or nodeApiToken`
- `T111: ARCH: callGatewayLLM helper and linked-node:direct fallback source exist in server.js`

Run gate: `npm test` on apps.datasquiz.net → **176 pass / 0 fail** (2026-06-04 baseline).

### Plane API key pre-approve gate (P2-PLANE-PRECHECK-01 — IMPLEMENTED 2026-06-18)

`simulatePreDeployRouting` (`routes/admin-tenants.js`) emits `warn("plane-api-key")` when
`PLANE_API_URL` is configured but `PLANE_API_KEY` is missing. Shown to the operator in the
pre-approve modal before clicking Approve — prevents silent Plane sync failures on failed deploys.

**Invariants:**
- When `PLANE_API_URL` is non-empty and `PLANE_API_KEY` is empty: `plane-api-key` check present in `routingSimulation.checks`, `ok: true` (warn, not fail — does not block approval).
- When both are set (or neither): no `plane-api-key` check emitted.
- Check message matches `/PLANE_API_KEY is missing/`.

**Regression tests:**
- `P2-PLANE-PRECHECK-01: pre-approve-check warns when PLANE_API_URL configured but PLANE_API_KEY missing` (in `test/routes-admin-tenants.test.js`)

### External provider keys gate (ARCH-WEB-04 — IMPLEMENTED 2026-06-05)

The `POST /api/tenant/:id/configure-models` endpoint (IS_SERVER_ADMIN only) accepts optional `groqKey`, `geminiKey`, `openrouterKey` fields and forwards them as `LITELLM_GROQ_KEY`, `LITELLM_GEMINI_KEY`, `LITELLM_OPENROUTER_KEY` env exports in the bridge job so Script 3 can write the LiteLLM fallback model list.

**Invariants:**
- `groqKey`, `geminiKey`, `openrouterKey` are optional. When non-empty, they are included in the `platform://tenant_action` command hint params.
- Bridge `tenantActionCommand("configure-models", params)` exports `LITELLM_GROQ_KEY`, `LITELLM_GEMINI_KEY`, `LITELLM_OPENROUTER_KEY` alongside `OLLAMA_MODELS_NEW` when present.
- Response includes `externalProviders: ["groq", "gemini", "openrouter"]` (names only, never raw keys).
- Raw key values never appear as top-level response fields.
- `/manage → Dashboard → Actions → Local LLM Models` shows a collapsible "External Provider Fallback Keys" section with 3 password inputs. After save: inputs are cleared and placeholder shows `[configured]`.

**Regression tests:**
- `SPEC: configure-models with groqKey in body includes LITELLM_GROQ_KEY in bridge job env`
- `SPEC: configure-models requires IS_SERVER_ADMIN — non-admin tenant gets 403` (existing gate)
- `SPEC: configure-models response never includes raw model keys or platform tokens` (existing gate)
- `ARCH: bridge tenant_action configure-models chains model update, health check, and tests` (existing gate)

### Server-admin model inventory gate (Gate 2 — IMPLEMENTED 2026-06-05)

The server-admin Actions model configurator must hydrate from live node inventory before saving policy.

**Invariants:**
- Bridge exposes `GET /v1/control-plane/tenants/:tenantId/model-inventory`.
- Web exposes tenant-auth `GET /api/tenant/:tenantId/model-inventory` for `IS_SERVER_ADMIN` tenants only.
- Response includes sanitized `configuredModels`, `installedLocalModels`, `gatewayModels`, `suggestedLocalModels`, and `warnings`.
- Response never includes raw platform tokens, LiteLLM master keys, or provider keys.
- UI renders installed/configured local models as addable controls and keeps gateway-only external models as route context.

**Regression tests:**
- `SPEC: server-admin model inventory proxies sanitized bridge model inventory`
- `ARCH: server-admin model configurator loads node model inventory before configure-models`
- `ARCH: bridge exposes model-inventory with Ollama and LiteLLM model sources`

### Use Case Composer gate (UC-COMPOSER — Phase 01a shipped 2026-06-09)

UC-COMPOSER is an **integral architecture component** (API-first, server-only compose, modular catalog-driven stack, zero hardcoded plans). Ground truth: `docs/USECASE_COMPOSER_REVIEW.md`.

**Phase matrix:**

| Phase | Status | Gate |
|-------|--------|------|
| UC-COMPOSER-01 audit | ✅ | `docs/USECASE_COMPOSER_REVIEW.md` + TODO sprint block |
| UC-COMPOSER-01a parity | ✅ | `npm run test:ux-usecase` + compose SPECs below |
| UC-COMPOSER-02 dual-tier | ✅ | `UC-COMPOSER-02: compose API returns dual-tier solutions array` |
| UC-COMPOSER-03 BPM viz | ✅ | `public/framework/use-case-composer.js` + `UC-COMPOSER-03` gate |
| UC-COMPOSER-04 automation | ✅ | `lib/compose-stack.js` full registry compose + `workflowArtifact` on enterprise tier |
| UC-COMPOSER-05 Apps bridge | ✅ | Apps `SPEC: generate-app accepts optional templateBundle` (256/0/0 on apps authority) |
| UC-COMPOSER-06 sign-off | ✅ | live smoke S9 + `UC-COMPOSER-06` gate (operator CX walkthrough optional) |

**Invariants (01a):**
- `POST /api/use-cases/compose` runs on Web authority; shopfront and `/manage` are thin clients sharing `renderUseCaseComposeResultHtml`.
- Buyers do **not** pick Plan fit — `inferRecommendedPackage()` selects plan from catalog + services.
- AI merge via `resolveAppsLitellmTarget`; catastrophic failure → `generation.source="pattern-fallback"` with HTTP 200.
- `templateConfig` / `templateBundle` never include provider keys, LiteLLM master keys, tokens, or passwords.
- Register prefill uses `sessionStorage` pending blueprint contract (`savePendingUseCaseBlueprint`).

**Regression tests:**
- `npm run test:ux-usecase` — ARCH gates (no Plan fit, fallback source, architecture invariants)
- `SPEC: use-case compose infers recommended package when packageCode omitted`
- `SPEC: compose API infers plan and returns rich blueprint without packageCode`
- `SPEC: AI-backed use-case composer returns deployable JSON and strips secrets`
- `SPEC: AI-backed use-case composer falls back explicitly when gateway is unavailable`
- `UC-COMPOSER-02: compose API returns dual-tier solutions array`
- `UC-COMPOSER-03: buildBpmGraph produces process and stage nodes`
- `UC-COMPOSER-04: stack compose spans full service registry (Dify, LibreChat, …)`
- `UC-COMPOSER-04: brief selects Dify and LibreChat from enterprise package`
- `UC-COMPOSER-04: compose API attaches pattern N8N workflow on enterprise automation tier`
- `UC-COMPOSER-06: live smoke S9 compose scenario wired`
- `TEST-DEEP-01: live smoke S8 manage panel scenarios wired`
- `ARCH-WEB-UC-TAB: manage exposes Use Case Generator tab with compose wiring`
- Live smoke **S8** — `REQUIRE_LIVE_TESTS=true CONTROL_PLANE_API_URL=http://127.0.0.1:8081 ./scripts/test-live-smoke.sh` (manage APIs)
- Live smoke **S9** — same runner; asserts dual-tier compose + enterprise `workflowArtifact`
- `use-case UI includes lifecycle filter and deploy-this-solution action`

### AI-backed use-case composer gate (ARCH-WEB-03 — superseded by UC-COMPOSER 2026-06-09)

Legacy id **ARCH-WEB-03** — see **UC-COMPOSER** section above for current phase matrix and tests.

### configure-models security gate (Gate 2 partial — IMPLEMENTED 2026-06-04)

The model reconfigure endpoint is IS_SERVER_ADMIN only and dispatches exactly one chained bridge job.

**Invariants:**
- `POST /api/tenant/:id/configure-models` returns 403 for non-IS_SERVER_ADMIN tenants.
- One `tenant_action` job is created per request; the bridge chains `--ollama-update && --health-check && Script 4` as a single command.
- Response never contains fields matching `/key|token|secret/i` at the top level.

**Regression tests (commit `5b0ae96`):**
- `SPEC: configure-models requires IS_SERVER_ADMIN — non-admin tenant gets 403`
- `SPEC: configure-models dispatches one bridge job for update-models chain`
- `SPEC: configure-models response never includes raw model keys or platform tokens`

**Fixed:** `update_ollama_models()` now reads `OLLAMA_MODELS_NEW` first, writes it to `platform.conf`, optionally wipes old models when `OLLAMA_WIPE_OLD=true`, then re-pulls. Commit `e7e800d` in `AIPlatformAutomation`, pushed to GitHub, CI syncs to ai2 and ai3.

### Routing Audit gate (ARCH-WEB-01 — IMPLEMENTED 2026-06-05)

The `/api/admin/routing-history` endpoint surfaces AI gateway events from `platform_activity_log` and is accessible from the `/manage → Monitoring → Routing Audit` panel.

**Invariants:**
- `GET /api/admin/routing-history` returns 401 without admin session.
- Authenticated response shape is `{ ok: true, events: [...], total, limit, offset }`.
- Events are filtered from `platform_activity_log WHERE action IN ('ai_route_success', 'ai_route_failed')`.
- Supports query filters: `tenant`, `nodeId`, `gateway`, `success`, `since`, `limit` (max 500), `offset`.
- `/manage → Monitoring` renders a "Routing Audit" table (date, tenant, node, model, latencyMs, success) loaded from `GET /api/admin/routing-history?limit=20`.

**Regression tests:**
- `SPEC: GET /api/admin/routing-history without admin session returns 401`
- `SPEC: GET /api/admin/routing-history with admin session returns { events, total, limit, offset }`
- `SPEC: Apps gateway returns safe route metadata on chat responses` (existing — verifies end-to-end routing event is persisted and queryable)

### Boot-path deploy smoke (AUDIT-LOOP-01 — IMPLEMENTED 2026-07-16, partial)

Postmortem tool for BLANK-WEB-01. `scripts/audit-boot-path-smoke.js` parses `index.html` for
every `/api/public/framework/*.js|css` reference and fetches each against a real host, asserting
200 + the right MIME type — the exact signature of the BLANK-WEB-01 failure (404 JSON, MIME-refused
script). Wired into `scripts/restart-web.sh` to run against the public URL after every deploy's
gitSha self-verification succeeds. **Deliberately WARN, not FAIL** — this is a new, unproven check
and a bug in it must never block or confuse an otherwise-successful deploy. Deliberately
dependency-free (Node's built-in `fetch`, no Playwright/Chromium) — this box hit two OOM kills
during today's test runs; adding a browser dependency for deeper checks (dead-tab detection,
ghost-text contrast, CTA liveness — the rest of the 2026-07-16 live-audit method) is a real
resourcing decision for the operator, not something to add silently. `/manage`'s raw HTML is a
~1.4KB client-hydration shell either way (healthy or broken) — a tag-count heuristic was tried and
removed here because it can't distinguish the two states without executing JS; **still open** for
whoever picks up the Playwright-dependent half of AUDIT-LOOP-01.

Run manually: `npm run audit:boot-path -- https://ai.datasquiz.com`

**Regression test:** `AUDIT-LOOP-01: boot-path smoke script exists, is wired into restart-web.sh,
and its asset extraction matches index.html` (`test/docs-gate-truth.test.js`)

### Preview art letterbox gate (PREVIEW-ART-LETTERBOX-01 — IMPLEMENTED 2026-07-16)

Live audit found the storefront preview sheet's "Opening scene" panel and every "Worlds" grid
card rendering a tiny sliver of art inside a mostly-empty card. Root cause: `.ps-signature-grid`
used `align-items: center`, so `.ps-signature-visual` (no aspect-ratio of its own) was sized to
match the copy column's text height (~120px) — completely unrelated to the actual asset shape.
Preview screenshots are 9:16 portrait phone frames (real asset size 540x960); `object-fit:contain`
inside a ~349x120 box then shrank the image to a ~67px-wide strip. `.ps-world-media` had the
same class of bug from the opposite direction: a 16:10 landscape box with no `object-fit` on its
`<img>`, so the portrait image floated at natural size with large empty margins instead of
filling the tile.

**Invariants:**
- `.ps-signature-grid` uses `align-items: start` — the visual column sizes itself, never
  inherited from the copy column's text height.
- `.ps-signature-visual` has `aspect-ratio: 9 / 16` (matches the real asset shape) with its
  `img`/`svg` set to `object-fit: contain` (show the full screenshot, it's a single hero panel).
- `.ps-world-media` keeps its 16:10 grid-tile geometry by design, but its `img`/`svg` now use
  `object-fit: cover` (crop-to-fill — no more empty-margin boxes in the chooser grid).

**Regression test:** `PREVIEW-ART-LETTERBOX-01: preview sheet media boxes size to the real 9:16
asset shape instead of borrowed row height` (`test/ux-align-gate.test.js`) — strips CSS comments
before asserting, so explanatory comments referencing the banned pattern can't false-positive
the gate.

### Learn companion honesty gates (LEARN-DEAD-LOOP-01 / LEARN-COACH-DUP-01 / LEARN-NAME-PREFILL-01 — IMPLEMENTED 2026-07-16)

Live audit (`docs/LIVE_PRODUCT_AUDIT_2026-07-16.md`) proved the Learn companion's only CTA
answered with an AI shrug and no state change, stacked duplicate filler lines, and pre-filled
the learner name with `player`. Contracts in `public/framework/tenant-portal-shell.js`:
- Uncertain guided-next action must invite a concrete pick ("Let's pick together…" / "Pick with
  me") — the "I do not know yet which option is best" shrug is banned copy (`doesNotMatch` gate).
- The companion instruction line renders only when it differs from the state utterance
  (no duplicated coach lines).
- Learner identity is never seeded with a canned name; the input uses `placeholder="Your name"`.

**Regression tests (test/portal-household-gate.test.js):**
- `COMPANION-V2-01 + COMPANION-STATE-01` (updated copy assertions + shrug ban)
- `LEARN-COACH-DUP-01: companion never renders the instruction note when it duplicates the state utterance`
- `LEARN-NAME-PREFILL-01: learner identity is never pre-filled with a canned name`

### Framework script serving gate (FRAMEWORK-SCRIPT-SERVE-01 — IMPLEMENTED 2026-07-16)

Root cause of the 2026-07-16 blank-`/manage` production incident: `index.html` referenced
`/api/public/framework/service-port-validation.js` (PORT-VALIDATE-DRY-01 extraction) but the
file was never added to `frameworkJsAssets` in `routes/public-and-internal.js` — the 404 came
back as JSON, strict MIME checking refused the script, and the entire admin UI rendered 26 DOM
nodes. The old gate only grepped `index.html` for the string (test-theater); it stayed green
while production was blank.

**Invariant:** every `/api/public/framework/*.js` reference in `index.html` must be served 200
with a JavaScript MIME type by the real app.

**Regression test:** `FRAMEWORK-SCRIPT-SERVE-01: every framework script referenced by index.html
is actually served as JavaScript (2026-07-16 blank-/manage incident)`

### Embeddings gateway (CAP-ADOPTION-01 — IMPLEMENTED 2026-07-16)

CAP-EMBED-01 shipped fail-closed embedding-capability *detection* (`GET /api/apps/v1/capability`
exposes an honest `embedding` key; `resolveAppsLitellmTarget` already classified
`X-Preferred-Model`/`X-Model-Tier` hints matching `EMBED_MODEL_PATTERNS` and failed closed with
503 when no active node carries an embedding model) — but no route ever actually called one.
`POST /api/apps/v1/embeddings` closes that gap: proxies to LiteLLM's `/v1/embeddings` on an
active embedding-carrying node, structurally identical to the existing `chat/completions`/
`images/generations` gateway routes (same `requireAppNodeAuth` → `resolveAppsLitellmTarget` →
`proxyToLitellm` pipeline, so it inherits the same fail-closed routing for free). Live-verified
directly against ai3 LiteLLM: `ollama/nomic-embed-text:latest` returns proper OpenAI-compatible
768-dim vectors. First real consumer: Apps `POST /api/shopfront/semantic-search`.

**Regression tests (test/routes-apps-gateway.test.js):**
- `CAP-ADOPTION-01: POST /api/apps/v1/embeddings requires app-node auth`
- `CAP-ADOPTION-01: embeddings proxies to LiteLLM /v1/embeddings with gateway metadata once authed`
- `CAP-ADOPTION-01: embeddings fails closed (503) when resolveAppsLitellmTarget finds no embedding carrier`

### Model eval matrix gate (MODEL-EVAL-MATRIX-01 — API + UI SHIPPED 2026-07-18, gpt.md §7)

`GET /api/admin/model-eval-matrix` aggregates the same `platform_activity_log` rows the
Routing Audit gate reads, grouped by `details_json->>'model'`. No new telemetry — this is
a pure rollup. **Honest scope:** only `requests`, `successRate`, `fallbackRate`,
`avgLatencyMs`, `p95LatencyMs` are derivable from what's already captured. Cost-per-request
and schema-validation pass rate from gpt.md §7 are NOT included — that data isn't tracked
anywhere yet; do not add fabricated zero/null placeholders for them, add real instrumentation
first if that scope is picked up. **`/manage` UI panel (2026-07-18):** a "📊 Model Eval
Matrix" collapsible panel now lives in the Monitoring tab, directly under Routing Audit
(`app.js`, `model-eval-matrix-panel`/`model-eval-matrix-refresh-btn`), lazy-initialized on
first Monitoring-tab open via the same `manage-monitoring` toggle pattern the Routing Audit
panel uses. Renders model/requests/success/fallback/avg-latency/p95-latency columns; empty
state and fetch-error copy shown per admin-panel convention (raw `err.message` is fine here —
`/manage` is exempt from `ERROR-STATE-TRUST-01`).

**Invariants:**
- `GET /api/admin/model-eval-matrix` returns 401 without admin session.
- Authenticated response shape is `{ ok: true, matrix: [...], since }`, sorted by `requests` descending.
- Each matrix row: `{ model, requests, successRate, fallbackRate, avgLatencyMs, p95LatencyMs }` — no `cost` or `schemaValidationRate` keys.
- Supports optional `since` query filter (ISO timestamp).
- `/manage` Monitoring tab renders a `model-eval-matrix-panel` calling this API, lazy-initialized like the other Monitoring sub-panels.

**Regression tests:**
- `SPEC: GET /api/admin/model-eval-matrix without admin session returns 401`
- `MODEL-EVAL-MATRIX-01: GET /api/admin/model-eval-matrix aggregates routing-audit rows per model (latency, success rate, fallback rate)`
- `MODEL-EVAL-MATRIX-01: /manage Monitoring tab has a Model Eval Matrix panel calling the aggregation API`

### AI quality review queue gate (AI-QUALITY-REVIEW-QUEUE-01 — SHIPPED 2026-07-18, gpt.md §22)

New `ai_quality_flags` table (`lib/schema.js`) — flagged AI outputs (safety-filter hit,
validation failure, repeated regeneration) land here for admin review. Explicitly distinct
from `platform_activity_log` (an event stream, not a review workflow) and from
`platform_alerts` (generic ack/resolve, no reviewer attribution or approve/reject/escalate
semantics).

**Ingestion:** `POST /api/internal/ai-quality/flags` — same `PLATFORM_CALLBACK_TOKEN` Bearer
auth as the quota callbacks (`routes/public-and-internal.js`), for Apps/APPS or any
AI-generating surface to report a flagged output. `flagType` required; `tenantId`, `nodeId`,
`appId`, `source`, `detail` all optional. Not yet called by Apps/APPS — this ships the
receiving infrastructure first (same incremental API-then-integration pattern as
`MODEL-EVAL-MATRIX-01`); wiring Apps/APPS to actually call it is a follow-up.

**Admin API** (`routes/admin-system.js`):
- `GET /api/admin/ai-quality-flags?status=&tenant=&limit=&offset=` — defaults to no status
  filter; `pendingCount` always reflects the true pending total regardless of the `status`
  filter applied to the returned page.
- `POST /api/admin/ai-quality-flags/:id/review` `{ action: 'approve'|'reject'|'escalate', note, reviewedBy }`
  — stamps `status`/`reviewed_by`/`reviewed_at`/`review_note`; 404 for an unknown id, 400 for
  an invalid `action`.

**UI:** `/manage → Monitoring → 🚩 AI Quality Review Queue` — collapsible sub-panel next to
Model Eval Matrix, same lazy-init-on-tab-open pattern. Defaults to "Pending only" filter.
Each pending row offers ✓ Approve / ✕ Reject / ⚠ Escalate buttons that call the review
endpoint and refresh the list; reviewed rows show the reviewer name instead.

**Regression tests:**
- `AI-QUALITY-REVIEW-QUEUE-01: ingestion endpoint rejects missing PLATFORM_CALLBACK_TOKEN bearer`
- `AI-QUALITY-REVIEW-QUEUE-01: ingestion endpoint accepts callback bearer and inserts a flag`
- `AI-QUALITY-REVIEW-QUEUE-01: ingestion endpoint requires flagType`
- `AI-QUALITY-REVIEW-QUEUE-01: GET /api/admin/ai-quality-flags returns flags with pagination and pending count`
- `AI-QUALITY-REVIEW-QUEUE-01: POST /api/admin/ai-quality-flags/:id/review rejects an invalid action`
- `AI-QUALITY-REVIEW-QUEUE-01: POST /api/admin/ai-quality-flags/:id/review approves a flag and stamps reviewer`
- `AI-QUALITY-REVIEW-QUEUE-01: POST /api/admin/ai-quality-flags/:id/review returns 404 for unknown flag`
- `AI-QUALITY-REVIEW-QUEUE-01: /manage Monitoring tab has a review queue panel with approve/reject/escalate actions`

### Companion agent-chat gateway (SHOPFRONT-COMPANION-AGENT-01 — backend infrastructure SHIPPED 2026-07-19, gpt.md epic)

`POST /api/apps/v1/agents/:agentId/chat` (`routes/apps-gateway.js`) — anonymous-safe proxy to a
Letta agent's `/v1/agents/:agentId/messages`, shipped ahead of a specific provisioned companion
agent (the "ship the receiving/transport infrastructure first" pattern also used for
`AI-QUALITY-REVIEW-QUEUE-01`). Auth is the same `NODE_API_TOKEN` gateway-token pattern as
`/api/apps/v1/chat/completions` — no tenant API key, no per-visitor auth (that's a separate,
still-open design question for the epic).

**Explicit v1 default (not a decided platform architecture):** resolves only to the DEFAULT
super-tenant's own Letta instance (`getDefaultSuperAdmin()` → `resolveRuntimeServiceUrl(tenantSlug,
"letta")`). Letta is not a pool-routable service like LiteLLM yet — building that is separately
scoped, larger engineering (see `SHOPFRONT-COMPANION-AGENT-01` in `TODO.md`). This route lets
*any* agent ID on the default node's Letta be reached anonymously; it does not itself define or
provision "the companion agent."

**Invariants:**
- Returns 401 without a valid app-node Bearer token.
- Returns 503 with `reason:"no_default_super_tenant"` when no default super-tenant is configured.
- Returns 503 with `reason:"letta_not_configured"` when Letta isn't in the default node's service
  selection (`resolveRuntimeServiceUrl` throws).
- On success, proxies to `<letta base>/v1/agents/<agentId>/messages` via the shared `proxyToLitellm`
  helper (fully generic despite its name — a raw HTTP proxy + routing-audit logger, not
  LiteLLM-specific), with `gateway:"/api/apps/v1/agents/chat"` in routing-audit metadata.

**Regression tests** (`test/routes-apps-gateway.test.js`):
- `SHOPFRONT-COMPANION-AGENT-01: POST /api/apps/v1/agents/:agentId/chat requires app-node auth`
- `SHOPFRONT-COMPANION-AGENT-01: agent-chat fails closed (503) when no default super-tenant is configured`
- `SHOPFRONT-COMPANION-AGENT-01: agent-chat fails closed (503) when Letta isn't in the default node's service selection`
- `SHOPFRONT-COMPANION-AGENT-01: agent-chat proxies to the default super-tenant's Letta with gateway metadata`

### AI pool IA gate (Gate 3 partial — IMPLEMENTED 2026-06-04)

**Invariants:**
- `/manage → Infrastructure → AI Tenants` renders a "⚙ Datasquiz AI Pool" group header with pool status (online/offline/capacity) above the registered nodes grid.
- Each node card shows its `tenantSlug` chip (ai2, ai3, datasquiz) as the physical node identifier.
- Each node card has a "🌐 Gateway Test" button that calls `POST /api/admin/super-admins/:tenantId/gateway-test` and shows latency inline.
- The gateway-test endpoint looks up the node's `api_endpoint`, calls `/health` on the bridge, and returns `{ ok, latencyMs }`.

**Evidence:** commit `e792a1d` (app.js + create-app.js). Pool header rendering covered by `ARCH-MANAGE-INFRA-02` test (group header, default node status, capacity state).

### UX primitives gate (P0/P1 — IMPLEMENTED 2026-06-04)

Applies to both `Datasquiz_Web_AI` (`34303b2` + `9b35384`) and `Datasquiz_Apps_AI` (`c887fd1` → `e1aee7d`).

**Shipped invariants:**

| Item | Invariant | Evidence |
|------|-----------|----------|
| UX-W-02 | No `role="button"` on non-`<button>` elements in app.js. Setup tab lock uses `aria-disabled="true"` + `.tab-locked` CSS class. | ARCH test green; 0 `role="button"` matches |
| UX-W-04 | `showToast(message, type)` exists in `app.js` with `success\|error\|warn\|info` types, fixed bottom-right container, 4s auto-dismiss. | ARCH test green `34303b2` |
| UX-W-09 | `GET /api/shopfront/registration-capabilities` returns `sharedUnavailableReason` string when `sharedAvailable: false`. Reason is one of: no nodes / no default / node offline / node inactive / at capacity. | SPEC test green `9b35384` |
| UX-W-11 | `.skeleton-line` / `.skeleton-card` CSS shimmer component exists. "Loading…" replaced in monitoring, infra, and KPI panels. | ARCH test green |
| UX-W-12 | `.field.error` and `.field-error-msg` CSS exist. `setFieldError(el, msg)` / `clearFieldError(el)` helpers exported on `window`. Shopfront email and tenantId fields validate on blur. | ARCH test green `34303b2` |
| UX-A-01 | Marketplace app cards render `.rating-badge.rating-<value>` when `app.rating !== "all"`. | ARCH test green `4c07b56` |
| UX-A-06 | Apps `styles.css` has `.field.error` and `.field-error-msg`. `setFieldError` / `clearFieldError` defined in `app.js`. | Shipped `6fd2d2e` |

**Pending gates (blocked on server capacity for test runs):**

| Item | What's needed |
|------|--------------|
| UX-W-01 | `parseScriptOutputEvents` parses `DQ_CHECK=suite\|status\|name`; phase-bar and T-list in deploy stream |
| UX-W-05 | `GET /api/admin/summary` returns `nodeExhaustion[]`; Overview tab renders bars (bridge KPI schema confirmed: `cpuPercent`, `memoryPercent`, `diskPercent`, `gpuEnabled`, `gpuInfo`) |
| UX-W-06 | `POST /api/admin/tenants/:id/jobs/:jobId/pre-approve-check` endpoint + approval modal wiring |
| UX-W-07 | `.hamburger-btn` + `.mobile-nav-drawer` at 768px breakpoint |

## Execution Commands
```bash
npm run ui:guard
npm test                    # unit scope (excludes *-gate.test.js)
npm run test:gates          # UX/FC contract gates only
npm run test:all            # unit + gates (no verify extras)
npm run verify:prepush      # diagrams + ui:guard + parity + gates + unit
npm run test:parity:apps-mobile   # SSH Apps CSS/markup contract
node --check app.js
node --check create-app.js
node --check lib/repository.js
node --check lib/job-runner.js
```

### Health check layer gate (run_tests job — IMPLEMENTED)

The `run_tests` job type dispatches Script 4 (T0-T71) independently of a full deploy.

**Per-tenant dispatch** (operator admin or super-tenant dashboard):
```
POST /api/admin/tenants/:tenantId/stack-action  { action: "run-tests" }
→ queueRunTests() → deployment_jobs row (job_type=run_tests)
→ bridge buildCommand: bash 4-run-tests.sh <tenantId>
→ callback updates job status; report in test_report_json
```

**Bulk dispatch** (super-tenant dashboard — all managed shared tenants):
```
POST /api/tenant/:superTenantId/run-tests-all
→ queries tenants WHERE shared_hardware_node_id = superTenant.id AND status NOT IN ('wiped','removed')
→ queueRunTests for each → executeJob in series
→ returns { ok, queued: [{tenantId, jobId}], failed: [...], total }
```

**UI entry points:**
- Managed tenant row: "Tests" button → dispatches per-tenant `run-tests` stack-action
- Managed Tenants section header: "Run Tests — All Tenants" → dispatches bulk `run-tests-all`
- Expanded `⋯` panel per tenant: "▶ Tests" button → same per-tenant dispatch

**Invariants:**
- `run_tests` is NOT `post_deploy_health_check` — it runs Script 4 (T0-T71), not Script 3 `--health-check`
- Bulk dispatch requires `IS_SERVER_ADMIN=true` on the calling tenant (403 otherwise)
- Bridge's `buildCommand` handles `run_tests` case with `scripts.script4`

**ARCH tests covering this gate** (in `test/app.test.js`):
- `ARCH: job-runner commandForJob handles run_tests job type and dispatches script4`
- `ARCH: repository.js exports queueRunTests function`
- `ARCH: stack-action handler maps run-tests action to run_tests job type`
- `ARCH: job queue drainer includes run_tests in job_type IN clause`
- `ARCH: POST /api/tenant/:tenantId/run-tests-all endpoint exists`
- `ARCH: bridge server.js buildCommand handles run_tests job type`
- `ARCH: run-tests-all button present in renderTenantOperations managed tenant row`
- `ARCH: run-tests-all endpoint guards is_server_admin`

---

## Web-only authority gate (FC-02)

`web.datasquiz.net` runs **Datasquiz_Web_AI only** — no sibling repo checkouts on disk.

| Host profile | `verify:prepush` expectation | Notes |
|--------------|------------------------------|-------|
| Full dev/CI (Apps + APA siblings present) | **621 pass / 0 fail / 1 skip** (622 tests) | Live `Datasquiz_Apps_AI` + `AIPlatformAutomation` sources |
| Web authority (no siblings) | **592 pass / 0 fail / 30 skip** (622 tests) | UX-WS-01 Apps checks use `test/fixtures/apps-ux-ws-01.snapshot.html`; APA ARCH tests skip when `AIPlatformAutomation` absent |

Refresh `test/fixtures/apps-ux-ws-01.snapshot.html` when Apps workspace-shell mount IDs or framework script paths change on `Datasquiz_Apps_AI`.

---

## Shared framework gates (ARCH-FRAME-06/07/08)

Authority: `public/framework/checkout-payment.js`, `tenant-portal-shell.js`, and `play-listing.js` on Web; Apps proxies `/framework/*.js` from Web.

| ID | Repo | Asserts |
|----|------|---------|
| ARCH-FRAME-06 | Web | `checkout-payment.js` exposes `DatasquizCheckoutPayment.render/bindDummy`; components manifest registers asset; Web `renderPaymentGate()` delegates |
| ARCH-FRAME-07 | Web | `tenant-portal-shell.js` exposes `DatasquizTenantPortal.mount`, `renderKidDashboard`, `renderParentDashboard`, `b2c-household`; components manifest registers asset |
| ARCH-FRAME-07 | Apps | `test/cx-frame-gate.test.js`: `tenant-portal-shell.js`, `#apps-portal-tenant-shell`, `DatasquizTenantPortal.mount`, no duplicate `portal-summary-card` |
| ARCH-FRAME-08 | Web | `play-listing.js` exposes `DatasquizPlayListing.render/bind`; `play-store-sheet--rich`; components manifest registers `play-store-sheet` |
| ARCH-FRAME-08 | Apps | `test/cx-frame-gate.test.js`: loads `/framework/play-listing.js`; `renderPlayStoreListing` delegates to `DatasquizPlayListing` |
| UX-B2C-04 | Web + Apps | `test/ux-align-gate.test.js` + Apps `server.test.js`: rich listing filmstrip, experience blocks, voice chip, sticky Get, viewport modal CSS |
| SHOPFRONT-PLAY-REVIEWS-01 | Web + Apps | `test/ux-align-gate.test.js` + Apps `server.test.js` / `cx-frame-gate.test.js`: Play listing parent-safe reviews carousel (`renderPlayReviewsCarousel`, `.ps-reviews-*`) |
| SHOPFRONT-UNIFY-01 | Web | `test/shopfront-unify-gate.test.js`: `app.js` references `DatasquizPlayListing`; `index.html` loads `play-listing.js`; architecture section names gated deployments, routing strategy, and T0–T76 test suite; `pkg-play-listing-panel` container in `renderPackageDetail` |
| TLS-WILDCARD-01 | Apps (infra) | Apps `server.test.js`: `Caddyfile.example` bare `.net` HTTPS + `scripts/enable-wildcard-tenant-tls.sh` Route53 DNS-01 contract; operator runs on Apps host |
| APP-GRADUATION-01 | APPS + Apps | `test-apps.js` + `cx-frame-gate.test.js`: graduated manifest (`cxAuditStatus`, `parentReviews`) for `bedtime-story` and `kid-companion` |
| APP-TEMPLATE-01 | APPS | `test-apps.js` + `cx-frame-gate.test.js`: `studio.js` + `mountPresetStudio` on bedtime-story |
| PORTAL-HH-GATE | Apps | `test/portal-household-gate.test.js`: learner libs, server routes, household portal wiring |
| PORTAL-HH-01–02 | Apps | `test/learner.test.js` + `test/server.test.js` household CRUD + dashboard integration |

Ref: `PRD.md` § Learn household and learner data model · §14 Parent and kid dashboards + digest composer

Deploy order: **Web first** (framework authority), then Apps redeploy (proxy serves new JS).

---

## Marketplace framework convergence gates (MKT-*)

**Baseline:** `mkt-convergence-1.1.0` · **Authority:** `PRD.md` §2.1 + `docs/generated/framework-modules.json` (truth matrix — overrides stale ✅ rows).

| ID | Repo | Asserts |
|----|------|---------|
| MKT-CONTRACT-01 | All 4 | Matching IDs in four `TODO.md` + PRD §2.1 + `framework-modules.json`; `verify:4repo-docs` |
| MKT-SHOP-CONTRACT-01 | Web | `ARCH-FRAME-08` — `play-listing.js` served (Web has **no** `/api/catalog`) |
| MKT-SHOP-CONTRACT-01 | Apps | `MKT-SHOP-CONTRACT-01` in `server.test.js` — authoritative |
| MKT-MOBILE-GATE-01 | Web | `UX-MOBILE-01/02`, `verify-apps-mobile-layout.sh` — not named MKT |
| MKT-MANAGE-UX-01 | Web | `MKT-MANAGE-UX-01` shell load + `MANAGE-STATE-API-01` on `/api/admin/manage/state` |
| MKT-MANAGE-UX-01 | Apps | `MKT-MANAGE-UX-01` on `/api/manage/state` + provider-cards |
| MKT-APP-RUNTIME-01 | Apps | `marketplace-framework-contract.test.js` — authoritative |
| MKT-APP-RUNTIME-01 | APPS | `test-apps.js` APP-FRAME-* — partial; no MKT label |
| MKT-CHECKOUT-PARITY-01 | Web | `ARCH-FRAME-06` shared payment module |
| MKT-CHECKOUT-PARITY-01 | Apps | `MKT-CHECKOUT-PARITY-01` E2E — authoritative |

Apps authoritative tests: `test/marketplace-framework-contract.test.js`, `test/server.test.js` (`MKT-*` prefix).

---

## B2B-WEBHOOK-UI-01 — Developer-tab webhook panel (Gate 12 companion)

Authority: `app.js` `renderGate12DeveloperPanel()` + `bindGate12Panels()`; backend `routes/tenant-api-gateway.js`
(`POST/GET /api/tenant/:id/webhooks`, `DELETE /api/tenant/:id/webhooks/:webhookId` — unchanged, pre-existing).

| ID | Repo | Asserts |
|----|------|---------|
| B2B-WEBHOOK-UI-01 | Web | `test/app.test.js`: Developer tab renders `#gate12-webhook-form` (URL + events fields) and `#gate12-webhooks-list`; "Remove" action calls `DELETE /api/tenant/:id/webhooks/:webhookId` |
| B2B-WEBHOOK-UI-01 | Web | `test/app.test.js`: full CRUD round-trip — register (POST) → list reflects it (GET) → delete deactivates it (soft-delete, `active=FALSE`) |
| B2B-WEBHOOK-UI-01 | Web | `test/app.test.js`: register/list/delete routes reject anonymous requests via `requireTenantAccess` |

Ref: `PRD.md` §11.3 (companion gaps).

---

## APPS shared runtime gates (APP-FRAME-05/06/07)

Authority: `/mnt/apps/APPSPlatformAutomation/shared/` on apps host.

| ID | Asserts |
|----|---------|
| APP-FRAME-05 | `shared/feedback.js` (`DatasquizFeedback`); FakeAI imports + `.dq-feedback` in `base.css` |
| APP-FRAME-06 | `shared/session.js` (`DatasquizSession` adaptive pick + timers) |
| APP-FRAME-07 | FakeAI `verbosityProfiles` (seedling/explorer/skeptic), `ageRange: [4,16]` |

Gate runner: `npm test` in APPS monorepo (= `node scripts/test-app-ideas.js && node scripts/test-apps.js`) on apps authority. Same command as GitHub **Validate Apps** workflow.

**Before every APPS push** (once per clone):

```bash
cd /mnt/apps/APPSPlatformAutomation
git config core.hooksPath .githooks
npm test
```

Datasquiz_Apps_AI `npm run verify:prepush` also executes this gate. Web
`npm run verify:4repo-docs` always runs both Apps `npm test` and APPS
`node scripts/test-app-ideas.js && node scripts/test-apps.js` on the Apps authority host;
local caches are inspection-only and cannot substitute for authority execution. The parent
accumulates nested failures and exits non-zero after both surfaces run. Manifest rule:
**`previewScenarios` length 2–5** (`APP-FRAME-05`) — exceeding it fails CI (see FakeAI
`6be3cb2` fix).

Per-app `npm test` in `fakeai-trainer` (11 pass).

---

## GitHub Sync Gate
Before every push, run the exact command chain below:
```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/github_datasquiz
npm run verify:prepush
git fetch origin
git status --short
git push origin main
```

If `verify:prepush` fails, do not push. Fix the failing contract first.

`verify:prepush` is intentionally broad: diagrams, UI guard, bootstrap parity,
gate tests, Apps mobile parity, then the full Web unit suite. A manual
`npm run verify:prepush` followed by `git push` will run the same gate again
because the Web pre-push hook independently enforces LOOP-02 before redeploy.
That is duplicate validation, not a test loop; use the latest TAP summary as
truth and avoid starting a second manual gate while the hook is already running.

`/api/health/ready` requires fresh control-plane bridge and web-node heartbeats. The
systemd bridge emits the former; the running web backend refreshes the latter every
minute. A stale web-node timestamp is a deployment/runtime failure, not a cosmetic badge.

### Deploy verification (DEPLOY-VERIFY-01)

`/api/internal/health/ready` exposes the deployed SHA to authenticated callers from
the `GIT_SHA` build arg, baked in by
`scripts/restart-web.sh` (`DOCKER_BUILDKIT=0 docker build -t datasquiz-web-ai --build-arg GIT_SHA=$(git rev-parse HEAD) -f Dockerfile .`).
After any redeploy, confirm the authenticated `gitSha` equals local `git rev-parse HEAD` —
`scripts/redeploy-stack.sh web` does this automatically and fails LOOP-03 on mismatch. This
guards against the 2026-06-15 incident where `POST /api/admin/control-plane/redeploy`
reported `{ok:true, "READY"}` while silently rebuilding from the container's own stale
`/app` (see `docs/LOOPS.md`).

| ID | Test | Pass criteria |
|----|------|---------------|
| DEPLOY-VERIFY-01 | Authenticated `GET /api/internal/health/ready` with `process.env.GIT_SHA` set | Detailed response `gitSha` equals the env value; unauthenticated public JSON remains exact `PublicReadinessV1` and exposes no release header |

### deployment_events redaction (DEPLOY-EVENTS-REDACT-01 — IMPLEMENTED 2026-06-15)

`applyPlatformJobUpdate()` (`lib/repository.js`) joins `payload.message`/`payload.notes`/
`payload.outputTail` into `deployment_events.message`. Bridge-reported `outputTail` can
contain shell command text with token-bearing env assignments (e.g.
`PLATFORM_API_TOKEN=dqp1_...`). `redactSecretEnvAssignments()` replaces the value of any
`KEY=value` assignment where `KEY` matches `/TOKEN|SECRET|PASSWORD|PASSWD|API_KEY|_KEY|AUTH_KEY|CREDENTIAL/i`
with `***REDACTED***`, applied to the joined message before the INSERT.

| ID | Test | Pass criteria |
|----|------|---------------|
| DEPLOY-EVENTS-REDACT-01 | `test/app.test.js` — "ARCH: DEPLOY-EVENTS-REDACT-01 redacts secret-ish env assignments..." + "SPEC: deployment_events.message never contains a verbatim PLATFORM_API_TOKEN value..." | `redactSecretEnvAssignments` defined and wired into the `deployment_events` INSERT; a callback `outputTail` containing `PLATFORM_API_TOKEN=<value>` never appears verbatim in `deployment_events.message` |

Ordinary test runs never repair a live database merely because `DATABASE_URL` is present. Run the idempotent legacy FK repair only as an explicit operator action:

```bash
RUN_LIVE_SCHEMA_REPAIR=true DATABASE_URL=... npm test
```

Targeted runs:
```bash
node --test --test-name-pattern "deployment lock|SerpAPI|canonical key routing|CONTINUE_CONFIG_JSON" test/app.test.js
```

### platform.conf encryption (G4-T3)

`platform.conf` (gitignored, repo root) is loaded by Docker Compose `env_file:` directly into
`process.env` — it is not read by `lib/repository.js` or any Node config loader. G4-T3 adds a
standalone operator CLI to encrypt secret-valued lines in `platform.conf` at rest:

- `scripts/lib/platform-conf-crypto.js` — shared helpers: `loadOrCreateKey(keyPath)` (creates
  `~/.datasquiz/platform-conf.key`, 32 random bytes base64, mode 0600, dir mode 0700, unless
  `PLATFORM_CONF_KEY_PATH` overrides the path), `encryptConfValue`/`decryptConfValue` (AES-256-GCM,
  format `tenc:v1:<iv-b64>:<tag-b64>:<ciphertext-b64>` — same format as `encryptForTenant`/
  `decryptForTenant` in `lib/repository.js`, but with the raw operator key, no tenant/KMS
  derivation), and `isSecretKey(key)` / `SECRET_ENV_KEY_PATTERN` (mirrors
  `SECRET_ENV_KEY_PATTERN` in `lib/repository.js`, search `DEPLOY-EVENTS-REDACT-01`).
- `node scripts/encrypt-platform-conf.js [path-to-platform.conf]` (default `platform.conf`) —
  encrypts secret-pattern `KEY=value` lines in place to `KEY=tenc:v1:...`, preserving quote
  style; non-secret lines and already-encrypted (`tenc:v1:`) values are left untouched.
  Idempotent — running twice does not double-encrypt.
- `node scripts/decrypt-platform-conf.js [input-platform.conf] [output-env-file]` (defaults
  `platform.conf` → `.env.runtime`) — decrypts `tenc:v1:...` values back to plaintext, writes
  all `KEY=value` lines to the output file with mode 0600, and ensures `.env.runtime` is in
  `.gitignore`.
- `scripts/restart-web.sh` — additive, optional step: if `platform.conf` exists and contains at
  least one `tenc:v1:` value, runs `decrypt-platform-conf.js` to refresh `.env.runtime` before
  `docker compose up`, and prints a note that `docker-compose.yml`'s `env_file:` list should
  include `.env.runtime` in that case. `docker-compose.yml` itself is **not** modified by this
  change — when `platform.conf` has no `tenc:v1:` values (the current/default state),
  `restart-web.sh` behavior is unchanged.

| ID | Test | Pass criteria |
|----|------|---------------|
| G4-T3 | `test/app.test.js` — "ARCH: platform.conf encryption CLIs and shared crypto helper exist" | `scripts/encrypt-platform-conf.js`, `scripts/decrypt-platform-conf.js`, `scripts/lib/platform-conf-crypto.js` exist and export `loadOrCreateKey`, `encryptConfValue`, `decryptConfValue`, `isSecretKey`, `SECRET_ENV_KEY_PATTERN` |
| G4-T3 | `test/app.test.js` — "SPEC: encrypt-platform-conf.js / decrypt-platform-conf.js round-trip preserves plaintext secrets" | Round-trip with a temp `platform.conf` (temp key path via `PLATFORM_CONF_KEY_PATH`/explicit `keyPath` arg): secret-pattern keys (`PLATFORM_API_TOKEN`, `CONTROL_PLANE_AUTH_KEY`) become `tenc:v1:...` in place, no plaintext secret values remain on disk, non-secret keys (`SERVER_ADMIN_EMAIL`, etc.) unchanged; decrypted `.env.runtime` (mode 0600) restores the original plaintext for every key; re-running encrypt is a no-op (0 newly-encrypted values) |
| G4-T3 | `test/app.test.js` — "ARCH: restart-web.sh only decrypts platform.conf when it contains tenc:v1: values" | `restart-web.sh` checks for `tenc:v1:` before invoking `decrypt-platform-conf.js`; the decrypt call is gated inside the `if` block, not unconditional |

### Live marketplace payments via Stripe (PAYMENTS-STRIPE-01)

`payMarketplaceCheckout(db, payload, { sendNotification, stripe } = {})` (`lib/marketplace-billing.js`)
backs `/checkout` (marketplace activation flow). Behavior is gated by `ENABLE_LIVE_PAYMENTS`:

- **`ENABLE_LIVE_PAYMENTS` unset/not `"true"` (default):** unchanged dummy-card adapter —
  `payload.cardNumber` must end in `9999` (e.g. `9999 9999 9999 9999`, expiry `09/29`, cvc `999`)
  or the request is rejected with `402 "Dummy card rejected"`. No Stripe involvement.
- **`ENABLE_LIVE_PAYMENTS === "true"`:** requires `payload.paymentIntentId` instead of a card number.
  - Missing `STRIPE_SECRET_KEY` (and no injected `stripe` client) → `503 "Stripe not configured"`.
  - Retrieves the PaymentIntent via `stripe.paymentIntents.retrieve(paymentIntentId)`
    (real `require("stripe")(STRIPE_SECRET_KEY)` client, or an injected `stripe` for tests).
  - `intent.status !== "succeeded"` → `400 "Payment not confirmed: <status>"`.
  - `intent.amount !== checkout.amountCents` or `intent.currency !== "usd"` → `400 "Payment amount mismatch"`.
  - On success, the existing activation logic runs unchanged (checkout marked `paid`,
    `marketplace_activations` row inserted, account-setup notification sent).

New route `POST /api/billing/marketplace/checkout/:checkoutId/create-intent` (`routes/public-and-internal.js`):
mirrors `/api/payment/create-intent` — `503 "Stripe not configured"` when `STRIPE_SECRET_KEY` unset;
otherwise loads the checkout via `getMarketplaceCheckout`, creates a Stripe PaymentIntent for
`checkout.amountCents` (currency `usd`, `payment_method_types: ["card"]`, metadata
`{ checkout_id, tenant_slug }`), and returns `{ ok: true, clientSecret }`.

| ID | Test | Pass criteria |
|----|------|---------------|
| PAYMENTS-STRIPE-01 | `test/app.test.js` — "ARCH-API-BILLING-01: marketplace pay rejects non-dummy card" (flag off, unchanged) | Dummy-card adapter behavior preserved when `ENABLE_LIVE_PAYMENTS` is unset |
| PAYMENTS-STRIPE-01 | `test/app.test.js` — "SPEC: payMarketplaceCheckout with ENABLE_LIVE_PAYMENTS=true succeeds via mocked Stripe PaymentIntent" | Mocked `stripe.paymentIntents.retrieve` returning `succeeded` + matching amount/currency → checkout `paid`, activation row created |
| PAYMENTS-STRIPE-01 | `test/app.test.js` — "...rejects unconfirmed PaymentIntent" / "...rejects amount mismatch" / "...returns 503 when Stripe not configured" | Each failure mode maps to the documented status + message |
| PAYMENTS-STRIPE-01 | `test/app.test.js` — "SPEC: POST /api/billing/marketplace/checkout/:checkoutId/create-intent ..." (503 + success cases) | New route returns 503 without `STRIPE_SECRET_KEY`; returns `{ ok: true, clientSecret }` when configured |

Apps-side `/checkout` UI wiring (Stripe Elements + calling `create-intent` when the flag is on) is
tracked separately in the Apps repo — out of scope for this repo's test gate.

### CI npm-test offload + pre-push SKIP_VERIFY_PREPUSH (EC2-DOWNSIZE-01b)

`.github/workflows/test.yml` runs the self-contained `npm test` (pg-mem, no DB/SSH/sibling-repo
deps — currently **1051/0/30**) on every push/PR to `main` (GitHub-hosted `ubuntu-latest`, Node 22 LTS,
`npm ci`). Node 20 was deprecated and GitHub Actions was silently forcing Node 24, causing 2 test
failures on every push. Fixed 2026-06-21 by pinning to `node-version: 22`.

**CI-safe test requirements (enforce these on every new test):**
1. No SSH calls — no `spawnSync("ssh", ...)`, no `readAppsFile()`, no `readAppsFileViaSsh()`
2. No live HTTP fetches to external hosts — no `fetch("https://apps.datasquiz.com/...")` without `REQUIRE_LIVE_TESTS` guard
3. No reads of gitignored files — `docs/generated/api-manifest.json`, `platform.conf`, `.env` don't exist in CI
4. No environment variables assumed — CI only sets `NODE_ENV=test` (forced by `run-tests.js`); all other env vars default to undefined
5. pg-mem only — no real Postgres; `checkAndRecordLoginAttempt` and `clearLoginAttempts` bypass when `NODE_ENV=test`
6. Gate files (`*-gate.test.js`) excluded from `npm test` — scope=unit filters them out; SSH-dependent checks live in gate scope only

**When CI fails with "fail N > 0":**
- Read the CI log — `not ok N - test name` lines identify exactly which tests failed
- Check against the above 6 requirements — most CI-only failures violate one of them
- Fix the test, not the CI workflow — the workflow is correct (runs only `npm test`)
- Never use bare `SKIP_VERIFY_PREPUSH=1` to skip gates — it is **ignored** by `pre-push-web.sh` (GATE-FAIL-CLOSED-01). Downsize path requires `ALLOW_SKIP_VERIFY_PREPUSH=1` and still runs `npm test`. Prefer full `npm run verify:prepush`.

**Automated gate:** `ARCH: CI workflow runs the self-contained npm test suite` (test/app.test.js) asserts the workflow runs `npm test` and not `verify:prepush`.

The remaining `verify:prepush` steps — `docs:diagrams`, `ui:guard`, `test:parity:bootstrap`,
`test:gates`, `test:parity:apps-mobile` — need SSH access to the Apps authority host
(`apps.datasquiz.net`, `~/.ssh/ec2-ai`) and cannot run on GitHub-hosted runners.
`scripts/git-hooks/pre-push-web.sh` is fail-closed (GATE-FAIL-CLOSED-01): bare
`SKIP_VERIFY_PREPUSH=1` is **ignored**. The only downsize escape is
`ALLOW_SKIP_VERIFY_PREPUSH=1` + `SKIP_VERIFY_PREPUSH=1`, which still runs `npm test` (CI parity)
plus the SSH-gated steps. Never `git push --no-verify`. After push, `npm run ci:wait-gha`
must succeed (or `CI_GHA_WAIVER=<id>`) before TODO **SHIPPED** (CI-MONITOR-01 / CI-FEEDBACK-01).

| ID | Test | Pass criteria |
|----|------|---------------|
| EC2-DOWNSIZE-01b | `ARCH: CI workflow runs the self-contained npm test suite; pre-push ALLOW_SKIP_VERIFY_PREPUSH still runs npm test (GATE-FAIL-CLOSED-01)` | `.github/workflows/test.yml` triggers on push, runs on `ubuntu-latest`, and runs `npm test` (not `verify:prepush`); bare `SKIP_VERIFY_PREPUSH` is ignored — use `ALLOW_SKIP_VERIFY_PREPUSH=1` only for documented downsize, never `--no-verify` |

## Post-Reset Operational Checklist
Run after wipe/rebuild/restart:
```bash
unset DOCKER_HOST   # clear any rootless socket override

# Verify containers
docker ps

# Rebuild web container — API-first (bridge handles git pull + docker compose --build --no-deps web)
# POST /api/admin/server/redeploy-web with {"confirmText":"REDEPLOY WEB"}  OR via /manage → Operator Admin → Infrastructure → Redeploy Web

# Health checks
curl -skS https://ai.datasquiz.com/health
curl -skS https://ai.datasquiz.net/health

# Regression gate
npm run verify:prepush

# Confirm approval queue is reachable
curl -skS -H "Authorization: Bearer $CONTROL_PLANE_AUTH_KEY" \
  https://ai.datasquiz.com/api/admin/approval-queue
```

> **Invariant:** Never run `docker compose up -d --build` directly. Use `/manage → Operator Admin → Infrastructure → Redeploy Web` or `POST /api/admin/server/redeploy-web` with `confirmText: "REDEPLOY WEB"`; the official authority helper is acceptable when SSH is only transport/recovery. The supported path rebuilds the web image, refreshes Caddy routes from DB, and reloads Caddy — the bare compose command does none of this.

> **Zero-root runtime invariant (AI2-PAY-UID-01):** the Web image must run as the non-root
> `appuser` (`PUID:PGID` `1001:1001` on the authority host), and `docker-compose.yml` must not
> override that runtime user to a mismatched UID. Otherwise pre-existing portal files under
> `/mnt/portal/tenants/*/metadata.json` become unwritable from the container and registration
> flows regress at payment / access-link time with `EACCES`. Structural gate:
> `ARCH: Web image runs as non-root appuser and compose does not override that PUID:PGID
> contract`.

> **LOOP-HELPER-03 build-context invariant (LOOP-HELPER-03-CTX-01):** host-side Web redeploys
> must exclude live-generated authority logs from the Docker build context via `.dockerignore`
> (`docs/generated/*.log`, `docs/generated/*.lock`, `docs/generated/stack-redeploy.json`).
> Otherwise the pre-push redeploy can wedge while `docker build` tars the same growing log files
> the gate is actively writing. Structural gate:
> `LOOP-HELPER-03: docker build context excludes live generated gate logs`.

## FC-05 LIVE-SMOKE (operator last stage)

After **FC-01** redeploy, run the API-first smoke script (no destructive ops; ai2 wipe never runs here):

```bash
# Prep / syntax — no live curls
bash -n scripts/test-live-smoke.sh
./scripts/test-live-smoke.sh

# Boot parity (dry — no wipe)
./scripts/test-bootstrap-parity.sh

# Live scenarios 1–5 strict gateway generation (health, CSS, tier, demo API, preview generation)
REQUIRE_LIVE_TESTS=true ENABLE_LIVE_GENERATION=true ./scripts/test-live-smoke.sh
```

| Scenario | Check | Gate |
|----------|-------|------|
| 1 | `GET ${CONTROL_PLANE_API_URL}/api/health/ready` | `REQUIRE_LIVE_TESTS=true` |
| 2 | Apps `health/ready` + `/framework/styles.css` `text/css` | same |
| 3 | `ai3` `modelTier` via `GET /api/public/infrastructure/nodes` + static tier badge in `app.js` | same |
| 4 | `GET /api/public/apps/bedtime-story/demo` (`source=static`, `outputBody` present) | same |
| 5 | `POST /api/stories` with `previewMode:true` (not 402); strict `source=datasquiz-gateway*`, not `local-mock` | `REQUIRE_LIVE_TESTS=true ENABLE_LIVE_GENERATION=true` |
| 6 | Full acceptance matrix (5 API checks) | `ENABLE_ACCEPTANCE_SCENARIOS=true` |
| 7 | ai2 wipe rehearsal | `ENABLE_AI2_WIPE_REHEARSAL=true` — dry-run only; live wipe is `AIPlatformAutomation/scripts/test/test-ai2-wipe-rebuild.sh --live-wipe` with operator approval |
| 8 | Manage panel API subset | Always when `REQUIRE_LIVE_TESTS=true` |
| 9 | Use-case compose + workflowArtifact | Always when `REQUIRE_LIVE_TESTS=true` |

Full acceptance (all scenarios):

```bash
REQUIRE_LIVE_TESTS=true ENABLE_ACCEPTANCE_SCENARIOS=true ENABLE_AI2_WIPE_REHEARSAL=true ./scripts/test-live-smoke.sh
```

Gate: `npm run test:fc05-acceptance`

Checklist boxes: `TODO.md` § Live smoke checklist. Evidence URLs are printed by the script summary.

Optional env: `CONTROL_PLANE_API_URL`, `APPS_BASE_URL`, `DEMO_APP_SLUG`, `MANAGE_NODE_ID`.

## SCENARIO-COVERAGE-01 Learn Journey Matrix

The Learn backlog now tracks end-to-end journey truth as named scenarios with one journey test each.
This matrix is the source for pass/fail status in this repo.

| Scenario | Journey test | Status |
|---|---|---|
| First session for a 5-year-old | `test/portal-household-gate.test.js` (`LEARN-JOIN-01`) | PASS |
| Bedtime-story completion | `test/learn-scenarios-journey-gate.test.js` (`bedtime-story scenario`) | PASS |
| First Instant Quiz completion | `test/learn-scenarios-journey-gate.test.js` (`instant-quiz scenario`) | PASS |
| Return-and-resume | `test/learn-scenarios-journey-gate.test.js` (`resume scenario`) | PASS |
| Parent views weekly report | `test/learn-scenarios-journey-gate.test.js` (`weekly report scenario`) | PASS |

---

## Systematic full-suite testing (DUAL-LAYER-TRUTH-01, 2026-07-18)

**Operator directive, verbatim intent:** every operator-facing action — node actions, tenant
registration, billing, metrics/monitoring, credentials — must be proven **twice** before it's
called done: once at the API/route level, once via a live browser pass against the actual
rendered page. Neither layer alone is sufficient. This section is the reference for how to run
each layer and when each one is required.

**Why both, not just one:** proven concretely this session by `FRAMEWORK-LAZY-SCRIPT-SERVE-01` —
the Billing panel's lazy-loaded JS module was silently broken in production (served the SPA's
`index.html` instead of real JS, "Refused to execute script" MIME error, panel permanently
degraded) for an unknown period, while `test/app.test.js`'s full suite passed 100% the entire
time. No server-side route test ever exercised the browser's dynamic `<script src=...>` load
path that was actually failing — the bug was structurally invisible to layer 1 alone.

### Layer 1 — API/route level (existing, mandatory, fast)

```bash
npm test                # full node:test suite (~800+ tests) — routes, lib functions, ARCH gates
npm run verify:prepush  # go/no-go gate before every push; also runs the AI/Apps authority-repo
                         # gates over SSH if keys are loaded (see reference_apps_ssh.md-class notes)
```

Covers: every documented API contract, DB query correctness, business logic, static-source
pins (`ARCH:`/`SPEC:` prefixed tests) asserting specific code patterns exist. Fast (minutes),
fully automatable, runs in CI. **Does not** exercise anything that only happens inside a real
browser: dynamic script loading, computed CSS, DOM event wiring, actual rendered layout.

### Layer 2 — live browser truth pass (Playwright, required for anything UI-facing)

Playwright is installed at `~/audit/node_modules` (gitignored, Web-host-local — not part of this
repo's own `node_modules`). Prior audit rounds live in `~/audit/r2/`, this round in `~/audit/r3/`;
extend the existing harnesses rather than writing a new one per pass:

- **`~/audit/r3/b2-manage-full-coverage.js`** — the reusable `/manage` harness. Cookie-based admin
  auth (`ctx.addCookies([{ name: 'dq_admin_session', value: ADMIN_TOKEN, domain, path: '/' }])` —
  bypasses the hCaptcha the real `/api/admin/login` form requires, since `isAdminRequest()`
  accepts the raw `CONTROL_PLANE_AUTH_KEY` via cookie/header directly regardless of how it
  arrived). Discovers real top-level nav labels from the live DOM rather than a hardcoded list
  (`CLAUDE.md`'s own panel list has gone stale before — `MANAGE-NAV-LABEL-DOC-DRIFT-01`). Clicks
  every discovered panel, captures a screenshot + `body.innerText` + DOM node count + console
  errors for each.
- **`~/audit/r3/d1-apps-world-cards.js`** — Apps shopfront pattern: navigate, open a card's
  preview sheet, then probe specific elements' `getComputedStyle()` values directly rather than
  just reading a screenshot — this is what actually proved `WORLD-CARD-STYLE-01` (a CSS cascade
  bug) rather than leaving it as an unconfirmed visual impression.

**Non-negotiable safety rule for any script that clicks things:** maintain and honor a denylist
(`DANGER_RE` in the existing harness) of button/link text that must never be clicked —
`wipe|delete|remove|restart|reboot|purge|decommission|rotate|reset|force|revoke|suspend|extend.?ttl|full reset|disable|drain|unset default|discard`
at minimum. These scripts run against real production infrastructure with a real admin token;
a script that clicks everything it finds is a script that can trigger a real tenant wipe. Log
every dangerous label the denylist skipped (`DANGEROUS_LABELS_NEVER_CLICKED` in the harness) so
a reviewer can see nothing destructive was silently missed.

**When Layer 2 is required, not optional:**
- Any change to `app.js`, `index.html`, or anything under `public/framework/` — especially
  lazy-loaded modules, which `FRAMEWORK-SCRIPT-SERVE-01`'s static-scan gate cannot see (only
  `FRAMEWORK-LAZY-SCRIPT-SERVE-01`'s `app.js`-scanning variant catches those, and only for the
  route-serving layer — actual rendering still needs a real browser pass).
- Any change to a `/manage` panel, a tenant dashboard panel, or shopfront/preview UI.
- Any fix claiming to resolve a "the UI shows X" bug — close it on a live screenshot or live
  computed-style read, never on the code change alone (`BLANK-WEB-01` lesson, restated).

### Smoke-test rehearsals (infrastructure-lifecycle truth, not just UI)

For anything touching the deploy/wipe lifecycle itself (not just UI rendering of it), the
equivalent Layer 2 is a real throwaway-tenant rehearsal through the actual admin API — proven
this session for `SHARED-TENANT-KEY-INHERIT-01`/`SHARED-TENANT-DEFAULT-MODEL-DRIFT-01` (both
looked fixed by code review and unit tests alone; only a real end-to-end deploy against ai3
caught that the fixes weren't actually reaching production behavior until proven live):

1. Register a throwaway tenant via `POST /api/admin/tenants/create` (admin-gated, bypasses the
   public captcha via a hardcoded `captchaAnswer` since it's already admin-authenticated).
2. Force-verify + recover-ready via the corresponding admin actions.
3. Save a config-template with `requestDeploy: true`, approve the resulting job with a real
   `ebsDevice`/`targetNodeId`.
4. Poll the job's `/output` endpoint until terminal status; read the **full JSON test report**
   embedded in the output tail, not just the pass/fail headline — individual check evidence
   (`{"suite":"T59","status":"PASS","evidence":"..."}`) is what actually proves the fix, not a
   summary count.
5. Clean up: **`wipe_clean` is not currently trustworthy for shared tenants**
   (`SHARED-WIPE-PATH-01`) — after any wipe attempt, verify directly via SSH
   (`docker ps -a --filter name=ai-<id>`, check the tenant's real data directory, check for a
   leftover Caddy route fragment) rather than trusting the job's own success report. Purge the
   tenant DB record via `POST /api/admin/tenants/:id/purge` separately once infra is confirmed
   clean.
6. "A smoke test doesn't need to be heavy" (operator directive) — use the smallest viable plan
   (`starter`), and always fully purge test artifacts afterward; a rehearsal that leaves
   multi-GB throwaway data behind has failed its own purpose.

## Ground-Truth Deployment Validation
Automated tests are mandatory, but scenarios 3-7 also require a live proof that routing and node health behave in reality.

For the current acceptance contract, keep this operator smoke gate:

1. `npm run verify:prepush`
2. `curl -fsS https://ai.datasquiz.com/api/health/ready`
3. Confirm `/manage → Infrastructure → AI Tenants` shows:
   - `ai2` as explicit default
   - `ai3` as active secondary
   - powered-off nodes marked unavailable or absent from shared-host selection
4. Request a shared tenant against a selected host and confirm the DB/runtime truth matches:
   - selected node was the one advertised in the shopfront
   - resulting tenant `shared_hardware_node_id` points to that exact host
5. For apps linkage, confirm a real inference path, not just configuration:
   - apps linked server Ping succeeds
   - Agent Status returns `ready`
   - apps-side story generation returns from the linked path, not fallback mock
6. For routing truth, capture one observable proof whenever possible:
   - model/provider response body,
   - node-specific endpoint or gateway hit,
   - round-robin/host selection outcome if multiple serving nodes are active.

Latest live verification on 2026-06-03:
- ai2 deployment Script 4 passed: `64 pass / 0 fail / 4 skip`; Discord heartbeat skip is expected until OpenClaw ships the Discord worker runtime.
- Apps marketplace has ai2 and ai3 configured as ProxyLLM linked AI nodes; runtime routing excludes the marketplace self app-node from generation.
- Focused fallback regression passed: `3 pass / 0 fail / 538 skip` with `node --test --test-name-pattern="public nodes API includes|default-node fallback|GET /api/public/infrastructure/nodes" test/app.test.js`.

Shared hosting eligibility must remain stricter than general heartbeat health:
- `/api/shopfront/shared-nodes`, `/api/shopfront/registration-capabilities`, and `/api/public/infrastructure/nodes` expose fresh active `ai-node` records only.
- A healthy `web-node`, `control-plane`, or `app-node` heartbeat never unlocks shared registration or appears in the apps AI-pool discovery response.
- The shared deployment resolver enforces the same `ai-node` rule server-side so a forged shopfront request cannot route onto non-serving infrastructure.

If any live smoke step disagrees with automated results, treat the live result as a deploy blocker and add/adjust a regression test.

## Product acceptance walkthrough (no wipe required)

Use this checklist to validate **shipped product UX** before scheduling infrastructure wipes. Gates must already be green (`npm run verify:prepush`, Apps `npm test`, APPS `test-apps.js`).

| Surface | What to verify |
|---------|----------------|
| **Web shop** | Platform ribbon chips load; Use Case Composer returns dual-tier result; mobile scroll rails swipe |
| **Web `/manage`** | Ribbon above tabs on every panel; Customers tab; Mission Control operator shell (no fake tenant URL) |
| **Apps shop** | Catalog carousels scroll on phone; Play Store preview sheet; platform ribbon from `dashboard-metrics` |
| **Apps `/manage`** | Tabs scroll; IDEAS chips load; **Drain IDEAS queue** enqueues jobs; generation queue panel updates |
| **Tenant app** | Open `/apps/use-case-generator/` or any `/apps/{slug}/` — `← Apps catalog` nav; `/shared/base.css` tokens; preview embed hides nav |
| **Compose → Apps** | Web compose export → Apps AI Composer form prefill via `templateBundle` (manual paste or UC tab) |

Latest strict live smoke (2026-06-12): `REQUIRE_LIVE_TESTS=true ENABLE_LIVE_GENERATION=true ./scripts/test-live-smoke.sh` returned **PASS=12 / FAIL=0 / SKIP=0 / DEFER=2**. Scenario 5 returned `datasquiz-gateway-text` through Apps → Web gateway → ai3 bridge proxy. Only **S7** remains deferred to the ai2 wipe/rebuild path.

---

`POST /api/admin/nodes/sync-scripts` is the endpoint used by the
`AIPlatformAutomation` GitHub workflow. It must dispatch only to active
`server_type='ai-node'` records. Web/control-plane bridge rows and apps linked
servers are not AI automation targets.

After changing sync behavior or rotating `CONTROL_PLANE_AUTH_KEY`, call the
endpoint with the live control-plane credential and confirm every returned
`nodeId` is an active AI node. A `200` with an empty result set is valid during
a clean-slate bootstrap window.

## Plane Four-Repo Release Evidence

Plane release sync is manifest-driven because the canonical repositories span
the control-plane, apps, and AI servers. Start from
`ops/release-manifest.example.json`, record the validated commit SHA, test
summary, and blockers for all four repos, then run:

```bash
RELEASE_MANIFEST_JSON=/absolute/path/release-manifest.json \
  node scripts/plane-sync.js sync-release
```

`sync-release` upserts `Four-Repo Release Manifest — Current` and prints the
returned Plane project and issue IDs. Missing credentials are reported by the
`/manage` Plane sync action as `missing_plane_config`; a missing manifest is
reported as `missing_release_manifest`. Neither condition fabricates evidence.

### B2B team backend gate (B2B-TEAM-01)

`organization_members` (role: owner/admin/developer/billing_viewer, status, UNIQUE
org+user) and `organization_invites` tables are created in `initSchema`, with a
one-time backfill inserting an `('owner','active')` row for every pre-existing
`organizations` row. `ensureOrganizationOwnerMembership(db, organizationId, ownerUserId)`
(`lib/repository.js`) is called from every `INSERT INTO organizations` path
(registration, bridge registration, managed-tenant manifest re-seed, bootstrap
admin tenant) so newly created orgs also get their owner membership row —
idempotent via `ON CONFLICT (organization_id, user_id) DO NOTHING`.

`getSession()` (`lib/repository.js`) LEFT JOINs `organization_members` on
`(t.organization_id, s.user_id)` and returns `organization_role` /
`organization_member_status` on the session row. `GET /api/tenant/:id/summary`
(`routes/tenant-portal.js`) surfaces this as `summary.organizationRole` (admin
sessions resolve to `"owner"`).

`deleteTenantCascade` (`lib/repository.js`) deletes `organization_members` and
`organization_invites` rows for the owning org *before* `DELETE FROM
organizations` — both tables have a FK on `organizations.id`, so without this the
org delete silently fails (caught) and Full Reset leaves an orphaned
`organizations` row.

Regression tests: `test/app.test.js` — "B2B-TEAM-01: organizations get a
backfilled owner membership row", "B2B-TEAM-01: login resolves
organization_members.role into the session and dashboard summary", and "SPEC:
Full Reset purges org and user records after tenant delete" (pre-existing test —
now also covers the new tables via the cascade fix above).

### B2B team API key attribution gate (B2B-TEAM-03)

`GET /api/tenant/:tenantId/api-keys` and `GET /api/tenant/:tenantId/summary`
(`summary.apiKeys`) both LEFT JOIN `tenant_api_keys.created_by` to `users.email`
and expose it as `created_by_email`. The Developer tab (`app.js`) renders "Created
by &lt;email&gt;" under each key when present.

Regression test: `test/app.test.js` — "B2B-TEAM-03: API keys list and summary
surface created_by attribution".

### Developer API key rotation gate (AI-DEV-01)

`GET /api/tenant/:tenantId/keys` (alias of `/api-keys`) returns `created_by_email`,
`last_used_at`, and `scopes` (from `scopes_json`). `POST /api/tenant/:tenantId/keys/:keyId/rotate`
returns a new `apiKey` once; the previous hash remains valid until `gracePeriodEndsAt`
(one hour, stored as `previous_key_hash` + `previous_key_valid_until`).
`authenticateTenantApiKey` updates `last_used_at` on every successful auth.

Regression tests: `test/ai-dev-01-api-key-rotation.test.js` (list/attribution,
grace-window rotation, post-grace rejection); `test/routes-tenant-portal.test.js`
— rotate requires `key:manage`.

### B2B team role × action matrix (AI-TEAM-01)

`routes/tenant-portal.js` `requireTeamAccess()` gates team routes per
`PRD.md` §11.3. Five roles (owner, admin, developer,
billing_viewer, api_key) × five actions (list members, create invite, list
invites, remove member, transfer ownership) must allow or deny consistently.

Gate file: `test/ai-team-01-matrix.test.js` — 25 behavioral cells plus route
coverage assertion. Offboard cascade (session invalidation + key revocation) is
ARCH-gated in `test/app.test.js`.

### B2B team role tab gate (B2B-TEAM-02)

`app.js` `TAB_ROLES` + `canSeeTab()` hide dashboard tabs/panels per
`summary.organizationRole` (`PRD.md` §11.3). Developer role
cannot see Billing or Credentials; billing_viewer lands on Billing tab.

Gate file: `test/b2b-team-gate.test.js` — `B2B-TEAM-02-GATE`,
`PREPUSH-CI-PARITY-01`, `B2B-TEAM-03-GATE`.

### UX-BUGS-04: renderServices null-configuredServiceKeys fallback (2026-06-26)

**Problem:** When `configuredServiceKeys` is null (tenant deployed before service-selection tracking), `renderServices()` in `app.js` showed the full package catalog (~25 services) instead of only deployed ones.

**Fix:** Replace bare `: pkgServices` fallback with `pkgServices.filter(s => serviceMap.has(serviceKeyFromLabel(s)))` — only services with a runtime record are shown.

**Gate:** `test/app.test.js` — `"UX-BUGS-04: renderServices fallback does not show undeployed services when configuredServiceKeys is null"` — ARCH test greps for `pkgServices.filter(s => serviceMap.has(serviceKeyFromLabel(s)))` and asserts bare `: pkgServices;` is gone from the fallback branch.

### MANAGE-INFRA-FOLDED-ACTIONS-01: Folded pool table per-row actions (2026-06-26)

**Audit finding:** Stale AI nodes were most visible in the Folded AI Node Pool table (e.g. 821m heartbeat badge) but the table had no per-row Remove or Ping actions. Remove existed only on the collapsed card view, making stale nodes appear "not removable."

**Implementation:** `app.js` `renderManagePage()` — folded pool table rows already include:
- `data-node-health-check` → Ping / Reconnect button (wired to `data-node-health-check` JS handler)
- `data-set-default-super` → Set Default button (hidden when `node.isDefault`)
- `removePsaNode(nodeKey, label, deployKey)` → Remove button (hidden when `node.isDefault`)

**Gates:** `test/app.test.js` — `MANAGE-INFRA-FOLDED-ACTIONS-01: folded AI node pool table includes per-row Ping and Remove`; `test/ux-deep-gate.test.js` — `MANAGE-INFRA-FOLDED-ACTIONS-01: folded pool table includes per-row actions`
- Anchors on `folded-pool-list` class (6000-char slice covers all row markup)
- Asserts `data-node-health-check` present for Ping
- Asserts `removePsaNode(` present for Remove

### MANAGE-WEB-OVERVIEW-SPLIT-01: Mission Control overview ≤4 sections (2026-06-26)

**Audit finding:** Web manage overview had ~9 sections (vs Apps model of 3 jump cards + shell), duplicating content from Infrastructure (node health, platform stack status) and Billing panels.

**Implementation:** `app.js` `renderManagePage()` overview panel (`id="manage-overview"`) contains only:
1. `#web-manage-workspace-shell` mount point (operator shell)
2. Intro copy paragraph
3. `.overview-access-cards` block with exactly 4 jump cards (Monitoring, Billing, Customers, Infrastructure)

No `data-platform-stack-status`, `data-node-exhaustion-cta`, `metric-grid`, or `data-admin-billing-overview` in the overview panel — those belong in their dedicated tabs.

**Gate:** `test/app.test.js` — `MANAGE-WEB-OVERVIEW-SPLIT-01: Mission Control overview is shell + jump cards only`
- Anchors on `id="manage-overview"` to scope exactly to the overview `<details>` element
- Asserts `<section>` count ≤ 6
- Asserts no `data-platform-stack-status` or `data-node-exhaustion-cta` in the overview slice

## Handoff Rule
If tests fail, handoff must include:
- exact failing test names
- impacted lifecycle stage
- expected vs observed contract
- blocking severity (`deploy-blocking` or `non-blocking`)


### BRIDGE-STACK-ACTION-01: admin stack-action dispatches a bridge job type that actually exists (2026-07-04)

**Problem:** Real operator-reported bug, confirmed live: `POST /api/admin/tenants/:id/stack-action`
(the deprecated route the "Health check" Fleet button still calls) hardcoded
`job_type = 'stack_action'` in its `deployment_jobs` INSERT regardless of the requested action.
The bridge's `buildCommand()` switch (AIPlatformAutomation `bridge/server.js`) has never had a
`case "stack_action"` -- every dispatch fell to `default: throw new Error("Unsupported job
type: ${payload.jobType}")`, exactly matching the operator's screenshot
("Bridge dispatch failed: Unsupported job type: stack_action"). The route's own successor
(`/api/admin/actions/execute`) internally calls the same broken handler for these actions, so
it did not actually fix anything either.

**Fix:** `routes/admin-tenants.js` now dispatches via `job_type = 'tenant_action'` +
`buildPlatformCommandHint("tenant_action", tenantId, { actionKey: action })` -- the bridge
already has a working `tenant_action` case (`tenantActionCommand()`) that recognizes
`health-check`/`show-credentials`/`test-pipeline`/`ingest`/`wipe-ingestion` by `actionKey`.
Actions it doesn't recognize (`openclaw-pairs`, `update-channels`, `refresh-caddy-routes`,
`reload-web-config`, `apply-pending-changes`) now fail with a specific "Unsupported tenant
action: X" instead of the misleading generic message -- a strict improvement even where full
bridge support doesn't exist yet, and no live UI button calls them today (only health-check
and run-tests are wired; run-tests already had its own working dispatch path, untouched).

**Gate:** `test/routes-admin-tenants.test.js` --
`BRIDGE-STACK-ACTION-01: health-check dispatches via the real tenant_action job type, not the
unimplemented stack_action` -- asserts the INSERT uses the `'tenant_action'` literal and the
command hint is `platform://tenant_action/{tenantId}?actionKey=health-check`, and that the
route responds 200 rather than the old unsupported-job-type failure. Full suite: 1297/1297
pass, 30 pre-existing skips, 0 fail.

### WS-ACTION-NAV-01: hero/manage workspace actions are real, not decorative (2026-07-04)

Operator directive, verbatim: "NOTHING IS open or for research or for validation: it's a
scope of work and needs to be built, period." This was previously logged (during the third
audit round) as "backlog research, needs a product decision" -- that was the wrong call. The
operator had already flagged it once in the June 27 PDF ("Cycling through the dashboard
actions on the hero page doesn't do anything... I asked multiple times through deep audits
to catch any unwired action"); deferring it a second time was not acceptable. Built now.

**Problem:** `DatasquizWorkspaceShell` (shared across Web shopfront/manage and Apps
shopfront/manage) renders a "Billing" pill and action cards with the exact same classes and
hover affordances as real clickable controls, but neither had any click handler wired --
`bind()` only ever attached listeners to `[data-ws-tab]` and `[data-ws-filter]`.

**Fix:** `public/framework/workspace-shell.js` -- `renderActionCards()` now renders a real
`<button data-ws-action-nav="...">` when a card config carries a `target`, and stays an
inert `<article>` when it doesn't (no card is faked into looking clickable without a real
destination). The Billing pill is now a real button too. New `navigateWorkspaceAction(target)`
supports three forms: `manage-tab:X` (clicks the real page-level `[data-manage-tab-target="X"]`
button), `click:#selector` (clicks a real element, e.g. opening the cart), or a bare CSS
selector (scrolls to and flashes the real element, e.g. the AI Composer panel). All three
no-op safely when the target doesn't exist (the pre-purchase shopfront preview has no
`/manage` chrome behind it — that's honest, not a bug). `bind()` wires every
`[data-ws-action-nav]` element found in the mount.

Apps' own configs (`app.js`) now wire real targets: shopfront Browse → `#categoryRails`,
Purchase → `click:#openCart`; manage Configure → `manage-tab:infrastructure`, Compose →
`#aiComposerPanel`, Operate → `manage-tab:apps`. Shopfront's "Launch" card has no honest
target pre-purchase and correctly stays inert.

**Also fixed along the way:** rebuilding `consumer.css`/`operator.css` (which are hardcoded
line-range slices of `styles.css`, not a real CSS-aware split — `scripts/
build-framework-css-bundles.js`) surfaced a pre-existing bug: `.manage-urgent-action` and
its `.urgent-danger`/`.urgent-warn`/`.urgent-info` variants existed in the *generated*
`operator.css` but had never actually been added to `styles.css`, the generator's real
source of truth -- added directly to the generated file at some point, bypassing the
pipeline, so any future regeneration would have silently dropped them. Restored into
`styles.css` itself. The hardcoded `CONSUMER_RANGES` line numbers were also bumped to
account for this file's net line-count growth (a structurally fragile mechanism worth
replacing with a real CSS-aware splitter, not done here — out of scope for this fix).

| ID | Test | Pass criteria |
|----|------|---------------|
| WS-ACTION-NAV-01 | `test/ux-iter-02-gate.test.js` (7 new cases) | `navigateWorkspaceAction` clicks the real manage-tab button / a `click:` target / scrolls+flashes a plain selector, and no-ops safely (returns `false`) when nothing matches; the Billing pill renders as a real button with `data-ws-action-nav`; a card with a `target` renders as a clickable button, one without stays a plain article; `bind()` wires every `[data-ws-action-nav]` element |
| F2 (regression) | `test/app.test.js` | `operator.css` (regenerated) still styles `.manage-urgent-action.urgent-danger`/`.urgent-warn` after the CSS source-of-truth restoration |

Full suite: 1297/1297 pass, 30 pre-existing skips, 0 fail.

## OLLAMA-LIVE-SEARCH-01: real live model search, not a hardcoded snapshot (2026-07-19)

Operator, live-testing ai2's config wizard: *"the ollama model selector doesnt provide gemma 4! it
should pull the latest models"* — had to hand-type a custom `gemma4:12b` tag. Root cause: the
wizard's model picker (`OLLAMA_MODEL_LIBRARY` in `app.js`) is a hardcoded static array, last
updated through the Gemma 3 / Llama 3.2 generation — structurally incapable of surfacing anything
released after the array was written. Operator's explicit follow-up instruction: *"I'd rather
prefer to wait for the model puller to actually be fixed... I want a real life test, no band-aid...
a search would be even better."*

**No public JSON API exists for Ollama's model registry** (`registry.ollama.ai` is the OCI-compatible
pull registry, not a search API) — confirmed live via `curl https://ollama.com/search?q=gemma`
(server-rendered HTML, htmx-driven, no `/api/*` search endpoint). Built a real fix: `lib/ollama-
catalog.js` (`parseOllamaSearchHtml`, `searchOllamaLibrary`) fetches and parses the live search
page's server-rendered result cards (name, description, capability chips, size-variant tags, pulls,
tag count) — the markup is a stable, simple, repeating `<li>` structure, confirmed against the real
page (20/20 cards parsed correctly, including `gemma4`'s 5 size variants and 5 capability chips).

New endpoint `GET /api/tenant/:tenantId/ollama-search?q=<query>` (`routes/tenant-portal.js`,
`requireTenantAccess`-gated like its `model-inventory`/`configure-models` siblings — any tenant
with wizard access, not admin-only) proxies the query, returns structured JSON, fails closed (502
+ empty `results: []`, never a 500) if ollama.com is unreachable. Wired into the config wizard's
model picker (`app.js`, `renderOllamaModelPicker`) as a live search box below the existing static
grid and custom-tag field — the static `OLLAMA_MODEL_LIBRARY` grid stays as the fast local default
(no network round-trip for the common case), live search is the escape hatch for anything newer.
Each live result renders one clickable "+ name:size" button per real size variant (e.g.
`+ gemma4:e2b`, `+ gemma4:12b`), reusing the existing `toggleOllamaModel` selection mechanism —
no new selection code path.

| ID | Test | Pass criteria |
|----|------|---------------|
| OLLAMA-LIVE-SEARCH-01 | `test/lib-ollama-catalog.test.js` (5 cases) | `parseOllamaSearchHtml` extracts name/description/capabilities/sizes/pulls/tagCount from real ollama.com markup; a card with no capability chips returns `[]` not a crash; garbage/empty HTML returns `[]` not a throw; `searchOllamaLibrary` hits the correct `ollama.com/search?q=` URL and surfaces a clear error on non-ok responses |
| OLLAMA-LIVE-SEARCH-01 (route) | `test/routes-tenant-portal.test.js` (3 new cases + added to the 403 table) | `GET /api/tenant/:id/ollama-search` 403s without tenant access (table-driven); an empty query returns `{results:[]}` without touching the network; a real query returns live-parsed results; a network failure returns 502 with `results:[]`, never 500 |
