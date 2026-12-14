# Maintenance

## Routine checks

- Check git status, commit, binary version, process health and recent logs.
- Check free disk and build-output size before compiling.
- Confirm .env is private and untracked.
- Check SQLite integrity/backup recency under your deployment policy.
- If Qdrant is configured, check service health, collection settings and volume persistence.
- After meaningful changes, evaluate task accuracy on a frozen set.

## Backups

Back up SQLite with a database-aware method or while stopped. Back up Qdrant's volume consistently. Encrypt/restrict backups and test restoration in a separate environment.

## Disk hygiene

Rust artifacts under target/ are reproducible but can be large. cargo clean removes build artifacts and makes the next build slower; inspect first. Never delete .env, user data, databases, Qdrant volumes, research results or uncommitted work as temporary without checking purpose and backup.

## Upgrades and incidents

Follow [[Updating ALR]] and current security guidance. For incidents preserve timestamps, commit, sanitized logs and data copies before repair; reproduce in isolation and verify recovery before resuming. Keep network binding local unless reviewed.
