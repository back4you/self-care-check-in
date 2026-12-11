# 🌱 Self-Care Check-in

Mini-App für schnelle Selbstfürsorge-Check-ins (2 Minuten). Online: https://back4you.github.io/self-care-check-in/

**Features:**
- **Garten als Feedback:** Jeder Check-in lässt eine Pflanze sprießen. Der Garten wächst mit animiertem Aufbau und zeigt, wie oft du schon dran warst (Zähler oben links).
- **Follow-up zuerst:** Beim Öffnen zeigt die App die Aktivität deines letzten Check-ins und fragt, ob du dich darum gekümmert hast (Ja / Nicht geschafft). Die Antwort wird im Feld Erledigt vermerkt.
- Check-in: Stimmung (1–10), Gefühl und Aktivität ("Was kannst du dir gerade Gutes tun?"), jeweils mit Klick-Chips.
- Offline-Puffer: Ohne Netz bleibt der Eintrag lokal im Browser und wird beim nächsten Öffnen automatisch nachgesendet.

## Setup

### 1. Baserow-Tabelle anlegen
Tabelle mit genau diesen Feldern (Namen müssen exakt so lauten):

| Feldname | Feldtyp |
| --- | --- |
| Datum | Datum (mit Uhrzeit) |
| Stimmung | Zahl (Ganzzahl) |
| Gefühl | Text (eine Zeile) |
| Aktivität | Text (eine Zeile) |
| Erledigt | Checkbox (fürs Follow-up: "habe ich mich drum gekümmert?") |

### 2. API-Token erstellen
In Baserow: Profil → Einstellungen → Datenbank-Token erstellen, Zugriff auf diese Tabelle mit **Schreibrecht**. Notiere Tabellen-ID (steht in der URL der Tabelle: table/12345) und Token.

### 3. App verbinden
App öffnen (URL oben), unten unter "Einstellungen (Baserow)" URL, Tabellen-ID und Token eintragen → Speichern → Seite neu laden.

Alternativ die Werte direkt oben in index.html bei DEFAULTS hinterlegen.

## Erinnerung einbinden
Die Ubuntu-Erinnerung (~/bin/reminder.sh) öffnet bei "Bin dabei" die Online-App.

## Technisches
- Single-File-HTML, keine Abhängigkeiten, kein Build-Schritt.
- Konfiguration und Offline-Warteschlange liegen im localStorage des Browsers.
- API: POST/GET /api/database/rows/table/{id}/?user_field_names=true, Follow-up via PATCH .../rows/table/{id}/{rowId}/.
- Garten: ab 40 Check-ins ist der Garten "voll blühend", der Zähler zählt weiter.
