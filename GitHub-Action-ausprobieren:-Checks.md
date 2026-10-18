# GitHub Action ausprobieren: Anleitung in einfacher Sprache

Diese Anleitung zeigt Schritt für Schritt, wie ich einen **automatischen Check** (GitHub Action) in ein Repo einbaue und teste.

Ich habe das im Übungs-Repo `git-uebung` gemacht. Im echten Projekt geht es genauso, nur der Check ist dann ein anderer (siehe ganz unten).

---

## 1. Was ist das?

Eine **GitHub Action** ist ein kleines Programm, das GitHub **von allein** startet, zum Beispiel wenn jemand einen Pull Request öffnet.

Das Programm prüft etwas. Danach zeigt GitHub:

- **grüner Haken** = alles in Ordnung
- **rotes Kreuz** = etwas stimmt nicht

Mein Test-Check prüft die Steckbriefe im Ordner `team`:

1. Die Datei ist **nicht leer**.
2. Die erste Zeile beginnt mit einer Überschrift, zum Beispiel `# Elwira`.

---

## 2. Wörter kurz erklärt

| Wort | Das heißt |
| --- | --- |
| Branch | Eine eigene Arbeitskopie, damit `main` unverändert bleibt |
| Commit | Ich speichere meine Änderung in Git (lokal bei mir) |
| Push | Ich lade meine Commits auf GitHub hoch |
| Pull Request (PR) | Ich bitte darum, meine Änderung nach `main` zu übernehmen |
| Check | Ein automatischer Test, der im PR angezeigt wird |
| YAML | Das Dateiformat, in dem eine GitHub Action beschrieben wird |

---

## 3. Das brauche ich vorher

- Das Repo ist auf meinem Laptop (geklont).
- Name und HTW-E-Mail sind im Repo eingestellt. Kontrolle: `git config user.email`
- Ich öffne das Terminal in IntelliJ (unten links **Terminal**, oder `Alt+F12`).

---

## 4. Schritt für Schritt: Check einbauen

### Schritt 1: In den Hauptordner gehen

```
cd ..
pwd
```

`cd ..` geht einen Ordner nach oben. `pwd` zeigt, wo ich bin. Der Pfad soll mit `/git-uebung` enden.

Wenn ich schon im Hauptordner bin, brauche ich `cd ..` nicht.

### Schritt 2: Neuen Branch von `main` anlegen

```
git switch main
git pull
git switch -c feature/actions-test
```

- `git pull` holt den neuesten Stand von GitHub.
- `git switch -c` legt einen neuen Branch an und wechselt dorthin.

### Schritt 3: Ordner und Datei anlegen

Die Datei muss genau hier liegen:

```
.github/workflows/steckbrief-check.yml
```

Wenn sie woanders liegt, startet GitHub sie nicht.

Im Terminal geht es so (den ganzen Block auf einmal einfügen, auch die letzte Zeile `EOF`):

