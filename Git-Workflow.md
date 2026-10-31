> Stand: 31.10.2026 · verantwortlich: Kassandra · beschlossen am 15.10.2026

# Git-Workflow

Unsere Regeln für Branches, Commits und Pull Requests. Änderungen nur nach Teambeschluss.

Zum Üben gibt es die [Git-Übung](https://github.com/fiw-studienplaner-team1/Orga/wiki/Git-Uebung).

🆕 Grundlage sind die verbindlichen Anforderungen zu git/GitHub Project Boards in Moodle sowie die SWE2-Seiten [Git](https://freiheit.f4.htw-berlin.de/swe2/git/) und [Best Practices Git](https://freiheit.f4.htw-berlin.de/swe2/bestpracticesgit/).

## Unsere Grundregel

Nie direkt auf main arbeiten oder committen!!
🆕 Direkte Commits auf main sind nicht erlaubt, main nur über Pull Requests ändern. In GitHub sollte main dafür geschützt sein (Branch protection: nur Pull Requests).

✏️ ~~Immer: pull → Branch → Commit → Push → Pull Request → Review → Merge~~
✏️ Immer: Issue → Branch aus dem Issue erzeugen → Commits → `git fetch` + `git rebase origin/main` → Push → Pull Request → Review → Merge

## Die wichtigsten Begriffe

| Begriff | Bedeutung |
|---|---|
| Repository (Repo) | Ein Projektordner, dessen Änderungen Git speichert. Liegt auf GitHub und als Kopie auf deinem Laptop. |
| Clone | Das Repo von GitHub zum ersten Mal auf den eigenen Laptop herunterladen. |
| Branch | Eine eigene Arbeitskopie. Du arbeitest auf deinem Branch, ohne main zu verändern. |
| Commit | Ein gespeicherter Zwischenstand mit einer kurzen Beschreibung, was geändert wurde. |
| Push | Deine Commits vom Laptop auf GitHub hochladen. |
| ✏️ Pull | Die neuesten Änderungen der anderen von GitHub herunterladen **und in den aktuellen Branch mergen (= fetch + merge)**. |
| 🆕 Fetch | Neueste Änderungen von GitHub herunterladen, ohne einen lokalen Branch zu verändern. |
| 🆕 Rebase | Die Commits deines Branches werden neu auf den aktuellen Stand von main aufgesetzt (neue Commit-IDs). Die Historie bleibt linear, es entsteht kein Merge-Commit. |
| Pull Request (PR) | Auf GitHub die Bitte: „Bitte prüft meine Änderung und übernehmt sie in main." |
| Merge | Einen Branch in main übernehmen. |
| 🆕 Fast-Forward-Merge | Merge ohne Merge-Commit und ohne Konflikte. Möglich, wenn main seit der Abzweigung des Branches keine neuen Commits bekommen hat (z. B. nach einem Rebase). |
| Merge-Konflikt | Zwei Personen haben dieselbe Zeile unterschiedlich geändert. Git weiß nicht, welche Version gilt, und fragt nach. |
| 🆕 Issue / User Story / Task | Issue = Eintrag im Board. User Story (`US:`) = Anforderung mit Akzeptanzkriterien. Task (`T:`) = Sub-Issue einer User Story. |

## 🆕 Repos und Project Board (Rahmen)

- Pro Team gibt es genau ein GitHub Project (V2) und je ein Repo für Frontend und Backend (bei uns zusätzlich Orga). Die Dozierenden haben Zugriff auf alle Repos und das Project.
- Links, GitHub-Handles und E-Mail-Adressen aller Teammitglieder gehen im 1. Sprint möglichst früh an die Dozierenden.

## Name und E-Mail einrichten (in jedem Repo)

Commits müssen mit deinem echten Namen und der HTW-E-Mail gemacht werden, sonst werden sie nicht zugeordnet.
🆕 Alle Commits entstehen mit der eigenen GitHub-Identität. `user.name` und `user.email` müssen auf allen Rechnern, die du benutzt, gleich konfiguriert sein.

Wir stellen das pro Repo ein (ohne --global), damit die HTW-E-Mail nicht auch für private Projekte gilt. Das heißt: nach jedem git clone einmal im Ordner des Repos ausführen:

```
cd <repo-ordner>
git config user.name "Vorname Nachname"
git config user.email "vorname.nachname@student.htw-berlin.de"

# Kontrolle (muss die HTW-E-Mail anzeigen):
git config user.email
```

Das gilt für jedes Repo einzeln: backend, frontend, Orga, git-uebung.

> [!WARNING]
> Wer das in einem Repo vergisst, committet dort mit der globalen (privaten) E-Mail, und der Commit zählt nicht. Vor dem ersten Commit in einem neuen Repo also immer git config user.email prüfen.

Die E-Mail muss außerdem in deinem GitHub-Konto hinterlegt sein: GitHub → Settings → Emails → Add email. Sonst zählt der Commit auf GitHub nicht für dich.

## 🆕 User Stories, Tasks und Board

**Titel und Hierarchie**

| Ebene | Titelmuster | Hierarchie |
|---|---|---|
| Epic | `E: …` (optional, für die Dozierenden nicht relevant) | oberstes Issue |
| User Story | `US: …` | oberstes Issue oder Kind eines Epic |
| Task | `T: …` | Sub-Issue genau einer User Story, optional |

- US-Titel: kurze Beschreibung der Funktion, z. B. „Registrierungsformular erstellen". Das „Als … möchte ich …" gehört in die Beschreibung. Task-Titel: die konkrete Aufgabe.
- Die Präfixe unterscheiden nur die Arbeitstypen, die Hierarchie entsteht über Parent/Sub-Issue. Keine eigenen Nummern wie „US 1.2" oder „T3".
- Epics und Tasks beginnen nicht mit `US`. Tasks gehören direkt unter eine User Story, keine weitere Verschachtelung.
- Maximal 10 Tasks pro User Story. Bei mehr Arbeit Tasks zusammenfassen oder die Story schneiden.
- Betrifft eine Story Backend und Frontend, wird sie einem der beiden Repos zugewiesen. Die Aufteilung läuft über Tasks.

**Pflege**

- Jede User Story hat klare, möglichst messbare Akzeptanzkriterien.
- Jede User Story bekommt einen **Estimate** (XS–XXL oder Fibonacci 1, 2, 3, 5, 8, 13 = Story Points).
- Jede geplante User Story wird selbst der passenden **Iteration** zugeordnet („Iteration 1", „Iteration 2", …). Nicht darauf verlassen, dass sie von einem Epic geerbt wird, und ganze Stories zuordnen, nicht nur Tasks.
- Jede Person weist sich Aufgaben selbst zu (Assignee in der GitHub-UI), unter Berücksichtigung der gemeinsamen Priorisierung.

**Lanes**

- In Arbeit → Lane **In Progress** (verschiebt die verantwortliche Person).
- Aus unserer Sicht erfüllt (Definition of Done) → Lane **Review / In Review**. Diese Issues stellen wir im Sprint Review vor.
- **Done** wird eine Story erst im Sprint Review gemeinsam mit den Dozierenden, wenn wir die Akzeptanzkriterien nachweisen. Nicht selbst nach Done verschieben.
- Tipp: Das Board kann so konfiguriert werden, dass ein geschlossenes Issue automatisch nach Review wandert.
- Eine User Story schließt sich **nicht** automatisch, wenn alle Tasks geschlossen sind.
- Entscheidungen, Reviews und gegenseitige Unterstützung dokumentieren wir in Issues, PRs, Discussions oder im Wiki.

## Branch-Namen

Ein Branch ist eine eigene Kopie des Codes, in der du an einer Aufgabe arbeitest, ohne die Hauptversion (main) zu verändern. Wenn du fertig bist, wird dein Branch in main zusammengeführt (gemergt).

✏️ ~~Die Namensregel zeigt sofort, wofür ein Branch da ist. Die Nummer verknüpft ihn mit der User Story auf dem Board.~~
✏️ ~~B/F/O-US-<nr>/<typ>-<kurzbeschreibung> (B = Backend, F = Frontend, O = Orga; typ = feature, bug oder test), z. B. B/F/O-US-12/feature-login~~

✏️ **Neue Regel: Branches werden immer direkt aus dem Issue erzeugt, und der Name wird nicht geändert.**

- Branches gibt es für User Stories oder Tasks.
- Erzeugen: Issue öffnen → rechts unter **Development** → **Create a branch** (oder der entsprechende Button im Project Board).
- GitHub setzt den Namen aus Issue-Nummer und Titel zusammen, z. B. `34-registrierungsformular-erstellen`. **Nicht anpassen.**
- Vorteil: Issue und Branch sind verlinkt. Wird der PR gemergt, schließt sich das Issue automatisch.
- Danach lokal:

```
git fetch origin
git switch 34-registrierungsformular-erstellen
```

## Commit-Nachrichten

Ein Commit ist ein gespeicherter Zwischenstand deiner Arbeit mit einer kurzen Nachricht, was du geändert hast. Jede Nachricht beginnt mit einem Typ, damit der Verlauf gut lesbar ist.

| Typ | Bedeutung |
|---|---|
| feat: | neue Funktion |
| fix: | Fehler behoben |
| test: | Tests hinzugefügt oder geändert |
| docs: | Dokumentation / README |
| refactor: | Code aufgeräumt, ohne dass sich das Verhalten ändert (kein neues Feature, kein Bugfix) |
| 🆕 chore: | keine Änderung an src- oder test-Dateien, z. B. Abhängigkeiten ergänzen, .gitignore anpassen |
| 🆕 ops: | Infrastruktur, z. B. Deployment oder Testdatensätze |
| 🆕 style: | Code-Formatierung oder Frontend-Style |

Unsere Regel:

`<typ>: <was wurde gemacht> (<task-nr>)`

Beispiel: feat: Login-Formular hinzugefügt (34)

- Die Task-Nummer schreiben wir ohne #.
- Die Qualität der Commits fließt in die Note ein.
- 🆕 Die Beschreibung enthält ein Verb und sagt besser, **warum** etwas geändert wurde, als **wie**.
- 🆕 Commits sind klein genug, um den Fortschritt nachzuvollziehen, und nur auf **lauffähigen** Ständen (z. B. nach einer Änderung an der pom.xml erst committen, wenn das Projekt wieder startet).
- 🆕 Ausführlichere Nachricht: `git commit` ohne `-m` (Betreff, Leerzeile, Text). Die Dozierenden bevorzugen Commits im Terminal, die IDE geht aber auch.
- 🆕 `git commit --amend` ersetzt den letzten Commit (z. B. Datei vergessen). Nur **vor** dem Push verwenden.

> [!IMPORTANT]
> mit # wäre es besser. Wenn in der Commit-Nachricht (#34) steht, verknüpft GitHub den Commit mit Issue 34: Nach dem Push taucht er im Verlauf des Issues auf, und in der Commit-Ansicht ist die Nummer klickbar. Ohne # ist die 34 nur Text. Einen Haken gibt es aber: Issue-Nummern gelten pro Repo. #34 in einem Commit im backend-Repo verweist immer auf backend#34. Bei euch liegen Issues in backend, frontend und Orga, und jedes Repo zählt ab 1. Liegt der Task in einem anderen Repo als der Code, verlinkt #34 also das falsche Issue. Das ist schlimmer als gar kein Link. In dem Fall bräuchte man die volle Schreibweise, also fiw-studienplaner-team1/Orga#34. Solange Code-Tasks im selben Repo liegen wie der Code (Backend-Tasks in backend, Frontend-Tasks in frontend), funktioniert (#34) aber problemlos. Zwei Kleinigkeiten: Nur #34 verknüpft. Das Issue geschlossen wird erst durch Schlüsselwörter wie Closes #34. Das wollt ihr laut eurer Regel aber im PR haben, nicht im Commit, und das passt so. Wer einen Commit nachträglich ändert (amend/rebase) und erneut pusht, erzeugt einen zweiten Verweis im Issue-Verlauf. Das ist nur etwas Rauschen, kein echtes Problem.

## Sprache im Code und in Commits

| Wo | Sprache |
|---|---|
| Code (Variablen, Methoden, Klassen) | Englisch |
| Commit-Nachrichten | Deutsch |

Hauptsache: alle machen es gleich.

## 🆕 Branch vor dem PR aktualisieren (Rebase)

Bevor ein Branch gepusht und als PR eingereicht wird, bringen wir ihn auf den aktuellen Stand von main. So bleibt die Historie linear, Konflikte löst du in deinem eigenen Branch, und der Merge nach main wird ein Fast-Forward-Merge.

1. Auf deinem Branch arbeiten und committen.
2. `git fetch` (aktualisiert `origin/main` lokal).
3. Auf deinem Branch **nicht** direkt `git push`, sondern `git rebase origin/main`.
4. Konflikte lösen (siehe „Merge-Konflikt lösen").
5. `git push --force-with-lease -u origin <branch>`, dann PR erstellen.

Hinweise:

- Ein Rebase erzeugt neue Commits. Deshalb braucht der Push `--force-with-lease`, der nur die Commits **deines Feature-Branches** überschreibt. Der Branch wird nach dem Merge ohnehin gelöscht.
- `--force-with-lease` schützt dich: Wird der Push abgelehnt, hat sich main seit deinem letzten `git fetch` verändert. Dann wieder bei Schritt 2 beginnen.
- Rebase nur auf dem eigenen Feature-Branch, nie auf main.

| Variante | Wann |
|---|---|
| Fast-Forward-Merge | main hat keine neuen Commits seit der Abzweigung. Kein Merge-Commit, keine Konflikte. |
| 3-Way-Merge | Beide Seiten haben neue Commits. Es entsteht ein Merge-Commit, Konflikte sind möglich. |
| Rebase | Legt die Commits des Feature-Branches neu auf main. Danach ist ein Fast-Forward-Merge möglich. |

## Pull Requests

Ein Pull Request (PR) ist die Anfrage, deinen Branch in main zu übernehmen. Bevor gemergt wird, schaut sich mindestens eine andere Person den Code an. So fallen Fehler früher auf, und mindestens zwei Personen kennen jedes Stück Code.

Unsere Regeln:

- Mindestens 1 Review durch eine andere Person vor dem Merge in main
- 🆕 Die Prüfung ist dokumentiert (GitHub-Review-Funktion oder Kommentare). Ohne erfolgreiche Prüfung wird nicht gemergt, der PR geht zurück.
- ✏️ ~~Wir mergen nur fertige User Stories~~ ✏️ Wir mergen nur fertige, lauffähige Tasks bzw. User Stories
- 🆕 PR-Beschreibung: kurz sagen, was gemacht wurde, bei Bedarf Testhinweise
- Im PR auf das Issue verweisen, z. B. Closes #12 (hier mit #, damit GitHub das Issue verknüpft). 🆕 Auch `Fixes #12` geht, zusätzlich ist die Verknüpfung über die Development-Seitenleiste sinnvoll.
- 🆕 Im PR sind Reviewer **und** ein Assignee (Maintainer) eingetragen. Der Assignee führt den Merge durch.
- Nach dem Merge den Branch löschen

### So geht's auf GitHub

PR erstellen

1. 🆕 Zuerst Branch rebasen und pushen (siehe „Branch vor dem PR aktualisieren").
2. Nach dem Push das Repo im Browser öffnen. Oben erscheint ein gelber Hinweis mit deinem Branch → Compare & pull request.
3. Titel und Beschreibung ausfüllen, in der Beschreibung Closes #<nr> eintragen.
4. Rechts bei Reviewers auf das Zahnrad klicken und eine andere Person auswählen. 🆕 Bei Assignees die Person eintragen, die mergt.
5. Create pull request klicken.

PR reviewen

1. Reiter Pull requests → den PR öffnen, bei dem du als Reviewer eingetragen bist.
2. Reiter Files changed → Änderungen ansehen. Auf eine Zeile klicken, um einen Kommentar zu schreiben.
3. Oben rechts Review changes → Approve (oder Request changes) → Submit review.

PR mergen

1. Sobald der PR freigegeben ist: unten Merge pull request → Confirm merge. 🆕 (durch den Assignee)
2. Danach Delete branch.
3. Lokal aktualisieren: git switch main → git pull.

## Code-Freeze vor Reviews

Kurz vor einem Review kommt nichts Neues mehr auf main. So zeigen wir im Review nichts, was in letzter Minute kaputtgegangen ist.

Unsere Regel: Ab Mittwoch, 18 Uhr vor jedem Review nichts mehr auf main.

## Die wichtigsten Befehle

| Befehl | Was er macht |
|---|---|
| git clone <url> | Repo zum ersten Mal herunterladen |
| ✏️ git pull | Neueste Änderungen holen und in den aktuellen Branch mergen (auf main nach jedem Merge) |
| 🆕 git fetch | Alle Änderungen vom Remote holen, ohne lokale Branches zu ändern (immer vor dem Rebase) |
| ✏️ ~~git switch -c B-US-12/feature-login~~ | ✏️ Branch kommt aus dem Issue (siehe „Branch-Namen"). Lokal dorthin wechseln: `git fetch origin`, dann `git switch <branch>` |
| git switch <branch> | Zu einem bestehenden Branch wechseln |
| git branch | Zeigt, auf welchem Branch du bist |
| git status | Zeigt, was geändert ist |
| git add <datei> | Änderung vormerken |
| git commit -m "feat: … (34)" | Zwischenstand speichern |
| 🆕 git commit --amend | Letzten Commit ersetzen (nur vor dem Push) |
| ✏️ ~~git merge main~~ | ✏️ **git rebase origin/main** — Branch auf den aktuellen Stand von main bringen |
| 🆕 git rebase --continue | Rebase nach einem gelösten Konflikt fortsetzen |
| ✏️ git push -u origin <branch> | Branch das erste Mal hochladen. `-u` merkt sich das Ziel, danach reicht `git push` bzw. `git pull`. ✏️ Nach einem Rebase: `git push --force-with-lease -u origin <branch>` |
| 🆕 git restore --staged <datei> | Datei aus dem Staging nehmen |
| 🆕 git restore <datei> | Lokale Änderungen an der Datei verwerfen (nicht rückgängig zu machen!) |
| 🆕 git stash | Geänderte Dateien vorübergehend beiseitelegen |
| git log --oneline | Liste der letzten Commits anzeigen. 🆕 `git log --graph` zeigt Branches und Merges |

Ohne Befehle: Alle IDEs können Git auch über Menüs:

- IntelliJ: Fenster Commit (Alt + 0 bzw. Cmd + 0), Datei anhaken (= git add), Nachricht eingeben, Commit and Push
- Eclipse: Window → Show View → Git Staging, Datei nach „Staged Changes" ziehen, Nachricht eingeben, Commit and Push
- VS Code: Quellcodeverwaltung (Strg + Umschalt + G), bei der Datei auf + klicken, Nachricht eingeben, Commit, dann Publish Branch bzw. Sync

## Merge-Konflikt lösen

✏️ Konflikte lösen wir in **unserem Feature-Branch** beim Rebase, nicht in main.

1. ✏️ `git fetch`
2. ✏️ `git switch <dein-branch>` → `git rebase origin/main`
3. Git meldet CONFLICT in <datei>. In der Datei steht dann z. B.:

```
<<<<<<< HEAD
Version aus main
=======
deine Version
>>>>>>> dein Commit
```

   ✏️ Achtung: ~~Oben (HEAD) steht deine Version, unten die aus main.~~ Beim Rebase ist es **vertauscht**: Oben (HEAD) steht der Stand aus main, unten dein Commit.
4. Den Text von Hand so ändern, wie er sein soll, oder das Merge-Werkzeug der IDE nutzen (IntelliJ: Git → Resolve Conflicts · Eclipse: Team → Merge Tool · VS Code: Accept Current / Incoming / Both bzw. Resolve in Merge Editor)
5. Alle <<<<<<<, =======, >>>>>>> müssen weg sein
6. ✏️ ~~git add <datei> → git commit → git push~~ ✏️ `git add <datei>` → `git rebase --continue`. Wiederholen, bis alle Commits angewendet sind. Danach `git push --force-with-lease -u origin <branch>`

Weniger Konflikte gibt es, wenn man:

- vor dem Arbeiten immer git pull macht
- Branches klein und kurz hält
- 🆕 regelmäßig `git fetch` + `git rebase origin/main` macht
- vor dem Mergen im PR nachschaut, ob GitHub einen Konflikt anzeigt

## 🆕 .gitignore

- Generierte Dateien (z. B. `.class`, `target/`, `node_modules`, `.idea`) kommen **nie** ins Repo. Sie führen zu Konflikten, die man nicht lösen kann.
- Spring Initializr und Angular CLI erzeugen eine sinnvolle `.gitignore` schon mit. Sonst z. B. über [gitignore.io](https://www.toptal.com/developers/gitignore/) generieren.
- Vor jedem Commit mit `git status` prüfen, was committet wird. Aus Versehen hinzugefügt? In die `.gitignore` eintragen und mit `git rm --cached <datei>` aus dem Repo nehmen.

## Wenn etwas nicht klappt

| Fehlermeldung | Lösung |
|---|---|
| git wird nicht erkannt / command not found | Git installieren (git-scm.com) und Terminal bzw. IDE komplett neu starten. |
| Author identity unknown | Name und E-Mail für dieses Repo einstellen, siehe Name und E-Mail einrichten. |
| Permission denied / 403 / Repository not found | Einladung in die Organisation noch nicht angenommen oder keine Write-Rechte. |
| ✏️ rejected … (fetch first) / non-fast-forward | Auf GitHub gibt es neuere Änderungen. ✏️ ~~Erst git pull, dann wieder git push.~~ ✏️ Erst `git fetch` + `git rebase origin/main`, dann `git push --force-with-lease`. (Auf main/ohne Rebase: `git pull`, dann `git push`.) |
| 🆕 `git push --force-with-lease` wird abgelehnt | main hat sich seit deinem letzten `git fetch` geändert. Nochmal `git fetch` + `git rebase origin/main`, dann erneut pushen. |
| ✏️ Aus Versehen auf main committet | `git switch -c <branch-name>` legt einen Branch mit deinem Commit an. Dann diesen Branch pushen. ✏️ Im PR mit `Closes #<nr>` auf das Issue verweisen, da der Branch nicht aus dem Issue stammt. |
| 🆕 Datei vergessen / Commit-Nachricht falsch (noch nicht gepusht) | `git add <datei>`, dann `git commit --amend`. Nach dem Push nicht mehr verwenden. |
| 🆕 Datei versehentlich gestaged | `git restore --staged <datei>` |
| Commit zählt auf GitHub nicht für mich | Im Repo git config user.email prüfen: Steht dort nicht die HTW-E-Mail, wurde sie für dieses Repo nicht eingestellt. Steht sie dort, ist sie nicht im GitHub-Konto hinterlegt: GitHub → Settings → Emails → Add email. |
| Im Terminal hängt ein Texteditor mit vielen ~ (vim) | Esc drücken, dann :wq tippen und Enter. Passiert, wenn bei git commit das -m fehlt. 🆕 Zum Schreiben mit `i` in den Insert-Modus, dann Esc und `:wq`. |

## Offene Fragen

- ✏️ ~~Wofür steht das B im Branch-Namen (Backend)? Wie heißen Frontend-Branches, z. B. F-US-…?~~ Erledigt: Branch-Namen kommen aus dem Issue, das Präfix entfällt.
- ✏️ Werden Commits beim Merge zusammengefasst („squash")? Davon hängt ab, wie wichtig die einzelnen Commit-Nachrichten sind. 🆕 SWE2 empfiehlt dagegen eine lineare Historie (Rebase vor dem PR, Fast-Forward-Merge). Welche Merge-Methode wählen wir im PR? → Klären, sobald die ersten Stories fertig sind.
- Ob wir nicht doch die Nummern mit # schreiben um die Issues direkt zu verlinken
- 🆕 Rebase statt `git merge main` in den Feature-Branch: Teambeschluss nötig.
- 🆕 Ist main in allen Repos (backend, frontend, Orga) geschützt (nur Pull Requests)?
---
 
Siehe auch: [[Definition of Done]] · [[Team-Vereinbarungen]] · [[Git-Übung]]
