# E2-S5 Model hygiene

## Done in-repo
- Bridge TTS capability probe (E2-S2) is independent of LiteLLM.
- `scripts/litellm-env-overlay.example.yaml` shows env-var form for provider keys.
- Deprecated Gemini 1.5 IDs should map to `gemini-2.0-flash` / `gemini-2.5-flash`.
- Local Ollama models remain for async/embeddings only (interactive via fallback chain).

## Operator-blocked (SEC-00)
- Rotate plaintext keys currently in `/mnt/ai3/config/litellm/config.yaml`.
- Move keys to env (`ANTHROPIC_API_KEY`, `GEMINI_API_KEY`, `GROQ_API_KEY`, …) and
  rewrite config to `os.environ/*` references.
- Do not commit live keys into git.
