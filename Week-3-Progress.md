# Week 3 Progress (09.12 - 18.12)

## Completed
- Database connection layer with libpqxx; settings read from environment variables
- students table (id, name, surname, department, email) created if it does not exist
- CRUD commands: add, list, update, delete, each inside a transaction
- Input validation: positive ID, non-empty fields within column limits, email format
- Error handling with clear messages and exit codes (0 success, 1 invalid input, 2 database unreachable)
- Logging of operations and errors to logs/sis.log with UTC timestamps
- 15 unit tests and 9 integration tests (GoogleTest), all passing
- GitHub Actions CI: ShellCheck, build, all tests against PostgreSQL, Docker build
- reset.sh and push.sh
- Final README.md, INSTALL.md and MANUAL.md
- Version set to 1.0, develop merged into main
- Release tag v1.0 and GitHub release created
- Final image pushed to Docker Hub: barangonullu/sis-project-app:v1.0 and latest
- Final check from a clean clone of main: start.sh twice without errors, add/list/update/delete
  with the examples from the project description, stop.sh, reset.sh, shellcheck clean,
  no docker-compose.yml, 24/24 tests passed

## Problems and Solutions
- The database port is not published, so integration tests connect to the
  container's IP address on the Docker network. In CI a PostgreSQL service container is used.
- Integration tests use a reserved ID range (900001-900099) and clean up,
  so existing records are never changed.
- GoogleTest is not installed in the Docker build image. CMake builds the tests
  only when GoogleTest is found, so the image build stays unchanged.
- App containers are removed after each command, so logs are written to a
  mounted logs/ folder on the host.

## Remaining
- Presentation slides and demo script
- Blackboard submission