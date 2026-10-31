> Durchgeführt am Projekttag 15.10.2026 (Sprint 1).<br>
Die Übung kann jederzeit im Repo `git-uebung` wiederholt werden, z. B. zum Nachholen.
 
In dieser Übung arbeiten alle im Übungs-Repository `git-uebung`. Jede Person legt einen eigenen Branch an, fügt eine kleine Datei hinzu, lädt sie auf GitHub hoch und lässt sie per Pull Request von einer anderen Person prüfen. Zum Schluss lösen wir zusammen einen Merge-Konflikt.
 
> [!NOTE]
> Im Übungs-Repo kann nichts kaputtgehen. Fehler sind ausdrücklich erlaubt.
 
> [!IMPORTANT]
> Git-Beteiligung zählt in die Bewertung. Commits, die nicht mit der HTW-E-Mail gemacht werden, werden niemandem zugeordnet.
 
Begriffe, Befehle und Fehlerbehebung stehen im [[Git-und-GitHub-Workflow]].
 
> [!TIP]
> In der Übung sind Branch-Namen und Commit-Nachrichten bewusst vereinfacht. Im echten Projekt gelten die Regeln aus dem [[Git-und-GitHub-Workflow]].
 
---
 
## Vorher erledigen
 
- [ ] **Git** installiert: git-scm.com → Download for Windows bzw. macOS
- [ ] Eine IDE oder ein Editor installiert, egal welcher (z. B. IntelliJ, Eclipse, VS Code)
- [ ] Einladung in die GitHub-Organisation **fiw-studienplaner-team1** angenommen
- [ ] Auf github.com im Browser eingeloggt
---
 
## Ablauf
 
| Teil | Was | Wo |
|---|---|---|
| Teil 1 | Klonen, Branch, Datei anlegen, Commit, Push | Terminal + IDE/Editor |
| Teil 2 | Pull Request erstellen, gegenseitig reviewen, mergen | GitHub |
| Teil 3 | Merge-Konflikt gemeinsam lösen | Terminal + IDE/Editor + GitHub |
 
---
 
## Teil 1: Jede Person am eigenen Laptop
 
### Wo tippe ich die Befehle ein?
 
Alle Befehle werden in einem **Terminal** eingegeben. Welches, ist egal:
 
| Wo | So öffnet man es |
|---|---|
| macOS | Programm **Terminal** |
| Windows | **Git Bash** (wird mit Git installiert) |
| IntelliJ | **View → Tool Windows → Terminal** (Alt + F12) |
| Eclipse | **Window → Show View → Terminal** |
| VS Code | **Terminal → Neues Terminal** |
 
Nach jedem Befehl Enter drücken. Text in spitzen Klammern wie `<vorname>` ersetzt du durch deinen eigenen Vornamen, ohne die Klammern.
 
> [!NOTE]
> Alle IDEs können Git auch über Menüs und Buttons. Für die Übung bitte trotzdem die Befehle verwenden, damit alle verstehen, was passiert. Die Befehle funktionieren in jedem Terminal gleich.
 
### Schritt 1: Prüfen, ob Git installiert ist
```
git --version
```
Es erscheint z. B. `git version 2.47.0`. Kommt „git wird nicht erkannt“ bzw. „command not found“: Git installieren und das Terminal (bzw. die IDE) neu starten.
 
### Schritt 2: In einen passenden Ordner wechseln
```
cd ~/Documents
# oder auf Windows mit deutschem Ordnernamen:
cd ~/Dokumente
```
`cd` heißt „change directory“, also: in diesen Ordner wechseln.
 
### Schritt 3: Repo klonen
```
git clone https://github.com/fiw-studienplaner-team1/git-uebung.git
cd git-uebung
```
Es entsteht ein Ordner `git-uebung` mit der README. Beim ersten Mal öffnet sich evtl. ein Browserfenster zum Anmelden bei GitHub. Dort einloggen und **Authorize** klicken.
 
### Schritt 4: Name und HTW-E-Mail für dieses Repo einstellen
Im Ordner `git-uebung` (ohne `--global`, damit es nicht für private Projekte gilt):
```
git config user.name "Vorname Nachname"
git config user.email "vorname.nachname@student.htw-berlin.de"
# Kontrolle:
git config user.email
```
Das muss in jedem Repo nach dem Klonen einmal gemacht werden, siehe [[Git-und-GitHub-Workflow]]. Die E-Mail muss auch im GitHub-Konto hinterlegt sein.
 
