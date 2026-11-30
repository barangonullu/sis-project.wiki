# Week 1 Progress (25.11 - 01.12)

## Completed
- Set up Ubuntu 24.04 VM with g++ 13, CMake, libpqxx 7.8, Docker and ShellCheck
- Created GitHub repository with main and develop branches and branch protection rules
- Created GitHub Projects board, three milestones and initial issues
- Added project directory structure and CMake build (C++17 + libpqxx)
- Added pull request template, start/stop script skeletons and .env.example
- Wrote initial README
- Created Docker Hub account

## Problems and Solutions
- VMware Player was incompatible with Windows Device/Credential Guard.
  Solved by upgrading to VMware Workstation Pro 17.6.
- libpqxx 7.x requires C++17, so the project standard was set to C++17.

## Next Week
- Multi-stage Dockerfile for the application
- start.sh: network, volume, PostgreSQL container and pg_isready
- stop.sh and status.sh
- Push the first image to Docker Hub