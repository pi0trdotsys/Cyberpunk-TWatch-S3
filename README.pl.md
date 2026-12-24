<div align="center">

# Cyberpunk Watch Face

**Tarcza zegarka LilyGo T-Watch S3 w stylu zielonego terminala: godzina, data, bateria i kroki.**

[🇬🇧 English](README.md) · 🇵🇱 Polski

[![CI](https://github.com/pi0trdotsys/Cyberpunk-TWatch-S3/actions/workflows/ci.yml/badge.svg)](https://github.com/pi0trdotsys/Cyberpunk-TWatch-S3/actions/workflows/ci.yml)
![LilyGo T-Watch S3](https://img.shields.io/badge/ESP32--S3-T--Watch%20S3-E7352C?logo=espressif&logoColor=white)
[![Licencja](https://img.shields.io/github/license/pi0trdotsys/Cyberpunk-TWatch-S3)](LICENSE)

[Zgłoś problem](https://github.com/pi0trdotsys/Cyberpunk-TWatch-S3/issues)

</div>

Ten szkic Arduino zamienia T-Watch S3 (wariant Radio-SX1262) w mały terminal na nadgarstku: zielony tekst (`#00FF41`) na czarnym tle, pikselowy font VT323. Zegarek sam ustawia godzinę przez Wi-Fi i oszczędza baterię, bo przyciemnia ekran i usypia. Cały program to jeden plik, więc łatwo zrobić z niego własną tarczę.

## Zrzuty ekranu

<img src="img/watch-face.png" width="300" alt="Tarcza z zielonym tekstem na czarnym tle: 13:37, THU 24 DEC 2026, pasek baterii wypełniony w 80%, STEPS: 7342">

Podgląd narysowany z fontów, kolorów i układu z tego repozytorium, z przykładowymi wartościami. To nie jest zdjęcie zegarka.

## Funkcje

- **Duży zegar:** godzina ma 48 px, a pod nią są dzień, data i rok z wbudowanego układu zegara (RTC).
- **Zegar, który sam się ustawia:** zegarek pobiera czas przez Wi-Fi przy starcie i co 4 godziny.
- **Kilka sieci Wi-Fi:** wpisz dom, biuro i hotspot w telefonie, a zegarek wybierze tę, która jest w zasięgu.
- **Bateria na pierwszy rzut oka:** tekstowy pasek, na przykład `[########--]`, procenty i znak `^` podczas ładowania.
- **Licznik kroków:** kroki liczy czujnik w samym zegarku.
- **Oszczędzanie baterii:** ekran się przyciemnia, potem gaśnie, a zegarek przechodzi w lekki sen. Budzi go dotyk.

## Jak zacząć

### Co jest potrzebne

- LilyGo T-Watch S3 w wariancie **Radio-SX1262**
- Arduino IDE z pakietem płytek ESP32 (`esp32` od Espressif, wersja 3.3.0)
- biblioteki: [LilyGoLib](https://github.com/Xinyuan-LilyGO/LilyGoLib) 0.2.1, [SensorLib](https://github.com/lewisxhe/SensorsLib) 0.3.3, [RadioLib](https://github.com/jgromes/RadioLib) 7.3.0, LVGL 9, ArduinoJson, XPowersLib i TinyGPSPlus

Wersje są ważne: szkic nie kompiluje się z LilyGoLib 0.4.0 ani RadioLib 8.

### Przygotowanie projektu

1. Pobierz kod do folderu o tej samej nazwie co szkic, bo wymaga tego Arduino IDE:

   ```bash
   git clone https://github.com/pi0trdotsys/Cyberpunk-TWatch-S3.git cyberpunk_watch
   ```

2. Obok szkicu utwórz plik `secrets.h` ze swoimi sieciami Wi-Fi. Git pomija ten plik, więc hasła nie trafią do repozytorium.

   ```cpp
   #define WIFI_NETWORK_COUNT 2
   static const char *WIFI_SSIDS[]  = {"siec-domowa", "hotspot-telefonu"};
   static const char *WIFI_PASSES[] = {"haslo-1", "haslo-2"};
   ```

3. W bibliotece LilyGoLib otwórz `src/LV_Helper_v9.cpp` i zmniejsz bufory ekranu o połowę: w wierszach 202 i 204 zmień `ps_malloc(lv_buffer_size)` na `ps_malloc(lv_buffer_size / 2)`.

### Wgranie na zegarek

1. W Arduino IDE ustaw:

   | Ustawienie | Wartość |
   |---|---|
   | Board | LilyGo T-Watch S3 |
   | Board Revision | Radio-SX1262 |
   | Partition Scheme | 16M Flash (3M APP/9.9MB FATFS) |
   | USB CDC On Boot | Enabled |
   | CPU Frequency | 240MHz (WiFi) |

2. Zacznij wgrywanie i ręcznie przełącz zegarek w tryb pobierania: przytrzymaj BOOT, naciśnij koronkę (reset), a BOOT puść, gdy pojawi się `Connecting...`.

## Jak to działa

O tym, co robi ekran, decyduje czas od ostatniego dotknięcia:

| Czas od ostatniego dotknięcia | Ekran |
|---|---|
| poniżej 2 s | pełna jasność |
| od 2 s | przyciemniony (poziom 30) |
| od 10 s | wyłączony |
| od 15 s | lekki sen do następnego dotknięcia |

Te wartości są na początku pliku `cyberpunk_watch.ino` (`TIMEOUT_DIM`, `TIMEOUT_OFF`, `TIMEOUT_SLEEP`, `DIM`). Strefa czasowa to Europe/Warsaw. Żeby ją zmienić, popraw adres w funkcji `syncTimeFromAPI()`.

Dwa obejścia są już w szkicu: `instance.begin(NO_HW_GPS)`, bo wariant Radio-SX1262 nie ma GPS, oraz `snprintf` zamiast `strftime()`, które zawieszało program, gdy układ zegara nie był jeszcze ustawiony.

## Prywatność

Zegarek łączy się z jedną usługą, [timeapi.io](https://timeapi.io), tylko po to, żeby pobrać aktualny czas, a potem wyłącza Wi-Fi. Liczba kroków i stan baterii nigdzie nie są wysyłane. Połączenie jest szyfrowane, ale zegarek nie sprawdza certyfikatu serwera.

## Technologie

- LilyGo T-Watch S3: ESP32-S3, ekran 240x240 px, układ zegara PCF8563, czujnik kroków BMA423
- Arduino C++, LilyGoLib, LVGL 9, ArduinoJson
- font VT323 przekształcony dla LVGL (`font_vt323_24.c`, `font_vt323_48.c`)

## Dla deweloperów

GitHub Actions kompiluje szkic dla T-Watch S3 przy każdym pull requeście, z podanymi wyżej wersjami bibliotek i zmianą buforów. Dokładne polecenia są w [ci.yml](.github/workflows/ci.yml).

## Status projektu

Aktywny. Znane ograniczenia:

- Po ponownym uruchomieniu bez Wi-Fi zegar wraca do godziny, o której skompilowano program.
- Gdy przez ponad 4 godziny żadna z Twoich sieci nie jest w zasięgu, zegarek ciągle próbuje się połączyć i wolniej reaguje.

## Licencja

MIT, zobacz [LICENSE](LICENSE). Autorem fontu VT323 jest Peter Hull, a font jest dostępny na licencji SIL Open Font License.
