---
name: Gemini 4 Cache Behavior Report
about: Share prompt-cache hit/miss telemetry to help tune per-model TTLs and handoff caps
title: "[Cache Data]: "
labels: cache-telemetry
---

## Model & Surface
- **Model:** (e.g. `gemini-4-neon-high`, `gemini-4-carbon-high`, `gemini-4-argon`, `orchestrator`)
- **Antigravity surface:** (Desktop / IDE / `agy` CLI)
- **Date observed:** (YYYY-MM-DD)

## Observed Cache Behavior
- **Context size (approx. tokens):**
- **Idle gap between turns:**
- **Observed cache hit rate / zero-hit drops:**
- **Did Auto-Handoff trigger too early, too late, or right on time?**

## Optional Anonymized Telemetry
Feel free to paste anonymized output from `/token-stats` or `python3 scripts/stats.py` (no code or prompt text needed).
