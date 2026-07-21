# Datasquiz Product and Platform Reconstitution Master Plan

Date: 2026-06-27  
Status: proposed canonical implementation contract  
Scope: Datasquiz_Web_AI, Datasquiz_Apps_AI, AIPlatformAutomation,
APPSPlatformAutomation, all authority hosts, and the proposed learn.datasquiz.com
product  
Supersedes after approval: the strategic and live-planning role of
PLATFORM_ASSESSMENT_2026-06-19.md, PLATFORM_AUDIT_2026-06-25.md, and
PLATFORM_REBOOT_STRATEGY_2026-06-27.md. Those files become point-in-time evidence,
not parallel plans.

## 0. Executive mandate

Datasquiz will be rebuilt as three clear products on one trustworthy platform:

| Product | Customer promise | Primary surface |
|---|---|---|
| Datasquiz AI | Operate private, governed AI capabilities without becoming an infrastructure team | ai.datasquiz.com |
| Datasquiz Apps | Discover, buy, and use trustworthy AI utilities through a familiar marketplace and library | apps.datasquiz.com |
| Datasquiz Learn | Learn AI through a coherent curriculum, curated AI apps and projects; Guided includes a safe real-human classroom interaction on every guided curriculum day | learn.datasquiz.com |

The current platform kernel is valuable, but the product is not the kernel. The customer
does not buy nodes, bridges, EBS mounts, generated cards, test counts, or a catalog of
scaffolds. The customer buys a dependable outcome:

- a business reaches its first governed AI result and can operate it confidently;
- an adult or family finds an app that performs a useful task safely;
- a child learns a demonstrable skill and creates something meaningful; Guided learners are
  supported by a real human on each guided curriculum day;
- a parent understands what happened, what was learned, what data was used, and what happens
  next;
- an operator sees the truth, takes a safe action, and can prove the result.

This is a reconstitution, not a visual refresh. Product definition, authority boundaries,
data durability, privacy, safety, operations, curriculum, human delivery, support, and
measured customer outcomes are in scope. Anything that does not serve those outcomes is
merged, hidden, retired, or deleted.

## 1. How this document uses evidence

### 1.1 Evidence hierarchy

No audit is accepted wholesale. Findings are weighted in this order:

1. current code, database schema, authority-host behavior, and reproducible live probes;
2. current failing or passing behavioral tests whose coverage has been inspected;
3. the 2026-06-27 second-pass code/live review in the reboot strategy;
4. the 2026-06-19 assessment and 2026-06-25 audit, corrected for later changes;
5. expert feedback corroborated by more than one source or by code;
6. unverified expert opinion, used as a hypothesis for research rather than as fact.

Each delivery claim must be labelled one of:

- observed-live: reproduced on an authority surface at a recorded time and SHA;
- code-verified: proven from current source plus a behavior test;
- test-verified: proven by an inspected test that exercises the intended outcome;
- research-verified: proven in moderated customer, learner, parent, or facilitator research;
- proposed: a target decision not yet implemented;
- unknown: insufficient evidence; it must never be presented as healthy or complete.

### 1.2 Audit consensus

All five Product Audit reviews, the platform assessment, the master audit, and the current
strategy agree on the important diagnosis:

- product and infrastructure abstraction layers are mixed;
- live, historical, configured, estimated, and seeded states are presented as one truth;
- visible actions do not reliably map to executable, authorized, observable commands;
- Apps consumes and displays topology where it should consume capability;
- the B2B workspace is shaped like a deployment report, not a customer work surface;
- the marketplace and family experience do not yet meet consumer app-store expectations;
- operator lists and cards will not remain usable at target scale;
- child experiences are form-and-result demos rather than a coherent learning product;
- real AI, cached AI, and static fallback are not consistently distinguished;
- the test estate over-rewards route and string presence and under-tests journeys;
- privacy, safety, payment, durability, GPU capacity, TLS, and recovery are product gates;
- shared CSS exists, but shared product behavior and enforceable contracts remain incomplete.

### 1.3 Corrections to expert prescriptions

The goal is ruthless accuracy, not theatrical certainty:

- A complete AI voice or media result in 500 ms is not a credible universal contract. The
  contract is fast acknowledgement, progressive output, an honest queue, and
  capability-specific p75/p95 budgets.
- A coverage percentage is not release truth. Critical behavior, authorization, recovery,
  migration, and journey coverage is.
- Uploading identity documents, using a card for age assurance, annual consent renewal, and a
  fixed 30-day retention policy are not universal legal requirements. Legal counsel must
  approve jurisdiction-specific methods and retention schedules.
- GPU availability blocks claims and releases that require GPU capability. It must not block
  unrelated security, schema, component, or fixture work in isolated development.
- A green health endpoint is not proof that payments, agents, classroom safety, or a full
  customer journey works.
- Server pagination is mandatory. Virtualization is optional inside a bounded page.
- Topology is forbidden on consumer and Apps operator surfaces; it remains legitimate in an
  advanced, role-gated Web fleet-operator surface.

### 1.4 Immediate security finding in the audit material

Product Audit/claude.md contains plaintext access credentials. Whether they remain active is
irrelevant: publication is treated as compromise.

Immediate contract:

1. revoke and rotate every credential present in the audit and any derived session;
2. search working trees, Git history, generated reports, logs, backups, CI artifacts, and
   issue/PR text for the values and recognizable prefixes;
3. review access logs from first exposure to rotation;
4. create an incident record and record notification decisions;
5. replace the raw audit with a sanitized evidence copy;
6. remove the raw file from the active tree and, after legal/incident review, rewrite remote
   history if required;
7. add secret scanning to commit, CI, generated-doc, and release gates.

Gate SEC-00 fails if a known canary or secret pattern appears in tracked content, API
responses, deployment output, journal output, callbacks, CI artifacts, or generated reports.

### 1.5 Observed baseline for this contract

Read-only verification on 2026-06-27 established:

| Surface | Evidence | Interpretation |
|---|---|---|
| Web | deployed SHA c3a2a78; public readiness 200 | process is ready, but public payload leaks node/internal endpoint data and reports an admin tenant state inconsistent with the serving product |
| Apps | deployed SHA ad7eb8e; public readiness 200 | process is ready, not proof that checkout/learning/contracts are green |
| Apps catalog | 19 public items returned | serializer exposes internal repository, path, storage, bootstrap, test and database-origin fields |
| AI3 | HTTPS health 200 | node health endpoint is reachable |
| raw AI3 bridge | port 8787 timed out from Web-host probe | consistent with containment, but not independent external/network-policy proof |
| exploratory targeted Apps regression run | 2 pass / 4 fail on dirty Apps checkout using test-name patterns for US-LEARN-18, CATALOG-FILTER-01, APPS-DOCS-PRD-01 and US-DEV-09 | useful contradiction, but not canonical release evidence without a clean tree hash and run manifest |
| authority worktrees | uncommitted changes exist on multiple authorities | direct host state is not a reproducible release authority |

This snapshot is not a permanent status table. TODO.md and immutable release evidence own live
state after this document is approved. The table explains why readiness, code presence, old test
counts, and expert statements are not interchangeable proof.

### 1.6 Source-by-source weighting

| Source | Strong contribution retained | Limitation/correction |
|---|---|---|
| Product Audit/gpt.md | abstraction failure, operator/product split, action contracts, journey-style stories | mostly product/source review; validate backend claims independently |
| Product Audit/deepseek.md | concise consensus on truth-first, capability API and product/audience failure | low independent specificity; use as corroboration |
| Product Audit/gemini.md | B2B/B2C UX diagnosis, capability boundary, marketplace/voice/media priorities | no authenticated live session; aggressive latency targets converted to progressive SLOs |
| Product Audit/mistral.md | broad product, compliance, scaling, testing and governance inventory | hyperbolic language, arbitrary coverage/latency/consent/retention prescriptions rejected |
| Product Audit/claude.md | detailed API-shaped hypotheses, screen/user-story contracts and security focus | contains credentials and unredacted sensitive material; every “confirmed” claim reverified before current-state use |
| PLATFORM_ASSESSMENT_2026-06-19.md | strongest whole-platform product/security/learning baseline and outcome metrics | point-in-time; later containment and regressions supersede counts/status |
| PLATFORM_AUDIT_2026-06-25.md | concrete code debt, data races, monoliths, app/runtime and deprecation inventory | point-in-time; each bug must be retested before being called open/closed |
| PLATFORM_REBOOT_STRATEGY_2026-06-27.md | strong authority, provenance, capability, command, learning and release foundation | appended review structure became unwieldy and lacked full product/Learn/human-service model |
| User feedback PDF and CX/UX docs | authentic pain points, surface expectations and flagship experience details | evidence is qualitative; designs require moderated validation |

No majority vote overrides current evidence. No single green probe invalidates a journey-level
failure. No expert-suggested implementation becomes mandatory merely because the diagnosis is
correct.

## 2. Ruthless product verdict

### 2.1 What is worth preserving

- the four-plane deployment concept and authority-host operating model;
- Script 0–4 as an automation skeleton, once decomposed and made idempotent;
- Web as tenant, billing, deployment, and AI-routing authority;
- Apps as catalog, commerce projection, household, and learning-data authority;
- APPS manifests as package inputs to a strict graduation system;
- the gateway/bridge model for private AI capability;
- existing route modules, shared framework seeds, activity logs, safety primitives, and
  flagship learning adapters that already demonstrate the intended direction;
- the disciplined instinct to codify work in tests and documentation.

### 2.2 What is rejected

- UI labels, database status columns, old purchase JSON, or test-report rows as runtime truth;
- a GET summary endpoint that reconciles or mutates authoritative state;
- Apps knowing a node name, node token, bridge endpoint, volume, or raw routing target;
- visible actions without a command, scope, handler, result, audit, idempotency rule, and test;
- a public catalog entry because a folder or manifest exists;
- “AI-generated” labels on static, cached, or placeholder media;
- one password or one owner session as an enterprise team model;
- child data persistence before policy, consent, authorization, retention, export, deletion,
  and incident operations are proven;
- XP, streaks, time-on-page, or app count as evidence of learning;
- an AI avatar described as a human;
- raw deployment stdout as the primary operator experience;
- synchronous whole-file JSON stores and best-effort dual writes as production authority;
- source-grep tests as sole proof of an outcome;
- duplicate status ledgers, completed scratch plans, and generated reports as live truth;
- “shipped” without the deployed SHA and production evidence.

## 3. Product portfolio and audience contract

### 3.1 Datasquiz AI

Personas and first value:

| Persona | Job to be done | First value |
|---|---|---|
| Buyer/security lead | Decide whether private AI is affordable, governable, and safe | Outcome-based proposal with cost, boundary, deployment model, risk, and evidence |
| Tenant owner | Deploy and operate company AI | Healthy capabilities and first successful governed model call |
| Developer | Integrate APIs, webhooks, agents, and knowledge | Scoped key plus a successful documented request |
| Working-team member | Complete a business task without infrastructure vocabulary | A task-first workspace produces a useful result |
| Platform operator/support | Resolve fleet/customer risk safely | An issue is diagnosed, a command runs, recovery is verified |

B2B is two shells:

- customer shell: business capability, team tasks, usage, integrations, and next action;
- fleet-operator shell: approvals, deployments, nodes, capacity, incidents, billing, and
  break-glass controls.

The customer shell never becomes a reduced copy of the fleet console.

### 3.2 Datasquiz Apps

Personas and first value:

| Persona | Job to be done | First value |
|---|---|---|
| Adult buyer | Find a trustworthy AI utility for one task | Credible preview and a completed useful task |
| Parent/guardian | Judge fit, safety, educational value, and cost | Clear age, skill, data, duration, accessibility, safety, and child-experience evidence |
| Family member | Return to owned experiences | “Continue” opens the correct app and profile |
| Marketplace operator | Run catalog, customers, revenue, incidents, and AI availability | Urgent issue resolved inline with an audit |
| App/content owner | Turn an idea into a sellable product | Evidence-computed graduation, not a mutable optimistic label |

The public marketplace serves adult utilities and family products. Child-directed learning is
curated and sequenced by Learn; it is not an unrestricted app-store browse during a lesson.

### 3.3 Datasquiz Learn

Personas and first value:

| Persona | Job to be done | First value |
|---|---|---|
| Early learner | Learn through voice, visuals, movement, and one clear choice | Completes a short activity without reading instructions |
| Middle learner | Build AI literacy through challenges and projects | Creates an artifact and explains what AI did and where it can fail |
| Teen learner | Gain agency, judgment, and portfolio evidence | Completes an authentic project with provenance and reflection |
| Parent/guardian | Know the child is safe and learning | Understandable evidence and a useful next action |
| Facilitator | Run a safe, engaging human session | Lesson plan, attendance, learner signals, controls, and escalation |
| Curriculum lead | Prove objective/evidence alignment | Versioned unit results and reviewed artifacts |
| Safety moderator | Resolve an incident with minimum necessary data | Classified evidence, action, communication, and immutable audit |
| School/program admin | Manage cohorts, staff, policy, and reporting | Roster-to-session-to-evidence continuity |

Recommended launch scope: one closed explorer-band cohort (approximately ages 8–10) and one
coherent AI-literacy sequence.
Expansion to younger learners, teens, schools, and new jurisdictions occurs only after the
appropriate research, safeguarding, legal, accessibility, and operational gates pass.

## 4. Surface and host architecture

