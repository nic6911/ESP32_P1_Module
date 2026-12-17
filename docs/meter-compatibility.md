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
| **Landis+Gyr E360** (`LGF5E360`) | RJ12 P1 | **Validated** with Home Assistant DSMR integration. Reports three-phase power, voltage and current, plaintext, no key. |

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
- **Encryption**: Danish P1 DSMR telegrams in scope are plaintext; no key is
  needed. The encrypted path in Denmark is the DLMS/COSEM HAN interface, which
  this reader does not support.
- **P1 activation**: the port may be closed from the factory. Contact your
  **netselskab** to open it. See
  [Port activation and keys](port-activation-and-keys.md).

---

## Other DSMR markets (secondary)

The recommended firmware is protocol-agnostic: it just proxies the UART, and
Home Assistant's DSMR integration supports several countries/variants. The
hardware is the same Dutch-style RJ12 P1 reader.

| Market | HA DSMR version | Key? | Notes |
|---|---|---|---|
| Netherlands | `5`, `4`, `2.2` | No | P1 plaintext. DSMR 2.2/3 use 9600 7E1; USB-C power likely required. |
| Belgium | `5B` | No | eMUCS-P1; P1 port must be activated by the DSO (Fluvius, Sibelga, ORES, RESA, …). |
| Luxembourg | `MSn` (encrypted Smarty) / `5L` (unencrypted) | Encrypted Smarty only | 32-character per-meter key from the DSO; HA DSMR asks for it in the UI. |
| Sweden | `5S` | No | RJ12 HAN-P1; not validated with this board. |

These variants are supported by Home Assistant's DSMR integration, not
specifically validated with this board. Documentation and support focus on
Danish P1 meters.
