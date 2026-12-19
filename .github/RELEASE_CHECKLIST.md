# Release Checklist

Before tagging a new version of **Task-Management-Toolbar**:

1. Verify `git status` is clean on `main`.
2. Run `npm run lint` and `npm run build` in `TaskFlow/frontend`.
3. Smoke-test core toolbar and task flows locally.
4. Update `CHANGELOG.md` with notable additions and fixes.
5. Confirm `.env` files, keys, and build artifacts remain untracked.
6. Create a semantic Git tag (`vX.Y.Z`) and publish release notes.
