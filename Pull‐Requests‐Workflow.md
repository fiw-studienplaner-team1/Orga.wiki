> Stand: 31.10.2026 · verantwortlich: Janina · beschlossen am 05.11.2026

So kommt Code bei uns von einem Issue nach `main`. Jede Änderung läuft über einen Pull Request (PR) und wird von mindestens einer anderen Person geprüft. Niemand pusht direkt auf `main`.

Begriffe, Befehle und Fehlerbehebung stehen auf der Seite [[Git und GitHub Workflow]]. Die Qualitätskriterien findest du in der [[Definition of Done and Ready]].

---

## Überblick

| Schritt | Was | Wo |
|---|---|---|
| 1 | Sub-Issue auswählen, Status auf `In progress` setzen | GitHub Project |
| 2 | Branch aus `main` anlegen | Terminal |
| 3 | Implementieren, committen, pushen | IDE + Terminal |
| 4 | Pull Request erstellen, Status auf `In review` setzen | GitHub |
| 5 | Review durch eine andere Person | GitHub |
| 6 | Mergen, Branch löschen | GitHub |
| 7 | Lokalen Stand aktualisieren | Terminal |

> [!Note]
> Das gilt für **jedes** Sub-Issue einzeln: ein Sub-Issue, ein Branch, ein Pull Request.

---

## 1. Sub-Issue auswählen

1. Nimm ein Sub-Issue aus dem aktuellen Sprint (Feld `Iteration`), das bisher keiner von uns zugewiesen ist.
2. Weise es dir zu (**Assignees**).
3. Setze im Project-Board den `Status` auf `In progress`.

> [!Note]
> Der Status `In progress` wird nicht automatisch gesetzt. Nur der Wechsel auf `Done` passiert automatisch, wenn das Issue geschlossen wird.

---

## 2. Branch anlegen

Starte immer vom aktuellen `main`:
```
git switch main
git pull
git switch -c <issuenummer>-<US-Titel>
# Beispiel:
git switch -c 8-post-role
```
Alternativ im Issue unten rechts in der Leiste unter **Development → Create a branch**.

> [!TIP]
> Vor dem Arbeiten immer `git pull` eingeben und Branches klein und kurz halten. Das vermeidet die meisten Merge-Konflikte.

---

## 3. Implementieren und committen

Die Commit-Nachricht beginnt mit einem Typ (`feat:`, `fix:`, `docs:`, `test:`, `refactor:`) - Siehe hierzu auch: [[Git und GitHub Workflow]]. Die letzte Zeile enthält `Closes #<Issuenummer>`:
```
git add <konkrete Dateien>
git commit -m "feat: POST /role – Rolle anlegen Closes #8"
git push -u origin 8-post-role
```

> [!IMPORTANT]
> Nur die eigenen Dateien angeben und nicht `git add .` verwenden. Sonst landen lokale IDE-Einstellungen (`.idea/`, `.vscode/`) im Repository.

Vor dem Push lokal prüfen, dass die Anwendung startet und die Tests durchlaufen (`mvn test` für das Backend).

---

## 4. Pull Request erstellen

1. Auf GitHub erscheint oben im Repo ein gelber Hinweis mit deinem Branch → **Compare & pull request**.
2. Es öffnet sich unser PR-Template (siehe unten)
3. Rechts bei **Reviewers** eine **andere von uns** auswählen (Reviewerin of the week).
4. **Create pull request** klicken.
5. Die Reviewerin setzt den `Status` des Issues im Board manuell auf `In review`.

> [!IMPORTANT]
> Ohne `Closes #N` in der PR-Beschreibung (oder in einem Commit, der nach `main` gelangt) bleibt das Issue nach dem Merge offen und das Board zeigt einen falschen Stand.

**Vor dem Anfordern der Review prüfen:**
- [ ] Die Akzeptanzkriterien des Sub-Issues sind erfüllt.
- [ ] Die Tests laufen lokal durch (und die CI-Pipeline ist grün, sobald eingerichtet).
- [ ] Der PR enthält keine unbeteiligten Dateien oder Debug-Ausgaben.
- [ ] GitHub zeigt keinen Merge-Konflikt (mit main!) an.

---

## 5. Review

Reviewer:in zu sein heißt:
1. Reiter **Pull requests** → den PR öffnen, bei dem du als Reviewer eingetragen bist.
2. Reiter **Files changed** → Code lesen. Bei Fragen oder Verbesserungen auf eine Zeile klicken und kommentieren.
3. Prüfen:
   - Sind alle Akzeptanzkriterien des Sub-Issues erfüllt?
   - Ist der Code verständlich und folgt den Namenskonventionen?
   - Gibt es Tests für die neue Funktionalität?
   - Stimmt er mit der [[Definition of Done and Ready]] überein?
4. Oben rechts **Review changes** wählen:
   - **Approve**, wenn alles passt.
   - **Request changes**, wenn etwas geändert werden muss.
   - **Comment** für reine Anmerkungen.
5. **Submit review** klicken.

**Kommentare kennzeichnen:**
- `Muss:` muss vor dem Approve geändert werden.
- `Vorschlag:` ist optional, die Autorin entscheidet.

