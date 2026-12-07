# Modul 162: Daten analysieren und modellieren

## Lernjournal – Tag 5: Entity-Relationship

- **Autor:** Ylli Uka
- **Datum:** 07.12.2026
- **Modul:** M162

## Relationale Datenbank (Theorie)

Eine relationale Datenbank speichert Daten in Tabellen. Die Tabellen sind über Beziehungen miteinander verbunden. Man arbeitet mit SQL, zum Beispiel in MySQL, MariaDB oder Oracle. Das Gegenstück sind noSQL-Datenbanken wie MongoDB (Modul 165).

### Erwartungen an eine relationale Datenbank

| Erwartung | Bedeutung |
|-----------|-----------|
| Einfacher Datenzugriff | Man muss den inneren Aufbau nicht kennen |
| Flexibilität | Mit wenig Aufwand änder- und erweiterbar |
| Datenschutz | Verschiedene Rechte für Lesen, Schreiben und Löschen |
| Datensicherheit | Schutz vor Datenverlust und Fehlern |
| Datenkonsistenz | Keine widersprüchlichen Informationen |
| Redundanzfrei | Jede Information steht nur einmal da, sonst können sich die Kopien widersprechen |
| Datenunabhängige Apps | Bei Datenänderungen funktionieren Eingabemasken und Programme weiter |

### Begriffe einer Tabelle

| Begriff | Bedeutung | Beispiel |
|---------|-----------|----------|
| Entität | Das, was die Tabelle beschreibt (Tabellenname) | Personen |
| Attribut | Eine Spalte | Kanton |
| Attributwert | Ein einzelner Wert in einem Feld | Jona |
| Tupel (Datensatz) | Eine ganze Zeile | 4 Egger Anna 2003 8645 Jona St. Gallen |
| Primärschlüssel | Attribut, das jede Zeile eindeutig macht | P-Nr. |
| Domäne | Datentyp der Werte einer Spalte | Integer (ganze Zahl), Varchar (Text) |

## Aufgabe: Fragen zur Tabelle Personen (Seite 4)

Die Tabelle aus dem Slide:

| P-Nr. | Name | Vorname | Jahrgang | PLZ | Ort | Kanton |
|-------|------|---------|----------|-----|-----|--------|
| 1 | Muster | Felix | 2001 | 8050 | Oerlikon | Zürich |
| 2 | Meier | Susi | 2004 | 5430 | Wettingen | Aargau |
| 3 | Huber | Max | 2005 | 8050 | Oerlikon | Zürich |
| 4 | Egger | Anna | 2003 | 8645 | Jona | St. Gallen |

### Lösung

| Nr. | Frage | Antwort |
|-----|-------|---------|
| 1 | Was ist "Personen"? | Entität |
| 2 | Was ist "Kanton"? | Attribut |
| 3 | Was ist "Jona"? | Attributwert |
| 4 | Was ist die Zeile "4 Egger Anna 2003 8645 Jona St. Gallen"? | Tupel |
| 5 | Primärschlüssel dieser Zeile? | 4 (P-Nr.) |
| 6 | Domäne von "Susi" (Vorname)? | Varchar (Text) |
| 7 | Domäne von "2004" (Jahrgang)? | Integer (ganze Zahl) |
| 8 | Domäne von "4" (P-Nr.)? | Integer (ganze Zahl) |

## Redundanz und Inkonsistenz (Theorie)

| Begriff | Bedeutung |
|---------|-----------|
| Redundanz | Dieselbe Information steht mehrfach in der Datenbank |
| Inkonsistenz | Die Daten widersprechen sich (z.B. eine Person hat zwei verschiedene Wohnorte) |

Redundanz ist gefährlich, weil sich die doppelten Einträge später widersprechen können.

## Aufgabe: Probleme in der Tabelle finden (Seite 6)

Wo können bei dieser Tabelle Probleme auftreten (Inkonsistenz oder Redundanz) und wie kann man das verbessern?

