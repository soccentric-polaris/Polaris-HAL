# Getting started with Polaris-HAL

## Prerequisites

`make` and Docker usable without sudo (`make setup` prepares the host).

## Build

```bash
make setup
make build   # ARM64 cross-build in Docker
```

## Run

```bash
make list    # list built test applications
make run-a   # deploy to IP_A (set in the Makefile) and run
```

## Test

```bash
make test    # CTest in Docker (ARM64 via QEMU)
```

## Troubleshooting

- Real-board behaviour depends on device nodes and kernel drivers; a passing build does not prove a peripheral works.
