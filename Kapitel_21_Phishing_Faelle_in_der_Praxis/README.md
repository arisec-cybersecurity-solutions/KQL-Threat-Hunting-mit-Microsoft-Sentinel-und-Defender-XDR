# Kapitel 21: Phishing-Fälle in der Praxis

| Abfrage | Titel |
|---|---|
| [21.2-1](Abfrage_21.2-1.kql) | Phishing-Simulation 1 – Baseline Credential Harvest: Ausgabe bestimmter Columns |
| [21.2-2](Abfrage_21.2-2.kql) | Phishing-Simulation 1 – Baseline Credential Harvest: Suche nach malicious URL mit KQL und definierter Ausgabe |
| [21.2-3](Abfrage_21.2-3.kql) | Phishing-Simulation 1 – Baseline Credential Harvest: Direkte Abfrage von UrlClickEvents |
| [21.2-4](Abfrage_21.2-4.kql) | Phishing-Simulation 1 – Baseline Credential Harvest: Kombinierte Suche mit Search (Absender + malicious URL) |
| [21.2-5](Abfrage_21.2-5.kql) | Phishing-Simulation 1 – Baseline Credential Harvest: Alle Mails des Absenders direkt aus EmailEvents |
| [21.2-6](Abfrage_21.2-6.kql) | Phishing-Simulation 1 – Baseline Credential Harvest: Host Connection und App-/Process-Analyse |
| [21.2-7](Abfrage_21.2-7.kql) | Phishing-Simulation 1 – Baseline Credential Harvest: Host Incident relevante Columns |
| [21.3-1](Abfrage_21.3-1.kql) | Phishing-Simulation 2 – Spalten der Tabelle EmailAttachmentInfo anzeigen |
| [21.3-2](Abfrage_21.3-2.kql) | Phishing-Simulation 2 – den Anhang über Zeitpunkt, Absender und Empfänger finden |
| [21.3-3](Abfrage_21.3-3.kql) | Phishing-Simulation 2 – alle Tabellen nach dem Hashwert des Anhangs durchsuchen |
| [21.3-4](Abfrage_21.3-4.kql) | Phishing-Simulation 2 – Malware Attachment – Project Manager – Job description: Relevante Spalten der Hashwertsuche |
| [21.3-5](Abfrage_21.3-5.kql) | Phishing-Simulation 2 – Malware Attachment – Project Manager – Job description: Direkte Hashwertsuche in DeviceFileEvents |
| [21.4-1](Abfrage_21.4-1.kql) | Phishing-Simulation 2 – Gemeinsame Variablen für die weitere Untersuchung definieren |
| [21.4-2](Abfrage_21.4-2.kql) | Phishing-Simulation 2 – Gesamte Gerätetimeline rund um das Öffnen anzeigen |
| [21.4-3](Abfrage_21.4-3.kql) | Phishing-Simulation 2 – Bekannte legitime Prozesse aus der Timeline ausfiltern |
| [21.4-4](Abfrage_21.4-4.kql) | Phishing-Simulation 2 – Suche nach Prozessen, die durch WINWORD.EXE gestartet wurden |
| [21.4-5](Abfrage_21.4-5.kql) | Auffällige Child-Prozesse von WINWORD.EXE anzeigen |
| [21.4-6](Abfrage_21.4-6.kql) | Phishing-Simulation 2 – Prüfen, ob das Dokument bearbeitet, umbenannt oder als Kopie gespeichert wurde |
| [21.4-7](Abfrage_21.4-7.kql) | Phishing-Simulation 2 – Netzwerkverbindungen von WINWORD.EXE prüfen |
| [21.4-8](Abfrage_21.4-8.kql) | Phishing-Simulation 2 – Alle Netzwerkaktivitäten des betroffenen Geräts prüfen |
| [21.4-9](Abfrage_21.4-9.kql) | Phishing-Simulation 2 – Suche nach zusätzlich heruntergeladenen Dateien beziehungsweise Payloads |
| [21.4-10](Abfrage_21.4-10.kql) | Phishing-Simulation 2 – Suche nach verdächtigen Download-Kommandos |
| [21.4-11](Abfrage_21.4-11.kql) | Phishing-Simulation 2 – Ausgelöste Microsoft-Defender-Alerts suchen |
| [21.4-12](Abfrage_21.4-12.kql) | Phishing-Simulation 2 – Defender-Alerts mit Schweregrad, Kategorie und Erkennungsquelle anreichern |
| [21.4-13](Abfrage_21.4-13.kql) | Phishing-Simulation 2 – Nicht interaktive Benutzeranmeldungen untersuchen |
| [21.4-14](Abfrage_21.4-14.kql) | Phishing-Simulation 2 – Interaktive Benutzeranmeldungen untersuchen |
| [21.4-15](Abfrage_21.4-15.kql) | Phishing-Simulation 2 – Kompakte Abschluss-Timeline |

Abfragen ohne eigene Nummer: [Weitere_Abfragen.kql](Weitere_Abfragen.kql)

[Zurück zur Übersicht](../README.md)
