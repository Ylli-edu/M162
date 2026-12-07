# Modul 162: Daten analysieren und modellieren

## Lernjournal – Tag 5: Entity-Relationship

- **Autor:** Ylli Uka
- **Datum:** 07.12.2026
- **Modul:** M162

---

# 📖 Theorie: Relationale Datenbank

## Was ist das?

Eine relationale Datenbank speichert Daten in Tabellen. Die Tabellen sind über Beziehungen miteinander verbunden. Man arbeitet mit SQL, zum Beispiel in MySQL, MariaDB oder Oracle. Das Gegenstück sind noSQL-Datenbanken wie MongoDB (Modul 165).

## Erwartungen an eine relationale Datenbank

| Erwartung | Bedeutung |
|-----------|-----------|
| Einfacher Datenzugriff | Man muss den inneren Aufbau nicht kennen |
| Flexibilität | Mit wenig Aufwand änder- und erweiterbar |
| Datenschutz | Verschiedene Rechte für Lesen, Schreiben und Löschen |
| Datensicherheit | Schutz vor Datenverlust und Fehlern |
| Datenkonsistenz | Keine widersprüchlichen Informationen |
| Redundanzfrei | Jede Information steht nur einmal da, sonst können sich die Kopien widersprechen |
| Datenunabhängige Apps | Bei Datenänderungen funktionieren Eingabemasken und Programme weiter |

## Begriffe einer Tabelle

| Begriff | Bedeutung | Beispiel |
|---------|-----------|----------|
| Entität | Das, was die Tabelle beschreibt (Tabellenname) | Personen |
| Attribut | Eine Spalte | Kanton |
| Attributwert | Ein einzelner Wert in einem Feld | Jona |
| Tupel (Datensatz) | Eine ganze Zeile | 4 Egger Anna 2003 8645 Jona St. Gallen |
| Primärschlüssel | Attribut, das jede Zeile eindeutig macht | P-Nr. |
| Domäne | Datentyp der Werte einer Spalte | Integer (ganze Zahl), Varchar (Text) |

---

# ✏️ Aufgabe: Fragen zur Tabelle Personen (Seite 4)

Die Tabelle aus dem Slide:

| P-Nr. | Name | Vorname | Jahrgang | PLZ | Ort | Kanton |
|-------|------|---------|----------|-----|-----|--------|
| 1 | Muster | Felix | 2001 | 8050 | Oerlikon | Zürich |
| 2 | Meier | Susi | 2004 | 5430 | Wettingen | Aargau |
| 3 | Huber | Max | 2005 | 8050 | Oerlikon | Zürich |
| 4 | Egger | Anna | 2003 | 8645 | Jona | St. Gallen |

**Lösung:**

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

---

# 📖 Theorie: Redundanz und Inkonsistenz

| Begriff | Bedeutung |
|---------|-----------|
| Redundanz | Dieselbe Information steht mehrfach in der Datenbank |
| Inkonsistenz | Die Daten widersprechen sich (z.B. eine Person hat zwei verschiedene Wohnorte) |

Redundanz ist gefährlich, weil sich die doppelten Einträge später widersprechen können.

---

# ✏️ Aufgabe: Probleme in der Tabelle finden (Seite 6)

Wo können bei dieser Tabelle Probleme auftreten (Inkonsistenz oder Redundanz) und wie kann man das verbessern?

| P-Nr. | Name | Vorname | Jahrgang | PLZ | Ort | Kanton |
|-------|------|---------|----------|-----|-----|--------|
| 1 | Muster | Felix | 2001 | 8050 | Oerlikon | Zürich |
| 2 | Meier | Susi | 2004 | 5430 | Wettingen | Aargau |
| 3 | Huber | Max | 2005 | 8050 | Oerlikon | Zürich |
| 4 | Egger | Anna | 2003 | 8645 | Jona | St. Gallen |
| 2 | Meier | Susi | 2004 | 8704 | Herrliberg | Zürich |
| 5 | Notter | Norbert | 2008 | 8050, 8304 | Oerlikon, Wallisellen | Zürich |

**Lösung:**

- Die P-Nr. 2 kommt zweimal vor. Sie ist nicht eindeutig und kann so kein Primärschlüssel sein.
- Susi Meier steht zweimal mit zwei verschiedenen Wohnorten (Wettingen und Herrliberg). Das ist ein Widerspruch (Inkonsistenz).
- Norbert Notter hat in einem Feld zwei PLZ und zwei Orte. In ein Feld gehört nur ein Wert.
- Oerlikon und Zürich stehen mehrmals da (Redundanz). Wenn sich etwas ändert, muss man jede Zeile ändern.
- Wenn man Anna Egger löscht, ist auch der Ort Jona weg.

**Verbesserung:** Die Tabelle in zwei Tabellen aufteilen (Personen und Wohnort). Die Tabellen stehen weiter unten.

---

# 📖 Theorie: Anomalien (Seite 7)

Anomalien sind Fehler, die wegen der schlechten Tabelle entstehen.

| Anomalie | Was passiert | Beispiel |
|----------|--------------|----------|
| Einfüge-Anomalie | Ohne eindeutigen Primärschlüssel kann man keine neuen Einträge machen | P-Nr. 2 kommt doppelt vor |
| Änderungs-Anomalie | Eine Änderung wird nur an einer Stelle gemacht, und die Daten widersprechen sich | Susi Meier hat zwei Wohnorte |
| Lösch-Anomalie | Beim Löschen gehen Daten verloren, die man behalten wollte | Anna Egger löschen, dann ist Jona weg |
| Unklare Domäne | Ein Feld enthält mehrere Werte | Norbert Notter hat zwei Wohnorte |

---

# 📖 Theorie: Verbesserung mit zwei Tabellen (Seite 8 und 9)

Die Daten werden auf zwei Tabellen (Entitäten) aufgeteilt. Die PLZ verbindet die beiden.

**Personen**

| P-Nr. | Name | Vorname | Jahrgang | PLZ |
|-------|------|---------|----------|-----|
| 1 | Muster | Felix | 2001 | 8050 |
| 2 | Meier | Susi | 2004 | 5430 |
| 3 | Huber | Max | 2005 | 8050 |
| 4 | Egger | Anna | 2003 | 8645 |
| 5 | Notter | Norbert | 2008 | 8050 |

**Wohnort**

| PLZ | Ort | Kanton |
|-----|-----|--------|
| 8050 | Oerlikon | Zürich |
| 8704 | Herrliberg | Zürich |
| 8645 | Jona | St. Gallen |
| 5430 | Wettingen | Aargau |
| 6312 | Steinhausen | Zug |
| 8304 | Wallisellen | Zürich |

Bemerkungen:

- Bei Susi Meier ist Wettingen der aktuelle Wohnort.
- Norbert Notter kann hier nur einen Wohnort haben. Mehrere Wohnorte gehen erst in einer späteren Version.

---

# ✏️ Aufgabe: ERD der zwei Tabellen (Seite 9)

Wie sieht das Entity-Relationship-Diagramm (ERD) von Personen und Wohnort aus, und welche Kardinalität hat die Beziehung?

**Lösung:** Dafür braucht man zuerst die Kardinalitäten (Theorie auf Seite 10). Die Lösung folgt dort.
