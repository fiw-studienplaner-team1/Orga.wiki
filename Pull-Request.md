# Pull Request
 
## Warum?
 
Ein Pull Request (PR) ist die Anfrage, deinen Branch in `main` zu übernehmen. Bevor gemergt wird, schaut sich mindestens eine andere Person den Code an. So fallen Fehler früher auf, und mindestens zwei Personen kennen jedes Stück Code.
 
> [!IMPORTANT]  
> Unsere Regeln:
> - Jeder PR braucht mindestens **eine Freigabe** (Approve) von einer anderen Person.
> - Die Prüfung ist dokumentiert (GitHub-Review-Funktion oder Kommentare). Ohne erfolgreiche Prüfung wird nicht gemergt.
> - Wir mergen nur fertige, lauffähige Tasks bzw. User Stories.
> - Ein Sub-Issue entspricht einem Branch und einem PR.
Bevor du einen PR erstellst, muss dein Branch gerebased und gepusht sein, siehe [[Rebase-Workflow]].
 
Die Seite hat drei Bereiche:
 
1. [PR erstellen](#pr-erstellen) (Autorin)
2. [PR reviewen](#pr-reviewen) (Reviewerin of the week)
3. [PR mergen](#pr-mergen) (Autorin)
Dazu: [Konflikte im offenen PR](#konflikte-im-offenen-pr)

### Allgemeiner Ablauf
| Schritt | Was | Wo |
|---|---|---|
| 1 | Issue auswählen, Status auf `In progress` setzen | GitHub Project |
| 2 | Branch aus `main` anlegen | Terminal |
| 3 | Implementieren, committen, pushen | IDE + Terminal |
| 4 | Pull Request erstellen, Status auf `In review` setzen | GitHub |
| 5 | Review durch eine andere Person | GitHub |
| 6 | Mergen, Branch löschen | GitHub |
| 7 | Lokalen Stand aktualisieren | Terminal |

> [!Note]
> Das gilt für **jedes** Issue einzeln: ein Issue, ein Branch, ein Pull Request.
 
---
 
## PR erstellen
 
### 1. PR öffnen
 
Es gibt zwei Wege:
 
- **Direkt nach dem Push:** In GitHub oben im Repo erscheint ein gelber Hinweis mit deinem Branch. Auf **Compare & pull request** klicken. Der Hinweis ist nur ungefähr eine Stunde nach dem Push zu sehen.
- **Immer möglich:** Reiter **Pull requests** → **New pull request**. Links bei „base“ `main` auswählen, rechts bei „compare“ deinen Branch. Dann **Create pull request**.
<!-- SCREENSHOT: Repo-Startseite mit dem gelben Hinweis und dem Button "Compare & pull request" (direkt nach einem Push aufnehmen) -->
 
<!-- SCREENSHOT: Seite "New pull request" mit den Auswahlfeldern "base: main" und "compare: <branch>" -->
 
### 2. Template ausfüllen
 
Es öffnet sich unser PR-Template (siehe [unten](#pull-request-template)). Kurz sagen, was gemacht wurde, bei Bedarf Testhinweise geben.
 
In der Beschreibung auf das Issue verweisen:
 
```
Closes #<Issuenummer>
```
**Liegt das Issue in einem anderen Repo als der PR**, muss das Repo mit dazu. Issue-Nummern gibt es in jedem Repo einzeln, `#12` im backend ist ein anderes Issue als `#12` im frontend. Ohne Repo-Angabe meint GitHub immer das Repo, in dem der PR liegt.
 
```
Closes fiw-studienplaner-team1/<repo>#<Issuenummer>
```
 
Beispiel: Der PR liegt im frontend, die User Story #12 aber im backend:
 
```
Closes fiw-studienplaner-team1/backend#12
```

 
> [!IMPORTANT]
> Ohne `Closes #N` in der PR-Beschreibung bleibt das Issue nach dem Merge offen, und das Board zeigt einen falschen Stand.
 
### 3. Reviewer und Assignee eintragen
 
Rechts bei **Reviewers** auf das Zahnrad klicken und die **Reviewerin of the week** auswählen. Bei **Assignees** ebenfalls die Reviewerin of the week eintragen.
 
<!-- SCREENSHOT: Formular "Open a pull request", rechte Leiste mit "Reviewers" und "Assignees" (ausgefuellt) -->
 
### 4. PR erstellen
 
**Create pull request** klicken.
 
---
 
## PR reviewen
 
Reviewer:in zu sein heißt:
 
### 1. PR öffnen
 
Reiter **Pull requests** → den PR öffnen, bei dem du als Reviewer eingetragen bist.
 
### 2. Code lesen und kommentieren
 
Reiter **Files changed** → Code lesen. Bei Fragen oder Verbesserungen auf eine Zeile klicken und kommentieren.
 
Kommentare kennzeichnen:
 
- `Muss:` muss vor dem Approve geändert werden.
- `Vorschlag:` ist optional, die Autorin entscheidet.
Prüfen:
 
- Sind alle Akzeptanzkriterien des Issues erfüllt?
- Ist der Code verständlich und folgt den Namenskonventionen?
- Gibt es Tests für die neue Funktionalität?
- Stimmt er mit der [[Definition of Done and Ready]] überein?
### 3. Review abschicken
 
Oben rechts **Review changes** wählen:
 
- **Approve**, wenn alles passt.
- **Request changes**, wenn etwas geändert werden muss.
- **Comment** für reine Anmerkungen.
Dann **Submit review** klicken.
 
<!-- SCREENSHOT: Reiter "Files changed", geoeffnetes Menue "Review changes" mit Comment / Approve / Request changes -->
 
Nach dem **Approve** springt der Status im Board automatisch auf `Review`.
 
### Nach „Request changes“

>[!Tip]
> Um die Kommentare der Reviewerin in VS-Code zu sehen, muss man das Plugin GitHub-PullRequest installieren und nen Rebase machen
 
1. Die Autorin arbeitet die Kommentare ein, committet auf demselben Branch und pusht (`git push`).
2. Sie antwortet auf jeden Kommentar (z. B. „erledigt“ oder mit Begründung).
3. Sie klickt **Re-request review** (Kreispfeil neben dem Namen der Reviewerin).
4. Die Reviewerin prüft die Änderungen, klickt **Resolve conversation** bei erledigten Threads und gibt dann **Approve**.
> [!NOTE]
> Wir reviewen innerhalb von zwei Arbeitstagen. Ein offener PR blockiert das Sprint-Ziel. Halte deine PRs deshalb klein, dann lassen sie sich schneller reviewen.
 
---
 
## PR mergen
 
Sobald der PR freigegeben ist, mergt die **Autorin** ihren eigenen PR. Vorher prüfen:
 
- [ ] Mindestens ein Approve liegt vor.
- [ ] Alle Threads sind aufgelöst.
- [ ] Der PR zeigt keinen Konflikt mit `main` an. Sonst erst [Konflikte im offenen PR](#konflikte-im-offenen-pr).
Dann:
 
1. Unten im PR **Merge pull request** → **Confirm merge**. Wir nutzen den normalen Merge (**Create a merge commit**), kein Squash.
2. **Delete branch** klicken.
3. GitHub schließt das Issue automatisch (`Closes #N`). Es bleibt im Board auf `Review`, auf `Done` kommt es erst im Sprint Review.
<!-- SCREENSHOT: Unterer Teil des PR mit gruenem Haken (Approve), Button "Merge pull request" und danach "Delete branch" -->
 
Wenn alle Sub-Issues einer User Story erledigt sind, schließt die Person, die das letzte Sub-Issue erledigt hat, die **Story** manuell. Das geschieht nicht automatisch.
 
Zum Schluss lokal aktualisieren:
 
```
git switch main
git pull
```
 
Der alte Branch kann lokal gelöscht werden: `git branch -d <branch>`.
 
---
 
## Konflikte im offenen PR
 
Konflikte sind normal und kein Fehler. Sie entstehen, wenn zwei Personen dieselbe Stelle ändern. Auch wenn vor dem PR gerebased wurde, kann `main` sich inzwischen weiterentwickelt haben. Dann zeigt der PR **„This branch has conflicts that must be resolved“**.
 
Gelöst wird der Konflikt vor allem von der Reviewerin of the week (Assignee), sonst von der Autorin. Es gibt drei Wege:
 
### Weg 1: Noch mal rebasen
 
Genau wie vor dem PR, siehe [[Rebase-Workflow]]. Am Ende `git push --force-with-lease`.
 
> [!WARNING]
> Diesen Weg nur die **Autorin**. Rebasen nur auf dem eigenen Branch, nie auf einem Branch von jemand anderem.
 
### Weg 2: `main` in den Branch mergen
 
```
git switch main
git pull
git switch <branch-des-PR>
git merge main
```
 
Git meldet `CONFLICT (content): Merge conflict in <Datei>`. Öffne die Datei:
 
```
<<<<<<< HEAD
Version aus dem Branch
=======
Version aus main
>>>>>>> main
```
 
Achtung: Hier ist es andersherum als beim Rebase. Oben steht die Version aus dem Branch, unten die aus `main`.
 
Ändere den Text so, wie er am Ende sein soll. Alle Zeilen mit `<<<<<<<`, `=======` und `>>>>>>>` müssen weg sein. Dann:
 
```
git add <Datei>
git commit -m "Merge-Konflikt in <Datei> gelöst"
git push
```
 
Die IDEs helfen dabei:
 
| IDE | Wo |
|---|---|
| VS Code | Accept Current / Incoming / Both Change, oder „Resolve in Merge Editor“ |
| IntelliJ | Git → Resolve Conflicts |
| Eclipse | Team → Merge Tool |
 
### Weg 3: Direkt auf GitHub lösen
 
Nur bei einfachen Konflikten. Bei schwierigen bietet GitHub den Button gar nicht an.
 
1. Im PR unten bei der Konfliktmeldung auf **Resolve conflicts** klicken.
2. Im Editor den Text so ändern, wie er sein soll, und alle `<<<<<<<`, `=======`, `>>>>>>>` löschen.
3. Oben rechts **Mark as resolved**, dann **Commit merge**.
<!-- SCREENSHOT: PR mit der Meldung "This branch has conflicts that must be resolved" und dem Button "Resolve conflicts" -->
 
Bei Unsicherheit die Person ansprechen, die die konkurrierende Änderung gemacht hat.
 
---
 
## Wenn etwas schiefgeht
 
| Meldung / Problem | Was tun |
|---|---|
| Der gelbe Hinweis „Compare & pull request“ fehlt | Er ist nur kurz nach dem Push zu sehen. Über Reiter **Pull requests** → **New pull request** gehen. |
| „This branch has conflicts that must be resolved“ | Siehe [Konflikte im offenen PR](#konflikte-im-offenen-pr). |
| Merge-Button ist grau / „Review required“ | Es fehlt noch ein Approve. |
| Issue ist nach dem Merge noch offen | `Closes #N` fehlte in der PR-Beschreibung. Issue von Hand schließen. |
| Branch ist nach dem Merge noch auf GitHub | Im PR **Delete branch** klicken oder im Repo unter **Branches** löschen. |
| `git push` nach „Request changes“ wird abgelehnt | Wurde inzwischen gerebased, `git push --force-with-lease` verwenden. Nicht `git pull`. |
 
---
 
## Kurzfassung
 
```
# Autorin: PR erstellen
# Branch gerebased und gepusht? -> auf GitHub PR erstellen,
# Template ausfuellen, Closes #<nr>, Reviewerin of the week als Reviewer + Assignee
 
# Autorin: nach "Request changes"
git add <datei>
git commit -m "fix: ..."
git push
# auf GitHub: Kommentare beantworten, Re-request review
 
# Autorin: nach Approve
# Merge pull request -> Confirm merge -> Delete branch
git switch main
git pull
```
 
---
 
## Pull Request-Template
 
```
## Was wurde gemacht?
<!-- Was sich geändert hat, in 1 bis 3 Stichpunkten. -->
 
## Zugehörige User Story
Closes/Fixes #<!-- Issuenummer, z. B. 8 -->
 
## Worauf soll die Reviewerin achten?
 
<!-- Was soll die Reviewerin besonders prüfen oder testen? Gibt es offene Fragen oder Besonderheiten? -->
 
## Testanleitung
1.
2.
 
## Checkliste (Autorin)
 
- [ ] Der Branch ist auf dem aktuellen Stand von main (Branch vor dem PR mit `git rebase origin/main` aktualisieren).
- [ ] GitHub zeigt keinen Merge-Konflikt mit `main` an.
- [ ] Falls Konflikte angezeigt werden, sind diese gelöst (`git add <Konfliktdatei>` und `git rebase --continue`)
- [ ] Gepusht (`git push -u origin <branch>` beim ersten Push, sonst `git push --force-with-lease`), dann PR erstellen.
- [ ] Die Akzeptanzkriterien des Issues sind erfüllt.
- [ ] Die Tests laufen lokal durch und die Anwendung startet.
- [ ] Die CI-Pipeline ist grün (sobald eingerichtet).
- [ ] Der PR enthält keine unbeteiligten Dateien oder Debug-Ausgaben.
- [ ] Die Reviewerin of the week ist als Reviewer und Assignee eingetragen.
- [ ] Doku angepasst oder nicht nötig.
 
## Checkliste (Reviewerin)
 
- [ ] Alle Akzeptanzkriterien des Issues sind erfüllt.
- [ ] Der Code ist verständlich und folgt den Namenskonventionen.
- [ ] Für die neue Funktionalität gibt es Tests.
- [ ] Der PR entspricht der DoR and DoD.
 
<!--
Kommentare in der Review:
  "Muss:"      muss vor dem Approve geändert werden.
  "Vorschlag:" ist optional, die Autorin entscheidet.
Ablauf: Review → ggf. Request changes → Autorin überarbeitet, antwortet und klickt "Re-request review" → Reviewerin löst Threads auf und gibt Approve → Autorin mergt und löscht den Branch.
-->
```
 
---
 
Zurück zur Übersicht: [[Git-Workflow]]
 