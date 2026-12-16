# chaos-mesh-runner

[English](README.md) · [Українська](README.uk.md)

Симулятор затримок і збоїв HTTP на **FastAPI** (`chaos/api.py`), що підтримує штучну затримку (`time.sleep`) та ймовірнісну генерацію помилок `503`.

---

## Ендпоїнти

- `GET /health` — Перевірка стану сервісу
- `POST /api/v1/chaos/latency` — Додати задану затримку відповіді
- `POST /api/v1/chaos/fault` — Змоделювати ймовірнісні збої HTTP `503`

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn chaos.api:app --host 0.0.0.0 --port 8000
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
