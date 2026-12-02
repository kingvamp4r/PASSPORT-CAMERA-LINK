# Passport Camera Link

Passport Camera Link is an early-stage firmware project to turn a FoloToy AI Passport into a standalone Wi-Fi controller for compatible Canon cameras using Canon's Camera Control API (CCAPI).

## Project status

The public branch contains the Phase 2 build baseline for the ESP32-C3 target. It pins the official FoloToy firmware as a Git submodule to retain the board support package (BSP), dependency lockfile, and validation workflow. Camera control and a dedicated UI are planned. See the [Phase 2 build notes](docs/phase-2.md) for the baseline details.

## Build the upstream demo

From the repository root, initialize the pinned submodule. Then activate ESP-IDF 5.5.3 and run the upstream validation script.

```sh
git submodule update --init --recursive
cd upstream/ai-passport
./tools/validate.sh
```

This builds the official demo without flashing the device. The upstream FoloToy firmware is MIT-licensed.

## Roadmap

- Develop a CCAPI client against a synthetic camera server, with capability discovery, bounded JSON parsing, and a configurable endpoint.
- Add connection management, camera state, and a dedicated UI after measuring device behavior and memory use.
- Validate direct camera Wi-Fi provisioning and compatibility on hardware.

Keep Wi-Fi credentials and camera addresses in local configuration.
