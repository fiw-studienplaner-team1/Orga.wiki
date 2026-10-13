> Stand: 13.10.2026 · verantwortlich: Anna · **Entwurf, wird am 15.10. beschlossen**

# Git-Workflow

## Unsere Grundregel
Nie direkt auf `main` arbeiten. Immer:
**pull → Branch → Commit → Push → Pull Request → Review → Merge**

## Branch-Namen
`feature/<issue-nr>-kurzbeschreibung` oder `bug/<issue-nr>-kurzbeschreibung`

Beispiele: `feature/12-login`, `bug/27-falsche-ects`

## Commit-Nachrichten
Jede Nachricht beginnt mit einem Typ und nennt die Issue-Nummer:

| Typ | Bedeutung |
|---|---|
| `feat:` | neue Funktion |
| `fix:` | Fehler behoben |
| `test:` | Tests hinzugefügt |
| `docs:` | Dokumentation |
| `refactor:` | Code aufgeräumt, Verhalten gleich |

Beispiel: `feat: Login-Endpunkt hinzugefügt (#12)`

> Die Qualität der Commits fließt in die Note ein.

## Pull Requests
- Mindestens **1 Review** durch eine andere Person vor dem Merge
- Im PR auf das Issue verweisen, z. B. `Closes #12`
- Nach dem Merge den Branch löschen

## Einmalig einrichten
Git muss mit der **HTW-E-Mail** eingerichtet sein, sonst werden Commits nicht zugeordnet:
```
git config --global user.name "Vorname Nachname"
git config --global user.email "vorname.nachname@student.htw-berlin.de"
```

## Die wichtigsten Befehle
| Befehl | Was er macht |
|---|---|
| `git pull` | Neueste Änderungen holen (immer zuerst!) |
| `git switch -c feature/12-login` | Neuen Branch anlegen |
| `git status` | Zeigt, was geändert ist |
| `git add <datei>` | Änderung vormerken |
| `git commit -m "feat: … (#12)"` | Zwischenstand speichern |
| `git push -u origin feature/12-login` | Branch hochladen |
| `git merge main` | Stand von main in den eigenen Branch holen |

## Merge-Konflikt lösen
1. `git switch main` → `git pull`
2. `git switch <dein-branch>` → `git merge main`
3. In VS Code die markierte Stelle auswählen (Accept Current / Incoming / Both)
4. Alle `<<<<<<<`, `=======`, `>>>>>>>` müssen weg sein
5. `git add <datei>` → `git commit` → `git push`