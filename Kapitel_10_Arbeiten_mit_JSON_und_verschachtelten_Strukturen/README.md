# Kapitel 10: Arbeiten mit JSON und verschachtelten Strukturen

| Abfrage | Titel |
|---|---|
| [10.1-1](Abfrage_10.1-1.kql) | dynamic-Datentyp – LocationDetails |
| [10.2-1](Abfrage_10.2-1.kql) | Ein dynamisches Objekt direkt mit dynamic() erzeugen |
| [10.2-2](Abfrage_10.2-2.kql) | Einen JSON-String mit parse_json() auspacken und einzelne Felder lesen |
| [10.2-3](Abfrage_10.2-3.kql) | todynamic() als Alias für parse_json() |
| [10.4-1](Abfrage_10.4-1.kql) | dynamic-Werte mit tostring(), toint() und tobool() in feste Datentypen wandeln |
| [10.5-1](Abfrage_10.5-1.kql) | Standort- und Geräteinformationen aus den dynamic-Spalten der Tabelle SigninLogs auspacken |
| [10.6-1](Abfrage_10.6-1.kql) | Optionale Geokoordinaten mit isnotempty() absichern |
| [10.7-1](Abfrage_10.7-1.kql) | Array-Elemente über die Indexnotation auslesen |
| [10.7-2](Abfrage_10.7-2.kql) | Die Tiefe eines Dateipfads bestimmen |
| [10.7-3](Abfrage_10.7-3.kql) | Ein Argument in einer Befehlszeile suchen |
| [10.7-4](Abfrage_10.7-4.kql) | Die ersten vier Argumente herausgreifen |
| [10.7-5](Abfrage_10.7-5.kql) | Pfadkomponenten wieder zusammensetzen |
| [10.7-6](Abfrage_10.7-6.kql) | Einen Rollennamen aus mehrfach verschachtelten Audit-Log-Feldern extrahieren |
| [10.8-1](Abfrage_10.8-1.kql) | Verschachtelte Eigenschaften mit mv-expand in einzelne Zeilen auflösen |
| [10.9-1](Abfrage_10.9-1.kql) | Anmeldedetails mit pack() zu einem JSON-Objekt bündeln |
| [10.9-2](Abfrage_10.9-2.kql) | Alle Spalten einer Zeile mit pack_all() in ein JSON-Objekt schreiben |
| [10.10-1](Abfrage_10.10-1.kql) | Mehrere Arrays mit set_union() zu einer Menge vereinigen |
| [10.10-2](Abfrage_10.10-2.kql) | Gemeinsame Elemente zweier Arrays mit set_intersect() finden |
| [10.10-3](Abfrage_10.10-3.kql) | Benutzer ermitteln, die in beiden Ergebnismengen auftauchen |
| [10.10-4](Abfrage_10.10-4.kql) | Konten ohne Multi-Faktor-Authentifizierung mit set_difference() aufspüren |
| [10.11-1](Abfrage_10.11-1.kql) | Ein JSON-Objekt mit bag_merge() um eine Eigenschaft erweitern |
| [10.11-2](Abfrage_10.11-2.kql) | Audit-Log-Einträge mit bag_pack() und bag_merge() anreichern |
| [10.12-1](Abfrage_10.12-1.kql) | bag_keys() – welche Felder in LocationDetails stecken |
| [10.13-1](Abfrage_10.13-1.kql) | Analyse von Anmeldemustern über verschiedene Standorte |
| [10.13-2](Abfrage_10.13-2.kql) | Benutzerrollen und -berechtigungen analysieren |

Abfragen ohne eigene Nummer: [Weitere_Abfragen.kql](Weitere_Abfragen.kql)

[Zurück zur Übersicht](../README.md)
