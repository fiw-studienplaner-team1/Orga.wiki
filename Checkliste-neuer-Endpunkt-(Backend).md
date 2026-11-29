> Stand: 26.11.2026 · Was man alles braucht, wenn man einen neuen Endpunkt baut (To-do aus [[19.11.26 Großes Donnerstagtreffen]], aufbauend auf Elwiras Vorschlag) · Beispiel: `GET /modules/{id}`

**Reihenfolge:** von unten nach oben, also von der Datenbank zum Controller, dann Tests und Doku.

## 0. Vorbereitung
- [ ] Story bzw. Task liegt im **backend-Repo** und erfüllt die [[DoR|Definition of Done and Ready]]
- [ ] Branch nach unserer Regel angelegt: `B-US-<nr>/feature-<kurzbeschreibung>`
- [ ] Begriffe im [[Glossar]] nachgeschaut. Fehlt ein Begriff, erst ergänzen bzw. im Team klären.
- [ ] Architektur-Skizze für den Endpunkt (Task „Architektur skizzieren“), siehe [[Backend Architektur]]

## 1. Entity (Datenbank-Tabelle)
*Nur wenn es die Entity noch nicht gibt bzw. sie neue Felder braucht.*
- [ ] Klasse mit `@Entity` im Ordner des Fachthemas, z. B. `module/Module.java`
- [ ] Tabellenname im **Plural**: `@Table(name = "modules")`
- [ ] ID heißt `id`, Typ `Long`, `@Id @GeneratedValue`
- [ ] Alle Felder auf Englisch nach dem Glossar
- [ ] Enums im Unterordner `enums/`
- [ ] Datenbankschema im Wiki aktualisiert ([[Datenbankschema]])

## 2. Repository (Datenbankzugriff)
- [ ] Interface `ModuleRepository extends JpaRepository<Module, Long>`
- [ ] Eigene Abfragen nur, wenn nötig (z. B. `findByName(...)`)

## 3. DTO (was nach außen geht)
- [ ] Eigene Klasse für die Antwort, z. B. `ModuleResponseDTO`. Die Entity wird **nicht** direkt zurückgegeben.
- [ ] Bei `POST`/`PUT`: eigene Klasse für die Anfrage, z. B. `ModuleRequestDTO`, mit Validierung (`@NotBlank`, `@Min` …) - noch offen
- [ ] Feldnamen passen zum Glossar und zum Frontend

## 4. Service (Logik)
- [ ] Klasse mit `@Service`, z. B. `ModuleService`
- [ ] Holt die Daten über das Repository und wandelt sie in DTOs um
- [ ] Fehlerfälle über unsere **eigenen Exception-Klassen**, z. B. `throw new ModuleNotFoundException(id)`, statt `return null`

## 5. Controller (HTTP)
- [ ] Klasse mit `@RestController` und `@RequestMapping("/modules")`
- [ ] Methode mit der passenden Annotation: `@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping`
- [ ] Pfad auf Englisch, im **Plural**, klein geschrieben: `/modules`, `/modules/{id}`
- [ ] Der Controller ruft **nur den Service** auf und enthält keine Logik
- [ ] Richtige Statuscodes:

| Fall | Code |
|---|---|
| Erfolg mit Daten | `200 OK` |
| Neu angelegt (`POST`) | `201 Created` |
| Erfolgreich gelöscht | `204 No Content` |
| Ungültige Eingabe | `400 Bad Request` |
| Nicht angemeldet | `401 Unauthorized` |
| Keine Berechtigung | `403 Forbidden` |
| Nicht gefunden | `404 Not Found` |
| Passt nicht zum Datenstand (gibt es schon, nicht angeboten …) | `409 Conflict` |
| Unerwarteter Fehler | `500 Internal Server Error` (kommt automatisch vom Fallback-Handler) |

## 6. Fehlerbehandlung [Exceptions](https://github.com/fiw-studienplaner-team1/Orga/wiki/Architektur#3-fehlerbehandlung-und-exceptions)
- [ ] Der **Service** wirft die passende Exception aus `exception/`:
  `ResourceNotFoundException` → 404 · `InvalidRequestException` → 400 · `ConflictException` → 409
- [ ] Eine neue Exception-Klasse nur, wenn das Frontend den Fall unterscheiden muss (dann mit Handler und Statuscode-Kommentar)
- [ ] Kein `ResponseStatusException` und kein `try/catch` im Controller, der `GlobalExceptionHandler` übersetzt zentral
- [ ] Fehlermeldungen sind verständlich und enthalten keine internen Details

## 7. Tests
Siehe [[Testen mit MockMvc]].
- [ ] Testklasse im gleichen Paket unter `src/test/java`, z. B. `ModuleControllerTest`
- [ ] **Erfolgsfall** getestet (z. B. `200` und richtige Daten)
- [ ] **Fehlerfall** getestet (z. B. `404` bei unbekannter id, `400` bei falscher Eingabe)
- [ ] Testdaten in `@BeforeEach`, Test-DB ist H2
- [ ] `.\mvnw.cmd test`: alles grün ✅

## 8. Dokumentation
- [ ] Endpunkt erscheint in **Swagger** (`http://localhost:8080/swagger-ui.html`). Bei Bedarf `@Operation(summary = "...")` ergänzen.
- [ ] Neue Begriffe im [[Glossar]], neue Tabellen im [[Datenbankschema]]
- [ ] Offene Stellen mit `// TODO:` markiert

## 9. Abschluss
- [ ] Code formatiert (Strg + Alt + L, siehe [[Code-Formatierung]])
- [ ] Commit-Nachrichten nach unserer Regel: `<typ>: Beschreibung (<task-nr>)`
- [ ] Branch auf aktuellen `main` gebracht ([[Rebase Workflow]])
- [ ] Pull Request mit ausgefülltem Template, Issue verknüpft
- [ ] Review anfragen, siehe [[Code-Review Workflow]]

## Überblick: Welche Dateien entstehen?
```
src/main/java/htw/team1/studyPlanner/module/
├── Module.java                     ← Entity
├── ModuleRepository.java           ← Repository
├── ModuleService.java              ← Service
├── ModuleController.java           ← Controller
├── dto/
│   ├── ModuleResponseDTO.java
│   └── ModuleRequestDTO.java       ← nur bei POST/PUT
├── enums/
│   └── ModuleType.java
└── exception/
    └── ModuleNotFoundException.java

src/test/java/htw/team1/studyPlanner/module/
└── ModuleControllerTest.java
```

> [!NOTE]
> Die Ordnerstruktur ist noch offen (Entscheidung „Backend nach Fachthemen bzw. Entities sortieren“). Den Baum bitte anpassen, sobald sie feststeht.

---
Siehe auch: [[Backend-Schichten]] · [[Testen mit MockMvc]] · [[Code-Review Workflow]] · [[Glossar]]