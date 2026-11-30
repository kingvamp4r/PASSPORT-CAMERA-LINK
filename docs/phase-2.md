# Phase 2 baseline

Official upstream commit `c1edee11d69904eb9ff5040f368ad4980f40eeb5`, MIT license. The top-level upstream README is absent at this commit; `docs/README.md` is its documentation index. The upstream project contains BSP in `components/bsp`, application in `main`, and `tests` and `tools` for validation. ESP-IDF 5.5.3 is required by the official gate, while the BSP manifest specifies >=5.5.3,<5.6.0. The lockfile pins LVGL 9.5.0, esp_lvgl_port 2.9.0, button 4.2.0 and esp_codec_dev 1.6.2.

Official validation on macOS arm64 with ESP-IDF 5.5.3 passed host tests and firmware build. Application image 1,525,344 bytes fits 8,323,072-byte factory partition, leaving 0x67b9a0 bytes. Merged image is 1,590,880 bytes. No compiler warnings were found in the captured output. Glyph coverage was skipped because no bundled LVGL font was found. Device testing was not performed.

The observed ESP32-C3 revision 1.1 has 8 MB XMC embedded flash. eFuse summary reports secure boot and flash encryption disabled, and download mode and USB serial download enabled. These observations are specific to the connected unit.

## Restoration considerations

A complete matching raw read is a backup, not a tested restoration. Theoretical restoration requires the same compatible hardware, unchanged security configuration, verified images and a separately authorized flash operation. A full restore overwrites all flash contents including device settings. Before any future recovery, recheck the device identity, flash capacity, security state and backup hash, and consult current esptool 4.13 help for the write command and options. No recovery was performed in Phase 2.

Two separate full 8,388,608-byte reads matched SHA-256 `97e89e0a9060af8e269650e6c542488f4eb5f4cf3344ba01b56cacdc49d49f68`. Images and read metadata are stored privately outside this repository under `~/PCL-private-backup/2026-11-30/`. The original partition table was verified at offset 0x8000 and contains NVS 24 KiB, PHY 4 KiB and factory 8128 KiB. The backup was not restored.
