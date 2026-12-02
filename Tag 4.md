# Modul 162: Daten analysieren und modellieren

## Lernjournal – Tag 4: Tabellenkalkulation mit Excel

- **Autor:** Ylli Uka
- **Datum:** 30.11.2026
- **Modul:** M162

## Lernziele

Excel kennenlernen und anwenden, einfache Funktionen nutzen und Diagramme erstellen.

## 1. Erste Schritte in Excel

Ich habe eine leere Arbeitsmappe erstellt. In A1 steht "Namen", in B1 "Note". In A2 bis A11 stehen zehn Namen, in B2 bis B11 zehn Fantasienoten zwischen 1 und 6.

Den Schnitt habe ich in B12 mit dieser Formel berechnet:

`=MITTELWERT(B2:B11)`

Das Ergebnis ist 4.6. Die Summe der Noten ist 46, geteilt durch 10 ergibt 4.6.

<img width="249" height="355" alt="Screenshot 2026-11-30 132535" src="https://github.com/user-attachments/assets/2f39606d-5681-4614-81ef-ce0d19e7190c" />



## 2. Diagrammtypen(Theorie)

Excel bietet viele Diagrammtypen an. Ich habe mir die Beispiele aus den Slides angeschaut.

| Typ | Wofür er sich eignet |
|---|---|
| Flächen | Entwicklung über die Zeit, mit gefüllter Fläche |
| Balken | Vergleich von Kategorien, horizontal |
| Säulen | Vergleich von Kategorien, vertikal |
| Linien | Verlauf über die Zeit, zum Beispiel Preisentwicklung |
| Kreis | Anteile an einem Ganzen |
| Ring | Wie Kreis, aber mit Loch in der Mitte |
| Netz | Vergleich mehrerer Merkmale |
| Punkt (XY) | Zusammenhang zweier Zahlenreihen |
| Verbund | Kombination aus Säulen und Linien |
| 3D-Varianten | Sehen gut aus, sind aber schwerer zu lesen |

Gestapelte Säulen zeigen Teilmengen innerhalb einer Gesamtmenge, zum Beispiel Geburten nach Geschlecht pro Monat.

## 3. Diagramme richtig beschriften(Theorie)

| Element | Was rein gehört |
|---|---|
| Diagrammtitel | Kurz, sagt, was man sieht |
| Grössenachse | Name mit Einheit, zum Beispiel "Preis in CHF" |
| Rubrikenachse | Name mit Einheit, zum Beispiel "Jahr 2021" |
| Legende | Nur wenn mehrere Datenreihen vorhanden sind |
| Gitternetz | Dezent, damit man die Werte ablesen kann |

## 4. Excel-Funktionen(Theorie)

| Funktion | Bedeutung | Beispiel |
|---|---|---|
| ANZAHL | Zählt Zahlen in einem Bereich | `=ANZAHL(A2:A11)` |
| ANZAHL2 | Zählt nicht leere Zellen | `=ANZAHL2(A2:A11)` |
| MAX / MIN | Grösster bzw. kleinster Wert | `=MAX(B2:B11)` |
| KGRÖSSTE | k-grösster Wert, hier der drittgrösste | `=KGRÖSSTE(B2:B11;3)` |
| MITTELWERT | Arithmetisches Mittel | `=MITTELWERT(B2:B11)` |
| ZÄHLENWENN | Zählt Werte, die eine Bedingung erfüllen | `=ZÄHLENWENN(A2:A20;"<0")` |
| WENN / UND | Prüft eine Bedingung | `=WENN(UND(B2>8;C2>1);"Ja";"NEIN")` |

Für Häufigkeiten gibt es zwei Wege. Entweder manuell mit ZÄHLENWENN, oder automatisch über Daten, Datenanalyse, Histogramm. Dafür muss das Add-In "Analyse-Funktionen" aktiviert sein.

## 5. Aufgaben

