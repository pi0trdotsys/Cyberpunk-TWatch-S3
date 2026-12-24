<div align="center">

# Cyberpunk Watch Face

**A green-terminal watch face for the LilyGo T-Watch S3, with the time, date, battery and steps.**

🇬🇧 English · [🇵🇱 Polski](README.pl.md)

[![CI](https://github.com/pi0trdotsys/Cyberpunk-TWatch-S3/actions/workflows/ci.yml/badge.svg)](https://github.com/pi0trdotsys/Cyberpunk-TWatch-S3/actions/workflows/ci.yml)
![LilyGo T-Watch S3](https://img.shields.io/badge/ESP32--S3-T--Watch%20S3-E7352C?logo=espressif&logoColor=white)
[![License](https://img.shields.io/github/license/pi0trdotsys/Cyberpunk-TWatch-S3)](LICENSE)

[Report a problem](https://github.com/pi0trdotsys/Cyberpunk-TWatch-S3/issues)

</div>

This Arduino sketch turns the T-Watch S3 (Radio-SX1262 variant) into a small terminal on your wrist: green text (`#00FF41`) on black, in the pixel font VT323. The watch sets its own clock over Wi-Fi and saves the battery by dimming the screen and going to sleep. The whole program is one file, so it is easy to turn into a watch face of your own.

## Screenshots

<img src="img/watch-face.png" width="300" alt="Watch face with green text on black: 13:37, THU 24 DEC 2026, battery bar filled to 80%, STEPS: 7342">

A preview drawn from the fonts, colors and layout in this repository, with sample values. It is not a photo of the watch.

## Features

- **Large clock:** time in 48 px, and the day, date and year below it, from the built-in clock chip (RTC).
- **Clock that sets itself:** the watch fetches the time over Wi-Fi at startup and every 4 hours.
- **Several Wi-Fi networks:** enter your home, office and phone hotspot, and the watch picks one that is in range.
- **Battery at a glance:** a text bar such as `[########--]`, the percentage and a `^` mark while charging.
- **Step counter:** steps counted by the watch's own sensor.
- **Battery saving:** the screen dims, then turns off, and the watch goes into light sleep. A touch wakes it up.

## Getting started

### What you need

- LilyGo T-Watch S3, **Radio-SX1262** variant
- Arduino IDE with the ESP32 boards package (`esp32` by Espressif, version 3.3.0)
- libraries: [LilyGoLib](https://github.com/Xinyuan-LilyGO/LilyGoLib) 0.2.1, [SensorLib](https://github.com/lewisxhe/SensorsLib) 0.3.3, [RadioLib](https://github.com/jgromes/RadioLib) 7.3.0, LVGL 9, ArduinoJson, XPowersLib and TinyGPSPlus

The versions matter: the sketch does not build with LilyGoLib 0.4.0 or RadioLib 8.

### Prepare the project

1. Download the code into a folder with the same name as the sketch, because the Arduino IDE requires it:

   ```bash
   git clone https://github.com/pi0trdotsys/Cyberpunk-TWatch-S3.git cyberpunk_watch
   ```

2. Next to the sketch, create a `secrets.h` file with your Wi-Fi networks. Git ignores this file, so your passwords will not end up in the repository.

   ```cpp
   #define WIFI_NETWORK_COUNT 2
   static const char *WIFI_SSIDS[]  = {"home-network", "phone-hotspot"};
   static const char *WIFI_PASSES[] = {"password-1", "password-2"};
   ```

3. In LilyGoLib, open `src/LV_Helper_v9.cpp` and halve the screen buffers: in lines 202 and 204, change `ps_malloc(lv_buffer_size)` to `ps_malloc(lv_buffer_size / 2)`.

### Upload to the watch

1. In the Arduino IDE, set:

   | Setting | Value |
   |---|---|
   | Board | LilyGo T-Watch S3 |
   | Board Revision | Radio-SX1262 |
   | Partition Scheme | 16M Flash (3M APP/9.9MB FATFS) |
   | USB CDC On Boot | Enabled |
   | CPU Frequency | 240MHz (WiFi) |

2. Start the upload and switch the watch to download mode by hand: hold BOOT, press the crown (reset), and release BOOT when `Connecting...` appears.

## How it works

The time since the last touch decides what the screen does:

| Time since the last touch | Screen |
|---|---|
| under 2 s | full brightness |
| from 2 s | dimmed (level 30) |
| from 10 s | off |
| from 15 s | light sleep until the next touch |

These values are at the top of `cyberpunk_watch.ino` (`TIMEOUT_DIM`, `TIMEOUT_OFF`, `TIMEOUT_SLEEP`, `DIM`). The time zone is Europe/Warsaw. To change it, edit the address in the `syncTimeFromAPI()` function.

Two workarounds are already in the sketch: `instance.begin(NO_HW_GPS)`, because the Radio-SX1262 variant has no GPS, and `snprintf` instead of `strftime()`, which crashed when the clock chip was not set yet.

## Privacy

The watch connects to one service, [timeapi.io](https://timeapi.io), only to fetch the current time, and then turns Wi-Fi off. Steps and battery level are not sent anywhere. The connection is encrypted, but the watch does not check the server's certificate.

## Tech stack

- LilyGo T-Watch S3: ESP32-S3, 240x240 px screen, PCF8563 clock chip, BMA423 step sensor
- Arduino C++, LilyGoLib, LVGL 9, ArduinoJson
- VT323 font converted for LVGL (`font_vt323_24.c`, `font_vt323_48.c`)

## Development

GitHub Actions compiles the sketch for the T-Watch S3 on every pull request, with the library versions and the buffer change given above. The exact commands are in [ci.yml](.github/workflows/ci.yml).

## Project status

Active. Known limitations:

- After a restart without Wi-Fi, the clock goes back to the time when the program was compiled.
- When none of your networks is in range for more than 4 hours, the watch keeps trying to connect and reacts more slowly.

## License

MIT, see [LICENSE](LICENSE). The VT323 font is by Peter Hull and is available under the SIL Open Font License.
