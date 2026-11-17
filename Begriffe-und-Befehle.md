# Begriffe und Befehle
 
## Warum?
 
Zum Nachschlagen: die wichtigsten Git-Begriffe und -Befehle auf einer Seite. Wie alles zusammenhängt, steht in der Übersicht [[Git-Workflow]].
 
---
 
## Die wichtigsten Begriffe
 
| Begriff | Bedeutung |
|---|---|
| Repository (Repo) | Ein Projektordner, dessen Änderungen Git speichert. Liegt auf GitHub und als Kopie auf deinem Laptop. |
| Clone | Das Repo von GitHub zum ersten Mal auf den eigenen Laptop herunterladen. |
| Branch | Eine eigene Arbeitskopie. Du arbeitest auf deinem Branch, ohne main zu verändern. |
| Adden | Dateien für den nächsten Commit vormerken (`git add`). Nur was geadded ist, landet im Commit. |
| Commit | Ein gespeicherter Zwischenstand mit einer kurzen Beschreibung, was geändert wurde. |
| Push | Deine Commits vom Laptop auf GitHub hochladen. |
| Pull | Die neuesten Änderungen der anderen von GitHub herunterladen **und in den aktuellen Branch mergen (= fetch + merge)**. |
| Fetch | Neueste Änderungen von GitHub herunterladen, ohne einen lokalen Branch zu verändern. |
| Rebase | Die Commits deines Branches werden neu auf den aktuellen Stand von main aufgesetzt (neue Commit-IDs). Die Historie bleibt linear, es entsteht kein Merge-Commit. |
| Pull Request (PR) | Auf GitHub die Bitte: „Bitte prüft meine Änderung und übernehmt sie in main." |
| Reviewer | Die Person, die im PR den Code prüft und Approve oder Request changes gibt. Bei uns die Reviewerin of the week. |
| Assignee | Die Person, die für einen PR oder ein Issue zuständig ist. Im PR bei uns ebenfalls die Reviewerin of the week. |
| Merge | Einen Branch in main übernehmen. |
| Fast-Forward-Merge | Merge ohne Merge-Commit und ohne Konflikte. Möglich, wenn main seit der Abzweigung des Branches keine neuen Commits bekommen hat (z. B. nach einem Rebase). |
| Merge-Konflikt | Zwei Personen haben dieselbe Zeile unterschiedlich geändert. Git weiß nicht, welche Version gilt, und fragt nach. |
| Issue / User Story / Task | Issue = Eintrag im Board. User Story (`US:`) = Anforderung mit Akzeptanzkriterien. Task (`T:`) = Sub-Issue einer User Story. |
 
### Merge-Varianten
 
| Variante | Wann |
|---|---|
| Fast-Forward-Merge | main hat keine neuen Commits seit der Abzweigung. Kein Merge-Commit, keine Konflikte. |
| 3-Way-Merge | Beide Seiten haben neue Commits. Es entsteht ein Merge-Commit, Konflikte sind möglich. |
| Rebase | Legt die Commits des Feature-Branches neu auf main. Danach ist ein Fast-Forward-Merge möglich. |
 
---
 
## Die wichtigsten Befehle
 
| Befehl | Was er macht |
|---|---|
| `git clone <url>` | Repo zum ersten Mal herunterladen |
| `git pull` | Neueste Änderungen holen und in den aktuellen Branch mergen (auf main nach jedem Merge) |
| `git fetch origin` | Holt alle Änderungen vom Remote, ohne lokale Branches zu ändern (immer vor dem Rebase) |
| `git switch <branch>` | Lokal zu einem bestehenden Branch wechseln |
| `git branch` | Zeigt, auf welchem Branch du bist |
| `git status` | Zeigt, was geändert ist |
| `git add <datei>` | Eine Datei für den Commit vormerken |
| `git add .` | Alle Änderungen im Projekt vormerken (vorher `git status` prüfen) |
| `git commit -m "feat: …"` | Zwischenstand speichern |
| `git commit --amend` | Letzten Commit ersetzen (nur vor dem Push) |
| `git rebase origin/main` | Branch auf den aktuellen Stand von main bringen |
| `git rebase --continue` | Rebase nach einem gelösten Konflikt fortsetzen |
| `git rebase --abort` | Rebase abbrechen, alles ist wieder wie vorher |
| `git push -u origin <branch>` | Branch das erste Mal hochladen. `-u` merkt sich das Ziel, danach reicht `git push` bzw. `git pull`. |
| `git push --force-with-lease` | Push nach einem Rebase, wenn der Branch schon auf GitHub ist |
| `git restore --staged <datei>` | Datei wieder aus dem Adden herausnehmen |
| `git restore <datei>` | Lokale Änderungen an der Datei verwerfen (nicht rückgängig zu machen!) |
| `git stash` | Geänderte Dateien vorübergehend beiseitelegen |
| `git log --oneline` | Liste der letzten Commits anzeigen. `git log --graph` zeigt Branches und Merges |
 
---
 
## Ohne Befehle: Git in der IDE
 
Alle IDEs können Git auch über Menüs:
 
| IDE | Adden, committen, pushen |
|---|---|
| IntelliJ | Fenster Commit (Alt + 0 bzw. Cmd + 0), Datei anhaken (= git add), Nachricht eingeben, Commit and Push |
| Eclipse | Window → Show View → Git Staging, Datei nach „Staged Changes" ziehen, Nachricht eingeben, Commit and Push |
| VS Code | Quellcodeverwaltung (Strg + Umschalt + G), bei der Datei auf + klicken, Nachricht eingeben, Commit, dann Publish Branch bzw. Sync |
 
> [!WARNING]
> „Sync“ in VS Code macht ein `git pull` und ein `git push`. Nach einem Rebase nicht „Sync“ benutzen, sondern im Terminal `git push --force-with-lease`.
 
---
 
Typische Fehlermeldungen: [[Wenn etwas schiefgeht]]
 
Zurück zur Übersicht: [[Git-Workflow]]
 