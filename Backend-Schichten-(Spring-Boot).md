> Stand: 19.11.2026 · verantwortlich: Elwira · **Entwurf**, Entscheidungen in [Abschnitt 8](#8-entscheidungen) noch offen · Issue: Orga#85

Diese Seite legt fest, **wie wir das Backend aufbauen**. Sie ist die Grundlage zum Programmieren („Wo kommt das hin?“), zum Reviewen („Liegt das an der richtigen Stelle?“) und für Team-Entscheidungen. Welche Klassen und Endpunkte es gerade gibt, steht im Code und in Swagger, nicht hier.

🔴 = gibt es noch nicht, wird bei Bedarf eingeführt

---

## 1. Schichten

```mermaid
flowchart LR
    FE["Frontend<br/>schickt JSON"]
    GATE["Security · Validierung<br/>Login, Eingaben prüfen,<br/>Fehler-Antworten"]
    CTRL["Controller<br/>Endpunkte, Statuscode"]
    SVC["Service<br/>Regeln, Mapping"]
    REPO["Repository<br/>Abfragen"]
    DB[("PostgreSQL")]
    DTO["DTO<br/>Request / Response"]
    ENT["Entity<br/>Tabelle als Klasse"]

    FE --> GATE --> CTRL --> SVC --> REPO --> DB
    CTRL -. "nimmt an,<br/>gibt zurück" .- DTO
    DTO -. "liest, baut" .- SVC
    SVC -. "legt an, ändert" .- ENT
    ENT -. "lädt, speichert" .- REPO

    classDef da fill:#d4f7d4,stroke:#2e7d32,color:#000
    classDef daten fill:#e6f1fb,stroke:#185fa5,color:#000
    classDef fehlt fill:#ffd6d6,stroke:#c62828,stroke-width:2px,stroke-dasharray:6 4,color:#000
    class CTRL,SVC,REPO da
    class DTO,ENT daten
    class GATE fehlt
```

### Request und Response: wer gibt wem was?

```mermaid
sequenceDiagram
    autonumber
    participant FE as Frontend
    box rgb(255,214,214) fehlt noch
        participant GATE as Security · Validierung
    end
    participant C as Controller
    participant S as Service
    participant R as Repository
    participant DB as PostgreSQL

    FE->>GATE: HTTP-Request + JSON
    GATE->>C: Request-DTO
    C->>S: Request-DTO
    Note over S: Regeln prüfen<br/>Request-DTO → Entity
    S->>R: Entity / Suchwerte
    R->>DB: SQL
    DB-->>R: Tabellenzeilen
    R-->>S: Entity
    Note over S: Entity → Response-DTO<br/>(Mapping)
    S-->>C: Response-DTO
    C-->>FE: Status (200/201) + JSON

    rect rgb(255,214,214)
        Note over S,FE: Fehlerfall: Service wirft Exception → Exception-Handler (fehlt noch) → Status (400/404/409) + Fehler-JSON
    end
```

Durchgezogen = Request (hin), gestrichelt = Response (zurück). Die Beschriftung zeigt die **Datenform**, die übergeben wird.


---

## 2. Ordnerstruktur (zur Abstimmung)

Paket: `src/main/java/htw/team1/studyPlanner/`

**Variante A: nach Schichten** (so ist es heute)
```
├── config/          technische Einstellungen (CORS, später Security, Swagger)
├── controller/      alle REST-Endpunkte
├── service/         alle fachlichen Regeln
├── repository/      alle Datenbankabfragen
├── entity/          alle Tabellen als Klassen + Enums
├── dto/
│   ├── request/     was das Frontend schickt          🔴 heute alle in dto/
│   └── response/    was das Backend zurückgibt        🔴
├── exception/       eigene Exceptions + Handler       🔴 siehe Abschnitt 7
└── security/        Login, Rollen                     🔴 eigene User Story
```

**Variante B: nach Fachthemen**
```
├── common/
│   ├── config/      CORS, Security, Swagger
│   └── exception/   Handler + allgemeine Exceptions
    └── security/    Login, Rollen, Zugriffsschutz 
├── module/          ModuleController, ModuleService, ModuleRepository, StudyModule, Module…DTO
├── semester/        SemesterService, SemesterRepository, Semester
├── semesterplan/    SemesterplanController, …Service, …Repository, Semesterplan, Semesterplan…DTO
└── enrollment/      BelegungController, …Service, …Repository, Belegung, Modulangebot, Belegung…DTO
```

| | A: nach Schichten | B: nach Fachthemen |
|---|---|---|
| Schichten erkennen | ✅ auf einen Blick, gut zum Lernen | ⚪ nur über die Klassennamen |
| Eine User Story ändern | ⚪ Dateien in 4–5 Ordnern | ✅ meist ein Ordner |
| Bei vielen Klassen | ⚪ Ordner werden lang | ✅ bleibt übersichtlich |
| Merge-Konflikte | ⚪ alle arbeiten in denselben Ordnern | ✅ weniger, weil Themen getrennt sind |
| Passt zu Skript, Wiki, Miro | ✅ | ⚪ alles müsste angepasst werden |
| Umstellung | ✅ keine | ⚪ alle Klassen verschieben, alle offenen Branches betroffen |
| Zuordnung unklarer Klassen | ✅ eindeutig | ⚪ z. B. `Modulangebot`: zu `module/` oder `enrollment/`? |

**Vorschlag:** A behalten. B lohnt sich erst bei deutlich mehr Fachthemen (Login, Prüfungsversuche, Voraussetzungen …). Neue Ordner nur nach Team-Entscheidung anlegen.

---

## 3. Endpunkte → Swagger

Welche Endpunkte es gibt, mit welchen Feldern und Statuscodes, steht **nicht** im Wiki, sondern wird automatisch aus dem Code erzeugt:

| | |
|---|---|
| Swagger UI | `http://localhost:8080/swagger-ui.html` (bei laufendem Backend) |
| JSON-Beschreibung | `http://localhost:8080/v3/api-docs` |
| Nutzen | Das Frontend sieht Pfade, Request-/Response-Felder und Statuscodes, ohne den Backend-Code zu lesen. Endpunkte lassen sich direkt im Browser ausprobieren (statt Postman) |

> [!IMPORTANT]
> 🔴 Swagger ist noch **nicht** im Repo. Dafür braucht es die Abhängigkeit `springdoc-openapi-starter-webmvc-ui` in der `pom.xml` (eigener Task, siehe [Entscheidungen](#8-entscheidungen)). Bis dahin: Endpunkte stehen in der PR-Beschreibung und im jeweiligen Issue.

**Konvention für Pfade:** Plural, Kleinbuchstaben, englisch, Unterressourcen verschachtelt. Beispiel: `/semester-plans/{planId}/enrollments`.

---

## 4. Was gehört in welche Schicht?

### Controller · `controller/`
| Darf | Darf nicht |
|---|---|
| `@RestController`, `@GetMapping`, `@PostMapping` … | fachliche Regeln prüfen |
| Request-DTO annehmen (🔴 mit `@Valid` prüfen lassen) | Repositories aufrufen |
| Service aufrufen, `ResponseEntity` mit Status + Response-DTO zurückgeben | Entities zurückgeben |

Name: `<Ding>Controller`. Eine Methode hat idealerweise nur 2–3 Zeilen.

### Service · `service/`
| Darf | Darf nicht |
|---|---|
| fachliche Regeln prüfen (existiert? doppelt? erlaubt?) | SQL schreiben |
| Repositories aufrufen, Entities anlegen und ändern | HTTP kennen (sobald es eigene Exceptions gibt) |
| Request-DTO in Entity umwandeln ([Mapping](#5-mapping)) | andere Services im Kreis aufrufen |
| fachliche Exceptions werfen | |
| 🔴 mehrere Schreibvorgänge mit `@Transactional` bündeln | |

Name: `<Ding>Service`. Methoden nach dem, was fachlich passiert (`createPlan`, `planModule`).

> [!NOTE]
> Manche Regeln kann nur der Service sicherstellen, z. B. „Modulangebot und Semesterplan einer Belegung liegen im selben Semester“. Solche Regeln als Kommentar an der Entity vermerken und mit einem Test absichern.

### Repository · `repository/`
| Darf | Darf nicht |
|---|---|
| `extends JpaRepository<Entity, IdTyp>` | Entscheidungen treffen |
| Abfragen über Methodennamen (`findBy…`, `existsBy…`) | Statuscodes kennen |
| `@Query`, `@EntityGraph` (gegen N+1) | |

Methodennamen hängen an den Feldnamen der Entity. Wird ein Feld umbenannt, muss die Methode mit.

### Entity · `entity/`
| Darf | Darf nicht |
|---|---|
| `@Entity`, `@Table`, `@Column`, `@ManyToOne` | über die API nach außen gehen |
| DB-Regeln: `nullable = false`, `@UniqueConstraint` | einen Setter für die ID haben |
| kleine Methoden zum **eigenen** Zustand (z. B. `Semester.getLabel()` → „WiSe 2026/27“) | DTOs kennen |

- Beziehungen als Objekt, nicht als ID: `private Semester semester`, nicht `Long semesterId`.
- Ein Enum hat **eine** Bedeutung. 
- Tabellen und Spalten: siehe [[Datenbankschema]], Namen nach [[Glossar]].

### DTO · `dto/`
| Request (Frontend → Backend) | Response (Backend → Frontend) |
|---|---|
| nur, was die Nutzerin **eingibt oder auswählt** | was das Frontend **anzeigt oder weiterverwendet** |
| keine eigene ID, keine `userId` | die neue ID immer mit |
| 🔴 Validierung (`@NotNull`, `@NotBlank`) | gleiche Daten = gleicher Feldname in allen DTOs |

Name: `<Ding>RequestDTO` / `<Ding>ResponseDTO`, als `record`.

### Config · `config/`
Technische Einstellungen für die ganze App, z. B. `CorsConfig`: erlaubt dem Frontend (`localhost:4200`), das Backend aufzurufen. Auch `application.properties` gilt für alle. Änderungen dort immer in der PR-Beschreibung erwähnen.

---

## 5. Mapping

**Mapping** heißt: Daten von einer Form in eine andere umfüllen, z. B. von der Entity `Semesterplan` (Datenbank-Form) in das `SemesterplanResponseDTO` (API-Form). Dabei wird nichts berechnet oder geprüft, nur Feld für Feld übertragen.


Kein eigener Mapper-Ordner. Die Richtung entscheidet:

| Richtung | Wohin | Warum |
|---|---|---|
| Entity → Response-DTO | **ins DTO**, als `static from(Entity)` | braucht nur die Entity, keine Datenbank |
| Request-DTO → Entity | **in den Service** | braucht meist die Datenbank (z. B. `semesterId` → `Semester` laden) |

```java
public record SemesterplanResponseDTO(Long planId, Long semesterId, String semesterLabel) {
    public static SemesterplanResponseDTO from(Semesterplan plan) {
        return new SemesterplanResponseDTO(
                plan.getPlanId(),
                plan.getSemester().getSemesterId(),
                plan.getSemester().getLabel());
    }
}
// im Service:
return SemesterplanResponseDTO.from(saved);
```

Das DTO darf die Entity kennen, **nie umgekehrt**.

---

## 6. Fehlerbehandlung und Exceptions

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

## 7. Entscheidungen

| Thema | Optionen | Vorschlag | Status |
|---|---|---|---|
| Fehlerbehandlung | `ResponseStatusException` im Service · eigene Exceptions + `@RestControllerAdvice` (siehe 7.) | eigene Exceptions + Handler | offen |
| Validierung | keine · Bean Validation (`@Valid`) | Bean Validation | offen |
| Mapping | Mapper-Klassen · im DTO · im Service | wie [Abschnitt 5](#5-mapping) | offen |
| API-Doku | keine · Swagger (springdoc) | Swagger | offen |
| DTO-Ordner | alle in `dto/` · `request/` + `response/` | aufteilen | offen |
| Ordnerstruktur | A nach Schichten · B nach Fachthemen (siehe 2.) | A | offen |
| Namen | Deutsch · Englisch nach [[Glossar]] | Englisch | beschlossen (Daily 17.11.), Glossar offen |
| Turnus / Semestertyp | ein Enum · zwei Enums | zwei Enums. Vorher klären: was heißt `SONST`? | offen |
| Transaktionen | keine · `@Transactional` im Service | `@Transactional` bei mehreren Schreibvorgängen | offen |

Beschlossene Punkte wandern ins [[Entscheidungslog]] und werden oben als Regel übernommen.

---

## 8. Neuen Endpunkt bauen: Reihenfolge

1. **Entity:** Braucht es eine neue Tabelle oder ein neues Feld? Pflichtfelder `nullable = false`, Eindeutiges als `@UniqueConstraint`.
2. **Repository:** Welche Abfragen braucht der Service? Als Methodenname, bei mehreren Tabellen mit `@EntityGraph`.
3. **DTOs:** Request (nur Auswahl der Nutzerin) und Response (mit `from()`).
4. **Service:** Regeln prüfen, Fehlerfälle → Statuscode nach [Abschnitt 6](#6-statuscodes).
5. **Controller:** Pfad nach Konvention, Service aufrufen, Status zurückgeben.
6. **Tests:** Erfolgsfall und jeder Fehlerfall aus Schritt 4 (siehe [[Testen mit MockMvc]]).
7. **Prüfen:** in Swagger bzw. Postman ausprobieren, PR-Beschreibung mit Endpunkt und Testanleitung.

---
Siehe auch: [[Code-Review Backend]] · [[Glossar]] · [[Datenbankschema]] · [[Entscheidungslog]] · [[Testen mit MockMvc]]
