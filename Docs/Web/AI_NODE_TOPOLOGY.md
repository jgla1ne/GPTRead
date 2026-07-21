# AI Node Topology — EC2 roles, `ai-node.datasquiz.com`, defaults

**Status:** Decision-ready proposal + honest live inventory (2026-07-10). Model-mix decision for
ai2 (vision co-resident, OpenMontage floating) updated 2026-07-15 — ai2 deploy in progress.
2026-07-18: `SHARED-TENANT-KEY-INHERIT-01`/`SHARED-TENANT-DEFAULT-MODEL-DRIFT-01` (shared-tenant
credential/model inheritance) live-proven end to end on ai3 via a full admin-API-driven rehearsal
deploy; `OPENMONTAGE-AGENT-DRIVER-01`'s deeper "not built yet" status confirmed live (§3.1);
`ai.datasquiz.net` (the flagship node this doc already scoped as `ai` in §4) confirmed currently
unreachable — expected, not yet provisioned, ai2 is next in the power-on sequence.
**Canonical for:** all five repos. READMEs point here; do not fork duplicate topology docs.

Product map context: `PRD.md` §A2. Routing code: `lib/routing-policy.js`, `lib/ai-gateway-core.js`, `routes/apps-gateway.js`.

---

## 1. Decision: is `ai-node.datasquiz.com` suitable?

**YES.**

One stable public hostname for every stack (Apps, Learn, shared tenants, operator tools) that needs AI capacity, while the set of powered EC2 nodes behind it changes (ai3 always-on candidate; ai2/ai start/stop for cost).

It is **not** a replacement for per-node dashboards (`ai3.datasquiz.net`, `ai2.datasquiz.net`, future `ai.datasquiz.net`). Those remain node-local Caddy/TLS fronts for OpenWebUI, code-server, bridge health, etc.

---

## 2. DNS recommendation

| Record | Type | Target | Why |
|--------|------|--------|-----|
| `ai-node.datasquiz.com` | **CNAME** | `ai.datasquiz.com` (→ `web.datasquiz.net` / `52.65.86.236`) | Web is always-on and already owns the Apps AI gateway |

**Do not** point `ai-node.datasquiz.com` at ai2/ai3/ai directly — those hosts stop for cost and would black-hole the entry point.

**Do not** point it at `apps.datasquiz.com` — Apps is a **consumer** of the gateway, not the pool router.

### Intended public routes on the CNAME (after Caddy site block)

| Path | Backend | Notes |
|------|---------|-------|
| `/api/apps/v1/*` | Web Apps Gateway | Primary: chat, images, models, gateway-info, capability |
| (optional later) `/v1/*` | Same gateway or thin alias | Only if clients need OpenAI-shaped root paths; prefer `/api/apps/v1` today |

TLS: add a Caddy site for `ai-node.datasquiz.com` on the **web** host (same compose/Caddy as `ai.datasquiz.com`). No live routing change until that site block exists — creating DNS alone is safe if unused.

---

## 3. Routing engine placement

**Place the front door on Web (recommended and already implemented).**

```
Clients (Apps / Learn / shared tenants / tools)
    → https://ai-node.datasquiz.com  (CNAME → web)
    → Web /api/apps/v1/*   (routes/apps-gateway.js)
    → lib/ai-gateway-core.js  (node select + failover)
    → lib/routing-policy.js   (default_first | round_robin | cost | …)
    → per-node LiteLLM (ProxyLLM) on ai3 / ai2 / ai
         public litellmProxyUrl when set, else bridge-authenticated litellm-proxy
```

**Existing path (cite):**

- Gateway routes: `routes/apps-gateway.js`
- Selection + failover: `lib/ai-gateway-core.js` (`resolveAppsLitellmTarget`)
- Strategies: `lib/routing-policy.js` — default strategy **`default_first`** (alias `balanced`): `isAppsDefault` / `isDefault` node first, then ordered fallback; `round_robin` when configured; heartbeat >5min excludes node
- Apps client contract: `Datasquiz_Apps_AI` `CLAUDE.md` — gateway → legacy ProxyLLM key → standalone → 503 (never `localStory()` in linked-node mode)
- Linked-server pairing: Apps `/manage` + `POST .../set-proxyllm-key` (legacy); primary is `nodeApiToken` → Web gateway

