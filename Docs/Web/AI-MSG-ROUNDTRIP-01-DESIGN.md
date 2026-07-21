# AI-MSG-ROUNDTRIP-01 — design prep (no live channel yet)

Status: design only. Live proof remains operator/channel-blocked.
Date: 2026-07-10

## Contract

Inbound operator/parent message → grounded answer + traceable retrieval evidence.

## Proposed flow

1. **Ingress** — control-plane or Apps manage compose box posts to AI bridge
   `POST /v1/node/agent/message` (ai3; never ai2 while stopped).
2. **Grounding** — retrieve from tenant knowledge (Qdrant/Weaviate) + platform runbooks;
   refuse if no grounding hit below threshold.
3. **Answer** — LiteLLM chat with citation list; kid surfaces never receive this path.
4. **Trace** — return `{ answer, citations[], model, routeMode, fallbackUsed, latencyMs }`.
5. **Evidence** — store trace id on activity log; E8-style assertion: citations non-empty OR
   explicit `ungrounded:true` with safe refusal copy.

## Non-goals (this prep)

- No live Slack/email channel wiring.
- No ai2 touch.
- No plaintext secrets in fixtures.

## Next (after design approval)

Implement route + unit test on AI; Apps manage compose UI; one operator live proof.
