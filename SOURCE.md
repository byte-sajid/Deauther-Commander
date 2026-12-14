# Source code

This repository contains **prebuilt binaries only** (firmware image + Android
APK).

The firmware and app are licensed under the **GNU General Public License v3.0**
(see [LICENSE](LICENSE)). The GPL requires that the corresponding source code is
made available to anyone who receives the binaries.

## Where to get the source

- Firmware + Android app source: **https://github.com/byte-sajid/RTL8720dn-Deauther**
- Upstream project: https://github.com/tesa-klebeband/RTL8720dn-Deauther
- Packet injection library: https://github.com/tesa-klebeband/RTL8720dn-WiFi-Packet-Injection

If the source link is unavailable, please open an issue on this repository and a
source snapshot will be provided.

## Building

See the source repository's `README.md` and `README-SERIAL-APP.md`:

- Firmware: Arduino IDE / `arduino-cli` with the Realtek AmebaD core 3.1.9,
  board **AI-Thinker BW16**.
- Android app: `phone-app/build-apk.sh` (Gradle 8.7, Android SDK 34, JDK 17).

## Tag correspondence

| Release | Firmware tag | App tag |
|---|---|---|
| v1.3.0 | firmware 1.2.0 | app 1.3.0 |
