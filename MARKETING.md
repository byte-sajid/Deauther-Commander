# Marketing kit — Deauther Commander

Copy-paste launch material for **https://github.com/byte-sajid/Deauther-Commander**

> **Golden rule of this campaign:** sell it as a *learning + lab tool*, never as an
> "attack any Wi-Fi" toy. Every caption keeps the words **educational**,
> **authorized**, **your own network/lab**. That framing is what keeps the repo
> alive and your accounts safe.

---

## 1. Brand line

**Tagline (short):**
> Own the airspace you're allowed to test.

**Sub-tagline:**
> RTL8720dn / BW16 firmware + Android USB-OTG console for authorized wireless assessments.

**One sentence:**
> A pocket-sized wireless assessment lab: flash the BW16, plug it into your phone, and audit your own Wi-Fi from a clean Android dashboard.

---

## 2. Elevator pitch

### 10 words
> Wi-Fi security lab in your pocket — firmware + Android console.

### 30 words
> Deauther Commander turns an RTL8720dn (BW16) board and an Android phone into a portable wireless assessment lab — scan, monitor and document your own network's resilience over USB OTG.

### 100 words
> Most wireless testing tools need a laptop, a monitor-mode adapter and a pile of
> drivers. Deauther Commander needs a $5 board and the phone already in your
> pocket. Flash the firmware, plug the board in over USB OTG, and you get a live
> dashboard: 2.4/5 GHz scan, access-point list, tunable frame scheduler with an
> auto-stop timer, session history and CSV/JSON export. No Wi-Fi, no cloud, no
> internet permission — the app only talks to the board on the other end of the
> cable. Built for students, lab work and authorized network testing.

### Long form (README/About page)
> **Deauther Commander** is a two-part wireless assessment kit for the
> RTL8720dn / AmebaD (BW16) platform: a serial-CLI firmware and a native
> Android console that talks to it over USB OTG. The firmware handles scanning
> and frame scheduling on the board; the app gives you a tabbed dashboard —
> Monitor, Networks, Control, Console — with live telemetry, an auto-stop timer,
> persisted settings and exportable session logs. Everything runs locally. There
> is no cloud backend, no account, no telemetry and no internet permission.
> Intended strictly for education, research and testing networks you own or have
> written permission to assess.

---

## 3. GitHub repo settings

**About / description (≤350 chars, 342 used):**

```
RTL8720dn/BW16 (AmebaD) deauther firmware + Deauther Commander Android USB-OTG app. Features 2.4/5GHz scanning, deauth scheduler, serial CLI 1.2.0, tabbed dashboard, splash screen, auto-connect, live console, session history, CSV/JSON export and background operation. Strictly for education and authorized security testing only. by byte-sajid
```

**Shorter alternative (287 chars):**

```
RTL8720dn/BW16 deauther firmware + Deauther Commander Android USB-OTG app: 2.4/5GHz scan, deauth scheduler, serial CLI 1.2.0, tabbed dashboard, splash, auto-connect, console, history, CSV/JSON export and background service. Educational and authorized security testing only. by byte-sajid
```

**Website field:** leave empty or point to the Releases page.

**Topics (max 20):**

```
rtl8720dn bw16 amebad deauther android usb-otg usb-serial firmware
wireless-security network-security security-tools arduino realtek
wifi-scanner educational lab-tool kotlin java
```

**Social preview:** upload `docs/images/social-preview.png` under
*Settings → General → Social preview*.

---

## 4. Launch posts

### X / Twitter — single post

> Built a wireless assessment lab that fits in your pocket 🔌📱
>
> RTL8720dn/BW16 firmware + Android USB-OTG console:
> • 2.4/5 GHz scan
> • live dashboard + frame scheduler
> • auto-stop timer, history, CSV/JSON export
> • no cloud, no internet permission
>
> Free & open source (GPLv3) — for your own lab only.
> github.com/byte-sajid/Deauther-Commander

### X / Twitter — thread

