# Development Environment

| Tool | Version |
|------|---------|
| Ubuntu | 24.04 LTS (VMware Workstation 17.6) |
| g++ | 13.3 |
| CMake | 3.28 |
| libpqxx | 7.8.1 |
| ShellCheck | 0.9.0 |
| Docker | docker.io (Ubuntu package) |

## Setup
```bash
sudo apt install -y build-essential cmake git shellcheck libpqxx-dev libpq-dev pkg-config docker.io gh
sudo usermod -aG docker $USER
```

## Build
```bash
cmake -B build
cmake --build build
./build/sis
```