### Schritt 5: Ordner in der IDE öffnen
 
| IDE | So geht's |
|---|---|
| IntelliJ | **File → Open** → Ordner `git-uebung` auswählen |
| Eclipse | **File → Open Projects from File System** → Ordner `git-uebung` auswählen → **Finish** |
| VS Code | **Datei → Ordner öffnen** → `git-uebung` auswählen (oder im Terminal `code .`) |
 
Danach das Terminal in der IDE öffnen (siehe oben) oder im bisherigen Terminal weiterarbeiten. Wichtig ist nur, dass das Terminal im Ordner `git-uebung` ist.
 
### Schritt 6: Eigenen Branch anlegen
Vorname in Kleinbuchstaben, z. B. `feature/lucija`:
```
git switch -c feature/<vorname>
# Kontrolle, auf welchem Branch du bist:
git branch
```

> [!NOTE]
> ```
> git switch
> # auf einen Branch wechseln
> ```
> ```
> -c
> # create
> ```
> ```
> feature/<vorname>
> # der Name des neuen Branches, nach unserer Namenskonvention
> ```

Du arbeitest jetzt auf deinem eigenen Branch, `main` bleibt unverändert. Der aktuelle Branch ist mit `*` markiert. Die meisten IDEs zeigen ihn auch unten in der Statusleiste bzw. oben in der Titelleiste an.
 
### Schritt 7: Eigene Datei anlegen
Im Ordner `git-uebung` einen Unterordner `team` anlegen (falls es ihn noch nicht gibt) und darin eine Datei `<vorname>.md`, z. B. `team/lucija.md`. Das geht in der IDE per Rechtsklick im Projekt-/Dateibaum → **New** bzw. **Neu** → Ordner bzw. Datei.
 
Oder im Terminal:
```
mkdir -p team
touch team/<vorname>.md
```
und die Datei dann in der IDE öffnen.
 
Inhalt, z. B.:
```markdown
# Lucija
- Rolle im Team: Entwicklerin
- Stärken: Java, Testen
- Lieblings-Feature im Studienplaner: Fortschritt pro Modul
```
Speichern nicht vergessen. Jede Person hat eine eigene Datei, deshalb kommt sich hier niemand in die Quere.
 
## Schritt 8: Änderung ansehen und vormerken

Zuerst den aktuellen Stand ansehen:

    git status

Die neue Datei `team/<vorname>.md` steht unter „Untracked files“, Git kennt sie also noch nicht.

Dann die Datei für den nächsten Commit vormerken und nochmal prüfen:

    git add team/<vorname>.md
    git status

Jetzt steht die Datei unter „Changes to be committed“.

> [!NOTE]
> Manche IDEs fragen beim Anlegen einer Datei, ob sie zu Git hinzugefügt werden soll. Das ist dasselbe wie `git add`. Für die Übung einfach ablehnen und den Befehl verwenden.

> [!NOTE]
> Unter „Untracked files“ können noch weitere Einträge auftauchen, z. B. `.idea/` (IntelliJ) oder `.vscode/` (VS Code). Das sind lokale Einstellungen deiner IDE und gehören nicht ins Repository. Deshalb immer nur die eigene Datei angeben und nicht `git add .` verwenden.
 
### Schritt 9: Commit erstellen
```
git commit -m "Steckbrief von <Vorname> hinzugefügt"
```
 
### Schritt 10: Branch auf GitHub hochladen
```
git push -u origin feature/<vorname>
```
Dein Branch liegt jetzt auch auf GitHub. `-u` merkt sich die Verbindung, beim nächsten Mal reicht `git push`.
 
---
 
## Teil 2: Pull Request auf GitHub
 
### Schritt 1: Pull Request erstellen
1. Im Browser das Repo öffnen. Oben erscheint ein gelber Hinweis mit deinem Branch → **Compare & pull request**.
2. Titel: z. B. „Steckbrief Lucija“. Beschreibung: ein Satz, was du geändert hast.
3. Rechts bei **Reviewers** auf das Zahnrad klicken und **eine andere Person** auswählen.
4. **Create pull request** klicken.
Dein PR ist jetzt unter dem Reiter **Pull requests** für alle sichtbar.
 
