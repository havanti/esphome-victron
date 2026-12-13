> [!TIP]
> ### ☕ Support
> If the ongoing maintenance of this fork helps you (fixes, ESPHome updates, docs and support all happen in my spare time), feel free to buy me a coffee:
> **[paypal.me/rzaenger](https://paypal.me/rzaenger)** (no obligation, a star ⭐ is just as appreciated).

<div align="center">

# ESPHOME-VICTRON

**Why guess battery when ESP32 read Victron for you?**

[![Stars](https://img.shields.io/github/stars/havanti/esphome-victron?style=flat-square&color=yellow)](https://github.com/havanti/esphome-victron) [![ESPHome](https://img.shields.io/badge/ESPHome-%E2%89%A52026.11.3-blue?style=flat-square)](https://esphome.io) [![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg?style=flat-square)](LICENSE)

[Devices](#supported-devices) • [Quick start](#quick-start) • [Bind keys](#reading-bind-keys) • [Example](#sample-configuration) • [GATT & scanner](#further-components) • [MQTT](#does-this-work-over-mqtt-instead-of-the-home-assistant-api) • [FAQ](#faq) • [Changelog](CHANGELOG.en.md)

[🇩🇪 Deutsch](README.md) | 🇬🇧 English

</div>

> [!IMPORTANT]
> **New:** Also runs over MQTT instead of the Home Assistant API. [How to](#does-this-work-over-mqtt-instead-of-the-home-assistant-api)

## Quick start

1. **Prepare an ESP32** — any BLE-capable board (e.g. [M5Stack Atom Lite](https://docs.m5stack.com/en/core/Atom-Lite)) within range of your Victron devices
2. **Read bind keys** — one per device via the VictronConnect app ([guide below](#reading-bind-keys))
3. **Build YAML** — start from the [minimal example](#sample-configuration); pass MAC + bind key via `!secret`
4. **Flash** — `esphome run <your-config>.yaml`

Commissioning problems? → [Why am I not getting any data?](#why-am-i-not-getting-any-data)

---

## Acknowledgements

Big thanks to **[Fabian Schmidt](https://github.com/Fabian-Schmidt)** for the original
[esphome-victron_ble](https://github.com/Fabian-Schmidt/esphome-victron_ble) repository.
This project is a fork of his work — the entire protocol implementation, decoding of
each device type and the detailed documentation come from him. Without his effort none
of this would exist.

Also thanks to Victron Energy for the [public documentation of the advertising protocol](https://communityarchive.victronenergy.com/questions/187303/victron-bluetooth-advertising-protocol.html).

---

## What this fork changes

The fork is intentionally minimally invasive and stays close to the upstream:

- **ESP-IDF only** — Arduino framework is rejected
- **C99 integer types** throughout (`uint8_t` instead of `u_int8_t`) — clean build under ESP-IDF 5.x
- **BinarySensor bugfix:** `publish_state("")` in default branches removed (incorrectly emitted `true`)
- **Bind keys = secrets:** MAC addresses and bind keys only via `!secret`, never directly in a YAML

All device types, sensors, triggers and automation hooks from the original are preserved,
later changes are listed in the [CHANGELOG](CHANGELOG.en.md).

---

## Supported devices

| Family | Device types |
|---|---|
| **Battery Monitor** | SmartShunt, BMV-700/702/712, Smart Battery Sense, DC Energy Meter |
| **Solar Charger** | BlueSolar / SmartSolar MPPT (all documented models) |
| **Inverter** | Phoenix Inverter, Inverter RS |
| **DC/DC** | Orion XS, DC/DC Converter |
| **Charger** | Blue Smart, AC Charger |
| **Lithium / BMS** | SmartLithium, Lynx Smart BMS |
| **Multi** | Multi RS |
| **Protection** | Smart Battery Protect |
| **Bus** | VE.Bus |

> **Blue Smart Charger note:** firmware ≥ v3.61, VictronConnect ≥ v6.10beta14 required.

The decoded record types are listed in [`components/victron_ble/victron_ble.h`](components/victron_ble/victron_ble.h)
(enum `VICTRON_BLE_RECORD_TYPE`).

---

## Hardware

Plug & Play — no wiring. A BLE-capable ESP32 within range of your Victron devices is
enough. Recommended: **M5Stack Atom Lite** — compact, cheap, ESP-IDF-capable, and works
as an [ESPHome Bluetooth Proxy](https://esphome.io/components/bluetooth_proxy/) for
other BLE devices at the same time (Home Assistant API only).

---

## Reading bind keys

Two values are needed per Victron device:

- **MAC address** — Bluetooth address of the device
- **Bind key** — AES encryption key (32-character hex string)

In the [VictronConnect app](https://www.victronenergy.com/support-and-downloads/software) (≥ v5.93):

| Step | Screenshot |
|---|---|
| 1. Connect to device, open **Settings** | <img src="img/VictronApp_00_Settings.png" width="200"> |
| 2. Open **Product Info** | <img src="img/VictronApp_01_ProductInfo.png" width="200"> |
| 3. Enable **Instant readout via Bluetooth**, press **SHOW** under *Encryption data*, it shows MAC address and bind key | <img src="img/VictronApp_03_EncryptionData.png" width="200"> |

> **Important:** while the device is connected via VictronConnect, it does **not**
> emit advertisements. Close the app / disconnect after reading the data.

> **Bind key wrong?** A key with the wrong length is already rejected at compile time, it must
> have exactly 32 characters. The app sometimes wraps the key onto an invisible second line,
> so use the clipboard button. If only 31 characters appear, reset the device's Bluetooth PIN.
> If the key does not match the device, the message `Incorrect Bindkey. Must start with XX`
> only shows with `logger: level: VERBOSE`.

---

## Sample configuration

Minimal, with Wi-Fi and Home Assistant API:

```yaml
esphome:
  name: victron-ble
  min_version: "2026.11.3"

external_components:
  - source:
      type: git
      url: https://github.com/havanti/esphome-victron
    refresh: always

esp32:
  board: m5stack-atom
  framework:
    type: esp-idf

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password

api:
  encryption:
    key: !secret api_encryption_key

logger:

esp32_ble_tracker:

victron_ble:
  - id: SmartShunt1
    mac_address: !secret smart_shunt_mac_address
    bindkey: !secret smart_shunt_encryption_key

sensor:
  - platform: victron_ble
    victron_ble_id: SmartShunt1
    name: "SmartShunt Battery Voltage"
    type: BATTERY_VOLTAGE
  - platform: victron_ble
    victron_ble_id: SmartShunt1
    name: "SmartShunt Battery Current"
    type: BATTERY_CURRENT
```

`secrets.yaml`:

```yaml
wifi_ssid: "MyWiFi"
wifi_password: "MyPassword"
api_encryption_key: "32-byte-base64-key"   # openssl rand -base64 32
smart_shunt_mac_address: "AA:BB:CC:DD:EE:FF"
smart_shunt_encryption_key: "0123456789abcdef0123456789abcdef"
```

[`victron_ble.yaml`](victron_ble.yaml) shows all sensors, binary sensors, text sensors and
triggers at a glance. It has no Wi-Fi and no API and is meant for reference and compiling.

---

## Further components

### `victron_ble_connect` — values via GATT connection

Instead of listening to advertisements, `victron_ble_connect` opens a Bluetooth connection to the
device and reads the values via GATT, without a bind key. For this, **Bluetooth GATT service** must
be enabled in the VictronConnect app under *Product info*:

<img src="img/VictronAppEnableGATT.png" width="200" alt="VictronConnect: enable Bluetooth GATT service">

```yaml
ble_client:
  - mac_address: !secret smart_shunt_mac_address
    id: smart_shunt_gatt

sensor:
  - platform: victron_ble_connect
    ble_client_id: smart_shunt_gatt
    state_of_charge:
      name: "SmartShunt SOC"
    voltage:
      name: "SmartShunt Voltage"
    current:
      name: "SmartShunt Current"
```

Available are `state_of_charge`, `voltage`, `power`, `current`, `ah`, `starter_battery_voltage`,
`remaining_time` and `val2` to `val4`. With `notify: true` (default) the device pushes changes
itself, then at most 7 sensors are allowed. `update_interval` defaults to `2min`.

Use either `victron_ble` or `victron_ble_connect` for a device: as with the app, the device
probably sends no advertisements while a connection is open.

### `victron_scanner` — find the MAC address

`victron_scanner:` without further options logs (level INFO) every SmartShunt 500A/50mV found,
with name and MAC address. The scanner does not recognise other models.

---

## Requirements

- **ESP32** (Classic, S3, C3 or C6 — anything with Bluetooth LE)
- **Framework:** ESP-IDF (Arduino is rejected)
- **ESPHome** ≥ 2026.11.3
- **VictronConnect app** ≥ 5.93 to read bind keys

---

## FAQ

### Which sensors are available for my device?

Each Victron device emits exactly one record type. The possible `type:` values are in
[`sensor/__init__.py`](components/victron_ble/sensor/__init__.py),
[`binary_sensor/__init__.py`](components/victron_ble/binary_sensor/__init__.py) and
[`text_sensor/__init__.py`](components/victron_ble/text_sensor/__init__.py).
Rule of thumb: whatever the VictronConnect app shows on the overview page (before
connecting) also appears in the advertisement.

### How do I limit the update rate?

Standard ESPHome filters:

```yaml
- platform: victron_ble
  victron_ble_id: SmartShunt1
  name: "Battery Current"
  type: BATTERY_CURRENT
  filters:
    - throttle_average: 60s
    - timeout: 120s
```

See [ESPHome sensor filters](https://esphome.io/components/sensor/#sensor-filters).

### Why am I not getting any data?

- VictronConnect app must be disconnected from the device (otherwise no advertisements)
- Bind key matches the device? Otherwise `logger: level: VERBOSE` shows `Incorrect Bindkey`
- ESP32 within range? With `logger: level: DEBUG` every message logs `Received … message`
- `esp32_ble_tracker` enabled?

### Does this work over MQTT instead of the Home Assistant API?

Yes. The components contain no API code, a `mqtt:` block instead of `api:` is enough
and Home Assistant creates the sensors via MQTT discovery. When a value is missing the
sensors report `NAN`, so set `publish_nan_as_none: true`, otherwise Home Assistant
receives the text "nan":

```yaml
mqtt:
  broker: !secret mqtt_broker
  username: !secret mqtt_username
  password: !secret mqtt_password
  discovery: true
  publish_nan_as_none: true
  reboot_timeout: 0s   # no reboot every 15 minutes while no broker is reachable
```

The [Bluetooth Proxy](https://esphome.io/components/bluetooth_proxy/) needs the API and
is not available with MQTT. An `ota:` block with `encryption: {}` takes its key from
`api:`; without the API it needs its own `key:`.

---

## Feedback & tests

Feedback is welcome, especially for devices nobody has tested here yet. Please open an
[issue](https://github.com/havanti/esphome-victron/issues) with device type, firmware and log.

---

## License

This project is licensed under the GPL-3.0, see [LICENSE](LICENSE). It is a fork of
[esphome-victron_ble](https://github.com/Fabian-Schmidt/esphome-victron_ble) by Fabian Schmidt
(also GPL-3.0) and has been modified by havanti since April 2026. The changes are listed in the
[CHANGELOG](CHANGELOG.en.md).

## Trademark notice

Victron Energy is a trademark of Victron Energy B.V. This project is an independent open-source
initiative, is not affiliated with Victron Energy and is neither endorsed nor supported by Victron
Energy. The name "Victron" is used here solely for technical identification and compatibility.

## Disclaimer

Use at your own risk. This software is provided "as is" without any warranty. The author(s) accept
no liability for damage to batteries, charging equipment, vehicles or other property caused by use,
misconfiguration or software errors.