```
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

Kontrolle, ob die Datei da ist:

```
cat .github/workflows/steckbrief-check.yml
```

Alternativ kann ich die Datei auch in IntelliJ von Hand anlegen und den Text hineinkopieren.

**Wichtig bei YAML:** Die Einrückungen (Leerzeichen am Zeilenanfang) müssen genau stimmen. Sonst funktioniert die Datei nicht.

### Schritt 4: Datei vormerken, committen, pushen

```
git add .github/workflows/steckbrief-check.yml
git status
git commit -m "Steckbrief-Check als GitHub Action hinzugefügt"
git push -u origin feature/actions-test
```

- Ich füge **nur diese eine Datei** hinzu. Nicht `git add .`, sonst kommt der Ordner `.idea` mit.
- Bei `git status` soll nur die neue Datei unter "Changes to be committed" stehen.
- `-u` brauche ich nur beim **ersten** Push eines neuen Branches. Es merkt sich die Verbindung zu GitHub. Danach reicht `git push`.

### Schritt 5: Pull Request erstellen

1. Den Link aus dem Terminal öffnen (`.../pull/new/feature/actions-test`). Oder auf GitHub auf **Compare & pull request** klicken.
2. Titel eintragen, zum Beispiel "Steckbrief-Check (Test)".
3. Beschreibung eintragen. Wichtig: **Bitte nicht mergen, das ist nur ein Test.**
4. **Create pull request** klicken.

### Schritt 6: Ergebnis ansehen

- Nach etwa 10 bis 30 Sekunden erscheint der Check unten im PR.
- Mehr Details: oben auf den Reiter **Checks** oder im Repo auf **Actions** klicken, dann den Lauf öffnen.
- Erwartet: **grüner Haken** und die Meldung "Alle Steckbriefe sind in Ordnung".

---

## 5. Test mit einer falschen Datei (roter Fall)

Ich will sehen, dass der Check auch **rot** werden kann. Dafür lege ich eine leere Datei an.

Im Hauptordner:

```
git branch --show-current
touch team/test.md
git add team/test.md
git status
git commit -m "Leere Testdatei für roten Check"
git push
```

- Bei `git branch --show-current` muss `feature/actions-test` stehen.
- Wenn ich schon im Ordner `team` bin, heißt es nur `touch test.md` und `git add test.md`.

Erwartet: Der Check wird **rot** und meldet `Datei ist leer: team/test.md`.

Danach wieder entfernen:

```
git rm team/test.md
git commit -m "Testdatei entfernt"
git push
```

Erwartet: Der Check wird wieder **grün**.

**Zweiter Fehlerfall (optional):** Eine Datei mit Text, aber ohne Überschrift.

```
echo "Hallo" > team/test2.md
```

Erwartet: `Erste Zeile muss mit '# Name' beginnen`.

---

## 6. Aufräumen

- Den Test-PR **nicht mergen**. Sonst läuft der Check bei allen anderen PRs im Team mit.
- Auf GitHub im PR unten auf **Close pull request** klicken.
- Danach **Delete branch** klicken.
- Lokal aufräumen:

```
git switch main
git pull
git fetch --prune
```

---

## 7. Wenn etwas nicht klappt

| Problem | Das kann helfen |
| --- | --- |
| Im Reiter **Checks** steht nichts | Kurz warten und die Seite neu laden. Dann prüfen, ob die Datei genau unter `.github/workflows/` liegt (im PR unter **Files changed** nachsehen). |
| Datei liegt im falschen Ordner | Auf demselben Branch verschieben (`git mv alter-pfad .github/workflows/steckbrief-check.yml`), committen, pushen. Der PR aktualisiert sich selbst. |
| Im Reiter **Actions** steht, dass Workflows aus sind | Das kann nur ein Admin der Organisation unter **Settings → Actions** ändern. Im Team Bescheid sagen. |
| `no upstream branch` beim Push | Beim ersten Push `-u` benutzen: `git push -u origin feature/actions-test` |
| `fatal: not a git repository` | Ich bin im falschen Ordner. Mit `pwd` und `ls -a` prüfen, ob dort ein `.git` liegt. |
| Warnung "Node.js 20 is deprecated" | Nur ein Hinweis von GitHub. Der Check funktioniert trotzdem. |

---

## 8. Für das echte Projekt

Das Gerüst bleibt gleich: gleiche Datei, gleicher Ordner, gleiche Schritte. Nur der Teil unter `run:` ändert sich. Statt der Steckbrief-Prüfung starte ich die echten Tests.

Beispiel für das Backend (Java, Maven):

```yaml
name: Tests
on: pull_request

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '21'
      - run: mvn test
```

Beispiel für das Frontend (Node):

```yaml
name: Frontend-Tests
on: pull_request

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npm test
```

Die Versionen (Java 21, Node 20) müssen zu dem passen, was das Projekt wirklich nutzt.

**Vorher im Team klären:**

- Welche Checks sollen laufen (Tests, Build, Code-Stil)?
- Darf `main` erst gemergt werden, wenn der Check grün ist? Das stellt man unter **Settings → Branches** ein.
- Es ändert alle PRs im Repo. Deshalb immer über Branch und Pull Request einführen und kurz im Team absprechen.

---

## 9. Kurz-Spickzettel

```
git switch main
git pull
git switch -c feature/<name>
# Datei anlegen oder ändern
git add <datei>
git status
git commit -m "Was ich geändert habe"
git push -u origin feature/<name>
# Pull Request auf GitHub erstellen, Check ansehen
```
