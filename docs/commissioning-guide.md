# Commissioning an ESP32 P1 Reader in Home Assistant

This guide sets up the ESP32-C3 P1 reader with the companion **P1 Reader**
integration: [nic6911/ha-p1-reader](https://github.com/nic6911/ha-p1-reader).

The reader runs one generic ESPHome **serial-proxy** firmware and forwards the
meter's P1 serial data to Home Assistant. The integration detects the meter
from its telegram and creates the matching entities. **No YAML editing, no
per-meter firmware and no manual DSMR version selection are required.**

> **Tested target:** Danish smart meters with a P1 RJ12 port speaking
> DSMR/ESMR 5, validated on a **Landis+Gyr E360** (`LGF5E360`). Other meter
> types and ports are described in [Meter compatibility](meter-compatibility.md).

---

## Requirements

| Item | Requirement |
|---|---|
| Home Assistant | **2026.6 or newer** (ESPHome serial proxies; tested on 2026.12.2) |
| Integration | [P1 Reader](https://github.com/nic6911/ha-p1-reader) (HACS custom repository or manual copy) |
| ESPHome firmware | Generic serial-proxy firmware, built with ESPHome 2026.3+ (tested on 2026.10.2) |
| Meter | RJ12 **P1 port** speaking DSMR/ESMR 5 |
| Wi-Fi | **2.4 GHz** network reachable at the meter |
| Power | P1 port (+5 V) or USB-C if the meter cannot supply enough current |
| Cable | RJ12 P1 cable for your meter (straight pin-for-pin) |

Home Assistant and the ESPHome device must be on the same local network.

---

## Step 1 — Check your meter and P1 port

Look at the electricity meter:

- It needs an **RJ12 P1 port** (a small telephone-style socket). On many Danish
  meters it is behind a small cover marked **P1**.
- Danish meters may also have a **HAN**, **HEP** or **MEP** port. Those are
  different interfaces and do not work with this reader. A HAN port is usually
  RJ45 or a Kamstrup HAN module.
- See [Meter compatibility](meter-compatibility.md) for known models.

The meter should be marked DSMR 5 / ESMR 5 / SMR 5.0, or be a model listed as
compatible.

---

## Step 2 — Check that the P1 port is active

Danish P1 ports are not always open from the factory. If the meter is not
sending data, contact your **netselskab** (grid company — not your electricity
supplier) and ask them to activate the **P1 port**.

- The first activation should be free under the Danish rules.
- Some grid companies offer activation in their online portal; others use a
  form or email.
- Activation time varies from minutes to several days.
- Do not break any seals on the meter.

**You do not need a decryption key for a Danish P1 DSMR meter.** See
[Port activation and keys](port-activation-and-keys.md) for the difference
between P1 and HAN and for the GPK60/GPK61 keys.

---

## Step 3 — Flash / power the reader

### If you received a pre-flashed board

Skip to Step 4.

### If you build from source

From the `firmware` folder on a computer with ESPHome 2026.10.2 or newer:

```powershell
esphome run p1_reader_serial_proxy.yaml
```

Connect the board over USB-C (COM port) when prompted. On first boot it starts
its own Wi-Fi access point because no Wi-Fi credentials are compiled in.

Validated with ESPHome 2026.10.2:

- Configuration valid and compiled for `esp32-c3-devkitm-1`
- RAM: about 32 %
- Flash: about 49 %

### Connect to the meter

1. Plug the RJ12 cable into the meter's **P1** port and the reader.
2. Many DSMR 5 meters power the reader from the P1 port.
3. If the reader restarts, cannot hold Wi-Fi, or your meter is older/power
   limited, connect **USB-C** as well.

Details and pinout: [Connection guide](connection-guide.md).

---

## Step 4 — Configure Wi-Fi (no YAML)

The generic firmware has no Wi-Fi credentials compiled in. On first boot the
setup hotspot starts within a few seconds:

1. On a phone or laptop, connect to Wi-Fi **P1 Reader Setup**.
2. The captive portal normally opens automatically. If not, open
   `http://192.168.4.1` in a browser.
3. Select your **2.4 GHz** Wi-Fi network and enter the password.
4. Save. The reader reboots and joins your network.

The device gets the hostname `p1-reader.local` and is discoverable by Home
Assistant via mDNS.

> If you change Wi-Fi later, the fallback hotspot returns when the reader cannot
> connect to the saved network.

---

## Step 5 — Install the P1 Reader integration

Install [nic6911/ha-p1-reader](https://github.com/nic6911/ha-p1-reader) in
Home Assistant:

- **HACS:** add `https://github.com/nic6911/ha-p1-reader` as a custom
  integration repository, install **P1 Reader**, and restart Home Assistant.
- **Manual:** copy `custom_components/p1_reader` to `config/custom_components/`
  and restart Home Assistant.

The integration only needs to be installed once per Home Assistant instance.

---

## Step 6 — Add the P1 Reader

1. Make sure the reader is powered and connected to its Wi-Fi and the P1 port.
2. Home Assistant normally discovers the reader automatically via ESPHome
   zeroconf. Click **Configure** and confirm with **Submit**.
3. If it is not discovered, go to **Settings → Devices & services → Add
   integration → P1 Reader** and enter the host (`p1-reader.local`) or its IP
   address.
4. The integration opens the ESPHome serial proxy, waits for the first valid
   telegram, detects the meter (for example **Landis+Gyr E360**, DSMR 5) and
   creates the entities.

You do **not** need to add Home Assistant's built-in **DSMR Smart Meter**
integration, choose a DSMR version, or enter a key for a Danish P1 meter. In
fact the built-in DSMR integration rejects this E360 telegram because E360 does
not send the `0-0:96.1.1` equipment identifier line; the custom integration
uses the telegram header instead.

### What you should see

Within a few seconds a **P1 Meter** device appears with entities that match
what the meter actually sends, for example:

- Energy consumed / produced
- Reactive energy consumed / produced
- Power consumed / produced
- Power consumed / produced per phase
- Voltage per phase
- Current per phase
- Frequency, if present

Fields the meter does not send are simply not created. The device page shows
the detected manufacturer and model.

---

## Step 7 — Add to the Energy dashboard (optional)

Go to **Settings → Dashboards → Energy** and add:

- Grid consumption: `P1 Meter Energy Consumed`
- Return to grid: `P1 Meter Energy Produced` (if you have solar or export)

Use the kWh sensors, not the power sensors.

---

## Troubleshooting

| Symptom | Likely cause | What to do |
|---|---|---|
| Integration says **no valid P1 telegram received** | P1 port closed, wrong cable, no power, or meter not sending | Check P1 activation with netselskab; confirm cable is in the P1 port and fully seated; check meter display; try USB-C power |
| No serial proxy found | Wrong firmware or device not running | Flash `firmware/p1_reader_serial_proxy.yaml`; check the ESPHome device is online |
| Reader keeps rebooting or dropping Wi-Fi | P1 port cannot supply enough current | Connect USB-C; move closer to Wi-Fi or improve signal |
| Some entities are missing | Meter does not send those OBIS fields | Normal; only fields present in the telegram are created |
| Entities show unavailable | ESP32 offline or telegrams stopped | Check Wi-Fi, power and the P1 connection; the integration reconnects automatically |
| "Encrypted P1 frames" error | Meter sends encrypted DLMS/HAN frames | This integration currently supports plaintext DSMR P1 meters only |
| Built-in DSMR Smart Meter fails | E360 has no `0-0:96.1.1` line | Use the P1 Reader integration; remove any built-in DSMR entry using the same serial port |
| Works only once after a meter change/reboot | P1 port may have been disabled | Ask netselskab to re-enable the P1 port |

Live logs from the reader (over the network) can be viewed with:

```powershell
esphome logs p1_reader_serial_proxy.yaml --device p1-reader.local
```

(Or use the ESPHome device page in Home Assistant.)
