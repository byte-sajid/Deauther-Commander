<p align="center">
  <img src="docs/images/icon.png" alt="Deauther Commander icon" width="120" />
</p>

<h1 align="center">Deauther Commander</h1>

<p align="center">
  <b>RTL8720dn / AmebaD (BW16) wireless assessment firmware + Android USB-OTG console</b><br/>
  <sub>by <a href="mailto:byte.sajid09@gmail.com">byte-sajid</a></sub>
</p>

<p align="center">
  <img alt="License: GPL-3.0" src="https://img.shields.io/badge/License-GPLv3-2ED573?style=for-the-badge&logo=gnu&logoColor=white" />
  <img alt="Firmware" src="https://img.shields.io/badge/Firmware-1.2.0-3DB7FF?style=for-the-badge" />
  <img alt="Android App" src="https://img.shields.io/badge/Android%20App-1.3.0-2ED573?style=for-the-badge&logo=android&logoColor=white" />
  <img alt="Protocol" src="https://img.shields.io/badge/Protocol-1.2.0-B388FF?style=for-the-badge" />
  <img alt="Educational use only" src="https://img.shields.io/badge/Use-Educational%20Only-FFB020?style=for-the-badge" />
  <a href="https://byte-sajid.github.io/Deauther-Commander/"><img alt="Website" src="https://img.shields.io/badge/Website-Landing%20Page-3DB7FF?style=for-the-badge&logo=githubpages&logoColor=white" /></a>
</p>

<p align="center">
  <img src="docs/images/banner.png" alt="Deauther Commander banner" />
</p>

---

> [!WARNING]
> **EDUCATIONAL & AUTHORIZED TESTING ONLY.**
> This project is published **solely for education, research, and authorized
> security testing** on networks you **own** or have **explicit written
> permission** to assess. It must **not** be used for unauthorized access,
> disruption, harassment, or any illegal activity. You are solely responsible
> for your actions and for complying with all applicable laws.

---

## 📥 Download

Grab the latest release from the
[**Releases page**](https://github.com/byte-sajid/Deauther-Commander/releases/latest)
or directly from [`release/`](release/).

| Artifact | Version | Size | SHA-256 |
|---|---|---|---|
| [`DeautherCommander-1.3.0.apk`](release/DeautherCommander-1.3.0.apk) | Android app 1.3.0 | 129 KB | `3325dbc7…ab66fcdc` |
| [`RTL8720dn-Deauther-firmware-1.2.0-bw16.bin`](release/RTL8720dn-Deauther-firmware-1.2.0-bw16.bin) | Firmware 1.2.0 | 700 KB | `2ef4f8a9…2e001edf` |
| [`SHA256SUMS.txt`](release/SHA256SUMS.txt) | — | 203 B | — |

```bash
sha256sum -c SHA256SUMS.txt
```

<details>
<summary><b>Full checksums & APK signing certificate</b></summary>

```text
3325dbc7cb5f5c00d8dc1e027882781e6852cefe0733d043a451b5dbab66fcdc  DeautherCommander-1.3.0.apk
2ef4f8a919756007e482f1d90bab3354d7541ca75dd43ea0d027e27b2e001edf  RTL8720dn-Deauther-firmware-1.2.0-bw16.bin
```

APK signing certificate SHA-256:

```text
B0:C0:75:84:A1:A9:16:19:64:80:CE:24:D5:10:DF:CE:3D:20:B7:29:2A:D9:08:CA:70:42:17:09:A5:BE:E6:38
```

</details>

---

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

### 📡 Firmware 1.2.0 (BW16 / AmebaD)

- 2.4 GHz + 5 GHz network scan
- Deauthentication frame scheduler
- Target selected APs or `all`
- Configurable frames per burst, delay and reason
- On-board auto-stop timer (1–3600 s)
- NVS persistent settings (`save` / `defaults`)
- 1 Hz telemetry streaming (`stream on`)
- Serial CLI at **115200 8N1**
- Status LEDs and branded boot log

</td>
<td width="50%" valign="top">

### 📱 Android App 1.3.0 (USB OTG)

- Auto-connect when the board is plugged in
- Splash screen with digital-rain boot log
- Four tabs: Monitor · Networks · Control · Console
- Live dashboard with FPS sparkline
- Searchable / filterable AP list
- Session history and CSV/JSON export
- Background service with Stop notification
- Raw command console with quick chips
- No internet or Wi-Fi permissions

</td>
</tr>
</table>

---

## 📸 Screenshots

<p align="center">
  <img src="docs/marketing/demo.gif" width="260" alt="Tabs demo" />
</p>

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/splash.png" width="200" alt="Splash screen" /><br/><sub><b>Splash</b></sub></td>
    <td align="center"><img src="docs/screenshots/monitor.png" width="200" alt="Monitor tab" /><br/><sub><b>Monitor</b></sub></td>
    <td align="center"><img src="docs/screenshots/networks.png" width="200" alt="Networks tab" /><br/><sub><b>Networks</b></sub></td>
    <td align="center"><img src="docs/screenshots/control.png" width="200" alt="Control tab" /><br/><sub><b>Control</b></sub></td>
    <td align="center"><img src="docs/screenshots/console.png" width="200" alt="Console tab" /><br/><sub><b>Console</b></sub></td>
  </tr>
</table>

---

## 🧩 How it works

```text
┌─────────────┐   USB OTG    ┌──────────────────────┐   115200 8N1   ┌──────────────┐
│   Android   │ ───────────► │ CH340 / CP210x / FTDI │ ─────────────► │ RTL8720dn /  │
│  Commander  │ ◄─────────── │      / CDC-ACM        │ ◄───────────── │  BW16 board  │
└─────────────┘              └──────────────────────┘                └──────────────┘
```

The board exposes a small, line-based **serial CLI**. The Android app speaks
that protocol directly — there is **no Wi-Fi, no web UI, and no cloud service**.

---

## ⚙️ Requirements

| | |
|---|---|
| **Board** | AI-Thinker BW16 / RTL8720DN (AmebaD, 2 MB flash) |
| **Phone** | Android 5.0+ (API 21) with USB OTG |
| **Cable** | Real OTG adapter/cable (charge-only cables will not work) |
| **Serial chip** | CH340, CP210x, FTDI or CDC-ACM |
| **Build tools** | Realtek AmebaD Arduino core 3.1.9, board `realtek:AmebaD:Ai-Thinker_BW16` |

---

## 🔧 Flash the firmware

The prebuilt file is the combined AmebaD image (`km0_km4_image2.bin`).

### Option A — prebuilt image

1. Connect the board to your PC.
2. Open Realtek's **Ameba Flash Tool** / **Image Tool** (or the Ai-Thinker BW16
   flashing utility).
