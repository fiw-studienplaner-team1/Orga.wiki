> Stand: 16.10.2026 · verantwortlich: Anna · beschlossen am 15.10.2026
 
 
Unsere Regeln für Branches, Commits und Pull Requests. Änderungen nur nach Teambeschluss.
 
Zum Üben gibt es die [[Git-Übung]].
 
---
 
## Unsere Grundregel
Nie direkt auf `main` arbeiten oder committen!! <br>
Immer: **pull → Branch → Commit → Push → Pull Request → Review → Merge**
 
---
 
## Die wichtigsten Begriffe
| Begriff | Bedeutung |
|---|---|
| Repository (Repo) | Ein Projektordner, dessen Änderungen Git speichert. Liegt auf GitHub und als Kopie auf deinem Laptop. |
| Clone | Das Repo von GitHub zum ersten Mal auf den eigenen Laptop herunterladen. |
| Branch | Eine eigene Arbeitskopie. Du arbeitest auf deinem Branch, ohne `main` zu verändern. |
| Commit | Ein gespeicherter Zwischenstand mit einer kurzen Beschreibung, was geändert wurde. |
| Push | Deine Commits vom Laptop auf GitHub hochladen. |
| Pull | Die neuesten Änderungen der anderen von GitHub herunterladen. |
| Pull Request (PR) | Auf GitHub die Bitte: „Bitte prüft meine Änderung und übernehmt sie in `main`.“ |
| Merge | Einen Branch in `main` übernehmen. |
| Merge-Konflikt | Zwei Personen haben dieselbe Zeile unterschiedlich geändert. Git weiß nicht, welche Version gilt, und fragt nach. |
 
---
 
## Name und E-Mail einrichten (in jedem Repo)
Commits müssen mit deinem **echten Namen** und der **HTW-E-Mail** gemacht werden, sonst werden sie nicht zugeordnet.
 
Wir stellen das **pro Repo** ein (ohne `--global`), damit die HTW-E-Mail nicht auch für private Projekte gilt. Das heißt: **nach jedem `git clone`** einmal im Ordner des Repos ausführen:
```
cd <repo-ordner>
git config user.name "Vorname Nachname"
git config user.email "vorname.nachname@student.htw-berlin.de"
 
# Kontrolle (muss die HTW-E-Mail anzeigen):
git config user.email
```
 
Das gilt für jedes Repo einzeln: backend, frontend, Orga, git-uebung.
 
> [!WARNING]
> Wer das in einem Repo vergisst, committet dort mit der globalen (privaten) E-Mail, und der Commit zählt nicht. Vor dem ersten Commit in einem neuen Repo also immer `git config user.email` prüfen.
 
Die E-Mail muss außerdem **in deinem GitHub-Konto hinterlegt** sein: GitHub → **Settings** → **Emails** → **Add email**. Sonst zählt der Commit auf GitHub nicht für dich.
 
---
 
## Branch-Namen
Ein **Branch** ist eine eigene Kopie des Codes, in der du an einer Aufgabe arbeitest, ohne die Hauptversion (`main`) zu verändern. Wenn du fertig bist, wird dein Branch in `main` zusammengeführt (gemergt).
 
Die Namensregel zeigt sofort, wofür ein Branch da ist. Die Nummer verknüpft ihn mit der User Story auf dem Board.
 
**Unsere Regel:**
```
B/F/O-US-<nr>/<typ>-<kurzbeschreibung>
```
- `B oder F oder O` = Welches Repo: Backend, Frontend, Orga
- `<nr>` = Nummer der User Story (ohne `#`)
- `<typ>` = `feature`, `bug` oder `test`
- `<kurzbeschreibung>` = wenige Wörter, klein, mit Bindestrichen
**Beispiele:**
- `B/F/O-US-12/feature-login` = neue Funktion zu User Story 12, dem Login
- `B/F/O-US-27/bug-falsche-ects` = Fehlerbehebung zu User Story 27, ECTS werden falsch berechnet
- `B/F/O-US-12/test-login` = Tests zu User Story 12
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

