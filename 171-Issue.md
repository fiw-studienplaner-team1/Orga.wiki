## Worauf soll die Reviewerin achten?
**Am besten Commit für Commit reviewen.** Der PR ist groß (37 Dateien), aber jeder der 8 Commits hat ein eigenes Thema und ist für sich lesbar:

Pfade relativ zu `src/main/java/htw/team1/studyPlanner/` (Tests: `src/test/java/htw/team1/studyPlanner/`).

| Markierung | Bedeutung |
|---|---|
| **neu** | Datei in diesem Commit angelegt |
| **gelöscht** | Datei entfernt |
| **verschoben** | gleicher Inhalt, anderer Ordner |
| *(keine)* | Datei gab es schon, Inhalt geändert |

#### 1 · `a468efc` · ModuleOffering in eigenes Paket
Nur umgezogen, keine Logik geändert.

| Datei | Was passiert ist |
|---|---|
| `moduleoffering/entity/ModuleOffering` **verschoben** | Kommt aus `module/entity/`. Inhalt gleich, nur Paketname, Import von `StudyModule` und ein Kommentar, warum Angebote nicht ans Frontend gehen. |
| `moduleoffering/repository/ModuleOfferingRepository` **verschoben** | Kommt aus `module/repository/`. Nur Paketname und Import angepasst. |
| `moduleoffering/controller/.gitkeep`, `moduleoffering/dto/.gitkeep` **neu** | Leere Platzhalter, damit Git die leeren Ordner speichert. Mit TODO: Controller und DTOs kommen, wenn es Lehrende/Admins gibt. |
| `enrollment/entity/Enrollment`, `enrollment/repository/EnrollmentRepository`, `enrollment/service/EnrollmentService` | Nur die Import-Zeile auf das neue Paket umgestellt. |
| Tests: `EnrollmentControllerTest`, `EnrollmentRepositoryTest`, `SemesterPlanControllerTest` | Nur Importe umgestellt. |

#### 2 · `ffa3ccc` · Einheitliche Fehlerbehandlung
Alle Fehler laufen jetzt über den `GlobalExceptionHandler` und kommen im gleichen JSON-Format beim Frontend an.

| Datei | Was passiert ist |
|---|---|
| `exception/GlobalExceptionHandler` | Oben eine Übersicht, welche Exception welchen Status ergibt. **Zwei neue Handler:** Gleichzeitige Anfragen (Datenbank lehnt Doppeltes ab) ergeben 409, die Datenbank-Meldung landet nur im Log. Alles Unerwartete ergibt 500 mit Eintrag im Log. Springs eigene Fehler (z. B. unbekannter Pfad 404, falsche Methode 405) behalten ihren Status und kommen im gleichen Format. |
| `exception/ConflictException`, `InvalidRequestException`, `ResourceNotFoundException` | Nur Kommentar, welcher Statuscode daraus wird. |
| `enrollment/service/EnrollmentService` | Einplanen ohne `moduleId` wird vorher geprüft und gibt 400 statt Absturz mit 500. Logger ergänzt, Löschen einer Belegung wird geloggt. Unbenutzte Imports und ein erledigtes TODO entfernt. |
| `module/service/ModuleService` | „Modul nicht gefunden“ nutzt jetzt die eigene `ResourceNotFoundException` statt `ResponseStatusException`. Status bleibt 404. |
| `semesterplan/service/SemesterPlanService` | Ebenso: „Semester nicht gefunden“ (404) und „Plan existiert schon“ (409) über die eigenen Exceptions. Erledigtes TODO entfernt. |
| `semester/service/SemesterService` | Logger ergänzt: Es wird geloggt, wenn ein Semester automatisch angelegt wird. Kommentar, warum `SONST` bewusst einen 500 ergibt (Programmierfehler, kein Nutzerfehler). |
| Test: `EnrollmentControllerTest` | Neuer Test: Einplanen ohne `moduleId` ergibt 400. |
| `application.properties` | Nur der Kommentar zu `include-message` angepasst. |

#### 3 · `e07e490` · Semester-Bezeichnung in die Entity
| Datei | Was passiert ist |
|---|---|
| `semester/entity/Semester` | Neue Methode `getLabel()`: liefert „SoSe 2027“ bzw. „WiSe 2026/27“. Wird aus Turnus und Jahr berechnet, nicht gespeichert. |
| `semesterplan/service/SemesterPlanService` | Eigene Methode `toLabel` entfernt, nutzt jetzt `getLabel()`. Außerdem formatiert (Klammern, Import-Reihenfolge), keine Logik geändert. |

