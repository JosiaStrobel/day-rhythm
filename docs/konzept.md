# Konzept Day Rhythm

_Einzige Stelle für Konzept und Entscheidungen._

## Ziel

Morgen- und Abendroutine mit einem Tipp pro Schritt erfassen (vor allem am Handy) und dabei einen **Anreiz** bekommen: sehen, ob Zielzeiten erreicht wurden, wie lange man noch im Bett lag und wie es sich über die Wochen entwickelt.

Abgrenzung: Sport mit GPS, Puls usw. bleibt bei einer Sport-App. Day Rhythm erfasst höchstens einen kurzen Eintrag (z. B. „Laufen, 40 min“), siehe „Später“.

## Funktionsübersicht

### Schritte

Frei einstellbare Liste von Schritten, jeweils mit Zeitpunkt. Standard (abgestimmt 2026-12-16):

| ID | Bezeichnung (de) | Gruppe |
|---|---|---|
| `wake` | Aufwachen | Morgen |
| `get-up` | Aufstehen | Morgen |
| `ready` | Fertig mit Anziehen und Bad | Morgen |
| `breakfast` | Fertig mit Frühstück und Bibellesen | Morgen |
| `leave` | Loslaufen zur Arbeit | Morgen |
| `arrive` | Ankommen auf Arbeit | Morgen |
| `bedtime` | Schlafengehen | Abend |

- Die ID ist fest und wird gespeichert (englisch, kebab-case). Die Bezeichnung ist nur Anzeige und darf sich ändern. Eigene Schritte bekommen eine ID aus der Bezeichnung, die danach nicht mehr geändert wird.
- Schritte lassen sich in den Einstellungen umbenennen, umsortieren (−/+ bzw. Menü), ausblenden und ergänzen. Ausgeblendete Schritte behalten ihre Daten.
- Optional pro Schritt: Wochentage, an denen er gilt (z. B. `leave`/`arrive` nur Mo–Fr).

### Erfassen

- Eigene Ansicht „Heute“ (`ItemView`), am Handy als Hauptweg; dazu Befehl „Open today“ und Ribbon-Symbol.
- **Tippen** auf einen Schritt = Zeitpunkt „jetzt“ speichern. Kurz danach „Undo“ (in der Notice bzw. am Schritt), falls verdrückt.
- **Gedrückt halten** (bzw. Rechtsklick) = Menü: Uhrzeit von Hand setzen oder ändern, löschen. So lassen sich vergessene Schritte nachtragen.
- Der nächste offene Schritt ist hervorgehoben; erledigte zeigen ihre Uhrzeit.
- Große Trefferflächen, am Handy unten Platz wegen der Navigationsleiste (siehe `docs/patterns.md`, Muster „Navigationsleiste am Handy“).
- Vortag nachtragen: Datum in der Ansicht wechseln (← / →).

### Tagesgrenze

- Ein Tag läuft bis zur **Tagesgrenze**, Standard **04:00** (Einstellung). `bedtime` um 00:30 gehört also noch zum Vortag.
- Ebenso gehört `wake` um 03:30 zum Vortag; bei normaler Routine kein Problem, sonst Grenze anpassen.

### Anreiz (Phase 1)

- **Zielzeiten** pro Schritt (optional, z. B. `get-up` bis 06:30): erreicht → grün, verpasst → dezent markiert. Ohne Zielzeit keine Wertung.
- **Dauern zwischen Schritten**, vor allem die **Liegedauer** (`wake` → `get-up`), sichtbar in der Ansicht „Heute“. Welche Dauern angezeigt werden, kommt aus einer Liste von Paaren in den Einstellungen; Standard: Liegedauer, Morgen gesamt (`get-up` → `leave`), Weg (`leave` → `arrive`).
- Schlafdauer (`bedtime` des Vortags → `wake`) als weitere Dauer.

### Später (Phase 2+)

- **Serie:** Tage am Stück, an denen alle bzw. ein gewähltes Ziel erreicht wurde.
- **Wochenblick:** Verlauf je Schritt (z. B. Median pro Woche, kleine Kurve), Liegedauer im Verlauf.
- **Sport:** Schritt-Typ „Aktivität“ mit kurzem Text und Dauer statt reinem Zeitpunkt.
- Abendliche Erinnerung an `bedtime` (nur solange Obsidian offen ist; keine System-Benachrichtigungen).

## Daten

- **Eigene Dateien, die nur das Plugin verwaltet** (entschieden 2026-12-16), nicht die Tagebuchnotiz. Das Tagebuch (journal-prayer) bleibt frei von Zeitstempeln; eine Kopplung gibt es höchstens über das Datum.
- Ordner als Einstellung, Standard `Day Rhythm/`.
- **Eine Datei pro Monat**, z. B. `Day Rhythm/2026-12.md`: kleine Dateien, wenig Konflikte beim Sync, ein Monat lässt sich als Ganzes lesen.
- Format (Vorschlag, in Schritt 1 festlegen): Frontmatter mit `schemaVersion`, Daten als Markdown-Tabelle im Text (eine Zeile pro Tag, eine Spalte pro Schritt-ID, Zellen `HH:MM`). Im Vault lesbar, in Git-Diffs gut zu verfolgen, auch für KI-Werkzeuge. Das Plugin schreibt die Datei selbst; Änderungen von Hand werden beim Lesen toleriert (unbekannte Spalten bleiben erhalten).
- Uhrzeiten in lokaler Zeit `HH:MM`, Datum `YYYY-MM-DD` (logischer Tag nach Tagesgrenze).
- Schreiben nur bei echter Änderung; Lesen pro Monat und gecacht.
- Formatbeschreibung für KI nach `.ai-context/day-rhythm/format.md` (siehe `docs/patterns.md`).

## Einstellungen

- Schritte (ID, Bezeichnung, Gruppe, Zielzeit, Wochentage, sichtbar)
- Angezeigte Dauern (Paare von Schritt-IDs)
- Tagesgrenze (Standard 04:00)
- Datenordner (Standard `Day Rhythm/`), KI-Ordner (`aiFolder`, Standard `.ai-context`)

## Entscheidungen

- 2026-12-16: Eigenes Plugin statt Teil von journal-prayer (anderes Thema, eigene Bedienung, frei einstellbare Schritte). Keine Abhängigkeit zu journal-prayer.
- 2026-12-16: Daten in eigenen Monatsdateien statt Properties der Tagebuchnotiz.
- 2026-12-16: Tagesgrenze 04:00 (einstellbar); `bedtime` nach Mitternacht zählt zum Vortag.
- 2026-12-16: Anreiz zuerst über Zielzeiten und Liegedauer; Serie und Wochenblick später.

## Umsetzungsschritte

1. Datenmodell und Monatsdatei: Tabelle lesen/schreiben, Tagesgrenze, Dauern (reine Funktionen mit Tests); Beispielbefehl und Beispiel-Einstellung des Presets ersetzen
2. Einstellungen: Schritte und Tagesgrenze (deklarative API)
3. Ansicht „Heute“: Tippen = jetzt, Undo, Menü per Gedrückthalten, Datum wechseln
4. Zielzeiten und Dauern in der Ansicht
5. Formatbeschreibung `.ai-context`
6. Phase 2: Serie, Wochenblick, Sport
