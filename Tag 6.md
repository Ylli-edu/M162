# Modul 162: Daten analysieren und modellieren

## Lernjournal – Tag 6: Datenbankdesign

- **Autor:** Ylli Uka
- **Datum:** 14.12.2026
- **Modul:** M162

## Datenbankdesign (Theorie)

Heute habe ich aus Vorgaben eine Datenbank geplant. Ich gehe so vor:

1. Die Vorgaben lesen.
2. Die Entitäten suchen. Das werden die Tabellen.
3. Die Attribute und Domänen suchen. Das sind die Spalten und ihr Datentyp.
4. Die Schlüssel bestimmen (PK und FK).
5. Die Beziehungen einzeichnen (ERD). Bei mc:mc braucht es eine Zwischentabelle.

## Aufgabe: Landwirtschaft (Seite 1)

Ein Betrieb möchte seine Felder und Pflanzen verwalten. Auf einem Feld können mehrere Pflanzen wachsen, und eine Pflanze kann auf mehreren Feldern wachsen.

### Lösung

Die Beziehung ist mc:mc. Darum braucht es die Zwischentabelle Anbau.

```
Feld  mc ———— mc  Nutzpflanze

Feld  1 ———— mc  Anbau  mc ———— 1  Nutzpflanze
```

| Tabelle | Attribut | Domäne | Schlüssel |
|---|---|---|---|
| **Feld** | FeldNr | Integer | PK |
|  | Bezeichnung | Varchar |  |
|  | Flaeche_m2 | Integer |  |
| **Nutzpflanze** | PflanzenNr | Integer | PK |
|  | Name | Varchar |  |
|  | Erntezeit | Varchar |  |
| **Anbau** | AnbauID | Integer | PK |
|  | FeldNr | Integer | FK |
|  | PflanzenNr | Integer | FK |
|  | Aussaatdatum | Date |  |
|  | AngebauteFlaeche_m2 | Integer |  |

Das Aussaatdatum und die angebaute Fläche kommen in die Tabelle Anbau, weil sie zu einem bestimmten Feld und einer bestimmten Pflanze gehören.

## Aufgabe: Musiksammlung (Seite 2)

Ich möchte meine Musik in einer Datenbank speichern. Jeder Titel hat eine Musikgruppe und genau ein Genre.

Diese Aufgabe habe ich auch in Excel gelöst (Datei "Lösung Teil5.xlsx", Tab Musiksammlung).

### Lösung

```
Musikgruppe  1 ———— mc  Musiktitel  mc ———— 1  Genre
```

| Tabelle | Attribut | Domäne | Schlüssel |
|---|---|---|---|
| **Musiktitel** | ISRC | Varchar(12) | PK |
|  | Name | Varchar |  |
|  | Dauer_Sek | Integer |  |
|  | Favorit | Boolean |  |
|  | GruppenID | Integer | FK |
|  | GenreID | Integer | FK |
| **Musikgruppe** | GruppenID | Integer | PK |
|  | Name | Varchar |  |
| **Genre** | GenreID | Integer | PK |
|  | Name | Varchar |  |

### Zusatz für Lernturbos

Statt einer Gruppe spielen einzelne Musiker. Ein Titel hat einen oder mehrere Musiker, und ein Musiker kann bei mehreren Titeln spielen.

```
Musiktitel  1 ———— m  Titel_Musiker  mc ———— 1  Musiker
```

| Tabelle | Attribut | Domäne | Schlüssel |
|---|---|---|---|
| **Musiker** | MusikerID | Integer | PK |
|  | Name | Varchar |  |
| **Titel_Musiker** | ISRC | Varchar(12) | PK, FK |
|  | MusikerID | Integer | PK, FK |

Die Tabelle Musikgruppe und die GruppenID braucht es dann nicht mehr.

## Aufgabe: Gefahrguttransporte (Seite 3)

Eine Firma transportiert gefährliche Güter mit Lastwagen. Jeder Lastwagen steht in einem Depot.

### Begriffe (Theorie)

| Begriff | Bedeutung |
|---|---|
| Gefahrgut | Sachen, die beim Transport für Menschen, Tiere oder Umwelt gefährlich sein können |
| UN-Nummer | Nummer mit 4 Stellen. Sie zeigt, um welchen Stoff es geht |
| Gefahrgutklasse | Zeigt die Art der Gefahr. Es gibt die Klassen 1 bis 9 |

| UN-Nummer | Stoff | Klasse |
|---|---|---|
| 1203 | Benzin | 3 (brennbare Flüssigkeit) |
| 1830 | Schwefelsäure | 8 (ätzend) |
| 0336 | Feuerwerkskörper | 1 (explosiv) |

### Lösung

```
Depot  1 ———— mc  Lastwagen  1 ———— mc  Transport  mc ———— 1  Gefahrgut
```

| Tabelle | Attribut | Domäne | Schlüssel |
|---|---|---|---|
| **Depot** | DepotNr | Integer | PK |
|  | Standort | Varchar |  |
|  | MaxAnzahlLastwagen | Integer |  |
| **Lastwagen** | Kontrollschild | Varchar | PK |
|  | Marke | Varchar |  |
|  | MaxNutzlast_kg | Integer |  |
|  | DepotNr | Integer | FK |
| **Gefahrgut** | UN_Nummer | Varchar(4) | PK |
|  | Bezeichnung | Varchar |  |
|  | Gefahrgutklasse | Varchar |  |
| **Transport** | TransportID | Integer | PK |
|  | Kontrollschild | Varchar | FK |
|  | UN_Nummer | Varchar(4) | FK |
|  | Menge_kg | Integer |  |

