# UC-COMPOSER — Apps integration (downstream consumer)

**Updated:** 2026-06-09  
**Authority schema:** `Datasquiz_Web_AI` → `docs/USECASE_COMPOSER_REVIEW.md`  
**This repo role:** UC-COMPOSER-05 — ingest Web `templateBundle` + optional `workflowArtifact` in marketplace AI Composer.

## Invariants

- **API-first:** Apps never re-implements compose logic — calls Web `POST /api/use-cases/compose` only from operator tooling or accepts pasted blueprint JSON server-side in `generate-app`.
- **Server-only authority:** `generate-app` queue uses linked-node gateway (`NODE_API_TOKEN` → Web `/api/apps/v1`) — same as today; blueprint only enriches app scaffold metadata.
- **Modular / zero hardcode:** Service list and plan codes come from Web blueprint fields (`recommendedPackageCode`, `serviceRoles`, `stackPath`, `workflowArtifact`) — not duplicated in Apps constants.
- **Full-stack compose (Web UC-04):** Dify, LibreChat, Flowise, Plane, Weaviate, etc. are selected on Web via `lib/compose-stack.js` + `service-registry.js` — Apps must not fork service lists.

## Phase status

| Phase | Status |
|-------|--------|
| UC-COMPOSER-01a (Web parity) | ✅ Web shipped — Apps doc + ARCH stub |
| UC-COMPOSER-02/03 (Web viz) | ✅ Web shipped — Apps displays copied blueprint only |
| UC-COMPOSER-04 (Web artifact) | ✅ Web ships `workflowArtifact` on enterprise compose tier |
| UC-COMPOSER-05 (ingest) | ✅ Shipped — `generate-app` accepts `templateBundle` + `workflowArtifact` |

## Tests

- `ARCH: UC-COMPOSER-05 blueprint bridge` — documents expected `generate-app` optional `templateBundle` field (prep gate; full SPEC when UC-05 ships).
- When UC-05 ships: assert pasted Web blueprint round-trips into generation job metadata without secrets.

## Related

- Web `docs/LOOPS.md` — 4-repo HEAD + test matrix
- Web `lib/compose-stack.js` — registry-backed stack path (survival-mode ground truth for service names)
