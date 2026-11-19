# Installation

Install Owlculus with Docker, create the administrator account, and adjust hostnames and ports. When you are done, continue with [[Getting Started|Getting-Started]].

## Prerequisites

Prepare the following:

- Git.
- Docker with a running daemon that your user can access.
- Docker Compose v2.24.4 or newer, supporting the development overlay’s `!override` syntax and `up --wait`.
- Python 3 and standard Unix utilities including `curl`.
- OpenSSL is recommended for generating credentials and preparing upgrades.
- A modern web browser.

The setup script’s automatic dependency installation assumes a Debian/Ubuntu-style environment with `sudo`, `apt-get`, and systemd. It is not a portable installer for every Docker host. On other systems, install dependencies yourself before running setup.

Host Node.js, npm, and uv are not required for the Docker installation below. Contributors running tools outside Docker should follow the repository’s contributor instructions.

## Install Owlculus

### 1. Obtain the source

```bash
git clone https://github.com/be0vlk/owlculus.git
cd owlculus
```

Confirm that your checkout is the intended release before proceeding. Run the remaining commands from the repository root.

### 2. Choose a deployment

Start interactive setup:

```bash
make setup
```

`make setup-dev` runs the same script in development mode.

Choose one of these options:

| Deployment | Purpose | Default browser URL |
| --- | --- | --- |
| Local development | Development with hot reload | `http://localhost:5173` |
| Local production | A compiled installation on your machine | `http://localhost` |
| Remote server | Deployment at a public HTTPS hostname | `https://your-hostname` |

The interactive selection determines the actual deployment mode, even if you supply a mode on the command line.

For non-interactive infrastructure setup:

```bash
# Local production
bash setup.sh production --non-interactive
```

```bash
# Local development
bash setup.sh dev --non-interactive
```

Non-interactive setup still requires you to create the first administrator in your browser.

Accepted mode names are `production`/`prod` and `dev`/`development`.

Use `bash setup.sh help` for help. Dependency checks and possible installation attempts happen before help is processed. `--help` and `-h` are not handled by the argument parser and may start setup instead. Unknown options are silently ignored. `--verbose` is accepted but currently does not change build/start output.

There is no supported `--testdata` setup option. See **Optional development sample data** below.

### 3. Wait for service readiness

Setup creates a root `.env` file when one does not exist, generates installation secrets, builds the images, and starts services while waiting for readiness.

A fresh installation includes PostgreSQL, two Redis services, the API, an execution dispatcher, Plugin and Hunt workers, and the frontend (Caddy in production, Vite in development). A one-time `db-init` service prepares the database.

Do not proceed past a failed build or readiness check. Inspect the relevant service logs using the commands in [[Troubleshooting]].

Setup preserves an existing `.env`. Choosing different deployment options on a rerun does not automatically rewrite that configuration.

### 4. Create your administrator account

When startup succeeds, setup displays a one-time setup token and the setup URL.

1. Open your site’s `/setup` page:
   - Local production: `http://localhost/setup`
   - Development: `http://localhost:5173/setup`
   - Remote: `https://your-hostname/setup`
2. Enter the **Setup Token**.
3. Choose a **Username** containing 3–50 letters, numbers, or underscores.
4. Enter a valid **Email** address. Reserved development suffixes such as `.local`, `.localhost`, `.invalid`, `.example`, and `.test` are rejected.
5. Choose a **Password** of at least 10 characters.
6. Enter the same password in **Confirm Password**.
7. Click **Create Administrator Account**.
8. Log in with the credentials you chose.

Setup does not generate an administrator password or require an email-verification step.

The token is printed in the initial backend logs. Rerunning setup for the same deployment can retrieve a pending token, but also repeats build/start work. A restart does not necessarily print the existing token again.

Rerunning setup does **not** recover a forgotten administrator password.

Additional users join through an invite: an administrator creates one under **Admin** > **Invites** and shares the link. Users can change their own password under **Settings**.

## Remote HTTPS deployment

Before choosing **Remote server**:

1. Point your hostname’s DNS records at the server.
2. Make TCP ports 80 and 443 reachable through the firewall and any router or cloud network rules.
3. Ensure those ports are available to Owlculus.
4. Enter the hostname without a scheme or path, for example `owlculus.example.com`.

Caddy serves the compiled frontend, forwards API requests, and handles automatic HTTPS certificates.

Both production topology names, `direct` and `reverse-proxy`, use the same production Compose configuration. The `DOMAIN` setting controls hostname matching and automatic HTTPS. The stored `USE_REVERSE_PROXY` and `USE_HTTPS` flags do not independently switch Caddy’s behavior.

Use the site’s browser-facing origin for normal access. For example:

- Application: `https://owlculus.example.com`
- API: `https://owlculus.example.com/api/...`

Production does not publish backend port 8000 or PostgreSQL to the host.

## Configuration and deployment changes

The root `.env` contains installation secrets and configuration. Keep it private and preserve it across upgrades.

### Production hostname and ports

For local HTTP, use:

```dotenv
DOMAIN=:80
FRONTEND_PORT=80
HTTPS_PORT=443
```

For a public HTTPS hostname, set:

```dotenv
DOMAIN=owlculus.example.com
FRONTEND_PORT=80
HTTPS_PORT=443
```

After changing production gateway settings, recreate the frontend:

```bash
./scripts/compose.sh direct up -d --force-recreate --wait --wait-timeout 120 frontend
```

### Development hostname and ports

Development settings are separate from production’s frontend port:

```dotenv
DEV_BIND_HOST=127.0.0.1
DEV_HOST=localhost
DEV_FRONTEND_PORT=5173
BACKEND_PORT=8000
DB_PORT=5432
FRONTEND_URL=http://localhost:5173
```

- `DEV_FRONTEND_PORT` controls the browser-facing development port.
- `DEV_HOST` specifies the additional hostname accepted by Vite. Ensure it resolves to the development machine.
- `DEV_BIND_HOST` defaults to loopback. Changing it can expose the frontend, backend, and database beyond your machine.
- `BACKEND_PORT` and `DB_PORT` control development host-port mappings.
- Keep `FRONTEND_URL` aligned with your development browser URL.

If you previously used `FRONTEND_PORT` for a custom development port, move that value to `DEV_FRONTEND_PORT` and restore the desired production port separately.

Recreate development services after configuration changes:

```bash
./scripts/compose.sh development up -d --force-recreate --wait --wait-timeout 120
```

Browser API traffic stays on the frontend’s origin through Vite. Direct backend access at `http://localhost:8000` is for development tooling.

### Switching between development and production

Stop the previous topology before starting the other:

```bash
make stop
```

Do not add `-v`.

Edit the existing `.env` explicitly, then start the intended topology using the appropriate setup command.

Development uses separate database, uploads, setup-token, and Redis volumes. Switching modes does not migrate users, Cases, or Evidence between environments.

## Optional development sample data

Use the sample-data helper only in a disposable development installation, after creating its administrator account.

Replace `YOUR_ADMIN_USERNAME` with that account’s username:

```bash
bash scripts/run_test_data.sh --username YOUR_ADMIN_USERNAME
```

Enter the administrator password when prompted.

The helper populates sample investigation data and attempts to create these sample accounts:

| Username | Password | Role |
| --- | --- | --- |
| `analyst` | `anapassword1` | Analyst |
| `investigator` | `invpassword1` | Investigator |

These are publicly documented sample credentials. Do not use this helper for production.