| P-Nr. | Name | Vorname | Jahrgang | PLZ | Ort | Kanton |
|-------|------|---------|----------|-----|-----|--------|
| 1 | Muster | Felix | 2001 | 8050 | Oerlikon | Zürich |
| 2 | Meier | Susi | 2004 | 5430 | Wettingen | Aargau |
| 3 | Huber | Max | 2005 | 8050 | Oerlikon | Zürich |
| 4 | Egger | Anna | 2003 | 8645 | Jona | St. Gallen |
| 2 | Meier | Susi | 2004 | 8704 | Herrliberg | Zürich |
| 5 | Notter | Norbert | 2008 | 8050, 8304 | Oerlikon, Wallisellen | Zürich |

### Lösung

- Die P-Nr. 2 kommt zweimal vor. Sie ist nicht eindeutig und kann so kein Primärschlüssel sein.
- Susi Meier steht zweimal mit zwei verschiedenen Wohnorten (Wettingen und Herrliberg). Das ist ein Widerspruch (Inkonsistenz).
- Norbert Notter hat in einem Feld zwei PLZ und zwei Orte. In ein Feld gehört nur ein Wert.
- Oerlikon und Zürich stehen mehrmals da (Redundanz). Wenn sich etwas ändert, muss man jede Zeile ändern.
- Wenn man Anna Egger löscht, ist auch der Ort Jona weg.

Verbesserung: Die Tabelle in zwei Tabellen aufteilen (Personen und Wohnort). Die Tabellen stehen weiter unten.

## Anomalien (Theorie)

Anomalien sind Fehler, die wegen der schlechten Tabelle entstehen.

| Anomalie | Was passiert | Beispiel |
|----------|--------------|----------|
| Einfüge-Anomalie | Ohne eindeutigen Primärschlüssel kann man keine neuen Einträge machen | P-Nr. 2 kommt doppelt vor |
| Änderungs-Anomalie | Eine Änderung wird nur an einer Stelle gemacht, und die Daten widersprechen sich | Susi Meier hat zwei Wohnorte |
| Lösch-Anomalie | Beim Löschen gehen Daten verloren, die man behalten wollte | Anna Egger löschen, dann ist Jona weg |
| Unklare Domäne | Ein Feld enthält mehrere Werte | Norbert Notter hat zwei Wohnorte |

## Verbesserung mit zwei Tabellen (Theorie)

Die Daten werden auf zwei Tabellen (Entitäten) aufgeteilt. Die PLZ verbindet die beiden.

### Personen

| P-Nr. | Name | Vorname | Jahrgang | PLZ |
|-------|------|---------|----------|-----|
| 1 | Muster | Felix | 2001 | 8050 |
| 2 | Meier | Susi | 2004 | 5430 |
| 3 | Huber | Max | 2005 | 8050 |
| 4 | Egger | Anna | 2003 | 8645 |
| 5 | Notter | Norbert | 2008 | 8050 |

### Wohnort

| PLZ | Ort | Kanton |
|-----|-----|--------|
| 8050 | Oerlikon | Zürich |
| 8704 | Herrliberg | Zürich |
| 8645 | Jona | St. Gallen |
| 5430 | Wettingen | Aargau |
| 6312 | Steinhausen | Zug |
| 8304 | Wallisellen | Zürich |

Bei Susi Meier ist Wettingen der aktuelle Wohnort. Norbert Notter kann hier nur einen Wohnort haben. Mehrere Wohnorte gehen erst in einer späteren Version.

## Aufgabe: ERD der zwei Tabellen (Seite 9)

Wie sieht das Entity-Relationship-Diagramm (ERD) von Personen und Wohnort aus, und welche Kardinalität hat die Beziehung?

### Lösung

Die Beziehung ist mc:1.

```
Personen  mc ———— 1  Wohnort
```

- Eine Person wohnt an genau einem Wohnort (1).
- An einem Wohnort wohnen keine, eine oder mehrere Personen (mc).

## Kardinalitäten (Theorie)

Zwischen zwei Entitäten gibt es vier Kardinalitäten:

| Zeichen | Bedeutung |
|---------|-----------|
| 1 | hat genau eine Entsprechung |
| c | hat keine oder genau eine Entsprechung |
| m | hat genau eine oder mehrere Entsprechungen |
| mc | hat keine, eine oder mehrere Entsprechungen |

Die Zahl bei einer Entität sagt, wie viele davon zur anderen Entität gehören. Beispiel:

```
Mutter  1 ———— m  Kind
```

