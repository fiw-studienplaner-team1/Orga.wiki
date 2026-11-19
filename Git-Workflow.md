# Git-Workflow

## Warum?

Wir sind sieben Leute und arbeiten gleichzeitig am selben Code. Damit niemand die Arbeit von anderen kaputt macht und jede Änderung von mindestens zwei Personen gesehen wird, läuft **jede** Änderung gleich ab: vom Issue über einen eigenen Branch und einen Pull Request bis nach `main`.

Diese Seite zeigt den ganzen Ablauf auf einen Blick. Die Details stehen jeweils auf der verlinkten Seite.

## Der Ablauf als Bild

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 30, "rankSpacing": 35, "padding": 10}, "themeVariables": {"fontSize": "35px"}}}%%
flowchart LR
    A["1. Issue auswählen<br/>Status auf In progress"] --> B["2. Branch aus dem Issue erzeugen"]
    B --> C["3. Arbeiten und committen"]
    C --> T1["4. Tests in die .spec.ts<br/>schreiben und committen"]
    T1 --> D["5. Rebase auf main"]
    D --> E{"Konflikte?"}
    E -- ja --> F["In der IDE lösen,<br/>adden, git rebase --continue"]
    F --> E
    E -- nein --> T2["6. ng test ausführen"]
    T2 --> T3{"Alles grün?"}
    T3 -- nein --> T4["Code oder Tests korrigieren,<br/>auch in anderen Komponenten,<br/>committen"]
    T4 --> T2
    T3 -- ja --> G["7. Pushen"]
    G --> H["8. Pull Request erstellen"]
    H --> I["9. Review"]
    I --> J{"Ergebnis?"}
    J -- Request changes --> K["Kommentare einarbeiten,<br/>pushen, Re-request review"]
    K --> I
    J -- Approve --> S1["Status springt auf Review"]
    S1 --> L{"Konflikt im PR?"}
    L -- ja --> M["Konflikt lösen"]
    M --> N
    L -- nein --> N["10. Mergen und Branch löschen"]
    N --> S2["Issue schließt sich,<br/>bleibt auf Review"]
    S2 --> O["Lokal main aktualisieren"]

    classDef autorin fill:#cfe2ff,stroke:#3d6fb6,color:#000
    classDef reviewerin fill:#ffe0b3,stroke:#c77700,color:#000
    classDef automatisch fill:#e2e2e2,stroke:#888,color:#000

    class A,B,C,T1,D,F,T2,T4,G,H,K,N,O autorin
    class I,M reviewerin
    class S1,S2 automatisch
```

**Blau:** macht die Autorin · **Orange:** macht die Reviewerin of the week · **Grau:** passiert automatisch
---
> [!IMPORTANT]  
>## Grundregeln
>- **Nie direkt auf `main` arbeiten oder committen.** `main` wird nur über Pull Requests geändert.
>- Ein Issue, ein Branch, ein Pull Request.
>- Code (Variablen, Methoden, Klassen) auf Englisch, Commit-Nachrichten auf Deutsch.
>- **Keine Umlaute und kein ß, nirgendwo:** nicht im Code, in Kommentaren, Dateinamen, Commit-Nachrichten, Titeln von Issues und Pull Requests oder Branch-Namen. Statt ä, ö, ü, ß schreiben wir ae, oe, ue, ss.
>- **Code-Freeze:** Ab Mittwoch, 18 Uhr vor jedem Review kommt nichts mehr auf `main`.

---

## Einmalig: Git einrichten

Vor dem ersten Commit in jedem Repo (backend, frontend, Orga) Name und HTW-E-Mail einstellen. Sonst zählen deine Commits nicht für dich.

```
git config user.name "Vorname Nachname"
git config user.email "vorname.nachname@student.htw-berlin.de"
```

Details: [[Git einrichten]]

---

## Ablauf

### 1. Issue auswählen

Nimm ein Issue aus dem aktuellen Sprint, weise es dir zu und setze den Status im Board auf `In progress`.

**Den Status `In progress` musst du selbst setzen, das passiert nicht automatisch.**

Details: [[How-to Issues anlegen]] · [[How-to Projekt-Board]]

### 2. Branch aus dem Issue erzeugen

Im Issue rechts unter **Development** auf **Create a branch** klicken. GitHub setzt den Namen aus Issue-Nummer und Titel zusammen, zum Beispiel `34-registrierungsformular-erstellen`. **Den Namen nicht ändern.**

Danach den Branch lokal holen und zu ihm wechseln:

```
git fetch origin
git switch 34-registrierungsformular-erstellen
```

Details: [[Branch anlegen]]

### 3. Arbeiten und committen

```
git status
git add <datei>
git commit -m "feat: Registrierungsformular mit Pflichtfeldern hinzugefuegt"
```

- Die Nachricht beginnt mit einem Typ (`feat:`, `fix:`, `test:`, `docs:`, `refactor:`, `chore:`, `ops:`, `style:`) und ist auf Deutsch.
- Die Commit-Nachricht endet mit `Closes #<Issuenummer>`.
- Nur lauffähige Stände committen.
- Am besten nur die eigenen Dateien einzeln adden. Wer `git add .` benutzt, prüft vorher mit `git status`, was dabei ist.

