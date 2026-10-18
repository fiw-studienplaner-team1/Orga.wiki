<html><head></head><body><h1>Git-Katalog: Befehle zum Kopieren</h1>
<p>Alle Befehle gibst du im <strong>Terminal</strong> ein (in IntelliJ: unten links <strong>Terminal</strong>, oder <code>Alt+F12</code>).
Text in spitzen Klammern wie <code>&lt;branch&gt;</code> ersetzt du durch deinen eigenen Wert, ohne die Klammern.</p>
<p>Im echten Projekt gelten zuerst die Regeln aus dem <strong>Git-Workflow</strong> im Team-Wiki (Branch-Namen, Commit-Nachrichten, Merge-Art).</p>
<h2>Inhalt</h2>
<ol>
<li><a href="https://claude.ai/chat/0b11bf18-b847-430a-9db7-5eaaa0652dfb#1-der-standard-ablauf-in-10-zeilen">Der Standard-Ablauf in 10 Zeilen</a></li>
<li><a href="https://claude.ai/chat/0b11bf18-b847-430a-9db7-5eaaa0652dfb#2-wo-bin-ich-im-terminal-navigieren">Wo bin ich? Im Terminal navigieren</a></li>
<li><a href="https://claude.ai/chat/0b11bf18-b847-430a-9db7-5eaaa0652dfb#3-einmal-pro-repo-einrichten">Einmal pro Repo einrichten</a></li>
<li><a href="https://claude.ai/chat/0b11bf18-b847-430a-9db7-5eaaa0652dfb#4-%C3%A4nderungen-ansehen">Änderungen ansehen</a></li>
<li><a href="https://claude.ai/chat/0b11bf18-b847-430a-9db7-5eaaa0652dfb#5-branches">Branches</a></li>
<li><a href="https://claude.ai/chat/0b11bf18-b847-430a-9db7-5eaaa0652dfb#6-commit-und-push">Commit und Push</a></li>
<li><a href="https://claude.ai/chat/0b11bf18-b847-430a-9db7-5eaaa0652dfb#7-pull-neuen-stand-von-github-holen">Pull: neuen Stand von GitHub holen</a></li>
<li><a href="https://claude.ai/chat/0b11bf18-b847-430a-9db7-5eaaa0652dfb#8-pull-request-erstellen-pr%C3%BCfen-mergen-schlie%C3%9Fen">Pull Request: erstellen, prüfen, mergen, schließen</a></li>
<li><a href="https://claude.ai/chat/0b11bf18-b847-430a-9db7-5eaaa0652dfb#9-aufr%C3%A4umen-nach-dem-merge-oder-schlie%C3%9Fen">Aufräumen nach dem Merge oder Schließen</a></li>
<li><a href="https://claude.ai/chat/0b11bf18-b847-430a-9db7-5eaaa0652dfb#10-merge-konflikte-l%C3%B6sen">Merge-Konflikte lösen</a></li>
<li><a href="https://claude.ai/chat/0b11bf18-b847-430a-9db7-5eaaa0652dfb#11-r%C3%BCckg%C3%A4ngig-machen">Rückgängig machen</a></li>
<li><a href="https://claude.ai/chat/0b11bf18-b847-430a-9db7-5eaaa0652dfb#12-gitignore">.gitignore</a></li>
<li><a href="https://claude.ai/chat/0b11bf18-b847-430a-9db7-5eaaa0652dfb#13-github-action-einbauen">GitHub Action einbauen</a></li>
<li><a href="https://claude.ai/chat/0b11bf18-b847-430a-9db7-5eaaa0652dfb#14-fehlermeldungen-und-was-hilft">Fehlermeldungen und was hilft</a></li>
<li><a href="https://claude.ai/chat/0b11bf18-b847-430a-9db7-5eaaa0652dfb#15-vorlagen-commit-nachricht-und-pr-beschreibung">Vorlagen: Commit-Nachricht und PR-Beschreibung</a></li>
<li><a href="https://claude.ai/chat/0b11bf18-b847-430a-9db7-5eaaa0652dfb#16-begriffe-kurz-erkl%C3%A4rt">Begriffe kurz erklärt</a></li>
</ol>
<hr>
<h2>1. Der Standard-Ablauf in 10 Zeilen</h2>
<p>So arbeitest du an jeder Aufgabe:</p>
<pre><code class="language-bash">git switch main                      # auf main wechseln
git pull                             # neuesten Stand holen
git switch -c feature/&lt;name&gt;         # neuen Branch anlegen
# ... Dateien ändern und speichern ...
git status                           # sehen, was sich geändert hat
git add &lt;datei&gt;                      # nur die eigenen Dateien vormerken
git commit -m "Was ich geändert habe"
git push -u origin feature/&lt;name&gt;    # beim ersten Push mit -u, danach nur git push
# auf GitHub: Pull Request erstellen, Reviewer eintragen
# nach dem Merge: aufräumen (siehe Abschnitt 9)
</code></pre>
<hr>
<h2>2. Wo bin ich? Im Terminal navigieren</h2>
<pre><code class="language-bash">pwd              # zeigt den aktuellen Ordner
ls               # zeigt den Inhalt (Windows: dir)
ls -a            # zeigt auch versteckte Dateien, z. B. .git und .gitignore
cd &lt;ordner&gt;      # in einen Ordner hineingehen
cd ..            # einen Ordner nach oben
cd ../..         # zwei Ordner nach oben
cd ~             # in den Home-Ordner
cd -             # zurück in den vorherigen Ordner
</code></pre>
<p>Prüfen, ob ich in einem Git-Repo bin:</p>
<pre><code class="language-bash">git status
</code></pre>
<p>Kommt <code>fatal: not a git repository</code>, bin ich im falschen Ordner. Mit <code>pwd</code> und <code>ls -a</code> suchen, wo der Ordner <code>.git</code> liegt. Das ist der Hauptordner des Repos.</p>
<hr>
<h2>3. Einmal pro Repo einrichten</h2>
<p>Repo klonen (nur beim ersten Mal):</p>
<pre><code class="language-bash">cd ~/Documents
git clone https://github.com/&lt;organisation&gt;/&lt;repo&gt;.git
cd &lt;repo&gt;
</code></pre>
<p>Name und HTW-E-Mail für <strong>dieses</strong> Repo einstellen (ohne <code>--global</code>):</p>
<pre><code class="language-bash">git config user.name "Vorname Nachname"
git config user.email "vorname.nachname@student.htw-berlin.de"
</code></pre>
<p>Kontrolle:</p>
<pre><code class="language-bash">git config user.name
git config user.email
git remote -v        # zeigt, mit welchem GitHub-Repo das Repo verbunden ist
</code></pre>
<p>Das muss nach <strong>jedem</strong> <code>git clone</code> im neuen Repo einmal gemacht werden. Sonst werden Commits mit der privaten E-Mail gemacht und nicht zugeordnet.</p>
<p>Die E-Mail muss auch bei GitHub hinterlegt und bestätigt sein: <strong>GitHub → Settings → Emails</strong>.</p>
<hr>
<h2>4. Änderungen ansehen</h2>
<pre><code class="language-bash">git status                           # was ist neu, geändert, vorgemerkt?
git diff                             # Änderungen, die noch nicht vorgemerkt sind
git diff --staged                    # Änderungen, die vorgemerkt sind
git log --oneline -5                 # die letzten 5 Commits, kurz
git show                             # der letzte Commit mit seiner Änderung
git diff origin/main...HEAD --stat   # welche Dateien ändert mein Branch gegenüber main?
</code></pre>
<p>In langen Anzeigen verlässt du die Ansicht mit <code>q</code>.</p>
<p>So liest du <code>git status</code>:</p>

