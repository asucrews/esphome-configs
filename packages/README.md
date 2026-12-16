# Packages

Reusable ESPHome fragments. These are intended to be composed together in
`devices/` or your own node configs.

## Usage
Include locally or via GitHub.

```yaml
packages:
  identity: ./packages/identity.yaml
  api: ./packages/api.yaml
  ota: ./packages/ota.yaml
  wifi: ./packages/wifi.yaml
```

```yaml
packages:
  identity: github://asucrews/esphome-configs/packages/identity.yaml@main
  api: github://asucrews/esphome-configs/packages/api.yaml@main
  ota: github://asucrews/esphome-configs/packages/ota.yaml@main
  wifi: github://asucrews/esphome-configs/packages/wifi.yaml@main
```

## Package catalog

Core:
- `packages/identity.yaml` - node identity.
- `packages/identity_dio.yaml` - compatibility alias of `identity.yaml` (flash mode comes from the board, DIO on these boards).
- `packages/api.yaml` - encrypted ESPHome API.
- `packages/ota.yaml` - OTA password.
- `packages/wifi.yaml` - WiFi + captive portal.
- `packages/wifi_epl.yaml` - WiFi for Everything Presence Lite (no power save, AP SSID uses `friendly_name`).
- `packages/common.yaml` - uptime, WiFi signal, internal temp, restart buttons.
- `packages/time.yaml` - SNTP time sync.

Connectivity:
- `packages/ble_tracker_s3.yaml` - passive 300/320 ms S3 scanning (no proxy block; pair with `packages/ble_proxy.yaml`).
- `packages/car_tag_presence.yaml` - reusable car presence (15s timeout) and filtered RSSI; pass `car_name`, `car_id`, `car_uuid` via remote `files: [{path: packages/car_tag_presence.yaml, vars: {...}}]`. Include once per car; UUIDs belong in host files.
- `packages/ble.yaml` - BLE stack base.
- `packages/ble_proxy.yaml` - active BLE proxy with scan control.
- `packages/ble_switch.yaml` - opt-in runtime Bluetooth enable/disable switch (`RESTORE_DEFAULT_ON`).
- `packages/ble_tracker.yaml` - iBeacon config.
- `packages/api_ble_tracker.yaml` - API hooks to start/stop scans.

Sensors:
- `packages/i2c_bus_a.yaml` - I2C bus definition.
- `packages/sensors/bh1750_0x23.yaml` - BH1750 lux.
- `packages/sensors/shtcx_0x70.yaml` - SHTCx temperature/humidity with adjustable offsets and `calibrate_temperature` / `calibrate_humidity` actions.

Indicators:
- `packages/status_led.yaml` - status LED light that blinks on errors.

Remotes:
- `packages/esp360_remote_tx.yaml` - 433 MHz RF transmitter pin.
- `packages/esp360_remote_rx.yaml` - 433 MHz RF receiver feeding the RF proxy and firing `esphome.rf_code_received` events on decoded RC-Switch frames (requires "Allow the device to perform Home Assistant actions" enabled for the device in Home Assistant; optional RF pull-up via `rf_rx_pullup`).
- `packages/esp360_remote_ir.yaml` - optional IR receiver/transmitter and IR proxy entities for learning and sending IR codes from Home Assistant.
- `packages/rf_proxy.yaml` - RF proxy transmitter/receiver entities (`infrared_proxy.yaml` is a compatibility alias).
- `packages/api_services/remote_tx.yaml` - `send_rf_raw` API action.
