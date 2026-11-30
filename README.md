# Passport Camera Link

ESP32-C3-based independent Canon CCAPI controller. Phase 2 establishes an upstream build baseline. Camera application functionality is not implemented.

## Reproduce the upstream baseline

Initialize the pinned source with `git submodule update --init --recursive`, activate ESP-IDF 5.5.3, then run `./tools/validate.sh` in `upstream/ai-passport`. The official source is MIT licensed. This builds the official demo and does not flash a device.

## Roadmap

Phase 3 should introduce a mock CCAPI server and a small host-tested client with capability discovery, bounded JSON parsing and configurable endpoint. Add connection management, camera state and a new UI incrementally after memory budgets and device behavior are measured. Direct camera Wi-Fi provisioning and real-camera tests require separate validation.

## Decision

Pin the upstream repository as a Git submodule to retain its BSP, lockfile, license and validation workflow. Develop PCL separately against the BSP after its integration requirements are established. The current upstream build is a baseline rather than the PCL application. No credentials or camera endpoint belong in tracked files.
