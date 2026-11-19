# Frontend-Tests

## Warum?

Tests prüfen automatisch, ob unser Code das tut, was er soll. Bei jedem Testlauf werden alle Tests gleichzeitig ausgeführt. So merken wir auch, wenn eine Änderung an einer Stelle etwas an einer anderen Stelle kaputt macht.

Unsere Regeln (beschlossen im Treffen am 19.11.2026):

- Tests werden **zum Schluss** geschrieben, wenn der Code für den Task fertig ist.
- Sie kommen in die **`.spec.ts`-Datei** der jeweiligen Klasse.
- Vor dem PR wird **`ng test`** ausgeführt. Alle Tests müssen grün sein.
- Wer Code in einer **anderen Komponente** ändert, passt auch deren Tests an.

---

## Wo liegen die Tests?

Zu jeder Datei gibt es eine Testdatei mit demselben Namen und `.spec.ts` am Ende. Sie liegt im selben Ordner.

```
modulplaner/
├── modulplaner.ts
├── modulplaner.html
├── modulplaner.css
└── modulplaner.spec.ts   <- hier stehen die Tests
```

Wer eine Komponente oder einen Service mit `ng generate` anlegt, bekommt die `.spec.ts` automatisch dazu. Fehlt sie, von Hand anlegen.

---
## Der Ablauf als Bild

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 30, "rankSpacing": 35, "padding": 10}, "themeVariables": {"fontSize": "35px"}}}%%
flowchart LR
    A["1. Code fertig schreiben"] --> B["2. Tests in die .spec.ts schreiben"]
    B --> C["3. ng test ausführen"]
    C --> S1["Alle Testdateien<br/>im Projekt laufen"]
    S1 --> D{"Alles grün?"}
    D -- nein --> E{"Welcher Test<br/>ist rot?"}
    E -- eigener --> F["Code oder Test korrigieren<br/>und speichern"]
    E -- andere Komponente --> G["Deren Tests anpassen<br/>und speichern"]
    F --> S2["Tests laufen<br/>beim Speichern neu"]
    G --> S2
    S2 --> D
    D -- ja --> H["4. Weiter mit Rebase<br/>und Pull Request"]

    classDef autorin fill:#cfe2ff,stroke:#3d6fb6,color:#000
    classDef automatisch fill:#e2e2e2,stroke:#888,color:#000

    class A,B,C,F,G,H autorin
    class S1,S2 automatisch
```

**Blau:** macht die Autorin · **Grau:** passiert automatisch

---

## Ablauf

### 1. Code fertig schreiben

Erst wenn der Task funktioniert, kommen die Tests.

### 2. Tests schreiben

Die Tests kommen in die `.spec.ts` der Klasse, die du bearbeitet hast.

Ein guter Startpunkt sind die Akzeptanzkriterien des Issues: Zu jedem Kriterium sollte es mindestens einen Test geben. Für den Modulplaner z. B.:

- Wird ein Modulangebot in einen Semesterplan gezogen, wird eine Belegung angelegt.
- Kommt vom Backend ein Fehler zurück, wird die Fehlermeldung angezeigt.

> [!NOTE]
> Tests dürfen mit KI geschrieben werden. Lies sie trotzdem durch und prüfe, ob sie wirklich das testen, was der Code tun soll. Ein Test, der immer grün ist, hilft niemandem.

### 3. `ng test` ausführen

Im Terminal im Ordner `frontend`:

```
ng test
```

Das führt **alle** Testdateien im Projekt aus, nicht nur deine. Der Testlauf bleibt danach offen und startet bei jedem Speichern neu. Beenden mit `Strg + C`.

### 4. Ergebnis prüfen

Es gibt nur zwei Fälle: Entweder ist alles grün oder nicht.

- **Alles grün:** weiter mit dem [[Rebase-Workflow]] und dem [[Pull-Request]].
- **Etwas ist rot:** In der Ausgabe steht, welcher Test in welcher Datei fehlschlägt. Erst beheben, dann PR erstellen.

### 5. Andere Komponenten mitdenken

Hast du Code geändert, den auch andere Komponenten nutzen (z. B. einen Service), können deren Tests rot werden. Dann passt du diese Tests mit an. Wenn unklar ist, was der Test prüfen soll, frag die Person, die die Komponente geschrieben hat.

---

## Wenn etwas schiefgeht

| Meldung / Problem | Was tun |
|---|---|
| Ein Test einer anderen Komponente ist rot, obwohl ich sie nicht angefasst habe | Deine Änderung wirkt sich dort aus, z. B. weil die Komponente deinen Service nutzt. Test anpassen, siehe [Schritt 5](#5-andere-komponenten-mitdenken). |
| Ein Test ist schon auf `main` rot | Prüfen mit `git switch main`, dann `ng test`. Ist er dort auch rot, liegt es nicht an dir. Im Team melden. |
| `ng: command not found` | Die Angular CLI ist nicht global installiert. Stattdessen `npm test` oder `npx ng test` verwenden. |
| `NullInjectorError: No provider for ...` | Die Komponente braucht einen Service (z. B. `HttpClient`), den der Test nicht kennt. Der Service muss im Test unter `providers` ergänzt werden. |
| Der Testlauf hört nicht auf | Das ist normal, er wartet auf Änderungen. Mit `Strg + C` beenden. |

---

## Kurzfassung

```
# 1. Code fertig
# 2. Tests in die .spec.ts schreiben
# 3. im Ordner frontend:
ng test          # oder: npm test
# 4. alles grün? -> rebasen, PR erstellen
#    etwas rot?  -> beheben, auch in anderen Komponenten
# Strg + C beendet den Testlauf
```

---

Siehe auch: [[Pull-Request]] (Checkliste: „Die Tests laufen lokal durch“)