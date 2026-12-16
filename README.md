# ESPHome Configs

Reusable ESPHome packages, boards, and device configs for personal use and sharing.

## Quick start
1. Start from a file in `devices/` or create a new device YAML.
2. Set the substitutions you need (see the table below).
3. Add shared secrets in `secrets.yaml`.
4. Include packages locally or via GitHub.

## Repository layout
- `boards/` - board and framework presets (ESP-IDF). See `boards/README.md`.
- `devices/` - device configs that assemble packages.
- `packages/` - reusable package fragments (api, wifi, BLE, sensors, etc.).

## Using the packages
You can include packages locally or via GitHub.

Local example:
```yaml
substitutions:
  device_name: "livingroom_sensor"
  device_friendly_name: "Living Room Sensor"
  area: "Living Room"
  wifi_ip_address: "192.168.1.50"
  wifi_auth_mode: "WPA2"
  timezone: "America/Chicago"
  ntp_server: "pool.ntp.org"

packages:
  board: ./boards/idf/esp32dev.yaml
  identity: ./packages/identity.yaml
  api: ./packages/api.yaml
  ota: ./packages/ota.yaml
  wifi: ./packages/wifi.yaml
  common: ./packages/common.yaml
```

GitHub example (for a standalone device config; the files in `devices/` use relative `!include` so they follow the ref and refresh of the package that pulls them in):
```yaml
packages:
  identity: github://asucrews/esphome-configs/packages/identity.yaml@main
  board: github://asucrews/esphome-configs/boards/idf/esp32dev.yaml@main
  api: github://asucrews/esphome-configs/packages/api.yaml@main
  ota: github://asucrews/esphome-configs/packages/ota.yaml@main
  wifi: github://asucrews/esphome-configs/packages/wifi.yaml@main
  common: github://asucrews/esphome-configs/packages/common.yaml@main
```

## Package catalog

Core:
- `packages/identity.yaml`, `packages/identity_dio.yaml` - node identity (`identity_dio.yaml` is an alias of `identity.yaml` kept for existing device URLs; flash mode comes from the board, DIO on these boards).
- `packages/api.yaml` - encrypted ESPHome API.
- `packages/ota.yaml` - OTA password.
- `packages/wifi.yaml` - WiFi + captive portal.
- `packages/wifi_epl.yaml` - WiFi for Everything Presence Lite (no power save, AP SSID uses `friendly_name`).
- `packages/common.yaml` - uptime, WiFi signal, internal temp, restart buttons.
- `packages/time.yaml` - SNTP time sync.

Optional:
- `packages/ble.yaml` - BLE stack base.
- `packages/ble_proxy.yaml` - active BLE proxy with scan control.
- `packages/ble_tracker.yaml` - iBeacon config.
- `packages/ble_tracker_s3.yaml` - passive 300/320 ms S3 scanning (pair with `packages/ble_proxy.yaml`).
- `packages/api_ble_tracker.yaml` - API hooks to start/stop scans.
- `packages/i2c_bus_a.yaml` - I2C bus definition.
- `packages/status_led.yaml` - status LED light that blinks on errors.
- `packages/sensors/bh1750_0x23.yaml` - BH1750 lux.
- `packages/sensors/shtcx_0x70.yaml` - SHTCx temperature/humidity with adjustable offsets and `calibrate_temperature` / `calibrate_humidity` actions.
- `packages/esp360_remote_tx.yaml` - 433 MHz RF transmitter pin.
- `packages/esp360_remote_rx.yaml` - 433 MHz RF receiver feeding the RF proxy and firing `esphome.rf_code_received` events on decoded RC-Switch frames (requires "Allow the device to perform Home Assistant actions" enabled for the device in Home Assistant; optional RF pull-up via `rf_rx_pullup`).
- `packages/esp360_remote_ir.yaml` - optional IR receiver/transmitter and IR proxy entities for learning and sending IR codes from Home Assistant.
- `packages/rf_proxy.yaml` - RF proxy transmitter/receiver entities (`infrared_proxy.yaml` is a compatibility alias).
- `packages/api_services/remote_tx.yaml` - `send_rf_raw` API action.

