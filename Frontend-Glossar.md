## Refinement Frontend: Namen 

### A. Prüfen:
- `Semesterplan` heißt jetzt `SemesterPlan` (Interface wie im BE)
- `Enrollment.moduleOfferingId` ist im FE entfernt: Teamregel „Modulangebot geht nie ans Frontend
- Planer zeigt `moduleNumber` statt `moduleId` (über `moduleNumberById`), BE muss nichts mitliefern

### B. Anzupassen: Regel Code ist Englisch, Kommentare/Fehler auf Deutsch

| # | Thema | Ist | Vorschlag |
|---|---|---|---|
| 1 | Planer-Seite: 4 Schreibweisen | Ordner `moduleplanner/`, Klasse `Moduleplanner`, Selector `app-modulplaner`, Route `/moduleplanner` | `module-planner/` · `ModulePlanner` · `app-module-planner` · `/module-planner` |
| 2 | Übersicht deutsch | `ModuleUebersicht` / `module-uebersicht/` | `ModuleList` / `module-list/` / `app-module-list` |
| 3 | Service-Namen | `ModulApi` (`modul-api.ts`), `SemesterplanApi` | `ModuleApi`, `SemesterPlanApi` |
| 4 | Methodennamen in Services | `getModule()` (liefert Liste), `addSemesterplan()`, `addEnrollment()`, `updateEnrollment()` (= verschieben) | Regel: `getAllXyz()` / `getXyzById()` / `createXyz()` / `updateXyz()` / `deleteXyzById()` → z. B. `getAllModules()`, `createSemesterPlan()`, `createEnrollment()`, `moveEnrollment()` |
| 5 | `GET /modules` doppelt | `ModulApi.getModule()` und `SemesterplanApi.getModules()` | nur in `ModuleApi` behalten |
| 6 | `@Service()` vs. `@Injectable` | `ModulApi`, `ModulePrerequisitesApi` mit `@Service()`, `SemesterplanApi` mit `@Injectable` | einheitlich `@Service()` |
| 7 | JSON-Feld `modules` im Semesterplan | `SemesterPlan.modules: Enrollment[]` (FE + BE-DTO) | `enrollments`, nur gleichzeitig in FE und BE. Der Eintrag in modules ist ein Enrollment. |
| 8 | Ladezustand | Übersicht/Detail: `'loading' \| 'error' \| 'ok'`, Planer: `string` mit `'laden' \| 'fehler'` | gemeinsamer Typ `LoadStatus` |
| 9 | Signal-Namen | Übersicht `module` (Liste), Planer `semesterplan` (Liste) | `modules`, `semesterPlans` |
| 10 | Kurz-Turnus | Methode `cycleLabel()` im Planer („WiSe“/„SoSe“), gleicher Name wie die Label-Konstante in Übersicht/Detail | Kurzform als Konstante `CYCLE_SHORT_LABEL` in `models/module.ts`, im Planer als `cycleShortLabel` einbinden  |
| 11 | „keine Angabe“ | Übersicht einmal `'k.A'`, sonst `'k. A.'` | überall `'k. A.'` |
| 12 | Ordner | `confirm-dialog/` direkt in `app/` (enthält auch `ConfirmService`) | nach `shared/` siehe Frintend-Architektur|
| 13 | Fehlende Route | keine `**`-Route, Navbar mit TODO in `app.html` | `NotFound`-Seite; Navbar-Platz klären |

### C. Kleinigkeiten (ohne Abstimmung)
- `ModulApi.getModuleById()` wird nirgends benutzt (Detail nutzt `getModuleWithDetails()`) → erstmal behalten!

- Die Backend-Adresse `http://localhost:8080` steht heute fest in jedem API-Service und in den Tests. Künftig steht sie nur noch in einer Datei.

### 1. Neue Datei `src/app/services/api.config.ts`

```ts
// Adresse des Backends. Nur hier ändern.
export const API_URL = 'http://localhost:8080';
```

