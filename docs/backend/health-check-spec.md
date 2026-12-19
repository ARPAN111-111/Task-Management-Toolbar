# Health Check Specification

Recommended lightweight endpoint: GET /api/health

- Returns HTTP 200 with status ok and current ISO timestamp.
- Avoid exposing environment secrets or internal stack details.
- Useful for uptime checks and deployment verification.