## Device configs
- `devices/template.yaml` - starter template for new devices.
- `devices/ratgdo-v25i.yaml` - ratgdo v2.5i.
- `devices/everything_presence_lite.yaml` - Everything Presence Lite (upstream config + `wifi_epl`).
- `devices/esp360_remote.yaml` - ESP360 remote hub (RF; IR optional via `packages/esp360_remote_ir.yaml`).
- `devices/ble_tracker_s3.yaml` - BLE proxy on ESP32-S3 (passive 300/320 ms scanning, no iBeacon).
- `devices/ble_tracker_c3.yaml` - BLE tracker on ESP32-C3.
- `devices/ble_tracker_c6.yaml` - BLE tracker on ESP32-C6.

## Substitutions used by packages
Set these in your device YAML (or in a shared file you include).

| Substitution | Used by | Purpose |
| --- | --- | --- |
| `device_name` | `packages/identity.yaml`, `packages/identity_dio.yaml`, `packages/esp360_remote_rx.yaml` | ESPHome node name. |
| `device_friendly_name` | `packages/identity.yaml`, `packages/identity_dio.yaml` | Friendly name in HA. |
| `area` | `packages/identity.yaml`, `packages/identity_dio.yaml` | HA area assignment. |
| `friendly_name` | `packages/wifi_epl.yaml` | Fallback AP SSID for EPL. |
| `wifi_ip_address` | `packages/wifi.yaml`, `packages/wifi_epl.yaml` | Static or DHCP target IP. |
| `wifi_auth_mode` | `packages/wifi.yaml`, `packages/wifi_epl.yaml` | Minimum WiFi auth mode. |
| `timezone` | `packages/time.yaml` | Time zone string. |
| `ntp_server` | `packages/time.yaml` | NTP server host. |
| `i2c_sda_pin` | `packages/i2c_bus_a.yaml` | I2C SDA pin. |
| `i2c_scl_pin` | `packages/i2c_bus_a.yaml` | I2C SCL pin. |
| `i2c_frequency` | `packages/i2c_bus_a.yaml` | I2C bus speed. |
| `status_led_pin` | `packages/status_led.yaml` | Status LED GPIO. |
| `ble_uuid` | `packages/ble_tracker.yaml` | BLE beacon UUID. |
| `ble_major` | `packages/ble_tracker.yaml` | BLE beacon major. |
| `ble_minor` | `packages/ble_tracker.yaml` | BLE beacon minor. |
| `rf_tx_pin` | `packages/esp360_remote_tx.yaml` | RF TX GPIO. |
| `ir_tx_pin` | `packages/esp360_remote_ir.yaml` (optional) | IR TX GPIO. |
| `rf_rx_pin` | `packages/esp360_remote_rx.yaml` | RF RX GPIO. |
| `ir_rx_pin` | `packages/esp360_remote_ir.yaml` (optional) | IR RX GPIO. |

## Secrets required
Define these in ESPHome `secrets.yaml` for the common networking pieces (secrets
are not stored in this repo):

| Secret | Used by | Purpose |
| --- | --- | --- |
| `wifi_ssid` | `packages/wifi.yaml`, `packages/wifi_epl.yaml` | WiFi SSID. |
| `wifi_password` | `packages/wifi.yaml`, `packages/wifi_epl.yaml` | WiFi password. |
| `ap_password` | `packages/wifi.yaml`, `packages/wifi_epl.yaml` | Fallback AP password. |
| `api_encryption_key` | `packages/api.yaml` | ESPHome API encryption key. |
| `ota_password` | `packages/ota.yaml` | OTA password. |

## Notes
- BLE proxy packages start scans when an API client connects and stop when all clients disconnect.
- Remote TX exposes the `send_rf_raw` API action; IR is disabled by default and lives in the optional `packages/esp360_remote_ir.yaml` package.

## Add a new board or package

Checklist:
- Create the YAML in `boards/` or `packages/`.
- Add required substitutions or secrets to the tables above.
- If it has unique defaults or constraints, document them in `boards/README.md` or this file.
- Add an example device config (optional but helpful).
- Verify it composes cleanly with `packages/identity.yaml` and `packages/api.yaml`.

## External docs
- ESPHome documentation: https://esphome.io/
- ESPHome packages: https://esphome.io/guides/configuration-types.html#packages
- ratgdo ESPHome config: https://github.com/ratgdo/esphome-ratgdo
- Everything Presence Lite: https://github.com/Everythingsmarthome/everything-presence-lite

## Contributing
See `CONTRIBUTING.md`.

## Code of Conduct
See `CODE_OF_CONDUCT.md`.

## Security
See `SECURITY.md`.

## Changelog
See `CHANGELOG.md`.

## License
See `LICENSE`.
