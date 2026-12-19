# Änderungsprotokoll

## Etappe 1 – Anzeige folgt dem Band

Hauptbalken, große Anzeige, Zeigerinstrument, Wirkungsgrad und Verlauf zeigen bei 2 m die ANT-Brücke, bei 70 cm die FLT-Brücke. Schutzfunktionen, Eingangsmessung und Kalibrierdaten sind unverändert.

## 2026-12-14 – Anpassungen für 2 m / 70 cm

Übernahme aus dem lokalen Entwicklungsstand.

| Datei (User/src) | Änderung |
|---|---|
| `bandsel.c` | Nur Tasten für 2 m und 70 cm, leere Felder gesperrt; automatische Bandwahl unter 200 MHz = 2 m, sonst 70 cm; Bandrelais 1 = 2 m, Bandrelais 2 = 70 cm |
| `flashdata.c` | Bandmodus fest auf 5 (V/U/SHF), auch nach dem Laden gespeicherter Daten |
| `system.c` | Bandmodus im Systemmenü nicht mehr änderbar |
| `controller.c` | Abschaltung bei zu hoher Steuerleistung im Kalibriermenü deaktiviert |
| `menu.c` | Neuer Startbildschirm („Dual Amplifier for 2m and 70cm“, schwarz/grün); größerer Touch-Bereich für die Lüfter-Taste |

**Achtung:** Im Kalibriermenü bestehen weder SWR-Schutz noch Steuerleistungs-Schutz.

## 2026-12-14 – Übernahme aus New_Display_7a

Übernahme der Änderungen aus [New_Display_7a](https://github.com/neodym123/New_Display_7a).

| Datei (User/src) | Vorher | Nachher |
|---|---|---|
| `controller.c` | SWR-Abschaltung auch im Kalibriermenü aktiv | Antennen- und Filter-SWR-Abschaltung im Kalibriermenü deaktiviert |
| `flashdata.c` | TX-Delay Standardwert 0 ms | 20 ms |
| `setup.c` | TX-Delay 0 bis 999 ms | 20 bis 1000 ms (Schutz vor Hot-Switching) |

**Achtung:** Im Kalibriermenü besteht kein SWR-Schutz.

**Hinweis:** Der neue Standardwert gilt erst, wenn die Defaultwerte geladen werden. Ein bereits gespeicherter TX-Delay bleibt erhalten, bis er im Setup neu eingegeben wird.
