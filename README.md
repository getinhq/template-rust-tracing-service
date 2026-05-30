# Instrumented HTTP Service

## Description
Add tracing spans, request metrics, and /healthz to an existing tokio HTTP handler (template). Ensure logs include trace_id per request.

## Grading Rubric
- tracing spans cover request lifecycle
- Metrics counter/histogram exposed or logged
- /healthz returns 200 when service ready
- cargo deny or audit step documented in CI
