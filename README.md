# Polaris-HAL

C++17 hardware abstraction and test library for Renesas RZ/G2L.

Polaris-HAL has one module per hardware area, such as GPIO, storage or cameras. Each module reads the Linux device files and system interfaces, runs a set of checks and returns results in one common format. Polaris-Client links the library to test a device. The repository also holds the Protocol Buffer and gRPC definitions that Polaris-Server and Polaris-PySDK use.

## Features

- 36 hardware modules, each built as its own library and with its own test program
- One combined library (`acu_full_test`), static and shared
- Four run modes: once, for a fixed time, continuously, or until a condition is met
- 51 module message definitions and two gRPC services in `protos/`
- `hal_server`, a gRPC server that runs the modules on request, with optional TLS
- Start and stop of the Cortex-M33 core through Linux remoteproc (`pru_icss`)
- DEB and IPK packages

## Status

No test result from a physical board is recorded in this repository. A successful build does not show that a peripheral works. Device paths, drivers and wiring need checking on your own board.

Known gaps:

- **Test programs return success even when a check fails.** A passing `make test` only means the programs ran. Read the result tables.
- **Code checks do not run.** The build image has no cppcheck, clang-format or Doxygen, so `make lint`, `make format` and `make doc` fail.
- **No RPM packages.** The build image does not contain `rpmbuild`, so `make docker-package-rpm` fails.
- **16 interfaces are defined but have no module:** `accelerometer`, `analog_input`, `battery`, `bluetooth`, `can_bus`, `emmc`, `i2c`, `mipi_csi`, `mipi_dsi`, `nvme`, `pwm_output`, `rs485`, `rtc`, `sd_card`, `spi`, `uart`.
- **The module list cannot be read by programs.** The entries in `protos/registry/modules.yaml` are inside a comment, so a YAML reader finds none.
- **No gRPC access to `pru_icss`.** The module has no message definition and is not registered in `hal_server`.
- **Messages to the co-processor use a TI device name.** `pru_icss` opens `/dev/rpmsg_pru30`, which is for TI PRU cores, so expect the message checks to fail here.
- **Some checks come from other boards.** For example, a few look for Hailo accelerators or Raspberry Pi add-on boards.

## Supported hardware

Renesas RZ/G2L, with two Cortex-A55 cores and a Cortex-M33. Device paths and limits are in `src/platform_polaris_rzg2l.h`.

## Modules

| Area | Modules |
|---|---|
| Compute and media | `cpu`, `gpu`, `system_memory`, `deep_learning_accelerator`, `vision_accelerator`, `video_encode_decode` |
| Camera, display and audio | `camera_interfaces`, `camera_module3`, `display_interfaces`, `audio_interfaces` |
| Buses and I/O | `gpio`, `communication_interface`, `external_connector`, `serializer_deserializer`, `mcu_interface` |
| Network | `ethernet`, `ethernet_switch` |
| Storage and expansion | `storage`, `usb`, `pcie` |
| Sensors | `environmental`, `imu`, `gnss`, `sense_hat` |
| Power, heat and time | `power_management`, `poe_hat`, `thermal_management`, `clock_and_timing` |
| Safety and system | `watchdog_and_reset`, `functional_safety`, `reliability`, `security_features`, `system_integration`, `software_interface`, `debug_and_development_interfaces` |
| Co-processors | `pru_icss` |

Sources are in `src/`, and each module's program is named `test_<module>`, for example `test_gpio`.

## Quick start

You need:

- A Linux host with Docker (usable without `sudo`), GNU Make and Git
- Network access for the first build, which creates the build image

```bash
git clone https://github.com/soccentric-polaris/Polaris-HAL.git
cd Polaris-HAL
make setup    # check Docker, add buildx and ARM64 emulation
make build    # build everything in Docker
make list     # list the built programs
```

Everything is built for 64-bit ARM. On an x86 host this uses emulation, so it is slow. The programs need system libraries at least as new as those in Ubuntu 22.04. Libraries are written to `build/cross/lib/` and programs to `build/cross/bin/`.

## On a device

```bash
make deploy-a IP_A=<device-ip> HAL_SSH_USER=<user>
ssh <user>@<device-ip> /tmp/acu-test/bin/test_gpio
```

This copies the libraries and programs to `/tmp/acu-test`. The user defaults to `root`. Use SSH keys; `HAL_SSH_PASS` also works but needs `sshpass`. Always give the address, because the default in the Makefile is only an example.

