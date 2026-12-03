Fehlerbehandlung und Exceptions

### Kurz erklärt

Wenn etwas schiefgeht, wirft der **Service** eine Exception mit einem verständlichen deutschen Text. Der **`GlobalExceptionHandler`** fängt sie an einer zentralen Stelle ab und macht daraus eine Antwort mit Statuscode. Das **Frontend** zeigt dann eine Snackbar. Bei Fehlern der Nutzerin (4xx) erscheint der Text vom Backend, bei Serverfehlern (5xx) oder wenn das Backend nicht erreichbar ist, ein eigener Text (fallbakcmessage) im Frontend.

### Backend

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
throw new ConflictException("Modul '" + module.getName() + "' ist im " + plan.getSemesterLabel() + " bereits eingeplant.");
```

Jede Fehlerantwort sieht gleich aus, in ErrorResponse definiert -> als Body zur Übergabe

```json
{
  "timestamp": "2026-12-03T10:15:00Z",
  "status": 409,
  "error": "Conflict",
  "message": "Modul 'Programmierung 1' ist im WiSe 2026/27 bereits eingeplant.",
  "path": "/semesterplans/5/enrollments"
}
```

Einzige Ausnahme: Ohne gültigen Login-Token kommt nur Status 401 **ohne Body**.

### Frontend

| Status | Angezeigter Text |
|---|---|
| 4xx mit `message` | Text vom Backend |
| 4xx ohne `message`, 5xx, 0 (nicht erreichbar) | eigener Text, z. B. „Modul konnte nicht eingeplant werden.“ |

```ts
const isClientError = err.status >= 400 && err.status < 500;
const backendMessage = err.error?.message;
const message = isClientError && backendMessage ? backendMessage : fallbackMessage;
```


### Regeln

- Bis jetzt nur die drei eigenen Exceptions werfen, kein `ResponseStatusException`, kein `try/catch` im Controller.
- Texte für Nutzerinnen schreiben, ohne technische Details. SQL-Meldungen und Stacktraces gehören nur ins Log, sodass sie Userin diese nicht bekommt. 
- Eingaben im DTO mit `@Valid` prüfen, fachliche Regeln im Service.
- Jede Exception-Klasse und jeder Handler bekommt einen Kommentar mit dem Statuscode.

### Alle Fehlerfälle

| Status | Fälle | Exception / Handler |
|---|---|---|
| **400** Bad Request | Ungültige Eingabe (Quell- und Zielplan identisch, `moduleId` / `targetSemesterPlanId` fehlt) | `InvalidRequestException` |
| | Passwörter ungleich bei Registrierung | `InvalidRequestException` |
| | Feld-Validierung: E-Mail leer/ungültig, Passwort unter 8 Zeichen | `MethodArgumentNotValidException` |
| | Kaputtes JSON / Body fehlt | `HttpMessageNotReadableException` |
| | Falscher Typ in der URL (`/semesterplans/abc/...`) | `MethodArgumentTypeMismatchException` |
| **401** Unauthorized | Falsche Login-Daten, gleicher Text für alle Fälle | `BadCredentialsException` |
| | Nicht eingeloggt / Token abgelaufen, ⚠️ ohne Body | Spring Security |
| **404** Not Found | Semesterplan, Belegung, Modul oder Semester nicht gefunden | `ResourceNotFoundException` |
| | Fremder Semesterplan, bewusst kein 403 | `ResourceNotFoundException` |
| | Unbekannter Pfad (`/semesterplanz`) | Spring, über den Fallback, siehe unten  |
| **405** Method Not Allowed | Falsche HTTP-Methode (`DELETE /modules`) | Spring, über den Fallback, Spring erkennt den Fehler selbst, unser Fallback-Handler übernimmt nur den Statuscode und gibt ihn im einheitlichen Format zurück. Bei DELETE /modules kommt zum Beispiel Status 405 mit "message": "Method 'DELETE' is not supported." zurück, nicht 500. |
| **409** Conflict | Plan für dieses Semester existiert schon | `ConflictException` |
| | Plan enthält noch Module (beim Löschen) | `ConflictException` |
| | Modul schon im Plan | `ConflictException` |
| | Modul im Semester nicht angeboten | `ConflictException` |
| | E-Mail schon registriert | `ConflictException` |
| | Doppelklick (Unique-Constraint), DB-Meldung nur im Log | `DataIntegrityViolationException` |
| **500** Internal Server Error | Ungültiger Wert intern (Semester vom Typ SONST, falsche Semester-Reihenfolge) | `IllegalArgumentException` → Fallback |
| | Alles andere (Programmierfehler), Stacktrace im Log | Fallback `Exception.class` |