**Nach „Request changes“:**
1. Die Autorin arbeitet die Kommentare ein, committet auf demselben Branch und pusht (`git push`).
2. Sie antwortet auf jeden Kommentar (z. B. „erledigt“ oder mit Begründung).
3. Sie klickt **Re-request review** (Kreispfeil neben dem Namen der Reviewerin).
4. Die Reviewerin prüft die Änderungen, klickt **Resolve conversation** bei erledigten Threads und gibt dann **Approve**.

> [!NOTE]
> Wir reviewen innerhalb von zwei Arbeitstagen. Ein offener PR blockiert das Sprint-Ziel. Halte deine PRs deshalb klein, dann lassen sie sich schneller reviewen.

---

## 6. Mergen

Sobald der PR freigegeben ist, mergt die **Autorin** ihren eigenen PR. Vorher prüfen:
- [ ] Mindestens ein Approve liegt vor.
- [ ] Alle Threads sind aufgelöst.
- [ ] Der PR zeigt keinen Konflikt mit `main` an.

Dann:
1. Unten im PR **Merge** → **Confirm**. 
> [!NOTE] 
> Prüfen ob wir squash+merge nutzen möchten. So entsteht pro Sub-Issue ein Commit auf `main`.
2. **Delete branch** klicken.
3. GitHub schließt das Issue automatisch (`Closes #N`), der Board-Status wechselt auf `Done`.

Wenn alle Sub-Issues einer User Story erledigt sind, schließt die Person, die das letzte Sub-Issue erledigt hat, die **Story** manuell. Das geschieht nicht automatisch.

> [!NOTE]
> Merge-Art: Wir nutzen Merge. Stelle sicher, dass deine HTW-E-Mail in deinem GitHub-Konto hinterlegt ist, damit der Commit dir zugeordnet wird.

---

## 7. Lokalen Stand aktualisieren

```
git switch main
git pull
```
Der alte Branch kann lokal gelöscht werden: `git branch -d 8-post-role`.

---

## Merge-Konflikte lösen

Konflikte sind normal und kein Fehler. Sie entstehen, wenn zwei Personen dieselbe Stelle ändern. Zeigt der PR **„This branch has conflicts that must be resolved“**, löst du den Konflikt auf deinem Branch:

```
git switch main
git pull
git switch <dein-branch>
git merge main
```
Git meldet `CONFLICT (content): Merge conflict in <Datei>`. Öffne die Datei:
```
<<<<<<< HEAD
Deine Version
=======
Version aus main
>>>>>>> main
```
Ändere den Text so, wie er am Ende sein soll. Alle Zeilen mit `<<<<<<<`, `=======` und `>>>>>>>` müssen weg sein. Dann:
```
git add <Datei>
git commit -m "Merge-Konflikt in <Datei> gelöst"
git push
```
Die IDEs helfen dabei (IntelliJ: **Git → Resolve Conflicts**, VS Code: **Accept Current/Incoming/Both Change**, Eclipse: **Team → Merge Tool**). Bei Unsicherheit sprich die Person an, die die konkurrierende Änderung gemacht hat.

---

## Regeln auf einen Blick

- Niemand pusht direkt auf `main`.
- Ein Sub-Issue entspricht einem Branch und einem PR.
- Jeder PR braucht mindestens **eine Freigabe** von einer anderen Person.
- Jeder PR enthält `Closes #N`.
- Gemergt wird per **merge**, danach wird der Branch von der Autorin gelöscht.
- Die Status `In progress` setzt die Autorin und `In review` die Reviewerin selbst.
- Commits erfolgen mit der HTW-E-Mail.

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

- [ ] Der Branch ist auf dem aktuellen stand von main (Branch vor dem PR mit `git rebase origin/main` aktualisieren).
- [ ] GitHub zeigt keinen Merge-Konflikt mit `main` an.
- [ ] Falls Konflikte angezeigt werden, sind diese gelöst (`git add <Konfliktdatei>` und `git rebase --continue`)
- [ ] `git push --force-with-lease -u origin <branch>`, dann PR erstellen.
- [ ] Die Akzeptanzkriterien des Issues sind erfüllt.
- [ ] Die Tests laufen lokal durch und die Anwendung startet.
- [ ] Die CI-Pipeline ist grün (sobald eingerichtet).
- [ ] Der PR enthält keine unbeteiligten Dateien oder Debug-Ausgaben.
- [ ] GitHub zeigt keinen Merge-Konflikt mit `main` an.
- [ ] Eine andere Person ist als Reviewerin eingetragen.
- [ ] Doku angepasst oder nicht nötig.

## Checkliste  (Reviewerin)

- [ ] Alle Akzeptanzkriterien des Issues sind erfüllt.
- [ ] Der Code ist verständlich und folgt den Namenskonventionen.
- [ ] Für die neue Funktionalität gibt es Tests.
- [ ] Der PR entspricht der DoR and DoD.
- [ ] Der `Status` des Issues im Board steht auf `In review`.

<!--
Kommentare in der Review:
  "Muss:"      muss vor dem Approve geändert werden.
  "Vorschlag:" ist optional, die Autorin entscheidet.
Ablauf: Review → ggf. Request changes → Autorin überarbeitet, antwortet und klickt "Re-request review" → Reviewerin löst Threads auf und gibt Approve → Autorin mergt und löscht den Branch.
-->
```

---

Siehe auch: [[Git und GitHub Workflow]] · [[Definition of Done and Ready]] · [[Git-Übung]]