| Surface | Audience | Product language | Forbidden in primary experience |
|---|---|---|---|
| ai.datasquiz.com marketing | B2B buyer | outcomes, operating model, trust, price | raw ports, service catalog dump |
| ai.datasquiz.com tenant | owner, developer, team | health, work, usage, capability, integration | raw fleet topology, deployment grid |
| ai.datasquiz.com/manage | fleet operator | risk, tenant, node, job, capacity, audit | consumer cart metaphors |
| apps.datasquiz.com | adult/parent buyer | app, outcome, preview, fit, safety, price | bridge, node, token, GEN QUEUE internals |
| family portal | parent/family | library, children, progress, spending, privacy | LiteLLM, Shell.js, deployment tests |
| apps.datasquiz.com/manage | marketplace operator | catalog, customer, revenue, incident, capability | node enumeration, volume, bootstrap token |
| learn.datasquiz.com learner | child/teen | Today, Classroom, App Lab, Projects, Progress | store admin, billing, infrastructure |
| learn parent portal | guardian | curriculum, schedule, evidence, safety, subscription | model/router details |
| learn facilitator console | vetted staff | cohorts, lesson, attendance, signals, incidents | unrelated family billing secrets |

learn.datasquiz.com is initially a separate shell and bounded domain inside
Datasquiz_Apps_AI, not a fifth repository. It consumes APPS packages, Apps learning and
household services, and Web AI capabilities. Extraction into a separate service or repository
requires measured scaling or isolation pressure, a versioned contract, and an approved
migration; it is not a prerequisite for a pilot.

## 5. End-to-end journey contracts

Every journey has a stable journeyId propagated through browser events, order, entitlement,
tenant, deployment, AI route, learning event, live session, notification, and support record.
Every transition has one owner, state, deadline/SLO, recovery action, and customer-safe copy.

### 5.1 B2B journey

Discover → choose outcome → trust/cost review → configure → register → verify → pay/approve →
deploy → validate → first model call → invite team → operate → expand → support →
renew/offboard

Required recovery paths:

- abandoned configuration resumes without losing the brief;
- payment success without provisioning is reconciled automatically;
- deployment timeout reports phase, reason class, and safe next action;
- capability degradation distinguishes local, fallback, queued, and unavailable;
- a revoked team member immediately loses sessions and owned key use;
- offboarding exports customer data, revokes identities, destroys scoped runtime state, and
  produces a receipt.

### 5.2 Apps adult/family journey

Discover → filter → credible preview → purchase → account setup → library → first task/activity
→ continue → manage subscription/privacy → export/delete/cancel

Required recovery paths:

- browser autofill never blanks the initial catalog;
- refresh/retry never creates a second charge or activation;
- an activation email failure enters a recoverable delivery state, not paid-but-lost;
- an unavailable AI capability offers labelled offline practice, a queue, or a clear
  unavailability state;
- parent and child modes have an unmistakable boundary and adult gate;
- support access is time-boxed, reasoned, visible, and audited.

### 5.3 Learn Guided curriculum-day journey

Check in → guided mini-lesson → curated app practice → real-human classroom interaction →
reflection/artifact → evidence review → parent/educator summary → next-day plan

Every scheduled Guided curriculum day contains a real interaction with a trained human facilitator.
It may be a small-group session; it is never an AI character presented as human. A missed or
cancelled session has a human-led make-up or feedback path. AI can prepare, personalize, and
assist, but does not silently replace the human promise.

## 6. One authority per fact

| Fact | Write authority | Read projections |
|---|---|---|
| Subjects, credentials, authenticators and identity sessions | Platform identity authority (dedicated schema/service, initially operated by Web) | product BFF sessions and role/relationship checks |
| B2B organization, tenant, entitlement, billing, deployment lifecycle | Web PostgreSQL | tenant and operator APIs |
| AI node eligibility, default, routing policy, route event | Web PostgreSQL/gateway | Apps capability and monitoring projections |
| Node runtime/service/media health | AI bridge probes with timestamps | Web sourced metrics |
| Public catalog, cart, Apps checkout, household, child profile | Apps PostgreSQL | shop, family, Learn |
| Curriculum, cohort, lesson, attendance, facilitator assignment | Apps Learn bounded schema | Learn learner/parent/facilitator DTOs |
| Learning session, event, evidence, mastery projection | Apps PostgreSQL | parent, learner, educator projections |
| App behavior and package manifest | APPS source at a signed SHA | strict catalog ingestion |
| Commands and job types | Web canonical command schema; generated bridge manifest | Web UI, bridge handler validation |
| Live cross-repo work | Web TODO.md | repo-local pointers only |

Rules:

- no UI owns mutable truth;
- no cross-repo direct database write;
- cross-boundary state moves through a versioned API or transactional outbox/inbox event;
- a cache has an owner, TTL, source timestamp, invalidation rule, and unavailable behavior;
- reconciliation is an explicit command or background worker, never a side effect of GET;
- projections may lag and must carry their observedAt and state;
- every ID is stable, opaque, tenant-scoped, and correlation-friendly.

## 7. Platform contracts

### 7.1 Sourced values

Every status and metric uses:

~~~json
{
  "value": 42,
  "source": "gateway",
  "observedAt": "2026-06-27T12:00:00Z",
  "freshForSeconds": 30,
  "state": "live",
  "quality": "measured"
}
~~~

state is live, stale, unavailable, or estimated. quality distinguishes measured,
calculated, declared, and sampled. Seeded/example values are forbidden from production
telemetry tables. A panel with mixed sources displays field-level provenance; there is no
global badge that launders stale fields as live.

Initial maximum staleness:

| Value | Source | Maximum age |
|---|---|---:|
| routing eligibility | Web node pool | 30 s |
| text/image capability | bridge KPI plus route probe | 90 s |
| voice capability | bridge KPI plus TTS probe | 90 s |
| video capability | media-video health adapter | 300 s |
| billing/entitlement | transactional authority | event-consistent; age displayed |
| learning aggregate | source event watermark | watermark displayed |

Stale capability is unavailable for new work unless a separately healthy fallback is
explicitly selected.

### 7.2 Apps-safe capability

GET /api/apps/v1/capability returns only product capability:

~~~json
{
  "schemaVersion": "1.0",
  "status": "online",
  "checkedAt": "2026-06-27T12:00:00Z",
  "source": "web-gateway",
  "routing": {
    "mode": "node_pool",
    "policy": "default_first",
    "failover": true,
    "source": "gateway",
    "observedAt": "...",
    "freshForSeconds": 30,
    "state": "live"
  },
  "capabilities": {
    "text":  { "available": true,  "source": "bridge", "state": "live", "observedAt": "...", "freshForSeconds": 90 },
    "image": { "available": true,  "source": "bridge", "state": "live", "observedAt": "...", "freshForSeconds": 90 },
    "video": { "available": false, "source": "media-video", "state": "unavailable", "observedAt": "...", "freshForSeconds": 300, "reason": "no_eligible_capacity" },
    "voice": { "available": true,  "source": "bridge-tts", "state": "live", "observedAt": "...", "freshForSeconds": 90 }
  }
}
~~~

It contains no node ID/name, hostname, endpoint, token, volume, internal region topology, raw
provider secret, or bridge route. gateway-info is deprecated for one compatibility wave,
returns no enumeration, emits deprecation metadata, then is removed after a zero-use window.

### 7.3 TenantSummaryV2

The summary GET is pure read composition:

- BridgeServiceStatusAdapter: selected/runtime services and bridge KPI;
- GatewayRoutingEventAdapter: real routed requests from platform_activity_log;
- DeploymentJobRollupAdapter: deploy health, active job, terminal history;
- BillingStateAdapter: billing and entitlement authority;
- CapabilityAdapter: feature gating and fallback state.

It returns:

- fourFacts: health, currentWork, usage, nextAction;
- deploymentHealth: latest terminal deploy-class outcome plus current runtime health;
- activeJob: queued/running only, including classified phase;
- recentHistory: last ten terminal jobs, never used as current health;
- per-field metricsSource map.

Raw job history moves to a paginated endpoint. A failed historical stack action cannot mark a
currently healthy deployed tenant failed. A test spy must prove the summary GET performs zero
INSERT, UPDATE, DELETE, filesystem reconciliation, or template discovery.

### 7.4 Command contract

Every visible state-changing action resolves to a canonical descriptor:

~~~json
{
  "schemaVersion": "1.0",
  "id": "customer.revoke",
  "scope": "tenant",
  "method": "POST",
  "hrefTemplate": "/api/manage/customers/{id}/revoke",
  "requiredScopes": ["customer:admin"],
  "requiresStepUp": true,
  "requiresApproval": false,
  "confirmation": "REVOKE {id}",
  "idempotency": "required",
  "bridgeJobType": null,
  "result": "refresh:customer-row"
}
~~~

The Web registry is canonical. A generated, versioned bridge command manifest is validated
against AI handlers at bridge startup; the bridge does not import a Web runtime file. Unknown
job types fail build/startup, not customer dispatch. Each command proves:

- route, method, schema, authorization, tenant scope, CSRF/step-up where relevant;
- idempotency, concurrency behavior, loading, success, partial, timeout, failure, retry;
- impact preview and typed confirmation for destructive operations;
- audit actor, reason, correlation ID, before/after references, and result;
- a UI state and a behavioral test.

The inventory test sends every emitted job payload end to end through bridge dispatch,
including openclaw_pairs and decommission. Deployment phases emit structured DQ_STAGE events
for shared and dedicated tenants. Failure classification uses an agreed versioned taxonomy
(including port conflict, disk full, Docker unreachable, authentication failure and test
failure) and callbacks carry failedChecksSummary; UI copy maps codes without exposing raw
secrets or stdout.

### 7.5 Problem, queue, and asynchronous result

All APIs use a safe problem envelope with code, userMessage, operatorDetailId, retryability,
prerequisite, and correlationId. Stack traces, tokens, endpoints, and child-sensitive content
never enter customer responses.

Long work returns a job:

~~~json
{
  "jobId": "opaque",
  "status": "queued",
  "position": 3,
  "estimatedReadyAt": "2026-06-27T12:04:00Z",
  "statusHref": "/api/jobs/opaque",
  "cancelCommand": "generation.cancel"
}
~~~

Queue estimates are labelled estimates. Ready transitions use authenticated event delivery or
bounded polling. A child receives calm, age-appropriate copy; an operator receives queue,
capacity, failure class, and cost evidence.

### 7.6 Routing policy

Routing strategy becomes a typed, versioned JSON record on the existing
platform_super_admins authority, not a duplicate Apps or per-node UI label:

- default_first;
- eligible_failover;
- round_robin;
- cost;
- speed;
- quality;
- local_only.

Each strategy has deterministic semantics, eligibility inputs, failover behavior, model
affinity, and test fixtures. The selected policy and decision reason are logged on every
ai_route event without prompts or credentials. Changing stored policy must change the next
eligible route in a behavior test.

### 7.7 Schema and API evolution

- additive migration first;
- dual-read/dual-write only through an explicit migration adapter with reconciliation metrics;
- backfill with checkpoints and restart safety;
- switch reads after parity proof;
- stop old writes;
- remove old shape only after all consumers and rollback windows expire;
- API versions remain compatible for at least two delivery waves unless a security incident
  requires faster removal;
- every migration has forward, rollback, restore, and mixed-version tests;
- initSchema is idempotent but is not a substitute for a controlled data migration.

### 7.8 Domain event envelope and delivery

Cross-boundary events use DomainEventEnvelopeV1:

~~~json
{
  "eventId": "uuid",
  "eventType": "commerce.entitlement.activated.v1",
  "producer": "apps",
  "subject": { "tenantId": "opaque", "resourceId": "opaque" },
  "occurredAt": "ISO-8601",
  "recordedAt": "ISO-8601",
  "correlationId": "opaque",
  "causationId": "opaque",
  "schemaVersion": 1,
  "privacyClass": "commercial",
  "data": {}
}
~~~

The authoritative state change and outbox event commit in one transaction. Consumers claim a
unique eventId in an inbox, apply idempotently, retry with bounds, and move poison events to a
reviewed dead-letter workflow. Unknown versions are quarantined, never silently discarded.
General events/telemetry never carry prompts, secrets, child free text, raw model output,
transcripts, or media; restricted domain records use purpose-specific stores and scopes.

## 8. Identity, authorization, commerce, and durable state

### 8.1 Identity target

The current static operator tokens, caller-selected actor headers, single-owner tenant
sessions, and independent Web/Apps subject models cannot support enterprise teams, households,
schools, facilitators, or attributable support.

Target:

- one standards-based identity issuer and stable subjectId namespace;
- product BFFs issue opaque, Secure, HttpOnly, SameSite browser sessions;
- MFA/passkeys and step-up for operator, guardian, payment, privacy, support, and destructive
  actions;
- short-lived service tokens with issuer, audience, scope, tenant, expiry, key ID, and rotation;
- separate organizations, households, learning organizations, learners, and service identities;
- RBAC plus relationship authorization: role alone never grants every child or household;
- B2B membership, invites, role-scoped navigation, ownership transfer, key ownership,
  offboarding, and later SSO/SCIM;
- guardian relationships and active-child binding;
- educator access limited to current roster and term;
- facilitator access limited to scheduled session, cohort, and time window;
- just-in-time support elevation with reason, approval, expiry, customer visibility, and
  immutable audit;
- no caller-provided header chooses actor identity, tenant, role, or child.

