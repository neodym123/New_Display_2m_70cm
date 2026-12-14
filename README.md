# DSP-7 (Display 7) für 2 m / 70 cm

[Deutsch](#deutsch) | [English](#english)

## Deutsch

Firmware für den DSP-7, eine Touchdisplay-Steuerung für HF-Leistungsverstärker (STM32F427VG). Die Originalsoftware stammt von **Kurt Moraw, DJ0ABR**. Dieses Repository enthält die nach STM32CubeIDE übertragene und angepasste Version (Basis: V1.7, Boardversion 72).

Variante für 2 m / 70 cm, abgeleitet von [New_Display_7a](https://github.com/neodym123/New_Display_7a). Arbeit in Gang; Änderungen stehen in [CHANGELOG.md](CHANGELOG.md).

### Funktionen
- Betrieb als PA-Controller oder als reines Leistungs-/SWR-Messgerät
- PTT-Ablaufsteuerung mit einstellbarem TX-Delay
- Schutzabschaltung bei Übertemperatur, Überstrom, Überspannung, zu hoher Steuerleistung, hohem SWR und zu langer Sendezeit
- Band- und Antennenumschaltung, Frequenzabfrage über Icom CI-V
- Lüftersteuerung, WLAN-Anbindung über ESP8266
- Menüs in Deutsch und Englisch

### Änderungen gegenüber dem Original
- Fest auf 2 m / 70 cm eingestellt (Bandrelais 1 = 2 m, Bandrelais 2 = 70 cm)
- Neuer Startbildschirm, größerer Touch-Bereich für die Lüfter-Taste
- SWR- und Steuerleistungs-Abschaltung sind im Kalibriermenü deaktiviert
- TX-Delay: 20 bis 1000 ms, Standardwert 20 ms

**Achtung:** Beim Kalibrieren besteht weder SWR- noch Steuerleistungs-Schutz. Nur mit passender Dummy-Load und kleiner Leistung arbeiten und das Menü erst verlassen, wenn PTT losgelassen ist.

### Bauen und Flashen
Projekt in STM32CubeIDE importieren und bauen. Die Menügrafiken sind **nicht** Teil des Kompilats. Sie müssen bereits im Flash ab `0x080A0000` liegen oder separat ergänzt werden.

Nutzung auf eigene Gefahr.

## English

Firmware for the DSP-7, a touch display controller for RF power amplifiers (STM32F427VG). The original software was written by **Kurt Moraw, DJ0ABR**. This repository contains the version ported to STM32CubeIDE and modified (based on V1.7, board version 72).

2 m / 70 cm variant, derived from [New_Display_7a](https://github.com/neodym123/New_Display_7a). Work in progress; see [CHANGELOG.md](CHANGELOG.md) (German).

### Features
- Works as a PA controller or as a stand-alone power/SWR meter
- PTT sequencing with adjustable TX delay
- Protective shutdown on overtemperature, overcurrent, overvoltage, excessive drive power, high SWR and excessive transmit time
- Band and antenna switching, frequency readout via Icom CI-V
- Fan control, Wi-Fi connection via ESP8266
- Menus in German and English

### Changes compared to the original
- Fixed to 2 m / 70 cm (band relay 1 = 2 m, band relay 2 = 70 cm)
- New start screen, larger touch area for the fan button
- SWR and drive power shutdown are disabled in the calibration menu
- TX delay: 20 to 1000 ms, default 20 ms

**Warning:** There is no SWR or drive power protection during calibration. Use a suitable dummy load and low power only, and do not leave the menu until PTT has been released.

### Building and flashing
Import the project into STM32CubeIDE and build it. The menu graphics are **not** part of the build. They must already be present in flash starting at `0x080A0000` or be added separately.

Use at your own risk.