### 2. Services nutzen die Konstante

```ts
// modul-api.ts
import { API_URL } from './api.config';
private baseUrl = `${API_URL}/modules`;

// semesterplan-api.ts
import { API_URL } from './api.config';
private baseUrl = API_URL;

// module-prerequisites-api.ts
import { API_URL } from './api.config';
private baseUrl = API_URL;
```

Das Feld heißt überall einheitlich `baseUrl` (heute gemischt `url` / `baseUrl`).

### 3. Tests nutzen die Konstante

Die Specs prüfen die URL heute als festen Text, z. B. `expectOne('http://localhost:8080/modules')`.
Ohne Anpassung bliebe die Adresse dort weiter hart drin.

```ts
import { API_URL } from '../services/api.config';
httpMock.expectOne(`${API_URL}/modules`);
```

Betroffen:
- `services/modul-api.spec.ts`
- `services/semesterplan-api.spec.ts`
- `services/module-prerequisites-api.spec.ts`
- `module-uebersicht/module-uebersicht.spec.ts`
- `module-detail/module-detail.spec.ts`
- `shared/enroll-button/enroll-button.spec.ts`


 
---
# Frontend-Glossar

> Zielbild nach dem Refinement Frontend · Gegenstück zum [Backend-Glossar](Backend-Glossar)

Dieses Glossar zeigt, wie Fachbegriffe im Angular-Code heißen und welchem Backend-Feld sie entsprechen.
**Ziel:** Gleiche Sache = gleicher Name, vom Datenbankfeld bis zum Template.
Angular-Grundbegriffe (Signal, Service, Route …) stehen in [Frontend-Fachbegriffe](Frontend-Fachbegriffe).

>>Stand 17.12.2026 NOCH nicht DONE, es fehlen noch Teile, da noch nicht entwickelt

**Legende:** ✅ wie im Backend · *nur FE* = kein Backend-Gegenstück

---

## Namensregeln

| Was | Schreibweise | Beispiel |
|---|---|---|
| Interface / Type / Klasse | `PascalCase`, Name wie Backend-Klasse | `Module`, `SemesterPlan` |
| Feld / Signal / Methode | `camelCase`, Feld = JSON-Feld vom Backend | `weeklyHours` |
| Liste vs. Einzelwert | Liste im Plural, Einzelwert im Singular | `modules` / `module` |
| Konstante | `UPPER_SNAKE_CASE` | `CYCLE_LABEL` |
| Enum-Wert | wie im Backend, als String-Union | `'PFLICHT'` |
| Datei / Ordner | `kebab-case`, Englisch, ohne `.component` / `.service` | `module-list/module-list.ts` |
| Selector | `app-` + Ordnername | `app-module-list` |
| Route | `kebab-case` | `/module-planner` |
| Service-Klasse | `@Service()`, Name `<Fachbegriff>Api` | `ModuleApi` |
| Service-Methode | `getAllXyz()` · `getXyzById()` · `createXyz()` · `updateXyz()` / fachliches Verb · `deleteXyzById()` | `getAllModules()`, `moveEnrollment()` |
| Sprache | Code Englisch, sichtbare Texte Deutsch | |

Regel für eine Seite: **Ordner = Selector = Klasse** (`module-planner/` · `app-module-planner` · `ModulePlanner`).

---

## 1. Models (`src/app/models/`)

Models sind nur Typen ohne Laufzeit-Code. Sie bilden die JSON-Antworten des Backends 1:1 ab.

### `Module` (`module.ts`), Backend: `ModuleResponseDTO` (Entity `StudyModule`)

