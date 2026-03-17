# Airflow — Claude Context

## Overview
Apache Airflow 3 instance for orchestrating dbt builds and other workflows. Uses LocalExecutor (tasks run directly in the scheduler process — no Celery workers or Redis needed). Metadata stored in the shared PostgreSQL service.

## Access
- Web UI: `http://100.94.165.38:8080` (Tailscale only)
- Local path: `/home/mike/airflow/`

## Services

| Service | Command | Purpose |
|---------|---------|---------|
| `airflow-api-server` | `api-server` | Web UI + REST API (port 8080) |
| `airflow-scheduler` | `scheduler` | Schedules and executes tasks |
| `airflow-dag-processor` | `dag-processor` | Parses DAG files from `./dags/` |

All services join `server-network` and communicate with other services (e.g., `postgres-postgres-1`, `clickhouse-clickhouse-1`) by container name.

## Start / Stop

```bash
cd /home/mike/airflow
docker compose up -d       # start
docker compose down        # stop
docker compose logs -f     # follow all logs
```

## One-Time Setup (first deploy)

### 1. Set AIRFLOW_DB_PASSWORD in .env

Choose a password and update `.env`:
```
AIRFLOW_DB_PASSWORD=<your-password>
```

### 2. Create Airflow database in PostgreSQL

```bash
docker exec -i postgres-postgres-1 psql -U postgres -c "
CREATE USER airflow WITH PASSWORD '<AIRFLOW_DB_PASSWORD>';
CREATE DATABASE airflow OWNER airflow;
"
```

### 3. Initialize the metadata database

```bash
docker compose run --rm airflow-api-server airflow db migrate
```

### 4. Create the admin user

```bash
docker compose run --rm airflow-api-server airflow users create \
  --username admin \
  --firstname Admin \
  --lastname User \
  --role Admin \
  --email admin@example.com \
  --password <chosen-password>
```

### 5. Start services

```bash
docker compose up -d
```

## Adding DAGs

Place `.py` DAG files in `./dags/`. The `dag-processor` service picks them up automatically. DAGs are paused by default on creation.

## Connections & Variables

Manage connections and variables through the web UI (Admin → Connections / Variables) or via the CLI:
```bash
docker compose run --rm airflow-scheduler airflow connections add ...
```
