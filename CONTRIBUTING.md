# Contributing to RepoWatch

Thanks for your interest! RepoWatch is a small project in public beta, so bug reports,
ideas and focused pull requests all make a real difference.

## Reporting a bug

[Open an issue](https://github.com/downlevel/repowatch/issues/new) with:

- RepoWatch version and installation method (Docker or manual Python);
- the dashboard period selected, if relevant;
- what you expected and what happened;
- redacted collector logs (`docker compose logs --tail=100 collector`).

**Never attach** a GitHub token, a password, your `.env` file or an unredacted database.

## Suggesting a feature

Open an issue describing the problem you want to solve before writing code. RepoWatch
deliberately stays small: one GitHub account per installation, SQLite storage, no
external services. Proposals that fit that scope are the easiest to accept.

## Development setup

Requires Python 3.11 or newer.

```bash
git clone https://github.com/downlevel/repowatch.git
cd repowatch
python3 -m venv .venv
.venv/bin/pip install -e '.[dev]'
.venv/bin/pytest
```

To check the full Docker installation against a fake GitHub API (no credentials needed):

```bash
.venv/bin/python scripts/smoke-compose.py --build
```

The [architecture notes](docs/architecture.md) describe the collector, the dashboard and
the SQLite schema.

## Pull requests

- Keep each pull request focused on one change and describe why it is needed.
- Add or update tests for behaviour changes; `pytest` must pass. CI runs on Python
  3.11–3.13 plus the Docker smoke test.
- Update the documentation (`README.md` or `docs/`) when you change configuration,
  metrics or installation steps.
- Never commit secrets, real tokens or real collected data. Use synthetic data in tests
  and screenshots ([how screenshots are generated](docs/screenshots/README.md)).

By contributing, you agree that your contributions are licensed under the
[MIT License](LICENSE).