Die Mutter hat ein oder mehrere Kinder (m). Jedes Kind gehört zu genau einer Mutter (1).

## ERM und ERD (Theorie)

Diese Darstellung heisst Entitäten-Beziehungsdiagramm (Entity-Relationship-Diagramm, kurz ERD).

| | ERM (Modell) | ERD (Diagramm) |
|---|--------------|----------------|
| Was ist es? | Beschreibung der Datenstruktur | Grafische Darstellung des Modells |
| Wofür? | Planen und Verstehen, bevor man die Datenbank baut | Einfache Verständigung mit einer Grafik |
| Inhalt | Entitäten, Attribute und Beziehungen | Zeichen wie Rechtecke für die Entitäten |
| Zwischentabellen | Noch nicht eingezeichnet | Eingezeichnet |

## Beziehungstypen (Theorie)

Beispiele mit Personen und Autos:

| Typ | Bedeutung |
|-----|-----------|
| 1:1 | Eine Person hat genau ein Auto. Ein Auto gehört genau einer Person. |
| c:1 | Eine Person hat genau ein Auto. Ein Auto gehört keiner oder einer Person. |
| c:c | Eine Person hat kein oder ein Auto. Ein Auto gehört keiner oder einer Person. |
| 1:m | Eine Person hat ein oder mehrere Autos. Ein Auto gehört genau einer Person. |
| c:m | Eine Person hat ein oder mehrere Autos. Ein Auto gehört keiner oder einer Person. |
| 1:mc | Eine Person hat kein, ein oder mehrere Autos. Ein Auto gehört genau einer Person. |
| c:mc | Eine Person hat kein, ein oder mehrere Autos. Ein Auto gehört keiner oder einer Person. |

Beispiel mit Geschäften und Lebensmitteln:

| Typ | Bedeutung |
|-----|-----------|
| m:mc | Ein Geschäft verkauft kein, ein oder mehrere Lebensmittel. Ein Lebensmittel gibt es in einem oder mehreren Geschäften. |
| mc:mc | Ein Geschäft hat keine, eine oder mehrere Gattungen. Eine Gattung gibt es in keinem, einem oder mehreren Geschäften. |
| m:m | Viele auf beiden Seiten. Das geht nicht direkt, es braucht eine Zwischentabelle. |

Bei m:m wird eine Zwischentabelle eingefügt. Aus einer Beziehung werden zwei:

```
Geschäft  1 ———— m  Zwischentabelle  m ———— 1  Lebensmittelgattung
```

## Beziehungsarten (Theorie)

Die Beziehungstypen gehören zu drei Gruppen: 🟥 hierarchisch, 🟩 konditionell und 🟦 netzwerkförmig.

| Tabelle 1 \\ Tabelle 2 | 1 | c | m | mc |
|:----------------------:|:---:|:---:|:---:|:---:|
| **1** | ⬜ 1:1 | 🟥 1:c | 🟥 1:m | 🟥 1:mc |
| **c** | 🟥 c:1 | 🟩 c:c | 🟩 c:m | 🟩 c:mc |
| **m** | 🟥 m:1 | 🟩 m:c | 🟦 m:m | 🟦 m:mc |
| **mc** | 🟥 mc:1 | 🟩 mc:c | 🟦 mc:m | 🟦 mc:mc |

Hinweis: 1:1 ist in diesem Modul noch kein Thema. Wenn zwei Entitäten in einer 1:1-Beziehung stehen, kann man sie zu einer Entität zusammenfassen. In späteren Modulen gilt das nicht mehr.

## ERD Kardinalität, Beispiele (Theorie)

```
┌───────────┐ 1      1 ┌───────────┐
│  Ehemann  ├──────────┤  Ehefrau  │
└───────────┘          └───────────┘

┌───────────┐ 1     mc ┌───────────┐
│  Museum   ├──────────┤ Kunstwerk │
└───────────┘          └───────────┘

┌───────────┐ mc    mc ┌───────────┐
│  Student  ├──────────┤ Professor │
└───────────┘          └───────────┘
```

