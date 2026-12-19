# Logging Strategy

- Include timestamp, level (info, warn, error), and module name.
- Log HTTP method, route path, status code, and response duration on backend requests.
- Never log passwords, tokens, API keys, or sensitive headers.
- Remove temporary debug logs before merging pull requests.

