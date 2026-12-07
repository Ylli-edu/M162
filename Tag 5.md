# Modul 162: Daten analysieren und modellieren

## Lernjournal – Tag 5: Entity-Relationship

- **Autor:** Ylli Uka
- **Datum:** 07.12.2026
- **Modul:** M162

---

# 📖 Teil 1: Theorie

## 1. Relationale Datenbank

Eine relationale Datenbank speichert Daten in Tabellen. Die Tabellen sind über Beziehungen miteinander verbunden. Man arbeitet mit SQL, zum Beispiel in MySQL, MariaDB oder Oracle. Das Gegenstück sind noSQL-Datenbanken wie MongoDB (Modul 165).

## 2. Erwartungen an eine relationale Datenbank

| Erwartung | Bedeutung |
|-----------|-----------|
| Einfacher Datenzugriff | Man muss den inneren Aufbau nicht kennen |
| Flexibilität | Mit wenig Aufwand änder- und erweiterbar |
| Datenschutz | Verschiedene Rechte für Lesen, Schreiben und Löschen |
| Datensicherheit | Schutz vor Datenverlust und Fehlern |
| Datenkonsistenz | Keine widersprüchlichen Informationen |
| Redundanzfrei | Jede Information steht nur einmal da, sonst können sich die Kopien widersprechen |
| Datenunabhängige Apps | Bei Datenänderungen funktionieren Eingabemasken und Programme weiter |

## 3. Begriffe einer Tabelle

| Begriff | Bedeutung | Beispiel |
|---------|-----------|----------|
| Entität | Das, was die Tabelle beschreibt (Tabellenname) | Personen |
| Attribut | Eine Spalte | Kanton |
| Attributwert | Ein einzelner Wert in einem Feld | Jona |
| Tupel (Datensatz) | Eine ganze Zeile | 4 Egger Anna 2003 8645 Jona St. Gallen |
| Primärschlüssel | Attribut, das jede Zeile eindeutig macht | P-Nr. |
| Domäne | Datentyp der Werte einer Spalte | Integer (ganze Zahl), Varchar (Text) |

---

# ✏️ Teil 2: Aufgaben

## Aufgabe: Fragen zur Tabelle Personen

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