#### 4 · `f2d4100` · ModuleOfferingService und lesbare 409-Meldungen
| Datei | Was passiert ist |
|---|---|
| `moduleoffering/service/ModuleOfferingService` **neu** | `findOfferingOrThrow`: sucht das Angebot eines Moduls in einem Semester. Gibt es keins, kommt 409 mit verständlicher Meldung, z. B. „Modul 'Programmierung 2' wird im SoSe 2027 nicht angeboten.“ |
| `enrollment/service/EnrollmentService` | Einplanen und Verschieben suchen das Angebot nicht mehr selbst, sondern über den neuen Service. Die Meldung „schon eingeplant“ ist an beiden Stellen gleich und nennt Modul und Semester (vorher nur ID bzw. mit Tippfehler). |
| Test: `EnrollmentControllerTest` | Die vier Konflikt-Tests prüfen zusätzlich den Text der Meldung. |

#### 5 · `1b9fe14` · Ein gemeinsames DTO für Semesterpläne
POST und GET geben jetzt denselben Plan zurück.

| Datei | Was passiert ist |
|---|---|
| `semesterplan/dto/SemesterPlanResponseDTO` **neu** | Ersetzt `SemesterPlanFilledResponseDTO` (**gelöscht**). Ein Semesterplan so, wie das Frontend ihn sieht: `id`, `semesterId`, `semesterLabel`, `modules`. TODO: `modules` später gemeinsam mit dem Frontend in `enrollments` umbenennen. |
| `semesterplan/dto/SemesterPlanRequestDTO` **neu** | Ersetzt `SemesterPlanEmptyRequestDTO` (**gelöscht**). Gleicher Inhalt (`semesterId`), nur ohne „Empty“ im Namen. |
| `semesterplan/dto/SemesterPlanCreateResponseDTO` **gelöscht** | Der POST gab bisher `cycle` und `year` zurück. Jetzt gibt er dasselbe DTO wie der GET. |
| `semesterplan/service/SemesterPlanService` | Eine gemeinsame Umwandlung `toResponse(plan, enrollments)` für POST (mit leerer Liste) und GET. Tippfehler `createSemsterPlan` → `createSemesterPlan`. Lesbarere Variablennamen im GET (`allEnrollments`, `enrollmentsOfPlan`). |
| `semesterplan/controller/SemesterPlanController` | Neue DTO-Namen, Kommentare mit möglichen Statuscodes über den Endpunkten. |
| Test: `SemesterPlanControllerTest` | Der POST-Test prüft jetzt `semesterLabel` und leere `modules` statt `cycle`/`year`. |

#### 6 · `dcc96a1` · Startvorbereitung für Semester und Modulangebote
Damit in zukünftigen Semestern Module eingeplant werden können.

| Datei | Was passiert ist |
|---|---|
| `config/StartupPreparation` **neu** | Läuft einmal beim Start: legt das aktuelle und die 5 folgenden Semester an und ergänzt danach für **alle** Semester fehlende Modulangebote. Bei einem Fehler wird geloggt, die Anwendung startet trotzdem. TODOs: Cron-Job für den Live-Betrieb, vergangene Semester ab Studienbeginn. |
| `semester/service/SemesterService` | Kann jetzt rechnen: welches Semester heute ist, welches danach kommt, die nächsten n Semester. Die Semestergrenzen (1. April, 1. Oktober) stehen nur noch an einer Stelle. Legen zwei Anfragen gleichzeitig dasselbe Semester an, wird das abgefangen statt Fehler. |
| `semester/repository/SemesterRepository` | Ein altes TODO („wird nirgends aufgerufen“) ersetzt, weil die Methode jetzt genutzt wird. |
| `moduleoffering/service/ModuleOfferingService` | Neu `ensureOfferings`: legt für ein Semester alle fehlenden Angebote an. Angeboten wird ein Modul, wenn sein Turnus passt oder es keinen festen Turnus hat. Löscht nie und ändert keine vorhandenen Angebote. Loggt nur, wenn etwas angelegt wurde. |
| `moduleoffering/repository/ModuleOfferingRepository` | Neue Abfrage: alle Angebote eines Semesters. |
| `module/entity/StudyModule` | Neue Methode `hasNoFixedCycle()`: `SONST` und leer werden immer gleich behandelt (z. B. Wahlpflicht, Praktikum). Einzige Stelle für diese Regel. |
| Test: `config/StartupPreparationTest` **neu** | Prüft: 6 Semester entstehen, Modul ohne festen Turnus wird überall angeboten, zweimal ausführen legt nichts doppelt an. |
| Test: `moduleoffering/service/ModuleOfferingServiceTest` **neu** | Prüft mit WiSe-, SoSe-, SONST- und Modul ohne Turnus, welche angeboten werden; keine Duplikate; vorhandene Prüfungsform bleibt erhalten. |
| Test: `semester/service/SemesterServiceTest` | 12 neue Tests: Monatsgrenzen (1.4., 30.9., 1.10., Januar, 31.3.), Jahreswechsel, Reihenfolge, keine Duplikate, Anzahl 0. |
| `data.sql` | Nur zwei TODO-Kommentare: Semester und Angebote sollen dort künftig entfallen. Daten unverändert. |
| Test-`application.properties` | Startvorbereitung in Tests abgeschaltet, weil die Tests eine leere Datenbank erwarten. |

