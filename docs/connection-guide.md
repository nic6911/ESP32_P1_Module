# Connecting the ESP32-C3 P1 Reader

The reader has one **RJ12 P1 socket** and one **USB-C socket**. It reads the
meter's P1 port; it does not transmit to the meter.

![P1 RJ12 pinout](images/p1-rj12-pinout.svg)

> **The one thing to know:** this is the Dutch-style **P1 port** interface
> (RJ12, DSMR/ESMR 5). It is **not** an RJ45 HAN port, not S1, not mBus and not
> an optical port. A HAN/DLMS meter needs different hardware.

---

## The 30-second version

1. Plug an RJ12 P1 cable into the meter's **P1** socket and the reader.
2. Most DSMR 5 meters power the reader from P1. Add **USB-C** if the reader
   restarts or Wi-Fi is unstable.
3. Connect to the **P1 Reader Setup** Wi-Fi and enter your 2.4 GHz Wi-Fi.
4. Add the reader and **DSMR Smart Meter** integration in Home Assistant.

---

## P1 socket pinout

| Pin | Signal | Notes |
|---|---|---|
| 1 | +5 V | Power from the meter (limited current) |
| 2 | Data Request | Held active by the reader hardware |
| 3 | Data GND | Data reference |
| 4 | Not connected | Leave open |
| 5 | Data | Meter → reader, connected to ESP32-C3 RX **GPIO3** |
| 6 | Power GND | Power return |

The board inverts/buffers the meter's open-collector data line to 3.3 V logic
and holds Data Request active, so the meter sends telegrams continuously. No
request GPIO is configured in the firmware.

---

## Cable

- Use an **RJ12 6P6C** P1 cable wired pin-for-pin.
- Some meters (for example the Landis+Gyr E360) have a recessed P1 socket; a
  P1-specific cable or adapter may be needed.
- Do not use an RJ45 Ethernet cable, a HAN cable, a crossover cable, or plug
  into the S1 port.

---

## Power

- **P1 +5 V (pin 1)** powers the board on DSMR 5 meters. The firmware keeps
  Wi-Fi output power at 8.5 dBm to stay within a modest P1 current budget.
- **USB-C** is available when the P1 port cannot supply enough power, for older
  meters, or when Wi-Fi reception at the meter cabinet is weak. USB-C can stay
  connected while the P1 cable is attached.
- If the reader repeatedly drops Wi-Fi or reboots, add USB-C power first.

---

## Physical layout notes

- The P1 port is usually behind a small cover on the meter. Only remove covers
  that the grid company says the customer may open. **Never break a seal.**
- Do not touch meter terminals or work inside the meter board; an authorised
  electrician is required for that.
- The board's RGB LED (GPIO4/5/6) is not used by the current generic firmware.

---

## Firmware settings (for builders)

| Setting | Value |
|---|---|
| Board | `esp32-c3-devkitm-1` |
| Framework | Arduino |
| UART RX | GPIO3 |
| UART TX | none |
| Baud rate | 115200 |
| Framing | 8N1 |
| RX buffer | 1700 bytes |
| Wi-Fi | 2.4 GHz only |
| Fallback AP | `P1 Reader Setup` |

These match the existing working `p1esp32.yaml` setup.
