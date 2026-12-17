# ESP32 P1 Reader

An ESP32-C3 reader for the **P1 port** on smart electricity meters. It is a
compact module that sends the meter's P1 telegrams to Home Assistant over Wi-Fi.

There is **one generic firmware** for every meter. The ESP32 only forwards the
P1 serial data through an ESPHome serial proxy; the companion Home Assistant
integration detects the meter and telegram fields automatically.

1. Flash the generic firmware (or use a pre-flashed board).
2. Join the fallback Wi-Fi hotspot and enter the 2.4 GHz Wi-Fi details.
3. In Home Assistant, add the auto-discovered **P1 Reader** integration.
4. Done. The meter is detected from its telegram and the right entities are
   created. No DSMR version selection and no YAML editing.

The companion integration is
**[nic6911/ha-p1-reader](https://github.com/nic6911/ha-p1-reader)**.

---

## Why a custom integration?

Home Assistant's built-in **DSMR Smart Meter** integration requires the OBIS
equipment identifier line (`0-0:96.1.1`) when validating a DSMR 5 meter. The
validated Danish **Landis+Gyr E360** identifies itself in the telegram header
(`/LGF5E360`) and does not send `0-0:96.1.1`, so the built-in config flow fails
with *Failed to communicate*.

Instead of making a different firmware for that meter, the generic serial-proxy
firmware stays unchanged and the custom **P1 Reader** integration handles:

- Meter detection from the `/XXXZ...` header (vendor, model, DSMR version)
- Any plaintext DSMR P1 telegram fields, regardless of meter brand
- CRC validation and ignoring corrupted telegrams
- Automatic creation of only the sensors present in the telegram
- Reconnects when the ESP32 reboots or Wi-Fi drops

---

## Disclaimer

**Use at your own risk!** The hardware and software have been tested with the
listed meters without issues. Use the correct P1 cable, never break meter
seals, and do not connect the module to S1, mBus or an RJ45 HAN port.

---

## Supported meters (Denmark)

The reader is intended for Danish smart meters that have an **RJ12 P1 port**
speaking the DSMR/ESMR 5 ASCII protocol. It has been validated on a
**Landis+Gyr E360** (`LGF5E360`) in Denmark.

| Meter | Interface | Status |
|---|---|---|
| Landis+Gyr E360 | RJ12 P1 | **Validated** |
| Kamstrup OMNIA with P1/HAN-P1 RJ12 interface | RJ12 P1 | Likely compatible, validate |
| Kamstrup OMNIPOWER with P1 port / HAN-P1 module | RJ12 P1 | Variant-dependent, unverified |
| NES/Echelon 83335 with P1 port | RJ12 P1 | Reported compatible, unverified |
| Meters with only a **HAN port** (RJ45 or Kamstrup HAN module), HEP or MEP | HAN/HEP/MEP | **Not compatible** |
| Older Kamstrup 382/351 with HAN only | HAN | **Not compatible** |

See **[Meter compatibility](docs/meter-compatibility.md)** for details.

### Do I need a key?

- **Danish P1-port DSMR meters: no key is needed.**
- The Danish keys **GPK60 (encryption)** and **GPK61 (authentication)** are for
  **DLMS/COSEM on HAN ports**. They are not used by this P1 reader.
- If your meter only has a HAN port and your grid company asks you to order
  GPK60/GPK61, this board is not the right reader for that meter.

See **[Port activation and keys](docs/port-activation-and-keys.md)**.

---

## Features

- ESP32-C3 with Wi-Fi, USB-C and P1-port power
- P1 UART on RX GPIO3, 115200 8N1, 1700-byte receive buffer
- One generic ESPHome `serial_proxy` firmware: no per-meter firmware
- Companion P1 Reader integration auto-detects meter and telegram fields
- No decryption key needed for Danish P1 DSMR meters
- No YAML editing for customers

---

## Hardware

The board has an RJ12 P1 socket and a USB-C socket. It can be powered from the
P1 port (+5 V) or from USB-C when the meter does not supply enough power.

- Schematic: [electronics/schematic.png](electronics/schematic.png)
- Detailed schematic: [electronics/Schematics.PDF](electronics/Schematics.PDF)
- Hardware sources, 3D files and production data:
  [ESP32-C3-P1-Interface](https://github.com/nic6911/ESP32-C3-P1-Interface)

Wiring and P1 pinout: **[Connection guide](docs/connection-guide.md)**.

---

## Quick start

1. Check your meter has a P1 RJ12 port and is listed in
   [Meter compatibility](docs/meter-compatibility.md).
2. If the P1 port is closed, ask your **netselskab** (grid company) to
   activate it.
3. Connect the module to the meter's P1 port. Use USB-C if P1 power is not
   sufficient.
4. On your phone or computer, join the Wi-Fi network **P1 Reader Setup** and
   enter your 2.4 GHz Wi-Fi details in the captive portal.
5. In Home Assistant, install the
   [P1 Reader integration](https://github.com/nic6911/ha-p1-reader) and add the
   auto-discovered **P1 Reader** (or enter its host/IP manually).
6. Done. The integration detects the meter and creates the entities after the
   first valid telegram.

Full instructions, requirements and troubleshooting:
**[Commissioning guide](docs/commissioning-guide.md)**.

Requirements: **Home Assistant 2026.6 or newer** (ESPHome serial proxies) and
**ESPHome 2026.3 or newer** (`serial_proxy`). Tested with Home Assistant
2026.12.2 and ESPHome 2026.10.2.

---

## Repository layout

```text
ESP32_P1_Module/
  README.md
  docs/
    commissioning-guide.md
    meter-compatibility.md
    port-activation-and-keys.md
    connection-guide.md
    images/
  electronics/
    schematic.png
    Schematics.PDF
  firmware/
    p1_reader_serial_proxy.yaml   # the single generic firmware
    README.md
```

Companion Home Assistant integration:
[nic6911/ha-p1-reader](https://github.com/nic6911/ha-p1-reader)

---

## Firmware

[firmware/p1_reader_serial_proxy.yaml](firmware/p1_reader_serial_proxy.yaml)
exposes the P1 UART as an ESPHome serial proxy. Wi-Fi is configured through the
captive portal, so the same firmware can be pre-flashed for every customer.

Build and flash from source:

```powershell
esphome run firmware/p1_reader_serial_proxy.yaml
```

From Linux/WSL, run ESPHome from a local copy of the `firmware` directory so
build files do not end up in OneDrive. See
[firmware/README.md](firmware/README.md) for build details.

---

## Documentation

- [Commissioning guide](docs/commissioning-guide.md) — customer setup in Home Assistant
- [Meter compatibility](docs/meter-compatibility.md) — which Danish meters work and which do not
- [Port activation and keys](docs/port-activation-and-keys.md) — netselskab, P1 activation, GPK60/GPK61
- [Connection guide](docs/connection-guide.md) — P1 pinout, power and cabling

---

## License

The hardware design files in the upstream
[ESP32-C3-P1-Interface](https://github.com/nic6911/ESP32-C3-P1-Interface)
repository are licensed under CC BY-NC-SA 4.0. See
[electronics/README.md](electronics/README.md).
