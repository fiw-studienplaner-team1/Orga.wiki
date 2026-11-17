# Rebase-Workflow vor einem Pull Request
 
## Warum rebasen?
 
Während du an deinem Branch arbeitest, wird `main` weiterentwickelt. Mit einem Rebase holst du dir den aktuellen Stand von `main` und setzt deine eigenen Commits oben drauf.
 
> [!IMPORTANT]  
> **Vor jedem Pull Request wird gerebased.** Damit: 
- löst du Merge-Konflikte selbst, lokal in deiner IDE, und nicht erst im Pull Request
- prüfst du, dass dein Code mit dem aktuellen `main` zusammen funktioniert
- bleibt die History übersichtlich, also ohne zusätzliche Merge-Commits
- **Regel:** Rebase nur auf deinem eigenen Feature-Branch, niemals auf `main` oder auf einem Branch, an dem gerade jemand anderes mitarbeitet.
 
---
 
## Ablauf
 
### 1. Eigene Änderungen committen
 
Vor dem Rebase darf nichts Uncommittetes herumliegen.
 
```
git status
```
 
Stehen da noch Änderungen, adde und committe sie:
 
```
git add .
git commit -m "feat: ..."
```
 
Bei `git add .` vorher mit `git status` prüfen, was dabei ist. Details zum Committen: [[Commits]]
 
### 2. Aktuellen Stand von GitHub holen
 
```
git fetch origin
```
 
`fetch` lädt nur herunter, deine Dateien bleiben dabei unverändert.
 
### 3. Rebase starten
 
```
git rebase origin/main
```
 
> [!IMPORTANT]  
> Danach gibt es zwei Möglichkeiten:
> - **Keine Konflikte:** Git meldet `Successfully rebased ...`. Weiter mit Schritt 6.
> - **Konflikte:** Git hält an und meldet `CONFLICT ...`. Weiter mit Schritt 4.

### 4. Konflikte in der IDE lösen
 
Git setzt deine Commits einzeln nacheinander auf `main`. Bei einem Konflikt **pausiert** der Rebase und wartet auf dich.
 
Öffne die betroffenen Dateien in deiner IDE:
 
| IDE | Wo |
|---|---|
| VS Code | Source Control, Datei unter „Merge Changes“ anklicken, „Resolve in Merge Editor“ |
| IntelliJ | Git, Resolve Conflicts |
| Eclipse | Git Staging, Datei mit Konflikt, Merge Tool |
 
Für jeden Konflikt entscheidest du: deine Version, die Version aus `main` oder beides. Oft ist es beides, zum Beispiel wenn zwei Leute jeweils eine neue Route in `app.routes.ts` eingetragen haben.
 
**Ohne Merge-Werkzeug, direkt in der Datei:** An der Konfliktstelle steht dann z. B.:
 
```
<<<<<<< HEAD
Version aus main
=======
deine Version
>>>>>>> dein Commit
```
 
Achtung: Oben steht der Stand aus `main`, unten dein Commit. (`HEAD` heißt hier: der Stand, auf den gerade aufgesetzt wird, also `main`.) Den Text von Hand so ändern, wie er am Ende sein soll. Alle Zeilen mit `<<<<<<<`, `=======` und `>>>>>>>` müssen weg sein.
 
Danach die gelösten Dateien adden:
 
```
git add .
```
 
Manche IDEs adden beim Klick auf „Apply“ oder „Mark as resolved“ automatisch. Ein zusätzliches `git add .` schadet nicht.
 
### 5. Rebase fortsetzen
 
> [!WARNING]
> Dieser Schritt wird leicht vergessen, die IDE macht ihn nicht für dich.
 
```
git rebase --continue
```
 
Es öffnet sich ein Editor mit der Commit-Nachricht. Die kannst du so lassen.
 
- Im Terminal-Editor (vim): `:wq` eingeben und Enter drücken
- In VS Code als Git-Editor: Tab schließen
Falls im nächsten Commit wieder ein Konflikt auftaucht, geht es zurück zu Schritt 4. Das wiederholst du, bis Git `Successfully rebased ...` meldet.
 
### 6. Prüfen, ob der Rebase fertig ist
 
```
git status
```
 
- Steht oben **`rebase in progress`**, ist der Rebase **nicht** fertig. Zurück zu Schritt 4 oder 5.
- Steht da `On branch <dein-branch>`, ist alles erledigt.
> [!WARNING]
> Solange `rebase in progress` angezeigt wird, nicht weiterarbeiten. Sonst vermischen sich deine neuen Änderungen mit dem halbfertigen Rebase.
 
Danach kurz testen, ob alles läuft: Frontend starten oder die Tests laufen lassen.
 
### 7. Pushen
 
**Branch war noch nie auf GitHub:**
 
```
git push -u origin <dein-branch>
```
 
**Branch war schon auf GitHub:**
 
```
git push --force-with-lease
```
 
Durch den Rebase haben deine Commits neue IDs bekommen. Der Stand auf GitHub passt deshalb nicht mehr zu deinem lokalen Stand, und ein normales `git push` wird abgelehnt.
 
- `--force-with-lease` ersetzt deinen Branch auf GitHub durch deinen lokalen Stand.
- Wenn in der Zwischenzeit jemand anderes etwas auf deinen Branch gepusht hat, bricht es ab. Du überschreibst also nichts von anderen.
- Nur `--force-with-lease` verwenden, **nie** `--force`.
### 8. Pull Request erstellen
 
Jetzt kann der Pull Request auf GitHub erstellt werden. Siehe [[Pull Request]].
 
---
 
## Weniger Konflikte
 
Weniger Konflikte gibt es, wenn man:
 
- Branches klein und kurz hält
- regelmäßig `git fetch` + `git rebase origin/main` macht
- vor dem Mergen im PR nachschaut, ob GitHub einen Konflikt anzeigt
---
 
## Wenn etwas schiefgeht
 
**Rebase abbrechen.** Damit ist alles wieder wie vor dem Rebase:
 
```
git rebase --abort
```
 
**`git push` wurde abgelehnt („rejected“).** Git schlägt dann `git pull` vor.
 
> [!CAUTION]
> **Nicht `git pull` machen!** Damit holst du dir deine alten Commits zurück und hast alles doppelt. Stattdessen `git push --force-with-lease` (siehe Schritt 7).
 
**`git rebase --continue` meldet „You must edit all merge conflicts and then mark them as resolved using git add“.** Es gibt noch Änderungen, die nicht geadded sind. Mit `git status` nachsehen, dann `git add .` und erneut `git rebase --continue`.
 
**Weitergearbeitet, obwohl der Rebase noch lief.** Neue Änderungen adden und committen, dann `git rebase --continue`. Die Commits landen trotzdem auf deinem Branch.
 
---
 
## Kurzfassung
 
```
git status                      # alles committet?
git fetch origin
git rebase origin/main
# bei Konflikten: in der IDE lösen, dann
git add .
git rebase --continue           # ggf. wiederholen
git status                      # kein "rebase in progress" mehr?
git push --force-with-lease     # bzw. git push -u origin <branch> beim ersten Push
```
 
---
 
Zurück zur Übersicht: [[Git-Workflow]]
 