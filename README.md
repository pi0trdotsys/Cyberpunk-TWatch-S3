# Cyberpunk Watch Face (Cyberpunk-TWatch-S3)

**Cyberpunk green-terminal watch face for LilyGo T-Watch S3 · Cyberpunkowa tarcza w stylu zielonego terminala dla LilyGo T-Watch S3**

🇬🇧 English · [🇵🇱 Polski](README.pl.md)

[![License](https://img.shields.io/github/license/pi0trdotsys/Cyberpunk-TWatch-S3)](LICENSE)

A cyberpunk watch face for the LilyGo T-Watch S3 (Radio-SX1262 variant): green text on a black background.

## Look

Green terminal (`#00FF41`) on black, VT323 font (48 px for the time, 24 px for the rest). Large time with the date below it, plus a battery bar and a step counter.

## Features

- Real-time clock and date from the RTC (PCF8563)
- Battery bar (`[#####-----]`) with percentage and a charging marker
- Step counter (`STEPS:`) from the watch's pedometer
- Time sync over WiFi (timeapi.io, Europe/Warsaw) at start-up and every 4 hours; multiple WiFi networks supported
- Auto-dimming: full brightness -> 2 s -> dimmed (level 30) -> 10 s -> screen off -> 15 s -> light sleep
- Wake-up by touching the screen

## Tech stack

- **Board:** LilyGo T-Watch S3, Radio-SX1262 variant
- **MCU:** ESP32-S3
- **Display:** 240x240 px
- Arduino C++ sketch (`cyberpunk_watch.ino`), LVGL fonts `font_vt323_24.c` / `font_vt323_48.c`
- Libraries: [LilyGoLib](https://github.com/Xinyuan-LilyGO/LilyGoLib), [SensorLib](https://github.com/lewisxhe/SensorsLib) v0.3.3, [RadioLib](https://github.com/jgromes/RadioLib), LVGL v9 (bundled with LilyGoLib), ArduinoJson

## Getting started

Arduino IDE settings:

- Board: LilyGo T-Watch S3
- Board Revision: Radio-SX1262
- Partition: 16M Flash (3M APP/9.9MB FATFS)
- USB CDC On Boot: Enabled
- CPU Frequency: 240MHz WiFi

The sketch includes `secrets.h`, which is not part of the repository. Create it next to the sketch and define `WIFI_NETWORK_COUNT`, `WIFI_SSIDS` and `WIFI_PASSES` (the arrays used with `WiFiMulti`).

Upload requires manual download mode:

1. Hold BOOT
2. Press the crown (reset)
3. Release BOOT while esptool shows "Connecting..."

### Library patches

- `instance.begin(NO_HW_GPS)` - required, the Radio-SX1262 variant has no GPS
- LVGL buffers reduced to `lv_buffer_size / 2` in `LV_Helper_v9.cpp` (lines 202, 204)
- `strftime()` replaced by `snprintf` with name tables (crash on an uninitialised RTC)

## Project status

Active

## License

MIT — see [LICENSE](LICENSE)