| Feld | Typ | Bedeutung |
|---|---|---|
| `id` | `number` | ✅ technischer Schlüssel, nur für URLs und Aufrufe, nie anzeigen |
| `name` | `string` | ✅ Modulname |
| `moduleNumber` | `string` | ✅ fachliches Kürzel, z. B. `"B11"`, **das** sehen Nutzerinnen |
| `shortName` | `string \| null` | ✅ Kurzname, z. B. `"Prog1"` |
| `ects` | `number` | ✅ Leistungspunkte |
| `weeklyHours` | `number` | ✅ SWS |
| `recommendedSemester` | `number` (optional) | ✅ empfohlenes Fachsemester |
| `moduleType` | `ModuleType \| null` | ✅ Pflicht / Wahlpflicht |
| `cycle` | `Cycle \| null` | ✅ Turnus; `SONST` und `null` = kein fester Turnus |
| `moduleForm` | `ModuleForm \| null` | ✅ Lehrform |

Hilfsfunktionen in `module.ts`:
- `getModuleShortLabel(module)` liefert `shortName`, sonst `moduleNumber`. Für wenig Platz (Handy, Snackbar).
- `getModuleSlug(module)` erzeugt den lesbaren URL-Teil, z. B. `b34-softwareentwicklungsprojekt`. Geladen wird immer über `id`.

### `ModuleWithDetails` / `ModuleDescription`, Backend: `ModuleDetailResponseDTO` / `ModuleDescriptionDTO`

| Feld | Typ | Bedeutung |
|---|---|---|
| `module` | `Module` | das Modul |
| `moduleDescription.learningContent` | `string[]` | Lerninhalte |
| `moduleDescription.tools` | `string[]` | Werkzeuge |
| `moduleDescription.practicalSkills` | `string[]` | praktische Fähigkeiten |
| `moduleDescription.methodologicalCompetence` | `string[]` | Methodenkompetenz |

### `SemesterPlan` (`semesterplan.ts`), Backend: `SemesterPlanResponseDTO`

| Feld | Typ | Bedeutung |
|---|---|---|
| `id` | `number \| null` | ✅ `null` = Lücke: Semester ohne angelegten Plan, aus `GET /semesterplans` |
| `semesterId` | `number` | ✅ |
| `semesterLabel` | `string` | ✅ fertiger Anzeigetext vom Backend, z. B. `"WiSe 2026/27"` |
| `enrollments` | `Enrollment[]` | ✅ Belegungen in diesem Semester |

### `Enrollment` (Belegung = eingeplantes Modul), Backend: `EnrollmentResponseDTO`

| Feld | Typ | Bedeutung |
|---|---|---|
| `id` | `number` | ✅ ID der Belegung, für Verschieben und Löschen |
| `semesterPlanId` | `number` | ✅ |
| `moduleId` | `number` | ✅ technische Modul-ID |
| `moduleName` | `string` | ✅ |
| `ects` | `number` | ✅ |
| `weeklyHours` | `number` | ✅ |

Das Modulangebot (`ModuleOffering`) geht nie ans Frontend (Teamregel). Das Backend sucht es beim Einplanen selbst.
Die Modulnummer holt der Planer über `moduleId` aus dem Modulkatalog.

### `PrerequisiteEdge` (`prerequisite.ts`), Backend: `PrerequisitePredecessorAndSuccessorResponseDTO`

Eine Kante = „Modul A ist Voraussetzung für Modul B“.

| Feld | Typ | Bedeutung |
|---|---|---|
| `id` | `number` | ✅ |
| `predecessorModuleId` / `predecessorModuleNumber` | `number` / `string` | ✅ Vorgänger (muss vorher absolviert werden) |
| `successorModuleId` / `successorModuleNumber` | `number` / `string` | ✅ Nachfolger |
| `prerequisiteMode` | `PrerequisiteMode` | ✅ notwendig oder empfohlen |

### `User` (`user.ts`), Backend: `UserResponseDTO`

Das angemeldete Konto, aus `GET /users/me`.

| Feld | Typ | Bedeutung |
|---|---|---|
| `username` | `string` | ✅ Anzeigename |
| `roles` | `Role[]` | ✅ Rollen des Kontos, mindestens eine |

### Nur im Frontend

