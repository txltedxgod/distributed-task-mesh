# distributed-task-mesh

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/distributed-task-mesh/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/distributed-task-mesh/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

In-memory priority-sorted task queue prototype exposed via **FastAPI** (`mesh/api.py`) for submitting and inspecting task records.

## Highlights

- **Focused Python codebase** — structured around `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Automated verification** — includes local checks and GitHub Actions CI.
- **HTTP API** — exposes `4` documented route(s) including `GET /health`.

---

## Architecture

```mermaid
flowchart LR
    CLI[Client / HTTP] --> API[FastAPI / App Entrypoint]
    API --> SVC[Core Logic & Storage]
```

## Project layout

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
Dockerfile
docker-compose.yml
mesh/ (__init__.py, api.py, queue.py)
pyproject.toml
requirements.txt
tests/ (test_mesh.py)
```

## Quick start

```bash
pip install -r requirements.txt
uvicorn mesh.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## API endpoints

- `GET /health`
- `POST /api/v1/tasks`
- `GET /api/v1/tasks`
- `GET /api/v1/tasks/{tid}`

## Testing

```bash
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
