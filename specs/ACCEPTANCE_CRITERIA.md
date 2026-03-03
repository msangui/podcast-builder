# ACCEPTANCE_CRITERIA.md

## End-to-End Scenarios
1. Daily workflow generates EN+ES draft package.
2. Admin approves and publishes before SLA.
3. Fallback mode publishes core-only if failures occur.
4. Config updates apply to next workflow run.
5. Memory prevents repeated headlines.

## Definition of Done
- Workflow replayable.
- Duration validated 14–18 minutes.
- Banter includes greeting and <=7 seconds.
- Newsletter valid HTML with links.
- Audio MP3 generated and stitched.
- Mission Control CRUD + rollback works.

## Error Handling
- No silent failures.
- SLA always enforced.
- Structured logs with correlation IDs.

## Observability
Metrics:
- Morning readiness %
- Duration trend
- Fallback usage
- Cost per episode
