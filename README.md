# ESP32-C3 P1 Reader

ESPHome firmware for the ESP32-C3 P1 power-module reader.

- One generic firmware for every meter
- Meter and telegram fields are detected by the companion Home Assistant integration
- No per-meter firmware, no YAML editing for customers
- Validated on **Landis+Gyr E360** in Denmark

[![Open in Marketplace](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=nic6911&repository=ha-p1-reader&category=integration)

**Companion integration:** [P1 Reader](https://github.com/nic6911/ha-p1-reader)  
**Wiring:** [Connection guide](docs/connection-guide.md)  
**Setup:** [Commissioning guide](docs/commissioning-guide.md)  
**Meters:** [Meter compatibility](docs/meter-compatibility.md)

> **Status:** 0.1.0. The firmware provides a serial proxy only; the **P1 Reader**
> integration does meter detection, DSMR parsing and entity creation.
> Danish plaintext P1 is supported; HAN/HEP/MEP and encrypted DLMS are not.

---

## Start here

You need two things: this ESP32 firmware and the P1 Reader integration.

### 1. Check your meter

Your meter needs an **RJ12 P1 port** speaking DSMR/ESMR 5.

- **Validated:** Landis+Gyr E360
- Expected to work: other plaintext DSMR P1 meters with standard OBIS fields
- **Not compatible:** HAN (RJ45/Kamstrup module), HEP, MEP, S1 or mBus

See **[Meter compatibility](docs/meter-compatibility.md)**.

### 2. Activate the P1 port

If the P1 port is closed, ask your **netselskab** (grid company) to activate
it.

- First activation should be free under the Danish rules.
- No decryption key is needed for a Danish P1 DSMR meter.

See **[Port activation and keys](docs/port-activation-and-keys.md)**.

### 3. Flash the ESP32

Use the one generic firmware file:

**[firmware/p1_reader_serial_proxy.yaml](firmware/p1_reader_serial_proxy.yaml)**

If you received a pre-flashed board, skip to step 4.

The short version:

1. Connect the board over USB-C.
2. Run `esphome run p1_reader_serial_proxy.yaml` from the `firmware` folder.
3. Wait for the flash to finish.

There is no per-meter firmware to choose.

### 4. Connect and set up Wi-Fi

1. Plug the reader into the meter's **P1** port.
2. Most DSMR 5 meters power the reader from P1. Add **USB-C** if the reader
   reboots or Wi-Fi is unstable.
3. Join the Wi-Fi hotspot **P1 Reader Setup**.
4. Enter your **2.4 GHz** Wi-Fi details in the captive portal.
5. Wait until the ESPHome device is online.

Detailed wiring and pinout: **[Connection guide](docs/connection-guide.md)**.

### 5. Add it in Home Assistant

1. Install the **[P1 Reader integration](https://github.com/nic6911/ha-p1-reader)**
   using the blue **Open in Marketplace** button above.
2. Home Assistant discovers the reader automatically. Select **Configure** on
   the **P1 Reader** card and confirm with **Submit**.
3. If discovery does not appear, add **P1 Reader** manually and enter the
   reader's host name or IP address.

The integration detects the meter, creates a **P1 Meter** device and adds only
the sensors your meter sends. No DSMR version selection, built-in DSMR
integration or YAML is needed.

That is it.

---

## What you get

A **P1 Meter** device in Home Assistant with the fields present in your meter's
telegram, for example:

- Energy Consumed / Energy Produced (`kWh`)
- Reactive Energy Consumed / Produced (`kVArh`)
- Power Consumed / Power Produced (`W`)
- Power Consumed / Produced per phase (`W`)
- Voltage per phase (`V`)
- Current per phase (`A`)
- Frequency (`Hz`), if present

The device page shows the detected meter, for example **Landis+Gyr E360 (DSMR 5)**.

---

## Supported meters

| Meter | Interface | Status |
|---|---|---|
| Landis+Gyr E360 | RJ12 P1 | **Validated** |
| Kamstrup OMNIA with P1/HAN-P1 RJ12 interface | RJ12 P1 | Likely compatible, validate |
| Kamstrup OMNIPOWER with P1 port / HAN-P1 module | RJ12 P1 | Variant-dependent, unverified |
| NES/Echelon 83335 with P1 port | RJ12 P1 | Reported compatible, unverified |
| HAN (RJ45/Kamstrup module), HEP, MEP | Other | **Not compatible** |

Full list and notes: **[Meter compatibility](docs/meter-compatibility.md)**.

---

## Do I need a key?

- **Danish P1 DSMR meters: no key is needed.**
- **GPK60** (encryption) and **GPK61** (authentication) are for DLMS/COSEM on
  HAN ports. They do not apply to this P1 reader.
- If your meter has only a HAN port, this board is not the right reader.

More details: **[Port activation and keys](docs/port-activation-and-keys.md)**.

---

## Why a custom integration?

Home Assistant's built-in DSMR integration requires the `0-0:96.1.1` equipment
identifier line. The Landis+Gyr E360 identifies itself in the telegram header
(`/LGF5E360`) instead, so the built-in config flow fails with "Failed to
communicate".

The generic firmware stays unchanged and the **P1 Reader** integration handles
the telegram and meter detection.

---

## Hardware

The board has an RJ12 P1 socket and a USB-C socket. It can be powered from the
P1 port (+5 V) or from USB-C.

- [Schematic](electronics/schematic.png) / [full schematic PDF](electronics/Schematics.PDF)
- Hardware source, 3D files and production data:
  [ESP32-C3-P1-Interface](https://github.com/nic6911/ESP32-C3-P1-Interface)

---

## Documentation

- [Commissioning guide](docs/commissioning-guide.md)
- [Meter compatibility](docs/meter-compatibility.md)
- [Port activation and keys](docs/port-activation-and-keys.md)
- [Connection guide](docs/connection-guide.md)
- [Firmware build notes](firmware/README.md)

Requirements: **Home Assistant 2026.6 or newer** and **ESPHome 2026.3 or
newer**. Tested with Home Assistant 2026.12.2 and ESPHome 2026.10.2.

---

## Disclaimer

Use at your own risk. Use the correct P1 cable, never break meter seals, and do
not connect the reader to S1, mBus or an RJ45 HAN port.

## License

The upstream
[ESP32-C3-P1-Interface](https://github.com/nic6911/ESP32-C3-P1-Interface)
hardware design files are licensed under CC BY-NC-SA 4.0. See
[electronics/README.md](electronics/README.md).
