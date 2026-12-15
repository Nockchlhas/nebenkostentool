# Nebenkosten WEG (PWA)

Installierbare Web-App für die Nebenkostenabrechnung einer WEG. Alle Daten liegen nur lokal im Browser des Geräts
(localStorage). Sicherung: Datei-Export oder OneDrive (Ordner `Nebenkostentool-Daten/backup.json`).

**Keine Daten ins Repository legen.** Startdaten kommen aus `startdaten.json` (nicht im Repo) per Import.

## Einrichtung OneDrive (einmalig, kostenlos)
1. https://entra.microsoft.com → Anwendungen → App-Registrierungen → Neue Registrierung.
2. Name frei; Kontotypen: „Nur persönliche Microsoft-Konten".
3. Umleitungs-URI: Plattform „Single-Page-Anwendung (SPA)", Wert = Adresse der App (Adresse der veröffentlichten App).
4. Unter API-Berechtigungen: Microsoft Graph → Delegiert → `Files.ReadWrite`.
5. „Anwendungs-(Client-)ID" in der App unter Einstellungen → Daten & OneDrive eintragen.

## Hosting
GitHub Pages (Branch `main`, Ordner `/`). Hinweis: Pages aus einem privaten Repository braucht einen kostenpflichtigen GitHub-Plan.
