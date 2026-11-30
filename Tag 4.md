# Tag 4: Tabellenkalkulation mit Excel

| | |
|---|---|
| **Modul** | 162, Teil 4 |
| **Name** | Ylli Uka |
| **Datum** | 30.11.2026 |

## Lernziele

Excel kennenlernen und anwenden, einfache Funktionen nutzen und Diagramme erstellen.

## 1. Erste Schritte in Excel

Ich habe eine leere Arbeitsmappe erstellt. In A1 steht "Namen", in B1 "Note". In A2 bis A11 stehen zehn Namen, in B2 bis B11 zehn Fantasienoten zwischen 1 und 6.

Den Schnitt habe ich in B12 mit dieser Formel berechnet:

`=MITTELWERT(B2:B11)`

Das Ergebnis ist 4.6. Die Summe der Noten ist 46, geteilt durch 10 ergibt 4.6.

<img width="249" height="355" alt="Screenshot 2026-11-30 132535" src="https://github.com/user-attachments/assets/2f39606d-5681-4614-81ef-ce0d19e7190c" />



## 2. Diagrammtypen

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

## 3. Diagramme richtig beschriften

| Element | Was rein gehört |
|---|---|
| Diagrammtitel | Kurz, sagt, was man sieht |
| Grössenachse | Name mit Einheit, zum Beispiel "Preis in CHF" |
| Rubrikenachse | Name mit Einheit, zum Beispiel "Jahr 2021" |
| Legende | Nur wenn mehrere Datenreihen vorhanden sind |
| Gitternetz | Dezent, damit man die Werte ablesen kann |

## 4. Excel-Funktionen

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
