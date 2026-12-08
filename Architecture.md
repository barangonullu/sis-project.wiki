# Architecture

## Overview
```
+----------------- private Docker network (sis-net) -----------------+
|  [ sis-app ]  --- SQL via libpqxx --->  [ sis-postgres ]            |
|  C++ CLI, custom Dockerfile             official postgres image     |
+-----------------------------------------------|---------------------+
                                       named volume (sis-pgdata)
```

## Components
| Component | Description |
|-----------|-------------|
| sis-postgres | Official `postgres:latest` image. Data in the `sis-pgdata` volume. No ports published. |
| sis-app | C++17 CLI built from our multi-stage Dockerfile. Short-lived: one container per command. |
| sis-net | Private bridge network. Containers find each other by name (`DB_HOST=sis-postgres`). |
| sis-pgdata | Named volume. Keeps the database when containers are removed. |
| Docker Hub | Public image `barangonullu/sis-project-app`. |

## Orchestration scripts
| Script | What it does |
|--------|--------------|
| `scripts/start.sh` | Network and volume (if missing) → PostgreSQL → wait with `pg_isready` → build image → run app once |
| `scripts/stop.sh` | Stop and remove containers, remove network, keep volume |
| `scripts/status.sh` | Show container, network, volume and image status |
| `sis` | Run a CLI command in a short-lived container on the network |
| `scripts/reset.sh` | Planned for week 3: remove everything, including the volume |
| `scripts/push.sh` | Planned for week 3: push the image to Docker Hub |

All scripts use `set -euo pipefail`, a `trap` handler, read settings from `.env`,
can be run more than once safely, and pass shellcheck.

## Design decisions
- **No Docker Compose:** required by the course; Bash scripts handle orchestration.
- **Short-lived app containers:** the CLI runs one command and exits, so `./sis`
  starts a container with `--rm` for each command while the database keeps running.
- **No published ports:** the database is reachable only inside `sis-net`.
- **Graceful stop:** `docker stop` sends SIGTERM so PostgreSQL shuts down cleanly.