Abschnitt | Bedeutung
-- | --
Untracked files | Git kennt die Datei noch nicht
Changes not staged for commit | Datei geändert, aber noch nicht mit git add vorgemerkt
Changes to be committed | Vorgemerkt, wird beim nächsten Commit gespeichert

</body></html># Git-Katalog: Befehle zum Kopieren

Alle Befehle gibst du im **Terminal** ein (in IntelliJ: unten links **Terminal**, oder `Alt+F12`).
Text in spitzen Klammern wie `<branch>` ersetzt du durch deinen eigenen Wert, ohne die Klammern.

Im echten Projekt gelten zuerst die Regeln aus dem **Git-Workflow** im Team-Wiki (Branch-Namen, Commit-Nachrichten, Merge-Art).

## Inhalt

1. [[Der Standard-Ablauf in 10 Zeilen](https://claude.ai/chat/0b11bf18-b847-430a-9db7-5eaaa0652dfb#1-der-standard-ablauf-in-10-zeilen)](#1-der-standard-ablauf-in-10-zeilen)
2. [[Wo bin ich? Im Terminal navigieren](https://claude.ai/chat/0b11bf18-b847-430a-9db7-5eaaa0652dfb#2-wo-bin-ich-im-terminal-navigieren)](#2-wo-bin-ich-im-terminal-navigieren)
3. [[Einmal pro Repo einrichten](https://claude.ai/chat/0b11bf18-b847-430a-9db7-5eaaa0652dfb#3-einmal-pro-repo-einrichten)](#3-einmal-pro-repo-einrichten)
4. [[Änderungen ansehen](https://claude.ai/chat/0b11bf18-b847-430a-9db7-5eaaa0652dfb#4-%C3%A4nderungen-ansehen)](#4-änderungen-ansehen)
5. [[Branches](https://claude.ai/chat/0b11bf18-b847-430a-9db7-5eaaa0652dfb#5-branches)](#5-branches)
6. [[Commit und Push](https://claude.ai/chat/0b11bf18-b847-430a-9db7-5eaaa0652dfb#6-commit-und-push)](#6-commit-und-push)
7. [[Pull: neuen Stand von GitHub holen](https://claude.ai/chat/0b11bf18-b847-430a-9db7-5eaaa0652dfb#7-pull-neuen-stand-von-github-holen)](#7-pull-neuen-stand-von-github-holen)
8. [[Pull Request: erstellen, prüfen, mergen, schließen](https://claude.ai/chat/0b11bf18-b847-430a-9db7-5eaaa0652dfb#8-pull-request-erstellen-pr%C3%BCfen-mergen-schlie%C3%9Fen)](#8-pull-request-erstellen-prüfen-mergen-schließen)
9. [[Aufräumen nach dem Merge oder Schließen](https://claude.ai/chat/0b11bf18-b847-430a-9db7-5eaaa0652dfb#9-aufr%C3%A4umen-nach-dem-merge-oder-schlie%C3%9Fen)](#9-aufräumen-nach-dem-merge-oder-schließen)
10. [[Merge-Konflikte lösen](https://claude.ai/chat/0b11bf18-b847-430a-9db7-5eaaa0652dfb#10-merge-konflikte-l%C3%B6sen)](#10-merge-konflikte-lösen)
11. [[Rückgängig machen](https://claude.ai/chat/0b11bf18-b847-430a-9db7-5eaaa0652dfb#11-r%C3%BCckg%C3%A4ngig-machen)](#11-rückgängig-machen)
12. [[.gitignore](https://claude.ai/chat/0b11bf18-b847-430a-9db7-5eaaa0652dfb#12-gitignore)](#12-gitignore)
13. [[GitHub Action einbauen](https://claude.ai/chat/0b11bf18-b847-430a-9db7-5eaaa0652dfb#13-github-action-einbauen)](#13-github-action-einbauen)
14. [[Fehlermeldungen und was hilft](https://claude.ai/chat/0b11bf18-b847-430a-9db7-5eaaa0652dfb#14-fehlermeldungen-und-was-hilft)](#14-fehlermeldungen-und-was-hilft)
15. [[Vorlagen: Commit-Nachricht und PR-Beschreibung](https://claude.ai/chat/0b11bf18-b847-430a-9db7-5eaaa0652dfb#15-vorlagen-commit-nachricht-und-pr-beschreibung)](#15-vorlagen-commit-nachricht-und-pr-beschreibung)
16. [[Begriffe kurz erklärt](https://claude.ai/chat/0b11bf18-b847-430a-9db7-5eaaa0652dfb#16-begriffe-kurz-erkl%C3%A4rt)](#16-begriffe-kurz-erklärt)

---

## 1. Der Standard-Ablauf in 10 Zeilen

So arbeitest du an jeder Aufgabe:

```bash
git switch main                      # auf main wechseln
git pull                             # neuesten Stand holen
git switch -c feature/<name>         # neuen Branch anlegen
# ... Dateien ändern und speichern ...
git status                           # sehen, was sich geändert hat
git add <datei>                      # nur die eigenen Dateien vormerken
git commit -m "Was ich geändert habe"
git push -u origin feature/<name>    # beim ersten Push mit -u, danach nur git push
# auf GitHub: Pull Request erstellen, Reviewer eintragen
# nach dem Merge: aufräumen (siehe Abschnitt 9)
```

---

## 2. Wo bin ich? Im Terminal navigieren

```bash
pwd              # zeigt den aktuellen Ordner
ls               # zeigt den Inhalt (Windows: dir)
ls -a            # zeigt auch versteckte Dateien, z. B. .git und .gitignore
cd <ordner>      # in einen Ordner hineingehen
cd ..            # einen Ordner nach oben
cd ../..         # zwei Ordner nach oben
cd ~             # in den Home-Ordner
cd -             # zurück in den vorherigen Ordner
```

Prüfen, ob ich in einem Git-Repo bin:

```bash
git status
```

Kommt `fatal: not a git repository`, bin ich im falschen Ordner. Mit `pwd` und `ls -a` suchen, wo der Ordner `.git` liegt. Das ist der Hauptordner des Repos.

---

## 3. Einmal pro Repo einrichten

Repo klonen (nur beim ersten Mal):

```bash
cd ~/Documents
git clone https://github.com/<organisation>/<repo>.git
cd <repo>
```

Name und HTW-E-Mail für **dieses** Repo einstellen (ohne `--global`):

```bash
git config user.name "Vorname Nachname"
git config user.email "vorname.nachname@student.htw-berlin.de"
```

Kontrolle:

```bash
git config user.name
git config user.email
git remote -v        # zeigt, mit welchem GitHub-Repo das Repo verbunden ist
```

Das muss nach **jedem** `git clone` im neuen Repo einmal gemacht werden. Sonst werden Commits mit der privaten E-Mail gemacht und nicht zugeordnet.

Die E-Mail muss auch bei GitHub hinterlegt und bestätigt sein: **GitHub → Settings → Emails**.

---

## 4. Änderungen ansehen

```bash
git status                           # was ist neu, geändert, vorgemerkt?
git diff                             # Änderungen, die noch nicht vorgemerkt sind
git diff --staged                    # Änderungen, die vorgemerkt sind
git log --oneline -5                 # die letzten 5 Commits, kurz
git show                             # der letzte Commit mit seiner Änderung
git diff origin/main...HEAD --stat   # welche Dateien ändert mein Branch gegenüber main?
```

In langen Anzeigen verlässt du die Ansicht mit `q`.

So liest du `git status`:

| Abschnitt | Bedeutung |
| --- | --- |
| Untracked files | Git kennt die Datei noch nicht |
| Changes not staged for commit | Datei geändert, aber noch nicht mit `git add` vorgemerkt |
| Changes to be committed | Vorgemerkt, wird beim nächsten Commit gespeichert |

---

## 5. Branches

```bash
git branch                           # lokale Branches, aktueller mit *
git branch -r                        # Branches auf GitHub (origin/...)
git branch -vv                       # lokale Branches mit Verbindung zu GitHub
git branch --show-current            # Name des aktuellen Branches

git switch <branch>                  # auf einen Branch wechseln
git switch -c <neuer-branch>         # neuen Branch anlegen und wechseln
git switch -c <neuer-branch> origin/main   # neuen Branch auf Basis von origin/main

git branch -m <neuer-name>           # aktuellen Branch umbenennen
```

Einen Branch von jemand anderem lokal ansehen (zum Prüfen eines PR):

```bash
git fetch
git switch <branch-der-anderen>
```

Danach zurück: `git switch main`.

Branch löschen:

```bash
git branch -d <branch>               # lokal löschen (nur wenn schon gemergt)
git branch -D <branch>               # lokal löschen, erzwingen (z. B. nach geschlossenem PR)
git push origin --delete <branch>    # auf GitHub löschen
git fetch --prune                    # veraltete origin/...-Einträge aufräumen
```

Man kann nie den Branch löschen, auf dem man gerade ist. Vorher mit `git switch main` wechseln.

---

## 6. Commit und Push

### Vormerken und committen

```bash
git add <datei>                      # eine Datei vormerken
git add <ordner>/<datei>             # Datei mit Pfad vormerken
git status                           # kontrollieren
git commit -m "Kurze Beschreibung"
```

Wichtig:

- Immer nur die **eigenen** Dateien vormerken. Kein `git add .`, sonst kommen z. B. `.idea/` oder andere lokale Dateien mit.
- Der Pfad hängt davon ab, wo ich im Terminal bin. Im Hauptordner `git add team/elwira.md`, im Ordner `team` nur `git add elwira.md`.
- `git add` ist **kein** Commit. Es merkt die Datei nur vor. Erst `git commit` speichert sie lokal.
- Vorher kurz `git config user.email` prüfen.

### Hochladen

```bash
git push -u origin <branch>          # erster Push eines neuen Branches, speichert die Verbindung
git push                             # alle weiteren Pushes auf demselben Branch
```

`-u` brauche ich pro Branch nur einmal. Ohne `-u` beim ersten Push kommt `has no upstream branch`.

Verbindung nachträglich setzen:

```bash
git branch --set-upstream-to=origin/<branch> <branch>
```

### Reihenfolge merken

1. `git add` = Datei in den Warenkorb legen
2. `git commit` = Warenkorb lokal speichern
3. `git push` = zu GitHub hochladen, erst dann sehen es die anderen

---

## 7. Pull: neuen Stand von GitHub holen

```bash
git pull                             # holen und in den aktuellen Branch einfügen
git fetch                            # nur holen, nichts verändern
git log HEAD..origin/<branch> --oneline   # was ist auf GitHub neu?
```

`git pull` ist `git fetch` plus einfügen.

Vorher eigene Änderungen committen oder zur Seite legen:

```bash
git stash                            # Änderungen zur Seite legen
git pull
git stash pop                        # Änderungen wieder holen
```

### Meldung "divergent branches"

Lokal und auf GitHub gibt es unterschiedliche neue Commits. Git fragt, wie es zusammenführen soll. Die einfache Variante ist ein Merge:

```bash
git pull --no-rebase                 # einmalig, ändert keine Einstellung
```

Oder nur für dieses Repo festlegen:

```bash
git config pull.rebase false
git pull
```

Ohne `--global`, damit es nur in diesem Repo gilt.

### Lokalen Stand komplett durch GitHub ersetzen

**Achtung: Das löscht lokale Commits und nicht gespeicherte Änderungen an bekannten Dateien. Es ist nicht rückgängig zu machen.**

```bash
git branch backup                    # Sicherheitsnetz: aktuellen Stand sichern
git fetch
git reset --hard origin/<branch>
```

Neue, noch nicht verfolgte Dateien (Untracked) bleiben erhalten.

---

## 8. Pull Request: erstellen, prüfen, mergen, schließen

### Erstellen

1. Branch pushen (`git push -u origin <branch>`).
2. Im Terminal steht ein Link `.../pull/new/<branch>`. Öffnen. Oder im Repo auf **Compare & pull request** klicken.
3. Titel und Beschreibung ausfüllen (Vorlage in Abschnitt 15).
4. Rechts bei **Reviewers** auf das Zahnrad klicken und eine andere Person wählen.
5. **Create pull request** klicken.

Vor dem Erstellen den Diff ansehen (Reiter **Files changed**). Es soll nur drinstehen, was drinstehen soll, und keine Dateien wie `.idea/`.

### Nachträglich ändern

- Titel: Stift-Symbol neben dem Titel.
- Beschreibung: drei Punkte oben rechts am Text, dann **Edit**.
- Reviewer: Zahnrad rechts bei **Reviewers**. Das geht jederzeit, solange der PR nicht gemergt ist.
- Code ändern: lokal korrigieren, dann

```bash
git add <datei>
git commit -m "Korrektur"
git push
```

Der PR aktualisiert sich automatisch.

Im PR-Diff ist bei einer neuen Datei immer alles grün. Die einzelne Korrektur siehst du im Reiter **Commits** beim neuesten Commit.

### Fremden PR prüfen

1. PR öffnen, Reiter **Files changed**.
2. Optional: Auf das `+` neben einer Zeile klicken und einen Kommentar schreiben.
   - **Comment** schickt den Kommentar sofort einzeln ab.
   - **Start a review** sammelt Kommentare zuerst nur bei dir, sie werden erst mit **Submit review** sichtbar.
3. Oben rechts **Review changes** klicken:
   - **Comment**: nur Anmerkungen
   - **Approve**: passt, von mir aus mergen
   - **Request changes**: es muss noch etwas geändert werden
4. **Submit review** klicken. Das Textfeld ist optional, ein Satz reicht ("Passt, nur eine Datei geändert").

Wenn ich den Branch selbst ausprobieren will:

```bash
git fetch
git switch <branch-der-anderen>
# ausprobieren, Tests laufen lassen
git switch main
```

### Mergen (eigenen PR, nach Freigabe)

1. Im PR unten **Merge pull request** klicken. Den Pfeil daneben **nicht** ändern, solange das Team nichts anderes festgelegt hat.
2. **Confirm merge** klicken.
3. **Delete branch** klicken.

Die drei Merge-Arten:

| Art | Was passiert |
| --- | --- |
| Create a merge commit | Alle Commits kommen auf `main`, dazu ein Merge-Commit. Das ist der Standard bei uns. |
| Squash and merge | Alle Commits des PR werden zu einem einzigen zusammengefasst. |
| Rebase and merge | Commits kommen einzeln und ohne Merge-Commit auf `main`, mit neuen Hashes. |

### Schließen ohne Mergen (z. B. Test-PR)

1. Im PR ganz unten **Close pull request** klicken. **Nicht** auf Merge klicken.
2. Danach **Delete branch** klicken.
3. Lokal aufräumen (Abschnitt 9).

---

## 9. Aufräumen nach dem Merge oder Schließen

Nach einem **Merge**:

```bash
git switch main
git pull
git branch -d <branch>               # lokalen Branch löschen
git fetch --prune                    # veraltete Einträge entfernen
```

Nach dem **Schließen ohne Merge**:

```bash
git switch main
git pull
git branch -D <branch>               # großes D, weil der Branch nie gemergt wurde
git fetch --prune
```

Den Branch auf GitHub löschen, falls das noch nicht über **Delete branch** passiert ist:

```bash
git push origin --delete <branch>
```

Vorher prüfen, ob auf dem Branch noch Arbeit liegt:

```bash
git log origin/<branch> --oneline -3
```

Mit dem Branch sind auch alle Dateien weg, die nur dort lagen. Wichtiges vorher woanders sichern.

Kontrolle:

```bash
git branch                           # nur noch die gewünschten lokalen Branches
git branch -r                        # keine gelöschten origin/... mehr
```

---

## 10. Merge-Konflikte lösen

Ein Konflikt entsteht, wenn zwei Personen dieselbe Stelle geändert haben. Das ist normal und kein Fehler.

Neuen Stand von `main` auf den eigenen Branch holen:

```bash
git switch main
git pull
git switch <mein-branch>
git merge main
```

Git meldet `CONFLICT (content): Merge conflict in <datei>`.

Die Datei öffnen. Dort steht:

```
<<<<<<< HEAD
meine Version
=======
Version aus main
>>>>>>> main
```

1. Entscheiden, was am Ende drinstehen soll, und den Text von Hand so bearbeiten.
2. **Alle** Zeilen mit `<<<<<<<`, `=======` und `>>>>>>>` löschen.
3. Speichern und abschließen:

```bash
git add <datei>
git commit -m "Merge-Konflikt gelöst"
git push
```

In IntelliJ geht es auch per **Git → Resolve Conflicts**. Dort ist links die eigene Version, rechts die aus `main`, in der Mitte das Ergebnis.

Wenn ich mich verrannt habe, kann ich den Merge abbrechen:

```bash
git merge --abort
```

Konflikte werden seltener, wenn man **vor dem Arbeiten immer `git pull`** macht und Branches klein und kurz hält.

---

## 11. Rückgängig machen

```bash
git restore --staged <datei>         # Datei aus dem Vormerken nehmen (git add rückgängig)
git restore <datei>                  # Änderungen an der Datei verwerfen (Achtung: weg!)
git reset --soft HEAD~1              # letzten Commit zurücknehmen, Änderungen bleiben vorgemerkt
git stash                            # Änderungen zur Seite legen
git stash list                       # was liegt zur Seite?
git stash pop                        # zur Seite gelegte Änderungen zurückholen
```

`git reset --soft HEAD~1` nur benutzen, wenn der Commit **noch nicht gepusht** ist.

Niemals `git push --force` benutzen, ohne es im Team abgesprochen zu haben. Es überschreibt Commits auf GitHub und kann die Arbeit anderer kaputtmachen.

Eine Datei verschieben oder löschen, die Git schon kennt:

```bash
git mv <alter-pfad> <neuer-pfad>
git rm <datei>
```

Danach committen und pushen.

---

## 12. .gitignore

Die `.gitignore` sagt Git, welche Dateien nicht ins Repo gehören (persönliche IDE-Einstellungen, Build-Ordner).

Prüfen, ob es im Hauptordner schon eine gibt:

```bash
cat .gitignore
```

Typische Einträge:

```
.idea/
*.iml
.vscode/
.DS_Store
target/
build/
node_modules/
```

Wichtig:

- IntelliJ legt selbst eine `.gitignore` **im** Ordner `.idea` an. Die ignoriert nur ein paar Dateien darin, aber nicht den Ordner `.idea/` selbst.
- Eine `.gitignore` im Hauptordner gilt für alle im Team. Änderungen laufen über Branch und Pull Request.
- Sie wirkt nur für Dateien, die Git noch nicht verfolgt. Wenn `.idea/` schon einmal committed wurde:

```bash
git rm -r --cached .idea
```

Nur für mich lokal ignorieren, ohne das Team zu betreffen:

```bash
echo ".idea/" >> .git/info/exclude
```

---

## 13. GitHub Action einbauen

Eine GitHub Action ist ein automatischer Check, der bei einem Pull Request startet. Das Ergebnis ist ein grüner Haken oder ein rotes Kreuz.

Die Datei muss genau hier liegen:

```
.github/workflows/<name>.yml
```

Beispiel: Steckbriefe im Ordner `team` prüfen.

```bash
mkdir -p .github/workflows
cat > .github/workflows/steckbrief-check.yml << 'EOF'
name: Steckbrief-Check
on: pull_request

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Steckbriefe prüfen
        run: |
          for f in team/*.md; do
            if [ ! -s "$f" ]; then echo "Datei ist leer: $f"; exit 1; fi
            if ! head -n 1 "$f" | grep -q '^# '; then
              echo "Erste Zeile muss mit '# Name' beginnen: $f"; exit 1
            fi
          done
          echo "Alle Steckbriefe sind in Ordnung"
EOF
```

Dann wie immer: eigener Branch, `git add .github/workflows/steckbrief-check.yml`, Commit, Push, Pull Request.

Ergebnis ansehen: im PR unten, im Reiter **Checks** oder im Repo unter **Actions**.

Beispiele für echte Projekte (nur der `run`-Teil ändert sich):

```yaml
# Backend (Java, Maven)
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '21'
      - run: mvn test
```

```yaml
# Frontend (Node)
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npm test
```

Wichtig:

- YAML ist empfindlich bei Einrückungen.
- Eine Action im gemeinsamen Repo betrifft alle PRs, sobald sie in `main` ist. Vorher im Team absprechen. Zum Ausprobieren den PR **nicht mergen**, sondern schließen.
- Zum Testen des roten Falls eine leere Datei `team/test.md` anlegen und pushen, danach wieder entfernen.

---

## 14. Fehlermeldungen und was hilft

| Meldung | Bedeutung | Lösung |
| --- | --- | --- |
| `fatal: not a git repository` | Ich bin im falschen Ordner | `pwd`, `ls -a`, in den Hauptordner des Repos wechseln |
| `You have divergent branches` | Lokal und GitHub haben unterschiedliche neue Commits | `git pull --no-rebase` |
| `There is no tracking information` / `has no upstream branch` | Branch ist nicht mit GitHub verbunden | `git push -u origin <branch>` oder `git pull origin <branch>` |
| `rejected ... non-fast-forward` | Auf GitHub gibt es Commits, die lokal fehlen | `git fetch`, dann `git pull --no-rebase origin <branch>` |
| `refusing to merge unrelated histories` | Die beiden Branches haben keinen gemeinsamen Ursprung | Nicht erzwingen. Stattdessen den Branch auf GitHub prüfen und im Zweifel einen neuen Branch-Namen nehmen (`git branch -m <neuer-name>`, dann pushen) oder den belegten Remote-Branch nach Rücksprache löschen |
| `CONFLICT ... Merge conflict in ...` | Zwei Personen haben dieselbe Stelle geändert | Abschnitt 10 |
| `pathspec '...' did not match any files` | Falscher Pfad oder falscher Ordner | `pwd` und `git status` prüfen, Pfad anpassen |
| `push declined due to email privacy restrictions` | Die E-Mail im Commit ist nicht die bei GitHub bestätigte | `git config user.email` prüfen und setzen, siehe Abschnitt 3 |
| `Please tell me who you are` | Name und E-Mail sind nicht eingestellt | Abschnitt 3 |
| Check im PR erscheint nicht | Datei liegt am falschen Ort oder Actions sind aus | Pfad `.github/workflows/` prüfen, im Reiter **Actions** nachsehen |

---

## 15. Vorlagen: Commit-Nachricht und PR-Beschreibung

### Commit-Nachricht

Kurz, in der Gegenwart oder im Imperativ, sagt was geändert wurde:

```
Steckbrief von Elwira hinzugefügt
Validierung für E-Mail-Feld ergänzt
Tippfehler in README korrigiert
```

Verbreitet sind auch Präfixe: `feat:`, `fix:`, `docs:`, `refactor:`. Was bei uns gilt, steht im Git-Workflow im Wiki.

### PR-Beschreibung (kurzes Template)

Datei im Repo: `.github/pull_request_template.md`

```markdown
## Was & Warum?
<!-- Kurz: was geändert, wozu. Closes #123 (falls es ein Issue gibt) -->

## Testen
<!-- Wie kann man es prüfen? -->

## Checkliste
- [ ] Lokale Tests laufen durch
- [ ] Code ist selbst reviewt
- [ ] Doku wurde angepasst (falls nötig)
```

Ausgefülltes Beispiel:

```markdown
## Was & Warum?
Steckbrief von Elwira als `team/elwira.md` hinzugefügt.

## Testen
1. Im Branch `feature/elwira` die Datei `team/elwira.md` öffnen
2. Erwartet: Die Datei existiert und enthält den Steckbrief. Es wurden keine anderen Dateien geändert.

## Checkliste
- [x] Lokale Tests laufen durch (keine Tests vorhanden)
- [x] Code ist selbst reviewt (Diff in "Files changed" geprüft)
- [x] Doku wurde angepasst (nicht nötig)
```

Kästchen nur abhaken, wenn es wirklich geprüft ist.

`Closes #42` verknüpft den PR mit Issue 42 und schließt es automatisch beim Merge. Nur schreiben, wenn es das Issue wirklich gibt.

---

## 16. Begriffe kurz erklärt

| Begriff | Bedeutung |
| --- | --- |
| Repo | Der Projektordner, den Git verwaltet |
| Clone | Eine Kopie des Repos von GitHub auf meinen Laptop holen |
| Branch | Eine eigene Arbeitslinie, damit `main` unverändert bleibt |
| main | Der Hauptbranch mit dem gemeinsamen, geprüften Stand |
| origin | Der Name für das Repo auf GitHub |
| Staging / add | Eine Änderung für den nächsten Commit vormerken |
| Commit | Eine gespeicherte Änderung in der lokalen Historie |
| Push | Commits zu GitHub hochladen |
| Fetch | Neuigkeiten von GitHub holen, ohne den eigenen Branch zu ändern |
| Pull | Fetch plus direkt in den eigenen Branch einfügen |
| Merge | Zwei Branches zusammenführen, mit einem zusätzlichen Merge-Commit |
| Rebase | Eigene Commits neu auf den aktuellen Stand setzen, ohne Merge-Commit. Nur für Commits, die noch nicht gepusht sind. Wir nutzen Merge. |
| Pull Request (PR) | Bitte, einen Branch nach `main` zu übernehmen, mit Review |
| Review | Eine andere Person prüft den PR und gibt ihn frei |
| Diff | Der Unterschied zwischen zwei Ständen, rot = entfernt, grün = hinzugefügt |
| Konflikt | Zwei Personen haben dieselbe Stelle geändert, Git braucht eine Entscheidung |
| Upstream / Tracking | Die gespeicherte Verbindung zwischen lokalem Branch und Branch auf GitHub |
| Untracked | Git kennt die Datei noch nicht |
| .gitignore | Liste von Dateien und Ordnern, die Git ignoriert |
| GitHub Action | Automatischer Check, der bei einem PR startet |
| YAML | Das Dateiformat, in dem eine GitHub Action beschrieben wird |