Gate ID-01 generates and runs role × resource × action × tenant/household/cohort tests,
including cross-tenant, sibling, former-member, expired-session, stolen-service-token, and
support-expiry denials.

Identity migration is not an automatic email merge:

1. inventory Web and Apps subjects, sessions, tenants, households, entitlements and duplicates;
2. create stable new subject IDs and deterministic source-account links;
3. link only after verified reauthentication; ambiguous/colliding emails enter a manual
   privacy-safe resolution workflow;
4. migrate relationships and entitlements with checksums and a customer-visible preview where
   appropriate;
5. run product BFF session compatibility for a bounded cohort window;
6. force session/token rotation at cutover and revoke old authenticators;
7. prove former, duplicate, merged, split-household and rollback cases;
8. never expose one product’s family or organization data merely because an email matches.

### 8.2 Commerce ownership

Web owns B2B plans, contracts, billing, and tenant activation. Apps owns B2C products, orders,
household subscriptions, refunds, and library entitlements. They exchange immutable versioned
commercial events; neither writes the other database.

Production commerce requires:

- provider-signed event;
- paid state and positive safe-integer amount;
- currency, product/price, customer, and checkout match;
- PostgreSQL event claim and unique provider event ID;
- exactly-once activation effect under replay and two replicas;
- order, payment, entitlement, notification, refund, revoke, and dispute ledger;
- reconciliation against provider totals and an operator exception queue;
- no dummy-card or unsigned completion route in production mode;
- recoverable notification delivery independent of financial truth;
- refund/revoke semantics, grace periods, and customer-safe state;
- audit without card, token, or child data.

SEC-PAYMENT-TRUST-02 and SEC-PAYMENT-LIVE-01 close only when a signed live event creates one
activation, replay creates none, and ledger/provider reconciliation agrees. Durable
multi-replica claiming closes SEC-PAYMENT-DURABLE-01 before scale.

### 8.3 Apps PostgreSQL cutover

Optimizing store.json is a containment step, not the destination. PostgreSQL becomes the only
mutable authority for:

- accounts and sessions;
- marketplace products, orders, payments, entitlements, refunds;
- households, guardian links, children, preferences;
- consent and privacy requests;
- generation jobs and queues;
- learning sessions, events, evidence, projections, portfolio;
- safety incidents and restricted case workflow;
- audit/outbox/inbox records.

Migration:

1. define normalized schemas, constraints, ownership, encryption, retention, and indexes;
2. backfill deterministic IDs and checksums from files;
3. replace best-effort dual-write with one database transaction plus outbox;
4. shadow-read file and database and publish mismatch metrics;
5. move read authority by feature-flagged cohort;
6. stop file writes after sustained parity;
7. prove two-replica concurrency, backup/restore, export, deletion, and rollback;
8. archive encrypted snapshots under policy, then delete mutable legacy stores and code.

File-primary sessions, JSONL dedupe scans, synchronous readStore, file pruning, and
fire-and-forget audit writes are release blockers for multi-replica claims.

### 8.4 Public serializer boundary

Database rows, internal manifests, readiness objects, and operator DTOs are never returned
directly from a public route. Every route selects a named allowlisted serializer.

Observed on 2026-06-27:

- the public Apps catalog returned internal fields including PostgreSQL-origin metadata,
  codebase paths, repository origin/commit, EBS volume, bootstrap mode, test command, and
  framework-compliance internals;
- the public Web readiness response returned node identity and an internal API endpoint.

Required split:

- /health/live: boolean/process liveness only;
- /health/ready: public boolean and opaque failed-check codes only;
- /manage/health/details: authenticated operator diagnostics;
- /api/catalog: ProductListingPublicV1 allowlist;
- /api/manage/catalog: role-gated CatalogOperatorV1;
- internal package/build metadata: never public.

Gate SEC-SERIALIZER-01 snapshots every unauthenticated route and fails on unknown fields or
patterns for hosts, tokens, paths, volumes, repository metadata, internal schema markers, and
stack traces.

## 9. Security, privacy, child safety, and supply chain

### 9.1 Platform security baseline

- threat model each product, trust boundary, command, event, and external provider;
- private authenticated Web-to-node transport; raw bridge ingress restricted by network and
  application policy;
- distinct service identities for heartbeat, runtime inference, bootstrap, callback,
  notification, and deployment;
- secrets manager, rotation, least privilege, and no secrets in UI, API, docs, logs, command
  lines, environment dumps, callbacks, or generated evidence;
- CSRF defense, secure session rotation, bounded/distributed rate limits, lockout and alerting;
- reasoned step-up for destructive actions;
- non-root workloads, read-only roots, minimum mounts/capabilities, no request-serving Docker
  socket, and separate workers for privileged lifecycle operations;
- dependency, container, license, secret, SAST/DAST, and IaC scans;
- digest-pinned images, SBOM, signed artifacts, provenance, signed release manifest;
- encrypted transport and storage, restore-tested backups, key rotation and tenant isolation;
- external penetration testing before broad production and after material trust-boundary
  change.

Infrastructure is versioned authority, not an operator memory. An IaC repository/module owns
VPC/security groups, DNS/TLS, instances, storage, backup policies, monitoring and recovery
configuration. Changes are reviewed, planned, drift-detected and referenced by immutable
revision in the release manifest. Emergency console changes are imported or reverted through
the same authority.

SEC-BRIDGE-PRIVATE-01 requires an external probe and security-group evidence; a probe from the
trusted Web host is insufficient. SEC-DEPLOY-LOG-01 uses a canary through every script,
journal, callback, stored event, UI tail, and report. SEC-SUPPLY-CHAIN-01 closes only when
deployment verifies signatures and provenance before use.

### 9.2 Child privacy contract

This plan defines outcomes; counsel approves methods by launch jurisdiction.

- publish a data inventory with purpose, legal basis, age/jurisdiction rule, retention,
  recipients/subprocessors, transfer, and deletion behavior;
- make the child’s best interests a primary product design criterion;
- obtain and verify guardian authority/consent where required before protected processing;
- bind consent to purpose, policy version, subject, jurisdiction, grant/withdrawal, and renewal
  rule;
- collect the minimum data; prohibit behavioral advertising and vendor training on child data;
- use child-readable notices and guardian controls;
- provide complete machine-readable export;
- delete primary, projection, object, cache, downstream-provider, replica, and backup state
  according to the approved schedule and issue a verifiable receipt;
- make withdrawal stop future processing without falsifying already-required audit evidence;
- prohibit dark patterns, secret encouragement, coercive streaks, loot boxes, paid mastery, and
  public child leaderboards;
- perform a DPIA/privacy review and safeguarding review before each country/age expansion.

Official baselines to review with counsel include the FTC’s amended COPPA guidance and rule,
the ICO Children’s Code/UK GDPR guidance, GDPR Article 8, and school student-record obligations
where applicable:

- https://www.ftc.gov/news-events/news/press-releases/2025/01/ftc-finalizes-changes-childrens-privacy-rule-limiting-companies-ability-monetize-kids-data
- https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/childrens-information/childrens-code-guidance-and-resources/introduction-to-the-childrens-code/
- https://eur-lex.europa.eu/eli/reg/2016/679/oj
- https://studentprivacy.ed.gov/resources/student-privacy-and-online-educational-services

### 9.3 Safety pipeline

All child AI routes enforce server-side:

age/purpose policy → input schema → PII minimization → input moderation → constrained
model/tools/retrieval → structured output validation → output moderation → safe rendering →
incident/feedback → curated fallback

Client helpers improve UX but are not enforcement. If policy/moderation is unavailable, the
route fails closed to reviewed content. Evaluation covers each age band, language, and
modality: sexual content, grooming/contact exchange, self-harm, violence, hate, personal data,
prompt injection, unsafe challenges, misinformation, dependency language, and image/video
edge cases.

The incident service is transactional, restricted, race-safe, retention-governed, and
observable. It supports severity, acknowledgement, assignment, evidence minimization,
decision, action, family/school communication, mandatory-reporting decision, appeal, closure,
and immutable audit. Model flags triage; trained humans decide.

### 9.4 AI governance

- every child-facing AI identifies itself as AI;
- output communicates uncertainty and provenance at the appropriate reading level;
- reviewed curriculum retrieval only; open web/tools off by default;
- no emotion recognition, biometric inference, manipulative dependency, or covert profiling;
- no consequential automated grading, admission, placement, or discipline;
- AI-assisted evidence includes model/prompt/rubric version and confidence;
- human review/override creates a new record and preserves original evidence;
- education uses that may fall into a regulated/high-risk category receive a formal
  classification and conformity plan before use.

The EU AI Act includes certain education uses in its risk methodology; classification and
timelines continue to evolve, so the product must track official guidance rather than hard-code
an audit’s legal conclusion:
https://digital-strategy.ec.europa.eu/en/faqs/navigating-ai-act

### 9.5 Research governance

Research involving children requires an approved protocol before recruitment:

- guardian permission and age-appropriate child assent;
- purpose, tasks, risk, stop/withdrawal process, compensation and support;
- minimum necessary recording/notes, access, retention and deletion;
- no effect on entitlement, grading or support for declining/withdrawing;
- accessibility/accommodation and safeguarding coverage;
- ethics/privacy/safeguarding owner and incident route;
- preregistered sample, rubric, success/stop thresholds and decision owner.

Research evidence names the protocol/version, cohort, exclusions, date and limitations; it is
not a loose assertion that “children liked it.”

## 10. Shared experience system

### 10.1 Shared kernel

Publish a versioned framework-modules.json with export signatures and compatibility:

- status-card, metric-card, provenance-chip;
- command-button, confirmation-dialog, operation-progress;
- action-table, directory-table, filter-bar, pagination;
- provider-card and capability-card;
- progress-chart and evidence-card;
- queue-state and offline-state;
- visual-input, voice-controls, media-player;
- accessible celebration;
- responsive navigation, focus management, error/empty/loading states.

Components receive DTOs and callbacks; they contain no host-specific fetch URL, token, or
authority logic. Tokens express semantics, not product identity. Audience shells compose the
same behavior at different density.

### 10.2 Accessibility and inclusive design

Baseline is WCAG 2.2 AA plus completion parity:

- keyboard, switch, screen reader, visible focus, correct name/role/value;
- 200% zoom/reflow, contrast, reduced motion, no color-only meaning;
- text/voice/icon equivalence, captions, transcript, replay, speed and mute;
- large targets and low-literacy paths for younger learners;
- reading-level and spacing options without changing legal age;
- live-class captions, non-verbal participation, and accessible make-up content;
- low-bandwidth/static/audio fallback and resumable work;
- localization only after copy, curriculum, accessibility, and safety evaluation.

WCAG requires both machine and human evaluation:
https://www.w3.org/TR/WCAG22/

Automated axe/DOM/visual checks are necessary, not sufficient. Manual keyboard/screen-reader
review and moderated audience research remain release evidence.

### 10.3 Performance

Public and learner shells target field Core Web Vitals at p75:

- LCP ≤ 2.5 s;
- INP ≤ 200 ms;
- CLS ≤ 0.1.

Source: https://web.dev/articles/vitals

AI budgets separate acknowledgement, first meaningful output, and completion:

| Capability | Initial pilot target |
|---|---|
| command/job acceptance | p95 < 500 ms |
| entitlement decision | p95 < 300 ms |
| catalog query | p95 < 500 ms |
| interactive text first useful output | p95 < 3 s |
| normal text activity completion | p95 < 10 s |
| first TTS audio | p95 < 3 s |
| image | p95 < 30 s or immediate queued state |
| video | immediate queue/ETA; completion SLO by configured tier |
| live classroom join | p95 < 5 s |

Every loader has a deadline, progress meaning, cancel/retry, offline/queued state, and recovery.
No experience shows an indefinite “Loading…” or hides old content during hydration.

## 11. Datasquiz AI product rebuild

### 11.1 Outcome-led shop and solution architect

Order the buying decision:

1. business outcome: private chat, developer platform, automation, agents, or custom;
2. operating model: dedicated, shared/on-demand, or customer-managed;
3. capacity: people, requests/generations, models, storage, availability, support;
4. trust: data boundary, region, backup, retention, security, and support;
5. exact recurring/usage cost;
6. advanced services only after the commercial choice.

The Use Case Composer becomes a persistent guided solution brief with assumptions, editable
architecture, risk/cost explanation, and handoff to configuration. It is not a detached demo.

### 11.2 Tenant workspace

The first viewport contains exactly:

- health: current capability and deployment health;
- current work: active operation or meaningful recent change;
- usage: real routed use and billing period;
- next action: command-registry action or clear “nothing required.”

Navigation: Overview, Work, Services, Knowledge/Agents if available, Developer, Monitoring,
Team, Billing/Settings. Monitoring contains Live, Usage, Automated tests, History. Raw reports
and stdout are expandable diagnostics. Services show selected/runtime truth and a resolution
path. Agents and Knowledge are capability-gated; unavailable returns a structured state before
proxying.

### 11.3 B2B team

- organization members and pending invites;
- owner/admin/operator/developer/member/viewer roles;
- scoped API keys attributed to person/service and tenant;
- ownership transfer and last-owner protection;
- revoke/offboard with session/key invalidation;
- audit and notification;
- SSO/SCIM after core membership works.

### 11.4 Web fleet operator

The operator home is an action queue:

