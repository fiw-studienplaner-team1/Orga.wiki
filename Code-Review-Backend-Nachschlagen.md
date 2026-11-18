# Code-Review Backend: Nachschlagen

> Stand: 18.11.2026 · Entwurf · Zum Ablauf: [[Code-Review Backend]]. Diese Seite muss man nicht durchlesen, nur bei Bedarf nachschlagen. Die Beispiele stammen aus unseren Reviews zu backend#180 bis #186.

---

## Schritt 0: Vorbereiten

**Gestapelte PRs:** Steht in der Beschreibung „basiert auf …“, zeigt **Files changed** auch den Code des Vorgänger-PRs.
- Reihenfolge: von unten nach oben reviewen und mergen.
- Tipp: Base des PRs vorübergehend auf den Vorgänger-Branch stellen (neben dem Titel auf **Edit**), dann sieht man nur die eigenen Änderungen.

| Was schiefging | Beispiel |
|---|---|
| Code fehlte im PR | #185: Branch stand auf demselben Commit wie 177 |
| falscher Diff | #182: 25 Commits angezeigt, nur 2 gehörten dazu |
| Beschreibung ≠ Code | #180: „2 Belegungen“, in `data.sql` nur 1 |
| Nachweis woanders | Screenshots im Issue statt im PR. Okay, wenn sie das Richtige zeigen |

---

## Schritt 1: Code

**Namen**
- Englisch und einheitlich (Beschluss Daily 17.11.), Vorlage ist das [[Glossar]].
- Solange das Glossar nicht festgelegt ist: Abweichungen nur als `Hinweis:`, nicht blockieren.
- Gleiches Ding, gleicher Name. Beispiel: `moduleName` in `BelegungResponseDTO`, aber `name` in `PlannedModuleDTO`.
- Gleicher Name, nur eine Bedeutung. Beispiel: `semester` ist in `StudyModule` eine Zahl, in `Semesterplan` ein Objekt.
- Testnamen passen zur Methode. Beispiel: `findByPlanId_…`, obwohl die Methode `findByPlan` heißt.

**Kommentare**
- `// TODO:` für Offenes, mit Grund (Beschluss Daily 17.11.).
- Veraltete TODOs entfernen. Beispiel: „…sobald die Entität existiert“, obwohl es sie schon gab.
- Schritt-Kommentare (`// 1. Plan suchen, sonst 404`) sind bei uns okay.

**Formatierung:** Leerzeichen (`if (`, `name = "…"`), Leerzeilen, Newline am Dateiende, ungenutzte Imports.

---

## Schritt 2: Logik

**Sonderfälle und Statuscodes**

