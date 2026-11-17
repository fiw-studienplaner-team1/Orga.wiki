# Branch anlegen
 
## Warum?
 
Ein Branch ist deine eigene Arbeitskopie des Codes. Du arbeitest darin an genau einem Issue, ohne `main` zu verändern. Wenn du fertig bist, kommt dein Branch über einen Pull Request nach `main`.
 
**Branches werden bei uns immer direkt aus dem Issue erzeugt, und der Name wird nicht geändert.** Dadurch sind Issue und Branch auf GitHub miteinander verknüpft. Wird der Pull Request gemergt, schließt sich das Issue automatisch.
 
Branches gibt es für User Stories oder Tasks. Ein Issue, ein Branch.
 
---
 
## Ablauf
 
### 1. Issue öffnen
 
Öffne das Issue, an dem du arbeiten willst (aus dem aktuellen Sprint und dir zugewiesen, siehe [[How-to Projekt-Board]]).
 
### 2. Branch im Issue erzeugen
 
Rechts in der Leiste unter **Development** auf **Create a branch** klicken.

<img width="838" alt="Bildschirmfoto 2026-11-17 um 20 45 18" src="https://github.com/user-attachments/assets/9c9caa9c-1f0c-46bb-bfed-8d9fdf4fac3a" />

### 3. Im Fenster Name und Repo prüfen
 
Es öffnet sich ein Fenster mit drei Dingen:
 
| Feld | Was tun |
|---|---|
| **Branch name** | GitHub setzt den Namen aus Issue-Nummer und Titel zusammen, z. B. `34-registrierungsformular-erstellen`. **Nicht ändern.** |
| **Repository destination** | **Prüfen, ob das richtige Repo ausgewählt ist** (backend oder frontend). Ein Issue liegt nur in einem Repo, der Branch muss aber in das Repo, in dem du den Code schreibst. Wenn nötig, hier ändern. |
| **Branch source** | Muss `main` sein. Das ist normalerweise schon so eingestellt. |
 
Darunter „Checkout locally“ ausgewählt lassen und auf **Create branch** klicken.
 
<img width="353" alt="Bildschirmfoto 2026-11-17 um 21 09 04" src="https://github.com/user-attachments/assets/d16ecd8c-d79a-4f99-aecc-72afef6243a3" />

 
> [!WARNING]
> Das falsche Repo wird leicht übersehen, besonders bei Stories, die Backend und Frontend betreffen.
 
### 4. Branch lokal holen und wechseln
 
Vorher mit `git status` prüfen, dass nichts Uncommittetes herumliegt. Dann:
 
```
git fetch origin
git switch 34-registrierungsformular-erstellen
```
 
- `git fetch origin` lädt den neuen Branch von GitHub herunter. Deine Dateien bleiben dabei unverändert.
- `git switch` wechselt auf den Branch. Ab jetzt landet alles, was du committest, auf diesem Branch.
Die Befehle für deinen Branch zeigt GitHub nach dem Erzeugen auch direkt an. GitHub schreibt dort `git checkout`, das macht dasselbe wie `git switch`.
 
### 5. Prüfen, auf welchem Branch du bist
 
```
git status
```
 
Oben muss stehen: `On branch 34-registrierungsformular-erstellen`.
 
Ohne Terminal sieht man den aktuellen Branch auch in der IDE:
 
| IDE | Wo steht der Branch / wie wechseln |
|---|---|
| VS Code | Unten links in der Statusleiste. Draufklicken zum Wechseln. |
| IntelliJ | Oben links neben dem Projektnamen (bzw. unten rechts). Draufklicken zum Wechseln. |
| Eclipse | Im Project Explorer hinter dem Projektnamen in eckigen Klammern. Wechseln: Rechtsklick aufs Projekt → Team → Switch To. |
 
---
 
## Wenn etwas schiefgeht
 
| Meldung / Problem | Was tun |
|---|---|
| `fatal: invalid reference: <branch>` | `git fetch origin` wurde vergessen, oder der Branch wurde im anderen Repo erzeugt. Erst `git fetch origin`, dann nochmal `git switch`. Hilft das nicht, auf GitHub nachsehen, in welchem Repo der Branch liegt. |
| Branch im falschen Repo erzeugt | Auf GitHub im falschen Repo unter **Branches** den Branch löschen (Mülleimer-Symbol). Dann im Issue neu erzeugen und dabei das richtige Repo auswählen. |
| `Your local changes ... would be overwritten` | Du hast noch Uncommittetes auf dem alten Branch. Erst committen (oder mit `git stash` beiseitelegen), dann wechseln. |
| Issue-Titel enthält Umlaute, jetzt steht das im Branch-Namen | Branch-Namen nicht ändern. Beim nächsten Mal den Issue-Titel ohne Umlaute schreiben (siehe [[How-to Issues anlegen]]). |
| Aus Versehen auf `main` committet, **noch nicht gepusht** | Siehe unten. |
| Aus Versehen auf `main` committet, **schon gepusht** | Erst im Team klären, nichts auf eigene Faust machen. |
 
### Aus Versehen auf `main` committet (noch nicht gepusht)
 
1. Branch aus dem Issue erzeugen (Schritte 1 bis 3).
2. Die ID deines Commits heraussuchen. Das ist die kurze Zeichenfolge vorne in der Liste:
```
git log --oneline
```
 
3. Auf den neuen Branch wechseln und den Commit dorthin übernehmen:
```
git fetch origin
git switch <issue-branch>
git cherry-pick <commit-id>
```
 
4. `main` wieder auf den Stand von GitHub zurücksetzen:
```
git switch main
git reset --hard origin/main
```
 
> [!CAUTION]
> `git reset --hard` löscht alles Uncommittete auf `main`, und das lässt sich nicht rückgängig machen. Vorher mit `git status` prüfen.
 
---
 
## Kurzfassung
 
```
# im Issue: Development -> Create a branch
#   Name nicht aendern, richtiges Repo auswaehlen, Source: main
 
git status                      # nichts Uncommittetes?
git fetch origin
git switch <branch>
git status                      # "On branch <branch>"?
```
 
---
 
Zurück zur Übersicht: [[Git-Workflow]]
 