- payment/capacity-blocked approvals;
- failed/stalled deployment and classified checks;
- stale/unreachable nodes and recovery probation;
- quota/cost anomalies;
- security events and expiring credentials;
- customers awaiting action;
- safe runbook commands with impact, approval, audit, and rollback.

Topology belongs here behind scopes and progressive disclosure. Primary UI shows milestones and
remediation, not a scroll of logs.

## 12. Datasquiz Apps product rebuild

### 12.1 Marketplace

- server-rendered or skeleton-backed initial catalog; hydration never flashes empty;
- bounded curated shelves with explicit controls and “See all,” or responsive exhaustive grids;
- category, audience, age, capability, price, accessibility, installed filters as primary
  discovery;
- secondary search only after research justifies it; no autofill side effect;
- URL-addressable filters, keyboard support, no viewport overflow;
- listing shows real icon/screenshots, audience/age, outcome, expected session, adult
  involvement, interaction modes, capability/fallback, data/safety/accessibility, verified
  reviews, price and entitlement;
- “Continue” for returning customers;
- clear adult utility versus family/learning presentation.

### 12.2 Checkout and family portal

Checkout: review → account → verified payment → recoverable setup → library. Cart does not
collect a shadow account/payment. The portal is Library, Children, Progress, Discover, Family
settings. Parent/child modes are visually and technically distinct. The parent sees spending,
availability, time, evidence, safety, subscription, support, export, and deletion. The child
sees only entitled age-safe apps and resumable activity.

### 12.3 Marketplace operator

Information architecture:

1. Overview: revenue, customers, apps, capability health, urgent issues;
2. Marketplace: lifecycle, quality evidence, pagination, bulk action;
3. Customers: compact pagination, value/use/status, safe support/revoke/reset/wipe;
4. AI Service: linked state, Text/Image/Video/Voice, fallback, freshness, route history;
5. Learning & Safety: incidents, evaluation health, app approval evidence;
6. Monitoring: traffic, errors, latency, spend, jobs, alerts;
7. Settings: commercial/provider policy; repair under Advanced.

There is no node selector, local routing default, endpoint, token, volume, manual bootstrap, or
duplicate provider model list.

### 12.4 Catalog governance and app portfolio

Lifecycle is computed:

concept → internal preview → implementation review → safety review → accessibility review →
CX/learning review → sellable → pilot → generally available → suspended → retired

Non-graduated apps are inactive and runtime-blocked even when a URL is guessed. App count is
not a KPI. Every public app has three meaningful scenarios, product-owned copy/assets,
capability and honest fallback, data/safety contract, accessible mobile behavior, metrics,
support path, kill switch, and signed release evidence.

Overlapping, scaffold, and low-value packages are merged or retired. Existing entitlements,
refunds, exports, sessions, and data retention are resolved before package deletion.

### 12.5 Flagships

My School at Home:

- classroom journey, not a form/dashboard;
- enter, choose desk/activity, interact, receive visual/voice feedback, finish, return to
  parent evidence;
- optimistic save with timeout/retry and immediately visible result;
- child actions, not parent-advice output.

FakeAI Trainer:

- visible modes in every theme without hover;
- authentic curated media or real generation;
- separate video health adapter;
- static bank labelled Practice mode and generationSource=curated_bank;
- visual input, explain-why feedback, accessible reward overlay.

Bedtime Story:

- visual/voice-first bounded choices; advanced controls adult-gated;
- progressive story, illustration, expressive read-aloud, captions/highlighting;
- optional video only when truly available;
- deterministic offline preview, library, large reader controls.

Every flagship is evaluated as an audience product, not merely as an API caller.

## 13. Unified learning runtime for Apps and Learn

### 13.1 LearningActivityEventV2

V1 remains compatible for two waves; V2 is the durable curriculum-aware contract:

~~~json
{
  "schemaVersion": "2.0",
  "eventId": "uuid",
  "tenantId": "tenant",
  "orgId": "org",
  "learnerId": "pseudonymous",
  "sessionId": "uuid",
  "attemptId": "uuid",
  "courseId": "ai-foundations-v1",
  "unitId": "verify-media",
  "lessonId": "shadows-and-sources",
  "appId": "fakeai-trainer",
  "activityId": "video-forensics-1",
  "skillIds": ["media.shadow-consistency"],
  "objectiveIds": ["verify-with-two-signals"],
  "outcome": "completed",
  "activeSeconds": 92,
  "wallSeconds": 124,
  "xpDelta": 50,
  "generationSource": "ai",
  "evidence": {
    "rubricId": "rubric-v3",
    "score": 2,
    "evaluator": "rule",
    "confidence": 0.82,
    "artifactRef": "opaque"
  },
  "policyVersions": {
    "curriculum": "1.3",
    "safety": "4.1",
    "consent": "learning-2.0"
  },
  "occurredAt": "ISO-8601"
}
~~~

Rules:

- server derives tenant, organization, and learner from session;
- no name, email, location, raw prompt/transcript/media, or biometric data;
- unique tenantId/eventId for the full retained lifetime, not merely 24 hours;
- duplicate POST returns the original result and never duplicates XP/evidence;
- server-authoritative XP, streak, mastery, and daily boundary;
- active time uses visibility/idle heartbeats and is bounded by wall time plus clock tolerance;
- events are immutable; correction supersedes;
- AI/cached/curated_bank/human provenance is explicit;
- aggregates include source range, algorithm/rubric version, computedAt, and state;
- consent/purpose is enforced at ingestion, not only in the UI;
- offline/multi-tab retry is idempotent.

During the two-wave migration, legacy static_bank is accepted and normalized to curated_bank.
New producers emit curated_bank only; projections and parent copy treat both as the same honest
Practice/offline source. Compatibility tests cover V1, the alias, and V2 before the alias is
retired.

### 13.2 Learning truth

XP, streaks, and badges motivate; they are not proof. Parent/teacher evidence leads with:

- objective and context;
- artifact/observed behavior;
- demonstrated skill and misconception;
- rubric, evaluator, confidence, provenance;
- human note where appropriate;
- recommended next action.

Mastery is a rebuildable projection from immutable evidence. BKT is one explainable input,
not an unquestionable score. Human override is attributed and preserves the original.

## 14. Datasquiz Learn: curriculum-led AI education with daily human connection

### 14.1 Product promise and non-goals

Learn has two explicit offers: Self-Paced supplies curriculum, labs, reflection and evidence;
Guided adds the staffed Human Studio promise. Their checkout, Today view, schedule and success
metrics must never blur that difference.

Guided-plan promise:

> A safe, evidence-led Guided learning day: a learner follows a clear path, learns through curated
> AI app labs, meets a real vetted human facilitator, builds a portfolio, and gives
> parents/educators understandable evidence of progress.

Learn Guided is:

1. a learning path: curriculum, objectives, practice, projects, evidence and progression;
2. a virtual classroom: a visual, age-adaptive home that orchestrates app labs;
3. a Human Studio: scheduled, safeguarded, small-group real-human interaction on every guided
   curriculum day.

Learn is not a generic LMS skin, open child chatbot, renamed marketplace, AI avatar presented
as human, automated high-stakes grader, public leaderboard, or fifth copy of identity,
billing, routing, or app state.

### 14.2 Surfaces

Learner:

- Today: one goal, resume state, next activity, Human Studio time;
- Classroom: visual desk/project board/AI coach/human-room door;
- App Labs: only entitled, age-safe, curriculum-approved tools;
- Projects: authentic multi-session work;
- Portfolio: artifacts and reflection, private by default;
- My Progress: skills and next step, not a wall of XP.

Parent:

- Family;
- Curriculum;
- Schedule and attendance;
- Learning evidence/portfolio;
- Safety and privacy;
- Subscription and support.

Educator/facilitator:

- today’s sessions and lesson plans;
- cohorts/rosters and accommodations;
- assignments and learner signals;
- evidence review and formative notes;
- attendance, make-up and escalation;
- restricted safety workflows according to role.

School/program admin:

- organization/site/term/class/cohort;
- staff eligibility and role;
- roster/seat/SSO;
- policy and data agreement;
- reporting and support.

### 14.3 Versioned learner bands

Publish LearnerBandTaxonomyV1 and map all legacy labels at ingestion:

| Band | Initial age guide | Experience contract |
|---|---:|---|
| foundation | 5–7 | one choice/screen, 48 px targets, icon + spoken instruction, bounded input, short co-use labs |
| explorer | 8–10 | visual scenarios, bounded voice/text, concrete explain-why feedback |
| builder | 11–13 | projects, source comparison, explicit uncertainty, growing agency |
| creator | 14–17 | authentic briefs, deeper dialogue, portfolio critique, transparent limits |

Launch starts with a narrower explorer cohort around ages 8–10. Foundation, builder, and
older-teen
expansion are separate release decisions. Ages four and below are not silently included by a
legacy default. Age is not a diagnosis; accessibility preferences adjust interaction without
changing the legal age record.

### 14.4 Curriculum contract

Initial strands:

1. what AI is and is not; human and machine roles;
2. asking, prompting, iterating, and giving feedback;
3. verification, sources, hallucination, deepfakes, and uncertainty;
4. text, image, voice, and video creation with provenance;
5. data, privacy, consent, and digital footprint;
6. bias, fairness, representation, and accessibility;
7. safe/responsible use and when to ask a human;
8. building simple AI-assisted systems and evaluating them;
9. collaborative capstone and portfolio explanation.

Every course/unit/lesson/activity declares:

- versioned skill, sub-skill, objective, prerequisite, and misconception IDs;
- observable success evidence;
- learner band, duration, adult involvement, and accommodations;
- mini-lesson, app lab, project/reflection, and Human Studio purpose;
- evidence rubric and mastery rule;
- permitted capabilities/models/tools/retrieval and offline path;
- content sources, licenses, generated-media provenance, and review date;
- safety/moderation profile and adversarial evaluation set;
- facilitator plan, prompts, intervention, and make-up path.

Daily guided loop, tuned by band:

1. welcome and goal;
2. short human- or curriculum-guided model/example;
3. AI App Lab practice;
4. create/explain evidence;
5. Human Studio small-group interaction;
6. reflection and next step.

Use worked examples, retrieval/spaced practice, gradual release, formative feedback, project
work, and transfer tasks. Mastery requires rubric evidence in more than one context.

### 14.5 Human Studio

The Human Studio is a domain object and staffed service, not a video link.

LiveLearningSessionV1 includes session, organization/class/cohort, lesson/objective, band,
start/end/time zone, facilitator assignment, safeguarding policy version, capacity, provider
reference, recording policy, state, attendance, contribution, make-up, and incident
references.

Safety default for closed alpha, subject to safeguarding/legal approval:

- fixed age-band cohorts; small groups rather than unscheduled one-to-one;
- verified roster, waiting room, short-lived one-use join token;
- no child/adult direct messages, contact exchange, or off-platform links;
- unrestricted chat, file sharing, breakout rooms, and learner screen share off by default;
- visible distinction between AI coach and Human facilitator;
- learner leave/report; facilitator mute/remove/escalate;
- raw audio/video recording off by default;
- captions processed ephemerally unless policy/consent allows storage;
- approved adult-coverage and guardian co-presence rules by band/jurisdiction;
- provider outage, facilitator no-show, learner late join, substitute, cancellation, and
  make-up workflows;
- a missed human session is labelled missed/rescheduled, never replaced by an AI claim.

The media provider is behind an adapter:

- createRoom;
- issueJoinToken;
- endRoom;
- health;
- webhook/event validation.

Canonical schedule, roster, attendance, safety, and evidence remain in Apps PostgreSQL.
Provider credentials and raw room URLs remain server-side.

Human operations are part of “done”:

- identity/background/reference checks appropriate to jurisdiction;
- safeguarding, curriculum, accessibility, and platform training;
- eligibility by band, language, region, and time zone;
- availability, substitutes, capacity, no-show and escalation policy;
- observation, calibration, feedback boundaries, recertification;
- on-call safeguarding and mandatory-reporting decision process;
- workforce wellbeing, quality and unit-economics monitoring without child surveillance.

Facilitator eligibility is machine-enforced. Records include required check type and
jurisdiction, verifiedAt, expiresAt, suspendedAt, training/curriculum/safeguarding versions,
band/language eligibility, and recertification. Room-token issuance and room continuation fail
when required coverage is expired, suspended, absent, or below the approved ratio, including a
mid-session adult departure.

Human Studio has its own processing purpose covering child audio/video, peer-visible display
identity, ephemeral captions, provider/subprocessor transfer, and any exceptional recording.
Missing, withdrawn, or expired authority denies join. Provider retention/deletion appears in
the same export/delete receipt and test as platform data.

### 14.6 Learn organization and data model

Core records:

- learning_organizations: family, school, district, partner;
- sites, terms, classes, cohorts, enrollments;
- learner_profiles and guardian_relationships;
- staff_memberships, qualifications, mentor_assignments;
- curriculum_versions, skills, objectives, units, lessons, activity_definitions;
- daily_plans, assignments, attempts, evidence, educator_observations;
- learning_events, mastery_projections, portfolio_artifacts;
- live_sessions, attendance, facilitator_notes;
- consent_grants, privacy_requests, restricted safety_cases.

School and family contexts remain purpose-separated. A school enrollment does not silently
grant access to family activity; family purchase does not grant a facilitator broad household
access.

Initial API boundary inside Apps:

