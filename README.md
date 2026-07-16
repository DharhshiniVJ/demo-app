# demo-app

A tiny Go HTTP service used as a test target for the **ShipIt** CI/CD pipeline.

## Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/health` | Health check |
| GET | `/tasks` | List all tasks |
| GET | `/tasks/{id}` | Get a task by ID |

## Run locally

```bash
go run .
```

Then try:
```bash
curl http://localhost:8081/health
curl http://localhost:8081/tasks
curl http://localhost:8081/tasks/1
```