| Beispiel | Bedeutung |
|----------|-----------|
| Ehemann 1:1 Ehefrau | Jeder Entität ist genau eine andere Entität zugeordnet |
| Museum 1:mc Kunstwerk | Ein Museum (Master) hat keine, eine oder mehrere Kunstwerke (Detail). Ein Kunstwerk gehört zu genau einem Museum. |
| Student mc:mc Professor | Auf beiden Seiten können beliebig viele Entitäten stehen |

## Aufgabe: Beziehungstyp der Personen-Aufgabe (Seite 15)

Wie lautet der Beziehungstyp von Personen und Wohnort?

### Lösung

Die Beziehung ist mc:1. Das ist eine hierarchische Beziehung (🟥).

```
┌───────────┐ mc     1 ┌───────────┐
│ Personen  ├──────────┤  Wohnort  │
└───────────┘          └───────────┘
```

- Eine Person hat genau einen Wohnort (1).
- Ein Wohnort hat keine, eine oder mehrere Personen (mc).

## Aufgabe: Kardinalität bestimmen (Seite 17)

In welcher Beziehung stehen diese Entitäten? Bei einigen muss man die Situation genauer beschreiben.

### Lösung

| Nr. | Beziehung | Typ | Erklärung |
|-----|-----------|-----|-----------|
| 1 | Mutter : Kind | 1:m | Eine Mutter hat ein oder mehrere Kinder. Ein Kind hat genau eine Mutter. |
| 2 | CH-Frau : CH-Mann | c:c | Verheiratet: Eine Frau hat keinen oder einen Ehemann, und umgekehrt. |
| 3 | Dozent : Lernender | m:mc | Ein Dozent hat keine, eine oder mehrere Lernende. Ein Lernender hat einen oder mehrere Dozenten. |
| 4 | CH-Bundesrat : CH-Partei | mc:1 | Ein Bundesrat gehört genau einer Partei an. Eine Partei hat keinen, einen oder mehrere Bundesräte. |
| 5 | Arzt : Fachgebiet | mc:m | Ein Arzt hat ein oder mehrere Fachgebiete. Ein Fachgebiet hat keinen, einen oder mehrere Ärzte. |
| 6 | Person : Personalnummer | 1:1 | Gemeint ist ein Mitarbeiter. Er hat genau eine Nummer, und eine Nummer gehört genau einer Person. |
| 7 | Fussballpartie : Schiedsrichter | mc:1 | Eine Partie hat genau einen Schiedsrichter. Ein Schiedsrichter leitet keine, eine oder mehrere Partien. |
| 8 | Person : Telefonnummer | 1:mc | Eine Person hat keine, eine oder mehrere Nummern. Eine Nummer gehört einer Person. |
| 9 | Fahrer : Fahrzeug | mc:mc | Ein Fahrer fährt kein, ein oder mehrere Fahrzeuge. Ein Fahrzeug hat keinen, einen oder mehrere Fahrer. |
| 10 | CH-Bürger : CH-Pass | 1:c | Gemeint ist der gültige Pass. Ein Bürger hat keinen oder einen Pass. Ein Pass gehört genau einem Bürger. |

## ERD mit Attributen (Theorie)

Im ERD kann man auch die Attribute der Entitäten dazuschreiben. Der Primärschlüssel ist mit * markiert.

```
┌───────────┐ mc     1 ┌───────────┐
│ Personen  ├──────────┤  Wohnort  │
└───────────┘          └───────────┘
 * P-Nr.                * PLZ
   Name                   Ort
   Vorname                Kanton
   Jahrgang
   PLZ
```

Personen hat fünf Attribute, Wohnort hat drei.

| Begriff | Bedeutung | Beispiel |
|---------|-----------|----------|
| Primärschlüssel (PK) | Macht jede Zeile eindeutig, im ERD mit * markiert | P-Nr. bei Personen, PLZ bei Wohnort |
| Fremdschlüssel (FK) | Verweist auf den Primärschlüssel einer anderen Tabelle und verbindet so die Tabellen | PLZ bei Personen |

## Netzwerkförmige Beziehung (Theorie)

mc:mc ist eine netzwerkförmige Beziehung. Sie kann in einer relationalen Datenbank nicht direkt umgesetzt werden. Man braucht eine Zwischentabelle. Sie macht aus mc:mc zwei Beziehungen, 1:mc und mc:1. Das gilt auch für m:mc und m:m.