- /api/learn/v1/today;
- /api/learn/v1/curriculum/:courseId;
- /api/learn/v1/sessions and heartbeat/complete;
- /api/learn/v1/events;
- /api/learn/v1/progress and portfolio;
- /api/learn/v1/live-sessions and scoped join;
- parent child summary/consent/export/delete;
- educator class plan/assignment/evidence review;
- facilitator schedule/session/note;
- separately scoped safeguarding case routes.

State change and outbox event commit together. Workers build projections, notifications, and
analytics idempotently.

### 14.7 Learn app manifest and approval

LearnAppManifestV1 adds:

- learning/runtime contract versions;
- bands, prerequisites, objectives and skill IDs;
- duration, interaction modes, accessibility alternatives;
- rubric, evidence, and misconception mapping;
- required capability and labelled offline route;
- data collected and policy purposes;
- content source/license/provenance/evaluation set;
- safety profile;
- adult involvement, parent outcome, educator notes.

Lifecycle:

draft → content review → safety evaluation → accessibility review → CX review → educator pilot
→ Learn-approved → suspended/retired

Learn-approved is computed from an immutable evidence pack. A package missing a meaningful
implementation, shared runtime, server safety, evidence contract, or accessible scenario is
excluded regardless of its manifest label.

### 14.8 Learn monetization

- Family Self-Paced: curriculum, labs, portfolio, parent evidence; no daily-human promise.
- Family Guided: scheduled Human Studio on each configured guided day.
- School Pilot/School: seats, classes, teacher console, mentor capacity, reporting/support.
- Optional sponsored/scholarship seats.

Before purchase, state human-session frequency/capacity, cancellation/no-show/make-up policy,
AI limits, media/offline behavior, data use, and refund rules. No advertising, data sale,
paid mastery, pay-to-win, random paid rewards, or streak coercion.

Unit economics track AI cost/completed lesson, human minutes/learner, cohort fill, facilitator
utilization, no-show/substitution, support cost, accessibility support, gross margin, and
scholarship funding. Safety ratios are never relaxed to manufacture margin.

## 15. Epic and user-story implementation contract

Each epic must include:

1. persona/job and evidence;
2. measurable customer outcome/hypothesis;
3. happy, empty, loading, stale, offline, denied, error, recovery, and rollback states;
4. API/schema/authority and migration;
5. security/privacy/safety/accessibility/age implications;
6. unit, schema, authorization, contract, integration, browser, live-smoke, and rollback gates;
7. analytics events without secret/prompt/child-content leakage;
8. rollout cohort/flag and compatibility window;
9. human evidence where automation cannot prove comprehension, trust, pedagogy, or safety.

### 15.1 Trust, data, and platform stories

| ID and user story | Product acceptance | Automated gate |
|---|---|---|
| SEC-00: As every user, credentials disclosed in evidence cannot authorize access | rotate, incident review, sanitize history/artifacts | full-tree/history/artifact secret scan; old credential rejected |
| TRUTH-01: As an operator, green means current measured health | per-field source/freshness, no seed | stale/seed fixtures cannot render live |
| SUMMARY-01: As a tenant, summary reads truth without changing it | pure adapters and four facts | DB/filesystem spies prove zero write on GET |
| JOB-01: As a tenant, old failures do not become current deploy health | explicit health/active/history rollup | failed historical action + live runtime renders healthy-with-history |
| CAP-01: As Apps/Learn, I consume capability, not topology | capability API and independent video probe | response/DOM/source scan rejects node/host/token/path fields |
| SERIAL-01: As a public user, I receive only public product data | named allowlist DTOs | snapshot every public route; unknown/internal fields fail |
| CMD-01: As a user, every action works or is honestly gated | command registry, states, audit | route/scope/handler/UI/bridge inventories equal; click outcome tests |
| AGENT-01: As a tenant, Agents works or explains the prerequisite | preflight capability resolver | available success and structured 503; no blind container request |
| ROUTE-01: As an operator, stored routing policy changes behavior | typed strategy and route reason | mutation changes next selected eligible route deterministically |
| QUEUE-01: As a user, slow/unavailable generation has a truthful lifecycle | queue/ETA/cancel/retry/fallback | queue state-machine and provider outage browser journey |
| DATA-01: As a customer, state survives restart and replicas | PostgreSQL + transaction/outbox | two-process replay, failover, restore and file-write-denial tests |
| EVENT-01: As a service owner, retries do not duplicate effects | unique event + inbox/outbox | concurrent 100× replay produces one effect |
| PAY-01: As a buyer, one paid checkout creates one entitlement | signed positive payment and reconciliation | missing/zero/unpaid/replay/concurrency/refund tests |
| ID-01: As a user, identity and relationships define access | stable subject, MFA, RBAC+relationship | generated authorization matrix and cross-boundary attacks |
| SUPPORT-01: As a customer, support access is controlled | JIT reason/expiry/visibility/audit | expired/unapproved elevation denied; customer log exact |
| LIFE-01: As an operator, bootstrap/update/repair/wipe are workflows | idempotent API operations, rollback | disposable-host interrupt/resume/wipe/re-register rehearsal |
| SUPPLY-01: As an operator, deployed artifacts are authentic | digest/SBOM/signature/provenance | tampered/unsigned artifact refused |
| OBS-01: As an operator, a failure is detected and correlated | traces/metrics/logs/synthetics/alerts | alert fire/ack/resolve and redaction test |

### 15.2 Datasquiz AI stories

| ID and user story | Product acceptance | Automated/human gate |
|---|---|---|
| AI-BUY-01: As a buyer, I choose an outcome and understand trust/cost | brief, operating model, capacity, boundary, exact price | journey retains/resumes brief; moderated buyer comprehension |
| AI-FIRST-01: As an owner, I reach first model call without SSH | deploy/validate/key/request guided | synthetic register→pay/approve→deploy→call |
| AI-OVERVIEW-01: As an owner, I understand state in under ten seconds | four-fact DTO, no report grid | first viewport assertion, source/freshness, usability task |
| AI-SERVICE-01: As an owner, selected/runtime services are correct | selected denominator and routeable URLs only | selected 10/runtime 10; inactive URL null |
| AI-MON-01: As an owner, monitoring separates live/use/tests/history | sub-tabs, real route usage | tab journeys; platform_activity_log feeds usage |
| AI-TEAM-01: As an owner, I invite and offboard a team safely | roles, invitations, key attribution | invite/role/offboard/last-owner/scoped-key matrix |
| AI-DEV-01: As a developer, API/webhook/SDK onboarding succeeds | scoped keys, sample and observable webhook | copy/run sample, rotate/revoke, signed webhook journey |
| AI-OP-01: As fleet operator, I work an action queue | risk/capacity/deployment/customer actions | each urgent item deep-links to an executable command |
| AI-FAIL-01: As operator, degraded tells me why | shared/dedicated DQ stages, versioned failure taxonomy and failedChecksSummary | Scripts 1–4 phase fixtures, callback parsing, classified UI and secret-redaction tests |

### 15.3 Datasquiz Apps stories

| ID and user story | Product acceptance | Automated/human gate |
|---|---|---|
| APP-DISC-01: As a buyer, I discover apps without overflow or blanking | bounded shelves/grids and filters | scrollWidth ≤ clientWidth at 360/390/768/1440; autofill fixture |
| APP-LIST-01: As a parent/adult, I judge value and safety before buying | complete public listing contract | strict serializer/metadata schema and moderated comprehension |
| APP-BUY-01: As a buyer, checkout/account/library is one recoverable journey | one order/entitlement, delivery recovery | signed payment journey, email failure recovery, replay |
| APP-RETURN-01: As a customer, I resume where I stopped | profile-bound continue state | cross-device resume and wrong-profile denial |
| APP-PARENT-01: As a parent, I see evidence, spending, safety and privacy | family-first portal | exact event aggregate, export/delete/support journeys |
| APP-KID-01: As a child, I access only entitled age-safe apps | unmistakable kids mode/adult gate | guessed inactive app route denied; mode/tenant/profile matrix |
| APP-OPS-01: As an operator, I manage 1,000 apps and 500 customers | server pagination, compact audited actions | bounded response/DOM/load and destructive-action tests |
| APP-AI-01: As Apps operator, I see capability, not nodes | Text/Image/Video/Voice/fallback/freshness | ARCH/API/DOM rejects topology and gateway-info dependency |
| APP-GRAD-01: As product owner, only proven apps are public | computed lifecycle and runtime block | active app missing any evidence fails ingestion and launch |
| APP-GEN-01: As app owner, generated packages are framework-native | manifest/runtime/components/tests from template | generated app passes same strict graduation gate |
| FLAG-SCHOOL-01: As a child, School is a classroom journey | visual/voice interaction and saved visible result | three scenarios, retry/save/parent evidence |
| FLAG-FAKE-01: As a learner, FakeAI uses honest real/curated media | explain-why, provenance, accessible reward | online/queued/static-bank paths and video-probe tests |
| FLAG-STORY-01: As a learner, Story is visual, voiced, resumable | progressive pages, image/read-aloud/library | capability/offline/a11y/mobile scenarios |

### 15.4 Unified learning and Learn stories

| ID and user story | Product acceptance | Automated/human gate |
|---|---|---|
| LEARN-DAY-01: As a learner, Today gives one clear next step and human time | goal/resume/schedule, no store/admin vocabulary | band Playwright journeys and product-copy gate |
| LEARN-AGE-01: As a foundation learner, I complete without reading | spoken/icon path, one decision, large targets | voice-stub journey, axe, target/word-count plus observed research |
| LEARN-ID-01: As a learner, only my org/profile/assignment is accessible | server-derived context | forged body/query child IDs and cross-tenant/cohort tests |
| LEARN-CONSENT-01: As guardian, protected data waits for authority | pre-consent local/anonymous only | network capture and API prove zero protected write |
| LEARN-PRIV-01: As guardian, export/delete is complete | provider-aware export and purge receipt | seeded end-to-end primary/projection/object/backup test |
| LEARN-CURR-01: As educator, every activity maps to evidence | valid objective/skill/rubric/source | schema and referential integrity across curriculum/manifests |
| LEARN-EVENT-01: As learner, retry cannot duplicate reward/evidence | lifetime event idempotency | sequential/concurrent/offline replay = one result |
| LEARN-TIME-01: As parent, active time excludes hidden/idle | heartbeat and server bound | hidden tab/overnight/impossible duration tests |
| LEARN-MASTERY-01: As parent/teacher, mastery is explainable | source/rubric/version/human override | deterministic rebuild equals projection |
| LEARN-SAFE-01: As a child, AI is bounded and honest | AI identity, reviewed retrieval, server safety | band/language/modality adversarial suite; fail closed |
| LEARN-LIVE-01: As learner, only roster can enter Human Studio | scoped time-bound one-use join | provider simulator rejects wrong/expired/replayed role |
| LEARN-LIVE-02: As guardian, staffing/safeguarding policy is enforced | approved coverage before room starts | state machine blocks unsafe start/continuation |
| LEARN-COMMS-01: As child, adults/peers cannot privately contact me | no DM/contact exchange | API/DOM and adversarial chat tests |
| LEARN-INC-01: As safeguarding lead, incidents are durable and actionable | restricted race-safe case workflow | concurrent append/prune/load, scope and notification tests |
| LEARN-PARENT-01: As parent, I understand skill and next action | evidence leads; XP secondary | exact fixture aggregate plus comprehension research |
| LEARN-TEACH-01: As teacher, I plan/review only my class | roster-scoped assignment/evidence | authorization and full class journey |
| LEARN-MENTOR-01: As facilitator, I see only scheduled need | time-bound roster/material/note | before/during/after access snapshot |
| LEARN-APP-01: As curriculum owner, only approved labs appear | computed immutable evidence pack | missing runtime/safety/a11y/pedagogy blocks release |
| LEARN-A11Y-01: As disabled learner, equivalent paths complete | WCAG AA plus parity | axe, keyboard, screen-reader, zoom/reflow, research |
| LEARN-RESUME-01: As learner, interruption loses nothing | checkpoints/offline/idempotent sync | offline/reload/multitab/conflict test |
| LEARN-SCHOOL-01: As admin, roster changes are safe | validation/effective date/audit | 10k fixture import/update/remove and immediate denial |
| LEARN-HUMAN-01: As guardian, the promised interaction is real | vetted human, attendance, make-up | no-show/substitute/outage tabletop and session audit |
| LEARN-GUIDED-CAPACITY-01: As a Guided buyer, the promised human seat exists before purchase | published day has session, eligible coverage and reserved seat; oversell prevented | concurrent enrollment/capacity test; no-capacity blocks sale; missed delivery creates make-up/service-credit state |
| LEARN-EFFICACY-01: As a family/school, an approved curriculum demonstrates learning | predeclared objective and transfer measures, calibrated rubric, subgroup/accessibility review, educator approval | deterministic scoring and inter-rater fixtures plus pilot threshold evidence before school/GA |

### 15.5 Experience, release, and documentation stories

