# Anleitung: main-Branch schützen
 
Gehe zu **Settings → Rules → Rulesets → New ruleset → New branch ruleset**. Dein Link führt direkt dorthin.
 
## 1. Grundeinstellungen
 
- **Ruleset Name:** z. B. `Protect main`. Der Name ist frei wählbar.
- **Enforcement status:** Stelle auf **Active**. Dein Link startet mit *Disabled*, dann wirkt das Ruleset noch nicht. Bei *Evaluate* wird nur protokolliert, aber nichts blockiert.
- **Bypass list:** Lass sie leer, dann gelten die Regeln für alle. Wer hier eingetragen ist, darf die Regeln umgehen.
## 2. Target branches
 
Klicke auf **Add target → Include default branch**. Damit gilt das Ruleset für `main`, solange main der Standard-Branch ist.
 
## 3. Die Rules
 
### Restrict deletions (empfohlen)
 
Niemand kann main löschen. Das schützt vor versehentlichem Löschen, auch bei einem Klick-Fehler in der Branch-Liste.
 
### Block force pushes (empfohlen)
 
Verbietet `git push --force` auf main. Ein Force Push überschreibt die Historie. Ohne diese Regel könnte jemand Commits anderer unwiderruflich entfernen.
 
### Require a pull request before merging (das Herzstück)
 
Niemand kann direkt auf main pushen. Änderungen gehen nur über einen Pull Request. Das setzt euer Vier-Augen-Prinzip technisch durch. Darin gibt es Unteroptionen:
 
- **Required approvals: 1:** Mindestens eine Person muss den PR freigeben. Du kannst deinen eigenen PR nicht selbst freigeben, es muss also jemand aus dem Team reviewen.
- **Dismiss stale pull request approvals when new commits are pushed:** Wenn nach der Freigabe noch Commits dazukommen, verfällt die Freigabe. So wird nichts durchgewunken, was die Reviewerin nie gesehen hat.
- **Require review from Code Owners:** Nur sinnvoll, wenn ihr eine `CODEOWNERS`-Datei habt. Für euch erstmal nicht nötig.
- **Require approval of the most recent reviewable push:** Die Person, die den letzten Commit gepusht hat, darf diesen nicht selbst freigeben. Das ist strenger und bei kleinen Teams oft zu viel.
- **Require conversation resolution before merging:** Alle Review-Kommentare müssen als "Resolved" markiert sein, bevor gemergt werden kann. So geht kein Feedback unter.
- **Allowed merge methods:** Legt fest, ob Merge Commit, Squash oder Rebase erlaubt ist. Das kannst du bei den Standardwerten lassen.
## 4. Regeln, die du nicht anhaken solltest
 
- **Restrict creations:** Verbietet das Anlegen von Branches, die auf das Muster passen. Bei "Default branch" bringt das nichts.
- **Restrict updates:** Nur Bypass-Personen dürfen main aktualisieren. Das würde auch eure PR-Merges blockieren. Lass es aus.
- **Require linear history:** Verbietet Merge Commits, es sind nur Squash oder Rebase erlaubt. Das ist ein Stil-Thema, das ihr im Team entscheiden könnt.
- **Require signed commits:** Alle Commits müssen kryptografisch signiert sein. Dafür muss jeder erst GPG- oder SSH-Signing einrichten. Für ein Studienprojekt ist das meist übertrieben.
- **Require deployments to succeed:** Nur für Projekte mit Deployment-Umgebungen.
- **Require status checks to pass:** Das lassen wir wie gewünscht weg, es betrifft die Actions.
## 5. Abschließen
 
Klicke unten auf **Create**. Teste danach einen direkten Push auf main. Er sollte abgelehnt werden.
 
Dasselbe Ruleset im Orga, Frontend und Backend Repos. 