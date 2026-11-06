> Stand: 06.11.2026 · Entwurf, noch nicht im Team beschlossen

# GitHub Actions: Checks

Diese Seite erklärt in einfacher Sprache, was automatische Checks (GitHub Actions) sind, wo sie in unseren [Git/GitHub-Workflow](https://github.com/fiw-studienplaner-team1/Orga/wiki/Git-und-GitHub-Workflow) passen und wie wir sie einbauen.

Ausprobiert habe ich es im Übungs-Repo `git-uebung`. Im echten Projekt gehen wir genauso vor, nur der Check ist ein anderer (siehe Abschnitt 5).

## Inhaltsverzeichnis

1. [[Was ist das?](https://chatgpt.com/c/6aee5df8-93a8-83eb-89b9-d89e1d2dcc8b#1-was-ist-das)](#1-was-ist-das)
2. [[Wörter kurz erklärt](https://chatgpt.com/c/6aee5df8-93a8-83eb-89b9-d89e1d2dcc8b#2-w%C3%B6rter-kurz-erkl%C3%A4rt)](#2-wörter-kurz-erklärt)
3. [[Wo passt ein Check in unseren Workflow?](https://chatgpt.com/c/6aee5df8-93a8-83eb-89b9-d89e1d2dcc8b#3-wo-passt-ein-check-in-unseren-workflow)](#3-wo-passt-ein-check-in-unseren-workflow)
4. [[Einen Check einbauen (Schritt für Schritt)](https://chatgpt.com/c/6aee5df8-93a8-83eb-89b9-d89e1d2dcc8b#4-einen-check-einbauen-schritt-f%C3%BCr-schritt)](#4-einen-check-einbauen-schritt-für-schritt)
5. [[Checks für das echte Projekt](https://chatgpt.com/c/6aee5df8-93a8-83eb-89b9-d89e1d2dcc8b#5-checks-f%C3%BCr-das-echte-projekt)](#5-checks-für-das-echte-projekt)
   - [[5.1 Backend (Java, Maven)](https://chatgpt.com/c/6aee5df8-93a8-83eb-89b9-d89e1d2dcc8b#51-backend-java-maven)](#51-backend-java-maven)
   - [[5.2 Frontend (Angular, Node)](https://chatgpt.com/c/6aee5df8-93a8-83eb-89b9-d89e1d2dcc8b#52-frontend-angular-node)](#52-frontend-angular-node)
   - [[5.3 Regel-Check (für alle Repos)](https://chatgpt.com/c/6aee5df8-93a8-83eb-89b9-d89e1d2dcc8b#53-regel-check-f%C3%BCr-alle-repos)](#53-regel-check-für-alle-repos)
6. [[Check zur Pflicht machen (Ruleset)](https://chatgpt.com/c/6aee5df8-93a8-83eb-89b9-d89e1d2dcc8b#6-check-zur-pflicht-machen-ruleset)](#6-check-zur-pflicht-machen-ruleset)
7. [[Was ist keine Action?](https://chatgpt.com/c/6aee5df8-93a8-83eb-89b9-d89e1d2dcc8b#7-was-ist-keine-action)](#7-was-ist-keine-action)
8. [[Vorher im Team klären](https://chatgpt.com/c/6aee5df8-93a8-83eb-89b9-d89e1d2dcc8b#8-vorher-im-team-kl%C3%A4ren)](#8-vorher-im-team-klären)
9. [[Kurz-Spickzettel](https://chatgpt.com/c/6aee5df8-93a8-83eb-89b9-d89e1d2dcc8b#9-kurz-spickzettel)](#9-kurz-spickzettel)

---

## 1. Was ist das?

Eine **GitHub Action** ist ein kleines Programm, das GitHub **von allein** startet, zum Beispiel wenn jemand einen Pull Request öffnet.

Das Programm prüft etwas. Danach zeigt GitHub im Pull Request:

- **grüner Haken** = alles in Ordnung
- **rotes Kreuz** = etwas stimmt nicht

So sehen die Reviewer sofort, ob der Stand grundsätzlich funktioniert und die Regeln eingehalten sind. Sie müssen dann nicht mehr nach Kleinigkeiten suchen.

Mein Test-Check im Übungs-Repo prüft die Steckbriefe im Ordner `team`:

1. Die Datei ist **nicht leer**.
2. Die erste Zeile beginnt mit einer Überschrift, zum Beispiel `# Elwira`.

---

## 2. Wörter kurz erklärt

| Wort | Das heißt |
|---|---|
| Branch | Eine eigene Arbeitskopie, damit main unverändert bleibt |
| Commit | Ich speichere meine Änderung in Git (lokal bei mir) |
| Push | Ich lade meine Commits auf GitHub hoch |
| Pull Request (PR) | Ich bitte darum, meine Änderung nach main zu übernehmen |
| GitHub Action | Ein Programm, das GitHub automatisch startet |
| Workflow | Die Datei, in der eine Action beschrieben ist (Dateiendung `.yml`) |
| Job | Ein Arbeitsblock im Workflow. Sein Name ist später der Name des Checks. |
| Check | Das Ergebnis einer Action, das im PR angezeigt wird |
| Required check | Ein Check, der grün sein muss, bevor gemergt werden darf |
| Ruleset | Die GitHub-Einstellung, mit der wir main schützen (siehe [main-Branch schützen](https://github.com/fiw-studienplaner-team1/Orga/wiki/main%E2%80%90Branch-im-GitHub-Repo-sch%C3%BCtzen)) |
| YAML | Das Dateiformat, in dem ein Workflow geschrieben wird. **Die Einrückungen sind wichtig!** |

---

## 3. Wo passt ein Check in unseren Workflow?

Unser Ablauf:

> Issue → Branch aus dem Issue → Commits → `git fetch` + `git rebase origin/main` → Push → **Pull Request** → Review → Merge

Der Check startet beim **Pull Request**, also nach dem Push und vor dem Review. Reviewer schauen sich einen PR erst an, wenn der Check grün ist. Das spart Zeit.

| Was ist uns wichtig? (Regel im Workflow) | Welcher Check passt? |
|---|---|
| Nur lauffähige Stände mergen, Tests grün (DoD) | Build und Tests |
| Keine Umlaute und kein ß in Branch-Namen, PR-Titeln und Dateinamen | Regel-Check |
| Commit-Nachrichten im Format `typ: Beschreibung` | Regel-Check |
| Commits mit der HTW-E-Mail | Regel-Check |
| PR verweist auf das Issue (`Closes #12`) | Regel-Check |
| Rebase statt Merge im Feature-Branch | Regel-Check (keine Merge-Commits) |
| Keine generierten Dateien im Repo (`target/`, `node_modules`, `.idea`) | Regel-Check |

---

## 4. Einen Check einbauen (Schritt für Schritt)

Als Beispiel dient der Steckbrief-Check aus dem Übungs-Repo.

**Schritt 1: Task und Branch**
Lege für die Änderung einen Task an. Erzeuge den Branch direkt aus dem Task (Issue → Development → Create a branch). Den Namen nicht ändern.

**Schritt 2: Branch lokal holen**

```
git fetch origin
git switch <branch-name>
```

**Schritt 3: Ordner und Datei anlegen**
Im Repo muss die Datei genau hier liegen:

```
.github/workflows/steckbrief-check.yml
```

Der Ordner heißt `.github` (mit Punkt) und darin `workflows`. Der Dateiname hat keine Umlaute.

**Schritt 4: Inhalt der Datei**

```yaml
name: Steckbrief-Check
on: pull_request

jobs:
  steckbrief:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Steckbriefe pruefen
        run: |
          fehler=0
          for datei in team/*.md; do
            if [ ! -s "$datei" ]; then
              echo "FEHLER: $datei ist leer"
              fehler=1
            elif ! head -n 1 "$datei" | grep -q '^# '; then
              echo "FEHLER: $datei beginnt nicht mit einer Ueberschrift"
              fehler=1
            fi
          done
          exit $fehler
```

So liest du die Datei:

- `on: pull_request`: Der Check startet, wenn ein PR geöffnet oder aktualisiert wird.
- `jobs:` und `steckbrief:`: Ein Arbeitsblock. Der Name `steckbrief` ist später der Name des Checks.
- `runs-on: ubuntu-latest`: GitHub startet dafür einen frischen Rechner mit Linux.
- `actions/checkout@v4`: Holt den Code des Repos auf diesen Rechner.
- `run:`: Hier steht, was geprüft wird. Endet das Programm mit `exit 1`, wird der Check rot.

**Schritt 5: Commit, Rebase, Push**

```
git add .github/workflows/steckbrief-check.yml
git status
git commit -m "ops: Steckbrief-Check als GitHub Action hinzugefuegt"
git fetch
git rebase origin/main
git push --force-with-lease -u origin <branch-name>
```

**Schritt 6: Pull Request erstellen**
Wie immer: Titel, `Closes #<nr>` in die Beschreibung, Reviewer und Assignee eintragen.

**Schritt 7: Check ansehen**
Im PR steht unten ein Kasten mit den Checks. Er zeigt gelb (läuft), grün (bestanden) oder rot (fehlgeschlagen). Mit **Details** siehst du das Protokoll. Alle Läufe findest du auch im Reiter **Actions** des Repos.

Der Check läuft schon in dem PR, der die Datei neu anlegt.

**Schritt 8: Rot ausprobieren**
Lass in einem Test-Branch einen Steckbrief leer und pushe. Der Check wird rot. Im Protokoll steht dann `FEHLER: team/… ist leer`. Behebe den Fehler und pushe erneut. Der Check läuft automatisch noch einmal.

---

## 5. Checks für das echte Projekt

Das Gerüst bleibt gleich: gleicher Ordner, gleiche Schritte. Nur der Teil unter `run:` ändert sich.

### 5.1 Backend (Java, Maven)

Datei `.github/workflows/backend-tests.yml`:

```yaml
name: Backend-Tests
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
          cache: maven
      - run: mvn test
```

### 5.2 Frontend (Angular, Node)

Datei `.github/workflows/frontend-tests.yml`:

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
          cache: npm
      - run: npm ci
      - run: npm test -- --watch=false --browser=ChromeHeadless
      - run: npm run build
```

Die Versionen (Java 21, Node 20) müssen zu dem passen, was das Projekt wirklich nutzt. Das Test-Kommando passt zu Angular mit Karma. Nutzen wir etwas anderes, ändern wir es.

Diese beiden Checks sind nur sinnvoll, wenn es Tests gibt. Sonst prüfen sie nur, ob das Projekt kompiliert.

### 5.3 Regel-Check (für alle Repos)

Dieser Check prüft unsere Regeln aus dem Git/GitHub-Workflow. Er liegt als Datei `.github/workflows/regel-check.yml` in jedem Repo.

```yaml
name: Regel-Check
on:
  pull_request:
    branches: [main]

jobs:
  regeln:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - name: Regeln pruefen
        env:
          BASE: ${{ github.event.pull_request.base.sha }}
          HEAD: ${{ github.event.pull_request.head.sha }}
          BRANCH: ${{ github.head_ref }}
          PR_TITLE: ${{ github.event.pull_request.title }}
          PR_BODY: ${{ github.event.pull_request.body }}
        run: |
          export LC_ALL=C.UTF-8
          UMLAUT='[\x{E4}\x{F6}\x{FC}\x{C4}\x{D6}\x{DC}\x{DF}]'
          fehler=0
          melde() { echo "FEHLER: $1"; fehler=1; }

          # 1. Umlaute in Branch-Name und PR-Titel
          if printf '%s\n%s\n' "$BRANCH" "$PR_TITLE" | grep -qP "$UMLAUT"; then
            melde "Branch-Name oder PR-Titel enthaelt Umlaute oder Eszett"
          fi

          # 2. Verweis auf das Issue in der PR-Beschreibung
          if ! printf '%s' "$PR_BODY" | grep -qiE '(closes|fixes) #[0-9]+'; then
            melde "PR-Beschreibung braucht 'Closes #<nr>' oder 'Fixes #<nr>'"
          fi

          # 3. Jeder Commit des Branches
          for c in $(git rev-list --no-merges "$BASE..$HEAD"); do
            kurz=$(git log -1 --format=%h "$c")
            betreff=$(git log -1 --format=%s "$c")
            email=$(git log -1 --format=%ae "$c")
            if ! echo "$betreff" | grep -qE '^(feat|fix|test|docs|refactor|chore|ops|style): .+'; then
              melde "Commit $kurz: Nachricht muss mit 'typ: ' beginnen (feat, fix, test, docs, refactor, chore, ops, style)"
            fi
            if echo "$betreff" | grep -qP "$UMLAUT"; then
              melde "Commit $kurz: Nachricht enthaelt Umlaute oder Eszett"
            fi
            case "$email" in
              *@student.htw-berlin.de) ;;
              *) melde "Commit $kurz: Autor-E-Mail ist nicht die HTW-Adresse ($email)" ;;
            esac
          done

          # 4. Keine Merge-Commits (wir nutzen Rebase)
          if [ -n "$(git rev-list --merges "$BASE..$HEAD")" ]; then
            melde "Der Branch enthaelt Merge-Commits. Bitte mit rebase aktualisieren"
          fi

          # 5. Umlaute in neuen Dateinamen
          if git -c core.quotepath=false diff --name-only --diff-filter=AR "$BASE...$HEAD" | grep -qP "$UMLAUT"; then
            melde "Ein neuer Dateiname enthaelt Umlaute oder Eszett"
          fi

          # 6. Generierte Dateien
          gen=$(git -c core.quotepath=false diff --name-only --diff-filter=A "$BASE...$HEAD" | grep -E '(^|/)(target|node_modules|\.idea)/|\.class$' || true)
          if [ -n "$gen" ]; then
            melde "Generierte Dateien gehoeren nicht ins Repo:"
            echo "$gen"
          fi

          if [ "$fehler" -ne 0 ]; then exit 1; fi
          echo "Alle Regeln eingehalten"
```

Was der Check **nicht** kann:

- Er prüft nur das **Format** der Commit-Nachricht, nicht ob sie aussagekräftig ist. Das bleibt Aufgabe des Reviews.
- Er prüft nur **Namen** auf Umlaute, nicht den Inhalt der Dateien. Texte in der App dürfen Umlaute enthalten.

Der Check ist ein Vorschlag und noch nicht getestet. Bevor er Pflicht wird, probieren wir ihn in einem Test-Branch aus, einmal mit Absicht falsch (zum Beispiel Commit ohne `feat:`) und einmal richtig.

---

## 6. Check zur Pflicht machen (Ruleset)

Ein roter Check allein hält niemanden vom Mergen ab. Erst mit dem Ruleset wird er zur Pflicht:

1. **Settings → Rules → Rulesets** öffnen und unser Ruleset für `main` bearbeiten (Anleitung: [main-Branch im GitHub Repo schützen](https://github.com/fiw-studienplaner-team1/Orga/wiki/main%E2%80%90Branch-im-GitHub-Repo-sch%C3%BCtzen)).
2. **Require status checks to pass** anhaken.
3. Bei **Add checks** den Check auswählen. Der Name ist der Name des Jobs (zum Beispiel `test` oder `regeln`). Er erscheint in der Liste erst, nachdem der Check **einmal gelaufen ist**.
4. Optional: **Require branches to be up to date before merging** anhaken. Das setzt unsere Rebase-Regel durch, denn der Branch muss dann auf dem aktuellen Stand von main sein.
5. Speichern.

Ab jetzt lässt sich ein PR erst mergen, wenn der Check grün ist. Jedes Repo hat sein eigenes Ruleset, die Checks müssen also in jedem Repo einzeln als Pflicht eingetragen werden.

---

## 7. Was ist keine Action?

- **Direkte Pushes auf main verhindern, Freigabe verlangen, Force Push und Löschen blockieren:** Das macht das Ruleset.
- **Das Review:** Die Freigabe durch eine zweite Person ersetzt keine Action.
- **Code-Freeze (Mittwoch 18 Uhr):** Das ist eine Teamregel und lässt sich nur umständlich automatisieren.

---

## 8. Vorher im Team klären

- Welche Checks sollen laufen (Tests, Build, Regel-Check)?
- Sollen die Checks **Pflicht** sein, also nur mit grünem Haken mergen?
- Ein neuer Check betrifft **alle** PRs im Repo. Deshalb immer über Task, Branch und Pull Request einführen und kurz im Team absprechen.
- Wer pflegt die Workflow-Dateien, wenn sich Java- oder Node-Version ändern?

---

## 9. Kurz-Spickzettel

```
git fetch origin
git switch <branch-name>
# Datei .github/workflows/<name>.yml anlegen oder ändern
git add .github/workflows/<name>.yml
git status
git commit -m "ops: Beschreibung der Aenderung"
git fetch
git rebase origin/main
git push --force-with-lease -u origin <branch-name>
# Pull Request auf GitHub erstellen, Check ansehen
```
