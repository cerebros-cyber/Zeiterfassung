# NGG Zeiterfassung · Campus Glienicke

Web-App (PWA) für Lehrkräfte zum Erfassen der Arbeitszeit auf dem Handy.
Adresse nach dem Veröffentlichen: **https://cerebros-cyber.github.io/Zeiterfassung/**

## Funktionen

- **Zeiten erfassen**: direkt auf „Heute“ oder nachträglich – Datum, Beginn und Ende **in Viertelstunden** (oder per Umschalter **nur eine Dauer** ohne Uhrzeit), Label, Notiz. Ein Kommen/Gehen-Timer gibt es nicht mehr. Optional **gegenzurechnende Schulstunden**: jede zählt 40/26 Zeitstunden und wird von der Dauer abgezogen (Ergebnis nie unter 0).
- **Rundung zugunsten der Lehrkraft**: Abzüge (gegengerechnete Schulstunden) werden auf volle Viertelstunden **abgerundet**, angerechnete Zeiten, Summen und Durchschnitte auf volle Viertelstunden **aufgerundet**.
- **Blöcke**: Unter „Auswertung“ → „Blöcke“ Zeiten über längere Zeiträume zusammenfassen (z. B. Schulfahrt, Projektwoche, Abiturkorrekturen), optional mit zusätzlich gegenzurechnenden Schulstunden für den ganzen Block. Block-Zeiten zählen nicht zur Wochen-/Monatsauswertung, zum CSV-Export und zum monatlichen Verrechnungsstunden-PDF. Sie werden nur nach Auswahl gedruckt: je Block ein Vorgang auf dem Schulformular plus Anlage mit Einzelnachweis. Gedruckte Blöcke bekommen einen Vermerk („gedruckt am …“, im PDF bei erneutem Druck „Erneuter Ausdruck“); die Übersicht zeigt offene und ausgewertete Blöcke.
- **Stundenplan**: feste Stunden per Stundenraster oder freien Zeiten, optional mit Gültigkeit (z. B. Halbjahr). Automatisch bis heute oder für einen Zeitraum eintragen. Ferien (openholidaysapi.org), Feiertage (lokal berechnet) und eigene freie Tage werden übersprungen. Einzeln gelöschte Stunden kommen nicht wieder.
- **Löschen nach Zeitraum**: Unter „Einträge“ → „Löschen …“ alle Einträge eines Zeitraums löschen – wahlweise nur bestimmte Labels und nur Stundenplan- oder eigene Einträge, mit Rückgängig.
- **Labels**: Arbeitsgemeinschaften, Aufsichten, Besondere Aufgaben, Elternsprechtag, Exkursionen, Fachbereichsarbeit, Fortbildungen, Klassenkonferenzen, Schulfahrten, Schulveranstaltungen, Team-Events, Vorbereitungen Schulveranstaltungen – plus eigene mit Farbe. Oben stehen die fünf meistgenutzten, darunter alle übrigen alphabetisch.
- **Auswertung**: Woche, Monat, Schuljahr oder freier Zeitraum, Labels frei wählbar; Summe, Durchschnitte, Diagramm, Aufteilung nach Label, Unterrichtsstunden à 45 min; CSV-Export.
- **Verrechnungsstunden (PDF)**: Unter „Auswertung“ → „Verrechnungsstunden als PDF …“ Monat und Kategorien (Labels) wählen. Die App füllt das Schulformular `vorlagen/verrechnungsstunden.pdf`: pro Vorgang eine Vorderseite (Lehrkraft, Schuljahr, Monat, Was = Label + Notiz, Wann, Zeitumfang, bei Schulfahrten Abreise/Ankunft), jeweils gefolgt von der Rückseite mit den Regeln. Alle Felder einschließlich „Bemerkungen“ bleiben im PDF ausfüllbar. Gegengerechnete Schulstunden stehen im Feld „Ggf. gegenzurechnende Zeiten“ und unter „Bemerkungen“. Optional pro Tag & Label zusammenfassen. PDF-Erzeugung mit [pdf-lib](https://pdf-lib.js.org) (MIT, `vendor/`).
- **Speicher**: lokal im Browser, optional **Abgleich über OneDrive** (Datei `Apps/<App-Name>/zeiterfassung.json`). Zusätzlich Sicherung als Datei (z. B. in iCloud Drive).

## Auf dem Handy installieren

**iPhone / iPad (Safari):** Adresse öffnen → Teilen-Symbol (Quadrat mit Pfeil) → „Zum Home-Bildschirm“ → „Hinzufügen“.

**Android (Chrome):** Adresse öffnen → Menü ⋮ → „App installieren“ bzw. „Zum Startbildschirm hinzufügen“.

## OneDrive einrichten (einmalig)

Die App braucht eine kostenlose App-Registrierung bei Microsoft:

1. Unter https://entra.microsoft.com (oder https://portal.azure.com) mit dem Microsoft-Konto anmelden → **App-Registrierungen** → **Neue Registrierung**.
2. Name: z. B. `NGG Zeiterfassung`. Kontotypen: **„Konten in einem beliebigen Organisationsverzeichnis und persönliche Microsoft-Konten“**.
3. Umleitungs-URI: Plattform **„Single-Page-Anwendung (SPA)“**, Adresse `https://cerebros-cyber.github.io/Zeiterfassung/`.
4. **Registrieren** → die **Anwendungs-ID (Client-ID)** kopieren.
5. Die ID in `index.html` bei `ONEDRIVE_CLIENT_ID` eintragen – oder in der App unter „Mehr → Speicherort & Abgleich → Erweitert“.

## Veröffentlichen

GitHub → Settings → Pages → Source: **GitHub Actions**. Jeder Push auf `main` veröffentlicht die App.
Bei Änderungen an Dateien `VERSION` in `sw.js` erhöhen.
