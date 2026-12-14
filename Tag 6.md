# Modul 162: Daten analysieren und modellieren

## Lernjournal – Tag 6: Datenbankdesign

- **Autor:** Ylli Uka
- **Datum:** 14.12.2026
- **Modul:** M162

## Datenbankdesign (Theorie)

So plane ich eine Datenbank aus Vorgaben:

1. **Entitäten** suchen. Das werden die Tabellen.
2. **Attribute** und **Domänen** suchen. Das sind die Spalten und ihr Datentyp.
3. **Schlüssel** bestimmen: PK macht jede Zeile eindeutig, FK zeigt auf eine andere Tabelle.
4. **Beziehungen** zeichnen (ERD mit 1, c, m, mc).
5. Bei **viele zu viele** (m:m, m:mc, mc:mc) eine **Zwischentabelle** einfügen.

Infos, die zu beiden Seiten gehören (z. B. Datum oder Menge), kommen in die Zwischentabelle.

## Aufgabe: Landwirtschaft (Seite 1)

Felder und Nutzpflanzen verwalten. Für jeden Anbau sollen Aussaatdatum und Fläche gespeichert werden.

### Lösung

```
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

Feld und Nutzpflanze sind mc:mc, darum gibt es die Zwischentabelle Anbau. Datum und Fläche stehen dort, weil sie zu Feld **und** Pflanze gehören.

## Aufgabe: Musiksammlung (Seite 2 und 29)

Musiktitel mit Gruppe, Genre, Dauer und Favorit verwalten.

### Lösung

```
Musikgruppe  1 ———— mc  Musiktitel  mc ———— 1  Genre
```

| Tabelle | Attribut | Domäne | Schlüssel |
|---|---|---|---|
| **Musiktitel** | ISRC | Varchar | PK |
|  | Name | Varchar |  |
|  | Dauer_Sek | Integer |  |
|  | Favorit | Boolean |  |
|  | GruppenID | Integer | FK |
|  | GenreID | Integer | FK |
| **Musikgruppe** | GruppenID | Integer | PK |
|  | Name | Varchar |  |
| **Genre** | GenreID | Integer | PK |
|  | Name | Varchar |  |

Ein Titel hat genau eine Gruppe und ein Genre. Darum braucht es keine Zwischentabelle, nur zwei FK im Musiktitel.

Diese Aufgabe habe ich auch in Excel gelöst (Datei "Lösung Teil5.xlsx", Tab Musiksammlung).

## Gefahrgut (Theorie)

| Begriff | Bedeutung |
|---|---|
| Gefahrgut | Sachen, die beim Transport für Menschen, Tiere oder Umwelt gefährlich sind |
| UN-Nummer | Nummer mit 4 Stellen, zeigt den Stoff |
| Gefahrgutklasse | Zeigt die Art der Gefahr (Klasse 1 bis 9) |

| UN-Nummer | Stoff | Klasse |
|---|---|---|
| 1203 | Benzin | 3 (brennbare Flüssigkeit) |
| 1830 | Schwefelsäure | 8 (ätzend) |
| 0336 | Feuerwerkskörper | 1 (explosiv) |

## Aufgabe: Gefahrguttransporte (Seite 3)

Lastwagen, Depots und Gefahrgüter verwalten. Zusätzlich soll gespeichert werden, wie viele Kilogramm ein Lastwagen von einem Gefahrgut transportiert.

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
| **Transport** | Kontrollschild | Varchar | PK, FK |
|  | UN_Nummer | Varchar(4) | PK, FK |
|  | Menge_kg | Integer |  |

Lastwagen und Gefahrgut sind mc:mc, darum gibt es die Zwischentabelle Transport. Die Kilogramm stehen dort, weil sie zu Lastwagen **und** Gefahrgut gehören. Kontrollschild und UN_Nummer bilden zusammen den PK.

## Aufgabe: Ticketservice (Seite 4 und 30)

Sitzplätze für ein Fussballstadion im Internet verkaufen.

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

Ein Ticket verbindet Spiel, Sitzplatz und Kunde. Bei der Abendkasse gibt es keinen Kunden, darum steht beim Kunden c.

Diese Aufgabe habe ich auch in Excel gelöst (Datei "Lösung Teil5.xlsx", Tab Ticketservice).

## NOT NULL und UNIQUE (Theorie)

| Regel | Bedeutung |
|---|---|
| NOT NULL | Das Feld darf nicht leer sein |
| UNIQUE | Der Wert darf nur einmal vorkommen |

Ein PK ist immer NOT NULL und UNIQUE.

## Aufgabe: Buch und Autor (Seite 27)

Ergänze die Entitäten mit sinnvollen Attributen.

### Lösung

```
Buch  mc ———— 1  Autor
```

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

Der FK AutorID steht im Buch, weil ein Buch genau einen Autor hat.

## Schlussfolgerung (Theorie)

- ✅ Eine relationale Datenbank ist sauber, konsistent und ohne Redundanz.
- ✅ Netzwerkförmige Beziehungen werden mit einer Zwischentabelle zu hierarchischen oder konditionellen.
- ❌ Für Abfragen muss man die Tabellen wieder zusammenführen (Join). Bei vielen Daten ist das langsam.
- 👉 Darum vorher entscheiden: relationale Datenbank oder noSQL.

## Aufgabe: Welche Personen wohnen im Kanton Zürich? (Seite 28)

### Lösung

1. **Wohnort:** Zürich hat die PLZ 8050, 8704 und 8304.
2. **PersonOrt:** Diese PLZ haben die P-Nr. 1, 3 und 5.
3. **Personen:** Felix Muster, Max Huber und Norbert Notter.

Dafür braucht es alle drei Tabellen. Das ist ein Join.

## Was habe ich heute gelernt?

- Ich kann aus Vorgaben Entitäten, Attribute und Domänen herausfinden.
- Ich weiss, wann es eine Zwischentabelle braucht und was hineingehört.
- Ich kenne NOT NULL und UNIQUE.
- Ich weiss, was ein Join ist und warum er langsam sein kann.
