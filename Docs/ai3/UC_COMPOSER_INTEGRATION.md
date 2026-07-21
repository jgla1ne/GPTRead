# UC-COMPOSER — AI platform integration (deploy automation)

**Updated:** 2026-06-09  
**Authority schema:** `Datasquiz_Web_AI` → `docs/USECASE_COMPOSER_REVIEW.md`  
**This repo role:** UC-COMPOSER-04 deploy — import composed N8N `workflowArtifact` on GPU tenant stacks via bridge.

## Phase status

| Phase | Status |
|-------|--------|
| UC-COMPOSER-04 Web generation | ✅ Web ships pattern + optional LiteLLM `workflowArtifact` |
| UC-COMPOSER-04 AI deploy hook | ✅ `lib/workflow-artifact.js` unwrap → bridge `__import-workflow__` → N8N REST |

## Bridge contract

- Accepts Web compose envelope `{ engine, source, json: { nodes, ... } }` or bare N8N workflow JSON.
- `unwrapWorkflowArtifactForImport()` in `lib/workflow-artifact.js` (parity with Web).
- Posts unwrapped workflow to `http://localhost:${N8N_PORT}/api/v1/workflows` then activates.

## Tests

- `SPEC: unwrapWorkflowArtifactForImport accepts Web compose envelope (UC-04 deploy)` in `test/platform.test.js`
- **79/0/0** `node --test test/platform.test.js`
