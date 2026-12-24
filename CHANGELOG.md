# Changelog

All notable changes to this repo are documented here.
Last updated: 2026-01-22

## Unreleased
### Added
- Code of Conduct.
- Security policy.
- Weekly GitHub Actions snapshot workflow (tags + releases).
- Add `ESP Connected Channel` diagnostic sensor (`wifi_info` `channel`) to `packages/common.yaml`.
- Add opt-in `packages/ble_switch.yaml` (`switch` platform `ble`, `type: enabled`) for toggling Bluetooth at runtime.

### Changed
- Link Code of Conduct and Security policy from README and CONTRIBUTING.
- Add validation scope guidance to CONTRIBUTING.
- Add a security contact handle.
- Disable MAC suffix naming in identity packages.
- Replace fixed SHTCx 0x70 offsets with adjustable template numbers and humidity clamping.
- Disable WiFi power save mode by default.
- Disable identity package reference in everything_presence_lite device config.
- Mark SHTCx offset numbers as config entities and fix filter indentation.
- esp360_remote: WiFi light power save, WARN logging and a hidden Factory Reset button, set in the device config so other devices are unchanged.
- esp360_remote RF receiver: drop on-device code dumps and the unused `rf_code_received_test` event; tolerance 25%, filter 100 us; pull-up configurable.
- SHTCx: add `calibrate_temperature` / `calibrate_humidity` API actions for per-device offsets.
- Rename `infrared_proxy.yaml` to `rf_proxy.yaml` (old path kept as an alias) and remove commented-out leftovers.
- Remove the duplicate API encryption block from `api_services/remote_tx.yaml`.
- esp360_remote: IR receiver and IR proxy entities (learn/send IR from Home Assistant).
- Status LED package uses the status_led light (blinks on warnings/errors).
- esp360_remote shows Uptime in Home Assistant.
- WiFi info text sensors are diagnostic entities.
- Remove unused `send_ir_raw` and `send_rf_rc_switch_raw` API actions.
- esp360_remote device: include packages with relative `!include` so they follow the caller's `ref` and `refresh`.
- ble_tracker_s3: remove `ble_beacon` from `devices/ble_tracker_s3.yaml` and drop the duplicate `bluetooth_proxy` block from `packages/ble_tracker_s3.yaml` (proxy stays in `packages/ble_proxy.yaml`).
- esp360_remote: move `IR_RX`, `IR_TX`, and the IR proxy entities into optional `packages/esp360_remote_ir.yaml` (replacing `packages/ir_proxy.yaml`) and omit it from `devices/esp360_remote.yaml`; `esp360_remote_rx` and `esp360_remote_tx` keep only RF.
- esp360_remote RF receiver: emit `esphome.rf_code_received` events (`protocol`, `code`, `remote`) on decoded RC-Switch frames, dropping repeats within 500 ms.
- esp360_remote RF receiver: raise `tolerance` from 25% to 60% so off-nominal RC-Switch frames decode (RF proxy unchanged), and document the Home Assistant "Allow the device to perform Home Assistant actions" option.
- esp360_remote RF receiver: filter out short RC-Switch noise decodes (<= 24 bits) and switch deduplication to a 4-slot per-code table (protocol-independent, 1500 ms window).
- esp360_remote: switch `esp32_ble_tracker` to passive scanning (`active: false`) in the device config to stop sending BLE scan requests while keeping GATT proxy connections enabled via `bluetooth_proxy` (`active: true`).
- esp360_remote: set ESP-IDF `advanced` options in the device config (`flash_chip: generic`, `minimum_chip_revision: "3.1"`, `sram1_as_iram: true`) per ESPHome 2026.12 suggestions to save IRAM/binary size.
- Remove the BLE 5.0 sdkconfig option from the C3/C6 board files; ESPHome 2026.12 rejects it with `bluetooth_proxy`.
- Rename deprecated `api: services:` / `- service:` keys to `actions:` / `- action:` in `packages/api_services/remote_tx.yaml` and `packages/sensors/shtcx_0x70.yaml` (action names unchanged).
- Replace deprecated `publish_initial_state` with `trigger_on_initial_state` in `devices/car_tag.yaml`.
- Fix invalid `wifi_auth_mode: "WPA2_PSK"` to `"WPA2"` in `devices/template.yaml`, `devices/seeed_xiao_esp32s3_test.yaml`, and `README.md`.
- Replace `CONFIG_ESP_DEFAULT_CPU_FREQ_MHZ` sdkconfig option with `esp32: cpu_frequency: 160MHZ` in `boards/idf/esp32_c3_devkitc_1.yaml` and `boards/idf/esp32_c6_devkitc_1.yaml`.
- Remove unused `platformio_options: board_build.flash_mode: dio` from `packages/identity_dio.yaml` (ignored by native ESP-IDF builds).
- Trim redundant PSRAM (`CONFIG_SPIRAM_SUPPORT`, `CONFIG_SPIRAM_BOOT_INIT`, `CONFIG_SPIRAM_MODE_QUAD`) and console (`CONFIG_ESP_CONSOLE_USB_SERIAL_JTAG`, `CONFIG_ESP_CONSOLE_UART`) sdkconfig options from `boards/idf/esp32_s3_seeed_xiao.yaml` while keeping raw octal 80 MHz PSRAM and `CONFIG_SPIRAM_USE_MALLOC`.
- Update `README.md` and `packages/README.md` to describe `packages/identity_dio.yaml` as a compatibility alias of `identity.yaml` (flash mode comes from the board).
- Rename `esp32_ble` `id` from `ble` to `ble_device` in `packages/ble.yaml` because ESPHome 2026.12's `ble` component reserves the `ble` name.

## 2026-01-22
### Added
- Expanded README coverage for boards, devices, and packages.
- Device template and contribution guidance.
- Changelog and contribution guide.

### Changed
- Document that secrets live in ESPHome `secrets.yaml` (not this repo).

## 2026-01-21
### Added
- Core packages: identity, api, ota, wifi, time, common.
- Board presets for ESP32 DevKit, ESP32-C3-DevKitC-1, ESP32-C6-DevKitC-1.
- Device configs for Everything Presence Lite, ratgdo v2.5i, ESP360 remote, BLE trackers.
- BLE stack packages (base, proxy, tracker, API scan control).
- Sensor packages for BH1750 and SHTCx with I2C bus setup.
- RF/IR remote TX/RX packages and API services.
- Status LED package.

### Changed
- Standardize package naming and GitHub package references.
- Tune board configs and flash mode options.
- Update WiFi defaults and add fallback AP.
- Refine esp360_remote package composition.

### Fixed
- Typos, filename corrections, and substitution fixes across packages and devices.
