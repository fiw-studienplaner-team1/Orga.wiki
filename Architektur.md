> Stand: 29.11.2026 · verantwortlich: Elwira · **Entwurf**, Entscheidungen in [Abschnitt 4](#4-offene-entscheidungen) noch offen · Issue: Orga#85

Diese Seite legt fest, **wie wir das Backend aufbauen**. Sie ist die Grundlage zum Programmieren („Wo kommt das hin?“), zum Reviewen („Liegt das an der richtigen Stelle?“) und für Team-Entscheidungen. Welche Klassen und Endpunkte es gerade gibt, steht im Code und in Swagger, nicht hier.

## Inhalt
1. [Ordnerstruktur](#1-ordnerstruktur)
2. [Endpunkte → Swagger](#2-endpunkte--swagger)
3. [Fehlerbehandlung und Exceptions](#3-fehlerbehandlung-und-exceptions)
4. [Offene Entscheidungen](#4-offene-entscheidungen)

---
## 1. Ordnerstruktur 

Paket: `src/main/java/htw/team1/studyPlanner/`


** nach Fachthemen / Entitäten**
```
backend/
├── HELP.md
├── README.md
├── modulplanner.iml
├── mvnw
├── mvnw.cmd
├── pom.xml
└── src/
    ├── main/
    │   ├── java/htw/team1/studyPlanner/
    │   │   ├── StudyplannerApplication.java
    │   │   ├── config/
    │   │   │   └── CorsConfig.java
    │   │   ├── enums/
    │   │   │   ├── Cycle.java
    │   │   │   ├── ModuleForm.java
    │   │   │   └── ModuleType.java
    │   │   ├── exceptions/
    │   │   ├── enrollment/
    │   │   │   ├── controller/
    │   │   │   │   └── EnrollmentController.java
    │   │   │   ├── dto/
    │   │   │   │   ├── EnrollmentRequestDTO.java
    │   │   │   │   └── EnrollmentResponseDTO.java
    │   │   │   ├── entity/
    │   │   │   │   └── Enrollment.java
    │   │   │   ├── repository/
    │   │   │   │   └── EnrollmentRepository.java
    │   │   │   └── service/
    │   │   │       └── EnrollmentService.java
    │   │   ├── module/
    │   │   │   ├── controller/
    │   │   │   │   └── ModuleController.java
    │   │   │   ├── dto/
    │   │   │   │   ├── ModuleRequestDTO.java
    │   │   │   │   └── ModuleResponseDTO.java
    │   │   │   ├── entity/
    │   │   │   │   ├── ModuleOffering.java
    │   │   │   │   └── StudyModule.java
    │   │   │   ├── repository/
    │   │   │   │   ├── ModuleOfferingRepository.java
    │   │   │   │   └── ModuleRepository.java
    │   │   │   └── service/
    │   │   │       └── ModuleService.java
    │   │   ├── semester/
    │   │   │   ├── entity/
    │   │   │   │   └── Semester.java
    │   │   │   ├── repository/
    │   │   │   │   └── SemesterRepository.java
    │   │   │   └── service/
    │   │   │       └── SemesterService.java
    │   │   └── semesterplan/
    │   │       ├── controller/
    │   │       │   └── SemesterPlanController.java
    │   │       ├── dto/
    │   │       │   ├── SemesterPlanCreateResponseDTO.java
    │   │       │   ├── SemesterPlanEmptyRequestDTO.java
    │   │       │   └── SemesterPlanFilledResponseDTO.java
    │   │       ├── entity/
    │   │       │   └── SemesterPlan.java
    │   │       ├── repository/
    │   │       │   └── SemesterPlanRepository.java
    │   │       └── service/
    │   │           └── SemesterPlanService.java
    │   └── resources/
    │       ├── application.properties
    │       ├── application-local.properties
    │       ├── data.sql
    │       ├── static/
    │       └── templates/
    └── test/
        ├── java/htw/team1/studyPlanner/
        │   ├── StudyplannerApplicationTests.java
        │   ├── enrollment/
        │   │   ├── controller/
        │   │   │   └── EnrollmentControllerTest.java
        │   │   └── repository/
        │   │       └── EnrollmentRepositoryTest.java
        │   ├── module/
        │   │   └── controller/
        │   │       └── ModuleControllerTest.java
        │   ├── semester/
        │   │   └── service/
        │   │       └── SemesterServiceTest.java
        │   └── semesterplan/
        │       └── controller/
        │           └── SemesterPlanControllerTest.java
        └── resources/
            └── application.properties
```

## 2. Endpunkte → Swagger

Welche Endpunkte es gibt, mit welchen Feldern und Statuscodes, steht **nicht** im Wiki, sondern wird automatisch aus dem Code erzeugt:

| | |
|---|---|
| Swagger UI | `http://localhost:8080/swagger-ui.html` (bei laufendem Backend) |
| JSON-Beschreibung | `http://localhost:8080/v3/api-docs` |
| Nutzen | Das Frontend sieht Pfade, Request-/Response-Felder und Statuscodes, ohne den Backend-Code zu lesen. Endpunkte lassen sich direkt im Browser ausprobieren (statt Postman) |

> [!IMPORTANT]
> 🔴 Swagger ist noch **nicht** im Repo. Dafür braucht es die Abhängigkeit `springdoc-openapi-starter-webmvc-ui` in der `pom.xml` (eigener Task, siehe [Entscheidungen](#4-offene-entscheidungen)). Bis dahin: Endpunkte stehen in der PR-Beschreibung und im jeweiligen Issue.

**Konvention für Pfade:** Plural, Kleinbuchstaben, englisch, Unterressourcen verschachtelt. Beispiel: `/semester-plans/{planId}/enrollments`.

---

## 3. Fehlerbehandlung und Exceptions

## 3. Fehlerbehandlung und Exceptions

### Aufbau
Der **Service** wirft eine fachliche Exception, ohne etwas über HTTP zu wissen. Der **`GlobalExceptionHandler`** übersetzt sie zentral in den Statuscode und schickt alle Fehler im gleichen JSON-Format ans Frontend.

```
exception/
├── ResourceNotFoundException.java   → 404 Not Found
├── InvalidRequestException.java     → 400 Bad Request
├── ConflictException.java           → 409 Conflict
├── ErrorResponse.java               einheitliches JSON für alle Fehler
└── GlobalExceptionHandler.java      @RestControllerAdvice: übersetzt Exceptions in Antworten
```

```java
// Service: fachlich, ohne HTTP
throw new ConflictException("Modul ist im ausgewaehltem Semesterplan bereits enthalten.");

// GlobalExceptionHandler: einmal für alle
// 409 Conflict
@ExceptionHandler(ConflictException.class)
public ResponseEntity<ErrorResponse> handleConflict(ConflictException ex, HttpServletRequest request) { … }
```

So sieht jede Fehlerantwort aus:
```json
{
  "timestamp": "2026-11-29T10:15:30Z",
  "status": 409,
  "error": "Conflict",
  "message": "Modul ist im ausgewaehltem Semesterplan bereits enthalten.",
  "path": "/semesterplans/5/enrollments"
}
```

**Regeln**
- In neuem Code kein `ResponseStatusException` und kein `try/catch` im Controller.
- Drei allgemeine Exceptions (`ResourceNotFoundException`, `InvalidRequestException`, `ConflictException`) mit verschiedenen Texten reichen. Für jeden Fall eine eigene Klasse (`ModuleAlreadyPlannedException` …) ist erst sinnvoll, wenn das Frontend die Fälle unterscheiden muss.
- Meldungen sind für Nutzerinnen verständlich und enthalten keine internen Details (DB-Meldungen, Stacktraces). Die landen nur im Log.
- Jede Exception-Klasse und jeder Handler hat einen Kommentar mit dem Statuscode.

### Alle Fehlerfälle

| Fall | Beispiel | Status | Exception / Handler |
|---|---|---|---|
| Objekt nicht gefunden | Semesterplan, Belegung, Modul, Semester unbekannt | 404 | `ResourceNotFoundException` · ⚠️ `ModuleService` nutzt noch `ResponseStatusException` |
| Plan existiert schon | zweiter Plan im selben Semester | 409 | `ConflictException` (ab #171) |
| Plan enthält noch Module | nicht leeren Plan löschen | 409 | `ConflictException` (ab #171) |
| Modul schon im Plan | B11 zweimal einplanen | 409 | `ConflictException` |
| Modul nicht angeboten | SoSe-Modul in WiSe-Plan | 409 | `ConflictException` |
| Gleichzeitige Doppel-Anfrage | zwei Klicks schnell hintereinander | 409 | `DataIntegrityViolationException` im Handler, DB-Meldung nur im Log (ab #171) |
| Ungültige Eingabe | Quell- und Zielplan identisch, `targetSemesterPlanId` fehlt | 400 | `InvalidRequestException` |
| Pflichtfeld fehlt | `{}` oder `{"moduleId": null}` beim Einplanen | 400 | ⚠️ ergibt noch 500, Validierung offen (siehe [Entscheidungen](#4-offene-entscheidungen)) |
| Kaputtes JSON / Body fehlt | `{"moduleId": ` | 400 | `HttpMessageNotReadableException` |
| Falscher Typ in der URL | `/semesterplans/abc/enrollments` | 400 | `MethodArgumentTypeMismatchException` |
| Unbekannter Pfad / falsche Methode | `/semesterplanz`, `DELETE /modules` | 404 / 405 | Spring, über den Fallback im einheitlichen Format (ab #171) |
| Ungültiger Wert intern | Semester vom Typ `SONST` | 500 | `IllegalArgumentException` → Fallback. Kann im Ablauf nicht passieren, weil der Turnus berechnet wird. |
| Nicht eingeloggt | ohne Login | 401 | 🔴 Spring Security |
| Fremder Plan | Plan einer anderen Studentin | 403 | 🔴 `ForbiddenException` |
| Alles andere | Programmierfehler | 500 | Fallback `@ExceptionHandler(Exception.class)` mit `LOG.error` (ab #171) |
---

## 4. Offene Entscheidungen

| Thema | Optionen | Vorschlag | Status |
|---|---|---|---|
| Validierung | keine · Bean Validation (`@Valid`) | Bean Validation | offen |

Beschlossene Punkte werden oben als Regel übernommen.
---

Siehe auch: [Backend-Schichten (Spring-Boot)](Backend-Schichten-(Spring-Boot)) · [[Glossar]] · [[Datenbankschema]] · [[Entscheidungslog]] · [[Testen mit MockMvc]]
