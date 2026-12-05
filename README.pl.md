# Cyberpunk Watch Face (Cyberpunk-TWatch-S3)

**Cyberpunk green-terminal watch face for LilyGo T-Watch S3 · Cyberpunkowa tarcza w stylu zielonego terminala dla LilyGo T-Watch S3**

[🇬🇧 English](README.md) · 🇵🇱 Polski

[![License](https://img.shields.io/github/license/pi0trdotsys/Cyberpunk-TWatch-S3)](LICENSE)

Cyberpunkowy watch face dla LilyGo T-Watch S3 (Radio-SX1262) z zielonym tekstem na czarnym tle.

## Wygląd

Zielony terminal (`#00FF41`) na czarnym tle, font VT323 (48 px dla godziny, 24 px dla reszty). Godzina w dużym formacie, data poniżej, do tego pasek baterii i licznik kroków.

## Funkcje

- Wyświetlanie godziny i daty w czasie rzeczywistym (RTC PCF8563)
- Pasek baterii (`[#####-----]`) z procentami i znacznikiem ładowania
- Licznik kroków (`STEPS:`) z krokomierza zegarka
- Synchronizacja czasu przez WiFi (timeapi.io, Europe/Warsaw) przy starcie i co 4 godziny; obsługa wielu sieci WiFi
- Auto-dimming: pełna jasność -> 2 s -> przyciemnienie (DIM 30) -> 10 s -> ekran off -> 15 s -> light sleep
- Wybudzenie dotykiem ekranu

## Technologie

- **Board:** LilyGo T-Watch S3, wariant Radio-SX1262
- **MCU:** ESP32-S3
- **Display:** 240x240 px
- Szkic Arduino C++ (`cyberpunk_watch.ino`), fonty LVGL `font_vt323_24.c` / `font_vt323_48.c`
- Biblioteki: [LilyGoLib](https://github.com/Xinyuan-LilyGO/LilyGoLib), [SensorLib](https://github.com/lewisxhe/SensorsLib) v0.3.3, [RadioLib](https://github.com/jgromes/RadioLib), LVGL v9 (dołączony do LilyGoLib), ArduinoJson

## Jak zacząć

Ustawienia Arduino IDE:

- Board: LilyGo T-Watch S3
- Board Revision: Radio-SX1262
- Partition: 16M Flash (3M APP/9.9MB FATFS)
- USB CDC On Boot: Enabled
- CPU Frequency: 240MHz WiFi

Szkic dołącza plik `secrets.h`, którego nie ma w repozytorium. Utwórz go obok szkicu i zdefiniuj `WIFI_NETWORK_COUNT`, `WIFI_SSIDS` oraz `WIFI_PASSES` (tablice używane z `WiFiMulti`).

Upload wymaga ręcznego trybu download:

1. Przytrzymaj BOOT
2. Naciśnij crown (reset)
3. Puść BOOT podczas "Connecting..." w esptool

### Poprawki bibliotek

- `instance.begin(NO_HW_GPS)` - wymagane, wariant Radio-SX1262 nie ma GPS
- Bufory LVGL zmniejszone do `lv_buffer_size / 2` w `LV_Helper_v9.cpp` (linie 202, 204)
- `strftime()` zastąpiony przez `snprintf` z tablicami nazw (crash na niezainicjalizowanym RTC)

## Status projektu

Aktywny

## Licencja

MIT — zob. [LICENSE](LICENSE)
