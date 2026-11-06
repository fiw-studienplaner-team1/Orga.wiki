# Git-Katalog: Befehle zum Nachschlagen

Dieser Katalog dient als schnelle Hilfe für häufig verwendete Git-Befehle. Er erklärt kurz, was ein Befehl macht und wann er eingesetzt wird.

Die verbindlichen Regeln zur Zusammenarbeit im Team sind im [Git- und GitHub-Workflow](https://github.com/fiw-studienplaner-team1/Orga/wiki/Git-und-GitHub-Workflow) dokumentiert.

## Inhaltsverzeichnis

1. [Schnellzugriff – die wichtigsten Befehle](#1-schnellzugriff--die-wichtigsten-befehle)
2. [Änderungen prüfen und Dateien vorbereiten](#2-änderungen-prüfen-und-dateien-vorbereiten)
3. [Commit erstellen und Änderungen hochladen](#3-commit-erstellen-und-änderungen-hochladen)
4. [Aktuellen Stand von GitHub holen](#4-aktuellen-stand-von-github-holen)
5. [Rebase und Konflikte lösen](#5-rebase-und-konflikte-lösen)
6. [Änderungen rückgängig machen](#6-änderungen-rückgängig-machen)
7. [Branches verwalten und aufräumen](#7-branches-verwalten-und-aufräumen)
8. [Fehlermeldungen und Lösungen](#8-fehlermeldungen-und-lösungen)
9. [Repository einrichten und navigieren](#9-repository-einrichten-und-navigieren)
10. [.gitignore und Sonderfälle](#10-gitignore-und-sonderfälle)

---

## 1. Schnellzugriff – die wichtigsten Befehle

| Befehl | Funktion |
|---|---|
| `git status` | Änderungen und aktuellen Status anzeigen |
| `git branch --show-current` | Aktuellen Branch anzeigen |
| `git switch <branch>` | Zu einem Branch wechseln |
| `git fetch origin` | Aktuelle Informationen von GitHub abrufen |
| `git add <datei>` | Datei für den nächsten Commit vormerken |
| `git commit -m "feat: Beschreibung"` | Änderungen lokal speichern |
| `git push` | Commits zu GitHub hochladen |
| `git pull` | Änderungen von GitHub holen und integrieren |
| `git diff` | Eigene Änderungen anzeigen |
| `git log --oneline -5` | Letzte fünf Commits anzeigen |

## 2. Änderungen prüfen und Dateien vorbereiten

### Änderungen anzeigen

```bash
git status                          # Alle Änderungen anzeigen
git diff                            # Noch nicht vorgemerkte Änderungen
git diff --staged                   # Vorgemerkte Änderungen
git log --oneline -5                # Letzte fünf Commits
git show                            # Letzten Commit anzeigen
git diff origin/main...HEAD --stat  # Änderungen gegenüber main
```

### Dateien für einen Commit vormerken

```bash
git add <datei>                     # Einzelne Datei vormerken
git add <ordner>/<datei>            # Datei mit Pfad vormerken
git status                          # Vormerkung kontrollieren
```

**Achtung:** `git add .` kann auch unerwünschte lokale Dateien vormerken, beispielsweise `.idea/`. Deshalb besser gezielt einzelne Dateien hinzufügen.

### Vorgemerkte Dateien wieder entfernen

```bash
git restore --staged <datei>
```

Die Änderungen bleiben erhalten, werden aber nicht mehr für den nächsten Commit vorgemerkt.

## 3. Commit erstellen und Änderungen hochladen

### Commit erstellen

```bash
git commit -m "feat: Registrierungsformular hinzugefuegt"
```

Die Commit-Nachricht muss den Vorgaben aus dem Git-Workflow entsprechen.

### Letzten Commit korrigieren

Datei vergessen oder Nachricht falsch geschrieben?

```bash
git add <datei>
git commit --amend
```

**Achtung:** Nur verwenden, solange der Commit noch nicht zu GitHub gepusht wurde.

### Änderungen zu GitHub hochladen

Erster Push eines neuen Branches:

```bash
git push -u origin <branch>
```

Weitere Pushes:

```bash
git push
```

Nach einem Rebase:

```bash
git push --force-with-lease -u origin <branch>
```

`--force-with-lease` wird benötigt, weil sich durch den Rebase die Commit-IDs ändern. Es schützt davor, zwischenzeitlich hochgeladene Änderungen anderer Personen unbemerkt zu überschreiben.

## 4. Aktuellen Stand von GitHub holen

### Unterschiede zwischen lokalem und entferntem Stand

```bash
git fetch origin
```

Ruft neue Informationen von GitHub ab, verändert aber den eigenen Branch nicht.

Neue Commits anzeigen:

```bash
git log HEAD..origin/main --oneline
```

### Änderungen übernehmen

```bash
git pull
```

Holt die Änderungen von GitHub und integriert sie in den aktuellen Branch.

Eigene ungespeicherte Änderungen vorher committen oder zwischenlagern.

### Änderungen vorübergehend zwischenlagern

```bash
git stash
git stash list
git stash pop
```

- `stash`: Änderungen vorübergehend speichern.
- `stash list`: Gespeicherte Änderungen anzeigen.
- `stash pop`: Änderungen wiederherstellen und aus dem Stash entfernen.

## 5. Rebase und Konflikte lösen

### Eigenen Branch auf den aktuellen Stand bringen

```bash
git fetch origin
git rebase origin/main
```

Damit werden die eigenen Commits auf den aktuellen Stand von `main` gesetzt.

### Rebase-Konflikt lösen

1. Git zeigt an, welche Datei einen Konflikt enthält.
2. Die betroffene Datei öffnen.
3. Entscheiden, welche Inhalte übernommen werden sollen.
4. Konfliktmarkierungen (`<<<<<<<`, `=======`, `>>>>>>>`) vollständig entfernen.
5. Datei speichern.

Anschließend:

```bash
git add <datei>
git rebase --continue
```

Bei mehreren Konflikten die Schritte wiederholen, bis der Rebase abgeschlossen ist.

Danach:

```bash
git push --force-with-lease -u origin <branch>
```

### Rebase abbrechen

Wenn du nicht weiterkommst oder die falsche Entscheidung getroffen hast:

```bash
git rebase --abort
```

Damit wird der Zustand vor Beginn des Rebase wiederhergestellt.

**Wichtig:** Konflikte werden gemäß Team-Workflow im eigenen Feature-Branch gelöst, niemals durch direkte Änderungen auf `main`.

## 6. Änderungen rückgängig machen

| Situation | Befehl |
|---|---|
| Datei aus dem Staging entfernen | `git restore --staged <datei>` |
| Lokale Dateiänderungen verwerfen | `git restore <datei>` |
| Letzten lokalen Commit zurücknehmen, Änderungen behalten | `git reset --soft HEAD~1` |
| Änderungen zwischenlagern | `git stash` |
| Zwischenlagerung wiederherstellen | `git stash pop` |
| Rebase abbrechen | `git rebase --abort` |

**Achtung:** `git restore <datei>` verwirft die lokalen Änderungen an dieser Datei unwiderruflich.

`git reset --soft HEAD~1` nur verwenden, wenn der Commit noch nicht gepusht wurde.

## 7. Branches verwalten und aufräumen

### Branches anzeigen

```bash
git branch                  # Lokale Branches anzeigen
git branch -r               # Remote-Branches anzeigen
git branch -vv              # Branches mit Remote-Verbindung
git branch --show-current   # Aktuellen Branch anzeigen
```

### Zu einem Branch wechseln

```bash
git switch <branch>
```

Einen von einer anderen Person erstellten Branch lokal aufrufen:

```bash
git fetch origin
git switch <branch>
```

### Nach einem Merge aufräumen

```bash
git switch main
git pull
git branch -d <branch>
git fetch --prune
```

### Branch löschen, der nicht gemergt wurde

```bash
git switch main
git branch -D <branch>
```

**Achtung:** `-D` erzwingt das Löschen. Nicht gemergte Änderungen können dabei verloren gehen.

Remote-Branch löschen:

```bash
git push origin --delete <branch>
```

## 8. Fehlermeldungen und Lösungen

| Fehlermeldung | Ursache und Lösung |
|---|---|
| `fatal: not a git repository` | Falscher Ordner. Mit `pwd` und `ls -a` den Repository-Ordner suchen. |
| `command not found: git` | Git installieren und Terminal neu starten. |
| `Author identity unknown` | Name und HTW-E-Mail konfigurieren (siehe Abschnitt 9). |
| `Permission denied` / `403` | GitHub-Einladung prüfen und Write-Rechte kontrollieren. |
| `has no upstream branch` | Ersten Push mit `git push -u origin <branch>` durchführen. |
| `rejected ... non-fast-forward` | `git fetch origin`, anschließend `git rebase origin/main` und erneut pushen. |
| `CONFLICT ...` | Rebase-Konflikt lösen (siehe Abschnitt 5). |
| `pathspec did not match any files` | Dateipfad oder aktuellen Ordner mit `pwd` und `git status` prüfen. |
| `push declined due to email privacy restrictions` | HTW-E-Mail in der Git-Konfiguration und im GitHub-Konto prüfen. |
| `Please tell me who you are` | Name und E-Mail für das Repository einstellen. |
| `force-with-lease` wird abgelehnt | Erneut `git fetch origin` und `git rebase origin/main` ausführen. |

### GitHub zeigt einen Check nicht an

- Prüfen, ob die Workflow-Datei unter `.github/workflows/` liegt.
- Im Repository den Reiter Actions öffnen.
- Prüfen, ob der Workflow aktiviert ist.

## 9. Repository einrichten und navigieren

### Ordnernavigation

```bash
pwd                  # Aktuellen Ordner anzeigen
ls                   # Ordnerinhalt anzeigen
ls -a                # Auch versteckte Dateien anzeigen
cd <ordner>          # In einen Ordner wechseln
cd ..                # Eine Ebene nach oben
cd ../..             # Zwei Ebenen nach oben
cd ~                 # Home-Verzeichnis öffnen
cd -                 # Zum vorherigen Ordner zurückkehren
```

### Repository klonen

Nur beim ersten Herunterladen:

```bash
cd ~/Documents
git clone https://github.com/<organisation>/<repo>.git
cd <repo>
```

### Name und E-Mail einstellen

Einmal pro Repository:

```bash
git config user.name "Vorname Nachname"
git config user.email "vorname.nachname@student.htw-berlin.de"
```

Kontrolle:

```bash
git config user.name
git config user.email
git remote -v
```

Die HTW-E-Mail muss zusätzlich im GitHub-Konto hinterlegt und bestätigt sein.

### Versehentlich auf main committet

Wenn der Commit noch nicht gepusht wurde, kann er auf den richtigen Branch übertragen werden:

```bash
git log --oneline -5
git switch <issue-branch>
git cherry-pick <commit-id>
```

Anschließend den lokalen `main` nach Rücksprache bzw. gemäß Team-Workflow wiederherstellen. Nicht eigenständig einen bereits gepushten Commit auf `main` zurücksetzen.

## 10. .gitignore und Sonderfälle

### .gitignore anzeigen

```bash
cat .gitignore
```

Typische Einträge:

```gitignore
.idea/
*.iml
.vscode/
.DS_Store
target/
build/
node_modules/
```

### Bereits getrackte Dateien aus Git entfernen

Wenn beispielsweise `.idea/` bereits im Repository liegt:

```bash
git rm -r --cached .idea
```

Die Dateien bleiben lokal erhalten, werden aber aus der Git-Verfolgung entfernt.

### Dateien verschieben oder löschen

```bash
git mv <alter-pfad> <neuer-pfad>
git rm <datei>
```

Danach Änderungen wie gewohnt vormerken und committen.

---

**Weitere Informationen:** Verbindliche Regeln zu Branches, Commit-Nachrichten, Rebase, Pull Requests und Reviews stehen im [Git- und GitHub-Workflow](https://github.com/fiw-studienplaner-team1/Orga/wiki/Git-und-GitHub-Workflow).
