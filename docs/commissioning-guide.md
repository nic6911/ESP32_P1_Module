# Commissioning an ESP32 P1 Reader in Home Assistant

This guide sets up the ESP32-C3 P1 reader with **Home Assistant's built-in
DSMR Smart Meter integration**. The reader forwards the meter's P1 serial data
through ESPHome; Home Assistant does the parsing and creates the entities.

**No YAML editing is required for the customer.** The board comes with generic
firmware (or can be flashed once with the file in `firmware/`).

> **Tested target:** Danish smart meters with a P1 RJ12 port speaking
> DSMR/ESMR 5, validated on a **Landis+Gyr E360** (`LGF5E360`). Other meter types
> and ports are described in [Meter compatibility](meter-compatibility.md).

---

## Requirements

| Item | Requirement |
|---|---|
| Home Assistant | **2026.6 or newer** for DSMR over ESPHome serial proxies (tested on 2026.12.2) |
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

During development a build was validated with ESPHome 2026.10.2:

- Configuration valid and compiled for `esp32-c3-devkitm-1`
- RAM: about 32 %
- Flash: about 49 %

> The P1 cable may stay connected while flashing over USB-C.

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

## Step 5 — Add the reader to Home Assistant

1. In Home Assistant go to **Settings → Devices & services**.
2. Home Assistant normally shows a discovered **ESPHome** device named
   **P1 Reader**. Choose **Add / Configure**.
3. If it is not discovered, choose **Add integration → ESPHome** and enter
   `p1-reader.local` (or the reader's IP address), port `6053`. The generic
   firmware has no API encryption key.
4. Wait until the ESPHome device is loaded. The P1 module itself has no user
   entities to configure; it only provides the serial port.

---

## Step 6 — Add the DSMR Smart Meter integration

1. Go to **Settings → Devices & services → Add integration**.
2. Search for **DSMR Smart Meter**.
3. In the serial port list, select **P1 port** under **Serial proxies**
   (shown as belonging to the P1 Reader ESPHome device).
4. Choose **DSMR version: DSMR 5**.
5. Submit and wait for the first telegram. Home Assistant validates the
   connection and meter ID, then creates the entities.

If the serial proxy port is not listed:

- Make sure the ESPHome device is online and loaded in Home Assistant.
- Refresh the serial port list, or reload the ESPHome integration.
- Confirm Home Assistant is on 2026.6 or newer.

No decryption key is requested for DSMR 5 meters.

### What you should see

Within a few seconds the DSMR device appears with entities that match what the
meter actually sends, for example:

- Energy consumed / produced, total and tariff registers
- Power consumed / produced
- Voltage and current per phase
- Power per phase (on polyphase meters)
- Gas / water / heat if exposed through the meter's M-Bus channels
  (these values often update only every 5 minutes)

Fields the meter does not send are simply not created.

---

## Step 7 — Add to the Energy dashboard (optional)

Go to **Settings → Dashboards → Energy** and add:

- Grid consumption: the meter's total energy consumed sensor
- Return to grid: energy produced sensor (if you have solar or export)

Use the kWh sensors, not the power sensors.

---

## Troubleshooting

| Symptom | Likely cause | What to do |
|---|---|---|
| DSMR config flow says **cannot communicate** | P1 port closed, wrong cable, wrong meter version, or no telegrams | Check P1 activation with netselskab; confirm meter version `DSMR 5`; check cable is in the P1 port and pushed in fully |
| No serial proxy port in DSMR | ESPHome device not added/online | Add/reload the ESPHome device; reload the ESPHome integration; refresh the port list |
| Reader keeps rebooting or dropping Wi-Fi | P1 port cannot supply enough current | Connect USB-C; move closer to Wi-Fi or improve signal |
| Some entities are missing | Meter does not send those OBIS fields | Normal; only fields present in the telegram are created |
| Gas/water readings do not change | Submeter updates are slow | Danish/Dutch P1 submeter values typically update every 5 minutes; wait and check |
| Values look wrong or entities are unavailable | Wrong DSMR version or port settings | Reconfigure the DSMR integration and ensure **DSMR 5** is selected |
| Works only once after a meter change/reboot | P1 port may have been disabled | Ask netselskab to re-enable the P1 port |
| Home Assistant version too old | Serial proxies need HA 2026.6+ | Update Home Assistant and ESPHome add-on |

Live logs from the reader (over the network) can be viewed with:

```powershell
esphome logs p1_reader_serial_proxy.yaml --device p1-reader.local
```

(Or use the ESPHome device page in Home Assistant.)

---

## Fallback: standalone ESPHome firmware

If you cannot use Home Assistant's DSMR integration or want native ESPHome
entities, use `firmware/p1_esp32_standalone.yaml`. It uses the built-in ESPHome
`dsmr` component with fixed sensors and requires Wi-Fi credentials in
`secrets.yaml` at build time. The recommended serial-proxy setup above is the
zero-YAML customer path.
