# SIMPLORIS AI-Security-Prüfkatalog

**Ein frei nutzbarer Prüfkatalog für die Sicherheit von KI-Anwendungen – konkret, prüfbar und praxisnah.**

[![Lizenz: CC BY 4.0](https://img.shields.io/badge/Lizenz-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/deed.de)
![Version](https://img.shields.io/badge/Version-2.0-38bdf8.svg)

Herausgegeben von [SIMPLORIS](https://simploris.de)

---

## Worum geht es?

Regelwerke wie die EU-KI-Verordnung, ISO/IEC 42001 oder der BSI-Kriterienkatalog A5 legen fest, **dass** KI-Systeme sicher entwickelt und betrieben werden müssen. Sie bleiben dabei überwiegend auf der Ebene von Managementsystem und Prozessen.

Dieser Katalog setzt eine Ebene tiefer an: Er beschreibt **was konkret geprüft wird**, wenn es um die Sicherheit einer KI-Anwendung geht – von Prompt Injection über RAG-Wissensquellen und KI-Agenten bis zur Lieferkette von Modellen.

## Aufbau

| Ebene | Anzahl | Beispiel |
|---|---|---|
| Schutzdomänen | 18 | SD-08 Eingabe- und Prompt-Sicherheit |
| Kontrollfunktionen | 35 | KF-02.01 Berechtigungen steuern |
| Kontrollziele | 74 | KZ-02.01.02 Berechtigungen für KI-Dienste und verbundene Werkzeuge nach Least Privilege |

Zu **jedem Kontrollziel** gibt es eine verständliche Erläuterung („Worum geht es?“) und drei Prüffragen mit Beispielen für mögliche Nachweise:

- **Governance** – Was ist geregelt, und wer ist zuständig?
- **Technik** – Wie ist es technisch umgesetzt?
- **Wirksamkeit** – Woran erkennen Sie, dass es tatsächlich funktioniert?

Zusätzlich verweist jedes Kontrollziel auf

- die adressierten **MITRE-ATLAS-Techniken** (Spalte U),
- die **OWASP-Top-10-Risiken für LLM-Anwendungen 2025** (Spalte V),
- die thematisch passenden Kriterien des **BSI A5 Trustworthiness-Basismoduls** (Spalte W) und
- die Referenzsteuerungen aus **ISO/IEC 42001 Anhang A** (Spalte X).

Das Blatt „Referenzen“ erläutert die IDs. IDs in Klammern, z. B. `(VAV.1.1)`, kennzeichnen einen **nur übergreifenden Bezug**: Das Regelwerk fordert das Thema nicht konkret, ein Nachweis ließe sich dort aber einordnen. Ein „–“ bedeutet: kein Bezug.

| | BSI A5 | ISO/IEC 42001 |
|---|---|---|
| direkter Bezug | 40 | 22 |
| nur übergreifender Bezug | 32 | 21 |
| kein Bezug | 2 | 31 |

Anders gesagt: Die Regelwerke legen fest, *dass* KI-Sicherheit geregelt sein muss – dieser Katalog beschreibt, *was* konkret geprüft wird.

Die Bewertung erfolgt je Kontrollziel mit *erfüllt*, *teilweise erfüllt*, *nicht erfüllt*, *nicht prüfbar* oder *nicht anwendbar*.

### Die 18 Schutzdomänen

| ID | Schutzdomäne |
|---|---|
| SD-01 | Modell- und Artefaktschutz |
| SD-02 | Identitäts- und Berechtigungsmanagement |
| SD-03 | Schnittstellen- und API-Sicherheit |
| SD-04 | Informations- und Ausgabeschutz |
| SD-05 | Protokollierung und Angriffserkennung |
| SD-06 | KI-Lieferkette und Komponentenintegrität |
| SD-07 | Daten- und Trainingsintegrität |
| SD-08 | Eingabe- und Prompt-Sicherheit |
| SD-09 | RAG- und Wissensquellensicherheit |
| SD-10 | Agenten-, Tool- und Aktionssicherheit |
| SD-11 | Kontext-, Memory- und Konfigurationsschutz |
| SD-12 | Modellrobustheit und Sicherheitsvalidierung |
| SD-13 | Betrieb, Isolation und Systemhärtung |
| SD-14 | Ausgabequalität und Inhaltsintegrität |
| SD-15 | Missbrauchsprävention und Governance |
| SD-16 | Datenschutz und Trainingsdatenvertraulichkeit |
| SD-17 | Governance, Inventarisierung und Kompetenzen |
| SD-18 | Verfügbarkeit und Ressourcenschutz |

## Nutzung

1. [`SIMPLORIS_AI-Security-Pruefkatalog_v2.0.xlsx`](SIMPLORIS_AI-Security-Pruefkatalog_v2.0.xlsx) herunterladen.
2. Im Blatt **„Titel und Hinweise“** die Anleitung lesen.
3. Im Blatt **„Kontrollziele“** die drei Fragen je Zeile beantworten (gelbe Spalten O–R).
4. Spalten S und T (Bewertung, Feststellung) füllt die prüfende Person aus – bei einer Selbstbewertung Sie selbst.

Der Katalog eignet sich für

- **Selbstbewertungen** von Entwicklungs- und Betriebsteams,
- die **Vorbereitung auf Audits** und Zertifizierungen,
- **interne Audits** durch ISB, KI-Beauftragte oder Revision,
- als **Anforderungsliste** bei Auswahl und Beschaffung von KI-Lösungen.

> **Wichtig:** Tragen Sie keine Passwörter, API-Schlüssel oder personenbezogenen Daten in die Datei ein – nur Verweise auf Nachweise.

## Bezüge

Der Katalog ist eine eigenständige Arbeit. Er orientiert sich inhaltlich an anerkannten Grundlagen, u. a.:

- EU-KI-Verordnung (Verordnung (EU) 2024/1689)
- ISO/IEC 42001 – KI-Managementsystem
- BSI A5 – Horizontales Trustworthiness-Basismodul
- OWASP Top 10 für LLM-Anwendungen
- MITRE ATLAS

Die Zuordnungen zu allen vier Grundlagen stehen direkt im Katalog. Er gibt deren Texte nicht wieder und ersetzt sie nicht.

## Abgrenzung

Der Katalog prüft die **Informationssicherheit** von KI-Anwendungen: ob Maßnahmen gegen KI-spezifische Angriffe und Risiken geregelt, technisch umgesetzt und wirksam sind.

**Nicht geprüft** wird die rechtliche Zulässigkeit der Verarbeitung – insbesondere nicht, ob eine Rechtsgrundlage für die Verarbeitung personenbezogener Daten besteht (z. B. Art. 6 und 9 DSGVO oder bereichsspezifische Vorschriften wie das Sozialgesetzbuch), ob eine Datenschutz-Folgenabschätzung erforderlich ist oder wie ein KI-System nach der KI-Verordnung einzustufen ist. Wo Kontrollziele Datenschutzunterlagen oder Angaben nach der KI-Verordnung nennen, dienen diese als Nachweis für Sicherheitsmaßnahmen; ob sie rechtlich ausreichen, bewertet der Katalog nicht.

Klären Sie die rechtliche Zulässigkeit daher vorab oder parallel mit Ihrem Datenschutzbeauftragten bzw. Ihrer Rechtsabteilung.

## Lizenz

Dieser Katalog steht unter der Lizenz **[Creative Commons Namensnennung 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.de)**.

Sie dürfen ihn kostenlos nutzen, weitergeben und anpassen – auch kommerziell, etwa für eigene Audits oder Beratungsleistungen. Bedingung ist eine Namensnennung, zum Beispiel:

> „SIMPLORIS AI-Security-Prüfkatalog“ v2.0 von Thomas Schläger, Konstantin Königshofen und Mohammad Qanah, herausgegeben von SIMPLORIS (simploris.de), lizenziert unter CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/deed.de)

Bitte geben Sie an, ob Sie Änderungen vorgenommen haben. Bearbeitete Fassungen dürfen nicht den Eindruck erwecken, von SIMPLORIS zu stammen oder von SIMPLORIS geprüft worden zu sein.

## Haftungsausschluss

Der Katalog wird ohne Gewähr bereitgestellt. Er ist eine Arbeitshilfe und ersetzt weder Rechtsberatung noch Zertifizierung. Ein vollständig ausgefüllter Katalog ist kein Nachweis der Konformität mit einer Norm oder Rechtsvorschrift.

## Feedback und Beiträge

Fehler gefunden, Kontrollziel vermisst, Formulierung unklar? Gern als [Issue](https://github.com/SIMPLORIS-AI-Security/ai-security-pruefkatalog/issues) oder per E-Mail an [info@simploris.de](mailto:info@simploris.de).

## Unterstützung bei der Anwendung

Sie möchten den Katalog nicht allein durcharbeiten? SIMPLORIS begleitet Sie beim KI-Sicherheitsaudit – von der Erhebung bis zum priorisierten Maßnahmenplan: [simploris.de](https://simploris.de)
