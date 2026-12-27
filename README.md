# Pinnacle-Client

## Overview

Pinnacle-Client is a C++17 embedded-Linux daemon that runs hardware validation on a Pinnacle device. It accepts server commands, runs module tests, keeps results in SQLite and exposes a local HAL gRPC service. It is built for ARM64 in Docker.

## How it fits

![How Pinnacle-Client fits in](docs/diagrams/system.drawio.svg)

It builds against the protos and sources of Pinnacle-HAL. It connects to Pinnacle-Server over gRPC, serves Pinnacle-PySDK callers over gRPC, and is built into images by meta-pinnacle.

## Getting started

See [Getting started](docs/getting-started.md).
Project background: [overview.md](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
