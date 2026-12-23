# Beispieldateien im DATEV-Format (EXTF, Buchungsstapel)

Herausgeber: [Eichpunkt](https://eichpunkt.de/)

Vier kleine Stapeldateien mit erfundenen Daten. Sie eignen sich, um einen Import in einer Testumgebung auszuprobieren, eine eigene Schnittstelle gegen eine Vorlage zu entwickeln oder Prüfregeln an einer Datei mit bekannten Fehlern zu testen.

Maßgeblich bleiben die Unterlagen der DATEV eG: Im DATEV Developer Portal gibt es eigene [Musterdaten](https://developer.datev.de/de/file-formats/details/datev-format/sample-data) und das [Prüfprogramm DATEV-Format](https://developer.datev.de/de/file-formats/details/datev-format/tools) zum Herunterladen (gelesen am 22.12.2026). Die Dateien hier ergänzen das um drei kleine Fälle rund um Zahlungseingänge und eine Datei mit bekannten Fehlern, die sich ohne Installation im Browser prüfen lassen.

Alle Namen, Nummern und Beträge sind erfunden. Beraternummer 1001, Mandantennummern 1 und 20317, Personenkonten 10452 und 10734. Die Konten 1200 (Bank), 8736 (Gewährte Skonti 19 % USt) und 1792 (Sonstige Verrechnungskonten) stammen aus dem Kontenrahmen SKR03.

## Die Dateien

| Datei | Inhalt | Buchungszeilen | Erwartetes Ergebnis in „Buchungsstapel prüfen“ |
|---|---|---|---|
| [`EXTF_01_kleinster_Stapel.csv`](EXTF_01_kleinster_Stapel.csv) | Eine Rechnung über 595,00 €, eine Zahlung, kein Abzug | 1 | Ohne Fehler |
| [`EXTF_02_Sammelzahlung_Skonto.csv`](EXTF_02_Sammelzahlung_Skonto.csv) | Eine Sammelzahlung über 5.718,79 € für drei Rechnungen, je 2 % Skonto | 6 | Ohne Fehler |
| [`EXTF_03_Zahlungsavis.csv`](EXTF_03_Zahlungsavis.csv) | Zahlungsavis über 12.998,23 €: sechs Rechnungen, vier Skontoabzüge, eine Gutschrift | 11 | Ohne Fehler |
| [`EXTF_04_mit_Fehlern.csv`](EXTF_04_mit_Fehlern.csv) | Datei 03 mit eingebauten Fehlern (Liste unten) | 12 | 5 Fehler · 3 Hinweise |

Datei 02 und 03 gleichen Rechnung für Rechnung aus: Jede Zahlung trägt die Rechnungsnummer in Belegfeld 1, jeder Abzug steht in einer eigenen Zeile auf dem Skontokonto, die Gutschrift im Haben. Die Zeilen auf dem Bankkonto ergeben zusammen den Zahlbetrag.

Das Avis hinter Datei 03 rechnet der Beitrag [Zahlungsavis: Bedeutung, Aufbau und der Weg zum Buchungsstapel](https://eichpunkt.de/beitraege/zahlungsavis/) Zeile für Zeile durch: jede Rechnung, jeder Abzug und die Gutschrift mit der Buchungszeile, die daraus entsteht.

### Eingebaute Fehler in Datei 04

| Stelle | Änderung gegenüber Datei 03 | Folge |
|---|---|---|
| Kopfzeile, Feld 21 | Festschreibung leer statt 0 | Hinweis |
| Zeile 3 | Belegdatum `912` statt `0912`, die führende Null fehlt | Fehler |
| Zeile 5 | Umsatz `2.099,16` mit Tausenderpunkt | Fehler |
| Zeile 7 | Belegfeld 1 `RE 2026-1113` mit Leerzeichen | Fehler |
| Zeile 11 | Konto `120000`, sechs Stellen bei Sachkontenlänge 4 | Fehler |
| Zeile 12 | Buchungstext mit mehr als 60 Zeichen | Fehler |
| Zeile 13 | Soll/Haben-Kennzeichen `S` ohne Anführungszeichen | Hinweis |
| Zeile 14 | Kopie von Zeile 9 | Hinweis (mögliche Doppelung) |

Die Zeilen zählen ab der Kopfzeile (Zeile 1).

## Aufbau einer Datei

Maßgeblich ist die öffentliche Dokumentation im DATEV Developer Portal, „DATEV-Format“: [Einstieg](https://developer.datev.de/de/file-formats/details/datev-format/getting-started), [Zeichensatz](https://developer.datev.de/de/file-formats/details/datev-format/character-set), [Formatbeschreibung](https://developer.datev.de/de/file-formats/details/datev-format/format-description) (gelesen am 21.12.2026). Danach:

| Zeile | Inhalt | In diesen Dateien |
|---|---|---|
| 1 | Kopfzeile mit Metadaten | beginnt mit `"EXTF";700;21;"Buchungsstapel";13`, 31 Felder |
| 2 | Überschriften der Datenfelder | 125 Felder, benannt sind 1 bis 14 und 114 (Festschreibung) |
| 3 bis n | Buchungen, je Zeile eine | 125 Felder |

Technische Regeln laut DATEV: Felder durch Semikolon getrennt, jede Zeile endet mit CR/LF, Textfelder in Anführungszeichen (innere Anführungszeichen verdoppelt), Dezimalkomma, Tausenderstellen in der Regel ohne Trennzeichen. Standardzeichensatz für den Import ist ISO-8859-1 bzw. Codepage 1252; Unicode nur mit Byte Order Mark und nicht auf jedem Importweg. Ein Buchungsstapel fasst höchstens 99.999 Buchungen.

Die Dateien hier sind in Windows-1252 gespeichert („ü“ in der Überschrift „BU-Schlüssel“ und im Kundennamen der Dateien 01 und 02 ist je ein Byte) und jede Zeile endet mit CR/LF. Die Datei `.gitattributes` sorgt dafür, dass Git daran nichts ändert.

Die wichtigsten Felder einer Buchungszeile in diesen Dateien:

| Spalte | Überschrift | Beispiel aus Datei 03 |
|---|---|---|
| 1 | Umsatz (ohne Soll/Haben-Kz) | `3498,60` |
| 2 | Soll/Haben-Kennzeichen | `"S"` |
| 7 | Konto | `1200` |
| 8 | Gegenkonto (ohne BU-Schlüssel) | `10734` |
| 10 | Belegdatum (Tag und Monat) | `0912` |
| 11 | Belegfeld 1 | `"RE-2026-1104"` |
| 14 | Buchungstext | `"Avis Zahlung RE-2026-1104 …"` |
| 114 | Festschreibung | `0` |

Feldbedeutungen, Pflichtfelder und Wertebereiche stehen in der DATEV-Dokumentation; dieses Repository ersetzt sie nicht.

## Im Browser prüfen

- [Buchungsstapel prüfen](https://eichpunkt.de/werkzeuge/buchungsstapel-pruefen/): Datei auswählen; die Seite meldet Fehler und Hinweise zu Kopfzeile und Buchungszeilen. Der Browser liest die Datei selbst, hochgeladen wird nichts. Die Ergebnisse in der Tabelle oben stammen von dort.
- [Avis-Assistent](https://eichpunkt.de/werkzeuge/avis-assistent/): „Beispiel-Avis laden“ und „Stapeldatei herunterladen“ ergeben Datei 03; nur der Erzeugungszeitpunkt in Feld 6 der Kopfzeile weicht ab. Avis und Stapel bleiben auf dem eigenen Gerät.
- [Sammelzahlung zuordnen](https://eichpunkt.de/werkzeuge/sammelzahlung/): Mit der vorbelegten Liste, Zahlbetrag 5.718,79 und 2 % Skonto findet das Werkzeug eindeutig AR-2317, AR-2326 und AR-2338; daraus ist Datei 02 entstanden. Die Liste verlässt das Gerät nicht.

Avis-Zeilen für Datei 02 (Kunde „Testkunde Mühle GmbH“, Personenkonto 10452, Zahlung am 01.12.2026, Beraternummer 1001, Mandantennummer 1):

```
Rechnungsnummer;Betrag;Abzug
AR-2317;1.960,00;39,20
AR-2326;2.880,00;57,60
AR-2338;995,50;19,91
```

## Vor dem Import

Die Dateien 01 bis 03 folgen der öffentlichen Formatbeschreibung und laufen ohne Fehler durch die Prüfung oben. Am besten zuerst in einen Testbestand einlesen; das Importprotokoll von DATEV zeigt, was ankommt. Konten, Steuerschlüssel und Kontierung sind Beispiele; was in einem echten Bestand gilt, legt die zuständige Kanzlei fest.

## Marke und Lizenz

DATEV ist eine eingetragene Marke der DATEV eG; dieses Repository steht in keiner Verbindung zur DATEV eG.

Die Beispieldateien und dieser Text stehen unter CC0 1.0 (siehe `LICENSE`).
