# NGG Zeiterfassung · Campus Glienicke

Web-App (PWA) für Lehrkräfte zum Erfassen der Arbeitszeit auf dem Handy.
Adresse nach dem Veröffentlichen: **https://cerebros-cyber.github.io/Zeiterfassung/**

Anleitung zum Ausdrucken: **https://cerebros-cyber.github.io/Zeiterfassung/Anleitung.pdf**

## Funktionen

- **Zeiten erfassen**: direkt auf „Heute“ oder nachträglich – Datum, Beginn und Ende **in Viertelstunden** (oder per Umschalter **nur eine Dauer** ohne Uhrzeit), Label, Notiz. Ein Kommen/Gehen-Timer gibt es nicht mehr. Optional **gegenzurechnende Schulstunden**: jede zählt 40/26 Zeitstunden und wird von der Dauer abgezogen (Ergebnis nie unter 0).
- **Rundung zugunsten der Lehrkraft**: Abzüge (gegengerechnete Schulstunden) werden auf volle Viertelstunden **abgerundet**, angerechnete Zeiten, Summen und Durchschnitte auf volle Viertelstunden **aufgerundet**.
- **Blöcke**: Eigener Menüpunkt „Blöcke“ – Zeiten über längere Zeiträume zusammenfassen (z. B. Schulfahrt, Projektwoche, Abiturkorrekturen), optional mit zusätzlich gegenzurechnenden Schulstunden für den ganzen Block. Block-Zeiten zählen nicht zur Wochen-/Monatsauswertung, zum CSV-Export und zum monatlichen Verrechnungsstunden-PDF. Sie werden nur nach Auswahl gedruckt: je Block ein Vorgang auf dem Schulformular plus Anlage mit Einzelnachweis. Gedruckte Blöcke bekommen einen Vermerk („gedruckt am …“, im PDF bei erneutem Druck „Erneuter Ausdruck“); die Übersicht zeigt offene und ausgewertete Blöcke.
- **Stundenplan**: feste Stunden per Stundenraster oder freien Zeiten, optional mit Gültigkeit (z. B. Halbjahr). Automatisch bis heute oder für einen Zeitraum eintragen. Ferien (openholidaysapi.org), Feiertage (lokal berechnet) und eigene freie Tage werden übersprungen. Einzeln gelöschte Stunden kommen nicht wieder.
- **Einträge**: wahlweise als **Woche** oder **Monat** anzeigen, mit Pfeilen blättern.
- **Löschen nach Zeitraum**: Unter „Einträge“ → „Löschen …“ alle Einträge eines Zeitraums löschen – wahlweise nur bestimmte Labels und nur Stundenplan- oder eigene Einträge, mit Rückgängig.
- **Labels**: Arbeitsgemeinschaften, Aufsichten, Besondere Aufgaben, Elternsprechtag, Exkursionen, Fachbereichsarbeit, Fortbildungen, Klassenkonferenzen, Schulfahrten, Schulveranstaltungen, Team-Events, Vorbereitungen Schulveranstaltungen – plus eigene mit Farbe. Oben stehen die fünf meistgenutzten, darunter alle übrigen alphabetisch.
- **Auswertung**: Woche, Monat, Schuljahr oder freier Zeitraum, Labels frei wählbar; Summe, Durchschnitte, Diagramm, Aufteilung nach Label, Unterrichtsstunden à 45 min; CSV-Export. Darunter alle Einträge der Auswahl nach Tagen (antippen zum Bearbeiten). Zeiten aus Blöcken sind nicht enthalten (mit Hinweis, wie viel ausgenommen ist).
- **Verrechnungsstunden (PDF)**: Unter „Auswertung“ → „Verrechnungsstunden als PDF …“ Monat und Kategorien (Labels) wählen. Die App füllt das Schulformular `vorlagen/verrechnungsstunden.pdf`: pro Vorgang eine Vorderseite (Lehrkraft, Schuljahr, Monat, Was = Label + Notiz, Wann, Zeitumfang, bei Schulfahrten Abreise/Ankunft), jeweils gefolgt von der Rückseite mit den Regeln. Alle Felder einschließlich „Bemerkungen“ bleiben im PDF ausfüllbar. Gegengerechnete Schulstunden stehen im Feld „Ggf. gegenzurechnende Zeiten“ und unter „Bemerkungen“. Optional pro Tag & Label zusammenfassen. Zeiten aus Blöcken sind nicht enthalten – die werden separat gedruckt. PDF-Erzeugung mit [pdf-lib](https://pdf-lib.js.org) (MIT, `vendor/`).
- **Speicher**: lokal im Browser, optional **Abgleich über OneDrive** (Datei `Apps/<App-Name>/zeiterfassung.json`). Zusätzlich Sicherung als Datei (z. B. in iCloud Drive).

## So benutzt du die App

### Zeit erfassen
1. Auf **„Heute“** im Kasten „Zeit erfassen“ das **Datum** prüfen (vorbelegt mit heute).
2. Oben wählen, wie du erfasst:
   - **Beginn & Ende**: Stunde und Minute über die Auswahlfelder einstellen. Es gibt nur volle Viertelstunden (00, 15, 30, 45).
   - **Nur Dauer**: keine Uhrzeit, nur die Dauer in Stunden und Minuten (ebenfalls in Viertelstunden).
   Die Knöpfe 15 min … 3 h setzen die Dauer mit einem Tipp. Die App merkt sich deine Wahl für den nächsten Eintrag.
3. **Label** antippen. Fehlt eins, über „+ Label“ anlegen.
4. Falls an dem Tag Unterricht ausgefallen ist, der gegengerechnet wird: **Gegenzurechnende Schulstunden** eintragen. Die App zeigt dir sofort die Rechnung, z. B. „6:00 h − 2 Schulstunden × 40/26 (185 min, abgerundet 3:00 h) = angerechnet 3:00 h“.
5. Optional einem **Block** zuordnen – fehlt er noch, über **„+ Neuer Block“** direkt hier anlegen (Bezeichnung, Zeitraum) – und eine **Notiz** schreiben, dann **Speichern**. Mit „Rückgängig“ im Hinweis unten lässt sich das sofort zurücknehmen.

Für andere Tage: unter **„Einträge“** beim jeweiligen Tag auf **+** tippen. Einen Eintrag antippen, um ihn zu ändern oder zu löschen.

### Wie gerundet wird
Alle Rechnungen gehen zu deinen Gunsten auf volle Viertelstunden aus:
- **Abzüge werden abgerundet.** 1 Schulstunde = 40/26 h = 92,3 min → abgezogen werden 1:30 h.
- **Angerechnete Zeiten, Summen und Durchschnitte werden aufgerundet.** Eine Stundenplan-Stunde von 08:45 bis 10:35 (110 min) zählt 2:00 h.

### Monat abrechnen (Verrechnungsstunden)
1. **„Auswertung“** → **„Monat“**, mit den Pfeilen den Monat wählen.
2. **„Verrechnungsstunden als PDF …“** → Lehrkraft, Kategorien und „Jeder Eintrag“ oder „Pro Tag & Label“ wählen → **„PDF erstellen“** → **„PDF teilen / speichern“**.
3. Zeiten, die in einem Block stecken, fehlen hier bewusst. Der Hinweis im Fenster zeigt, wie viele es sind.

### Blöcke: längere Zeiträume zusammenfassen
Für alles, was sich über mehrere Tage erstreckt und gesondert abgerechnet wird, z. B. Schulfahrt, Projektwoche oder Abiturkorrekturen.

1. Unten im Menü **„Blöcke“** → **„Neuer Block“**.
2. **Bezeichnung** und **Zeitraum** eingeben. Darunter erscheinen alle Einträge aus dem Zeitraum: anhaken, was zum Block gehört („Alle“ / „Keine“ hilft).
3. Neue Zeiten direkt im Block über **„Zeit im Block eintragen“** erfassen, oder beim normalen Erfassen unter „Block“ auswählen bzw. dort mit „+ Neuer Block“ gleich anlegen.
4. Optional **zusätzlich gegenzurechnende Schulstunden** für den ganzen Block eintragen (Abzug wird abgerundet). Der Kasten zeigt Summe, Abzug und das, was angerechnet wird.
5. **Speichern.** Der Block steht jetzt unter **„Offen“**.

### Blöcke drucken
1. Einen Block öffnen → **„Block als PDF drucken“**, oder in der Blöcke-Übersicht **„Drucken …“** und mehrere Blöcke anhaken (offene sind vorausgewählt).
2. **„PDF erstellen“** → **„PDF teilen / speichern“**. Jeder Block wird ein Vorgang auf dem Schulformular (mit Rückseite); am Ende folgt je Block eine **Anlage mit allen einzelnen Zeiten**.
3. Danach wandert der Block nach **„Ausgewertet (gedruckt)“** und trägt den Vermerk **„gedruckt am …“**. Druckst du ihn noch einmal, steht im PDF **„Erneuter Ausdruck – bereits gedruckt am …“**.
4. Versehentlich gedruckt? Direkt „Rückgängig“ tippen, oder später im Block **„Vermerk entfernen“** – dann ist er wieder offen.

Wird ein Block gelöscht, bleiben seine Zeiten erhalten und zählen wieder zur normalen Auswertung.

### Nach einem Update
Die App einmal mit Internet öffnen, komplett schließen und neu öffnen – dann läuft die neue Version. Bei Abgleich über OneDrive bitte **alle Geräte** aktualisieren, bevor du Blöcke anlegst: Eine ältere Version kennt keine Blöcke und kann sie beim Abgleich entfernen.

Läuft aus der früheren Version noch eine Kommen-Zeit, zeigt „Heute“ einen Hinweis: **„Als Eintrag übernehmen“** (Beginn wird ab-, Ende aufgerundet) oder **„Verwerfen“**.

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
