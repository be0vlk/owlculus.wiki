# Welcome to the Owlculus Wiki

Owlculus is a forever free, open-source, self-hosted OSINT investigation platform for individuals and teams. It brings case management, evidence collection, entity tracking, and investigative tools into one browser-based workspace.

## What you can do

- **Manage Cases:** Organize investigations, assign team members, and track work with Tasks.
- **Track Entities:** Record people, companies, domains, IP addresses, and vehicles, with notes and supporting information.
- **Organize Evidence:** Store investigation files and browser captures in folders within a Case, using folder templates.
- **Run OSINT Plugins:** Use integrated tools and external data providers from your browser, including DNS lookup, WHOIS, subdomain enumeration, Holehe, Shodan, VirusTotal and People Data Labs.
- **Run automated Hunts:** Run multi-step OSINT workflows that chain Plugins together. Two are built in: Domain Investigation and Person Deep Dive.
- **Find connections:** Use the Correlation Scan plugin to identify relationships across Cases you can access.
- **Ask Strixy:** An optional, read-only AI analyst answers questions about a Case's data. An Admin configures the provider (OpenAI, OpenAI-compatible, Anthropic or OpenRouter) and enables Strixy on each Case.
- **Collaborate:** Work with a team, assign tasks, and control access through Admin, Investigator and Analyst roles with case membership. Analysts are read-only and cannot run Plugins or Hunts.
- **Manage clients and invites:** Track clients on Cases and bring users in with invites.
- **Export:** Download a whole Case as a ZIP bundle, entities as CSV, and Hunt execution results. CSV cells that start with `=`, `+`, `-` or `@` get a leading `'` so spreadsheets don't run them as formulas. Use the JSON export for the raw values.
- **Capture from the browser:** Save page HTML or a screenshot of the visible tab as evidence, into a chosen Case and folder, using the Owlculus browser extension.

## Getting started

Start with [[Installation]] to set up Owlculus, then follow [[Getting Started|Getting-Started]] for your first Case.

A typical investigation follows this path:

1. Sign in and create or select a Case.
2. Add the Entities relevant to your investigation.
3. Collect Evidence and record Notes.
4. Run Plugins or Hunts available to your role and installation.
5. Review results and use Tasks to track follow-up work.

Some Plugins and Hunts require external services or provider API keys.

## Background investigations

Plugins and Hunts run as background executions associated with a Case, handled by Celery workers (separate plugin and hunt workers plus a dispatcher, backed by Redis) in the Docker stack. Work can be queued, running or cancelling, and ends as completed, failed or cancelled. Retained execution history lets you return to status and results after navigating away.

Submitting Plugins and Hunts requires a non-Analyst role and Case access. Available controls depend on your role and Case membership.

## Documentation and source

- [[Installation]] — Docker setup, hostnames, ports, and the administrator account.
- [[Getting Started|Getting-Started]] — Your first Case, Entities, Evidence, Plugins, and Hunts.
- [[Upgrading and Backup|Upgrading-and-Backup]] — Upgrades, backups, and the destructive reset.
- [[Browser Extension|Browser-Extension]] — Capturing web pages as Evidence.
- [[Troubleshooting]] — Service logs and common problems.
- [Repository README](https://github.com/be0vlk/owlculus#readme) — Project overview and repository documentation.
- [Browser Extension source](https://github.com/be0vlk/owlculus/tree/main/extension) — Extension code.
- [Security Policy](https://github.com/be0vlk/owlculus/security/policy) — Supported versions and private vulnerability reporting.
- [Source Code](https://github.com/be0vlk/owlculus) — Application code, deployment configuration, and contributor resources.

## Development and updates

Owlculus is under active development. Run production from `main`, which carries the latest release (2.1.x); security fixes go only into the latest release on `main`. Never deploy the `dev` branch or the dev compose file in production.

To upgrade, run `git pull` in the repo root, then `make setup`. Keep your existing `.env`, including `SECRET_KEY` and the `POSTGRES_*` values. If `make setup` reports a missing `RUNTIME_POSTGRES_PASSWORD`, follow [[Upgrading and Backup|Upgrading-and-Backup]].

Back up PostgreSQL data and uploaded Evidence before upgrading. The `setup.sh --clean` option removes Owlculus Docker containers, images and volumes; it is not an upgrade procedure.

## Security and privacy

Owlculus stores application data on the infrastructure where you deploy it. Plugins, Hunts, and optional integrations may send queries or selected information to external services.

- Grant users only the access they need for their investigations.
- Review provider requirements before submitting investigation data.
- Keep passwords, API keys, setup tokens, and authentication tokens out of public logs and screenshots.
- Review browser captures before sharing them; captured content may contain sensitive information.
- Maintain backups and protect access to your deployment.
- Strixy sends selected Case content to the AI provider an Admin configures; review that provider's terms before enabling it on a Case.
- Report vulnerabilities privately through GitHub's private vulnerability reporting, not public issues.

## Community

- [GitHub Issues](https://github.com/be0vlk/owlculus/issues) — Report bugs and request features.
- [GitHub Discussions](https://github.com/be0vlk/owlculus/discussions) — Ask questions and share ideas that are not bugs.

For contributions, read `CONTRIBUTING.md` in the repo root.