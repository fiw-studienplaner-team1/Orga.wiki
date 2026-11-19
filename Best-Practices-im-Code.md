# Code-Konventionen
 
## Warum?
 
Wir sind sieben Leute mit sieben Schreibstilen und drei IDEs. Damit der Code am Ende aussieht, als käme er aus einem Guss, halten wir uns an gemeinsame Regeln. Das macht Reviews leichter: Die Reviewerin muss sich nicht durch fremde Eigenheiten lesen und kann sich auf den Inhalt konzentrieren.
 
Die Seite hat zwei Arten von Regeln:
 
- **Beschlossen:** im Treffen entschieden, mit Datum. Gilt ab sofort.
- **Vorschlag:** noch nicht entschieden. Bitte anschauen und im nächsten Treffen abstimmen.
Wie wir Variablen, Klassen und Tabellen benennen, steht auf einer eigenen Seite.
 
---
 
## Auf einen Blick: Was ist beschlossen?
 
| Regel | Beschlossen am |
|---|---|
| Enums liegen in einem eigenen Unterordner | 19.11.2026 |
| Exceptions werden zentral über eigene Exception-Klassen behandelt | 19.11.2026 |
| Code, der sich noch ändert, bekommt einen `TODO`-Kommentar. Erledigt = Kommentar weg | 17.11. / 19.11.2026 |
| Git-Config pro Repo mit vollem Namen und HTW-Mailadresse | 19.11.2026 |
| Frontend-Tests kommen zum Schluss in die `.spec.ts`, vor dem PR `ng test` | 19.11.2026 |
| Der Task, den man bearbeitet, liegt im selben Repo wie der Branch | 19.11.2026 |
 
Die Details stehen in den Abschnitten unten.
 
---
 
## 1. Kommentare
 
### TODO-Kommentare (beschlossen)
 
Code, von dem wir wissen, dass er sich noch ändert, kennzeichnen wir mit `TODO`. So sehen wir am Ende des Projekts schnell, wo noch etwas fehlt.
 
**Vorschlag für das Format:** Was fehlt noch, und wenn es eins gibt, das Issue dazu.
 
```java
// TODO: Prüfungsversuche auf 4 begrenzen, sobald entschieden (#57)
```
 
```typescript
// TODO: Fehlermeldung aus dem Backend anzeigen (#61)
```
 
- `TODO` immer großschreiben, sonst erkennt die IDE es nicht.
- **Ist das TODO erledigt, wird der Kommentar entfernt.**
- Ein TODO ersetzt kein Issue. Ist die Aufgabe größer, ein Issue anlegen und die Nummer dazuschreiben.
Wo man alle TODOs sieht:
 
| IDE | Wo |
|---|---|
| IntelliJ | View → Tool Windows → TODO |
| Eclipse | Window → Show View → Tasks |
| VS Code | Nicht eingebaut. Mit einer Erweiterung wie „Todo Tree“ |
 
### JavaDoc (Vorgabe der Lehrenden)
 
Im Backend bekommen öffentliche Klassen und Methoden einen JavaDoc-Kommentar. Kurz reicht: Was macht die Methode, was bekommt sie, was gibt sie zurück, welche Exception kann kommen.
 
```java
/**
 * Legt eine Belegung für ein Modulangebot in einem Semesterplan an.
 *
 * @param semesterPlanId ID des Semesterplans
 * @param moduleOfferingId ID des Modulangebots
 * @return die angelegte Belegung
 * @throws ModuleOfferingNotFoundException wenn es das Modulangebot nicht gibt
 */
```
 
### Erklärende Kommentare
 
- Kommentare erklären **warum**, nicht **was**. Was der Code tut, soll man am Code selbst sehen.
- Wo ein Begriff nicht selbsterklärend ist, kommt ein kurzer Erklärungskommentar dazu (z. B. beim Enum `cycle` oder in DTOs, beschlossen am 19.11.).
- Kein auskommentierter Code im PR. Was weg soll, wird gelöscht. Git merkt sich die alte Version.
---
 
## 2. Formatierung (noch offen)
 
Wir haben alle eigene Eigenheiten bei Klammern, Absätzen und Leerzeichen. Damit nicht jeder Commit lauter Formatierungsänderungen enthält, wollen wir alle dieselben Einstellungen nutzen. Welches Tool, ist noch nicht entschieden.
 
### Optionen
 
| Option | Was sie macht | Für wen |
|---|---|---|
| **A: `.editorconfig`** | Eine Datei im Repo legt Grundregeln fest: Einrückung, Zeilenende, Leerzeichen am Zeilenende. Funktioniert in allen drei IDEs. | Frontend und Backend |
| **B: zusätzlich Prettier** | Formatiert TypeScript, HTML und CSS automatisch beim Speichern, inklusive Klammern und Zeilenumbrüchen. Die Einstellungen liegen in einer `.prettierrc` im Repo. | Frontend |
| **C: zusätzlich ein Java-Formatter** | Formatiert Java automatisch, z. B. über ein Maven-/Gradle-Plugin, damit es unabhängig von der IDE gleich aussieht. | Backend |
 
