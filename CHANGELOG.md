# Änderungshistorie

Alle wesentlichen Änderungen am SIMPLORIS AI-Security-Prüfkatalog werden hier dokumentiert.
Die Versionsnummern folgen dem Schema MAJOR.MINOR:

- **MAJOR** – Kontrollziele hinzugefügt, entfernt oder neu nummeriert (Ergebnisse nicht mehr direkt vergleichbar)
- **MINOR** – Formulierungen präzisiert, Erläuterungen oder Nachweisbeispiele ergänzt, Fehler korrigiert

## [1.0] – Dezember 2026

### Erstveröffentlichung

- 73 Kontrollziele in 35 Kontrollfunktionen und 18 Schutzdomänen
- je Kontrollziel Erläuterung sowie Prüffragen zu Governance, Technik und Wirksamkeit mit Nachweisbeispielen
- Referenzen je Kontrollziel auf MITRE-ATLAS-Techniken und OWASP Top 10 für LLM-Anwendungen 2025 sowie auf BSI A5 (Community-Draft v0.9) und ISO/IEC 42001:2023 Anhang A (Blatt „Referenzen“)
- Bewertungsskala: erfüllt, teilweise erfüllt, nicht erfüllt, nicht prüfbar, nicht anwendbar
- Veröffentlichung unter CC BY 4.0

## [1.0.1] – Dezember 2026

### Nennung der Autoren angepasst

- Mohammad Qanah und Konstantin Königshofen als Co-Autoren hinzugefügt

## [2.0] – Dezember 2026

### Hinzugefügt

- KZ-06.01.04: Bewertung von Verarbeitungsort, anwendbarem Recht und Datenverwendung externer KI-Dienste; Festlegung zulässiger Datenkategorien und technische Durchsetzung (z. B. Regionsbindung, Freigabelisten für ausgehenden Verkehr)
- Abgrenzung im Blatt „Titel und Hinweise“ (Abschnitt 5) und in der README: Der Katalog prüft Informationssicherheit, nicht die rechtliche Zulässigkeit der Verarbeitung (z. B. Rechtsgrundlagen nach DSGVO, Einstufung nach KI-Verordnung)

### Geändert

- KZ-05.04.01: Prüfung gesetzlicher und vertraglicher Meldepflichten bei KI-Vorfällen ergänzt (u. a. Art. 33/34 DSGVO, NIS-2/BSIG, Art. 73 KI-VO), einschließlich Einbindung des Datenschutzbeauftragten und Übung der Meldeentscheidung
- KF-05.04: Beschreibung und Beispiele um Eskalation und Meldung erweitert
- KZ-17.01.01: Verarbeitungsort bzw. Hosting-Region als Pflichtangabe im KI-Inventar
- SD-06: Beschreibung um externe KI-Dienste erweitert
- Anzahl der Kontrollziele: 74 (bisher 73)
- Versionsangaben in Fußzeilen und im Blatt „Lizenz und Version“ auf 2.0 aktualisiert

### Hinweis

- Die Änderungen gehen auf Praxis-Feedback von Sigrun Schnurbusch-Grund zurück. Vielen Dank!
