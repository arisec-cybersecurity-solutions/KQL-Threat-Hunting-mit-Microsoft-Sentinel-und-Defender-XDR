# Kapitel 7: Daten zusammenfassen und aggregieren

| Abfrage | Titel |
|---|---|
| [7.1-1](Abfrage_7.1-1.kql) | Gesamtzahl der Ereignisse eines Tages (Tabelle SecurityEvent) |
| [7.1-2](Abfrage_7.1-2.kql) | Ereignisse pro EventID (Tabelle SecurityEvent) |
| [7.1-3](Abfrage_7.1-3.kql) | Ereignisse pro EventID und Computer (Tabelle SecurityEvent) |
| [7.1-4](Abfrage_7.1-4.kql) | Mehrere benannte Aggregationen pro Benutzer (Tabelle SigninLogs) |
| [7.2-1](Abfrage_7.2-1.kql) | Anmeldungen je Benutzer mit summarize und count() zählen |
| [7.2-2](Abfrage_7.2-2.kql) | Konten mit Fehlanmeldungen mit countif() ermitteln |
| [7.2-3](Abfrage_7.2-3.kql) | Datenvolumen der letzten 30 Tage je Datentyp mit sum() ermitteln |
| [7.2-4](Abfrage_7.2-4.kql) | Gesamtdauer der Anmeldevorgänge je Benutzer mit sum() berechnen |
| [7.2-5](Abfrage_7.2-5.kql) | Durchschnittliche Fehlanmeldungen pro Tag mit zweistufigem summarize und avg() |
| [7.2-6](Abfrage_7.2-6.kql) | Erste und letzte Anmeldung je Benutzer mit min() und max() |
| [7.2-7](Abfrage_7.2-7.kql) | Anzahl eindeutiger Benutzer mit dcount() ermitteln |
| [7.2-8](Abfrage_7.2-8.kql) | Eine beliebige Anwendung je Benutzer mit take_any() anzeigen |
| [7.2-9](Abfrage_7.2-9.kql) | Letzte Anmeldung je Benutzer mit arg_max() ermitteln |
| [7.2-10](Abfrage_7.2-10.kql) | Erste Anmeldung je Benutzer mit arg_min() ermitteln |
| [7.2-11](Abfrage_7.2-11.kql) | Anwendungen je Benutzer mit make_list() sammeln |
| [7.2-12](Abfrage_7.2-12.kql) | make_set() – App-Liste ohne Duplikate pro User |
| [7.2-13](Abfrage_7.2-13.kql) | Mehrere Aggregationen kombiniert – Password Spraying aufspüren (Tabelle SigninLogs) |
| [7.3-1](Abfrage_7.3-1.kql) | Perzentil der aktiven Zeitspanne pro Benutzer (Tabelle SigninLogs) |
| [7.3-2](Abfrage_7.3-2.kql) | Standardabweichung der täglichen Anmeldungen (Tabelle SigninLogs) |
| [7.3-3](Abfrage_7.3-3.kql) | Varianz der täglichen Anmeldungen (Tabelle SigninLogs) |
| [7.4-1](Abfrage_7.4-1.kql) | Erkennung von Brute-Force-Angriffen (Tabelle SigninLogs) |
| [7.4-2](Abfrage_7.4-2.kql) | Erkennung von Brute-Force-Angriffen (Tabelle SecurityEvent) |
| [7.4-3](Abfrage_7.4-3.kql) | Konten mit auffällig vielen IP-Adressen |
| [7.4-4](Abfrage_7.4-4.kql) | Erkennung von Lateral Movement (Hosts) |
| [7.4-5](Abfrage_7.4-5.kql) | Erkennung ungewöhnlicher Anmeldeorte |

[Zurück zur Übersicht](../README.md)