| ID and user story | Product acceptance | Automated/human gate |
|---|---|---|
| UI-01: As any user, equivalent controls behave consistently | versioned module manifest and audience shells | interface snapshots in Web/Apps/APPS |
| UI-A11Y-01: As any disabled user, core journey is operable | WCAG 2.2 AA and manual review | axe/keyboard/screen-reader/200%/reduced-motion matrix |
| UI-PERF-01: As any user, page and AI work never silently hangs | field budgets and progressive states | Lighthouse/Web Vitals, loader timeout inventory |
| TEST-01: As architect, green means all authorities passed | one fail-closed orchestrator | nested intentional failure makes parent non-zero |
| TEST-BEH-01: As user, presence tests cannot hide broken behavior | source checks paired with HTTP/browser outcomes | CI rejects unpaired ARCH-only claim |
| REL-01: As operator, production matches tested artifacts | immutable four-repo release manifest | SHA/image/schema/migration/smoke/rollback match |
| DOC-01: As contributor, one document owns each kind of truth | small canonical set | doc manifest, duplicate-live-status and link gates |
| DEPR-01: As maintainer, obsolete paths leave safely | owner/replacement/telemetry/deadline | expired deprecation or reintroduced symbol fails CI |

## 16. Test, release, and operational truth

### 16.1 Release layers

1. lint/type/static architecture and schema;
2. unit/property tests;
3. repository/data-access and authorization tests;
4. API/command/event producer-consumer contracts;
5. migration, compatibility, idempotency, concurrency, and rollback;
6. component behavior/accessibility;
7. Playwright primary and failure journeys by role/band/viewport/theme;
8. visual, performance, bundle, and public-serializer budgets;
9. safety/adversarial and privacy/export/delete tests;
10. disposable-host bootstrap/update/wipe/restore;
11. cross-host staging integration;
12. canary production and post-deploy synthetic smoke;
13. rollback and evidence capture.

Every source-includes/string-presence test is paired with a behavior, authorization, or
structured-unavailable test. All three current test surfaces—Web, Apps npm test, and APPS
package verification—plus AI tests run under one parent that preserves child exit codes.

### 16.2 Playwright foundation

One Lane H implementation supplies:

- pg-backed isolated fixtures and deterministic clocks/providers;
- page objects for B2B shop/tenant/manage, Apps shop/checkout/portal/manage, Learn roles;
- role/session/consent/payment/provider helpers;
- desktop/tablet/mobile, light/dark, 200% zoom, reduced motion;
- keyboard and accessibility integration;
- visual baseline review workflow;
- network fault, slow AI, queue, email, payment, capability, and live-room simulators.

No epic invents a private E2E harness.

### 16.3 Immutable release manifest

Each release records:

- exact four repository SHAs and dirty-state check;
- image digests, SBOM/signature/provenance;
- environment and non-secret configuration checksums;
- infrastructure/IaC revision and drift status;
- routing, safety, curriculum, consent and provider-policy versions;
- DNS/TLS certificate state and canonical-host checks;
- secret-version references and rotation timestamps, never secret values;
- API/schema/framework/command/event versions;
- migration IDs and backfill watermarks;
- test/evaluation run IDs and results;
- feature flags/cohorts;
- deployed authority SHAs;
- post-deploy synthetic evidence;
- rollback artifact and outcome.

Development in dirty production authority checkouts is not a release workflow. Move to branch/PR
review, immutable artifact promotion, canary, and automated rollback. Authority hosts verify and
run artifacts; they are not the only place source changes exist.

## 17. Ruthless simplification and deletion plan

### 17.1 Governing rule

The active repository contains only:

1. canonical product/architecture contracts;
2. operational runbooks;
3. machine-validated schemas/test contracts;
4. immutable evidence labelled by date, environment, and SHA.

Live status exists once in TODO.md and in generated release evidence. Git is the implementation
archive. “No rg match” is not deletion proof: runtime callers, deployed old assets, CI, cron,
operator scripts, customers, and external integrations must be measured.

### 17.2 Canonical documents to preserve and reduce

| Document | Sole authority after cleanup |
|---|---|
| README.md | repo purpose, quick start, canonical-document index, local verification |
| CLAUDE.md | agent/codebase guide, invariants, key files and hazards only |
| PRD.md | stable three-product and platform product/architecture truth |
| TODO.md | only live cross-repo queue |
| TESTING.md | doctrine, gate definitions, commands, no hand-maintained current counts |
| DEPLOYMENT_GUIDE.md | supported bootstrap/update/rollback/recovery; SSH break-glass |
| docs/LOOPS.md | read order, authorities, safe parallelism, verification loop |
| this master plan | remediation contract until exit; frozen as evidence afterward |

Required reduction:

- README loses duplicate architecture/lifecycle prose;
- CLAUDE loses product strategy, live issues, long test/deploy copies;
- PRD loses live counts, shipped ledgers, incident chronology, and open backlog;
- TODO keeps open work and a small recent-release index only;
- TESTING loses dated “implemented” narratives and generates suite counts;
- LOOPS loses mutable current state;
- deployment commands and credentials live only in DEPLOYMENT_GUIDE, with secret-safe examples.

### 17.3 Merge, then delete

| Current document | Canonical destination |
|---|---|
| APPS_B2C_PLAY_STORE_BRIEF.md | PRD Apps product/journey |
| AUDIENCE_UX_FRAMEWORK.md | PRD audience contract and Learn |
| B2B_B2C_SURFACE_MATRIX.md | machine surface policy + PRD summary |
| B2C_COPY_DECK.md | machine vocabulary policy + PRD voice principles |
| B2B_TEAM_SCOPE.md | PRD §11.3 B2B team (deleted 2026-06-29); discard dated UI audit |
| PORTAL_HOUSEHOLD_SCOPE.md | PRD Learn/family domain + schemas; reject file-primary target |
| PORTAL_DASHBOARD_DIGEST_SCOPE.md | PRD parent/learner evidence |
| ARCH_API_PORTAL_SCOPE.md | PRD.md §7.2 + OpenAPI/JSON Schema + §7.3/§7.4 (deleted 2026-06-29) |
| MEDIA_VIDEO_PLATFORM.md | ADR + capability/media schemas |
| USECASE_COMPOSER_REVIEW.md | PRD guided-solution contract |
| BILLING_CONTROL_PLANE_PROD.md | DEPLOYMENT_GUIDE, without token examples |
| MARKETPLACE_FRAMEWORK_CONVERGENCE.md | PRD §2.1 kernel + generated framework manifest (deleted 2026-06-29) |
| CX_AUDIT_TEMPLATE.md | docs/templates/APP_GRADUATION.md |
| docs/user-stories.csv | deleted — deduplicated requirement registry is §15 + TODO.md |

The current CSV’s mutable shipped claims must not become a fourth ledger.

### 17.4 Historical evidence

- PLATFORM_ASSESSMENT_2026-06-19.md and PLATFORM_AUDIT_2026-06-25.md: move to dated
  point-in-time evidence with inspected SHAs and supersededBy;
- PLATFORM_REBOOT_STRATEGY_2026-06-27.md: freeze as predecessor evidence after this plan is
  approved;
- CROSS_SURFACE_UX_AUDIT.md and MANAGE_CROSS_SURFACE_AUDIT.md: archived 2026-06-29 after open
  items extracted to TODO.md;
- UX_SCREEN_AUDIT_PLAN.md and UX_BACKLOG.md: delete after reconciling gates; their “all shipped”
  narratives conflict with later regressions;
- FAKEAI_SHOP_SEQUENCE.md: delete after remaining dependencies enter TODO/PRD;
- cx-audits: immutable release evidence keyed to package SHA, preferably external evidence
  storage with hash reference.

### 17.5 Delete from active Git or move to evidence/design storage

- retired MASTER_TODO pointer;
- completed generated refactor/scratch notes;
- logs, locks, generated reports and large runtime artifacts;
- raw Product Audit files after findings extraction and credential incident handling;
- User feedback PDF after a redacted digest and secure evidence/hash record;
- unreferenced binary mockups/media, moved to design asset storage where useful;
- generated SVGs if deterministic DOT rendering in CI is reliable; otherwise enforce exact
  regeneration;
- point-in-time test output and authority screenshots that lack an evidence manifest.

Legal/incident evidence is never destroyed contrary to retention obligations. It is access
controlled and removed from the active source tree.

### 17.6 Code and contract retirement — Web

| Legacy | Replacement/deletion condition |
|---|---|
| parallel STACK_ACTIONS/command switches | versioned command registry; two green releases |
| side-effecting getTenantSummary | pure adapters plus explicit reconciliation command |
| flat deploymentJobs summary | rollup plus paginated history; zero consumer reads |
| global metricsSource | per-field provenance compatibility proven |
| gateway-info topology | sanitize immediately, capability alias one wave, zero-use removal |
| direct Letta/container proxy | capability resolver and success/structured-503 journeys |
| local legacy bridge paths | call graph + 30-day runtime zero use + clean-host rehearsal |
| deployment callback handlers in assembler | extracted module with callback/replay parity |
| 18k-line all-surface app.js | route chunks, browser/bundle/caching parity, rollback asset |
| duplicate/dead manage panels | command inventory and deep-link journeys prove no lost action |
| package/service aliases | instrument/redirect, customer migration, then 410/remove |
| public detailed readiness | public allowlist plus authenticated operator diagnostic |

### 17.7 Code and contract retirement — Apps

| Legacy | Replacement/deletion condition |
|---|---|
| store.json mutable authority | PostgreSQL parity, two-replica/restore/rollback, two waves |
| file/PG dual write | transactional PG + outbox, 30-day file fallback zero use |
| synchronous readStore/pruning | no repository/test dependency after file retirement |
| APP_API_ROUTE_MAP/APP_RESPONSE_KEYS | canonical redirect, 30-day zero use, 410, remove |
| Apps-local node/routing/default fields | capability/Web authority and migrated consumers |
| gateway-info client | capability endpoint and offline journeys |
| bootstrap token/manual repair primary UI | remove immediately; Web scoped command replaces |
| local provider/model inventories | canonical provider schema; secrets server-side |
| unbounded endpoints/cards | hard pagination maxima and migrated callers |
| inline-HTML generated apps | framework-native package generator |
| stale bootstrap/patch scripts | no calls + two disposable-host bootstraps |
| public raw catalog rows | ProductListingPublicV1 serializer |

### 17.8 Code and contract retirement — APPS

| Legacy | Replacement/deletion condition |
|---|---|
| scaffold apps shown as graduated | unlist/runtime-block immediately |
| scaffold-only packages | implement, merge, or retire after entitlement/data review |
| multiple implicit DatasquizAppFrame fragments | one versioned entry point, two-wave wrapper |
| undeclared shared-runtime load order | explicit dependency manifest and all-app test |
| per-app session/XP stores | shared server-authoritative runtime |
| duplicate shell/style/native controls | remove per app after visual/DOM/a11y scenarios |
| static media banks | preserve as honest curated_bank fallback |
| unused packages | 90 days unlisted, zero entitlement/session, policy obligations resolved |

### 17.9 Code and contract retirement — AI

| Legacy | Replacement/deletion condition |
|---|---|
| independent buildCommand switch | generated manifest/startup validation |
| unsupported/untested job types | implement or remove emitter; end-to-end dispatch |
| public/raw bridge listener | private authenticated path and external refusal proof |
| 5.5k–6k-line scripts | staged modules; wrapper until two disposable-host rehearsals |
| Script 2/3 overlap | one configuration owner; fresh/resume/rerun parity |
| missing dedicated phase events | explicit structured stages and callback tests |
| recurring SSH operations | API command/audit/rollback; SSH break-glass only |
| unvalidated shell-sourced config | structured validated config and injection tests |

### 17.10 Deprecation policy

| Class | Minimum |
|---|---|
| active security exposure | disable/sanitize immediately; no compatibility grace |
| internal API | two release waves and 30 days with use telemetry |
| topology-leaking endpoint | sanitize now; alias at most one wave |
| customer/public API | 90 days or contract notice, guide/outreach/compatibility |
| framework module | semantic version and two-wave adapter |
| database shape | expand/backfill/reconcile/cutover/two waves/contract |
| script/CLI | warning wrapper 30 days plus two clean-host rehearsals |
| public app | unlist unsafe now; delete after 90 days and obligations clear |

### 17.11 Mandatory deletion workflow

1. register in deprecations.yaml with owner, replacement, consumers, date, rollback;
2. instrument privacy-safe use;
3. inventory source/runtime/CI/cron/deployed/external callers;
4. ship replacement/adapter;
5. migrate consumers;
6. observe the required zero-use window;
7. rehearse removal and rollback;
8. canary production;
9. verify error/support signals;
10. delete code, docs, config, schema, and preservation-only tests;
11. close with generated evidence.

Anti-drift gates:

- DOCS-MANIFEST-01: every doc declares class, owner, authority and status semantics;
- DOCS-CANONICAL-01: only the canonical set may claim current truth;
- DOCS-LIVE-STATE-01: historical/template docs cannot contain mutable current ledgers;
- DOCS-TODO-UNIQUE-01: open IDs occur once;
- DOCS-SECRET-01: Markdown/CSV/JSON/SVG/PDF/history/generated artifacts scanned;
- DOCS-GENERATED-01: logs/reports/scratch notes cannot be tracked;
- DOCS-LINK-01: every local file link and section anchor resolves after merge/deletion;
- DOCS-EVIDENCE-01: historical evidence declares date, environment, inspected SHAs/tree state,
  immutable hash and supersededBy;
- DOCS-DIAGRAM-01: DOT renders and any committed SVG exactly matches regeneration;
- TEST-LEDGER-01: counts generated from authority runs;
- CONTRACT-COMPAT-01: unversioned breaking schemas/interfaces fail;
- DEPRECATION-REGISTRY-01: expired entries fail;
- LEGACY-ZERO-USE-01: removal PR attaches consumer and zero-use evidence;
- LEGACY-SYMBOL-01: removed symbols/fields/routes cannot reappear;
- SURFACE-VOCAB-01: host policy rejects topology and wrong-audience language.