Die Menge in Kilogramm kommt in die Tabelle Transport, weil sie vom Lastwagen und vom Gefahrgut abhängt.

## Aufgabe: Ticketservice (Seite 4)

Ein Fussballstadion möchte seine Sitzplätze im Internet verkaufen.

Diese Aufgabe habe ich auch in Excel gelöst (Datei "Lösung Teil5.xlsx", Tab Ticketservice).

### Offene Fragen

| Frage an Herrn Muster | Meine Annahme |
|---|---|
| Wie viele Reihen hat ein Sektor? | Die Reihe wird pro Sitz gespeichert |
| Zählen die Rollstuhlplätze zu den 500? | Ja |
| Wer gilt als städtischer Besucher? | Wer in der Stadt wohnt |
| Hat man mit Saisonkarte einen festen Platz? | Ja |
| Braucht es an der Abendkasse ein Konto? | Nein |

### Lösung

```
Mannschaft      1 ———— mc  Spiel  (Heim)
Mannschaft      1 ———— mc  Spiel  (Gast)
Schiedsrichter  1 ———— mc  Spiel

Spiel  1 ———— mc  Ticket       mc ———— 1  Sitzplatz
Kunde  c ———— mc  Ticket
Kunde  1 ———— mc  Saisonkarte  mc ———— 1  Sitzplatz
```

| Tabelle | Attribut | Domäne | Schlüssel |
|---|---|---|---|
| **Kunde** | KundeID | Integer | PK |
|  | Vorname, Name | Varchar |  |
|  | Geburtsdatum | Date |  |
|  | Email | Varchar |  |
|  | PLZ, Ort | Varchar |  |
|  | Gesperrt | Boolean |  |
| **Sitzplatz** | SitzID | Integer | PK |
|  | Sektor (A bis D) | Char |  |
|  | Reihe | Integer |  |
|  | Nummer (1 bis 500) | Integer |  |
|  | Rollstuhl | Boolean |  |
| **Mannschaft** | MannschaftID | Integer | PK |
|  | Name | Varchar |  |
| **Schiedsrichter** | SchiriID | Integer | PK |
|  | Vorname, Name | Varchar |  |
| **Spiel** | SpielID | Integer | PK |
|  | Datum, Zeit | Datetime |  |
|  | Attraktivitaet (1 bis 3) | Integer |  |
|  | HeimID, GastID | Integer | FK |
|  | SchiriID | Integer | FK |
| **Ticket** | TicketID | Integer | PK |
|  | SpielID, SitzID | Integer | FK |
|  | KundeID (leer bei Abendkasse) | Integer | FK |
|  | Preis | Decimal |  |
|  | Verkaufsort | Varchar |  |
| **Saisonkarte** | KarteID | Integer | PK |
|  | KundeID, SitzID | Integer | FK |
|  | Saison | Varchar |  |
|  | Preis | Decimal |  |

## Aufgabe: Buch und Autor (Seite 27)

Ergänze die Entitäten mit sinnvollen Attributen.

```
Buch  mc ———— 1  Autor
```

### Lösung

**Buch**

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| BuchID | Integer | ✔ | | ✔ | ✔ |
| Titel | Varchar | | | ✔ | |
| ISBN | Varchar(13) | | | ✔ | ✔ |
| Erscheinungsjahr | Integer | | | | |
| AutorID | Integer | | ✔ | ✔ | |

**Autor**

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| AutorID | Integer | ✔ | | ✔ | ✔ |
| Vorname | Varchar | | | ✔ | |
| Name | Varchar | | | ✔ | |
| Geburtsdatum | Date | | | | |

- **NOT NULL:** Das Feld darf nicht leer sein.
- **UNIQUE:** Der Wert darf nur einmal vorkommen.
- Der FK AutorID ist im Buch, weil ein Buch genau einen Autor hat.

## Schlussfolgerung (Seite 28)

- Eine relationale Datenbank ist sauber, konsistent und ohne Redundanz.
- Netzwerkförmige Beziehungen gehen nicht direkt. Man macht sie mit einer Zwischentabelle zu hierarchischen oder konditionellen Beziehungen.
- Nachteil: Für eine Abfrage wie "Welche Personen wohnen im Kanton Zürich?" muss man die Tabellen wieder zusammenführen (Join). Bei vielen Daten ist das langsam.
- Darum muss man vorher entscheiden: relationale Datenbank oder noSQL.

**Lösung der Beispielfrage:** "Welche Personen wohnen im Kanton Zürich?"

1. Wohnort: Zürich hat die PLZ 8050, 8704 und 8304.
2. PersonOrt: Diese PLZ haben die P-Nr. 1, 3 und 5.
3. Personen: Felix Muster, Max Huber und Norbert Notter.

Seite 29 und 30 sind die Musiksammlung und der Ticketservice. Die Lösungen stehen weiter oben.

## Was habe ich heute gelernt?

- Ich kann aus Vorgaben die Entitäten, Attribute und Domänen herausfinden.
- Ich weiss, wann es eine Zwischentabelle braucht.
- Ich weiss, dass Infos wie Datum oder Menge in die Zwischentabelle gehören.