| Name | Wo | Bedeutung |
|---|---|---|
| `LoadStatus` | `models/load-status.ts` | `'loading' \| 'error' \| 'ok'`, gemeinsamer Ladezustand aller Seiten (Detail zusätzlich `'not-found'`) |
| `SemesterPlanType` | `semesterplan.ts` | Art eines Semesters: Regulär / Urlaub / Ausland. Wird vorerst nur im Browser gespeichert (`SemesterPlanTypeStorage`), bis das Backend ihn kennt |
| `GraphNode`, `GraphEdge`, `GraphLayout`, `LayoutConfig` | `module-detail/module-prerequisites/` | Darstellung des Voraussetzungs-Graphen |
| `ConfirmDialogData` | `shared/confirm-dialog/` | Titel und Text für den Bestätigungsdialog |

---

## 2. Enums & Anzeige-Texte (Labels)

Ein **Label** ist eine Konstante im Model, die einen Enum-Wert in deutschen Anzeigetext übersetzt.
In der Komponente wird sie als `readonly` Feld in `camelCase` eingebunden (`CYCLE_LABEL` → `cycleLabel`). Bei `null` steht im Template `'k. A.'`.

| Type | Werte → Label | Konstante |
|---|---|---|
| `ModuleType` | `PFLICHT` → Pflichtmodul · `WAHLPFLICHT` → Wahlpflichtmodul | `MODULE_TYPE_LABEL` |
| `Cycle` (lang) | `WISE` → Wintersemester · `SOSE` → Sommersemester · `SONST` → Sonstiges | `CYCLE_LABEL` |
| `Cycle` (kurz) | `WISE` → WiSe · `SOSE` → SoSe · `SONST` → kein fester Turnus | `CYCLE_SHORT_LABEL` |
| `ModuleForm` | `SL` → Seminaristischer Lehrvortrag · `PCÜ` → PC-Übung · `PÜ` → Praktische Übung · `PS` → Projekt(-Seminar) · `SL_PCÜ` → Seminaristischer Lehrvortrag und PC-Übung · `SL_PÜ` → Seminaristischer Lehrvortrag und Praktische Übung · `PRAKTIKUM` → Praktikum · `BA` → Bachelorarbeit | `MODULE_FORM_LABEL` |
| `PrerequisiteMode` | `NOTWENDIG` · `EMPFOHLEN` | – |
| `SemesterPlanType` *(nur FE)* | `REGULAER` → Regulär · `URLAUB` → Urlaubssemester · `AUSLAND` → Auslandssemester | `SEMESTER_PLAN_TYPE_LABEL` |
| `Role` | `STUDENT` → Studentin · `LECTURER` → Lehrende · `ADMIN` → Admin | `ROLE_LABEL` |

---

## 3. Seiten & Bausteine

**Seite** = Komponente mit eigener Route. **Baustein** = ohne Route, wird in Seiten eingebaut.