## 18. SLOs, product measures, and guardrails

### 18.1 Initial service objectives

Targets are pilot objectives to validate and revise with field data. Each SLO definition must
name its SLI numerator/denominator, telemetry source, rolling window, minimum traffic/sample,
allowed exclusions, owner, alert and error-budget breach action. Maintenance is excluded only
when customer contracts and status communication say so.

| Area | Target |
|---|---|
| public shop and Learn shell availability | 99.9% monthly |
| checkout and entitlement writes | 99.95% |
| AI gateway text route success | 99.5% pilot; 99.9% after hardening |
| acknowledged critical ledgers: payment, entitlement, consent, safety and learning source events | RPO 0 within the declared regional failure model; acknowledge only after durable replicated commit |
| parent projection freshness | <60 s after accepted event |
| live-class successful join | ≥99%; p95 <5 s |
| Guided approved staffing coverage | 100% before sale and session start |
| Guided session start on time | ≥98%; missed session enters substitute/make-up workflow |
| facilitator no-show without substitute/make-up | <0.5% guided days |
| Guided make-up completion | within the published service window |
| parent notification for material session failure | within the published support window |
| rebuildable projections, cache and operational telemetry | RPO ≤5 min |
| critical service recovery | RTO ≤60 min |
| P0 safety acknowledgement | <5 min while service is operating |
| P1 platform incident acknowledgement | <15 min |
| backup restore rehearsal | quarterly |
| platform rollback rehearsal | every platform release class |

Error budgets have named product/SRE owners. Exhausted budget pauses affected product rollout,
not unrelated safe work.

### 18.2 Product outcome metrics

B2B:

- qualified visit → completed solution brief;
- brief → verified account/approved order;
- approval → deployment start/success;
- p50/p95 deployment and time to first model call;
- deploy success without manual SSH;
- team invite and first collaborative task;
- 7/30-day active tenant;
- cost/gross margin per plan/tenant/node;
- support contacts and recovery time.

Apps:

- listing → meaningful preview → purchase;
- purchase → account/library → first completed task;
- first-value time, 7/30-day return, continue usage;
- refund/cancel and reason;
- parent safety/value comprehension;
- catalog graduation lead time and suspension rate;
- operator resolution time.

Learn:

- enrollment → authority/roster → first evidence-bearing activity;
- Self-Paced meaningful day: instruction + practice + reflection;
- Guided fulfilled day: instruction + practice + reflection + attended Human Studio, or a
  separately tracked completed human-led make-up;
- Human Studio attendance, start-on-time, make-up, no-show/substitute;
- skill evidence across contexts and transfer-task success;
- learner agency/enjoyment and parent/educator trust;
- portfolio completion and human-feedback latency;
- accessibility completion parity;
- safety incident rate, false-positive/negative review, acknowledgement/resolution;
- AI and human cost per completed learning day, cohort fill and facilitator utilization.

Guardrails:

- do not optimize screen time, prompt volume, app count, XP, or streak length alone;
- monitor unsafe-output, fallback, queue abandonment, accessibility disparity, support burden,
  manipulative behavior, privacy requests, and educator workload;
- release decisions combine product outcomes and guardrails.

### 18.3 Research and efficacy decision gates

Each moderated/product/learning gate is preregistered with:

- decision question and accountable product/education/safeguarding owner;
- target persona/band, recruitment method, sample minimum and relevant subgroup coverage;
- tasks, rubric, success threshold, safety stop rule and unacceptable failure;
- accessibility accommodations and completion-parity analysis;
- qualitative coding and quantitative limitations;
- explicit ship, revise, narrow, or stop rule.

Curriculum efficacy requires predeclared objective and transfer-task measures, rubric
calibration/inter-rater review, subgroup/accessibility analysis, educator approval and a pilot
threshold appropriate to the release stage. It does not infer learning from time, XP, model
scores, or enjoyment alone.

## 19. Delivery program

### 19.1 Parallel lanes

| Lane | Primary write set | First deliverable |
|---|---|---|
| A Product/journeys | PRD, research, service blueprints | approved B2B/B2C/Learn journey contracts |
| B Identity/security | Web/Apps auth and scopes | subject/relationship model and authorization matrix |
| C Durable data/commerce | Apps PostgreSQL, outbox, payment | signed exactly-once payment and PG cutover slice |
| D Truth/commands | Web repository/routes, AI bridge | pure summary, rollup, registry |
| E Capability/routing | Web gateway, Apps adapter, AI health | public CapabilityDTOv1 and routing behavior |
| F Shared experience | Web framework, Apps/APPS consumers | module manifest and core controls |
| G B2B product | Web shop/tenant/manage | first-value and four-fact workspace |
| H Apps product | Apps shop/portal/manage | public serializer and bounded marketplace |
| I Learning runtime | Apps learner APIs, APPS runtime | event V2/idempotency/evidence |
| J Learn product | Apps Learn domain/shell | Today/curriculum/parent alpha |
| K Human Studio/safety | Learn live adapter/ops/cases | provider simulator and safeguarded session |
| L SRE/release/docs | all repos, CI, runbooks | one fail-closed release manifest pipeline |

Agents or teams work in parallel only on disjoint files/contracts. Cross-repo schemas,
authorization, migrations, release manifest, and shared aggregators integrate sequentially
through named owners.

### 19.2 Waves and gates

#### Wave −1 — contain and restore evidence (weeks 0–4)

Engineering continues safe isolated work, but affected production claims/releases remain
blocked.

- rotate/redact audit credentials and close SEC-00 incident actions;
- fix targeted Apps regressions and make all authority suites one fail-closed run;
- contain the quota check/increment race, make dual-write failure visible/retriable, remove
  paid-but-not-delivered ambiguity, and bound synchronous store risk while PostgreSQL migration
  proceeds; concurrency and delivery-failure regressions are mandatory;
- public catalog/readiness allowlist serializers;
- signed payment trust plus operator live configuration;
- bridge external isolation evidence and deployment log canary;
- privacy consent/export/delete/backup/safety gaps block child pilot;
- TLS wildcard blocks tenant-host production;
- GPU blocks video-online claims, not unrelated development;
- record clean SHAs or freeze dirty authority worktrees and move to artifact promotion.

Exit: zero known P0 exposure, one credible release result, and every remaining blocker named
with evidence.

#### Wave 0 — product and architecture decisions (weeks 1–6, parallel with containment)

- product promises, anti-goals, personas, pricing hypotheses and journey owners;
- identity, domain, hostname, commerce, Learn deployment, live-provider, recording,
  jurisdiction/age, data-residency ADRs;
- data inventory, threat models, DPIA/safeguarding design;
- user research prototypes;
- schemas for capability, command, sourced metric, events, curriculum and release manifest;
- deprecation and documentation registry.

Exit: decisions are versioned, contradictory docs no longer guide implementation, and no
critical trust boundary is ownerless.

#### Wave 1 — trusted platform foundation (weeks 5–12)

- identity/relationship foundation and B2B teams;
- Apps PostgreSQL/outbox first authoritative slices;
- pure summary/job rollup and command registry;
- capability endpoint, gateway-info sanitization, routing semantics;
- public serializers;
- OpenTelemetry/redaction/alerts;
- Playwright/provider simulator/release manifest foundation;
- shared component manifest and route bundle extraction.

Exit: contracts work across current/previous versions, affected data is durable, and release
evidence is reproducible.

#### Wave 2 — product surfaces and commerce (weeks 11–20)

- outcome-led B2B purchase and first-call journey;
- tenant workspace and operator queue;
- Apps marketplace/listing/checkout/family portal;
- Apps operator control centre;
- strict app lifecycle and generated-app template;
- payment/refund/reconciliation;
- customer/tenant support timeline.

Exit: moderated users in each adult persona complete primary and recovery journeys without SSH
or developer intervention; core accessibility/performance gates pass.

#### Wave 3 — unified learning and flagships (weeks 19–30)

- durable event/evidence/mastery/session runtime;
- consent at ingestion, privacy and safety operations;
- School, FakeAI, and Bedtime graduate;
- parent evidence and child mode;
- Learn curriculum/Today/classroom/portfolio alpha;
- age/accessibility research.

Exit: one learner path across at least two labs produces exact explainable evidence; no public
child launch.

#### Wave 4 — Human Studio and closed Learn family alpha (weeks 27–40)

- facilitator workforce, scheduling, provider adapter, room safety, attendance/make-up;
- three coherent curriculum units;
- parent schedule/consent/evidence;
- safeguarding tabletop and live operations;
- closed cohort research.

Exit: full guided learning days with real human sessions operate safely and repeatably;
education, privacy, security, safeguarding, accessibility, support, and operations approve.

#### Wave 5 — school pilot and scale (weeks 37–48)

- organization/roster/term/seat/teacher workflows;
- mentor capacity across time zones;
- full segment pilot, support and continuity drills;
- multi-replica/data failover/cost/load hardening;
- HIGH/GPU capacity according to product tier.

Exit: a controlled school/family pilot meets learning, safety, reliability, support, and unit
economics for a meaningful term segment.

#### Wave 6 — governed expansion (months 12+)

- curriculum/app authoring factory;
- locale/jurisdiction expansion;
- SSO/SCIM/standards integrations;
- additional apps only through computed graduation;
- general availability only by evidence and error budget.

### 19.3 Staffing reality

A credible one-year program needs accountable product leadership for AI, Apps, and Learn;
platform architecture; product design/research/accessibility; backend, frontend, AI/routing,
SRE and SDET capacity; security/privacy engineering; curriculum/learning design;
safeguarding/legal specialists; and facilitator operations.

An indicative adequately staffed team is 14+ dedicated engineers plus the non-engineering
specialists above. With fewer people, retain the gates and extend the schedule. Do not trade
away identity, privacy, safety, durability, accessibility, or release integrity to preserve a
date.

### 19.4 Governance

- one DRI per journey, service/domain, schema, SLO and migration;
- architecture/data/security review for cross-boundary changes;
- product/learning/safety review with real research evidence;
- error-budget and risk review;
- ADR for every material authority/contract decision;
- one tested commit/release slice at a time;
- no “shipped” before CI, staging, production SHA and live behavior evidence;
- TODO is the only live queue; generated release evidence proves state.

## 20. Immediate execution order and current backlog reconciliation

### 20.1 First 72 hours

1. Treat the plaintext audit credentials as an incident; rotate, scan, preserve restricted
   evidence, sanitize.
2. Freeze production claims for child learning, live payment, GPU video, and strict catalog
   graduation until their specific evidence passes.
3. Add public allowlist serializers to catalog and readiness; remove topology/build/storage
   fields from unauthenticated responses.
4. Fix DOCS-GATE-TRUTH-01 so any nested failure is non-zero and include Apps npm test.
5. Fix the targeted Apps regressions: learning evaluator, category filter, PRD ownership
   reference, and npm-audit harness.
6. Record exact clean/dirty state and deployed SHA on all authorities; stop presenting an older
   TODO count as current.
7. Decide owners and dates for Stripe secrets/webhook, TLS wildcard, ai2, bridge SG evidence,
   and HIGH tier.

### 20.2 Days 4–14

1. Split getTenantSummary reads from reconciliation writes.
2. Implement deployment rollup and per-field provenance using real routing events.
3. Ship ProductListingPublicV1 and public health DTO tests.
4. Ship CapabilityDTOv1; sanitize/deprecate gateway-info; update Apps consumer.
5. Establish the command manifest and test every emitted bridge job.
6. Gate Letta/Agents before proxy.
7. Add Playwright foundation, provider/fault simulators, and immutable release manifest draft.
8. Lock non-graduated apps out of public catalog/runtime.
9. Produce identity, Apps PG cutover, Learn, hostname and Human Studio ADRs.

### 20.3 Days 15–30

1. Move first Apps authority slices—payment event claim, orders/entitlements, sessions—to
   transactional PostgreSQL/outbox.
2. Build B2B organization/member identity foundation.
3. Publish framework manifest plus command-button, capability-card, directory-table and
   provenance components.
4. Extract route-specific Web/Apps bundles and stop adding to the monoliths.
5. Prototype and research B2B first-call, Apps purchase/library, and Learn Today/Human Studio
   journeys.
6. Define LearningActivityEventV2, curriculum schemas, safety evaluation and consent-ingestion
   tests in fixtures; do not persist live child data before eligibility.
7. Execute external bridge isolation, payment, TLS and GPU operator tracks.
8. Reconcile documents into the canonical set and register every planned deletion.

### 20.4 Existing backlog coverage

