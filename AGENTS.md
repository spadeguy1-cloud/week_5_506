# AGENTS.md

## Cursor Cloud specific instructions

### Overview

Flask + PostgreSQL web app (Course 506 Week 5 Skeleton). Single-file app (`app.py`) with user auth, an About page, and S3 static content serving. Two Docker Compose services: `app` (Flask) and `db` (PostgreSQL 16).

### Running tests

Tests use SQLite in-memory and do **not** need Docker or PostgreSQL:

```bash
pytest -v
```

The test file (`tests/test_auth.py`) sets `DATABASE_URL=sqlite:///:memory:` and `SECRET_KEY=test-secret` before importing the app.

### Running the application

```bash
docker compose up
```

App available at `http://localhost:5000`. Requires Docker daemon running. In Cloud Agent VMs, Docker must be installed and configured for nested containers (fuse-overlayfs storage driver, iptables-legacy) before `docker compose up` will work.

### Key gotchas

- The app module (`app.py`) calls `SQLModel.metadata.create_all(engine)` at import time, so the database must be reachable when the module is first imported (tests work around this by setting `DATABASE_URL` to SQLite before import).
- The `S3_content/` directory is gitignored and empty by default. The `/site/` route shows a placeholder when `index.html` is not present — this is expected behavior.
- No linter is configured in the repo. No pre-commit hooks.
- Flask runs in debug mode with auto-reload via the volume mount in `docker-compose.yml`.
