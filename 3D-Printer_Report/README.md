# 3D Printer — Firmware Recon → Hidden Device → USB Capture → MFA Bypass

**Category:** Multi-stage — Reverse Engineering (ARM firmware) + Web/API enumeration + Forensics (USB PCAP)
**Scenario:** Help Piney Sappington stop a runaway print farm. The admin panel is locked behind two-factor authentication, and the emergency stop is behind that.
**Techniques chained:** ARM firmware analysis → hidden API/device discovery → credential recovery from a camera feed → USB diagnostic PCAP decoded two ways (G-code toolpath **and** HID keystrokes).

![3D Printer challenge brief: stop a print farm whose admin panel is behind two-factor](images/01-challenge-brief.png)

---

## 1. Summary

The target, **HomeForge**, manages a cluster of industrial 3D printers. The dashboard exposes only part of the fleet; the real path to the emergency stop runs through three distinct techniques, each one handing off an artifact to the next:

1. **Firmware analysis** of `firmware_arm.1.2.4.bin` reveals undocumented API routes and a hidden device the dashboard never shows.
2. The hidden **Maintenance** device exposes a camera feed, and the camera is pointed at a sticky note with maintenance credentials — which unlock the restricted Maintenance Center.
3. The Maintenance Center offers a **USB Diagnostic Capture** (`MFA.pcapng`). That single PCAP carries two separate USB data streams:
   - **G-code** sent to a printer — the toolpath, when plotted, *draws* the 2FA code.
   - **HID keyboard** reports — the keystrokes spell out the admin username and password.

With the admin credentials and the 2FA code both recovered from the same capture, the admin panel — and the emergency stop — opens.

The recurring lesson: **every "secret" here was shipped to a place the client could reach** — API names baked into firmware, credentials on a camera feed, and both factors of authentication sitting in a downloadable packet capture.

---

## 2. The dashboard — what's shown vs. what exists

The HomeForge "Industrial Manufacturing Cluster" dashboard lists `Printer1`–`Printer4` (firmware 1.2.4) plus an `MFA` device (firmware 1.2.2, *stalled*, in the Security Operations Center). This is the surface — and the hint warns that a firmware image "says a lot more than the dashboard does."

![HomeForge dashboard showing Printer1-4 and the MFA device](images/02-homeforge-dashboard.png)

---

## 3. Firmware analysis (ARM ELF)

The firmware behind a device often names APIs the dashboard never shows. Despite the `.bin` name, `firmware_arm.1.2.4.bin` is a real **statically-linked, stripped ARM Linux ELF**, so standard tools parse it natively.

### 3.1 Tooling fix — binwalk + capstone version mismatch

`binwalk` initially failed because **capstone 5.x renamed `CS_ARCH_ARM64` to `CS_ARCH_AARCH64`**, newer than this binwalk expected. The fix is to pin capstone to the 4.x line:

![Explanation of the capstone/binwalk version mismatch and the fix](images/03-binwalk-capstone-fix.png)

```bash
pip install 'capstone==4.0.2'   # restores CS_ARCH_ARM64 for this binwalk
```

### 3.2 binwalk inventory

With tooling fixed, `binwalk` confirms the ELF header plus embedded x509 certificates and a blob of mcrypt/blowfish-encrypted data — noise for this objective, but useful context on what the image contains.

![binwalk output: ARM ELF, DER certificates, blowfish-encrypted data, unix paths](images/04-binwalk-output.png)

### 3.3 Pulling API routes with `strings`

Static binaries are noisy, so filtering `strings` to API-looking tokens immediately surfaces the device's REST surface:

![strings | grep api revealing /api/devicelist, /api/feed, /api/status and more](images/05-strings-api-endpoints.png)

Recovered endpoints: `/api/devicelist`, `/api/pause`, `/api/abort`, `/api/print`, `/api/feed`, `/api/status`.

---

## 4. Finding the hidden device

Hitting `/api/devicelist` directly returns **six** devices — one more than the dashboard rendered:

![/api/devicelist returning Printer1-4, MFA, and a hidden Maintenance device](images/06-devicelist-hidden-device.png)

```json
{"devices":["Printer1","Printer2","Printer3","Printer4","MFA","Maintenance"]}
```

`Maintenance` is never shown in the UI. The hint — *"watch how it's used, not just what it prints"* — points at its feed. Querying `/api/feed/Maintenance` returns a video path:

![/api/feed/Maintenance returning /static/Maintenance.mp4](images/07-api-feed-maintenance.png)

```json
{"device":"Maintenance","feed":"/static/Maintenance.mp4"}
```

---

## 5. Credentials from the camera feed

Loading `/static/Maintenance.mp4` shows a camera inside a printer enclosure — pointed directly at a handwritten note left by an engineer:

![Maintenance camera feed showing a note with username maintenance and a password](images/08-maintenance-camera-creds.png)

- **User:** `maintenance`
- **Password:** `t3T9cBZ8X7vmh3JP`
- *Note on the card: "Add to my password manager later."*

A credential that was meant to be private is broadcast on an unauthenticated camera feed.