**Apps / Learn do not host the pool router.** They call Web. Direct ProxyLLM remains migration fallback only.

### 3.1 Floating capabilities (vision, OpenMontage video) — routing gap, tracked debt

**Product intent (operator, 2026-07-15):** OpenMontage (video generation, powers Learn/FakeAI)
and the vision model (Apps shopfront card/challenge/artefact classification) are **not** pinned
to one node. Whichever node currently runs them, callers hit the single entry point
(`https://ai-node.datasquiz.com` → `/api/apps/v1/*`) and get served — they never pick a node.

**What already exists (verified in code, 2026-07-14):**
- `GET /api/apps/v1/capability` (`routes/apps-gateway.js` CAP-01) returns a per-capability DTO
  (`text`, `image`, `voice`, `video`) with no topology leak — the right shape for this.
- `X-Preferred-Model` / `X-Model-Tier` headers (`lib/ai-gateway-core.js`
  `resolveAppsLitellmTarget`) make the round-robin selector *prefer* nodes whose live KPI model
  list contains a tag, with automatic failover to the next active node otherwise.

**The gap (tracked as `CAP-VISION-ROUTE-01`, see `TODO.md`):**
1. The capability DTO has no `vision` (image-understanding) key — only `image` (generation,
   currently curated-bank) exists. Apps shopfront vision calls have no honest
   available/unavailable signal to check before calling.
2. `X-Preferred-Model` **prefers**, it does not **require**. If the only node carrying the vision
   or video model is down, failover lands on a node that doesn't have that model loaded — the
   request does not fail closed with a clean "capability unavailable," it silently hits a node
   that will either error unpredictably or return a wrong/degraded result.
3. Net effect: "single entry point, don't care which server" is only true today for `text`. For
   `vision`/`video` it is aspirational until (1) and (2) close.

**Do not treat OpenMontage/vision as fully location-transparent until `CAP-VISION-ROUTE-01`
ships with a gated test proving fail-closed behavior when the hosting node is down.**

**Deeper, more fundamental gap confirmed live 2026-07-18 (`OPENMONTAGE-AGENT-DRIVER-01` in
`TODO.md`) — read this before treating `CAP-VISION-ROUTE-01` as the blocker:** the above assumes
OpenMontage's video-generation worker itself is a real, callable capability that just needs
correct routing. It is not, yet. `run-job.sh`/`run-pipeline.sh`'s premium branch execs a
`OPENMONTAGE_CLI` batch binary that does not exist on any node. This is why Script 4's
`T-OPENMONTAGE` check (`OpenMontage bridge /v1/media/video/health`) has failed on every live
deploy this session has observed, including a fresh, otherwise-clean shared-tenant rehearsal on
2026-07-18 — not a routing/availability problem, a genuine "not built yet" gap.
`OPENMONTAGE-BANNER-CLARITY-01` (Web, shipped 2026-07-18) already made the operator-facing
"Action Required" banner honest about this (translates the real probe reason instead of a
misleading "no node" phrase) — but the underlying capability itself is still not implemented on
any node, GPU-powered or not. Fixing `CAP-VISION-ROUTE-01`'s routing logic will not make
OpenMontage work; `OPENMONTAGE-AGENT-DRIVER-01`'s actual worker implementation has to land first.

