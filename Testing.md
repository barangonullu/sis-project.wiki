# Testing

24 tests written with GoogleTest and run with ctest.

| Suite | File | Tests | What it checks |
|-------|------|-------|----------------|
| Unit | `tests/unit/test_validator.cpp` | 8 | ID, text and email validation, including the 50/51 character boundary |
| Unit | `tests/unit/test_cli.cpp` | 7 | Argument parsing, required options, numeric IDs |
| Integration | `tests/integration/test_student_repository.cpp` | 9 | add, list, findById, update, remove on a real database, and rollback on duplicate ID or email |

## Running the tests
Build first:
```bash
cmake -B build && cmake --build build
```
Unit tests only (integration tests are skipped when `DB_HOST` is not set):
```bash
ctest --test-dir build --output-on-failure
```
All tests against the running database:
```bash
set -a; source .env; set +a
export DB_HOST="$(docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' sis-postgres)"
ctest --test-dir build --output-on-failure
```

## Continuous Integration
`.github/workflows/ci.yml` runs on every push and pull request to main and develop.
It starts a PostgreSQL service container, so all 24 tests run in CI.