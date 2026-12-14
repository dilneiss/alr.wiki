# Updating ALR

This guide covers deliberate Git updates; it does not enable unattended updates.

## Before updating

1. Plan a maintenance window if others depend on the service.
2. Record commit/version and configuration names, never secret values.
3. Back up SQLite and any Qdrant volume consistently.
4. Inspect git status; preserve local changes.
5. Review release notes and migrations.

## Fetch and fast-forward

On a clean checkout:

~~~sh
git fetch origin
git status --short --branch
git log --oneline --decorate -5
git pull --ff-only origin main
~~~

If dirty, stop and review. Avoid git reset --hard, git clean -fdx, or replacing lockfiles as generic repairs.

## Rebuild and smoke-check

~~~sh
cargo build --release -p alr-cli --no-default-features --bin alr
~~~

Use local/staging first. Review logs, login, health and an authorized synthetic request. Smoke checks are not accuracy parity or production qualification.

## Rollback

Stop traffic, preserve logs, and restore known-good binary/configuration and verified backup. Data migrations may not be reversible by switching binaries; read release notes first.

Scheduled updates can restart services or change data unattended. Enable only with explicit approval of schedule, identity, rollback and alerting.
