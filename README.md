# NachweisGen

> Erstellt Ausbildungsnachweise (Berichtsheft) als PDF oder Word (.docx) aus Jira-CSVs und Schulmanager-PDFs. Läuft komplett lokal und offline im Browser.
---

## ✨ Features

- **100 % Lokal & Datenschutzkonform:** Alle Dateien werden nur lokal in deinem Browser verarbeitet. Es findet kein Upload auf einen Server statt.
- **Offline nutzbar:** Das gesamte Tool besteht aus einer einzigen HTML-Datei und kann direkt aus dem Browser heruntergeladen und offline verwendet werden.
- **Automatischer Berufsschul-Abgleich:** Unterrichtsinhalte aus dem PDF von *schulmanager-online.de* ersetzen an Schultagen automatisch die betrieblichen CSV-Einträge.
- **Durchdachte Ausbildungs-Details:**
  - Automatische Nummerierung der Nachweise
  - Unterstützung für beliebig viele Jahreswechsel
  - Warnhinweis bei Abweichungen von den wöchentlichen Soll-Stunden
  - Manuelles Nachbearbeiten, Hinzufügen oder Löschen einzelner Zeilen und Wochen
- **Flexible Exporte:** Export als PDF, Word (`.docx` – kompatibel mit Microsoft Word & LibreOffice), Druckansicht oder gebündelt als ZIP-Archiv.
- **Lokale Entwurfssicherung:** Zwischenstände lassen sich jederzeit als CSV exportieren und später wieder einlesen.

---

## 📥 Wie komme ich an die Dateien?

### 1. CSV aus Jira exportieren
1. Öffne in Jira deinen **Time-Tracker** (über das linke Menü oder über **Apps**).
2. Filtere nach **deinem Benutzer** und wähle den gewünschten **Zeitraum** aus.
3. Klicke oben rechts auf **Exportieren** und wähle **CSV**.

### 2. PDF aus Schulmanager Online exportieren
1. Melde dich bei **schulmanager-online.de** an.
2. Gehe im Menü auf **Module** → **Klassenbuch**.
3. Drücke im Browser `Strg + P` (auf dem Mac `Cmd + P`) und wähle als Ziel **Als PDF speichern** – dabei werden automatisch alle Unterrichtsinhalte exportiert.

---

## 🚀 Nutzung

1. **Dateien laden:** Ziehe deine CSV-Datei aus Jira und/oder das Unterrichtsinhalte-PDF aus Schulmanager Online in das Upload-Feld (beides zusammen oder jeweils einzeln möglich).
2. **Einstellungen anpassen:** Trage die erste Nachweis-Nummer, dein Ausbildungsjahr (inklusive optionaler Jahreswechsel), deine Ausbildungsabteilung sowie die wöchentlichen Soll-Stunden ein.
3. **Prüfen & Exportieren:** Kontrolliere die generierten Wochen, bereinige bei Bedarf vertrauliche interne Ticket-Bezeichnungen und lade deine Nachweise als PDF, Word oder ZIP herunter.

---

## 🤝 Weitere Ticket- & Zeiterfassungstools

Aktuell ist der CSV-Import auf **Jira (Time-Tracker)** ausgelegt.  
Du nutzt in deinem Betrieb ein anderes Tool (z. B. **Clockify, Toggl Track, Kimai, Redmine, YouTrack oder GitLab**)?

Erstelle gerne ein Issue oder reiche eine **anonymisierte Beispiel-CSV** ein (Kopfzeile + 2–3 Zeilen mit Dummy-Texten genügen), damit das Format in zukünftigen Updates ergänzt werden kann!

---

## 🛠️ Entstehung & Technik

Dieses Projekt wurde von **Casq** konzipiert, gestaltet und veröffentlicht. Die technische Umsetzung des Quellcodes erfolgte KI-gestützt mit **Claude**.  
Das Tool ist bewusst als eigenständige Single-File-Webanwendung ohne Backend, ohne Cookies und ohne Tracking aufgebaut.

---

## 📄 Lizenz

Copyright © 2026 **Casq**

Dieses Projekt ist lizenziert unter der **Creative Commons Namensnennung – Nicht-kommerziell – Weitergabe unter gleichen Bedingungen 4.0 International Lizenz (CC BY-NC-SA 4.0)**.  
Vollständiger Lizenztext: https://creativecommons.org/licenses/by-nc-sa/4.0/deed.de

### Was das für dich bedeutet:
- ✅ **Frei nutzen & anpassen:** Du darfst das Tool und den Quellcode für dich, deine Berufsschule oder deinen Ausbildungsbetrieb frei verwenden und intern anpassen.
- ❌ **Nicht-kommerziell:** Der Verkauf, das Anbieten gegen Gebühr oder jede Form der kommerziellen Vermarktung sind untersagt.
- 🔄 **Weitergabe unter gleichen Bedingungen (ShareAlike):** Wenn du eine angepasste Version öffentlich teilst oder weiterverteilst, musst du den Quellcode unter derselben Lizenz (**CC BY-NC-SA 4.0**) zugänglich machen und **Casq** als ursprünglichen Urheber nennen.
