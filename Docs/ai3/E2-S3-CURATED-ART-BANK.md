# E2-S3 — Curated art bank (no GPU)

Live image generation remains unavailable until GPU/provider. APPS ships
`shared/curated-art-bank.js` + SVG scenes with provenance `curated_bank`.

Capability DTO must report:
- `image.available: false`
- `image.curatedBank: true`
- `provenance: curated_bank`

Bedtime and listing sheets consume the bank; fal.ai/FLUX stays future when operator
provisions keys/GPU.
