# Wenn etwas schiefgeht
 
## Warum?
 
Hier stehen alle typischen Fehlermeldungen und Probleme an einer Stelle, sortiert nach dem Schritt, in dem sie auftreten. Ausführlicher steht es jeweils auf der verlinkten Seite.
 
Grundsätzlich gilt: Bei Unsicherheit erst fragen, dann Befehle ausprobieren. Besonders, wenn schon etwas gepusht wurde.
 
---
 
## Git einrichten
 
Details: [[Git einrichten]]
 
| Meldung / Problem | Was tun |
|---|---|
| `git` wird nicht erkannt / `command not found` | Git installieren (git-scm.com) und Terminal bzw. IDE komplett neu starten. |
| `Author identity unknown` | Name und E-Mail für dieses Repo einstellen. |
| `Permission denied` / `403` / `Repository not found` | Einladung in die Organisation noch nicht angenommen oder keine Write-Rechte. |
| Commit zählt auf GitHub nicht für mich | Im Repo `git config user.email` prüfen. Steht dort nicht die HTW-E-Mail, wurde sie für dieses Repo nicht eingestellt. Steht sie dort, ist sie nicht im GitHub-Konto hinterlegt: GitHub → Settings → Emails → Add email. |
 
---
 
## Branch anlegen
 
Details: [[Branch anlegen]]
 
| Meldung / Problem | Was tun |
|---|---|
| `fatal: invalid reference: <branch>` | Erst `git fetch origin`, dann nochmal `git switch <branch>`. Hilft das nicht: Der Branch wurde vielleicht im anderen Repo erzeugt. |
| Branch im falschen Repo erzeugt | Auf GitHub im falschen Repo unter **Branches** löschen und im Issue neu erzeugen, dabei das richtige Repo auswählen. |
| `Your local changes ... would be overwritten` | Erst committen (oder mit `git stash` beiseitelegen), dann wechseln. |
| Aus Versehen auf `main` committet (noch nicht gepusht) | Branch aus dem Issue erzeugen, `git fetch origin`, `git switch <issue-branch>`, dann den Commit mit `git cherry-pick <commit-id>` übernehmen. Danach `git switch main` und `git reset --hard origin/main`, damit main wieder sauber ist. |
| Aus Versehen auf `main` committet (schon gepusht) | Erst im Team klären. |
 
---
 
## Commits
 
Details: [[Commits]]
 
| Meldung / Problem | Was tun |
|---|---|
| Im Terminal hängt ein Texteditor mit vielen `~` (vim) | Esc drücken, dann `:wq` tippen und Enter. Passiert, wenn bei `git commit` das `-m` fehlt. Zum Schreiben mit `i` in den Insert-Modus, dann Esc und `:wq`. |
| `nothing added to commit` | Es ist noch nichts geadded. Erst `git add <datei>`, dann committen. |
| Datei versehentlich geadded | `git restore --staged <datei>` |
| Datei vergessen / Commit-Nachricht falsch (noch nicht gepusht) | `git add <datei>`, dann `git commit --amend`. Nach dem Push nicht mehr verwenden. |
| Generierte Datei aus Versehen im Repo | In die `.gitignore` eintragen und mit `git rm --cached <datei>` aus dem Repo nehmen. |
 
---
 
## Rebase
 
Details: [[Rebase-Workflow]]
 
| Meldung / Problem | Was tun |
|---|---|
| Alles durcheinander, ich will zurück | `git rebase --abort`. Damit ist alles wieder wie vor dem Rebase. |
| `You must edit all merge conflicts and then mark them as resolved using git add` | Es gibt noch Änderungen, die nicht geadded sind. Mit `git status` nachsehen, dann `git add .` und erneut `git rebase --continue`. |
| `git status` zeigt `rebase in progress` | Der Rebase ist nicht fertig. Konflikte lösen, adden, `git rebase --continue`. |
| Weitergearbeitet, obwohl der Rebase noch lief | Neue Änderungen adden und committen, dann `git rebase --continue`. Die Commits landen trotzdem auf deinem Branch. |
 
---
 
## Pushen
 
Details: [[Rebase-Workflow]]
 
| Meldung / Problem | Was tun |
|---|---|
| `rejected … (fetch first)` / `non-fast-forward` nach einem Rebase | `git push --force-with-lease` verwenden. **Nicht `git pull`**, auch wenn Git das vorschlägt. Sonst hast du deine alten Commits doppelt. |
| `git push --force-with-lease` wird abgelehnt | Jemand anderes hat in der Zwischenzeit etwas auf deinen Branch gepusht. Nichts überschreiben, erst mit der Person klären. |
 
---
 
## Pull Request
 
Details: [[Pull Request]]
 
| Meldung / Problem | Was tun |
|---|---|
| Der gelbe Hinweis „Compare & pull request“ fehlt | Er ist nur kurz nach dem Push zu sehen. Über Reiter **Pull requests** → **New pull request** gehen. |
| „This branch has conflicts that must be resolved“ | Konflikt lösen: noch mal rebasen (nur die Autorin), `main` in den Branch mergen oder „Resolve conflicts“ auf GitHub. |
| Merge-Button ist grau / „Review required“ | Es fehlt noch ein Approve. |
| Issue ist nach dem Merge noch offen | `Closes #N` fehlte, oder das Issue liegt in einem anderen Repo und das Repo stand nicht dabei. Issue von Hand schließen. |
| Branch ist nach dem Merge noch auf GitHub | Im PR **Delete branch** klicken oder im Repo unter **Branches** löschen. |
 
---
 
Zurück zur Übersicht: [[Git-Workflow]]
 