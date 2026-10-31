> Stand: 31.10.2026 · verantwortlich: Janina · beschlossen am XY.XY.2026

# Pull-Request-Workflow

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
2. **Titel:** kurz und aussagekräftig, z. B. „POST /role – Rolle anlegen“.
3. **Beschreibung:**
   - Was wurde geändert (ein bis drei Sätze)
   - `Closes #8` (alternativ `Fixes #8` oder `Resolves #8`)
   - Was soll die Reviewerin besonders prüfen oder testen?
4. Rechts bei **Reviewers** eine **andere von uns** auswählen.
5. **Create pull request** klicken.
6. Die Reviewerin setzt den `Status` des Issues im Board manuell auf `In review`.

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
2. Reiter **Files changed** → Code lesen. Bei Fragen oder Verbesserungsvorschlägen auf eine Zeile klicken und kommentieren.
3. Prüfen:
   - Erfüllt der Code die Akzeptanzkriterien des Issues?
   - Ist er verständlich und folgt den Namenskonventionen?
   - Gibt es Tests für die neue Funktionalität?
   - Stimmt er mit der [[Definition of Done]] überein?
4. Oben rechts **Review changes** wählen:
   - **Approve**, wenn alles passt.
   - **Request changes**, wenn etwas geändert werden muss.
   - **Comment** für reine Anmerkungen.
5. **Submit review** klicken.

Bei **Request changes** arbeitet die Autorin die Kommentare der Reviewerin ein, pusht auf denselben Branch (`git push`) und fordert die Review erneut an. Der PR aktualisiert sich automatisch.

> [!NOTE]
> Wir reviewen zeitnah, möglichst innerhalb von ein, bis zwei Tagen. Ein offener PR blockiert das Sprint-Ziel. Die PR möglichst kein halten, damit sie sich schnell reviewen lassen.

---

## 6. Mergen

Sobald der PR freigegeben ist, mergt die **Autorin** ihren eigenen PR:
1. Unten im PR **merge** → **Confirm**. 
> [!NOTE]
> Wir müssen noch prüfen, ob wir squash + merge nutzen möchten. Dadurch werden die Commits übersichtlicher gehalten. Es entsteht pro Sub-Issue ein Commit auf `main`.
2. Anschließend **Delete branch** klicken.
3. GitHub schließt das Issue automatisch (`Closes #N`) und der Board-Status springt auf `Ready for Review`.
> [!NOTE]
> Haben wir eingestellt, dass es auf "Ready for Review" springt?

Wenn alle Sub-Issues einer User Story erledigt sind, schließt die Person, die das letzte Sub-Issue erledigt hat, die **Story** manuell. Das geschieht nicht automatisch. Dafür die User Story in "Ready for Review" ziehen. 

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

Siehe auch: [[Git und GitHub Workflow]] · [[Definition of Done and Ready]] · [[Git-Übung]]