**1/**
> Wi-Fi testing usually means a laptop, an adapter in monitor mode, and 20
> minutes of driver pain.
>
> I replaced all of that with a $5 board and my phone.
>
> Deauther Commander — firmware + Android app, now open source 🧵

**2/**
> The hardware: an RTL8720dn / AmebaD (BW16) board. Flash one `.bin`, done.
>
> The phone: any Android 5.0+ device with USB OTG. Plug in, accept the prompt,
> the app auto-connects.

**3/**
> What you get on screen:
>
> 📊 Monitor — state, frames, rate, live sparkline, auto-stop countdown
> 📡 Networks — searchable 2.4/5 GHz AP list with band + signal filters
> 🎛️ Control — frames/burst, delay, reason, timer, LED, save/reset
> 💻 Console — raw CLI with history and quick commands

**4/**
> The part I care about most: it's local-only.
>
> No internet permission. No account. No telemetry. The app speaks to the board
> over a 115200 8N1 serial link and nothing else.

**5/**
> Firmware CLI: `scan`, `list`, `attack <idx|all> for <1-3600>`, `stop`,
> `frames`, `delay`, `reason`, `save`, `defaults`, `stream on`, `status`.
>
> Binary + APK + checksums on the Releases page. Source is GPLv3.

**6/**
> ⚠️ This is a lab tool. Use it on networks you own or have written permission
> to test. Deauth frames on someone else's network can be a crime depending on
> where you live — that's your call, not mine.
>
> ⭐ github.com/byte-sajid/Deauther-Commander

### LinkedIn

**Post (main — paste as-is; line breaks matter):**

> Most wireless testing tools assume you have a laptop, a monitor-mode adapter,
> and an afternoon to spend on drivers.
>
> I wanted to see what it looks like when the phone in your pocket is the entire
> console.
>
> So I built Deauther Commander: open-source firmware for the RTL8720dn / BW16
> board, plus a native Android app that talks to it over USB OTG.
>
> What it actually does:
> • Scans 2.4 and 5 GHz, de-duplicates the AP list, filters by band and signal
> • Runs a frame scheduler with an on-board auto-stop timer (1–3600 s)
> • Streams 1 Hz telemetry into a live dashboard with a rate sparkline
> • Persists tuning to NVS and exports sessions to CSV / JSON
> • Keeps a raw serial console for anything the UI doesn't cover
>
> The decisions I care about most:
> → No cloud, no account, no telemetry, and no INTERNET permission in the
>   manifest. The app can only talk to the board on the other end of the cable.
> → The timer lives in firmware, not the UI. Close the app and the run still
>   stops on schedule.
> → One versioned protocol, four screens. Older firmware falls back to polling
>   instead of breaking.
>
> Stack: Realtek AmebaD Arduino core for the firmware, Java/Android (min SDK 21)
> for the app, usb-serial-for-android for transport. GPLv3, signed APK,
> checksummed firmware image.
>
> The intended use is coursework, lab work, and testing networks you own or have
> written permission to assess. Deauth frames against infrastructure you don't
> control is a criminal offence in most jurisdictions — that is not what this is
> for.
>
> Repo and binaries in the comments. Feedback welcome, especially on the
> protocol design.
>
> #embedded #android #networking #opensource #securityengineering #iot

**Short variant (if you want a lower-commitment post):**

> A wireless lab that fits in your pocket.
>
> Deauther Commander: open-source firmware for the RTL8720dn / BW16 board plus a
> native Android console over USB OTG.
>
> → 2.4/5 GHz scan and AP list
> → frame scheduler with an on-board auto-stop timer
> → live dashboard, session history, CSV/JSON export
> → no cloud, no account, no INTERNET permission
>
> GPLv3, signed APK, checksummed firmware image.
>
> For coursework, lab work, and networks you own or have written permission to
> test.
>
> #embedded #android #opensource #networking

**First comment (post it yourself right after publishing — links in the body
suppress reach):**

> Repo, firmware image and signed APK:
> https://github.com/byte-sajid/Deauther-Commander
>
> GPLv3. Flash steps, checksums and the signing certificate are in the README.

**Image order for the post (carousel — LinkedIn shows 4 before "see more"):**

1. `square-1080.png` — the hook card (title + phone)
2. `monitor.png` — live dashboard
3. `networks.png` — AP list
4. `control.png` — tuning
5. `console.png` — raw CLI

**Alt text per image** (paste into the image description field, it helps reach
and accessibility):

1. "Deauther Commander promotional card: title, BW16 logo and a phone showing the app."
2. "Monitor tab showing state, frames, rate and targets tiles above Scan, Start attack and Stop buttons."
3. "Networks tab showing a searchable access point list with 2.4 GHz, 5 GHz and strong-signal filters."
4. "Control tab showing frames per burst, delay, reason code, auto-stop timer and LED toggles."
5. "Console tab showing a raw serial log with quick command chips and a Latest button."

**Posting notes**

- Publish Tue–Thu, 8–10 am in your audience's timezone.
- Reply to every comment within the first two hours; LinkedIn weights early
  engagement heavily.
- Don't edit the post in the first hour (edits can reset distribution).
- Don't put the repo link in the body — first comment only.

### Reddit — r/netsecstudents, r/embedded, r/androidapps

**Title:** `I built a Wi-Fi assessment lab that runs off a $5 board + an Android phone (firmware + app, open source)`

**Body:**

> Every "wireless testing" setup I tried needed a laptop, a monitor-mode adapter
> and a driver fight. So I built the phone-first version.
>
> **What it is:** firmware for the RTL8720dn / BW16 (AmebaD) board + an Android
> app that controls it over USB OTG serial. Flash the board once, plug it in,
> the app auto-connects.
>
> **What it does (on your own network):**
> - 2.4 + 5 GHz scan, de-duped AP list with search / band / signal filters
> - tunable frame scheduler with an on-board auto-stop timer (1–3600 s)
> - live dashboard (state, frames, rate, sparkline, countdown)
> - session history + CSV/JSON export
> - raw CLI console with command history
>
> **What it deliberately doesn't do:** no cloud, no account, no internet
> permission, no telemetry. Serial cable only.
>
> **Stack:** Realtek AmebaD Arduino core for firmware; Java/Android for the app
> (min SDK 21); `usb-serial-for-android` for the transport; GPLv3.
>
> Binaries + source: github.com/byte-sajid/Deauther-Commander
>
> Usual disclaimer: deauth frames are for your own lab / written-permission
> testing. Depending on your country, using them on someone else's network is a
> criminal offence — don't be that person.

> **Subreddit notes:** r/netsecstudents tolerates lab tooling with a clear
> educational angle; r/embedded and r/androidapps are safe. Avoid subs whose
> rules ban "hacking tools" — a deauth project will get you banned there even
> with a disclaimer. Always read the sidebar first.

### Hacker News — Show HN

**Title:** `Show HN: Deauther Commander – firmware + Android console for the BW16 board`

**Text:**

> I wanted a wireless assessment workflow that didn't require carrying a laptop,
> so I wrote firmware for the RTL8720dn/AmebaD (BW16) plus an Android app that
> drives it over USB OTG serial.
>
> The firmware is a small line-based CLI (115200 8N1) with scan/list/frame
> scheduling, an on-board auto-stop timer persisted in NVS, and 1 Hz telemetry
> streaming. The Android side is a four-tab console (Monitor / Networks /
> Control / Console) sharing one serial session, with auto-connect on USB attach
> and a polling fallback for older firmware.
>
> Things I'd like feedback on: the serial protocol design (versioned, line
> based, human-readable), whether the firmware/app split is the right boundary,
> and how to make the release chain reproducible (currently manual
> `arduino-cli` + Gradle).
>
> Binaries and source (GPLv3): https://github.com/byte-sajid/Deauther-Commander
>
> It's a lab/education tool; please only point it at networks you own.

### Instagram / TikTok caption

> Your phone + a $5 board = a wireless lab 🔌📱
>
> Deauther Commander: BW16 firmware + Android USB-OTG console.
> Scan 2.4/5 GHz, watch live signal stats, log sessions, export CSV.
> No cloud. No account. No internet permission.
>
> Educational & authorized testing only — your network, your lab.
>
> Link in bio 🔗
>
> #wifi #networking #cybersecurity #ethicalhacking #arduino #embedded #android #opensource #homelab #infosec

### Discord / forum blurb

> **Deauther Commander** — RTL8720dn/BW16 firmware + Android USB-OTG console for
> authorized wireless assessments. 2.4/5 GHz scan, tunable frame scheduler with
> on-board timer, live dashboard, session history, CSV/JSON export, raw CLI.
> Fully local: no internet permission, no telemetry. GPLv3.
> → github.com/byte-sajid/Deauther-Commander

### YouTube description

> Deauther Commander — a pocket-sized wireless assessment lab.
>
> Hardware: AI-Thinker BW16 / RTL8720dn (AmebaD)
> Phone: Android 5.0+ with USB OTG
> Link: 115200 8N1 serial
>
> 00:00 What it is
> 00:20 Flashing the firmware
> 00:50 Installing the app
> 01:20 Scan + network list
> 02:00 Dashboard and timer
> 02:40 Console and export
> 03:10 Legal / authorized use
>
> Firmware + APK + source: https://github.com/byte-sajid/Deauther-Commander
>
> ⚠️ Educational and authorized testing only. Use on networks you own or have
> written permission to test.
>
> Tags: rtl8720dn, bw16, amebad, deauther, android, usb otg, serial, wifi
> security, network testing, embedded, arduino, open source, gplv3

---

## 5. Release announcement (paste into the GitHub Release body)

> ## Deauther Commander v1.3.0
>
> **Android app 1.3.0 · firmware 1.2.0 · protocol 1.2.0**
>
> ### Downloads
> | File | SHA-256 |
> |---|---|
> | `DeautherCommander-1.3.0.apk` | `3325dbc7cb5f5c00d8dc1e027882781e6852cefe0733d043a451b5dbab66fcdc` |
> | `RTL8720dn-Deauther-firmware-1.2.0-bw16.bin` | `2ef4f8a919756007e482f1d90bab3354d7541ca75dd43ea0d027e27b2e001edf` |
>
> ### Highlights
> - Splash screen with digital-rain boot animation
> - Four tabs: Monitor · Networks · Control · Console
> - Auto-connect on launch / USB attach / resume (remembers last adapter)
> - On-board auto-stop timer (1–3600 s), NVS persistence, 1 Hz telemetry
> - Session history, CSV/JSON export, background service with Stop action
> - Console and AP-list scrolling fixed; "Latest ↓" jump button
> - Demo mode removed
>
> ### Flash / install
> See the README: flash the `.bin` at `0x08000000`, install the APK, enable
> "install unknown apps", plug in over USB OTG.
>
> ⚠️ Educational and authorized testing only.

---

## 6. Messaging rules (ban-safety)

**Do say**
- "wireless assessment", "lab", "audit", "your own network", "authorized testing"
- "educational", "research", "coursework"
- "no internet permission", "local only", "no telemetry"
- "GPLv3", "open source", "signed releases", "checksums"

**Don't say**
- "deauth any Wi-Fi", "kick people off", "jam", "attack your school/neighbour/café"
- "undetectable", "bypass", "no one can stop it"
- any claim of disabling networks you don't own
- anything framed as pranking, revenge, or "testing" a business you don't control

**Platform notes**
- **GitHub:** dual-use security tooling is allowed; keep the README educational
  and the source published (GPL). Don't add target lists, live-network demos, or
  "how to hit X" content.
- **Reddit:** rules vary wildly by subreddit. If a sub's sidebar bans tool
  distribution, skip it — don't argue.
- **X / TikTok / Instagram:** the algorithm rewards "hacking" framing, but that
  framing is exactly what gets reports. Keep the education angle in the first
  line.
- **YouTube:** age-restriction and strikes usually follow *demonstrations on
  third-party networks*, not the tool itself. Demo your own lab SSID only.
- Never post a video of a real business, school, or neighbour's network.

---

## 7. Launch checklist
- [ ] Upload `docs/images/banner-og.png` as the repo social preview
- [ ] Set the 350-char About text + topics
- [ ] Create the **v1.3.0** release and attach APK, BIN, `SHA256SUMS.txt`
- [ ] Publish the source repo (or attach `source.zip`) so GPLv3 is satisfied
- [ ] Pin the repo on your profile
- [ ] Post X thread, then LinkedIn the next morning
- [ ] Post to r/embedded and r/androidapps; read rules before r/netsecstudents
- [ ] Show HN on a weekday morning (US time)
- [ ] Reply to every technical question for the first 48 h
- [ ] Add a `SECURITY.md` + issue template before the traffic spike

---

## 8. Ready-made graphics

All committed under `docs/marketing/`:

| File | Size | Use it for |
|---|---|---|
| `og-card.png` | 1200×630 | X/Twitter card, LinkedIn link preview (app-focused variant) |
| `banner-og.png` | 1200×630 | **Open Graph / link unfurl** — the banner artwork at OG dimensions |
| `square-1080.png` | 1080×1080 | Instagram / Facebook / LinkedIn feed post |
| `story-1080x1920.png` | 1080×1920 | Instagram / TikTok / YouTube Shorts story |
| `demo.gif` | 420×900 | README hero, Discord embed, forum post |

Landing page: `docs/index.html` — enable **Settings → Pages → Deploy from
branch → `main` / `/docs`** and it goes live at
`https://byte-sajid.github.io/Deauther-Commander/`.

Regenerate any of them by editing the palette constants at the top of the
generator script and re-running it with the screenshots in
`docs/screenshots/`.

### Where each asset goes

- **GitHub repo** → Settings → General → Social preview: `docs/images/banner-og.png`
- **X pinned post** → `og-card.png`
- **Instagram feed** → `square-1080.png`
- **Instagram / TikTok story** → `story-1080x1920.png`
- **README** → `demo.gif` (already embedded)
