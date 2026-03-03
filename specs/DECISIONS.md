# DECISIONS.md

## 2026-03-02 — Temporal for orchestration
Decision: Use Temporal.
Context: Reliability-first daily pipeline.
Alternative: Celery.
Consequence: Higher ops complexity, better determinism.

## 2026-03-02 — Mission Control before Listening App
Decision: Build control plane first.
Context: Avoid hardcoded behavior.
Consequence: Faster agent iteration.
