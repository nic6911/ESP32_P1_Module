# Firmware

There is **one generic firmware** for all meters.

## Serial proxy firmware

**File:** `p1_reader_serial_proxy.yaml`

- ESP32-C3 (`esp32-c3-devkitm-1`, Arduino framework)
- UART RX GPIO3, 115200 8N1, 1700-byte RX buffer
- `serial_proxy` exposes the UART to Home Assistant as **P1 port**
- Wi-Fi via captive portal (`P1 Reader Setup`) — no compile-time credentials
- No meter parser, no key storage, no per-customer YAML

Meter detection and DSMR parsing happen in the companion Home Assistant
integration: [nic6911/ha-p1-reader](https://github.com/nic6911/ha-p1-reader).
It identifies the meter from the P1 telegram header, parses all present OBIS
fields and creates the matching sensors. No firmware changes are needed when a
customer has a different meter brand.

### Build and flash

```powershell
esphome run p1_reader_serial_proxy.yaml
```

The first flash needs USB-C (the board appears as a USB serial/JTAG device).
After Wi-Fi is configured, later updates can use ESPHome OTA.

### Requirements

- ESPHome 2026.3+ for `serial_proxy` (validated with **2026.10.2**)
- Home Assistant 2026.6+ (ESPHome serial proxies; tested with **2026.12.2**)
- P1 Reader integration installed in Home Assistant

### Validation

Validated with ESPHome 2026.10.2 for `esp32-c3-devkitm-1`:

- Configuration valid
- Compiled successfully
- Flash usage: about 49 %
- RAM usage: about 32 %
- Live-tested on a Danish Landis+Gyr E360 through the P1 Reader integration:
  valid telegrams received and all expected entities update every second.
