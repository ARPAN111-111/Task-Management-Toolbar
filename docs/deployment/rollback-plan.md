# Release Rollback Plan

1. Identify the last known good Git tag or commit SHA.
2. Revert the faulty commit on a new branch or redeploy the previous artifact.
3. Verify build checks and critical toolbar flows.
4. Document root cause and follow-up fix inside CHANGELOG.md.

