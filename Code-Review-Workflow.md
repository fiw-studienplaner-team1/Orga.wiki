> Stand: 26.11.2026 · Schritt-für-Schritt-Anleitung fürs Review (To-do aus [[19.11.26 Großes Donnerstagtreffen]]) · Für Details im Backend siehe auch Elwiras Seite **Code-Review Backend**.

**Ziel:** Jede weiß, *was* sie im Review prüfen soll und in welcher Reihenfolge. Erst das Große, dann das Kleine: Läuft es nicht, lohnt sich der Blick in den Code noch nicht.

## Bevor du ein Review anfragst (für die Autorin)
- [ ] PR-Template vollständig ausgefüllt, **in normaler Sprache**: Was wurde gemacht, warum, wie testen?
- [ ] Issue verknüpft (z. B. `Closes #61`)
- [ ] Der Task liegt **im selben Repo** wie der Branch
- [ ] Branch ist auf dem aktuellen Stand von `main` (siehe [[Rebase Workflow]])
- [ ] Alle Tests laufen lokal grün
- [ ] PR ist **klein genug**: lieber zwei kleine PRs als ein riesiger

## Schritt für Schritt (für die Reviewerin)

### 1. Passt der Rahmen?
- [ ] Richtiger **Branch** und richtiges **Ziel** (`main`)?
- [ ] Branchname nach unserer Regel (`B-US-<nr>/<feature|bug|test>-<kurzbeschreibung>`)?
- [ ] Gehört der PR zu **einer** Story bzw. einem Task, oder ist alles Mögliche vermischt?

### 2. Läuft es?
- [ ] Branch auschecken, Anwendung starten: Startet sie ohne Fehler?
- [ ] Tests ausführen (`.\mvnw.cmd test` bzw. `ng test`): Alles grün?
- [ ] Die neue Funktion einmal **ausprobieren**, z. B. Endpunkt in Swagger aufrufen oder Seite im Browser öffnen
- [ ] Stimmen die **Akzeptanzkriterien** aus der Story?

> Wenn hier etwas nicht klappt: **Stopp.** Kommentar schreiben, Änderungen anfordern, erst danach weiter.

### 3. Stimmt der Aufbau?
- [ ] Liegt der Code in der **richtigen Schicht**?
  - Controller: nur HTTP (Anfrage annehmen, Antwort zurückgeben)
  - Service: Logik
  - Repository: Datenbankzugriff
- [ ] Liegen die Dateien im **richtigen Ordner** (Ordnerstruktur nach Fachthema bzw. Entity)?
- [ ] Werden Fehler über unsere **zentralen Exception-Klassen** behandelt?

### 4. Stimmen die Namen?
- [ ] Alles **auf Englisch** und nach dem [[Glossar]]?
- [ ] IDs heißen `id` (Long in Java, BigInt in der DB)?
- [ ] Tabellen im Plural?
- [ ] Sind Namen von Klassen, Methoden und Variablen verständlich?

### 5. Sind die Tests sinnvoll?
- [ ] Gibt es für neue Funktionen Tests?
- [ ] Wird auch der **Fehlerfall** getestet (z. B. `404` bei unbekannter id)?
- [ ] Sind die Testnamen nach unserem Muster (`was_WhenSituation_ShouldErgebnis`)?

### 6. Erst jetzt: der Code im Detail
- [ ] Ist der Code verständlich? Würdest du ihn in der Zwischenprüfung erklären können?
- [ ] Doppelter Code, der in eine Methode gehört?
- [ ] Auskommentierter Code oder `System.out.println` übrig geblieben?
- [ ] Offene Stellen mit `// TODO:` markiert?
- [ ] Formatierung nach [[Code-Formatierung]]?

### 7. Abschließen
- **Alles passt:** „Approve“ und kurz schreiben, was du geprüft hast
- **Kleinigkeiten:** „Comment“ mit Vorschlägen, die Autorin entscheidet
- **Muss geändert werden:** „Request changes“ und **konkret** schreiben, was und warum

## So schreiben wir Kommentare
- **Freundlich und konkret:** „Hier würde ich `findById` statt `get` nehmen, weil …“ statt „Das ist falsch.“
- **Fragen statt Behauptungen:** „Gehört das nicht in den Service?“
- **Kennzeichnen, wie wichtig es ist:** `Muss:` · `Vorschlag:` · `Frage:`
- **Auch Lob ist erlaubt** 💚

## Zeitregeln
- Reviews innerhalb von **2 Tagen** erledigen, sonst kurz im Chat Bescheid geben
- **Code-Freeze:** Mittwoch 18 Uhr vor jedem Review. Danach wird nichts mehr gemergt.
- Vor Prüfungen: PRs, die zu spät kommen, schaffen es nicht mehr durchs Review

---
Siehe auch: [[Pull Request]] · [[Checkliste neuer Endpunkt (Backend)]] · [[Definition of Done and Ready]] · Code-Review Backend (Elwira)