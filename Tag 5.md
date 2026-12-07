# Modul 162: Daten analysieren und modellieren

## Lernjournal – Tag 5: Entity-Relationship

- **Autor:** Ylli Uka
- **Datum:** 07.12.2026
- **Modul:** M162

---

### Lernziele

- Redundanz verstehen
- ERD verstehen und anwenden (Zehnder- und Krähenfussnotation)
- Beziehungstypen erkennen (1:1, 1:mc, mc:mc usw.)
- Primär- und Fremdschlüssel einer Tabelle bestimmen
- Tabellenbeschreibung, UNIQUE und NOT NULL
- Bei m:m-Beziehungen eine Zwischentabelle erstellen

### Erwartungen an eine relationale Datenbank

- **Einfacher Datenzugriff:** Man muss den inneren Aufbau nicht kennen.
- **Flexibilität:** Die Datenbank lässt sich mit wenig Aufwand ändern und erweitern.
- **Datenschutz:** Es gibt verschiedene Zugriffsrechte (lesen, schreiben, löschen).
- **Datensicherheit:** Schutz vor Datenverlust und Fehlern.
- **Datenkonsistenz:** Keine widersprüchlichen Informationen.
- **Redundanzfrei:** Eine Information steht nur einmal in der Datenbank.
- **Datenunabhängige Apps:** Wenn sich die Daten ändern, funktioniert die App weiter.

### Aufgaben (Seite 4)

| Nr. | Frage | Antwort |
|-----|-------|---------|
| 1 | Was ist "Personen"? | Entität |
| 2 | Was ist "Kanton"? | Attribut |
| 3 | Was ist "Jona"? | Attributwert |
| 4 | Was ist die Zeile "4 Egger Anna 2003 8645 Jona St. Gallen"? | Tupel (Datensatz) |
| 5 | Primärschlüssel von dieser Zeile? | 4 (die P-Nr.) |
| 6 | Domäne von "Susi" (Vorname)? | String / Varchar (Text) |
| 7 | Domäne von "2004" (Jahrgang)? | Integer (ganze Zahl) |
| 8 | Domäne von "4" (P-Nr.)? | Integer (ganze Zahl) |