**Correction, 2026-07-19 — the "`python -m backlot serve` + skills" framing above (and in
`TODO.md`'s original `OPENMONTAGE-AGENT-DRIVER-01`/`OPENMONTAGE-REDEPLOY-01` rows) was imprecise
in a way that matters for scoping this fix, confirmed by reading OpenMontage's own source
(`backlot/README.md`, `PROJECT_CONTEXT.md`, `tools/tool_registry.py`) directly on ai3:**
`python -m backlot serve` starts **only a read-only observability dashboard** — its own README
states plainly *"No agent involvement. A `watchfiles` watcher on `projects/` publishes change
notifications over SSE; the browser refetches board state."* It renders whatever a production
already wrote to `projects/<id>/` on disk. It has **zero role** in actually running a production
— there is no `backlot` API call, flag, or mode that drives stages forward.

The real mechanism, per OpenMontage's own `PROJECT_CONTEXT.md`: *"No Python orchestrator, no
Python reviewer, no Python handlers. The agent drives the pipeline."* Every production
genuinely requires a live LLM tool-use loop that reads a pipeline manifest
(`pipeline_defs/<type>.yaml`) and, stage by stage, reads that stage's "director" skill
(`skills/pipelines/<type>/<stage>-director.md`) as instructions, decides which Python tool to
call (`tools/*.py`, all `BaseTool` subclasses discoverable via `tools/tool_registry.py`,
directly callable via `.execute()` — no CLI wrapper needed per tool), executes it, and writes
checkpoints, until the stage's `success_criteria` are met — for all of
`idea → script → scene_plan → assets → edit → compose → publish`.

**What this means for scope:** `OPENMONTAGE-AGENT-DRIVER-01` is not "wire up an existing
CLI/API that already drives productions" — it requires **building a new, purpose-built LLM
tool-use orchestrator** (using the Anthropic API, or local Ollama per `config.yaml`'s
multi-provider `llm.provider` support for zero marginal cost) that plays the role OpenMontage
expects a human-facing coding agent to play, non-interactively, with a bounded runtime suitable
for a worker job. The real integration point remains
`AIPlatformAutomation/scripts/run-pipeline.sh` (receives `<request.json> <output.mp4>` +
`OPENMONTAGE_BRIEF`, must produce a real MP4 or exit 1 honestly — this contract is unaffected by
the correction above). Recommended scoping for a first working version: target ONE pipeline
(`animated-explainer` — fully AI-generated, no external footage dependency) against local Ollama
before attempting broader pipeline coverage or external-provider cost.

---

## 4. EC2 node roles (target)

| Node hostname | Instance | GPU | Role | Power policy |
|---------------|----------|-----|------|--------------|
| **ai3** `ai3.datasquiz.net` | `t3.large` | No | Demo + non-GPU AI-node functions; cheap always-on candidate; Apps **cost default** when set `isAppsDefault` | Prefer always-on (or cheap always-on) |
| **ai2** `ai2.datasquiz.net` | `g4dn.xlarge` | T4 | Paid-customer GPU; primary **AI dev** (code-server + continue.dev); local + external LLMs | Start when working / when paid load needs GPU; stop otherwise |
| **ai** (flagship) `ai.datasquiz.net` | `g5.xlarge` | A10G | Higher-capability models; production GPU when customers absorb cost | Start for flagship / heavy prod; stop when idle (dev) |
| **web** `ai.datasquiz.com` | target `t3.micro` (live may still be larger) | No | Control plane + **AI entry gateway** | Always on |
| **apps** `apps.datasquiz.com` (+ learn host-aware) | target `t3.micro` | No | Marketplace / Learn engine; AI via gateway | Always on |

Shared tenancy: commercial shared tenants deploy onto linked AI node(s) and inherit that node’s LiteLLM/Ollama/Qdrant — heavy lifting stays off web/apps.

---

## 5. Default models + default services matrix

Honest **current** vs **target**. Live ai3 verified 2026-07-10 from `/mnt/ai3/config/platform.conf` + `ollama list`.

### ai3 — LOW / non-GPU (`t3.large`) — starter-class

| | Current (live) | Target default |
|--|----------------|----------------|
| **Stack preset** | `starter` | `starter` (demo/always-on) |
| **Local models** | `gemma3:4b` (default), `deepseek-r1:1.5b`, `nomic-embed-text` | Keep small CPU set: `gemma3:1b`–`4b`, `deepseek-r1:1.5b`, embed model |
| **External via LiteLLM** | Anthropic, Google, Groq, OpenRouter, NVIDIA, Mammouth (keys in conf — rotate per E2-S5) | Same; interactive traffic prefers cloud when local is slow |
| **Services ON** | Postgres, Redis, Ollama, LiteLLM, OpenWebUI, Qdrant, SearXNG, Grafana, Prometheus, Caddy, MCP, media-video | Same core; **no** code-server/continue on ai3 by default |
| **Services OFF** | code-server, continue.dev, Hermes, N8N, Flowise, Plane, … | Keep off (cost/RAM) |
| **model_tier** | `low` | `low` |
| **Apps default?** | Operator choice — recommended **yes** for cost routing when only ai3 is up | Set `isAppsDefault` on ai3 while GPUs are stopped |

### ai2 — MEDIUM / GPU (`g4dn.xlarge`) — builder-class (primary AI dev)

**Decision (2026-07-15, operator):** ai2 hosts three small, concurrently-resident models on
the single T4 (16GB VRAM) — not one generalist model, and vision does **not** require powering
the flagship. Keep every resident small enough that all three fit at once; do not load a second
large model alongside them.

| | Current | Target default when powered |
|--|---------|-----------------------------|
| **Stack preset** | Deploying (operator, 2026-07-15) — was Stopped (FC-06) | **`builder`** |
| **Local models** | — | 3 concurrent residents, all small: (1) code/chat — `gemma3:12b` or `deepseek-r1:7b`–`14b`; (2) embedding — `nomic-embed-text` (feeds Qdrant for n8n/AnythingLLM RAG); (3) vision (image-understanding) — a **small** VLM, e.g. `qwen2-vl:7b` or `llava:7b` — **not** `qwen3-vl:32b` (too large for concurrent T4 residency; that stays a flagship-only option, see below) |
| **External** | — | Same LiteLLM provider set as needed for overflow |
| **Services ON** | — | Core AI + **code-server** + **continue.dev** + N8N/Flowise/Plane/Hermes/Grafana/Prometheus (builder preset); **OpenMontage** (video) optionally hosted here — see §3.1 |
| **Dev workflow** | — | Primary codeserver+continue.dev host; Continue `apiBase` → this node’s LiteLLM, or `https://ai-node.datasquiz.com/api/apps/v1` with app-node token when targeting the pool |
| **model_tier** | — | `medium` |
| **Paid GPU** | — | Prefer ai2 for paid GPU while flagship is off |
| **Vision consumer** | — | Apps shopfront (card generation / challenge scoring / artefact rotation classification) calls the vision model via the gateway — see §3.1 for the capability-routing gap this depends on |

### ai (flagship) — HIGH / GPU (`g5.xlarge`) — enterprise-capable

| | Current | Target default when powered |
|--|---------|-----------------------------|
| **Stack preset** | DEPLOY-01 held | **`builder`** minimum; **`enterprise`** when full product surface needed |
| **Local models** | — | Larger set: e.g. `gemma3:27b`, `deepseek-r1:32b`; large vision (`qwen3-vl:32b`) only if a workload needs it beyond ai2's small resident — **do not power flagship just for vision**, that default lives on ai2 (see §5 ai2); PRD §A2 “Deepseek 70B + Gemma 60B” only if instance/disk justify |
| **Services ON** | — | Full AI stack + code-server/continue (retarget Continue here when flagship is up) + Hermes + automation as required |
| **model_tier** | — | `high` |
| **Retarget** | — | Clients keep calling `ai-node.datasquiz.com`; set routing `quality` / `X-Model-Tier: high` / preferred model tags — no client DNS change |

### web + apps (always-on, non-AI)

| Host | Target size | Default services |
|------|-------------|------------------|
| web | `t3.micro` | Control plane, Postgres portal, Caddy, Apps Gateway, bridge dispatcher |
| apps | `t3.micro` | Marketplace/Learn Node process, catalog, billing state; **no** local GPU stack |

---

## 6. Priority / failover (default node first)

Recommended production policy while cost-sensitive:

1. Platform setting / PSA: strategy **`default_first`** (already `DEFAULT_STRATEGY` in `lib/routing-policy.js`).
2. Mark **ai3** as `isAppsDefault` when it is the cheap always-on node.
3. When **ai2** is up for paid GPU: either switch Apps default to ai2, or keep default_first on ai3 and send paid/GPU work with `X-Model-Tier: medium` / `X-Preferred-Model`.
4. When **ai** flagship is up: use `X-Model-Tier: high` or `quality` strategy for capable models; Continue.dev on the developer laptop/server retargets LiteLLM base URL to flagship or keeps pool URL + preferred model.
5. Heartbeat gate: stale > ~5 minutes → node ineligible (existing gateway behavior).
6. Failover order after default: remaining eligible nodes (then Apps standalone providers if configured; else 503).

`round_robin` is available for equal load across healthy peers once multiple GPUs are intentionally always-on.

---

## 7. Cost / ops notes

- **Dev:** stop ai2/ai when idle; keep web + apps (+ optional ai3) running.
- **Production paying customers:** keep the GPU node(s) that serve them active; customers absorb cost.
- **ai2 deploy in progress (operator, 2026-07-15)** — was STOPPED as of 2026-07-08 (FC-06); once
  live, rotate ai2's `node_api_token`/`platform_api_token` (still outstanding from the
  2026-07-12 leak response — see `TODO.md` SEC-NODE-TOKEN-LEAK-01 section) and apply the
  Caddy `/v1/service-tokens/*` route fix (`BUG-BRIDGE-SVC-TOKEN-ROUTE-01`) before relying on
  privileged bridge calls.
