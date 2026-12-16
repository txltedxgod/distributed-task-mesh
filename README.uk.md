# distributed-task-mesh

[English](README.md) · [Українська](README.uk.md)

Прототип пріоритетної черги завдань у пам’яті на **FastAPI** (`mesh/api.py`) для постановки та перегляду завдань.

---

## Ендпоїнти

- `GET /health` — Перевірка стану сервісу
- `POST /api/v1/tasks` — Створити завдання (`name`, `priority`)
- `GET /api/v1/tasks` — Отримати список завдань
- `GET /api/v1/tasks/{tid}` — Переглянути деталі завдання

> **Примітка**: Завдання зберігаються в однопроцесному словнику в пам’яті (`TaskMesh`) зі змодельованим виконанням.

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn mesh.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Тестування та лінтинг

```bash
pip install -r requirements.txt pytest ruff httpx
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
