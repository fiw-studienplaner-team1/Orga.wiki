> Stand: 19.11.2026 · verantwortlich: Elwira · **Entwurf**, Entscheidungen in [Abschnitt 4](#4-offene-entscheidungen) noch offen · Issue: Orga#85

Diese Seite legt fest, **wie wir das Backend aufbauen**. Sie ist die Grundlage zum Programmieren („Wo kommt das hin?“), zum Reviewen („Liegt das an der richtigen Stelle?“) und für Team-Entscheidungen. Welche Klassen und Endpunkte es gerade gibt, steht im Code und in Swagger, nicht hier.

🔴 = gibt es noch nicht, wird bei Bedarf eingeführt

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

### Heute
Der Service wirft direkt `ResponseStatusException(HttpStatus.NOT_FOUND, "…")`. Spring macht daraus die HTTP-Antwort, den Text schickt es dank `include-message=always` mit.

### Mit eigenem Ordner `exception/`
```
exception/
├── NotFoundException.java          → 404
├── ConflictException.java          → 409
├── ForbiddenException.java         → 403   (mit Login)
├── ErrorResponse.java              einheitliches JSON für alle Fehler
└── GlobalExceptionHandler.java     @RestControllerAdvice: übersetzt Exceptions in Antworten
```
```java
// Service: fachlich, ohne HTTP
throw new NotFoundException("Semester " + id + " nicht gefunden.");

// GlobalExceptionHandler: einmal für alle
@ExceptionHandler(NotFoundException.class)
ResponseEntity<ErrorResponse> handle(NotFoundException e) { … 404 … }
```

| | Vorteile | Nachteile |
|---|---|---|
| **heute** (`ResponseStatusException`) | ✅ nichts einzurichten · ✅ Statuscode steht direkt im Service | ⚪ Service kennt HTTP · ⚪ jeder Service baut Fehler selbst · ⚪ Fehler-JSON nicht steuerbar · ⚪ DB- und Eingabefehler werden zu 500 |
| **eigener Ordner + Handler** | ✅ Service bleibt fachlich · ✅ alle Fehler im gleichen JSON-Format, gut fürs Frontend · ✅ DB-Constraint- und Validierungsfehler zentral abfangbar · ✅ ein Ort für alle Statuscodes | ⚪ mehr Klassen · ⚪ einmalig einrichten und alle Services umstellen · ⚪ neue Begriffe (`@RestControllerAdvice`) |

### Alle Fehlerfälle, die wir heute haben oder bald brauchen

| Fall | Beispiel | Status | Heute | Mit Handler |
|---|---|---|---|---|
| Objekt nicht gefunden | Semester, Semesterplan, Modul unbekannt | 404 | `ResponseStatusException` | `NotFoundException` |
| Plan existiert schon | zweiter Plan im selben Semester | 409 | `ResponseStatusException` | `ConflictException` |
| Modul schon im Plan | B11 zweimal einplanen | 409 | `ResponseStatusException` | `ConflictException` |
| Modul nicht angeboten | SoSe-Modul in WiSe-Plan | 409 | `ResponseStatusException` | `ConflictException` |
| Gleichzeitige Doppel-Anfrage | zwei Klicks schnell hintereinander | 409 | ⚠️ 500 (Constraint) | `DataIntegrityViolationException` im Handler abfangen |
| Pflichtfeld fehlt | `{}` oder `{"moduleId": null}` | 400 | ⚠️ 500 | Validierung → `MethodArgumentNotValidException` im Handler |
| Kaputtes JSON | `{"moduleId": ` | 400 | 400 (Spring) | `HttpMessageNotReadableException`, einheitliches Format |
| Falscher Typ in der URL | `/semesterplans/abc/enrollments` | 400 | 400 (Spring) | `MethodArgumentTypeMismatchException`, einheitliches Format |
| Ungültiger Wert intern | Semester vom Typ `SONST` | 400 / 500 | `IllegalArgumentException` → 500 | eigene Exception oder zwei Enums (dann entfällt der Fall) |
| Nicht eingeloggt | ohne Login | 401 | 🔴 | Spring Security |
| Fremder Plan | Plan einer anderen Studentin | 403 | 🔴 | `ForbiddenException` |
| Alles andere | Programmierfehler | 500 | Spring-Standard | Fallback `@ExceptionHandler(Exception.class)` mit Log |

Zwei allgemeine Exceptions (`NotFoundException`, `ConflictException`) mit verschiedenen Texten reichen. Für jeden Fall eine eigene Klasse (`ModuleAlreadyPlannedException` …) ist erst sinnvoll, wenn das Frontend die Fälle unterscheiden muss.

---

## 4. Offene Entscheidungen

| Thema | Optionen | Vorschlag | Status |
|---|---|---|---|
| Fehlerbehandlung | `ResponseStatusException` im Service · eigene Exceptions + `@RestControllerAdvice` (siehe 3.) | eigene Exceptions + Handler | JA |
| Validierung | keine · Bean Validation (`@Valid`) | Bean Validation | offen |
| Ordnerstruktur | A nach Schichten · B nach Fachthemen (siehe 1.) | B | JA, B |

Beschlossene Punkte werden oben als Regel übernommen.
---

Siehe auch: [Backend-Schichten (Spring-Boot)](Backend-Schichten-(Spring-Boot)) · [[Glossar]] · [[Datenbankschema]] · [[Entscheidungslog]] · [[Testen mit MockMvc]]
