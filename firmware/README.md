# Firmware

## Recommended: serial proxy

**File:** `p1_reader_serial_proxy.yaml`

This is the customer-facing generic firmware:

- ESP32-C3 (`esp32-c3-devkitm-1`, Arduino framework)
- UART RX GPIO3, 115200 8N1, 1700-byte RX buffer
- `serial_proxy` exposes the UART to Home Assistant as **P1 port**
- Wi-Fi via captive portal (`P1 Reader Setup`) — no compile-time credentials
- No meter parser, no key storage, no per-customer YAML

### Build and flash

```powershell
esphome run p1_reader_serial_proxy.yaml
```

The first flash needs USB-C (the board appears as a USB serial/JTAG device).
After Wi-Fi is configured, later updates can use ESPHome OTA.

### Requirements

- ESPHome 2026.3+ for `serial_proxy` (validated with **2026.10.2**)
- Home Assistant 2026.6+ for DSMR over ESPHome serial proxies (tested with
  **2026.12.2**)

### Validation

Validated with ESPHome 2026.10.2 for `esp32-c3-devkitm-1`:

- Configuration valid
- Compiled successfully
- Flash usage: about 49 %
- RAM usage: about 32 %

Real-meter validation on the Landis+Gyr E360 is pending a test session with
the board on COM5 connected to the meter.

---

## Fallback: standalone ESPHome `dsmr`

**File:** `p1_esp32_standalone.yaml`

Classic ESPHome `dsmr` configuration with a fixed sensor list. Use it only if
you do not want to use the serial-proxy + Home Assistant DSMR setup.

It requires compile-time Wi-Fi credentials in `secrets.yaml`:

```yaml
wifi_ssid: "Your 2.4 GHz SSID"
wifi_password: "Your Wi-Fi password"
```

Encrypted meters are better handled by the recommended serial-proxy firmware:
Home Assistant then asks for the key in its config flow. If you must use this
fallback with an encrypted meter, add `decryption_key: "..."` under `dsmr:`.

### Validation

Validated with ESPHome 2026.10.2 for `esp32-c3-devkitm-1`:

- Configuration valid
- Compiled successfully
- Flash usage: about 51.2 %
- RAM usage: about 32.8 %