| Klasse | Ordner | Selector | Route | Bedeutung |
|---|---|---|---|---|
| `App` | `app.ts` | `app-root` | – | Wurzel: nur `<router-outlet>` |
| `AppLayout` | `app-layout/` | `app-layout` | – | Rahmen aller Seiten nach der Anmeldung: Navbar, Header, Inhalt. Zeigt eine Meldung, wenn die Rollen nicht geladen werden können |
| `ModuleList` | `module-list/` | `app-module-list` | `/module` | Modulkatalog: Liste aller Module |
| `ModuleDetail` | `module-detail/` | `app-module-detail` | `/module/:id` und `/module/:id/:slug` | ein Modul mit Beschreibung, Workload und Voraussetzungen |
| `ModulePlanner` | `module-planner/` | `app-module-planner` | `/module-planner` | Modulplan: Semesterkacheln, Einplanen per Drag & Drop, Verschieben, Entfernen |
| `Dashboard` | `dashboard/` | `app-dashboard` | `/home` | „Übersicht“, Startseite für Studentinnen |
| `Statistics` | `statistics/` | `app-statistics` | `/statistics` | „Statistiken“, Startseite für Lehrende, Inhalt folgt |
| `ManageModules` | `manage-modules/` | `app-manage-modules` | `/manage-modules` | „Module verwalten“, Startseite für Admins, Inhalt folgt |
| `Profile` | `profile/` | `app-profile` | `/profile` | „Mein Profil“, eine Seite für alle Rollen |
| `UserInfo` | `profile/user-info/` | `app-user-info` | – · `input` `user` | Name und Rollen, sehen alle |
| `StudentProfile` | `profile/student-profile/` | `app-student-profile` | – | Abschnitt für Studentinnen, Inhalt folgt |
| `LecturerProfile` | `profile/lecturer-profile/` | `app-lecturer-profile` | – | Abschnitt für Lehrende, Inhalt folgt |
| `NoAccess` | `no-access/` | `app-no-access` | `/no-access` | „Kein Zugriff“, wenn die passende Rolle fehlt |
| `NotFound` | `not-found/` | `app-not-found` | `**` | Seite für unbekannte URLs |
| `Navbar` | `shared/navbar/` | `app-navbar` | – | Navigation mit den Abschnitten „Studium“, „Lehre“, „Verwaltung“ je nach Rolle. Menüpunkte stehen in `menu-sections.ts` |
| `Header` | `shared/header/` | `app-header` | – | Kopfzeile mit Link zu „Mein Profil“ und „Abmelden“ |
| `ModulePrerequisites` | `module-detail/module-prerequisites/` | `app-module-prerequisites` | – · `input` `moduleId` | Graph mit Vorgängern und Nachfolgern |
| `EnrollButton` | `shared/enroll-button/` | `app-enroll-button` | – · `input` `module`, `semesterPlans`, `showPlannerLink` · `output` `enrolled` | Modul in ein Semester einplanen |
| `BackButton` | `shared/back-button/` | `app-back-button` | – · `input` `fallbackUrl` | zurück zur vorigen Seite |
| `ConfirmDialog` | `shared/confirm-dialog/` | `app-confirm-dialog` | – | Ja/Nein-Dialog, geöffnet über `ConfirmService.confirm()` |

---

## 4. Services (`src/app/services/`)

Alle Services mit `@Service()`. Die Backend-Adresse kommt aus `API_URL` (`services/api.config.ts`, liest `environment.apiUrl`), jeder Service hat das Feld `baseUrl`.

| Service | Methode | HTTP | Bedeutung |
|---|---|---|---|
| `ModuleApi` (`module-api.ts`) | `getAllModules()` | `GET /modules` | alle Module |
| | `getModuleById(id)` | `GET /modules/{id}` | ein Modul |
| | `getModuleWithDetails(id)` | `GET /modules/{id}/details` | Modul + Beschreibung |
| | `getWorkloadPerSemester(ects)` / `getWorkloadPerWeek(ects)` | – | Workload: 30 h pro ECTS, 15 Vorlesungswochen |
| `SemesterPlanApi` (`semester-plan-api.ts`) | `getAllSemesterPlans()` | `GET /semesterplans` | alle Pläne inkl. Lücken |
| | `createSemesterPlan()` | `POST /semesterplans` | nächstes Semester anlegen |
| | `deleteSemesterPlanById(planId)` | `DELETE /semesterplans/{id}` | Semester entfernen (409, wenn noch Module drin) |
| | `createEnrollment(planId, moduleId)` | `POST /semesterplans/{id}/enrollments` | Modul einplanen |
| | `moveEnrollment(sourcePlanId, enrollmentId, targetPlanId)` | `PUT /semesterplans/{id}/enrollments/{id}/move` | Belegung verschieben |
| | `deleteEnrollmentById(planId, enrollmentId)` | `DELETE /semesterplans/{id}/enrollments/{id}` | Belegung entfernen |
| `ModulePrerequisitesApi` | `getAllPrerequisites()` | `GET /prerequisites` | alle Voraussetzungs-Kanten |
| `SemesterPlanTypeStorage` | `getSemesterPlanType(planId)` / `setSemesterPlanType(planId, type)` | – (localStorage) | Art des Semesters, vorläufig nur im Browser |
| `ConfirmService` | `confirm(data)` | – | öffnet `ConfirmDialog`, liefert `true`/`false` |
| `UserApi` (`user-api.ts`) | `getCurrentUser()` | `GET /users/me` | Name und Rollen des angemeldeten Kontos |
| `CurrentUser` (`auth/current-user.ts`) | `load()` / `loadIfNeeded()` | – (über `UserApi`) | Konto laden / nur laden, wenn noch nicht geschehen |
| | `whenLoaded()` | – | meldet sich, sobald das Laden fertig ist, für Guards |
| | `clear()` | – | Konto beim Abmelden vergessen |

