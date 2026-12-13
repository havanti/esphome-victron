> [!TIP]
> ### ☕ Unterstützung
> Wem die Weiterpflege dieses Forks hilft (Fixes, ESPHome-Updates, Doku und Support laufen in meiner Freizeit), der darf mir gern einen Kaffee ausgeben:
> **[paypal.me/rzaenger](https://paypal.me/rzaenger)** (kein Muss, ein Stern ⭐ freut genauso).

<div align="center">

# ESPHOME-VICTRON

**Why guess battery when ESP32 read Victron for you?**

[![Stars](https://img.shields.io/github/stars/havanti/esphome-victron?style=flat-square&color=yellow)](https://github.com/havanti/esphome-victron) [![ESPHome](https://img.shields.io/badge/ESPHome-%E2%89%A52026.11.3-blue?style=flat-square)](https://esphome.io) [![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg?style=flat-square)](LICENSE)

[Geräte](#unterstützte-geräte) • [Schnellstart](#schnellstart) • [Bind-Keys](#bind-keys-auslesen) • [Beispiel](#beispielkonfiguration) • [GATT & Scanner](#weitere-komponenten) • [MQTT](#geht-das-auch-über-mqtt-statt-der-home-assistant-api) • [FAQ](#faq) • [Changelog](CHANGELOG.md)

🇩🇪 Deutsch | [🇬🇧 English](README.en.md)

</div>

> [!IMPORTANT]
> **Neu:** Läuft auch über MQTT statt der Home Assistant API. [So geht's](#geht-das-auch-über-mqtt-statt-der-home-assistant-api)

## Schnellstart

1. **ESP32 vorbereiten** → ein BLE-fähiges Board (z.B. [M5Stack Atom Lite](https://docs.m5stack.com/en/core/Atom-Lite)) im Empfangsbereich der Victron-Geräte
2. **Bind-Keys auslesen** → in der VictronConnect-App pro Gerät ([Anleitung unten](#bind-keys-auslesen))
3. **YAML zusammenstellen** → vom [Minimalbeispiel](#beispielkonfiguration) ausgehen; MAC + Bind-Key über `!secret` einbinden
4. **Flashen** → `esphome run <deine-config>.yaml`

Probleme bei der Inbetriebnahme? → [Warum kommen keine Daten?](#warum-kommen-keine-daten)

---

## Danksagungen

Großer Dank an **[Fabian Schmidt](https://github.com/Fabian-Schmidt)** für das ursprüngliche
[esphome-victron_ble](https://github.com/Fabian-Schmidt/esphome-victron_ble)-Repository.
Dieses Projekt ist ein Fork seiner Arbeit — die gesamte Protokollimplementierung,
das Decoding der einzelnen Gerätetypen und die ausführliche Dokumentation stammen von ihm.
Ohne sein Engagement gäbe es nichts davon.

Außerdem danke an Victron Energy für die [öffentliche Dokumentation des Advertising-Protokolls](https://communityarchive.victronenergy.com/questions/187303/victron-bluetooth-advertising-protocol.html).

---

## Was dieser Fork anders macht

Der Fork ist bewusst minimal-invasiv und bleibt nahe am Original:

- **ESP-IDF only** — Arduino-Framework wird abgewiesen
- **C99-Integer-Typen** durchgehend (`uint8_t` statt `u_int8_t`) — kompiliert sauber unter ESP-IDF 5.x
- **Bugfix BinarySensor**: `publish_state("")` in Default-Zweigen entfernt (löste fälschlich `true` aus)
- **Bind-Keys = Secrets**: MAC-Adressen und Bind-Keys nur über `!secret`, nie direkt in eine YAML schreiben

Alle Gerätetypen, Sensoren, Trigger und Automation-Hooks aus dem Original sind erhalten,
spätere Änderungen stehen im [CHANGELOG](CHANGELOG.md).

---

## Unterstützte Geräte

| Familie | Gerätetypen |
|---|---|
| **Battery Monitor** | SmartShunt, BMV-700/702/712, Smart Battery Sense, DC Energy Meter |
| **Solar Charger** | BlueSolar / SmartSolar MPPT (alle dokumentierten Modelle) |
| **Inverter** | Phoenix Inverter, Inverter RS |
| **DC/DC** | Orion XS, DC/DC Converter |
| **Charger** | Blue Smart, AC Charger |
| **Lithium / BMS** | SmartLithium, Lynx Smart BMS |
| **Multi** | Multi RS |
| **Schutz** | Smart Battery Protect |
| **Bus** | VE.Bus |

> **Hinweis Blue Smart Charger:** Firmware ≥ v3.61, VictronConnect ≥ v6.10beta14 erforderlich.

Welche Record-Typen dekodiert werden, steht in [`components/victron_ble/victron_ble.h`](components/victron_ble/victron_ble.h)
(Enum `VICTRON_BLE_RECORD_TYPE`).

---

## Hardware

Plug & Play — keine Verkabelung. Ein BLE-fähiger ESP32 im Empfangsbereich der Victron-Geräte
genügt. Empfehlung: **M5Stack Atom Lite** — kompakt, günstig, ESP-IDF-tauglich, dient
gleichzeitig als [ESPHome Bluetooth Proxy](https://esphome.io/components/bluetooth_proxy/)
für weitere BLE-Geräte (nur mit der Home Assistant API).

---

## Bind-Keys auslesen

Pro Victron-Gerät werden zwei Werte benötigt:

- **MAC-Adresse** — Bluetooth-Adresse des Geräts
- **Bind-Key** — AES-Verschlüsselungsschlüssel (32-stelliger Hex-String)

In der [VictronConnect-App](https://www.victronenergy.com/support-and-downloads/software) (≥ v5.93):

| Schritt | Screenshot |
|---|---|
| 1. Gerät verbinden, **Settings** öffnen | <img src="img/VictronApp_00_Settings.png" width="200"> |
| 2. **Product Info** öffnen | <img src="img/VictronApp_01_ProductInfo.png" width="200"> |
| 3. **Instant readout via Bluetooth** aktivieren, **SHOW** unter *Encryption data* drücken, dort stehen MAC-Adresse und Bind-Key | <img src="img/VictronApp_03_EncryptionData.png" width="200"> |

> **Wichtig:** Solange das Gerät über VictronConnect verbunden ist, sendet es **keine**
> Advertisements. Nach Auslesen der Daten App schließen / Verbindung trennen.

> **Bind-Key falsch?** Ein Schlüssel mit falscher Länge wird schon beim Kompilieren abgelehnt,
> er muss exakt 32 Zeichen haben. Die App bricht den Schlüssel manchmal in einer unsichtbaren
> zweiten Zeile um, deshalb über die Zwischenablage-Schaltfläche kopieren. Bei nur 31 Zeichen
> muss der Bluetooth-PIN am Gerät zurückgesetzt werden. Passt der Schlüssel nicht zum Gerät,
> erscheint erst mit `logger: level: VERBOSE` die Meldung `Incorrect Bindkey. Must start with XX`.

---

## Beispielkonfiguration

Minimal, mit WLAN und Home Assistant API:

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
wifi_ssid: "MeinWLAN"
wifi_password: "MeinPasswort"
api_encryption_key: "32-Byte-Base64-Schlüssel"   # openssl rand -base64 32
smart_shunt_mac_address: "AA:BB:CC:DD:EE:FF"
smart_shunt_encryption_key: "0123456789abcdef0123456789abcdef"
```

Alle Sensoren, Binärsensoren, Textsensoren und Trigger im Überblick zeigt
[`victron_ble.yaml`](victron_ble.yaml). Die Datei hat kein WLAN und keine API, sie dient zum
Nachschlagen und Kompilieren.

---

## Weitere Komponenten

### `victron_ble_connect` — Werte per GATT-Verbindung

Statt die Advertisements mitzulesen, baut `victron_ble_connect` eine Bluetooth-Verbindung zum
Gerät auf und liest die Werte über GATT, ohne Bind-Key. Dazu muss in der VictronConnect-App unter
*Product info* der **Bluetooth GATT service** eingeschaltet sein:

<img src="img/VictronAppEnableGATT.png" width="200" alt="VictronConnect: Bluetooth GATT service aktivieren">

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

Verfügbar sind `state_of_charge`, `voltage`, `power`, `current`, `ah`, `starter_battery_voltage`,
`remaining_time` sowie `val2` bis `val4`. Mit `notify: true` (Standard) schickt das Gerät Änderungen
selbst, dann sind höchstens 7 Sensoren erlaubt. `update_interval` steht standardmäßig auf `2min`.

Für ein Gerät entweder `victron_ble` oder `victron_ble_connect` nutzen: Wie bei der App sendet
das Gerät während einer Verbindung wahrscheinlich keine Advertisements.

### `victron_scanner` — MAC-Adresse finden

`victron_scanner:` ohne weitere Optionen meldet im Log (Level INFO) jeden gefundenen
SmartShunt 500A/50mV mit Namen und MAC-Adresse. Andere Modelle erkennt der Scanner nicht.

---

## Voraussetzungen

- **ESP32** (Classic, S3, C3 oder C6 — alles mit Bluetooth LE)
- **Framework:** ESP-IDF (Arduino wird abgewiesen)
- **ESPHome** ≥ 2026.11.3
- **VictronConnect-App** ≥ 5.93 zum Auslesen der Bind-Keys

---

## FAQ

### Welche Sensoren sind für mein Gerät verfügbar?

Jedes Victron-Gerät sendet genau einen Record-Typ. Die möglichen `type:`-Werte stehen in
[`sensor/__init__.py`](components/victron_ble/sensor/__init__.py),
[`binary_sensor/__init__.py`](components/victron_ble/binary_sensor/__init__.py) und
[`text_sensor/__init__.py`](components/victron_ble/text_sensor/__init__.py). Anhaltspunkt: was die VictronConnect-App auf der Übersichtsseite (vor dem
Verbinden) zeigt, kommt auch im Advertisement.

### Wie begrenze ich die Update-Rate?

ESPHome-Standard-Filter:

```yaml
- platform: victron_ble
  victron_ble_id: SmartShunt1
  name: "Battery Current"
  type: BATTERY_CURRENT
  filters:
    - throttle_average: 60s
    - timeout: 120s
```

Siehe [ESPHome Sensor Filters](https://esphome.io/components/sensor/#sensor-filters).

### Warum kommen keine Daten?

- VictronConnect-App muss vom Gerät getrennt sein (das Gerät schickt sonst keine Advertisements)
- Bind-Key passt zum Gerät? Mit `logger: level: VERBOSE` erscheint sonst `Incorrect Bindkey`
- ESP32 in Reichweite? Mit `logger: level: DEBUG` erscheint pro Nachricht `Received … message`
- `esp32_ble_tracker` aktiviert?

### Geht das auch über MQTT statt der Home-Assistant-API?

Ja. Die Komponenten enthalten keinen API-Code, statt `api:` reicht ein `mqtt:`-Block,
Home Assistant legt die Sensoren dann über die MQTT-Discovery an. Fehlt ein Wert, melden
die Sensoren `NAN`, deshalb `publish_nan_as_none: true` setzen, sonst kommt in Home
Assistant der Text „nan“ an:

```yaml
mqtt:
  broker: !secret mqtt_broker
  username: !secret mqtt_username
  password: !secret mqtt_password
  discovery: true
  publish_nan_as_none: true
  reboot_timeout: 0s   # ohne Broker nicht alle 15 Minuten neu starten
```

Der [Bluetooth Proxy](https://esphome.io/components/bluetooth_proxy/) braucht die API
und entfällt mit MQTT. Ein `ota:`-Block mit `encryption: {}` übernimmt den Schlüssel von
`api:`, ohne API braucht er einen eigenen `key:`.

---

## Feedback & Tests

Rückmeldungen sind willkommen, vor allem zu Geräten, die hier noch niemand getestet hat. Bitte ein
[Issue](https://github.com/havanti/esphome-victron/issues) mit Gerätetyp, Firmware und Log öffnen.

---

## Lizenz

Dieses Projekt steht unter der GPL-3.0, siehe [LICENSE](LICENSE). Es ist ein Fork von
[esphome-victron_ble](https://github.com/Fabian-Schmidt/esphome-victron_ble) von Fabian Schmidt
(ebenfalls GPL-3.0) und wird seit April 2026 von havanti verändert. Die Änderungen stehen im
[CHANGELOG](CHANGELOG.md).

## Markenhinweis

Victron Energy ist eine Marke der Victron Energy B.V. Dieses Projekt ist eine unabhängige
Open-Source-Initiative, steht in keiner Verbindung zu Victron Energy und wird von Victron Energy
weder empfohlen noch unterstützt. Der Name „Victron“ dient hier ausschließlich der technischen
Identifikation und Kompatibilitätsbeschreibung.

## Haftungsausschluss

Die Nutzung erfolgt auf eigene Gefahr. Diese Software wird „wie besehen“ ohne jegliche
Gewährleistung bereitgestellt. Die Autor(en) übernehmen keine Haftung für Schäden an Batterien,
Ladetechnik, Fahrzeugen oder sonstigem Eigentum, die durch Nutzung, Fehlkonfiguration oder
Software-Fehler entstehen.
