# Devices

Device configs assemble shared packages into complete ESPHome nodes. These files
are meant to be small and focused, with most behavior pulled from `packages/`
and `boards/`.

## Usage
Use these as starting points or reference configs. They already use GitHub
package references, so they work from another repo without copying files.

```yaml
packages:
  identity: github://asucrews/esphome-configs/packages/identity.yaml@main
  board: github://asucrews/esphome-configs/boards/idf/esp32dev.yaml@main
  api: github://asucrews/esphome-configs/packages/api.yaml@main
```

## Device list

| File | Purpose | Notes |
| --- | --- | --- |
| `devices/car_tag.yaml` | Powered car iBeacon + API presence | XIAO ESP32-S3; host supplies name, friendly_name, wifi_ip_address and ble_beacon_uuid/major/minor. Uses existing api_encryption_key, ota_password, wifi_ssid and wifi_password secrets. |
| `devices/ble_tracker_s3.yaml` | BLE proxy | ESP32-S3; passive 300/320 ms scanning and active proxy (no iBeacon). |
| `devices/template.yaml` | Starter template | Copy and edit for new devices. |
| `devices/ratgdo-v25i.yaml` | Garage opener (ratgdo v2.5i) | Uses upstream ratgdo config. |
| `devices/everything_presence_lite.yaml` | Room presence sensor | Uses upstream EPL config + `wifi_epl`. |
| `devices/esp360_remote.yaml` | RF hub | Includes RX/TX packages, the RF proxy and API services; IR optional via `packages/esp360_remote_ir.yaml` (off by default); uptime shown; WiFi light power save, passive BLE scanning (active BLE proxy), WARN logging, Factory Reset hidden. |
| `devices/ble_tracker_c3.yaml` | BLE tracker | ESP32-C3 board with proxy + tracker. |
| `devices/ble_tracker_c6.yaml` | BLE tracker | ESP32-C6 board with proxy + tracker. |