### Schritt 2: Fremden Pull Request reviewen
1. Reiter **Pull requests** → den PR öffnen, bei dem du als Reviewer eingetragen bist.
2. Reiter **Files changed** → Datei ansehen. Optional: auf eine Zeile klicken und einen Kommentar schreiben.
3. Oben rechts **Review changes** → **Approve** → **Submit review**.
So prüfen wir später jeden Code, bevor er nach `main` kommt. Das steht auch in unserer [[Definition of Done]].
 
### Schritt 3: Eigenen Pull Request mergen
Sobald dein PR freigegeben ist: im PR unten **Merge pull request** → **Confirm merge** → danach **Delete branch**.
 
Deine Datei ist jetzt in `main`. Auf der Startseite des Repos siehst du sie im Ordner `team`.
 
### Schritt 4: Lokalen Stand aktualisieren
```
git switch main
git pull
```
Im Ordner `team` siehst du jetzt auch die Steckbriefe der anderen.
 
---
 
## Teil 3: Merge-Konflikt gemeinsam lösen
 
Diesen Teil machen wir gemeinsam mit zwei Freiwilligen, Person A und Person B. Alle anderen schauen zu und dürfen es danach selbst ausprobieren.
 
### Schritt 1: Beide legen einen Branch an
Beide sind auf dem aktuellen `main` (`git switch main`, `git pull`):
```
# Person A:
git switch -c motto/<vorname-a>
# Person B:
git switch -c motto/<vorname-b>
```
 
### Schritt 2: Beide schreiben ein anderes Motto
Beide öffnen `README.md` und ändern die Zeile mit dem Team-Motto, aber unterschiedlich:
```
# Person A schreibt:
Unser Team-Motto: Planen ist alles
# Person B schreibt:
Unser Team-Motto: Erst testen, dann mergen
```
 
### Schritt 3: Beide committen, pushen und erstellen einen Pull Request
```
git add README.md
git commit -m "Team-Motto eingetragen"
git push -u origin motto/<vorname>
```
Dann wie in Teil 2 einen Pull Request erstellen.
 
### Schritt 4: PR von Person A wird zuerst gemergt
Person A mergt ihren PR. Jetzt zeigt der PR von Person B: **„This branch has conflicts that must be resolved“**. Git weiß nicht, welches Motto gelten soll, weil beide dieselbe Zeile geändert haben.
 
### Schritt 5: Person B holt sich den neuen Stand von main
```
git switch main
git pull
git switch motto/<vorname-b>
git merge main
```
Git meldet `CONFLICT (content): Merge conflict in README.md`.
 
### Schritt 6: Konflikt-Markierungen verstehen
Person B öffnet `README.md`. Dort steht jetzt so etwas:
```
<<<<<<< HEAD
Unser Team-Motto: Erst testen, dann mergen
=======
Unser Team-Motto: Planen ist alles
>>>>>>> main
```
Oben (`HEAD`) steht die eigene Version von Person B, unten die Version aus `main` von Person A.
 
### Schritt 7: Entscheiden und abschließen
Den Text so ändern, wie er am Ende sein soll, z. B. „Unser Team-Motto: Planen ist alles, dann testen und mergen“. Das geht in jedem Editor von Hand.
 
> [!IMPORTANT]
> Alle Zeilen mit `<<<<<<<`, `=======` und `>>>>>>>` müssen weg sein.
 
Die IDEs helfen dabei auch:
 
| IDE | Hilfe beim Konflikt |
|---|---|
| IntelliJ | **Git → Resolve Conflicts** → Datei auswählen → **Merge**. Links die eigene Version, rechts die aus main, in der Mitte das Ergebnis. |
| Eclipse | Rechtsklick auf die Datei → **Team → Merge Tool** |
| VS Code | Über dem Konflikt erscheinen Links: **Accept Current Change** (eigene), **Accept Incoming Change** (aus main), **Accept Both Changes** |
 
Speichern, dann:
```
git add README.md
git commit -m "Merge-Konflikt beim Team-Motto gelöst"
git push
```
Der PR von Person B zeigt jetzt keinen Konflikt mehr und kann wie gewohnt reviewt und gemergt werden.
 
---
 
## Was wir daraus mitnehmen
- Konflikte sind normal und kein Fehler. Sie entstehen, wenn zwei Personen dieselbe Stelle ändern.
- Weniger Konflikte gibt es, wenn man **vor dem Arbeiten immer `git pull`** macht und Branches klein und kurz hält.
- Vor dem Mergen einen Blick auf den PR werfen, ob GitHub einen Konflikt anzeigt.
---
 
Siehe auch: [[Git-und-GitHub-Workflow]] · [[Definition of Done]]
