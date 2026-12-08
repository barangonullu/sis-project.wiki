# Week 2 Progress (02.12 - 08.12)

## Completed
- Multi-stage Dockerfile on ubuntu:24.04: builder stage compiles with libpqxx-dev,
  runtime stage has only the binary and libpqxx (123 MB on disk, 31 MB compressed)
- Application runs as a non-root user
- start.sh: creates network and volume idempotently, starts PostgreSQL,
  waits with pg_isready, builds the image and runs the app once
- ./sis wrapper runs CLI commands in short-lived containers
- stop.sh: stops containers gracefully and removes the network, keeps the volume
- status.sh: shows database readiness, network, volume and image
- First image pushed to Docker Hub (v0.1, latest) and linked in README
- All scripts pass shellcheck

## Problems and Solutions
- PostgreSQL 18+ images store data under /var/lib/postgresql,
  so the volume is mounted there instead of /var/lib/postgresql/data.
- pg_isready over the Unix socket can report ready during initialization.
  Using -h localhost (TCP) waits for the real server.
- status.sh printed states on a new line because docker inspect prints an empty
  line for a missing container. Fixed by capturing the output and using a default.
- Long text pasted into the VM terminal got corrupted.
  Long files are now written with a text editor instead of heredocs.
- Docker printed a legacy builder warning. Installed docker-buildx (BuildKit).

## Next Week
- libpqxx database layer and CRUD commands with transactions
- Input validation, error handling and logging
- Unit and integration tests, GitHub Actions CI
- reset.sh and push.sh
- INSTALL.md, MANUAL.md and the v1.0 release## ### # 