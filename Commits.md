# Commits
 
## Warum?
 
Ein Commit ist ein gespeicherter Zwischenstand deiner Arbeit mit einer kurzen Nachricht, was du geändert hast. Über die Commits kann man später nachvollziehen, wer wann was und warum geändert hat.
 
> [!IMPORTANT]
> Die Qualität der Commits fließt in die Note ein: sinnvolle Größe, lauffähige Stände und verständliche Nachrichten.
 
---
 
## Ablauf
 
### 1. Prüfen, was sich geändert hat
 
```
git status
```
 
Zeigt alle Dateien, die du geändert hast, und welche davon schon geadded sind.
 
### 2. Dateien adden
 
Mit `git add` merkst du Dateien für den nächsten Commit vor. Nur was geadded ist, landet im Commit.
 
Am besten nur die eigenen Dateien einzeln adden:
 
```
git add src/app/login/login.component.ts
```
 
Wer alles auf einmal adden will:
 
```
git add .
```
 
Dann vorher mit `git status` prüfen, was dabei ist. Sonst landen schnell lokale IDE-Einstellungen (`.idea/`, `.vscode/`) oder generierte Dateien im Repo.
 
Adden geht auch in der IDE:
 
| IDE | Wie |
|---|---|
| VS Code | Quellcodeverwaltung (Strg + Umschalt + G), bei der Datei auf **+** klicken |
| IntelliJ | Fenster Commit (Alt + 0 bzw. Cmd + 0), Datei anhaken |
| Eclipse | Window → Show View → Git Staging, Datei nach „Staged Changes“ ziehen |
 
### 3. Committen
 
```
git commit -m "feat: Registrierungsformular mit Pflichtfeldern hinzugefuegt" -m "Closes #34"
```
 
Das erste `-m` ist die Überschrift des Commits, das zweite die letzte Zeile mit dem Verweis aufs Issue.
 
**So sieht eine gute Nachricht aus:**
 
- Sie beginnt mit einem **Typ** (siehe Tabelle).
- Sie ist auf **Deutsch** und **ohne Umlaute und ß**.
- Sie enthält ein Verb und sagt besser, **warum** etwas geändert wurde, als **wie**.
- Die letzte Zeile ist `Closes #<Issuenummer>`.

| Typ | Bedeutung |
|---|---|
| `feat:` | neue Funktion |
| `fix:` | Fehler behoben |
| `test:` | Tests hinzugefügt oder geändert |
| `docs:` | Dokumentation / README |
| `refactor:` | Code aufgeräumt, ohne dass sich das Verhalten ändert (kein neues Feature, kein Bugfix) |
| `chore:` | keine Änderung an src- oder test-Dateien, z. B. Abhängigkeiten ergänzen, .gitignore anpassen |
| `ops:` | Infrastruktur, z. B. Deployment oder Testdatensätze |
| `style:` | Code-Formatierung oder Frontend-Style |
 
| Eher schlecht | Besser |
|---|---|
| `fix: Bug behoben` | `fix: ECTS-Berechnung ignoriert nicht bestandene Module` |
| `feat: Aenderungen` | `feat: Registrierungsformular mit Pflichtfeldern hinzugefuegt` |
 
Für eine längere Nachricht `git commit` ohne `-m` eingeben. Dann öffnet sich ein Editor: oben die Überschrift, eine Leerzeile, dann der Text, ganz unten `Closes #<Issuenummer>`.
 
### 4. Commits klein und lauffähig halten
 
- Lieber mehrere kleine Commits als einen riesigen. So kann man den Fortschritt nachvollziehen.
- Nur **lauffähige** Stände committen. Zum Beispiel nach einer Änderung an der `pom.xml` erst committen, wenn das Projekt wieder startet.
- Vor dem Push prüfen, dass die Anwendung startet und die Tests durchlaufen (Backend: `mvn test`).
---
 
## Was nicht ins Repo gehört (.gitignore)
 
Generierte Dateien kommen **nie** ins Repo, zum Beispiel `.class`, `target/`, `node_modules/`, `.idea/`. Sie führen zu Konflikten, die man nicht sinnvoll lösen kann.
 
Spring Initializr und Angular CLI erzeugen schon eine passende `.gitignore`. Was dort eingetragen ist, ignoriert Git automatisch.
 
---
 
## Wenn etwas schiefgeht
 
| Meldung / Problem | Was tun |
|---|---|
| Im Terminal hängt ein Editor mit vielen `~` (vim) | Passiert, wenn bei `git commit` das `-m` fehlt. Mit `i` in den Schreibmodus, Nachricht tippen, dann Esc, `:wq` und Enter. |
| `Author identity unknown` | Name und E-Mail sind für dieses Repo nicht eingestellt, siehe [[Git einrichten]]. |
| `nothing added to commit` | Es ist noch nichts geadded. Erst `git add <datei>`, dann committen. |
| Datei versehentlich geadded | `git restore --staged <datei>` nimmt sie wieder raus. Die Änderungen in der Datei bleiben erhalten. |
| Datei vergessen oder Nachricht falsch, **noch nicht gepusht** | Datei adden, dann `git commit --amend`. Das ersetzt den letzten Commit. |
| Generierte Datei aus Versehen im Repo | In die `.gitignore` eintragen, dann `git rm --cached <datei>` und committen. Die Datei bleibt bei dir, ist aber nicht mehr im Repo. |
 
> [!CAUTION]
> `git commit --amend` nur verwenden, **bevor** der Commit gepusht ist. Danach nicht mehr.
 
---
 
## Kurzfassung
 
```
git status
git add <datei>                 # oder git add . (vorher git status!)
git commit -m "feat: ..." -m "Closes #<nr>"
```
 
---
 
Zurück zur Übersicht: [[Git-Workflow]]
 