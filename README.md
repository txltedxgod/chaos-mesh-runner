# chaos-mesh-runner

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/chaos-mesh-runner/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/chaos-mesh-runner/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

HTTP latency and fault-injection simulator exposed via **FastAPI** (`chaos/api.py`) supporting artificial `time.sleep` delays and probabilistic `503` fault responses.

## Highlights

- **Focused Python codebase** — structured around `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Automated verification** — includes local checks and GitHub Actions CI.
- **HTTP API** — exposes `3` documented route(s) including `GET /health`.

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
chaos/ (__init__.py, api.py, engine.py)
docker-compose.yml
pyproject.toml
requirements.txt
tests/ (test_chaos.py)
```

## Quick start

```bash
pip install -r requirements.txt
uvicorn chaos.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## API endpoints

- `GET /health`
- `POST /api/v1/chaos/latency`
- `POST /api/v1/chaos/fault`

## Testing

```bash
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
