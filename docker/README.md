# Docker Environment

This folder contains the configuration files for all services used in this Data Warehouse project. The full environment is orchestrated via a single `docker-compose.yml` located at the root of the repository.

---

## Services Overview

| Service | Image | Port | Role |
|---|---|---|---|
| `postgres` | `postgres:17` | `5432` | Central data warehouse database |
| `pgadmin` | `dpage/pgadmin4` | `5050` | PostgreSQL web GUI |
| `airflow-init` | `apache/airflow:2.9.0` | — | One-time Airflow DB init and admin user creation |
| `airflow-webserver` | `apache/airflow:2.9.0` | `8081` | Airflow web UI |
| `airflow-scheduler` | `apache/airflow:2.9.0` | — | Airflow task scheduling |
| `dbt` | custom (see `dbt/Dockerfile`) | — | dbt CLI for data transformations |

All services communicate through an isolated Docker bridge network called `dwh_network`.

---

## Folder Structure

```
docker/
├── dbt/
│   └── Dockerfile          # Custom dbt image based on python:3.11-slim
├── pgadmin/
│   └── servers.json        # Auto-registers the PostgreSQL server in PgAdmin
└── postgres/
    └── init_db.sql         # Creates databases and medallion architecture schemas on first start
```

### `dbt/Dockerfile`

dbt does not have an official Docker image, so a custom one is built from `python:3.11-slim`. The image installs `libpq-dev` and `gcc` to compile `psycopg2` from source (required by `dbt-postgres`), then installs pinned versions of `dbt-core` and `dbt-postgres`.

Both versions are pinned to ensure environment reproducibility — anyone cloning this repo will get the exact same dbt version.

### `pgadmin/servers.json`

Automatically registers the PostgreSQL server in PgAdmin on first startup, so no manual configuration is needed. The `Host` field uses the Docker service name `postgres` — Docker's internal DNS resolves it to the correct container IP within `dwh_network`.

### `postgres/init_db.sql`

Runs automatically on the **first start** of the PostgreSQL container (when the `postgres_data` volume is empty). It creates two databases and the medallion architecture schemas:

- `airflow` — metadata database used internally by Airflow
- `data_warehouse` — the project database, containing three schemas:

| Schema | Role |
|---|---|
| `bronze` | Raw data layer — data loaded as-is from source files, no transformations |
| `silver` | Cleaned data layer — standardized and deduplicated, same data models as source |
| `gold` | Business-ready layer — aggregated and enriched data for analytical consumption |

> ⚠️ The init script only runs once. If you need to re-initialize the database, you must delete the volume first (see commands below).

---

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running
- A `.env` file at the root of the repository filled in based on `.env.example`

---

## Getting Started

```bash
# Start all services
docker-compose up -d

# Start and rebuild images (e.g. after modifying the dbt Dockerfile)
docker-compose up -d --build

# Stop all services
docker-compose down

# Stop all services and delete all volumes (full reset)
docker-compose down -v
```

> ⚠️ `docker-compose down -v` will delete all persisted data including the PostgreSQL databases. Only use this when you want a clean slate.

---

## Verifying the Environment

Once all containers are running, verify each service:

```bash
# Check all containers status
# airflow-init should be: Exit 0
# all other services should be: Up
docker-compose ps

# Verify PostgreSQL schemas were created
docker exec -it postgres psql -U <POSTGRES_USER> -d data_warehouse -c "\dn"

# Verify Airflow can connect to its database
docker exec -it airflow_webserver airflow db check

# Verify dbt is correctly installed
docker exec -it dbt dbt --version
```

| Service | URL | Credentials |
|---|---|---|
| PgAdmin | http://localhost:5050 | See `.env` → `PGADMIN_DEFAULT_EMAIL` / `PGADMIN_DEFAULT_PASSWORD` |
| Airflow | http://localhost:8081 | See `.env` → `AIRFLOW_ADMIN_USER` / `AIRFLOW_ADMIN_PASSWORD` |

---

## Interacting with dbt

dbt is a pure CLI tool with no persistent web interface. Commands are executed inside the container:

```bash
# Run all models
docker exec -it dbt dbt run

# Run tests
docker exec -it dbt dbt test

# Generate and serve documentation (available at http://localhost:8083)
docker exec -it dbt dbt docs generate
docker exec -it dbt dbt docs serve
```