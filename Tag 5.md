# Modul 162: Daten analysieren und modellieren

## Lernjournal – Tag 5: Entity-Relationship

- **Autor:** Ylli Uka
- **Datum:** 07.12.2026
- **Modul:** M162

---

## 📘 Theorie

### Was ist eine relationale Datenbank?

Eine relationale Datenbank speichert Daten in **Tabellen**. Die Tabellen können miteinander verbunden werden. Diese Verbindungen heissen **Beziehungen** (Relationen).

Man arbeitet mit der Sprache **SQL**. Beispiele sind MySQL, MariaDB und Oracle.

| Modul | Thema |
|-------|-------|
| M162 | Daten analysieren und modellieren (planen) |
| M164 | Datenbank erstellen und Daten einfügen (bauen) |
| M165 | noSQL-Datenbanken (nicht relational, z.B. MongoDB, CouchDB) |

### Was erwarten wir von einer relationalen Datenbank?

| Erwartung | Das heisst |
|-----------|-----------|
| **Einfacher Datenzugriff** | Man muss nicht wissen, wie die Datenbank innen aufgebaut ist. |
| **Flexibilität** | Man kann sie mit wenig Aufwand ändern und erweitern. |
| **Datenschutz** | Nicht jeder darf alles. Es gibt Rechte für Lesen, Schreiben und Löschen. |
| **Datensicherheit** | Die Daten sind vor Verlust, Fälschung und Fehlern geschützt. |
| **Datenkonsistenz** | Es gibt keine Widersprüche. Zum Beispiel steht nicht zweimal derselbe Mensch mit zwei verschiedenen Adressen drin. |
| **Redundanzfrei** | Jede Information steht nur **einmal** in der Datenbank. Sonst könnten sich die Kopien widersprechen. |
| **Datenunabhängige Apps** | Wenn sich die Daten ändern, funktionieren Eingabemasken und Programme trotzdem weiter. |

> 💡 **Merke:** Redundanz bedeutet, dass etwas mehrfach vorhanden ist. Das ist gefährlich, weil sich die Kopien widersprechen können (Inkonsistenz).

### Die wichtigsten Begriffe

Als Beispiel nehmen wir diese Tabelle:

| P-Nr. | Name | Vorname | Jahrgang | PLZ | Ort | Kanton |
|-------|------|---------|----------|-----|-----|--------|
| 1 | Muster | Felix | 2001 | 8050 | Oerlikon | Zürich |
| 2 | Meier | Susi | 2004 | 5430 | Wettingen | Aargau |
| 3 | Huber | Max | 2005 | 8050 | Oerlikon | Zürich |
| 4 | Egger | Anna | 2003 | 8645 | Jona | St. Gallen |

Die Tabelle heisst **Personen**.

| Begriff | Erklärung | Beispiel |
|---------|-----------|----------|
| **Entität** | Das "Ding", das die Tabelle beschreibt. Der Tabellenname. | Personen |
| **Attribut** | Eine Eigenschaft. Das ist eine Spalte. | Name, Kanton |
| **Attributwert** | Ein einzelner Wert in einem Feld. | Jona |
| **Tupel / Datensatz** | Eine ganze Zeile. | 4 Egger Anna 2003 8645 Jona St. Gallen |
| **Primärschlüssel** | Ein Attribut, das jede Zeile eindeutig macht. Der Wert kommt nie doppelt vor. | P-Nr. |
| **Domäne** | Die Art der erlaubten Werte in einer Spalte (der Datentyp). | Integer, Varchar |

**Die zwei Datentypen von heute:**

- **Integer:** ganze Zahl (z.B. 2004)
- **Varchar / String:** Text (z.B. Susi)

---

## ✏️ Aufgaben (Seite 4)

| Nr. | Frage | Antwort | Warum? |
|-----|-------|---------|--------|
| 1 | Was ist "Personen"? | **Entität** | Das ist der Name der Tabelle. |
| 2 | Was ist "Kanton"? | **Attribut** | Es ist eine Spalte. |
| 3 | Was ist "Jona"? | **Attributwert** | Es ist ein einzelner Wert in einem Feld. |
| 4 | Was ist die Zeile "4 Egger Anna 2003 8645 Jona St. Gallen"? | **Tupel** (Datensatz) | Es ist eine ganze Zeile. |
| 5 | Was ist der Primärschlüssel dieser Zeile? | **4** (die P-Nr.) | Die P-Nr. ist bei jeder Person anders. |
| 6 | Domäne von "Susi" (Vorname)? | **String / Varchar** | Es ist Text. |
| 7 | Domäne von "2004" (Jahrgang)? | **Integer** | Es ist eine ganze Zahl. |
| 8 | Domäne von "4" (P-Nr.)? | **Integer** | Es ist eine ganze Zahl. |
