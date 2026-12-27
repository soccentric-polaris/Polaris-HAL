# Polaris-HAL

## Overview

Polaris-HAL is the C++ hardware-abstraction layer for Polaris boards. It provides one library per hardware capability and a gRPC interface defined in `protos/`.

## How it fits

![How Polaris-HAL fits in](docs/diagrams/system.drawio.svg)

Polaris-Client builds against it, and Polaris-Server and Polaris-PySDK generate code from its protos. meta-polaris packages it into the device image.

## Getting started

See [Getting started](docs/getting-started.md).

More detail: [docs/overview.md](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
