# Datenschutzerklärung für Kachel

**Stand:** 13.12.2026 · **Betrifft:** die Chrome-Erweiterung „Kachel – Tab-Übersicht“

## Kurzes Fazit

Kachel liest Daten von Tabs, die Sie ohnehin offen haben, und verarbeitet sie
ausschliesslich auf Ihrem Gerät. Es gibt keine Server, keine Konten, keine
Telemetrie und keine Weitergabe an Dritte.

## Welche Daten die Erweiterung verarbeitet

| Datum | Zweck | Speicherort |
| --- | --- | --- |
| Titel, URL und Favicon der offenen Tabs | Themen bilden, Board anzeigen, Chrome-Gruppen anlegen | Arbeitsspeicher des Browsers (`chrome.storage.session`), nicht dauerhaft |
| Anzahl und Zustand der Fenster | Vorschau des Zusammenlegens | Arbeitsspeicher des Browsers |
| Fensterbelegung vor dem Zusammenlegen | Rückgängig-Funktion | Arbeitsspeicher des Browsers, bis sie ausgeführt oder der Browser beendet wird |
| Ihre eigenen Themen-Namen, Zuordnungen und festgehaltenen Seiten | Ihre Eingriffe | `chrome.storage.local` auf Ihrem Gerät |
| Ihre Einstellungen | Board als Tab oder Fenster, Kontextmenü, KI, Schwelle | `chrome.storage.local` auf Ihrem Gerät |

## Was **nicht** geschieht

- **Keine Inhalte besuchter Seiten.** Kachel verlangt keine Host-Berechtigungen
  und liest keinen Text von Webseiten. Verarbeitet werden nur Titel, URL und
  Favicon – also genau die Angaben, die Chrome ohnehin in der Tab-Leiste zeigt.
- **Kein Netzwerk.** Die Erweiterung enthält keinen Code, der Daten an einen
  Server sendet. Es gibt keine Telemetrie, keine Absturzberichte und keine
  Update-Prüfung.
- **Keine Konten.** Es gibt keine Anmeldung, keine Kennung, kein Profil.
- **Keine Werbung, kein Tracking, keine Cookies.**
- **Kein Zugriff durch Dritte.** Niemand ausser Ihnen kann die Daten sehen.

## Optionale lokale KI

Wenn Sie die Namensvorschläge der KI einschalten, übergibt die Erweiterung
Titel und Domains der Tabs an das in Chrome eingebaute Sprachmodell
(Gemini Nano). Dieses Modell läuft **auf Ihrem Gerät**; die Daten werden
nicht an Google oder andere Server übertragen. Ist das Modell nicht verfügbar
oder nicht bereit, bleibt die Erweiterung unverändert funktionsfähig und
verwendet ihre eigene Themen-Engine. Das Modell wird von Chrome beim ersten
Gebrauch heruntergeladen – das entscheidet Chrome, nicht Kachel.

## Wie Sie Ihre Daten löschen

- Im Board entfernt die Schaltfläche **„Zurücksetzen“** alle eigenen Namen,
  Zuordnungen und festgehaltenen Seiten.
- Die Einstellungen lassen sich in den Chrome-Einstellungen unter
  **Erweiterungen → Kachel → Details → Speicher** löschen.
- Wird die Erweiterung deinstalliert, entfernt Chrome die zugehörigen Daten.

## Kontakt

Fragen zur Erweiterung: siehe Repository und Issue-Bereich des Projekts.
