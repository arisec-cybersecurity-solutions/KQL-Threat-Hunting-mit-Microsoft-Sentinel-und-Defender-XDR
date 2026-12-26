# KQL Threat Hunting mit Microsoft Sentinel und Defender XDR

Alle Abfragen zum Buch von **Maximilian Olo**, sortiert nach ihren Nummern.

ISBN 978-3-9829802-0-1

## So findest du eine Abfrage

Unter jeder Abfrage im Buch steht eine Nummer, zum Beispiel „Abfrage 8.3-2“. Die erste Zahl ist das Kapitel. Öffne unten das Kapitel und klick auf die Nummer. Mit der Taste `t` kannst du auf GitHub auch direkt nach dem Dateinamen suchen, zum Beispiel `Abfrage_8.3-2`.

## Kapitel

| Kapitel | Thema | Abfragen |
|---|---|---|
| 2 | [Erste Schritte mit Microsoft Sentinel](Kapitel_02_Erste_Schritte_mit_Microsoft_Sentinel/README.md) | nur ohne Nummer |
| 3 | [Einführung in die Kusto Query Language (KQL)](Kapitel_03_Einfuehrung_in_die_Kusto_Query_Language_KQL/README.md) | 1 |
| 4 | [KQL-Grundlagen – Syntax und Struktur](Kapitel_04_KQL_Grundlagen_Syntax_und_Struktur/README.md) | 14 |
| 5 | [Grundlegende KQL-Operatoren](Kapitel_05_Grundlegende_KQL_Operatoren/README.md) | 20 |
| 6 | [Zeitbasierte Abfragen](Kapitel_06_Zeitbasierte_Abfragen/README.md) | 23 |
| 7 | [Daten zusammenfassen und aggregieren](Kapitel_07_Daten_zusammenfassen_und_aggregieren/README.md) | 25 |
| 8 | [Daten verbinden und anreichern](Kapitel_08_Daten_verbinden_und_anreichern/README.md) | 21 |
| 9 | [Zeichenkettenoperationen und Textanalyse](Kapitel_09_Zeichenkettenoperationen_und_Textanalyse/README.md) | 21 |
| 10 | [Arbeiten mit JSON und verschachtelten Strukturen](Kapitel_10_Arbeiten_mit_JSON_und_verschachtelten_Strukturen/README.md) | 25 |
| 11 | [Datenvisualisierung mit KQL](Kapitel_11_Datenvisualisierung_mit_KQL/README.md) | 16 |
| 12 | [Fortgeschrittene KQL-Techniken](Kapitel_12_Fortgeschrittene_KQL_Techniken/README.md) | 17 |
| 13 | [Benutzerdefinierte Funktionen](Kapitel_13_Benutzerdefinierte_Funktionen/README.md) | 3 |
| 14 | [KQL in analytischen Regeln](Kapitel_14_KQL_in_analytischen_Regeln/README.md) | 2 |
| 15 | [KQL für ASIM](Kapitel_15_KQL_fuer_ASIM/README.md) | 14 |
| 16 | [KQL in Automatisierung und Playbooks](Kapitel_16_KQL_in_Automatisierung_und_Playbooks/README.md) | 1 |
| 17 | [Performance als Rätsel](Kapitel_17_Performance_als_Raetsel/README.md) | 4 |
| 18 | [Threat Hunting in der Praxis](Kapitel_18_Threat_Hunting_in_der_Praxis/README.md) | 6 |
| 19 | [Incidents und Alerts](Kapitel_19_Incidents_und_Alerts/README.md) | 2 |
| 21 | [Phishing-Fälle in der Praxis](Kapitel_21_Phishing_Faelle_in_der_Praxis/README.md) | 27 |
| 22 | [Malware, Ransomware und Exploits untersuchen](Kapitel_22_Malware_Ransomware_und_Exploits_untersuchen/README.md) | 10 |
| 23 | [Incident-Dokumentation](Kapitel_23_Incident_Dokumentation/README.md) | 1 |
| 24 | [Unbekannte Skripte und Remote-Angriffe untersuchen](Kapitel_24_Unbekannte_Skripte_und_Remote_Angriffe_untersuchen/README.md) | 18 |
| 25 | [Bonus: All-in-One-KQL-Abfrage (universelle KQL-Abfragen)](Kapitel_25_Bonus_All_in_One_KQL_Abfrage_universelle_KQL_Abfragen/README.md) | 1 |

Insgesamt 272 nummerierte Abfragen. In den Kapiteln 1, 2 und 20 gibt es keine.

## Außerdem

- [KQL-Spickzettel als PDF](KQL-Spickzettel.pdf): Operatoren, Funktionen und Tabellen zum Ausdrucken
- [Lösungen der Übungsaufgaben](Uebungen/README.md)

## So führst du eine Abfrage aus

1. Öffne das XDR-Portal unter <https://security.microsoft.com>.
2. Geh zu **Investigation & response → Advanced hunting**.
3. Kopiere die Abfrage hinein, passe die Werte an und klick auf **Run query**.

Manche Dateien enthalten mehrere Abfragen, zum Beispiel die Rätsel aus Kapitel 17. Markiere dann nur den Teil, den du ausführen willst.

Eine Abfrage läuft nur, wenn die passende Datenquelle angebunden ist. Fehlt eine Tabelle, bricht sie mit einer Fehlermeldung ab.

## Diese Werte musst du anpassen

Viele Abfragen stammen aus der Testumgebung des Buches. Ersetze die Werte durch deine eigenen:

| Wert im Buch | Ersetze ihn durch |
|---|---|
| `win11.ari-lab01.de` | den Namen deines Geräts |
| `AffectedDeviceId` | die Geräte-ID aus dem XDR-Portal |
| E-Mail-Adressen und Benutzernamen | deine Testkonten |
| IP-Adressen und Hashwerte | die Werte aus deinem Fall |
| feste Zeitpunkte wie `datetime(2026-07-12 09:54:43)` | den Zeitraum deines Falls (in UTC) |

## Hinweise

- Teste jede Abfrage zuerst in einer Testumgebung. Für Schäden aus ihrer Anwendung übernimmt der Autor keine Haftung.
- Die Testskripte aus den Simulationen sind bewusst nicht enthalten, weil sie missbraucht werden könnten.
- Microsoft ändert Portale und Tabellen laufend. Stand der Abfragen: Dezember 2026.

## Fehler gefunden?

Schreib mir über **Issues** in diesem Repository oder per E-Mail an Maximilian.Olo@ari-sec.de. Nenne bitte die Nummer der Abfrage.
