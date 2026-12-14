# Änderungsprotokoll

## 2026-12-14

Übernahme der Änderungen aus [New_Display_7a](https://github.com/neodym123/New_Display_7a).

| Datei (User/src) | Vorher | Nachher |
|---|---|---|
| `controller.c` | SWR-Abschaltung auch im Kalibriermenü aktiv | Antennen- und Filter-SWR-Abschaltung im Kalibriermenü deaktiviert |
| `flashdata.c` | TX-Delay Standardwert 0 ms | 20 ms |
| `setup.c` | TX-Delay 0 bis 999 ms | 20 bis 1000 ms (Schutz vor Hot-Switching) |

**Achtung:** Im Kalibriermenü besteht kein SWR-Schutz.

**Hinweis:** Der neue Standardwert gilt erst, wenn die Defaultwerte geladen werden. Ein bereits gespeicherter TX-Delay bleibt erhalten, bis er im Setup neu eingegeben wird.