| Nr. | Aufgabe | Status |
|---|---|---|
| 1 | Theorie Diagrammtypen | erledigt |
| 2 | Theorie Diagramme erstellen | erledigt |
| 3 | Parteizugehörigkeit | in Arbeit |
| 4 | Corona Situation | offen |
| 5 | Hans Rosling, The Joy of Stats | offen |
| 6 | Konsumentenpreise (Lernturbo) | offen |


## Aufgabe 3: Parteizugehörigkeit

<img width="949" height="446" alt="Screenshot 2026-11-30 143049" src="https://github.com/user-attachments/assets/21a9bd0f-a865-431b-8149-061ef362fcef" />


### Daten

| Partei | 1919 (%) | 2019 (%) |
|---|---|---|
| SP | 23.5 | 16.8 |
| SVP | 15.3 | 25.6 |

| Partei | Wähleranteil 2019 (%) |
|---|---|
| SVP | 25.6 |
| SP | 16.8 |
| FDP | 15.1 |
| GPS | 13.2 |
| CVP | 11.4 |
| GLP | 7.8 |
| BDP | 2.4 |
| EVP | 2.1 |
| EDU | 1.0 |
| Lega | 0.8 |
| PdA | 0.6 |
| Sol. | 0.5 |
| CSP | 0.3 |
| FGA | 0.3 |
| MCR | 0.2 |
| SD | 0.1 |
| Übrige | 1.8 |

### Auswertung

[Meine Auswertung folgt]
## Aufgabe 4: Corona Situation

### Tägliche Fallzahlen (Feb 2020 bis Aug 2021)

<img width="891" height="437" alt="corona-faelle" src="https://github.com/user-attachments/assets/be274cc7-2aa7-447e-b633-cddd6adca40c" />

### Bestätigte Fälle nach Altersklasse und Geschlecht

<img width="895" height="441" alt="corona-alter" src="https://github.com/user-attachments/assets/836d387d-005e-432c-8621-e6a08bbb3a4d" />


### Bestätigte Fälle nach Kanton

<img width="893" height="439" alt="corona-kanton" src="https://github.com/user-attachments/assets/8b80ede9-8a56-4257-b407-214b781c2acb" />


### Auswertung

[Meine Auswertung folgt]
## Aufgabe: Notenliste

Aufgabe aus dem Slide: Die Datei Notenliste.xlsx bearbeiten und ergänzen.

| Was berechnen | Hinweis |
|---|---|
| Notendurchschnitt | pro Lernende/r |
| Zeugnisnote | pro Lernende/r, auf 0.5 gerundet (4.0, 4.5, 5.0 usw.) |
| Höchste Zeugnisnote | |
| Tiefste Zeugnisnote | |
| Durchschnittliche Zeugnisnote | auf 1/10 gerundet |
| Bestanden / Nicht bestanden | pro Lernende/r als Boolean, bestanden ab Zeugnisnote 4.0 |
| Zeugnisnotendiagramm | X-Achse: Zeugnisnoten 1.0 bis 6.0, Y-Achse: Anzahl pro Note |

### Notenliste mit Notendurchschnitt, Zeugnisnote und Bestanden

<img width="810" height="421" alt="notenliste-tabelle" src="https://github.com/user-attachments/assets/c250226e-b51b-455e-bf0e-a0d533397e39" />

### Auswertung und Diagramm

<img width="1209" height="497" alt="notenliste-auswertung" src="https://github.com/user-attachments/assets/c1a9323a-f598-4526-9980-b0e0d42b6191" />

| Kennzahl | Wert |
|---|---|
| Höchste Zeugnisnote | 6.0 |
| Tiefste Zeugnisnote | 4.0 |
| Durchschnittliche Zeugnisnote (auf 1/10 gerundet) | 4.7 |
| Bestanden ab Zeugnisnote | 4.0 |

| Zeugnisnote | Anzahl |
|---|---|
| 1.0 bis 3.5 | 0 |
| 4.0 | 2 |
| 4.5 | 10 |
| 5.0 | 4 |
| 5.5 | 1 |
| 6.0 | 1 |