- **DEPLOY-01** (G5 flagship) held until operator policy/CapEx.
- Never point the single entry DNS at a stoppable GPU host.

---

## 8. Next engineering steps (docs done; implement when ready)

Tracked in master `TODO.md` as **AI-NODE-DNS-01** (operator DNS remaining).

**Eng staged (2026-07-11):** `refreshCaddyRoutes` emits `ai-node.datasquiz.com` as a shopfront
alias of `ai.datasquiz.com`. Operator runbook: `docs/ops/AI-NODE-DNS-01-OPERATOR.md`.
No client routing change until DNS CNAME exists and capability probe passes.

1. **DNS (operator):** create `ai-node.datasquiz.com` CNAME → `ai.datasquiz.com`.
2. **Caddy (web):** already generated on next `refreshCaddyRoutes` / reload — verify site block present.
3. **Verify:** `GET https://ai-node.datasquiz.com/api/apps/v1/capability` with app-node token → 200.
4. **Operator:** set ai3 `isAppsDefault` if not already; document Continue.dev `apiBase` for ai2 vs flagship.
5. **On ai2 power-on:** FC-06 resume; deploy **builder** preset with code-server + continue.dev; rejoin pool.
6. **On flagship provision:** DEPLOY-01; register `model_tier=high`; retarget Continue preferred models — DNS for `ai-node` unchanged.

---

## 9. Live inventory snapshot (2026-07-10)

| Host | DNS A/CNAME | Notes |
|------|-------------|-------|
| `ai.datasquiz.com` | → `web.datasquiz.net` → `52.65.86.236` | Control plane + gateway **live** |
| `ai-node.datasquiz.com` | **not created** (NXDOMAIN) | Eng Caddy alias staged; operator CNAME → `ai.datasquiz.com` — see `docs/ops/AI-NODE-DNS-01-OPERATOR.md` |
| `apps.datasquiz.com` | → `apps.datasquiz.net` → `32.236.129.8` | Marketplace **live** |
| `ai3.datasquiz.net` | `32.236.65.133` | LOW stack **live** (starter) |
| `ai2.datasquiz.net` | `3.105.10.77` | **Deploying** (operator started 2026-07-15; was stopped for cost) |
| `ai.datasquiz.net` | `54.252.80.129` | Flagship hostname exists; G5 DEPLOY-01 not the active always-on path |

