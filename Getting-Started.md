# Getting Started with Owlculus

Owlculus helps you organize investigations into Cases, collect Entities and Evidence, and run OSINT Plugins and Hunts.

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

Do not proceed past a failed build or readiness check. Inspect the relevant service logs using the troubleshooting commands below.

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

## Upgrading

Run `git pull` in the repository root, then rerun `make setup` (or `make setup-dev`). Your existing `.env` is kept.

If setup reports a missing `RUNTIME_POSTGRES_PASSWORD`:

1. Run `openssl rand -hex 32` to generate a password for the new restricted database login.
2. Edit the existing `.env`. Add `RUNTIME_POSTGRES_USER=owlculus_runtime` (it must differ from `POSTGRES_USER`) and `RUNTIME_POSTGRES_PASSWORD=` followed by the generated value. If that login already exists, use its existing password.
3. Keep `SECRET_KEY` and all existing `POSTGRES_*` values, save the file, and rerun setup.

Merge any other new settings from the release's `.env.example` into your `.env` rather than replacing it.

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

## Create your first Case

### 1. Create and select a Case

1. Open **Cases**.
2. Click **New Case**, or **Create First Case** when no Cases are listed.
3. Enter a descriptive **Title**.
4. Select the **Client**, using **Personal** for work without an external client.
5. Under **Assign Users**, add users if needed and mark a lead where appropriate.
6. If Strixy is available, optionally turn on **Enable Strixy** to let the Strixy AI assistant read this Case.
7. Click **Create Case**.
8. Open the Case from the list.

The active Case, shown in the switcher at the top of the sidebar, determines the context for **Dashboard**, **Tasks**, **Plugins**, **Hunts**, and **Strixy (WIP)**. Check the active Case before submitting work. Administrators also see **Admin** and **Clients** in the sidebar; other users see **Settings**.

If no Case is accessible, create one if your role allows it or ask an administrator for access. Case-specific navigation may remain unavailable until an accessible Case is selected.

### 2. Explore the Case workspace

The compact header identifies the Case. Click **Case details** to open its details side panel.

The workspace tabs are:

1. **Entities**
2. **Evidence**
3. **Notes**
4. **Plugins & Hunts**
5. **Tasks**

The **Plugins & Hunts** tab contains combined execution history. Analysts can view this history for accessible Cases, but the **Hunts** page is not shown to Analysts.

### 3. Add an Entity

1. Open **Entities**.
2. Click **Add Entity**.
3. Choose **Person**, **Company**, **Domain**, **IP Address**, or **Vehicle**.
4. Complete the required identity fields and any useful additional information.
5. Review any possible-duplicate notice.
6. Click **Add Entity** to save.

### 4. Upload Evidence

1. Open **Evidence**.
2. Click **Upload Evidence**.
3. Select the **Destination Folder**.
4. Choose files or drop them into the upload dialog (up to 10 files per upload).
5. Optionally add a **Category** and **Description**.
6. Click **Upload**.

Wait for the upload to finish, then confirm that the Evidence appears in the Case.

## Run a Plugin or Hunt

### Plugins

1. Select the intended active Case.
2. Open **Plugins**.
3. Choose a Plugin and read its parameter requirements.
4. Configure any required provider API key (for example Shodan, VirusTotal, or People Data Labs). Administrators manage these under **Admin** > **API keys**.
5. Enter the parameters.
6. Turn on **Save to case evidence** if the Plugin offers it and you want it.
7. Click **Execute Plugin**.

For an initial example, use DNS Lookup with a domain you are authorized to investigate.

Leaving the page does not cancel accepted work. Reopen the execution through Plugin history or the Case’s **Plugins & Hunts** tab to inspect retained status and results.

### Hunts

Hunts run a sequence of investigation steps.

1. Select the intended active Case.
2. Open **Hunts** (not shown to Analysts).
3. Choose a Hunt.
4. Review its parameters and required provider keys.
5. Click **Execute Hunt**.

Hunts also run asynchronously. Required step failures can produce a partial outcome with retained results.

### Progress, cancellation, and failures

On a Hunt’s execution page, click **Cancel Hunt** to stop it. Navigating away is not cancellation, and a cancellation request may take time to finish.

Failed or cancelled work may retain partial output. Review it before starting another execution, especially if the first run might already have contacted an external provider.

## Strixy (work in progress)

Strixy is an AI case assistant, opened from **Strixy (WIP)** in the sidebar. An administrator configures the provider, model, and API key under **Admin** > **Strixy** (or via the environment variables listed in `.env.example`). Local models must be reachable from the plugin-worker container, so use a LAN or tailnet IP rather than `localhost`.

## Install the browser extension

The extension captures page HTML or a screenshot of the visible tab and saves it as Case Evidence.

1. In Chrome or a compatible Chromium browser, open `chrome://extensions/`.
2. Enable **Developer mode**.
3. Click **Load unpacked** and select the repository’s `extension` directory.
4. Click the extension icon, then **Open Settings**.
5. Enter **Owlculus Site URL** using your browser-facing site origin:
   - `http://localhost`
   - `http://localhost:5173` for development
   - `https://owlculus.example.com` for a remote installation
6. Move focus out of the URL field and grant the requested site permission.
7. Enter your Owlculus **Username** and **Password** and click **Login**.
8. Open a page you want to capture, then open the extension popup.
9. Select the Case in **Select Case** and a folder in **Save to Folder**; optionally edit **Evidence Title**.
10. Choose **Save Page** for HTML or **Screenshot** for the visible tab.

Screenshots do not capture the entire scrollable page.

HTML capture performs cleanup, but does not guarantee removal of every sensitive value. Check the source page before capturing it. Screenshots can include anything visible in the tab.

The extension retains session information in browser extension storage. Switching to another Owlculus instance requires signing in again. Configure the final site URL directly rather than a redirect or an exposed production backend address.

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

## Troubleshooting

### Check service status and logs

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

### The page does not load

- Confirm the correct URL and port for your topology.
- Check that the frontend and API are ready.
- For remote installations, verify DNS and inbound ports 80 and 443.
- Check Caddy/frontend logs for certificate or hostname errors.
- Review the existing `.env`; rerunning setup does not replace it.
- Recreate affected services after changing configuration.

### The setup token is missing

Look in the initial backend logs:

```bash
./scripts/compose.sh "$TOPOLOGY" logs backend
```

If first-user setup is still pending, rerun setup for the same deployment to retrieve the persisted token. Remember that this also performs build/start work.

If users already exist, log in instead. Setup is not a password-reset mechanism.

### Setup reports invalid deployment credentials

Merge missing settings from the release’s `.env.example` into your existing `.env`. Keep existing secrets and database credentials intact.

For a missing runtime database password, follow the **Upgrading** steps above. Do not replace the entire `.env` to bypass validation.

### Sharing diagnostics

Backend logs may contain the first-run setup token. Remove tokens, passwords, provider keys, and investigation data before sharing logs or screenshots.

Do not post `.env` or unredacted rendered Compose configuration.

## Destructive reset

The `--clean` option is a destructive reset.

It attempts to remove matching `owlculus_` Docker volumes, `owlculus-` images and containers, and the root and frontend `.env` files. Successful volume removal permanently destroys the state stored there.

Cleanup is not guaranteed to remove every artifact: custom Compose project names or in-use volumes can leave resources behind.

Do not use `--clean` for updates, forgotten passwords, or routine troubleshooting. Reserve it for an installation whose data you explicitly intend to discard.