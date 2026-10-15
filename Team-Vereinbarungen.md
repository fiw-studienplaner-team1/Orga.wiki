> Stand: 15.10.2026 · verantwortlich: Anna · beschlossen am 15.10.2026

# Team-Vereinbarungen

So arbeiten wir in Team 1 zusammen. Änderungen nur nach Teambeschluss.

---

## Branch-Namen
Ein **Branch** ist eine eigene Kopie des Codes, in der du an einer Aufgabe arbeitest, ohne die Hauptversion (`main`) zu verändern. Wenn du fertig bist, wird dein Branch in `main` zusammengeführt (gemergt).

Die Namensregel zeigt sofort, wofür ein Branch da ist. Die Nummer verknüpft ihn mit der User Story auf dem Board.

**Unsere Regel:**
```
B-US-<nr>/<typ>-<kurzbeschreibung>
```
- `<nr>` = Nummer der User Story (ohne `#`)
- `<typ>` = `feature`, `bug` oder `test`
- `<kurzbeschreibung>` = wenige Wörter, klein, mit Bindestrichen

**Beispiele:**
- `B-US-12/feature-login` = neue Funktion zu User Story 12, dem Login
- `B-US-27/bug-falsche-ects` = Fehlerbehebung zu User Story 27, ECTS werden falsch berechnet
- `B-US-12/test-login` = Tests zu User Story 12

---

## Commit-Nachrichten
Ein **Commit** ist ein gespeicherter Zwischenstand deiner Arbeit mit einer kurzen Nachricht, was du geändert hast. Jede Nachricht beginnt mit einem Typ, damit der Verlauf gut lesbar ist.

| Typ | Bedeutung |
|---|---|
| `feat:` | neue Funktion |
| `fix:` | Fehler behoben |
| `test:` | Tests hinzugefügt |
| `docs:` | Dokumentation |
| `refactor:` | Code aufgeräumt, ohne dass sich das Verhalten ändert |

**Unsere Regel:**
```
<typ>: <was wurde gemacht> (<task-nr>)
```
**Beispiel:** `feat: Login-Formular hinzugefügt (34)`

> Die Task-Nummer schreiben wir **ohne `#`**.
> Die Qualität der Commits fließt in die Note ein.

---

## Sprache im Code und in Commits
| Wo | Sprache |
|---|---|
| Code (Variablen, Methoden, Klassen) | **Englisch** |
| Commit-Nachrichten | **Deutsch** |

Hauptsache: alle machen es gleich.

---

## Pull Requests
Ein **Pull Request (PR)** ist die Anfrage, deinen Branch in `main` zu übernehmen. Bevor gemergt wird, schaut sich mindestens eine andere Person den Code an. So fallen Fehler früher auf, und mindestens zwei Personen kennen jedes Stück Code.

**Unsere Regel:** Mindestens **1 Review durch eine andere Person** vor dem Merge in `main`. Wir mergen nur fertige User Stories.

Siehe auch: [[Definition of Done]] · [[Git-Workflow]]

---

## Erreichbarkeit
Wie schnell wir im Team-Chat antworten, damit niemand tagelang auf eine Antwort wartet.

**Unsere Regel:** Antwort im Matrix-Chat **innerhalb von 24 Stunden an Werktagen**.

---

## Abwesenheit
Wer krank ist oder nicht kann, sagt früh Bescheid und übergibt offene Tasks, damit das Team nicht feststeckt.

**Unsere Regel:** Frühzeitig im Chat Bescheid geben und offene Tasks übergeben.

---

## Konflikte
Diese Reihenfolge halten wir ein:
1. Direkt mit der Person sprechen
2. In der Retrospektive ansprechen
3. Mit Anna als Scrum Master
4. Zuletzt mit Gjylijete Gashi (Konfliktmanagement)

---

## Wenn jemand dauerhaft nicht mitarbeitet
Zuerst spricht das Team mit der Person. Ändert sich nichts, werden die Betreuenden informiert. Das ist wichtig, weil die Bewertung individuell ist und das Teamergebnis von allen abhängt.

**Unsere Regel:** Erst Gespräch im Team, danach Info an die Betreuenden.

---

## Code-Freeze vor Reviews
Kurz vor einem Review kommt nichts Neues mehr auf `main`. So zeigen wir im Review nichts, was in letzter Minute kaputtgegangen ist.

**Unsere Regel:** Ab **Mittwoch, 18 Uhr** vor jedem Review nichts mehr auf `main`.

---

## Offene Fragen
- Wofür steht das **B** im Branch-Namen (Backend)? Wie heißen Frontend-Branches, z. B. `F-US-…`?
- Werden Commits beim Merge zusammengefasst („squash“)? Davon hängt ab, wie wichtig die einzelnen Commit-Nachrichten sind. → Klären, sobald die ersten Stories fertig sind.