#### 7 · `1c185d5` · Semester hinzufügen ohne Body
| Datei | Was passiert ist |
|---|---|
| `semesterplan/service/SemesterPlanService` | Anlegen in 5 Schritten. Neue Methode `findSemesterForNewPlan` entscheidet das Semester: mit `semesterId` genau dieses, sonst das nach dem letzten Plan, sonst das aktuelle. Legt fürs neue Semester die Angebote an, damit dort Module einplanbar sind. 409-Meldung nennt das Semester. TODOs: Login, Obergrenze für die Anzahl Semester. |
| `semesterplan/controller/SemesterPlanController` | Body ist jetzt optional. Der Log-Eintrag funktioniert auch ohne Body. |
| `semesterplan/repository/SemesterPlanRepository` | Neue Abfrage: letzter Plan der Studentin. |
| `semesterplan/dto/SemesterPlanRequestDTO` | Nur Kommentar: Body und `semesterId` sind optional, und was dann passiert. |
| `semesterplan/entity/SemesterPlan` | Nur Kommentar: wofür der (schon vorhandene) Unique-Constraint da ist, und TODO, ihn bei mehreren Modulplänen umzustellen statt zu löschen. Außerdem formatiert. |
| `config/StartupPreparation` | Nur ein TODO-Text angepasst (ohne Issue-Nummer). |
| Test: `SemesterPlanControllerTest` | 6 neue Tests: ohne Body, mit `{}`, nach vorhandenem Plan (mit Jahreswechsel), zweimal hintereinander, Lücke füllen, Modul im neuen Semester einplanen. |

#### 8 · `47abbb2` · Semester entfernen und Lücken anzeigen
| Datei | Was passiert ist |
|---|---|
| `semesterplan/service/SemesterPlanService` | Neu `deleteSemesterPlan`: entfernt nur einen eigenen, leeren Plan (sonst 404 bzw. 409). Der GET zeigt jetzt fehlende Semester zwischen erstem und letztem Plan als Lücke mit `id: null`. Dafür zwei kleine Hilfsmethoden: `findEnrollmentsOfPlan` (bisherige Schleife ausgelagert) und `toGapResponse` (baut den Lücken-Eintrag). |
| `semesterplan/controller/SemesterPlanController` | Neuer Endpunkt `DELETE /semesterplans/{id}` (204). Kommentar am GET um die Lücken ergänzt. |
| `semesterplan/repository/SemesterPlanRepository` | Neue Abfrage: Plan mit dieser ID, aber nur wenn er der Studentin gehört. |
| `semester/service/SemesterService` | Neu `findBetween`: alle vorhandenen Semester zwischen zwei Semestern. Liest nur, legt nichts an. |
| `semester/repository/SemesterRepository` | Passende Abfrage nach Startdatum. |
| `enrollment/repository/EnrollmentRepository` | Neue Abfrage: Hat der Plan noch Belegungen? |
| Test: `SemesterPlanControllerTest` | 8 neue Tests: letzten und mittleren Plan entfernen, Lücke wieder füllen, nach Lücke hinten anhängen, Plan mit Modulen (409), unbekannt und fremd (404), Buchstaben statt Zahl als ID (400). |