> [!IMPORTANT]
> mit # wäre es besser. Wenn in der Commit-Nachricht (#34) steht, verknüpft GitHub den Commit mit Issue 34: Nach dem Push taucht er im Verlauf des Issues auf, und in der Commit-Ansicht ist die Nummer klickbar. Ohne # ist die 34 nur Text.
>Einen Haken gibt es aber: Issue-Nummern gelten pro Repo. #34 in einem Commit im backend-Repo verweist immer auf backend#34. Bei euch liegen Issues in backend, frontend und Orga, und jedes Repo zählt ab 1. Liegt der Task in einem anderen Repo als der Code, verlinkt #34 also das falsche Issue. Das ist schlimmer als gar kein Link. In dem Fall bräuchte man die volle Schreibweise, also fiw-studienplaner-team1/Orga#34.
>Solange Code-Tasks im selben Repo liegen wie der Code (Backend-Tasks in backend, Frontend-Tasks in frontend), funktioniert (#34) aber problemlos.
>Zwei Kleinigkeiten:
>Nur #34 verknüpft. Das Issue geschlossen wird erst durch Schlüsselwörter wie Closes #34. Das wollt ihr laut eurer Regel aber im PR haben, nicht im Commit, und das passt so.
Wer einen Commit nachträglich ändert (amend/rebase) und erneut pusht, erzeugt einen zweiten Verweis im Issue-Verlauf. Das ist nur etwas Rauschen, kein echtes Problem.
 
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
### So geht's auf GitHub
 
**PR erstellen**
1. Nach dem Push das Repo im Browser öffnen. Oben erscheint ein gelber Hinweis mit deinem Branch → **Compare & pull request**.
2. Titel und Beschreibung ausfüllen, in der Beschreibung `Closes #<nr>` eintragen.
3. Rechts bei **Reviewers** auf das Zahnrad klicken und eine andere Person auswählen.
4. **Create pull request** klicken.
**PR reviewen**
1. Reiter **Pull requests** → den PR öffnen, bei dem du als Reviewer eingetragen bist.
2. Reiter **Files changed** → Änderungen ansehen. Auf eine Zeile klicken, um einen Kommentar zu schreiben.
3. Oben rechts **Review changes** → **Approve** (oder **Request changes**) → **Submit review**.
**PR mergen**
1. Sobald der PR freigegeben ist: unten **Merge pull request** → **Confirm merge**.
2. Danach **Delete branch**.
3. Lokal aktualisieren: `git switch main` → `git pull`.
---
 
## Code-Freeze vor Reviews
Kurz vor einem Review kommt nichts Neues mehr auf `main`. So zeigen wir im Review nichts, was in letzter Minute kaputtgegangen ist.
 
**Unsere Regel:** Ab **Mittwoch, 18 Uhr** vor jedem Review nichts mehr auf `main`.
 
---
 
## Die wichtigsten Befehle
| Befehl | Was er macht |
|---|---|
| `git clone <url>` | Repo zum ersten Mal herunterladen |
| `git pull` | Neueste Änderungen holen (immer zuerst!) |
| `git switch -c B-US-12/feature-login` | Neuen Branch anlegen und dorthin wechseln |
| `git switch <branch>` | Zu einem bestehenden Branch wechseln |
| `git branch` | Zeigt, auf welchem Branch du bist |
| `git status` | Zeigt, was geändert ist |
| `git add <datei>` | Änderung vormerken |
| `git commit -m "feat: … (34)"` | Zwischenstand speichern |
| `git push -u origin B-US-12/feature-login` | Branch das erste Mal hochladen (danach reicht `git push`) |
| `git merge main` | Stand von main in den eigenen Branch holen |
| `git log --oneline` | Liste der letzten Commits anzeigen |
 
**Ohne Befehle:** Alle IDEs können Git auch über Menüs:
- **IntelliJ:** Fenster **Commit** (Alt + 0 bzw. Cmd + 0), Datei anhaken (= `git add`), Nachricht eingeben, **Commit and Push**
- **Eclipse:** **Window → Show View → Git Staging**, Datei nach „Staged Changes“ ziehen, Nachricht eingeben, **Commit and Push**
- **VS Code:** **Quellcodeverwaltung** (Strg + Umschalt + G), bei der Datei auf **+** klicken, Nachricht eingeben, **Commit**, dann **Publish Branch** bzw. **Sync**
---
 
## Merge-Konflikt lösen
1. `git switch main` → `git pull`
2. `git switch <dein-branch>` → `git merge main`
3. Git meldet `CONFLICT in <datei>`. In der Datei steht dann z. B.:
```
   <<<<<<< HEAD
   deine Version
   =======
   Version aus main
   >>>>>>> main
```
   Oben (`HEAD`) steht deine Version, unten die aus `main`.
4. Den Text von Hand so ändern, wie er sein soll, oder das Merge-Werkzeug der IDE nutzen (IntelliJ: **Git → Resolve Conflicts** · Eclipse: **Team → Merge Tool** · VS Code: **Accept Current / Incoming / Both**)
5. Alle `<<<<<<<`, `=======`, `>>>>>>>` müssen weg sein
6. `git add <datei>` → `git commit` → `git push`
 
**Weniger Konflikte gibt es, wenn man:**
- vor dem Arbeiten immer `git pull` macht
- Branches klein und kurz hält
- vor dem Mergen im PR nachschaut, ob GitHub einen Konflikt anzeigt
---
 
## Wenn etwas nicht klappt
| Fehlermeldung | Lösung |
|---|---|
| `git` wird nicht erkannt / command not found | Git installieren (git-scm.com) und Terminal bzw. IDE komplett neu starten. |
| Author identity unknown | Name und E-Mail für dieses Repo einstellen, siehe [Name und E-Mail einrichten](#name-und-e-mail-einrichten-in-jedem-repo). |
| Permission denied / 403 / Repository not found | Einladung in die Organisation noch nicht angenommen oder keine Write-Rechte. |
| rejected … (fetch first) / non-fast-forward | Auf GitHub gibt es neuere Änderungen. Erst `git pull`, dann wieder `git push`. |
| Aus Versehen auf main committet | `git switch -c <branch-name>` legt einen Branch mit deinem Commit an. Dann diesen Branch pushen. |
| Commit zählt auf GitHub nicht für mich | Im Repo `git config user.email` prüfen: Steht dort nicht die HTW-E-Mail, wurde sie für dieses Repo nicht eingestellt. Steht sie dort, ist sie nicht im GitHub-Konto hinterlegt: GitHub → Settings → Emails → Add email. |
| Im Terminal hängt ein Texteditor mit vielen `~` (vim) | `Esc` drücken, dann `:wq` tippen und Enter. Passiert, wenn bei `git commit` das `-m` fehlt. |
 
---
 
## Offene Fragen
- Wofür steht das **B** im Branch-Namen (Backend)? Wie heißen Frontend-Branches, z. B. `F-US-…`?
- Werden Commits beim Merge zusammengefasst („squash“)? Davon hängt ab, wie wichtig die einzelnen Commit-Nachrichten sind. → Klären, sobald die ersten Stories fertig sind.
- Ob wir nicht doch die Nummern mit # schreiben um die Issues direkt zu verlinken
---
 
Siehe auch: [[Definition of Done]] · [[Team-Vereinbarungen]] · [[Git-Übung]]
