# distributed-task-mesh

[English](README.md) · [Українська](README.uk.md)

In-memory priority-sorted task queue prototype exposed via **FastAPI** (`mesh/api.py`) for submitting and inspecting task records.

---

## Endpoints

- `GET /health` — Service health check
- `POST /api/v1/tasks` — Submit a task (`name`, `priority`)
- `GET /api/v1/tasks` — List queued/completed tasks
- `GET /api/v1/tasks/{tid}` — Fetch a single task record

> **Note**: Tasks are stored in a single-process in-memory dictionary (`TaskMesh`) with simulated execution state.

## Quick Start

```bash
pip install -r requirements.txt
uvicorn mesh.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Testing & Linting

```bash
pip install -r requirements.txt pytest ruff httpx
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
