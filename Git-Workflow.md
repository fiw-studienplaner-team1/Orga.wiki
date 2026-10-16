> Stand: 16.10.2026 · verantwortlich: Anna · beschlossen am 15.10.2026

# Git-Workflow

Unsere Regeln für Branches, Commits und Pull Requests. Änderungen nur nach Teambeschluss.

---

## Unsere Grundregel
Nie direkt auf `main` arbeiten. Immer:
**pull → Branch → Commit → Push → Pull Request → Review → Merge**

---

## Einmalig einrichten
Git muss mit der **HTW-E-Mail** eingerichtet sein, sonst werden Commits nicht zugeordnet:
```
git config --global user.name "Vorname Nachname"
git config --global user.email "vorname.nachname@student.htw-berlin.de"
```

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

> Die Task-Nummer schreiben wir **ohne `#`**.<br>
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

**Unsere Regeln:**
- Mindestens **1 Review durch eine andere Person** vor dem Merge in `main`
- Wir mergen nur fertige User Stories
- Im PR auf das Issue verweisen, z. B. `Closes #12` (hier mit `#`, damit GitHub das Issue verknüpft)
- Nach dem Merge den Branch löschen

---

## Code-Freeze vor Reviews
Kurz vor einem Review kommt nichts Neues mehr auf `main`. So zeigen wir im Review nichts, was in letzter Minute kaputtgegangen ist.

**Unsere Regel:** Ab **Mittwoch, 18 Uhr** vor jedem Review nichts mehr auf `main`.

---

## Die wichtigsten Befehle
| Befehl | Was er macht |
|---|---|
| `git pull` | Neueste Änderungen holen (immer zuerst!) |
| `git switch -c B-US-12/feature-login` | Neuen Branch anlegen |
| `git status` | Zeigt, was geändert ist |
| `git add <datei>` | Änderung vormerken |
| `git commit -m "feat: … (34)"` | Zwischenstand speichern |
| `git push -u origin B-US-12/feature-login` | Branch hochladen |
| `git merge main` | Stand von main in den eigenen Branch holen |

---

## Merge-Konflikt lösen
1. `git switch main` → `git pull`
2. `git switch <dein-branch>` → `git merge main`
3. In VS Code die markierte Stelle auswählen (Accept Current / Incoming / Both)
4. Alle `<<<<<<<`, `=======`, `>>>>>>>` müssen weg sein
5. `git add <datei>` → `git commit` → `git push`

---

## Offene Fragen
- Wofür steht das **B** im Branch-Namen (Backend)? Wie heißen Frontend-Branches, z. B. `F-US-…`?
- Werden Commits beim Merge zusammengefasst („squash“)? Davon hängt ab, wie wichtig die einzelnen Commit-Nachrichten sind. → Klären, sobald die ersten Stories fertig sind.

---

Siehe auch: [[Definition of Done]] · [[Team-Vereinbarungen]]