# PicoSound-ATTINY

(deutsche Version weiter unten)

**Version 1.3**

Brief description
----------------
This firmware runs on a Raspberry Pi Pico and controls up to 6 sound modules (JQ6500 or MP3-TF-16P) via serial lines. It is part of the MobaLedLib project, uses two RGB LEDs of the LED bus (3 sound modules each) and behaves like the ATTiny modules, so the existing MobaLedLib macros can be used. The types of the sound modules are stored in flash.

### Connections

| GPIO | Function |
|---|---|
| 0 – 5 | sound modules |
| 15 | LED bus, data in |
| 14 | LED bus, data out |
| 13 | status LED |
| 8 | button for log output |

### Status LED

| Signal | Meaning |
|---|---|
| three flashes: green, red, green | startup, different for each firmware |
| off | online, everything is fine |
| red, flashing slowly | no signal at data in |
| yellow, flashing | not all LEDs of this module are received |
| blue, flashing | faulty signal |
| yellow, white, blue | identification by `~MLLIDENT 1` |
| red, short flashes | flash can't be used or the last write failed |

### Serial commands (USB, 115200 baud)

| Command | Function |
|---|---|
| `~MLLINFO` | reports type, platform, hardware and version of the firmware |
| `~MLLIDENT 1` | status LED shows the identification signal for 3 seconds, each repetition extends the time |
| `~MLLIDENT 0` | stops the identification signal |

Log output: press the button shortly to select the log, long to switch it off. If it is pressed at startup, all logs are enabled.

### Build and installation

The project is built with [PlatformIO](https://platformio.org). The UF2 file is copied to the folder `firmware`:

    pio run -e PicoSound-Tiny

Press BOOTSEL while connecting the Pico and copy the UF2 file to the drive `RPI-RP2`. The stored configuration is kept.

### What's new in 1.3

- Same version number as the servo firmwares.

Changes since 1.1:

- The sound commands are processed by `loop1()`. Core 1 is stopped while the flash is written, before a crash was possible.
- Incomplete or disturbed LED signals don't lead to a hang any longer.
- A failed write to the flash is shown by the status LED.
- Receiving serial commands doesn't block the firmware any longer. `~MLLINFO` additionally reports the hardware.
- The data stored by previous versions are still used.

### License

Business Source License 1.1, see `LICENSE.txt`.

---

Kurzbeschreibung
----------------
Diese Firmware läuft auf einem Raspberry Pi Pico und steuert bis zu 6 Soundmodule (JQ6500 oder MP3-TF-16P) über serielle Leitungen. Sie ist Teil des MobaLedLib-Projekts, belegt zwei RGB LEDs im LED-Bus (je 3 Soundmodule) und verhält sich wie die ATTiny-Module, die vorhandenen MobaLedLib-Makros können also verwendet werden. Die Typen der Soundmodule werden im Flash gespeichert.

### Anschlüsse

| GPIO | Funktion |
|---|---|
| 0 – 5 | Soundmodule |
| 15 | LED-Bus, Dateneingang |
| 14 | LED-Bus, Datenausgang |
| 13 | Status-LED |
| 8 | Taster für Log-Ausgaben |

### Status-LED

| Anzeige | Bedeutung |
|---|---|
| drei Blitze: grün, rot, grün | Start, bei jeder Firmware anders |
| aus | online, alles in Ordnung |
| rot, langsam blinkend | kein Signal am Dateneingang |
| gelb, blinkend | es werden nicht alle LEDs dieses Moduls empfangen |
| blau, blinkend | fehlerhaftes Signal |
| gelb, weiß, blau | Identifizierung mit `~MLLIDENT 1` |
| rot, kurze Blitze | Flash nicht nutzbar oder letzter Schreibvorgang fehlgeschlagen |

### Serielle Kommandos (USB, 115200 Baud)

| Kommando | Funktion |
|---|---|
| `~MLLINFO` | meldet Typ, Plattform, Hardware und Version der Firmware |
| `~MLLIDENT 1` | Status-LED zeigt 3 Sekunden lang das Identifizierungssignal, jede Wiederholung verlängert |
| `~MLLIDENT 0` | beendet das Identifizierungssignal |

Log-Ausgaben: Taster kurz drücken wählt das Log aus, lang drücken schaltet es ab. Ist er beim Start gedrückt, sind alle Logs eingeschaltet.

### Bauen und installieren

Gebaut wird mit [PlatformIO](https://platformio.org). Die UF2-Datei wird in den Ordner `firmware` kopiert:

    pio run -e PicoSound-Tiny

Den Pico mit gedrückter BOOTSEL-Taste anschließen und die UF2-Datei auf das Laufwerk `RPI-RP2` kopieren. Die gespeicherte Konfiguration bleibt erhalten.

### Neu in 1.3

- Gleiche Versionsnummer wie die Servo-Firmwares.

Änderungen seit 1.1:

- Die Soundkommandos werden in `loop1()` verarbeitet. Core 1 wird beim Schreiben in den Flash angehalten, vorher war ein Absturz möglich.
- Unvollständige oder gestörte LED-Signale führen nicht mehr zum Hängenbleiben.
- Ein fehlgeschlagener Schreibvorgang im Flash wird von der Status-LED angezeigt.
- Der Empfang serieller Kommandos blockiert die Firmware nicht mehr. `~MLLINFO` meldet zusätzlich die Hardware.
- Die von früheren Versionen gespeicherten Daten werden weiter verwendet.

### Lizenz

Business Source License 1.1, siehe `LICENSE.txt`.