A ist die Grundlage und schnell eingerichtet. B und C gehen weiter, brauchen aber etwas mehr Einrichtung.
 
So bekommt die IDE die `.editorconfig` mit:
 
| IDE | Was tun |
|---|---|
| IntelliJ | Nichts, wird automatisch gelesen |
| VS Code | Erweiterung „EditorConfig for VS Code“ installieren |
| Eclipse | Plugin „EditorConfig Eclipse“ über den Marketplace installieren |
 
### Vorschlag für eine `.editorconfig`
 
Kommt ins Hauptverzeichnis von frontend und backend. Vorher prüfen, ob im frontend schon eine liegt (`ng new` legt eine an), dann nur ergänzen.
 
```
root = true
 
[*]
charset = utf-8
end_of_line = lf
indent_style = space
indent_size = 2
insert_final_newline = true
trim_trailing_whitespace = true
 
[*.java]
indent_size = 4
 
[*.md]
trim_trailing_whitespace = false
```
 
### Bis zur Entscheidung
 
- Vor dem Commit in der IDE einmal **Code formatieren** (IntelliJ: `Strg + Alt + L`, Eclipse: `Strg + Umschalt + F`, VS Code: `Umschalt + Alt + F`).
- **Keine Formatierung von fremdem Code** im eigenen PR. Sonst sieht die Reviewerin hunderte geänderte Zeilen und findet die eigentliche Änderung nicht.
---
 
## 3. Aufbau im Backend
 
### Was gehört in welche Schicht?
 
| Schicht | Aufgabe | Gehört **nicht** hierher |
|---|---|---|
| Controller | Nimmt den Request an, prüft die Eingaben (`@Valid`), gibt die Antwort mit Statuscode zurück | Geschäftslogik, DB-Zugriffe |
| Service | Geschäftslogik, z. B. die Voraussetzungsprüfung beim Anlegen einer Belegung | HTTP und Statuscodes |
| Repository | Zugriff auf die Datenbank | Logik |
| Entity | Bildet eine Tabelle ab | Logik |
| DTO | Daten, die zwischen Frontend und Backend hin- und hergehen | Logik |
 
### Exceptions (beschlossen)
 
Exceptions werden zentral behandelt. Statt im Code eine allgemeine Exception mit Text zu werfen, schreiben wir eigene Exception-Klassen und werfen die.
 
```java
// so nicht
throw new RuntimeException("Modulangebot nicht gefunden");
 
// so
throw new ModuleOfferingNotFoundException(moduleOfferingId);
```
 
Wo die Exception in einen Statuscode übersetzt wird, steht an einer zentralen Stelle (in Spring mit `@RestControllerAdvice`). So muss sich nicht jeder Controller selbst darum kümmern.
 
### Ordnerstruktur (noch offen)
 
Nach Schichten oder nach Fachthemen? Der aktuelle Stand steht unter [[Architektur]]. Fest ist bisher nur: **Enums bekommen einen eigenen Unterordner**, damit keine doppelt angelegt werden.
 
---
 
## 4. Allgemeine Best Practices
 
- **Kleine Methoden:** Eine Methode macht eine Sache. Wird sie lang, aufteilen.
- **Nichts doppelt:** Gibt es etwas schon (Enum, Methode, DTO), wiederverwenden statt neu schreiben. Vorher kurz suchen.
- **Keine festen Zahlen und Texte mitten im Code:** `MAX_EXAM_ATTEMPTS` statt einer `4` irgendwo in einer Bedingung.
- **Keine Debug-Ausgaben im PR:** `System.out.println` und `console.log` vor dem Commit entfernen.
- **Exceptions nicht verschlucken:** Ein leerer `catch`-Block versteckt Fehler.
- **Erst lauffähig, dann PR:** Die Anwendung startet und alle Tests sind grün.
---
 
## Noch zu entscheiden
 
- Welches Tool bzw. welche Einstellungen nutzen wir zur Formatierung (Option A, B, C)?
- Nach welchem Muster ist die Ordnerstruktur aufgebaut?
- Ordnerstruktur fürs Frontend (der Vorschlag kommt von Elwira ins Wiki)
- Übernehmen wir das Format für TODO-Kommentare so?
---
 
## Kurzfassung vor dem PR
 
```
[ ] Offene Stellen mit TODO markiert, erledigte TODOs entfernt
[ ] JavaDoc an öffentlichen Klassen und Methoden (Backend)
[ ] Kein auskommentierter Code, keine Debug-Ausgaben
[ ] Eigenen Code formatiert, fremden Code nicht angefasst
[ ] Logik in der richtigen Schicht, eigene Exception-Klassen
[ ] Tests grün, Anwendung startet
```
 
---
 
Siehe auch: [[Architektur]] · [[Frontend-Tests]] · [[Pull-Request]] · [[Git-einrichten]]
 