| Fall | Erwartet | Beispiel |
|---|---|---|
| `{}` oder `{"semesterId": null}` | 400 | heute 500, weil `findById(null)` eine Exception wirft (#183, #184) |
| unbekannte ID | 404 + Meldung | „Semester 99 nicht gefunden.“ |
| doppelt | 409 | „Modul B11 ist bereits im Plan.“ |
| zwei gleiche Anfragen gleichzeitig | 409 | heute 500 durch den Unique-Constraint |
| nichts vorhanden | 200 + `[]` | GET /semesterplans ohne Plan (#185) |

**Datenbank**
- Pflichtfelder `nullable = false`. Beispiel: `fk_benutzer_id` war nullable, dadurch greift der Unique-Constraint nicht (`NULL` gilt als verschieden).
- Datentypen einheitlich. Beispiel: ECTS mal `Long`, mal `Integer`.
- Keine Abfragen in Schleifen (N+1). Gut gelöst in #185 mit `findByPlanIn` + `@EntityGraph`.

**data.sql**
- Anzahl und Werte passen zur Testanleitung.
- Fremdschlüssel per Subselect statt fester ID.
- Erst die referenzierte Tabelle befüllen, dann die abhängige.

---

## Schritt 3: Tests

**Was ist ein guter Test?**

| Schwach | Besser |
|---|---|
| nur der Erfolgsfall | auch 404, 409, leere Liste, fehlende Eingabe |
| `assertThat(result).hasSize(2)` | zusätzlich prüfen, dass es die **richtigen** zwei sind |
| `status().isCreated()` allein | zusätzlich JSON-Felder prüfen (`jsonPath("$.moduleId").value("B11")`) |
| hängt von `data.sql` ab | legt seine Daten selbst an (Test-DB ist H2 und leer) |
| `deleteAll()` auf fremden Tabellen | `@Transactional` an der Testklasse oder nur eigene IDs löschen |

**Unique-Constraint testen:** `saveAndFlush` → `DataIntegrityViolationException` oder per 409-Test im Controller.

Mehr: [[Testen mit MockMvc]]

---

## Schritt 4: Architektur

Die Schichten im Detail: [[Backend‐Schichten (Spring-Boot)]]

| Was auffiel | Warum | Beispiel |
|---|---|---|
| Logik im Service, die zur Entity gehört | gehört dorthin, wo die Daten sind | `toLabel()` → besser `Semester.getLabel()` |
| HTTP im Service | Service soll kein HTTP kennen | `ResponseStatusException` (Übergang, bis Fehlerbehandlung entschieden) |
| Entscheidung für alle im Task-PR | betrifft das ganze Team | `include-message=always` in #183 |
| Mapping mehrfach | wird mit jedem Endpunkt mehr | `toResponse()` in jedem Service |

**DTOs**
- Request: nur, was die Nutzerin eingibt oder auswählt. Keine ID, keine `userId`.
- Response: was das Frontend braucht, inklusive neuer ID.

**Konfiguration:** `pom.xml` und `application.properties` gelten für alle, Änderungen in der Beschreibung erwähnen. Keine `.idea/`, `.DS_Store`, `application-local.properties` im PR.

---

## Schablone

In das Textfeld unter **Review changes** einfügen:

```markdown
**Geprüft:** Branch `<branch>` · Tests lokal: <x>/<x> grün
**Akzeptanzkriterien #<issue>:** <alle erfüllt / Nr. … fehlt> · Nachweis: <ja / fehlt>

| Schritt | Ergebnis |
|---|---|
| 0 Vorbereiten | ✅ / ⚠️ / ❌ |
| 1 Code | ✅ / ⚠️ / ❌ |
| 2 Logik | ✅ / ⚠️ / ❌ |
| 3 Tests | ✅ / ⚠️ / ❌ |
| 4 Architektur | ✅ / ⚠️ / ❌ |

**Muss:** <Stichworte> · **Vorschlag:** <Stichworte> · **Hinweis:** <Stichworte>
```

---

## Kommentar-Bausteine

Text in `<…>` anpassen. Gleiche Punkte in mehreren PRs gleich formulieren und auf den ersten Kommentar verlinken (`•••` → **Copy link**).

```markdown
Muss: Laut Beschreibung/Testanleitung <Erwartung>, im Code aber <Ist-Zustand>. Bitte angleichen.
```
```markdown
Muss: Nachweis (<Screenshot/Postman/Testlauf>) fehlt noch, siehe Akzeptanzkriterien #<issue>.
```
```markdown
Muss: Der Branch `<branch>` steht auf demselben Commit wie <Vorgänger>. Die beschriebenen Änderungen fehlen.
```
```markdown
Vorschlag: Bei `{}` oder `{"<feld>": null}` kommt 500. Besser vorher prüfen und 400 zurückgeben (z. B. `@NotNull` + `@Valid`).
```
```markdown
Vorschlag: Der `@UniqueConstraint` (<Regel>) ist noch nicht getestet, z. B. im Repository-Test oder später als 409-Test.
```
```markdown
Vorschlag: `deleteAll()` löscht alle <Einträge>, nicht nur die aus dem Test. Alternative: `@Transactional` an der Testklasse.
```
```markdown
Vorschlag (Kleinkram): <Leerzeichen / Leerzeilen / ungenutzter Import / Newline am Dateiende>.
```
```markdown
Hinweis: Mit diesem PR wird faktisch <Thema> festgelegt. Bitte im Team klären, bevor weitere PRs darauf aufbauen.
```
```markdown
Hinweis: `<Name im Code>` heißt im Glossar `<Name im Glossar>`. Blockiert nicht, kommt mit der gesammelten Umbenennung.
```