3. Select `RTL8720dn-Deauther-firmware-1.2.0-bw16.bin`.
4. Set the download address to **`0x08000000`** and baud rate to **115200**.
5. Put the board into download/bootloader mode as described by the vendor.
6. Flash, reset, then open the serial monitor at 115200 8N1. You should see:

```text
RTL8720dn-Deauther cli=1.2.0 by byte-sajid
READY cli=1.2.0 aps=0
```

### Option B — build from source

Source is available under GPLv3 — see [Source code](#-source-code-gplv3).

```bash
# from the source repository root
arduino-cli compile -b realtek:AmebaD:Ai-Thinker_BW16 .
arduino-cli upload  -b realtek:AmebaD:Ai-Thinker_BW16 -p /dev/ttyUSB0 .
```

---

## 📲 Install the app

1. Copy `DeautherCommander-1.3.0.apk` to the phone (or `adb install -r`).
2. Allow "install unknown apps" for your file manager / browser when prompted.
3. Open **Deauther Commander** and wait for the splash screen to finish.
4. Plug the board in through **USB OTG** and accept the USB permission dialog
   the first time.
5. The status dot turns **green** when the board handshake succeeds.

If it does not connect: **Menu → Choose USB device**, or **Control → Reconnect**.

> [!NOTE]
> Every release is signed with the same key, so newer builds update over older
> installs. Do not install a build signed by a different key over this one.

---

## 🖥️ Firmware CLI (quick reference)

**115200 8N1**, commands end with `\r` or `\n`.

| Command | Description |
|---|---|
| `ping` | liveness check → `OK PONG` |
| `status` | one-line status snapshot |
| `list` | access points as `AP idx,ch,rssi,bssid,ssid` lines |
| `scan` | rescan 2.4 + 5 GHz |
| `info` | device facts (name, version, heap, uptime, saved, author) |
| `attack <idx\|all> [for <1-3600>]` | start a deauthentication attack |
| `stop` | stop the current attack |
| `frames <1-50>` | frames per burst |
| `delay <1-1000>` | delay between bursts (ms) |
| `reason <1-65535>` | deauthentication reason code |
| `led on\|off` | status LEDs |
| `stream on\|off` | 1 Hz `STATUS` push |
| `save` | persist current tuning to NVS |
| `defaults` | restore defaults and clear saved settings |
| `ap <idx>` | details for one access point |
| `reboot` | reboot the board |
| `help` | full command list |

---

## ✅ Compatibility

| App | Firmware / protocol | Notes |
|---|---|---|
| 1.3.0 | 1.2.0 | recommended pairing |
| 1.3.0 | 1.1.x | works; streaming/persistence unavailable (polling fallback) |
| older | 1.2.0 | update the app to use timer/save/stream features |

---

## 📚 Source code (GPLv3)

This repository distributes **prebuilt binaries only**. Because the firmware
and app are licensed under GPLv3, the corresponding source is published
separately:

**Source repository:** <https://github.com/byte-sajid/RTL8720dn-Deauther>

If the source link is unavailable, please open an issue and a source snapshot
will be provided. See [SOURCE.md](SOURCE.md) for details.

---

## ⚖️ Legal notice & acceptable use

### Educational purpose only

Deauther Commander — including its firmware, Android application, documentation
and any related artifacts in this repository — is provided **strictly for
educational purposes, security research, and authorized testing**. It is a
wireless assessment tool intended to demonstrate how management-frame
deauthentication works and to help network owners test the resilience of their
own infrastructure.

### Authorized use only

By downloading, installing, flashing, or using any part of this project you
agree that:

1. You will use it **only** on networks and devices that you **own** or for
   which you have **explicit, written authorization** from the owner.
2. You will **not** use it to disrupt, intercept, damage, or gain unauthorized
   access to any network, device, or service.
3. You will **not** use it for harassment, stalking, doxing, or any activity
   that harms another person.
4. You will comply with **all applicable laws and regulations** in your
   jurisdiction, including radio/telecommunications and computer-misuse laws.
5. You understand that transmitting deauthentication frames may be **illegal**
   outside of controlled test environments and that you alone are responsible
   for your actions.

### No warranty

The software is provided **"as is", without warranty of any kind**, express or
implied, including but not limited to the warranties of merchantability,
fitness for a particular purpose and non-infringement. In no event shall the
author or contributors be liable for any claim, damages or other liability,
whether in an action of contract, tort or otherwise, arising from, out of or
in connection with the software or the use or other dealings in the software.

### No malicious use / no malware

This project is **not** malware, spyware, ransomware, or a credential-stealer.
It does not contain remote code execution, persistence mechanisms, data
exfiltration, or backdoors. Any fork, modification, or redistribution that adds
such functionality is **not authorized** by the author and is the sole
responsibility of the party making those changes.

---

## 🛡️ GitHub policies & community compliance

This repository is published in good faith and in accordance with GitHub's
[Terms of Service](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service),
[Acceptable Use Policies](https://docs.github.com/en/site-policy/acceptable-use-policies/github-acceptable-use-policies)
and [Community Guidelines](https://docs.github.com/en/site-policy/github-terms/github-community-guidelines).

As the maintainer, I am committed to:

- **Keeping it educational** — documentation explains concepts and
  authorization requirements; it does not target, reference, or encourage
  attacks on real networks or third parties.
- **No illegal content or harassment** — no doxxing, threats, hate speech, or
  instructions for harming individuals or organizations.
- **No malware or unauthorized access tooling** — no credential theft, no
  spyware, no persistence, no remote-control payloads, no stolen data.
- **Respecting intellectual property** — this project is a GPLv3 fork; the
  upstream author is credited and the source is published to satisfy the
  license.
- **Respecting privacy** — the app has **no internet permission** and collects
  **no data**; nothing is sent to any server.
- **Responding to reports** — if you believe any content here violates
  GitHub's policies or the law, please open an issue or contact me at
  [byte.sajid09@gmail.com](mailto:byte.sajid09@gmail.com) and it will be
  reviewed and removed promptly if warranted.

### What this repository is NOT

- ❌ It is **not** a tool for attacking public Wi-Fi, schools, businesses, or
  other people's networks.
- ❌ It is **not** intended to bypass payment, authentication, or security
  controls for unauthorized purposes.
- ❌ It does **not** include instructions for illegal activity.
- ❌ It does **not** ship or promote any exploit against a specific target.

If you are unsure whether your intended use is legal, **do not use it** — consult
a qualified professional and obtain written authorization first.

---

## 👤 Credits

| Role | |
|---|---|
| **Author & maintainer** | **byte-sajid** — [byte.sajid09@gmail.com](mailto:byte.sajid09@gmail.com) |
| **Upstream firmware** | [tesa-klebeband/RTL8720dn-Deauther](https://github.com/tesa-klebeband/RTL8720dn-Deauther) (GPLv3) |
| **Packet injection** | [tesa-klebeband/RTL8720dn-WiFi-Packet-Injection](https://github.com/tesa-klebeband/RTL8720dn-WiFi-Packet-Injection) (GPLv3) |
| **USB serial driver** | [mik3y/usb-serial-for-android](https://github.com/mik3y/usb-serial-for-android) (MIT) |

Third-party notices: [THIRD-PARTY.md](THIRD-PARTY.md).

---

## 📄 License

Released under the **GNU General Public License v3.0** — see [LICENSE](LICENSE).

```text
Copyright (C) 2024-2026 byte-sajid
Based on RTL8720dn-Deauther by tesa-klebeband (GPLv3)
```

You are free to use, study, share and modify this software under the terms of
the GPLv3. Any redistributed binaries must include the corresponding source
code and this license.

---

<p align="center">
  <sub>Made with 🖤 by <b>byte-sajid</b> · Use responsibly and ethically.</sub>
</p>
