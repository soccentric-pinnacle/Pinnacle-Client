# Getting started

## Prerequisites

- `make` and Docker usable without sudo (`make setup` checks this).
- `../Pinnacle-HAL` beside this repository (the Makefile fetches it if missing).
- For deploy and run: reachable target devices (`IP_A`, `IP_B` in the Makefile).

## Build

```bash
make build
```

## Run

```bash
make run-a
make run-b
```

## Test

```bash
make test
```

## Troubleshooting

- Unsupported modules return `SKIPPED`.
- Probes depend on kernel interfaces, permissions, network access and `/var/lib/pinnacle`.
