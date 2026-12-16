# chaos-mesh-runner

[English](README.md) · [Українська](README.uk.md)

HTTP latency and fault-injection simulator exposed via **FastAPI** (`chaos/api.py`) supporting artificial `time.sleep` delays and probabilistic `503` fault responses.

---

## Endpoints

- `GET /health` — Service health check
- `POST /api/v1/chaos/latency` — Inject configurable response latency
- `POST /api/v1/chaos/fault` — Simulate probabilistic HTTP `503` failures

## Quick Start

```bash
pip install -r requirements.txt
uvicorn chaos.api:app --host 0.0.0.0 --port 8000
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
