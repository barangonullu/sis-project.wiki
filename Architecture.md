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
| `scripts/reset.sh` | Remove containers, network and the data volume (asks for confirmation, or `--force`) |
| `scripts/push.sh` | Build the image and push a version tag and `latest` to Docker Hub |

All scripts use `set -euo pipefail`, a `trap` handler, read settings from `.env`,
can be run more than once safely, and pass shellcheck.

## Design decisions
- **No Docker Compose:** required by the course; Bash scripts handle orchestration.
- **Short-lived app containers:** the CLI runs one command and exits, so `./sis`
  starts a container with `--rm` for each command while the database keeps running.
- **No published ports:** the database is reachable only inside `sis-net`.
- **Graceful stop:** `docker stop` sends SIGTERM so PostgreSQL shuts down cleanly.

## Application code
| File | Responsibility |
|------|----------------|
| `src/main.cpp` | Runs the command, prints results, maps errors to exit codes |
| `src/cli.cpp` | Parses `sis <command> --key value` arguments |
| `src/validator.cpp` | Checks ID, text fields and email before the database is used |
| `src/database.cpp` | Reads settings from the environment, opens the connection, creates the table |
| `src/student_repository.cpp` | SQL for add, list, findById, update and remove, each in a transaction |
| `src/logger.cpp` | Appends timestamped INFO and ERROR lines to the log file |