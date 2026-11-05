

Diese Seite erklärt, wie wir im Backend Controller-Endpunkte mit **MockMvc** testen. Grundlage ist das Kapitel [Testen](https://jfreiheit.github.io/swe2/) aus dem SWE2-Skript, angepasst an unser Projekt `studyPlanner`.

> [!IMPORTANT]
> Laut [[Definition of Done and Ready]] gilt: **Alle geschriebenen Tests laufen erfolgreich durch.** Ein PR mit roten Tests wird nicht gemergt.

## Was ist MockMvc?

MockMvc ist ein „simulierter Browser“, der in unseren Tests läuft. Statt die App zu starten und `localhost:8080/modules` von Hand im Browser zu öffnen, schickt der Test die Anfrage selbst und prüft die Antwort automatisch: Statuscode (z. B. 200, 404) und JSON-Inhalt. Ein echter Server ist dafür nicht nötig.

## Muss ich etwas installieren?

Nein, kein Plugin.

| Was | Status |
|---|---|
| JUnit- und Maven-Unterstützung in IntelliJ | eingebaut |
| JUnit 5, MockMvc, Hamcrest, AssertJ | kommen über `spring-boot-starter-webmvc-test` aus der `pom.xml` |
| H2 (Test-Datenbank) | **muss einmal in die `pom.xml`**, siehe unten |
| JDK | 21 oder höher (File → Project Structure → SDK) |

## Grundprinzip: Arrange – Act – Assert

Jeder Test macht drei Dinge, immer in dieser Reihenfolge:

1. **Arrange:** Testdaten vorbereiten
2. **Act:** Anfrage an den Endpunkt schicken
3. **Assert:** Antwort prüfen

## Einmalige Einrichtung: Test-Datenbank H2

`@SpringBootTest` startet die ganze App, also auch die Datenbankverbindung. Damit Tests **nicht** an die echte PostgreSQL-Datenbank gehen und nicht von echten Daten abhängen, nutzen wir in Tests die In-Memory-Datenbank H2.

**1. In der `pom.xml` innerhalb von `<dependencies>` ergänzen:**

```xml
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <scope>test</scope>
</dependency>
```

Danach in IntelliJ auf das **Maven-Reload-Symbol** klicken (kleine kreisförmige Pfeile oben rechts in der `pom.xml`).

**2. Neue Datei `src/test/resources/application.properties` anlegen** (den Ordner `resources` unter `src/test` gegebenenfalls erst anlegen):

```properties
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.username=sa
spring.datasource.password=
spring.jpa.hibernate.ddl-auto=create-drop
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.H2Dialect
```

> [!NOTE]
> Diese Einrichtung muss nur **einmal** im Repo gemacht werden. Prüft vorher, ob sie schon auf `main` ist.

## Wo liegen die Tests?

Tests liegen unter `src/test/java`, in **derselben Paketstruktur** wie der Code, den sie testen. Konvention: Klassenname + `Test`.

```
src/main/java/htw/team1/studyPlanner/controller/ModuleController.java
src/test/java/htw/team1/studyPlanner/controller/ModuleControllerTest.java
```

## Aufbau einer Testklasse, Schritt für Schritt

### 1. Klassenkopf

```java
@SpringBootTest
@AutoConfigureMockMvc
class ModuleControllerTest {
```

- `@SpringBootTest`: startet die ganze Spring-App für den Test (Controller, Repositories, Datenbank).
- `@AutoConfigureMockMvc`: stellt ein fertiges `MockMvc`-Objekt bereit.

> [!TIP]
> In Spring Boot 4 liegt `@AutoConfigureMockMvc` in einem neuen Paket: `org.springframework.boot.webmvc.test.autoconfigure.AutoConfigureMockMvc`. Das Skript zeigt noch den alten Pfad aus Boot 3. Wenn der Import rot ist: Zeile löschen, auf die Annotation klicken, `Alt + Enter` drücken und den Vorschlag von IntelliJ nehmen.

### 2. Werkzeuge holen

```java
@Autowired
private MockMvc mockMvc;

@Autowired
private ModuleRepository moduleRepository;
```

`@Autowired` heißt: „Spring, gib mir dieses Objekt.“ Das ist dieselbe Dependency Injection wie im Controller.

- `mockMvc` schickt die Anfragen.
- `moduleRepository` legt unsere eigenen Testdaten in die Datenbank.

### 3. Arrange: Testdaten vor jedem Test

```java
@BeforeEach
void setUp() {
    moduleRepository.deleteAll();
    moduleRepository.save(createModule("TEST1", "Testmodul Eins", "1", 5));
    moduleRepository.save(createModule("TEST2", "Testmodul Zwei", "2", 6));
}

private StudyModule createModule(String id, String name, String semester, int credits) {
    StudyModule module = new StudyModule();
    module.setId(id);
    module.setName(name);
    module.setSemester(semester);
    module.setCredits(credits);
    return module;
}
```

`@BeforeEach` läuft vor **jedem einzelnen** Test. Weil die Tabelle zuerst geleert wird, startet jeder Test sauber und hängt weder von echten Daten noch von anderen Tests ab.

### 4. Act + Assert: ein Test

```java
@Test
void getModuleById_WhenExists_ShouldReturnOkAndModule() throws Exception {
    mockMvc.perform(get("/modules/TEST1"))                        // Act: GET-Anfrage schicken
           .andExpect(status().isOk())                            // Assert: Status 200
           .andExpect(jsonPath("$.name", is("Testmodul Eins")));  // Assert: JSON-Inhalt
}
```

- `@Test` markiert die Methode als Test.
- **Namensmuster:** `wasGetestetWird_WhenSituation_ShouldErgebnis`. Schlägt ein Test fehl, sieht man am Namen sofort, was kaputt ist.
- `perform(get(...))` entspricht dem Eintippen der URL im Browser. Es gibt auch `post(...)`, `put(...)` und `delete(...)`.
- `andExpect(...)` ist jeweils eine Prüfung. Schlägt eine fehl, ist der Test rot.

### 5. JSON auslesen mit `jsonPath`

Angenommen, der Endpunkt liefert:

```json
[ {"id":"TEST1","name":"Testmodul Eins"}, {"id":"TEST2","name":"Testmodul Zwei"} ]
```

| Ausdruck | Bedeutung | Wert |
|---|---|---|
| `$` | die ganze Antwort | die Liste |
| `$[0]` | erstes Element | das Modul TEST1 |
| `$[1].name` | Name des zweiten Elements | `"Testmodul Zwei"` |
| `$.name` | Feld eines einzelnen Objekts | z. B. bei `/modules/{id}` |

Häufige Prüfungen: `is(...)`, `hasSize(2)`, `notNullValue()`.

Typische Status-Prüfungen: `isOk()` (200), `isCreated()` (201), `isNoContent()` (204), `isNotFound()` (404), `isConflict()` (409).

## Beispiel: Tests für die Modul-Endpunkte

| Was wird geprüft | Anfrage | Prüfungen |
|---|---|---|
| Liste aller Module | `get("/modules")` | `isOk()`, `hasSize(2)` |
| Ein bestimmtes Modul | `get("/modules/TEST1")` | `isOk()`, richtige `id` und `name` |
| Unbekannte id | `get("/modules/GIBTSNICHT")` | `isNotFound()` |

<details>
<summary>Vollständige Testklasse anzeigen</summary>

```java
package htw.team1.studyPlanner.controller;

import htw.team1.studyPlanner.entity.StudyModule;
import htw.team1.studyPlanner.repository.ModuleRepository;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.webmvc.test.autocon