# RepoWatch

[![CI](https://github.com/downlevel/repowatch/actions/workflows/ci.yml/badge.svg)](https://github.com/downlevel/repowatch/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

**GitHub deletes your repository traffic after 14 days. RepoWatch keeps it.**

Self-hosted analytics for your own GitHub projects: daily views, unique visitors, clones,
referrers, stars and release downloads, stored in SQLite and shown in one dashboard for all
your public repositories. **[Website](https://downlevel.github.io/repowatch/)** ·
[Quick start](#quick-start)

![RepoWatch overview with synthetic demonstration data](docs/screenshots/overview-light.png)

*Screenshot uses fictional projects and synthetic data. [Dark theme](docs/screenshots/overview-dark.png)
· [Mobile view](docs/screenshots/overview-mobile.png).*

## Why RepoWatch

- **Your history, kept.** GitHub only shows the last 14 days of traffic. RepoWatch stores
  every daily observation, so after a few months you can see which launch, post or release
  actually moved the numbers.
- **One dashboard for every repo.** Account overview, daily trends, per-repository
  sparklines, referring sites, search, sorting and filters, instead of opening the Insights
  tab of each repository.
- **More than traffic.** Star balance (including losses), release-asset downloads, optional
  PyPI downloads, and a "What's new" feed with new stargazers, forks, traffic spikes and
  issues/PRs/comments from other people (bots excluded).
- **Yours to run.** Docker Compose, SQLite, no external service and no account to create.
  Your token and data stay on your server. Built-in login, or put it behind your existing
  authentication proxy.

## Quick start

Requires Docker Engine with the Compose plugin. A prebuilt multi-arch image
(`linux/amd64`, `linux/arm64`) is pulled from `ghcr.io/downlevel/repowatch`.

```bash
git clone https://github.com/downlevel/repowatch.git
cd repowatch
cp .env.example .env   # then set the four values below
docker compose up -d
```

| Variable | What to enter |
| --- | --- |
| `GITHUB_OWNER` | Your GitHub username or organisation |
| `GITHUB_TOKEN` | A read-only fine-grained token with **Administration: read** and **Metadata: read** ([details](docs/github-access.md)) |
| `DASHBOARD_USER` | Your dashboard login name |
| `DASHBOARD_PASSWORD` | Your own long, unique dashboard password (single-quote it if it contains `$` or `#`) |

Open **http://127.0.0.1:8765** and log in. The collector runs immediately, then every six
hours; the first run imports the 14 days GitHub still has. Data persists in a Docker volume.

The port binds to **loopback** by default: on a remote server, use an HTTPS reverse proxy or
an SSH tunnel. Set `REPOWATCH_PORT` if 8765 is taken. Prefer building from source?
Use `docker compose up -d --build`.

More: [full Docker guide](docs/self-hosting.md) (authentication, remote access, updates,
troubleshooting) · [installation without Docker](docs/manual-installation.md) ·
[GitHub token permissions](docs/github-access.md) · [what each number means](docs/metrics.md).

## Limitations

- **Your own public repositories only**, belonging to the configured user or organisation,
  one account per installation. Forks are excluded by default. Traffic requires access to
  the repository: RepoWatch cannot read traffic for third-party projects.
- **History starts when you install it.** The first collection imports GitHub's last 14 days;
  older traffic cannot be recovered. Star and download trends need a few snapshots.
- Charts load Chart.js from jsDelivr, so the browser needs access to that CDN.

## Backups and upgrades

Your SQLite history is the durable record; GitHub cannot reconstruct old traffic. For Docker:

```bash
docker compose run --rm backup
docker compose run --rm backup backup --list
```

Backups are verified compressed SQLite copies in the data volume. Keep a copy outside that
volume too. Docker backups are manual unless you schedule them on your server.
`docker compose down` preserves the volume; adding `-v` deletes it and its history.

The [Docker operations guide](docs/self-hosting.md#operations) includes export, verified
restore and update commands. For a Python installation, use the
[manual backup/restore instructions](docs/manual-installation.md#backups-and-restore).
Stop web and collector processes before restoring; do not overwrite a running SQLite database
with a raw decompression command.

## Beta scope and feedback

Supported deployment: Docker on Linux, or Python 3.11+ on Linux with collection scheduled
by you. This beta has one dashboard credential pair per installation. There is no
multi-user hosting service, launch annotation feature or public interactive demo yet.

To report a problem, [open an issue](https://github.com/downlevel/repowatch/issues/new) with
your version, installation method, selected period, expected/actual behaviour and redacted
collector logs. Never attach a token, password, `.env` or an unredacted private database.
See the [beta release notes](docs/releases/v0.1.0b2.md) for changes and upgrade requirements.

## Development

```bash
python3 -m venv .venv
.venv/bin/pip install -e '.[dev]'
.venv/bin/pytest
.venv/bin/python scripts/smoke-compose.py --build
```

CI runs tests on Python 3.11–3.13 and a fresh Docker installation against a fake GitHub API,
including login, collection, persistence and backup/restore. It needs no GitHub credentials.
The [architecture notes](docs/architecture.md) describe the collector and database.
To reproduce the documentation images, see [screenshots](docs/screenshots/README.md).

## Contributing

Bug reports, ideas and pull requests are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md).
If RepoWatch is useful to you, a star helps other developers find it.

## License

[MIT](LICENSE).
