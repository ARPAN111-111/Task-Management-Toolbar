# Task Payload Validation Guidelines

- Reject empty or whitespace-only task titles.
- Enforce reasonable character length limits on titles and descriptions.
- Restrict status and priority fields to an explicit allowed list.
- Return field-level validation messages with HTTP 400.

