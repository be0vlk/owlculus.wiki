# Troubleshooting

## Check service status and logs

Set the topology to `direct`, `development`, or `reverse-proxy`:

```bash
TOPOLOGY=direct
./scripts/compose.sh "$TOPOLOGY" ps -a
./scripts/compose.sh "$TOPOLOGY" logs --tail=100 backend frontend db-init
```

For queued or stalled executions:

```bash
./scripts/compose.sh "$TOPOLOGY" logs --tail=100 redis execution-dispatcher plugin-worker hunt-worker
```

The dispatcher and both workers must be healthy for background work to proceed normally. Inspect provider errors and required API keys as well as service health.

## The page does not load

- Confirm the correct URL and port for your topology.
- Check that the frontend and API are ready.
- For remote installations, verify DNS and inbound ports 80 and 443.
- Check Caddy/frontend logs for certificate or hostname errors.
- Review the existing `.env`; rerunning setup does not replace it.
- Recreate affected services after changing configuration.

## The setup token is missing

Look in the initial backend logs:

```bash
./scripts/compose.sh "$TOPOLOGY" logs backend
```

If first-user setup is still pending, rerun setup for the same deployment to retrieve the persisted token. Remember that this also performs build/start work.

If users already exist, log in instead. Setup is not a password-reset mechanism.

## Setup reports invalid deployment credentials

Merge missing settings from the release’s `.env.example` into your existing `.env`. Keep existing secrets and database credentials intact.

For a missing runtime database password, follow the steps in [[Upgrading and Backup|Upgrading-and-Backup]]. Do not replace the entire `.env` to bypass validation.

## Sharing diagnostics

Backend logs may contain the first-run setup token. Remove tokens, passwords, provider keys, and investigation data before sharing logs or screenshots.

Do not post `.env` or unredacted rendered Compose configuration.


## An Evidence upload is rejected

Each file can be up to 15 MiB, and one upload can include up to 10 files. Split larger sets into several uploads. In production, Caddy also rejects other API requests larger than 2 MiB.