---

## 6. Into the Maintenance Center

Those credentials authenticate at `/maintenance`:

![Maintenance Login page authenticating as the maintenance user](images/09-maintenance-login.png)

Login reveals the **Maintenance Center**, with per-printer `Power ON` / `Power OFF` controls and, crucially, a **"Download USB Diagnostic Capture"** link on each device:

![Maintenance Center with power controls and USB diagnostic capture links](images/10-maintenance-center.png)

The **MFA** device (firmware 1.2.2, Security Operations Center) carries its own diagnostic capture — this is the one that matters:

![MFA device card with the Download USB Diagnostic Capture link highlighted](images/11-mfa-usb-capture-link.png)

Note that direct power operations on MFA are blocked server-side — the maintenance role is scoped to an internal network and the action returns an allowlist error:

![Power toggle on MFA returning {"device":"MFA","error":"IP not allowed"}](images/12-mfa-ip-not-allowed.png)

So maintenance access alone can't hit the emergency stop. The real objective is the **admin** panel behind 2FA — and the MFA diagnostic capture holds everything needed to reach it.

---

## 7. The USB diagnostic capture

Downloading the MFA capture yields `MFA.pcapng` (alongside the firmware and a zip):

![Downloaded files: firmware_arm.1.2.4.bin, MFA.pcapng, MFA.zip](images/13-downloaded-files.png)

The capture's Protocol Hierarchy is essentially **all USB** (`usb.capdata`). Two different USB device streams are present — a printer receiving G-code, and a keyboard emitting HID reports — and each must be decoded on its own.

---

## 8. Decode A — G-code toolpath → the 2FA code

*(Technique per the "USB PCAP → G-code → image" method.)*

### 8.1 Extract the printer payload

The USB payload bytes are hex, and decoding hex → ASCII yields G-code (`G1 X… Y… E…` movement commands):

![tshark extracting usb.capdata and decoding hex to produce gcode.txt](images/14-extract-gcode-tshark.png)

```bash
tshark -r MFA.pcapng -T fields -e usb.capdata | tr -d '\n:' \
  | perl -ne 's/([0-9a-fA-F]{2})/chr hex $1/ge; print' > gcode.txt
```

The decoded stream is recognizable 3D-printer motion, including extrusion values and a `G92 E0` extruder reset:

![Decoded G-code showing G1 X/Y/E movement commands](images/15-decoded-gcode.png)

### 8.2 Plot it — the flag is the picture

`plot_gcode.py` parses each `G0/G1`, tracks X/Y/E, and draws a segment only where the extruder is actually running (`E` increasing), skipping travel moves:

![plot_gcode.py script that draws only extruding moves](images/16-plot-gcode-script.png)

```bash
python3 plot_gcode.py gcode.txt   # → gcode_plot.png
```

![Running plot_gcode.py: parsed 50888 extruding segments, saved gcode_plot.png](images/17-run-plot-gcode.png)

The rendered toolpath spells out the **2FA code**:

![Plotted toolpath spelling out the code 7694-3018](images/18-toolpath-2fa-code.png)

> **2FA code: `7694-3018`** (also usable as `76943018`)

---

## 9. Decode B — HID keyboard → admin credentials

*(Technique per the "USB PCAP → HID keyboard → credentials" method.)*

The same capture also contains **USB HID keyboard** traffic (`URB_INTERRUPT` transfers). An 8-byte HID report is `[modifier, reserved, key1..key6]`; mapping usage IDs to characters (and honoring Shift via `modifier & 0x22`) reconstructs what was typed.

![tshark extracting usb.capdata piped through hex decode and strings](images/19-extract-hid-strings.png)

Decoding the keystrokes — and applying the captured `Backspace` presses — recovers the admin login that was typed:

![HID keystroke decode with backspace applied, revealing the admin username and password](images/20-hid-keyboard-credentials.png)

From the decode (`=== with [BKSP] applied ===`):

- **Admin password:** `p54sa2mvhlqgkxj1`
- **Admin username:** decodes to `printadmin` — the raw keystream shows `printadnin` followed by a `Backspace` and `m`, i.e. a typo corrected live while typing.

> Both factors now come from the one capture: the **password** from the keyboard stream and the **2FA code** (`7694-3018`) from the printer stream.

---

## 10. Result

With the admin username/password from the HID stream and the 2FA code from the G-code toolpath, the admin panel authenticates — giving access to the controls behind two-factor, including the **emergency stop** that halts the runaway print farm.

**Recovered secrets:**

| Secret | Source | Value |
|---|---|---|
| Maintenance login | Camera feed (`/static/Maintenance.mp4`) | `maintenance` / `t3T9cBZ8X7vmh3JP` |
| Admin password | USB HID keyboard stream in `MFA.pcapng` | `p54sa2mvhlqgkxj1` |
| Admin username | USB HID keyboard stream in `MFA.pcapng` | `printadmin` (typed as `printadnin`␈`m`) |
| 2FA code | USB G-code toolpath in `MFA.pcapng`, plotted | `7694-3018` |

---


