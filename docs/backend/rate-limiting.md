# API Rate Limiting Recommendations

- Apply sensible per-IP request limits on write endpoints.
- Return HTTP 429 Too Many Requests when thresholds are exceeded.
- Keep limits generous enough for normal rapid toolbar interactions.

