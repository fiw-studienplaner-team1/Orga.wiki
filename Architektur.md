> Stand: 29.11.2026 · verantwortlich: Elwira · **Entwurf**, Entscheidungen in [Abschnitt 4](#4-offene-entscheidungen) noch offen · Issue: Orga#85

Diese Seite legt fest, **wie wir das Backend aufbauen**. Sie ist die Grundlage zum Programmieren („Wo kommt das hin?“), zum Reviewen („Liegt das an der richtigen Stelle?“) und für Team-Entscheidungen. Welche Klassen und Endpunkte es gerade gibt, steht im Code und in Swagger, nicht hier.

## Inhalt
1. [Ordnerstruktur](#1-ordnerstruktur)
2. [Endpunkte → Swagger](#2-endpunkte--swagger)
3. [Offene Entscheidungen](#4-offene-entscheidungen)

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
    │   │       │   ├── SemesterPlanResponseDTO.java
    │   │       │   ├── SemesterPlanRequestDTO.java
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
## 3. Offene Entscheidungen

| Thema | Optionen | Vorschlag | Status |
|---|---|---|---|
| Validierung | keine · Bean Validation (`@Valid`) | Bean Validation | offen |

Beschlossene Punkte werden oben als Regel übernommen.
---

Siehe auch: [Backend-Schichten (Spring-Boot)](Backend-Schichten-(Spring-Boot)) · [[Glossar]] · [[Datenbankschema]] · [[Entscheidungslog]] · [[Testen mit MockMvc]]
