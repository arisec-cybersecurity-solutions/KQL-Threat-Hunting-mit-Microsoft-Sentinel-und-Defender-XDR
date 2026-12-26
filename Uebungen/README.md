# Lösungen der Übungsaufgaben

Es sind Vorschläge. Oft führt auch ein anderer Weg zum Ziel.

| Übung | Aufgabe | Lösung |
|---|---|---|
| 4.1 | Finde mit getschema heraus, welche Spalten SigninLogs zu Ort und Gerät enthält. Gib dann für die letzten 24 Stunden Zeitpunkt, Konto, Land und das Betriebssystem aus DeviceDetail aus. | [Loesung_4.1.kql](Loesung_4.1.kql) |
| 5.1 | Welche Programme wurden in den letzten sieben Tagen aus einem Downloads-Ordner gestartet? Zeige jeden Dateinamen mit Ordner nur einmal, alphabetisch sortiert. | [Loesung_5.1.kql](Loesung_5.1.kql) |
| 6.1 | Zu welcher Uhrzeit (UTC) gab es in den letzten drei Tagen die meisten fehlgeschlagenen Anmeldungen? | [Loesung_6.1.kql](Loesung_6.1.kql) |
| 7.1 | Welche Konten haben sich in den letzten sieben Tagen erfolgreich aus mehr als drei Ländern angemeldet? Gib die Länder als Liste mit aus. | [Loesung_7.1.kql](Loesung_7.1.kql) |
| 8.1 | Bei welchen Konten folgte auf mindestens fünf Fehlversuche innerhalb einer Stunde eine erfolgreiche Anmeldung von derselben IP-Adresse? | [Loesung_8.1.kql](Loesung_8.1.kql) |
| 9.1 | Welche IP-Adressen stehen in den Befehlszeilen von cmd.exe und powershell.exe, und auf wie vielen Geräten tauchen sie auf? | [Loesung_9.1.kql](Loesung_9.1.kql) |
| 10.1 | Zerlege AuthenticationDetails und zähle, welche Anmeldemethoden in den letzten sieben Tagen wie oft erfolgreich waren. | [Loesung_10.1.kql](Loesung_10.1.kql) |
| 11.1 | Passe eine Abfrage aus 11.4.2 so an, dass sie die Anmeldungen der letzten 14 Tage pro Tag als Zeitdiagramm zeigt – getrennt nach Erfolg und Fehlschlag. | [Loesung_11.1.kql](Loesung_11.1.kql) |
| 12.1 | Welche Konten hatten gestern mehr als dreimal so viele Fehlversuche wie im Schnitt der 14 Tage davor? Nutze materialize(), weil du dieselbe Teilabfrage zweimal brauchst. | [Loesung_12.1.kql](Loesung_12.1.kql) |
| 13.1 | Mach aus der Abfrage aus Übung 6.1 eine Funktion mit dem Parameter Zeitraum (Standard: 24 Stunden). Teste sie mit let und speichere sie dann wie in Abbildung 13.3-1. | [Loesung_13.1.kql](Loesung_13.1.kql) |
| 14.1 | Baue aus Übung 8.1 eine geplante Analyseregel. Wie oft läuft sie, wie weit schaut sie zurück, welche Entitäten ordnest du zu? | Text im Anhang des Buches |
| 15.1 | Zähle mit dem vereinheitlichenden Parser alle fehlgeschlagenen Anmeldungen der letzten 24 Stunden, egal aus welcher Quelle. Ermittle sie pro Zielkonto und Quell-IP-Adresse und zeig die häufigsten zuerst. Filtere über die Parameter des Parsers, nicht mit where. | [Loesung_15.1.kql](Loesung_15.1.kql) |
| 16.1 | Welche Automatisierungsregel und welches Playbook hängst du an die Regel aus Übung 14.1? | Text im Anhang des Buches |

[Zurück zur Übersicht](../README.md)
