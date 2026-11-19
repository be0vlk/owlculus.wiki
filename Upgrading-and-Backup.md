# Upgrading and Backup

Run `git pull` in the repository root, then rerun `make setup` (or `make setup-dev`). Your existing `.env` is kept.

If setup reports a missing `RUNTIME_POSTGRES_PASSWORD`:

1. Run `openssl rand -hex 32` to generate a password for the new restricted database login.
2. Edit the existing `.env`. Add `RUNTIME_POSTGRES_USER=owlculus_runtime` (it must differ from `POSTGRES_USER`) and `RUNTIME_POSTGRES_PASSWORD=` followed by the generated value. If that login already exists, use its existing password.
3. Keep `SECRET_KEY` and all existing `POSTGRES_*` values, save the file, and rerun setup.

Merge any other new settings from the release's `.env.example` into your `.env` rather than replacing it.

## Backups

Back up PostgreSQL data and uploaded Evidence before upgrading. Evidence is stored in the `uploads_data` Docker volume.

## Destructive reset

The `--clean` option is a destructive reset.

It attempts to remove matching `owlculus_` Docker volumes, `owlculus-` images and containers, and the root and frontend `.env` files. Successful volume removal permanently destroys the state stored there.

Cleanup is not guaranteed to remove every artifact: custom Compose project names or in-use volumes can leave resources behind.

Do not use `--clean` for updates, forgotten passwords, or routine troubleshooting. Reserve it for an installation whose data you explicitly intend to discard.
