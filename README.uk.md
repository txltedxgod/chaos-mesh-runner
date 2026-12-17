# chaos-mesh-runner

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/chaos-mesh-runner/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/chaos-mesh-runner/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Симулятор затримок і збоїв HTTP на **FastAPI** (`chaos/api.py`), що підтримує штучну затримку (`time.sleep`) та ймовірнісну генерацію помилок `503`.

## Ключові особливості

- **Чітка структура на Python** — основні компоненти зосереджені в `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.
- **HTTP API** — надає `3` маршрутів, зокрема `GET /health`.

---

## Архітектура

```mermaid
flowchart LR
    CLI[Клієнт / HTTP] --> API[FastAPI / Точка входу]
    API --> SVC[Основна логіка та сховище]
```

## Структура проєкту

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
Dockerfile
chaos/ (__init__.py, api.py, engine.py)
docker-compose.yml
pyproject.toml
requirements.txt
tests/ (test_chaos.py)
```

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn chaos.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Ендпоїнти API

- `GET /health`
- `POST /api/v1/chaos/latency`
- `POST /api/v1/chaos/fault`

## Тестування

```bash
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
