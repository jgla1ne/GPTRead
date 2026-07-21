# AI-MSG-ROUNDTRIP-01 — design prep (no live channel yet)

Status: design only. Live proof remains operator/channel-blocked.
Date: 2026-07-10
Authority: ai3 (do not touch ai2)

## Contract

Inbound operator/parent message → grounded answer + traceable retrieval evidence.

## Proposed route

`POST /v1/node/agent/message` on the platform bridge (Script 2 / Caddy `/v1/node/*`).

Request:
```json
{ "message": "...", "tenantSlug": "...", "channel": "manage-compose" }
```

Response:
```json
{
  "answer": "...",
  "citations": [{ "id": "...", "source": "qdrant|runbook", "score": 0.0 }],
  "model": "...",
  "routeMode": "self_hosted|fallback",
  "fallbackUsed": false,
  "ungrounded": false,
  "latencyMs": 0
}
```

## Rules

- Refuse with `ungrounded:true` when retrieval score < threshold — never invent citations.
- Kid surfaces never call this path.
- No plaintext secrets in fixtures/logs.
- ai2 remains stopped; implement and prove on ai3 only.

## Tests (when implementing)

- Unit: grounded hit returns citations; miss returns safe refusal.
- Live: one operator compose → trace id in activity log (after design approval).
