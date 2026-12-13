![ForzaDash](docs/images/banner.webp)

[简体中文](README.md) · **English**

[![Windows x64](https://img.shields.io/badge/desktop-Windows%20x64-blue)](#downloads) [![ESP32](https://img.shields.io/badge/firmware-ESP32-blue)](#hardware-and-build) [![MIT](https://img.shields.io/badge/firmware%20license-MIT-green)](LICENSE)

[Latest release](https://github.com/xmz28/ForzaDash/releases/latest) · [Windows source](https://github.com/xmz28/ForzaDash-Desktop) · [Installation and upgrades](docs/INSTALL.md) · [Changelog](CHANGELOG.md)

**Show Forza telemetry on a five-inch Ninebot dashboard.** Windows can stream a custom speed, RPM and gear display over Wi-Fi. An optional ESP32 drives the dashboard’s native indicators over CAN.

> Tested on a separately powered KZ110 bench with simulated data. Live FH4, FH5 and FH6 sessions and other dashboard models remain unverified.

## Downloads

For Wi-Fi video alone, get the Windows ZIP. Add the firmware only for native CAN indicators.

| Package | Purpose |
| --- | --- |
| [Windows x64 Lite 0.5.0](https://github.com/xmz28/ForzaDash/releases/download/v0.5.0/ForzaDash-v0.5.0-lite-windows-x64.zip) | Extract and run `ForzaDash-lite.exe` |
| [ESP32 firmware 0.2.0](https://github.com/xmz28/ForzaDash/releases/download/v0.5.0/ForzaDash-esp32-v0.2.0.zip) | Full installation and settings-preserving upgrade |
| `SHA256SUMS.txt` and `SOURCE.txt` | Checksums and source revisions on the release page |

The 13.62 MiB desktop app uses Windows Media Foundation for H.264 encoding. No Python or FFmpeg installation is required. The [desktop repository](https://github.com/xmz28/ForzaDash-Desktop) tracks its own version separately from this firmware.

## Choose a connection

| Mode | Telemetry path | ESP32 |
| --- | --- | --- |
| Wi-Fi video | Game → Windows renderer → dashboard Wi-Fi | No |
| USB CAN | Game → Windows → USB → ESP32 → CAN | Yes |
| Wi-Fi CAN | Game → LAN UDP → ESP32 → CAN | Yes |

Video can run alongside one CAN output. USB is the simplest option if the PC’s Wi-Fi adapter is already connected to the dashboard.

### First Wi-Fi session

1. Connect to the dashboard with the original iPhone app. Check the network name and password in iPhone settings. See [first connection](docs/FIRST_CONNECTION.md).
2. Join that network in Windows and select your connected dashboard in the app.
3. Start with test values and check speed, RPM and gear.
4. Select game UDP and point Data Out at `127.0.0.1:12345` or the configured port.

The app uses the dashboard’s video protocol. Windows manages saved Wi-Fi credentials and connection changes.

<details>
<summary>USB and Wi-Fi CAN setup</summary>

Follow the [firmware guide](docs/INSTALL.md) first. For USB, select the serial port, connect, start the wired relay and keep the app running. The game sends to loopback. Values reset after 0.5 seconds without data.

For standalone Wi-Fi, provision the ESP32 over USB on a 2.4 GHz network. Select Wi-Fi mode and send game data to the device IP on port 12345. The app may then close. Network, mode and scaling persist in NVS.

</details>

<details>
<summary>Native indicator mapping</summary>

| Game input | Native display |
| --- | --- |
| 200 km/h | 200 or 20 with 10× reduction |
| 0 / 4000 / 8000 RPM | 0 / 50 / 100% power |
| Gears 1–2 / 3–4 / 5+ | E / C / F |

Gear 0 maps to E. Power caps at 100%. The tested native theme displays up to 25 km/h even when telemetry is higher. Video always shows unscaled speed. Edit `include/game_mapping.h` to change the mapping. The ESP32 resets values after three seconds without valid motion data or immediately when the race flag is zero.

</details>

## Hardware and build

Use **ESP32 Dev Module, 4 MB flash** (`esp32dev`). ESP32-S3 is not the target. The external CAN transceiver uses GPIO21 for TXD and GPIO22 for RXD at 500 kbit/s. Verify voltage, ground, CANH/CANL and connector pinout against your hardware. A dashboard wiring diagram is not available.

With PlatformIO installed, replace COM7 with your port.

```powershell
pio run
pio run -t upload --upload-port COM7
```

## Protocol and verification

Only the 324-byte Horizon layout is parsed. See [Data Out](https://support.forza.net/hc/en-us/articles/51744149102611-Forza-Horizon-6-Data-Out-Documentation), [protocol notes](docs/PROTOCOL.md), [test records](docs/VALIDATION.md), [third-party notices](THIRD_PARTY_NOTICES.md) and [DiPlay-Android](https://github.com/xmz28/DiPlay-Android).