Beispiel Student und Professor:

```
Student  mc ———— mc  Professor

Student  1 ———— mc  StudentProfessor  mc ———— 1  Professor
```

### Student

| S-ID (PK) | Name |
|-----------|------|
| 1 | Felix |
| 2 | Susi |
| 3 | Max |
| 4 | Anna |
| 5 | Donald |

### StudentProfessor

| S-ID (PK) | L-ID (PK) |
|-----------|-----------|
| 1 | 2 |
| 4 | 2 |
| 1 | 1 |
| 4 | 1 |
| 2 | 3 |
| 3 | 3 |
| 2 | 2 |
| 3 | 2 |

### Professor

| L-ID (PK) | Name |
|-----------|------|
| 1 | Lämpel |
| 2 | Arnold |
| 3 | Pestalozzi |

In der Zwischentabelle bilden S-ID und L-ID zusammen den Primärschlüssel. Beide sind auch Fremdschlüssel.

## Aufgabe: Mehrere Wohnorte bei Norbert Notter (Seite 19 und 21)

Norbert Notter hat zwei Wohnorte (PLZ 8050 und 8304). Wie kann man das in den Tabellen richtig umsetzen?

### Lösung

Eine Person kann mehrere Wohnorte haben, und an einem Wohnort können mehrere Personen wohnen. Das ist eine netzwerkförmige Beziehung. Darum braucht es eine Zwischentabelle PersonOrt. Die Spalte PLZ kommt aus der Tabelle Personen heraus.

```
Personen  1 ———— m  PersonOrt  mc ———— 1  Wohnort
```

### Personen

| P-Nr. (PK) | Name | Vorname | Jahrgang |
|------------|------|---------|----------|
| 1 | Muster | Felix | 2001 |
| 2 | Meier | Susi | 2004 |
| 3 | Huber | Max | 2005 |
| 4 | Egger | Anna | 2003 |
| 5 | Notter | Norbert | 2008 |

### PersonOrt

| P-Nr. (PK, FK) | PLZ (PK, FK) |
|----------------|--------------|
| 1 | 8050 |
| 2 | 5430 |
| 3 | 8050 |
| 4 | 8645 |
| 5 | 8050 |
| 5 | 8304 |

Die Tabelle Wohnort bleibt gleich. Norbert Notter steht jetzt zweimal in PersonOrt, einmal pro Wohnort. In Personen steht er nur einmal.

## Aufgabe: Netzwerkförmige Beziehungen finden (Seite 23)

Welche der zehn Beziehungen von Seite 17 sind netzwerkförmig (m:m, m:mc, mc:m oder mc:mc)? Zeichne sie mit der Zwischentabelle.

### Lösung

Netzwerkförmig sind Nr. 3, 5 und 9.

```
Dozent  m ———— mc  Lernender
Dozent  1 ———— mc  Unterricht  m ———— 1  Lernender

Arzt  mc ———— m  Fachgebiet
Arzt  1 ———— m  ArztFachgebiet  mc ———— 1  Fachgebiet

Fahrer  mc ———— mc  Fahrzeug
Fahrer  1 ———— mc  FahrerFahrzeug  mc ———— 1  Fahrzeug
```

Die Zwischentabelle hat jeweils die Primärschlüssel der beiden Tabellen als Fremdschlüssel. Zusammen sind sie der Primärschlüssel.

## Aufgabe: Weitere netzwerkförmige Beziehungen (Seite 23)

Finde weitere Entitäten, die netzwerkförmig zusammenhängen, und zeichne sie mit Zwischentabelle.

### Lösung

```
Schüler  mc ———— m  Fach
Schüler  1 ———— m  Belegung  mc ———— 1  Fach

Kunde  mc ———— mc  Produkt
Kunde  1 ———— mc  Bestellung  mc ———— 1  Produkt
```

- Ein Schüler hat ein oder mehrere Fächer. Ein Fach hat keinen, einen oder mehrere Schüler. Die Zwischentabelle Belegung hat S-Nr. und F-Nr.
- Ein Kunde bestellt kein, ein oder mehrere Produkte. Ein Produkt wird von keinem, einem oder mehreren Kunden bestellt. Die Zwischentabelle Bestellung hat K-Nr. und Produkt-Nr.