Details: [[Commits]]

### 4. Vor dem Pull Request rebasen

Damit holst du dir den aktuellen Stand von `main` und setzt deine Commits oben drauf. Merge-Konflikte löst du so selbst, in deinem Branch.

```
git fetch origin
git rebase origin/main
```

Bei Konflikten: in der IDE lösen, die Dateien adden, dann

```
git rebase --continue
```

> [!Warning]
> **`git rebase --continue` wird leicht vergessen.** Mit `git status` prüfen: Steht dort `rebase in progress`, ist der Rebase noch nicht fertig.
> Danach kurz testen, ob alles läuft.

Details: [[Rebase-Workflow]]

### 5. Pushen

War der Branch noch nie auf GitHub:

```
git push -u origin <branch>
```

War er schon auf GitHub:

```
git push --force-with-lease
```

> [!CAUTION]
> **Wird der Push abgelehnt, nicht `git pull` machen**, auch wenn Git das vorschlägt. Details: [[Rebase-Workflow]]

### 6. Pull Request erstellen

Auf GitHub erscheint oben im Repo ein gelber Hinweis mit deinem Branch: **Compare & pull request**.

Das PR-Template ausfüllen, in der Beschreibung `Closes #<Issuenummer>` eintragen. Die Reviewerin of the week als **Reviewer** und als **Assignee** eintragen.

Details: [[Pull Request]]

### 7. Review

Die Reviewerin of the week prüft den Code und gibt **Approve** oder **Request changes**. Nach dem Approve springt der Status im Board automatisch auf `Review`. Zeigt der PR einen Merge-Konflikt an, löst sie ihn.

Bei **Request changes** arbeitet die Autorin die Kommentare ein, committet auf demselben Branch, pusht und klickt **Re-request review**.

Details: [[Pull Request]]

### 8. Mergen

Nach dem Approve mergt die Autorin den PR, danach **Delete branch** klicken. Das Issue schließt sich automatisch und bleibt im Board auf `Review`. Auf `Done` kommt es erst im Sprint Review.

Zum Schluss lokal `main` aktualisieren:

```
git switch main
git pull
```

Details: [[Pull Request]]

---

## Wenn etwas schiefgeht

Typische Fehlermeldungen und was zu tun ist: [[Wenn etwas schiefgeht]]

Begriffe und Befehle zum Nachschlagen: [[Begriffe und Befehle]]

---


## Kurzfassung

```
# einmalig pro Repo
git config user.name "Vorname Nachname"
git config user.email "vorname.nachname@student.htw-berlin.de"

# Branch im Issue erzeugen (Development -> Create a branch), dann
git fetch origin
git switch <branch>

# arbeiten
git status
git add <datei>
git commit -m "feat: ... Closes #<nr>"

# vor dem PR
git fetch origin
git rebase origin/main
# bei Konflikten: in der IDE loesen, adden, dann
git rebase --continue
git status                      # kein "rebase in progress" mehr?

# pushen
git push -u origin <branch>     # erster Push
git push --force-with-lease     # Branch war schon auf GitHub

# PR auf GitHub erstellen, Review abwarten, mergen, Branch loeschen

# danach
git switch main
git pull
```

---

Siehe auch: [[Definition of Done and Ready]] · [[Team-Vereinbarungen]] · [[Git-Übung]]