# Meter compatibility

This reader is built for the **P1 port (RJ12)** on smart electricity meters that
send **DSMR/ESMR 5 ASCII telegrams** at 115200 baud, 8N1.

The primary target is **Denmark**. Other DSMR markets are noted at the end.

> **The short rule:** if your meter has a small **RJ12 P1 port** and is marked
> DSMR 5 / ESMR 5 / SMR 5.0 (or is listed below), it should work. If your meter
> has a **HAN**, **HEP** or **MEP** port — especially an RJ45 socket or a
> Kamstrup HAN module — this reader does not fit and does not speak that
> protocol.

---

## Denmark

Danish smart meters can expose consumption data through different customer
ports. The port name and physical connector matter.

| Interface | Connector | Protocol | Works with this reader? |
|---|---|---|---|
| **P1 port** | RJ12 (6P6C) | DSMR/ESMR 5 ASCII, plaintext, 115200 8N1 | **Yes** |
| **HAN port** (RJ45 or Kamstrup HAN module) | RJ45 or 2×3 pin module | DLMS/COSEM (often encrypted, keys GPK60/GPK61) | **No** |
| **HAN-P1 module** (Kamstrup OMNIPOWER) | RJ12 | Variant-dependent push list (M-Bus/DLMS or unencrypted P1 push) | **Only if configured for DSMR P1 output — unverified** |
| HEP / MEP | Different | Different | **No** |
| S1 / mBus / optical | Different | Different | **No** |

### Validated

| Meter | Interface | Result |
|---|---|---|
| **Landis+Gyr E360** (`LGF5E360`) | RJ12 P1 | **Validated** with the P1 Reader integration. Reports three-phase power, voltage and current, plaintext, no key. The telegram identifies itself in the header but has no `0-0:96.1.1` equipment identifier line. |

### Expected / reported compatible (validate before promising)

These meters are reported by other P1-reader vendors or meter documentation to
provide a compatible P1 port, but have not been tested with this board yet:

| Meter | Notes |
|---|---|
| **Kamstrup OMNIA e-meter** with RJ12 P1/HAN-P1 interface | Kamstrup documents the interface as DSMR 5.0.2 electrical standard and unencrypted. Confirm your meter is ordered/configured with the P1 interface. |
| **NES / Echelon 83335** with P1 port | Reported compatible by P1-reader vendors. |
| **Kamstrup OMNIPOWER** with P1 port or HAN-P1 module | Only specific configurations/modules. Many OMNIPOWER deployments use HAN/DLMS and are **not** DSMR P1-compatible. Check with your netselskab before buying. |

### Not compatible

- **Kamstrup OMNIPOWER with HAN module** requiring DLMS/COSEM push or HAN-NVE:
  different protocol, often encrypted. The keys are **GPK60** (encryption) and
  **GPK61** (authentication), obtained from the grid company — but this reader
  cannot use them.
- **Meters with only an RJ45 HAN port** or 2×3 pin HAN module.
- **Older Kamstrup 382M / 382L / 351 C** HAN-only meters.
- **HEP / MEP** ports.
- **Landis+Gyr E120 / E450** (no compatible P1 port).
- **Echelon 83331 / 83334** (Adesto).
- Meters without a local customer port.

### Danish P1 behavior

- **Data**: energy import/export, tariffs, instantaneous power, per-phase
  voltage/current/power when the meter provides them. Gas/water meters connected
  to the electricity meter may appear as M-Bus submeters and update every
  ~5 minutes.
- **Update rate**: DSMR 5 meters often send every second. The Danish industry
  standard requires at least every 10 seconds for newer meters; the actual rate
  depends on the meter and grid company.
- **Meter detection**: the P1 Reader integration reads the telegram header
  (`/LGF5E360` for the E360) and detects vendor, model and DSMR version. No
  manual DSMR version selection is needed, and no per-meter firmware exists.
- **Plaintext**: Danish P1 DSMR telegrams in scope are plaintext; no key is
  needed. The encrypted path in Denmark is the DLMS/COSEM HAN interface, which
  this reader does not support. Encrypted P1 frames are detected and reported
  as unsupported by the current integration.
- **Built-in DSMR integration**: Home Assistant's built-in DSMR Smart Meter
  config flow requires the `0-0:96.1.1` equipment identifier line. The E360
  does not send that line, so the built-in integration reports "Failed to
  communicate". Use the P1 Reader integration instead; it parses the same
  telegram using the header identification.
- **P1 activation**: the port may be closed from the factory. Contact your
  **netselskab** to open it. See
  [Port activation and keys](port-activation-and-keys.md).

---

## Other DSMR markets (secondary)

The firmware is protocol-agnostic: it just proxies the UART. The P1 Reader
integration parses plaintext DSMR P1 telegrams from the OBIS lines and header;
it does not care which country variant produced them, as long as the standard
OBIS codes are used. The hardware is the same RJ12 P1 reader.

| Market | Notes |
|---|---|
| Netherlands | P1 plaintext. DSMR 2.2/3 use 9600 7E1; USB-C power likely required and the current integration opens the port at 115200 8N1. DSMR 4/5 at 115200 8N1. |
| Belgium | eMUCS-P1 plaintext; P1 port must be activated by the DSO (Fluvius, Sibelga, ORES, RESA, …). Some Belgian-specific OBIS fields (capacity tariff) are not mapped yet. |
| Luxembourg | Encrypted Smarty meters need decryption; not supported by the current integration. |
| Sweden | RJ12 HAN-P1; not validated with this board/integration. |

These variants are not specifically validated with this board. Documentation
and support focus on Danish P1 meters.
