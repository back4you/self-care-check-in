# 🌱 Self-Care Check-in

Mini-App für schnelle Selbstfürsorge-Check-ins (2 Minuten): Stimmung (1–10), Gefühl und Aktivität ("Was kannst du dir gerade Gutes tun?"). Speichert in eine eigene Baserow-Tabelle, mit Offline-Puffer: Wenn gerade kein Netz/API da ist, bleibt der Eintrag lokal im Browser und wird beim nächsten Öffnen automatisch nachgesendet.

## Setup

### 1. Baserow-Tabelle anlegen
Tabelle mit genau diesen Feldern (Namen müssen exakt so lauten):

| Feldname | Feldtyp |
| --- | --- |
| Datum | Datum (mit Uhrzeit) |
| Stimmung | Zahl (Ganzzahl) |
| Gefühl | Text (eine Zeile) |
| Aktivität | Text (eine Zeile) |

### 2. API-Token erstellen
In Baserow: Einstellungen → Datenbank-Token erstellen, Zugriff auf diese Tabelle mit **Schreibrecht**. Notiere Tabellen-ID (steht in der URL, wenn du die Tabelle öffnest: `table/12345`) und Token.

### 3. App verbinden
`index.html` im Browser öffnen (Doppelklick genügt), unten unter "Einstellungen (Baserow)" URL, Tabellen-ID und Token eintragen → Speichern. Fertig.

Alternativ die Werte direkt oben in `index.html` bei `DEFAULTS` hinterlegen.

## Erinnerung einbinden
Die Ubuntu-Erinnerung (`~/bin/reminder.sh`) öffnet bei "Bin dabei" diese App:
`LINK_URL="$HOME/self-care-check-in/index.html"` (schon voreingestellt).

## Technisches
- Single-File-HTML, keine Abhängigkeiten, kein Build-Schritt.
- Konfiguration und Offline-Warteschlange liegen im `localStorage` des Browsers.
- Sendet via `POST /api/database/rows/table/{id}/?user_field_names=true`.
