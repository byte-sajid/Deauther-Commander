# Deauther Commander

**Prebuilt firmware + Android app for the RTL8720dn / AmebaD (BW16) deauther.**
Control the board from your phone over a USB OTG serial cable — no Wi-Fi, no
web interface, no browser.

Developed by **[byte-sajid](mailto:byte.sajid09@gmail.com)**

---

## Download

Download from the [`release/`](release/) folder (also attached to the
[Releases page](https://github.com/byte-sajid/Deauther-Commander/releases/latest)
when published).

| File | Size | Version |
|---|---|---|
| [`DeautherCommander-1.3.0.apk`](release/DeautherCommander-1.3.0.apk) | 129 KB | Android app **1.3.0** |
| [`RTL8720dn-Deauther-firmware-1.2.0-bw16.bin`](release/RTL8720dn-Deauther-firmware-1.2.0-bw16.bin) | 700 KB | Firmware **1.2.0** (protocol 1.2.0) |
| [`SHA256SUMS.txt`](release/SHA256SUMS.txt) | — | checksums for both files |

Verify the download:

```bash
sha256sum -c SHA256SUMS.txt
```

| File | SHA-256 |
|---|---|
| APK | `3325dbc7cb5f5c00d8dc1e027882781e6852cefe0733d043a451b5dbab66fcdc` |
| Firmware | `2ef4f8a919756007e482f1d90bab3354d7541ca75dd43ea0d027e27b2e001edf` |

APK signing certificate SHA-256:
`B0:C0:75:84:A1:A9:16:19:64:80:CE:24:D5:10:DF:CE:3D:20:B7:29:2A:D9:08:CA:70:42:17:09:A5:BE:E6:38`

> ⚠️ **Authorized testing only.** Use this firmware and app only on networks you
> own or have explicit written permission to test. You are responsible for how
> you use them. See the [disclaimer](#disclaimer).

---

<details open>
<summary><b>Screenshots (tap to collapse)</b></summary>

| | |
|---|---|
| ![Splash](docs/screenshots/splash.png) | ![Monitor](docs/screenshots/monitor.png) |
| ![Networks](docs/screenshots/networks.png) | ![Control](docs/screenshots/control.png) |
| ![Console](docs/screenshots/console.png) | |

</details>

---

## What's inside

### Firmware 1.2.0 (BW16 / RTL8720DN, AmebaD)

- **2.4 GHz + 5 GHz scan**, sorted strongest-first and de-duplicated by BSSID.
- **Deauthentication attack scheduler** with configurable frames per burst,
  delay and reason code.
- Target **selected access points or `all`**, with an optional **auto-stop
  timer** (1–3600 s) handled on the board.
- **Persistent settings** in NVS (`save`) and factory reset (`defaults`).
- **Live telemetry streaming** (`stream on`) at 1 Hz instead of polling.
- **Serial CLI at 115200 8N1**, line based, versioned protocol **1.2.0**.
- Status LEDs (red ready, green command, blue transmit) and a branded boot log.

### Android app 1.3.0 (USB OTG serial)

- **Automatic USB connect** when the board is plugged in; remembers the last
  adapter. Manual device picker is still available.
- **Splash screen** with a digital-rain animation and boot log.
- **Four tabs** — Monitor, Networks, Control, Console — sharing one serial
  session.
- **Live dashboard**: state, frames, frames/s, targets, FPS sparkline and the
  auto-stop countdown.
- **Access point list**: search, band/signal filters, multi-select, details.
- **Tuning**: frames per burst, delay, reason preset, timer, LEDs, save/reset.
- **Session history** with duration, targets, frames, average and peak rate.
- **Export** the scan as text, CSV or JSON.
- **Background operation**: foreground service + wake lock + notification with
  a Stop action, so the attack survives the screen turning off.
- **Raw console** with quick commands, command history, copy/clear and a
  "Latest ↓" jump button.

---

## Requirements

- **Board:** AI-Thinker BW16 / RTL8720DN (AmebaD, 2 MB flash). Other AmebaD
  boards with the same image layout should work but are untested.
- **Phone:** Android 5.0 (API 21) or newer with **USB OTG**.
- **Cable:** a real OTG adapter/cable (charge-only cables do not work).
- **USB serial chip:** CH340, CP210x, FTDI or CDC-ACM.

---

## Flash the firmware

The prebuilt file is the combined AmebaD image (`km0_km4_image2.bin`).

### Option A — prebuilt image (no toolchain)

1. Connect the board to your PC.
2. Open Realtek's **Ameba Flash Tool** / **Image Tool** (or the Ai-Thinker BW16
   flashing utility).
3. Select `RTL8720dn-Deauther-firmware-1.2.0-bw16.bin`.
4. Set the download address to **`0x08000000`** and the baud rate to **115200**.
5. Put the board into download/bootloader mode as described by the vendor,
   then start the flash.
6. Reset the board. The serial console should print:

   ```
   RTL8720dn-Deauther cli=1.2.0 by byte-sajid
   READY cli=1.2.0 aps=0
   ```

### Option B — build and upload from source (Arduino)

Source is available under GPLv3 — see [Source code](#source-code-gplv3).

1. Install the **Realtek AmebaD** Arduino core **3.1.9**.
2. Select board **AI-Thinker BW16** (`realtek:AmebaD:Ai-Thinker_BW16`).
3. Compile and upload with the Arduino IDE, or:

   ```bash
   arduino-cli compile -b realtek:AmebaD:Ai-Thinker_BW16 .
   arduino-cli upload  -b realtek:AmebaD:Ai-Thinker_BW16 -p /dev/ttyUSB0 .
   ```

---

## Install the Android app

1. Copy `DeautherCommander-1.3.0.apk` to the phone (or use `adb install -r`).
2. Allow "install unknown apps" for your file manager / browser when prompted.
3. Install and open **Deauther Commander**.
4. Plug the board in through **USB OTG**. Accept the USB permission dialog the
   first time.
5. The app connects automatically and the status dot turns **green**.

If nothing happens: **Menu → Choose USB device**, or **Control → Reconnect**.

> The app keeps the same signing key between releases, so future versions update
> over the installed one. Do not install a build signed by someone else over it.

---

## First connection

- Header dot: grey = offline, blue = handshaking, green = ready, pulsing red =
  attack running.
- The app sends `ping` / waits for `READY`, then enables `stream on` for live
  telemetry.
- If the firmware is older, the app falls back to polling and warns about the
  version mismatch.

---

## Firmware CLI (quick reference)

115200 8N1, commands end with `\r` or `\n`.

| Command | Description |
|---|---|
| `ping` | liveness check → `OK PONG` |
| `status` | one-line status snapshot |
| `list` | access points as `AP idx,ch,rssi,bssid,ssid` lines |
| `scan` | rescan 2.4 + 5 GHz |
| `info` | device facts (name, version, heap, uptime, saved, author) |
| `attack <idx|all> [for <1-3600>]` | start a deauth attack |
| `stop` | stop the current attack |
| `frames <1-50>` | frames per burst |
| `delay <1-1000>` | delay between bursts (ms) |
| `reason <1-65535>` | deauth reason code |
| `led on\|off` | status LEDs |
| `stream on\|off` | 1 Hz `STATUS` push |
| `save` | persist current tuning to NVS |
| `defaults` | restore defaults and clear saved settings |
| `ap <idx>` | details for one access point |
| `reboot` | reboot the board |
| `help` | full command list |

---

## Compatibility

| App | Firmware / protocol | Notes |
|---|---|---|
| 1.3.0 | 1.2.0 | recommended pairing |
| 1.3.0 | 1.1.x | works, streaming/persistence unavailable (polling fallback) |
| older | 1.2.0 | update the app to use timer/save/stream features |

---

## Source code (GPLv3)

This repository distributes **binaries only**. Because the firmware and app are
GPLv3, the corresponding source is published separately:

**Source:** <https://github.com/byte-sajid/RTL8720dn-Deauther>

If that link is unavailable, open an issue and a source snapshot will be
provided. See [SOURCE.md](SOURCE.md) for details.

---

## Credits

- **byte-sajid** — serial CLI, Android app, splash/branding, packaging.
- **tesa-klebeband** — original [RTL8720dn-Deauther](https://github.com/tesa-klebeband/RTL8720dn-Deauther)
  firmware (GPLv3) and the packet-injection library this project builds on.
- **mik3y** — [usb-serial-for-android](https://github.com/mik3y/usb-serial-for-android)
  (MIT), the USB serial driver used by the app.

Third-party notices: [THIRD-PARTY.md](THIRD-PARTY.md).

---

## Disclaimer

This tool is intended for **educational purposes and authorized security
testing** only. Any misuse or illegal activity is strictly prohibited. The
author is **not** responsible for any consequences arising from the use of this
software. Use it only on networks you own or have explicit written permission to
test. You are responsible for complying with the laws of your country.

---

## License

Released under the **GNU General Public License v3.0** — see [LICENSE](LICENSE).

```
Copyright (C) 2024-2026 byte-sajid
Based on RTL8720dn-Deauther by tesa-klebeband
```
