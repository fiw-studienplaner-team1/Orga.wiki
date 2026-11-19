> Stand: 19.11.2026 · verantwortlich: Elwira · **Entwurf**, offene Entscheidungen in [Backend-Architektur](Backend-Architektur#4-offene-entscheidungen) · Issue: Orga#85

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

## 2. Was gehört in welche Schicht?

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
| Request-DTO in Entity umwandeln ([Mapping](#3-mapping)) | andere Services im Kreis aufrufen |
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

## 3. Mapping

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

## 4. Neuen Endpunkt bauen: Reihenfolge

1. **Entity:** Braucht es eine neue Tabelle oder ein neues Feld? Pflichtfelder `nullable = false`, Eindeutiges als `@UniqueConstraint`.
2. **Repository:** Welche Abfragen braucht der Service? Als Methodenname, bei mehreren Tabellen mit `@EntityGraph`.
3. **DTOs:** Request (nur Auswahl der Nutzerin) und Response (mit `from()`).
4. **Service:** Regeln prüfen, Fehlerfälle → Statuscode nach [Fehlerbehandlung](Backend-Architektur#3-fehlerbehandlung-und-exceptions).
5. **Controller:** Pfad nach Konvention, Service aufrufen, Status zurückgeben.
6. **Tests:** Erfolgsfall und jeder Fehlerfall aus Schritt 4 (siehe [[Testen mit MockMvc]]).
7. **Prüfen:** in Swagger bzw. Postman ausprobieren, PR-Beschreibung mit Endpunkt und Testanleitung.

---

Siehe auch: [Backend-Architektur](Backend-Architektur) · [[Glossar]] · [[Datenbankschema]] · [[Entscheidungslog]] · [[Testen mit MockMvc]]
