# Kapitel 24: Unbekannte Skripte und Remote-Angriffe untersuchen

| Abfrage | Titel |
|---|---|
| [24.1-1](Abfrage_24.1-1.kql) | PowerShell-Prozesse auf dem betroffenen Host filtern (DeviceProcessEvents) |
| [24.1-2](Abfrage_24.1-2.kql) | PowerShell-Ausführungen auf das Admin-Konto eingrenzen |
| [24.1-3](Abfrage_24.1-3.kql) | Relevante Spalten der Prozess-Ereignisse projizieren |
| [24.1-4](Abfrage_24.1-4.kql) | Die beiden Ereignisse im Detail, zur besseren Lesbarkeit aufbereitet |
| [24.1-5](Abfrage_24.1-5.kql) | Datei-Ereignisse des betroffenen Hosts abfragen (DeviceFileEvents) |
| [24.1-6](Abfrage_24.1-6.kql) | Datei-Ereignisse auf den Pfad E:\ eingrenzen |
| [24.1-7](Abfrage_24.1-7.kql) | Spalten der Tabelle DeviceFileEvents mit getschema ermitteln |
| [24.1-8](Abfrage_24.1-8.kql) | Weitere Suche in DeviceEvents |
| [24.1-9](Abfrage_24.1-9.kql) | Suche nach den skriptgesteuerten Befehlszeilen (DeviceProcessEvents) |
| [24.1-10](Abfrage_24.1-10.kql) | Volltextsuche nach dem Pfad E:\ über alle Tabellen |
| [24.1-11](Abfrage_24.1-11.kql) | Tabellen mit gefülltem Feld AdditionalFields finden (union) |
| [24.1-12](Abfrage_24.1-12.kql) | DesktopName aus AdditionalFields per parse_json auslesen |
| [24.1-13](Abfrage_24.1-13.kql) | AdditionalFields per todynamic in JSON umwandeln und auslesen |
| [24.1-14](Abfrage_24.1-14.kql) | Nach dem Löschbefehl del suchen |
| [24.1-15](Abfrage_24.1-15.kql) | Alle gängigen Lösch-Methoden in einer Abfrage prüfen |
| [24.1-16](Abfrage_24.1-16.kql) | Kombinierte Hunting-Abfrage über alle relevanten Tabellen |
| [24.2-1](Abfrage_24.2-1.kql) | Remote-Angriffe – Netzwerkaktivitäten |
| [24.2-2](Abfrage_24.2-2.kql) | Remote-Angriffe – Angreifer-IP finden |

Abfragen ohne eigene Nummer: [Weitere_Abfragen.kql](Weitere_Abfragen.kql)

[Zurück zur Übersicht](../README.md)