| Existing item/finding | Owned here |
|---|---|
| SEC-PAYMENT-TRUST-02 / LIVE-01 / DURABLE-01 | §8.2, PAY-01, Waves −1/1 |
| DOCS-GATE-TRUTH-01 | TEST-01, §16 |
| SEC-DEPLOY-LOG-01 | §9.1, SEC-00/SUPPLY-01 |
| SEC-SUPPLY-CHAIN-01 | SUPPLY-01 |
| PRIV-CONSENT/DELETE/EXPORT | §9.2, LEARN-CONSENT/PRIV |
| LEARN-SAFETY-EVAL-01 | §9.3, LEARN-SAFE/INC |
| APP-GRADUATION-03 | §12.4, APP-GRAD/LEARN-APP |
| AI-MSG-ROUNDTRIP-01 | AI-DEV/AGENT plus a knowledge-grounded trace journey before claim |
| MEDIA-VIDEO-01 | CAP-01, QUEUE-01, FLAG-FAKE/STORY |
| SEC-BRIDGE-PRIVATE-01 | §9.1, Wave −1 |
| TLS-WILDCARD-01 | affected tenant/live release gate |
| FC-06/BOOT-AI2/AI-WIPE | GPU/video and pilot-capacity release gate |
| DEPLOY-01 HIGH tier | capacity ADR and scale gate |
| GAMIFY-MINIGAME-01 | remains deferred until learning evidence and flagships graduate |
| MANAGE-SHELL-02 / MANAGE-RBAC-02 | separate compositions, shared identity/switcher; RBAC ADR |
| IDEA-BACKLOG-GRADUATION-01 | computed portfolio review: graduate, merge, retire |
| quota race / dual-write / email atomicity / sync readStore | DATA-01/PAY-01 PG cutover; containment tests immediately |
| untested learner/BKT/consent/payment/media modules | critical module behavior coverage before child/commerce release |
| per-app missing activity adapters | educational app runtime/graduation gate |
| DOM null-reference discipline | route component extraction plus browser/DOM tests |
| incident append/prune race | transactional safety case store |
| deployment callbacks in assembler | route extraction with replay parity |
| monolithic Web/Apps UI bundles | route-split Wave 1 and bundle budgets |
| legacy app routes/response maps | deprecation registry and zero-use removal |
| store growth and file/PG ambiguity | PostgreSQL authority and file retirement |
| missing observability | OBS-01 and §18 |
| OpenMontage fallback/monitoring/cache/manifest gaps | independent video adapter, queue/provenance/graduation |
| scaffold apps and duplicate app frames | strict unlist, one runtime entry, portfolio retirement |
| 5.5k–6k line AI scripts / Script 2–3 overlap | staged module decomposition and clean-host rehearsals |
| DQ stage and failed check gaps | AI-FAIL-01 |
| public catalog/readiness implementation leakage | SERIAL-01 immediate |
| static/caller-controlled operator identity | ID-01 immediate architecture risk |
| dirty authority-host development | immutable promotion REL-01 |

## 21. Decisions that leadership must make

Recommended defaults are stated so engineering does not drift while waiting.

| Decision | Recommendation | Deadline/gate |
|---|---|---|
| Public app eligibility | inactive and runtime-blocked until computed graduation | immediate |
| Learn deployment | bounded module/service in Apps with separate schema/API/artifact; extract only on evidence | Wave 0 ADR |
| Operator experience | distinct Web fleet and Apps marketplace compositions; shared identity/behavior and role switcher | before UI Wave 2 |
| Identity provider | one standards-based issuer and stable subject model | before identity build |
| Commercial authority | Web B2B, Apps B2C, immutable shared events | before PG schemas |
| Hostnames | choose canonical .com/.net customer and tenant policy, redirects/certificates | before TLS/email rollout |
| Learn launch | closed explorer cohort around ages 8–10 in named jurisdiction first | before research/data collection |
| Daily human promise | sell only Guided plans with funded facilitator capacity; Self-Paced says no daily human | before pricing |
| Classroom provider | provider adapter after privacy/security/accessibility/DPA evaluation; do not build media stack first | Wave 0 |
| Recording | off by default; purpose-specific exception only | before any live child room |
| Safeguarding ratios | board/counsel-approved by band/jurisdiction; conservative closed-alpha default | before Human Studio |
| AI placement/grading | formative/advisory only at launch; no consequential automated decisions | immediate |
| ai2 vs HIGH | ai2 may support limited pilot if measured; HIGH required when tier/SLO/capacity evidence says so | before video/pilot claim |
| Queue copy | honest wait with ETA/cancel/make-up; disable when no safe completion path | before flagship |
| Use Case Generator | fix framework contract and make it B2B guided solution architect; otherwise remove public claim | Wave −1 |
| Data residency/retention | explicit market commitments approved by counsel and operations | before customer contract |
| SLO ownership | named DRI and error budget for every critical journey | Wave 0 |

## 22. Risk register

| Risk | Likelihood | Impact | Mitigation and tripwire |
|---|---:|---:|---|
| credential audit artifact was accessed | unknown | critical | rotate/scan/log review/incident; old token use alert |
| file-backed Apps state corrupts payment/learning | high | critical | PG/outbox cutover; mismatch/replay/restore gate |
| identity remains static/shared/caller-selectable | high | critical | central subjects, MFA, generated authorization matrix |
| child processing starts before policy eligibility | medium | critical | ingestion gate; no live family registration |
| public serializers leak topology/build/secret data | high now | high | allowlist DTO snapshot on every public route |
| GPU remains unavailable | medium | high for media | video=false, queue/provider policy, capacity commitment |
| Stripe/TLS operator work slips | high | high | blocks only affected production; named owner/date |
| human facilitator supply/unit economics fail | medium | very high for Guided Learn | cohort pilot, capacity model, honest Self-Paced offer |
| unsafe adult-child interaction | low if gated | critical | roster tokens, no DM, coverage, tabletop/on-call |
| curriculum becomes an app playlist | high | high | objective/evidence/Human Studio manifest gates |
| rewards optimize compulsion instead of learning | medium | high | XP secondary, wellbeing/return guardrails, no paid rewards |
| AI evidence is treated as authoritative grading | medium | high/legal | formative-only, provenance/confidence/human override |
| accessibility is automated-only | high | high | manual/research completion parity release evidence |
| contract proliferation creates new drift | medium | high | owner/version/consumer/deprecation registry |
| schema migration breaks running instances | medium | very high | expand/backfill/cutover/two-wave/rollback/restore |
| direct host edits diverge from Git/release | high now | high | clean worktrees, immutable promotion and manifest |
| test count creates false confidence | high now | high | inspected behavior coverage and one fail-closed parent |
| app deletion breaks entitlements/data | medium | high | unlist first, 90-day/obligation/zero-use process |
| under-staffing weakens gates | high | critical | extend schedule/scope order, never waive safety/trust |
| observability captures child content | medium | critical | data classification/redaction tests and sampled safe fields |
| provider outage breaks live curriculum day | medium | high | provider abstraction, human make-up, offline lesson |
| support cannot explain cross-product state | medium | high | journeyId, shared timeline and correlation |

## 23. Expert-feedback traceability

| Feedback item | Accepted product resolution | Contract/gate |
|---|---|---|
| B2B front page is heavy and misleading | four-fact tenant view; operator action queue | SUMMARY-01, AI-OVERVIEW/OP |
| 10/25 healthy is false | selected/runtime source adapter | AI-SERVICE-01 |
| historical failed ai3 action poisons current state | deploy health/active/history rollup | JOB-01 |
| metrics/quota hang or look seeded | real route/billing telemetry, provenance, timeout | TRUTH-01, UI-PERF |
| deployment report dominates | Automated tests sub-tab, diagnostic expansion | AI-MON-01 |
| Agents is broken and untested | capability preflight or unavailable state | AGENT-01 |
| Custom AI/labels/states inconsistent | shared semantic components and surface policy | UI-01 |
| B2B manage is a scroll of infrastructure | decision queue and progressive topology | AI-OP-01 |
| Apps manage exposes node/routing/bootstrap internals | capability-only AI Service; advanced Web owns topology | CAP/SERIAL/APP-AI |
| wrong/stale linked node | remove local node/default copy | CAP-01, ROUTE-01 |
| no heartbeat/online-vs-fallback clarity | sourced capability/fallback/freshness | CAP-01 |
| customer cards lack wipe/reset/support actions | paginated directory with registered audited commands | APP-OPS/CMD |
| app/customer lists cannot scale | server pagination and bounded DOM | APP-OPS |
| shop carousel overflows | bounded shelves/grid and viewport gate | APP-DISC |
| free search/autofill breaks listing | filter-first, controlled optional search | APP-DISC |
| app previews/navigation are decorative | command/navigation inventory | CMD-01, APP-LIST |
| My School is a form/result, save is poor | classroom journey and optimistic/retry save | FLAG-SCHOOL |
| FakeAI hover hides choices | visible modes and visual contract | FLAG-FAKE/UI |
| fake circles/static video misrepresent AI | real or labelled curated bank, independent video health | FLAG-FAKE/CAP |
| raw file/text inputs are not child-friendly | shared visual input and age shell | FLAG-FAKE/UI-A11Y |
| XP appears below fold with no delight | accessible immediate celebration | learning/UI component gate |
| Bedtime is text-only/inconsistent | visual/voice reader and honest media fallback | FLAG-STORY |
| robotic voice/120-second silence | reviewed voices, streaming/queue/progress budgets | UI-PERF/FLAG |
| family portal is tenant admin | library/children/progress/discover/settings | APP-PARENT/KID |
| apps are isolated and XP is fragmented | durable shared sessions/events/evidence | LEARN-EVENT/MASTERY |
| OpenMontage availability is inferred incorrectly | separate media-video adapter | CAP-01 |
| static fallback claims AI provenance | generationSource and Practice label | LEARN-EVENT/FLAG |
| unfinished apps appear public | inactive computed graduation | APP-GRAD/LEARN-APP |
| generated apps bypass framework | framework-native generator | APP-GEN |
| tests prove strings/routes, not outcomes | pair ARCH with HTTP/browser/live result | TEST-BEH |
| nested verifier reports PASS after FAIL | fail-closed orchestration | TEST-01 |
| privacy/export/delete/safety incomplete | child pilot hard gate | LEARN-CONSENT/PRIV/SAFE |
| payment is unsigned/non-durable | signed exactly-once ledger | PAY-01 |
| wildcard TLS/GPU unavailable | dependency-specific production gates | Wave −1 |
| shared kernel is mostly CSS | identity/data/commands/events/UI/release kernel | §§6–10, 16 |
| one generic shell serves conflicting audiences | three products and audience compositions | §§3–4 |
| no product lens or recurring outcome | promises, first value, journeys and product metrics | §§0, 3, 5, 18 |
| no coherent curriculum/human relationship | Learn path + Human Studio | §14 |
| too many stale documents and plans | canonical set, merge/archive/delete gates | §17 |

## 24. Definition of done and final exit criteria

### 24.1 Feature done

A feature is done only when:

- its user outcome and guardrail are measured;
- all experience states exist;
- authority/schema/API/command/event are versioned;
- authorization, privacy, safety and accessibility are reviewed;
- behavior, failure, recovery, migration and rollback tests pass;
- analytics are classified/redacted;
- documentation has one owner;
- deployed immutable evidence matches source;
- the target cohort sees it and rollback remains possible;
- required human research/education/safeguarding/legal evidence is attached.

### 24.2 Platform reconstitution exit

The platform program is not complete until:

- zero known active secret exposure or public control path;
- public endpoints return only allowlisted product DTOs;
- zero knowingly synthetic metrics presented as live;
- every metric carries source, observedAt, freshness, state and quality;
- summary GETs perform no reconciliation writes;
- current deployment health cannot be overwritten by unrelated history;
- zero unbound visible actions and zero unsupported emitted jobs;
- one identity/subject model, attributable operator actions, relationship authorization and
  step-up;
- B2B team invites/roles/key ownership/offboarding work;
- one authoritative routing/default policy changes real routing behavior;
- Apps/Learn expose capability, never node topology;
- signed payments, orders, entitlements and refunds are durable/idempotent across replicas;
- Apps mutable production state is PostgreSQL-authoritative and restore-tested;
- non-graduated apps are unlisted and runtime-blocked;
- 1,000 apps and 500 customers remain bounded/navigable;
- B2B reaches first model call without SSH and its workspace passes research/accessibility;
- Apps browse→purchase→library→first task and recovery pass;
- every educational app in active catalog uses shared session/event/evidence contracts;
- parent evidence exactly reconciles to source events and leads with learning, not XP;
- the three flagships pass audience, media, voice, safety, accessibility, mobile and offline
  scenarios;
- Learn has a versioned curriculum, learner bands, evidence model, Today path and portfolio;
- every Guided curriculum day has a scheduled safeguarded real-human interaction and honest
  make-up;
- no Guided plan is sold or published without reserved learner capacity and currently eligible
  facilitator coverage;
- no private/unvetted/unscheduled adult-child contact path;
- child consent/purpose, export, deletion, retention, safety cases and jurisdiction approval are
  operational and tested;
- accessibility completion parity and moderated learner/guardian/facilitator research pass;
- curriculum efficacy has predeclared transfer evidence, calibrated human review, subgroup
  analysis, educator approval, and the pilot threshold required for its release stage;
- one fail-closed release invocation proves Web, Apps, APPS, AI, Learn, migrations,
  compatibility, safety, browser journeys, live smoke and rollback;
- production runs immutable signed artifacts at the recorded SHAs with clean promotion;
- canonical documents identify all remaining work once, and obsolete plans/code/data are
  retired through the evidence process;
- product activation, trust, learning, reliability, safety, support and unit-economics
  measures support the next expansion.

## 25. Final instruction to every architect and delivery agent

Do not add another dashboard card, app, service, document, metric, command, status, event,
provider field, or learner reward until its owner, audience, authority, outcome, failure state,
privacy class, test, evidence, deprecation path, and support consequence are explicit.

The standard is not “technically present.” The standard is: truthful, useful, safe, coherent,
recoverable, measurable, and worthy of trust.
