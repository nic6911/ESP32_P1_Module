# P1 port activation and keys (Denmark)

Two separate things are often mixed up:

1. **Activating the P1 port** — asking your grid company (*netselskab*) to open
   the customer port so the meter sends data.
2. **Decryption keys** — only needed for encrypted protocols such as
   DLMS/COSEM on a HAN port.

For a **Danish P1 DSMR meter**, you normally need **only activation, no key**.

---

## 1. Activate the P1 port

Danish smart meters may have the P1 port disabled from the factory.

1. Find your **netselskab** (the company that owns the meter and grid — not the
   electricity supplier you pay). You can use Green Power Denmark's lookup:
   <https://greenpowerdenmark.dk/vejledning-teknik/nettilslutning/find-netselskab>
   or Elnet's overview: <https://elnet.dk/nettilslutning/find-netselskab>.
2. Ask them to **open/activate the P1 port** (*åbne P1-porten* / *aktivere
   P1-porten*) for your meter.
3. Have your meter number and consumption point number (*aftagenummer*, on your
   electricity bill) ready. Some companies also ask for your address, name and
   the name registered with your supplier.
4. Wait. Depending on the grid company it can take minutes, hours or several
   days. Some have a self-service portal; others use a form or email.

### What to expect

- Under the Danish rules and the 2023 industry standard, first-time activation
  should be **free**. Later changes or meter replacements may have different
  conditions at your grid company.
- You may be able to see on the meter display whether the port is active
  (for example a small arrow next to **P1** or **GP**). Models differ.
- **Never break a meter seal.** Plugging a reader into an accessible P1 socket is
  intended to be done by the customer; opening sealed parts is not.
- A newly installed meter may need a few days before it is registered; do not
  request activation immediately after installation.

### Examples from Danish grid companies

Processes change; always check your own netselskab's current page.

| Grid company (examples) | Typical process |
|---|---|
| Cerius | Order port opening (and any encryption key if you use HAN) online; often handled quickly and free. |
| Radius Elnet | Kamstrup meters; HAN/P1 access and keys are ordered through Radius's forms. |
| Flow Elnet | Newer meters are closed; request opening or receive a code by email, often within 1–2 weeks. |
| N1, TREFOR, DINEL, NOE Net, Elværk, … | Own portals/forms/email; check their "HAN/P1" or "mål data" page. |

---

## 2. Keys: P1 needs none; HAN keys do not apply here

### Danish P1 DSMR meter (supported by this reader)

- Plaintext DSMR/ESMR 5 telegrams.
- **No encryption key and no authentication key are needed.**
- Example: the validated **Landis+Gyr E360** works with the **P1 Reader**
  integration and no key. The integration detects the meter and its DSMR
  telegram fields automatically.
- The integration does not ask for a key for plaintext P1 meters.

### Danish HAN port / DLMS-COSEM meters (not supported by this reader)

If your meter uses its **HAN port** with DLMS/COSEM (for example Kamstrup
OMNIPOWER with HAN module, or older Kamstrup 382/351 meters), the data is
usually encrypted. The grid company supplies two keys for the customer role:

| Key | Purpose |
|---|---|
| **GPK60** | Encryption key |
| **GPK61** | Authentication key |

The notation and delivery format vary by grid company (sometimes called
DLMS/COSEM keys, sometimes delivered as a `0x…` string). They are requested
from the **netselskab** along with activation of the HAN port.

> **Important:** GPK60/GPK61 are for **DLMS/COSEM over HAN**, not for the DSMR
> ASCII P1 port this reader uses. Do not order them for this P1 reader, and do
> not expect them to make a HAN-only meter work with this board. A HAN-only
> meter needs a different reader/adapter (M-Bus/HAN hardware and a DLMS parser).

### When is a key needed on this hardware?

Encrypted DSMR P1 variants (for example a Luxembourg Smarty meter or a
DLMS/HAN meter) are detected by the integration when they send binary DLMS
frames, but they are **not supported yet** — the current integration reports a
clear "encrypted P1 frames" error instead of decrypting them. This is not part
of the Danish P1 target.

---

## Quick checklist

- [ ] Meter has an **RJ12 P1 port** (not RJ45 HAN, HEP or MEP).
- [ ] P1 port is activated by your **netselskab** (if it was closed).
- [ ] No decryption key for Danish P1 DSMR.
- [ ] Reader connected to P1; USB-C added if power is unstable.
- [ ] Home Assistant 2026.6+ and the **P1 Reader** integration installed.
