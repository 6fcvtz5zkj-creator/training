# Training – Kurzhantel-Ganzkörpertraining

iPhone-Web-App, die einen 16-Wochen-Halbmarathonplan mit Ganzkörper-Krafttraining (Kurzhanteln, Hantelbank) verbindet:
Tagesansicht, Kalender mit automatischer Umplanung, Läufe, Prognose, Kraft-Protokoll mit Pausentimer und Fortschrittsanalyse.

**App:** https://6fcvtz5zkj-creator.github.io/training/

- Trainingsdaten bleiben auf dem Gerät (IndexedDB). Extern geladen werden nur Kartenbilder (OpenStreetMap) und die Wetterprognose (Open-Meteo, CC BY 4.0).
- Karte: Leaflet 1.9.4 (BSD-2-Clause).
- Garmin-Läufe werden als JSON importiert (Zwischenablage oder Datei). Kein API-Schlüssel und keine Trainingsdaten in diesem Repository.
- Sicherung als JSON-Backup in iCloud Drive (Teilen → „In Dateien sichern“).
- Funktioniert offline (Service Worker).
- Installation: in Safari öffnen → Teilen → „Zum Home-Bildschirm“.