`make run-a IP_A=<device-ip> test_gpio` deploys and runs in one step. Make then ends with "No rule to make target", although the test did run. Do not leave out the program name: make would also start `hal_server` and wait for it to end.

Module test programs accept these arguments (not `test_pru_icss`, which runs once and takes none):

| Arguments | What it does |
|---|---|
| none, or `one-shot` | Run every check once |
| `monitoring [interval_ms]` | Repeat until Ctrl+C |
| `long-term <interval_ms> <duration>` | Repeat for a fixed time, such as `30s` or `2h` |
| `monitor-test <interval_ms> <duration>` | The same, with temperature, clock and memory readings |
| `event <poll_ms> <criteria> [max_duration]` | Report when a condition is met, such as `any-fail` |

The watchdog test opens `/dev/watchdog0`, which can start the watchdog and restart the device. Do not run it on a system you cannot interrupt.

### gRPC server

`hal_server` offers the modules as `hal.HalService`, defined in [protos/hal_service.proto](protos/hal_service.proto). The device needs the gRPC and Protocol Buffers libraries. Give the listen address as the argument:

```bash
/tmp/acu-test/bin/hal_server 127.0.0.1:50051
```

Set `HAL_TLS_CERT` and `HAL_TLS_KEY` to use TLS, and `HAL_TLS_CA` to also require client certificates. Configure both before you let other machines connect.

## Use the library

Check out Polaris-HAL next to your project and add it with CMake, as Polaris-Client does:

```cmake
find_package(Threads REQUIRED)
add_subdirectory(../Polaris-HAL hal_build EXCLUDE_FROM_ALL)
target_link_libraries(my_app PRIVATE acu_full_test)
```

Each module has a class, such as `GpioTesting` in `gpio_lib/gpio_lib.h`. Create one and call `runTests(TestMode::SINGLE_SHOT, callback)`; the callback receives the list of results.

### Packages

`make docker-package` writes `polaris-hal_1.0_arm64.deb` and a matching `.ipk` to `build/cross/`. The IPK file is the same package under another name. Packages contain the libraries, headers, test programs and `hal_server`. They do not list gRPC and Protocol Buffers as dependencies, so install those yourself.

## Commands

| Command | Purpose |
|---|---|
| `make setup` | Check Docker, add buildx and ARM64 emulation |
| `make build` | Build in Docker |
| `make test` | Build and run all tests in Docker |
| `make list` | List the built programs |
| `make deploy-a IP_A=<ip>` | Build and copy to a device (`deploy-b` and `IP_B` for a second one) |
| `make run-a IP_A=<ip> <program>` | Deploy and run one program |
| `make docker-package` | Build the DEB and IPK packages |
| `make ci` | Run the pipeline stages from `.basecamp.yml` |
| `make clean` | Remove `build/` |
| `make help` | List every target |

If you change `docker/Dockerfile`, run `make -C docker build`. The other targets reuse an existing image.

## Testing

```bash
make test
```

This runs every test program with CTest under ARM64 emulation. Most modules need real hardware, so their results only count on a device.

## Repository layout

| Path | Contents |
|---|---|
| `src/` | Modules, shared base classes and platform constants |
| `protos/` | Message and service definitions, module list, gRPC server and client |
| `tests/` | One test program per module |
| `docker/` | Build image |
| `cmake/` | Packaging helpers |

`build/` is created by the build and is not committed.

## How it fits

![How Polaris-HAL fits in](docs/diagrams/system.drawio.svg)

- [Polaris-Client](https://github.com/soccentric-polaris/Polaris-Client) links the library and runs the modules on the device.
- [Polaris-Server](https://github.com/soccentric-polaris/Polaris-Server) generates its gRPC code from `protos/`.
- [Polaris-PySDK](https://github.com/soccentric-polaris/Polaris-PySDK) generates its Python bindings from `protos/`.
- [meta-polaris](https://github.com/soccentric-polaris/meta-polaris) builds the library into the device image.

## Documentation

- [Getting started](docs/getting-started.md)
- [Overview and earlier notes](docs/overview.md); parts are out of date
- [Interface definitions, and how to add a module](protos/README.md)
- [Changelog](CHANGELOG.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems as described in [SECURITY.md](SECURITY.md), not in a public issue.

## License

Dual licensed: AGPL-3.0-only ([LICENSE](LICENSE)) or a [proprietary license](LICENSE-PROPRIETARY.md). Third-party code keeps its own license.
