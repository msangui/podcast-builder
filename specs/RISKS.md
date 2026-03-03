# RISKS.md

Operational:
- Missed SLA -> Safe mode fallback.
- Provider outage -> Retry + degrade.

Editorial:
- Tone backlash -> Human review default.

Cost:
- Spike -> Cap + trimming logic.

Security:
- Secret leakage -> Redacted logs + secret manager.