**Guards** (`services/auth/`) entscheiden, ob eine Seite geöffnet wird:

| Guard | Bedeutung |
|---|---|
| `authGuard` | nur mit Anmeldung, sonst zu `/login` |
| `guestGuard` | `/login` nur ohne Anmeldung, sonst zur Startseite |
| `startPageGuard` | leitet von `/` zur Startseite der Rolle: Studentin → Übersicht, Lehrende → Statistiken, Admin → Module verwalten |
| `roleGuard(...)` | nur mit einer der angegebenen Rollen, sonst zu `/no-access` |

---

## 5. Wiederkehrende Namen in Komponenten

| Name | Typ | Bedeutung | Wo |
|---|---|---|---|
| `status` | `LoadStatus` | Ladezustand der Seite | Übersicht, Detail |
| `plansStatus` / `catalogStatus` | `LoadStatus` | Ladezustand der Pläne / des Modulkatalogs | Planer |
| `modules` | `Module[]` | Modulkatalog | Übersicht, Planer, Voraussetzungen |
| `module` | `Module` | ein Modul | Detail, `EnrollButton` |
| `semesterPlans` | `SemesterPlan[]` | alle Pläne | Planer, Detail, `EnrollButton` |
| `assignableSemesterPlans` | `SemesterPlan[]` | Pläne ohne Lücken (`id !== null`), in die man einplanen kann | Planer, `EnrollButton` |
| `plannedModuleIds` | `Set<number>` | IDs aller eingeplanten Module | Planer |
| `filteredModules` | `Module[]` | Katalog gefiltert nach Suchbegriff | Planer |
| `typeLabel`, `cycleLabel`, `cycleShortLabel`, `formLabel` | Label-Konstante | Anzeige-Texte fürs Template | Übersicht, Detail, Planer |
| `currentSemesterLabel` | `string` | Label des aktuellen Semesters, zum Hervorheben | Planer |
| `user` | `User \| null` | das angemeldete Konto, `null` = nicht angemeldet oder noch nicht geladen | `CurrentUser`, Profil |

---

## 6. Noch nicht im Frontend

Aus dem Backend-Glossar gibt es im Frontend noch kein Gegenstück für: `Student`, `Lecturer`, `UserRole` (das Frontend bekommt nur die Rollen, nicht die Zuordnung), `StudyProgram`, `StudyRegulation`, `FrameworkRegulation`, `Semester` (nur `semesterId` + `semesterLabel`), `LecturerAssignment`, `ExamAttempt` sowie `SemesterPlan.targetEcts` / `targetWeeklyHours`.
`ModuleOffering` kommt bewusst nie ins Frontend.
Neue Interfaces bekommen den Namen der Backend-Klasse und die Felder des JSON.

---

Siehe auch: [Backend-Glossar](Backend-Glossar) · [Frontend-Fachbegriffe](Frontend-Fachbegriffe) · [Frontend-Architektur](Frontend-Architektur) · [Refinement Frontend](Refinement-Frontend)