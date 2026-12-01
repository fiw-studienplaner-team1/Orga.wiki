# Frontend: Code Naming Conventions, Dictionary & Meanings

> Stand 25.11.2026 (Frontend-Repo `main`, nach PR #22)

🚨 **MÜSSEN WIR FESTLEGEN**: Diese Seite ist das Gegenstück zum [Backend-Glossar](Backend-Glossar). Sie hält fest, wie die Fachbegriffe im Angular-Code heißen und welchem Backend-Begriff bzw. JSON-Feld sie entsprechen. Ziel: Gleiche Sache = gleicher Name, vom Datenbankfeld bis zum Template.

* ✅ = stimmt mit dem Backend überein
* ⚠️ = weicht ab oder ist uneinheitlich, mit Vorschlag. Noch **nicht** umbenannt, erst gemeinsam entscheiden.
* 🟡 = existiert nur auf einem offenen Branch, noch nicht in `main`
* 🔴 = gibt es im Frontend noch nicht, füllen wir gemeinsam

Angular-Grundbegriffe (Signal, Service, Route …) erklärt [Frontend-Fachbegriffe](Frontend-Fachbegriffe). Hier geht es nur um **unsere** Namen.

## Allgemeine Formatierungsregeln

* **Interfaces / Types / Klassen:** `PascalCase` (z. B. `Module`, `SemesterPlanApi`)
* **Felder / Signals / Methoden:** `camelCase`. Felder im Interface heißen **exakt wie das JSON-Feld vom Backend** (z. B. `weeklyHours`)
* **Interface-Name = Backend-Klassenname** (Ausnahme: Entity `StudyModule` → überall sonst `Module`)
* **Konstanten:** `UPPER_SNAKE_CASE` (z. B. `CYCLE_LABEL`)
* **Enum-Werte:** wie im Backend, `UPPERCASE` als String-Union (z. B. `'PFLICHT'`)
* **Dateien und Ordner:** `kebab-case`, ohne `.service` / `.component`-Endung (Angular-Styleguide ab v20), z. B. `module-detail/module-detail.ts`
* **Selector:** `app-` + `kebab-case` (z. B. `app-module-detail`)
* **Routen:** `kebab-case`, klein geschrieben (z. B. `/module`)
* **Sprache:** Code englisch, sichtbare UI-Texte deutsch

## Fragen / Anmerkungen / Ideen
- in den APIs @Service statt @Injectable -> ist die neuere, coolere, kompaktere Schreibweise

---

- [1. Spiegelung: Backend-Glossar ↔ Frontend (Models)](#1-spiegelung-backend-glossar--frontend-models)
  - [1.1 Benutzerverwaltung & Rollen](#11-benutzerverwaltung--rollen-user-management)
  - [1.2 Ordnungen & Strukturen](#12-ordnungen--strukturen-regulations)
  - [1.3 Module & Voraussetzungen](#13-module--voraussetzungen)
  - [1.4 Durchführung & Semesterplanung](#14-durchführung--semesterplanung-execution--planning)
- [2. Komponenten & Routen (Oberfläche)](#2-komponenten--routen-oberfläche)
- [3. Zu verbessern](#3-zu-verbessern)
  - [3.1 Services (Datenzugriff)](#31-services-datenzugriff)
  - [3.2 Zustände & wiederkehrende Namen](#32-zustände--wiederkehrende-namen)

---

## 📖 Dictionary

### 1. Spiegelung: Backend-Glossar ↔ Frontend (Models)

Links die Liste aus dem [Backend-Glossar](Backend-Glossar) unverändert (gleiche Reihenfolge, gleiche Schreibweise), rechts das Gegenstück im Frontend.
Frontend-Models liegen in `src/app/models/`: nur Typen, kein Code zur Laufzeit, bilden die JSON-Antworten des Backends 1:1 ab.
**Label** = Konstante in `models/module.ts`, die einen Enum-Wert in deutschen Anzeigetext übersetzt. Bei `null` zeigt das Template „k. A.“ (keine Angabe).

#### 1.1 Benutzerverwaltung & Rollen (User Management)

| Backend (Klasse / Feld) | Tabelle / Spalte | Frontend (Interface / Feld) | Anmerkung |
|---|---|---|---|
| **`User`** | `users` | 🔴 | |
| `id` | `user_id` | | |
| `emailAddress` | `email_address` | | |
| `username` | `username` | | |
| `password` | `password` | | wird im FE nie gespeichert, nur beim Login gesendet |
| `createdAt` | `created_at` | | |
| `archivedAt` | `archived_at` | | |
| `lastLogin` | `last_login` | | |
| **`Student`** | `students` | 🔴 | |
| `id` | `user_id` | | |
| `studyMode` | `study_mode` | | |
| `enrollmentNumber` | `enrollment_number` | | |
| `regulationVersionId` | `regulation_version_id` | | |
| **`Teacher`** | `teachers` | 🔴 | |
| `id` | `user_id` | | |
| `lastName` | `last_name` | | |
| `title` | `title` | | |
| `officeHours` | `office_hours` | | |
| `officeLocation` | `office_location` | | |
| **`Role`** | `roles` | 🔴 | |
| `id` | `role_id` | | |
| `name` | `name` | | |
| **`UserAssignment`** | `user_roles` | 🔴 | |
| `roleId` | `role_id` | | |
| `userId` | `user_id` | | |
| `assignedAt` | `assigned_am` | |

#### 1.2 Ordnungen & Strukturen (Regulations)

| Backend (Klasse / Feld) | Tabelle / Spalte | Frontend (Interface / Feld) | Anmerkung |
|---|---|---|---|
| **`StudyProgram`** | `study_programs` | 🔴 | |
| `id` | `study_program_id` | | |
| `name` | `name` | | |
| `degree` | `degree` | | |
| `validFrom` | `valid_from` | | |
| `validTo` | `valid_to` | | |
| **`StudyRegulation`** | `study_regulations` | 🔴 | |
| `id` | `study_regulation_id` | | |
| `title` | `title` | | |
| `standardPeriodOfStudy` | `standard_period_of_study` | | |
| `totalEcts` | `total_ects` | | |
| `validFrom` | `valid_from` | | |
| `validTo` | `valid_to` | | |
| `studyProgramId` | `study_program_id` | | |
| `frameworkRegulationId` | `framework_regulation_id` | | |
| **`FrameworkRegulation`** | `framework_regulations` | 🔴 | |
| `id` | `framework_regulation_id` | | |
| `title` | `title` | | |
| `validFrom` | `valid_from` | | |
| `validTo` | `valid_to` | | |

#### 1.3 Module & Voraussetzungen

| Backend (Klasse / Feld) | Tabelle / Spalte | Frontend (Interface / Feld) | Anmerkung |
|---|---|---|---|
| **`StudyModule`** | `modules` | **`Module`** (`models/module.ts`) | ✅ BE: nur die Entity heißt `StudyModule`, sonst `Module`. JSON von `GET /modules` |
| `id` | `id` | `id: number` | ✅ Technischer Schlüssel, **nicht** für die Anzeige. ⚠️ Wird trotzdem angezeigt (Detailseite, Snackbar, TODO im Planer), dort ist `moduleNumber` gemeint |
| `name` | `name` | `name: string` | ✅ |
| `moduleNumber` | `module_number` | `moduleNumber: string` | ✅ Fachliches Kürzel (z. B. `"B11"`): **das** sehen Nutzerinnen |
| `moduleType` **ENUM** | `module_type` | `moduleType: ModuleType \| null` | ✅ `'PFLICHT' \| 'WAHLPFLICHT'`. **Label:** `MODULE_TYPE_LABEL`: `PFLICHT` → „Pflichtmodul“, `WAHLPFLICHT` → „Wahlpflichtmodul“, `null` → „k. A.“ |
| `ects` | `ects` | `ects: number` | ✅ |
| `weeklyHours` | `weekly_hours` | `weeklyHours: number` | ✅ SWS |
| `recommendedSemester` | `recommended_semester` | `recommendedSemester?: number` | ✅ optional |
| `moduleForm` **ENUM** | `module_form` | `moduleForm: ModuleForm \| null` | `'SL' \| 'PCÜ' \| 'PÜ' \| 'PS'`| **Label:** `MODULE_FORM_LABEL`: `SL` → „Seminaristischer Lehrvortrag“, `PS` → „Projekt(-Seminar)“, `PÜ` → „Praktische Übung“, `PCÜ` → „PC-Übung“, `null` → „k. A.“ ⚠️ In der Modulübersicht steht hier `'k.A'` statt `'k. A.'` → einheitlich `'k. A.'` |
| `cycle` **ENUM** | `cycle` | `cycle: Cycle \| null` | ✅ `'WISE' \| 'SOSE' \| 'SONST'`|. **Label:** `CYCLE_LABEL`: `WISE` → „Wintersemester“, `SOSE` → „Sommersemester“, `SONST` → „Sonstiges“, `null` → „k. A.“ ⚠️ Zweite Kurz-Beschriftung als Methode `Moduleplanner.cycleLabel()`: „WiSe“ / „SoSe“ / „kein fester Turnus“ → Vorschlag Konstante `CYCLE_SHORT_LABEL` im Model |
| `validFrom` *(TODO)* | `valid_from` | | |
| `validTo` *(TODO)* | `valid_to` | | |
| `stupo.id` *(TODO)* | `id` | | |
| **`Prerequisite`** | `prerequisites` | 🟡 `Prerequisite` / `PrerequisiteEdge` (`models/prerequisite.ts`, nur Branch `188-…`) | **Bedeutung:** Drückt Modulabhängigkeiten aus. Ein Modul kann ein anderes Modul als Voraussetzung haben. |
| `id` | `id` | nur BE | WOrk in Progress, wird im FE wohl nicht genutzt bis jetzt! ⚠️ CHECKEN |
| `prerequisiteMode` **ENUM** | `prequisite_mode` | 🟡 `mode: PrerequisiteMode` | ⚠️  ENUM im Backend und Frontend auf Deutsch!
| `predecessor` | `fk_predecessor_id` | 🟡 `predecessorId: number` (in `PrerequisiteEdge`) | Das Modul, das vorher absolviert werden muss (Vorgänger). |
| `successor` | `fk_successor_id` | 🟡 `successorId: number` (in `PrerequisiteEdge`) | Das Modul, das las Voraussetzung für den Nachfolger  wird (Nachfolger). |
| *(nur FE)* | – | 🟡 `ModuleWithPrerequisites`, `PrerequisiteNode` | Hilfsstrukturen fürs Anzeigen (Vorgänger/Nachfolger-Listen, Baum). Kein BE-Gegenstück |

#### 1.4 Durchführung & Semesterplanung (Execution & Planning)

| Backend (Klasse / Feld) | Tabelle / Spalte | Frontend (Interface / Feld) | Anmerkung |
|---|---|---|---|
| **`Semester`** | `semesters` | 🔴 | FE kennt nur `Semesterplan.semesterId` + `semesterLabel` |
| `id` | `id` | *(`Semesterplan.semesterId`)* | |
| `cycle` **ENUM** | `cycle` | | gleicher Type wie `Module.cycle` → `Cycle` wiederverwenden |
| `year` | `year` | | |
| `startDate` | `start_date` | | |
| `endDate` | `end_date` | | |
| **`ModuleOffering`** | `module_offerings` | 🔴 | FE kennt nur `Enrollment.moduleOfferingId` |
| `id` | `id` | *(`Enrollment.moduleOfferingId`)* | |
| `examType` | `exam_type` | | |
| `studyModule(.id)` | `fk_module_id` | | |
| `semester(.id)` | `fk_semester_id` | | |
| **`TeacherAssignment`** | `offering_teachers` | 🔴 | |
| `moduleOffering(.id)` | `module_offering_id` | | |
| `teacherId` | `teacher_id` | | |
| **`SemesterPlan`** | `semester_plans` | **`Semesterplan`** (`models/semesterplan.ts`) | JSON von `GET /semesterplans`. ⚠️ Schreibweise: FE `Semesterplan`, BE `SemesterPlan` → Vorschlag `SemesterPlan` |
| `id` | `id` | `id: number` | ✅ |
| `targetEcts` | `target_ects` | 🔴 | FE zeigt deshalb hartcodiert „/30 ECTS“ |
| `targetWeeklyHours` | `target_weekly_hours` | 🔴 | |
| `user(.id)` | `fk_user_id` | | |
| `semester(.id)` | `fk_semester_id` | `semesterId: number` | ✅ |
| *(nur im DTO)* | – | `semesterLabel: string` | Fertiger Anzeigetext vom Backend, z. B. `"WiSe 2026/27"` |
| *(nur im DTO)* | – | `modules: Enrollment[]` | semsterplan.ts Interfcae anpassen -> liste soll enrollments heißen und nicht modules  ⚠️ |
| **`Enrollment`** | `enrollments` | **`Enrollment`** (`models/semesterplan.ts`) | ✅ Belegung = eingeplantes Modul, kommt als flaches DTO |
| `id` | `id` | `id: number` | ✅ |
| `semsterPlan(.id)` | `fk_semester_plan_id` | `semesterPlanId: number` | ✅ ⚠️ BE-Glossar: Tippfehler `semsterPlan` |
| `moduleOffering(.id)` | `fk_module_offering_id` | `moduleOfferingId: number` | ✅ |
| *(nur im DTO)* | – | `moduleId: number` | technische Modul-ID |
| *(nur im DTO)* | – | `moduleName: string` | vom Backend mitgeliefert |
| *(nur im DTO)* | – | `ects: number` | wie bei `Module` |
| *(nur im DTO)* | – | `weeklyHours: number` | wie bei `Module` |
| *(fehlt im DTO)* | – | 🔴 `moduleNumber` | ⚠️ nötig, damit der Planer das Kürzel statt `moduleId` zeigt → Backend liefert mit |
| **`ExamAttempt`** | `exam_attempts` | 🔴 | |
| `id` | `id` | | |
| `attemptNumber` | `attempt_number` | | |
| `enrollment(.id)` | `fk_enrollment_id` | | |
| `grade` | `grade` | | |
| `status` **ENUM** | `status` | | |

---

### 2. Komponenten & Routen (Oberfläche)

**Seiten** (eine Komponente pro Route) und **Bausteine** (ohne Route, werden in Seiten eingebaut). Vorschläge folgen der Regel Ordner = Selector = Route, Code englisch.

Endpunkte: ✅ = im Backend auf `main` · 🟡 = nur auf einem offenen Backend-Branch · 🔴 = Vorschlag, gibt es im Backend noch nicht (Namen mit BE abstimmen)

| Klasse | Ordner / Datei | Selector | Route | Bedeutung | Endpunkte (Backend) |
|---|---|---|---|---|---|
| **Gibt es schon** | | | | | |
| `App` | `app.ts` | `app-root` | – | Wurzel: Navbar + `<router-outlet>` | – |
| `Navbar` | `navbar/` | `app-navbar` | – | Navigation „Alle Module“ / „Modulplaner“. TODO: sitzt nur vorläufig in `app.html` | – (später 🔴 `GET /users/me` für Name/Rolle) |
| `ModuleUebersicht` | `module-uebersicht/` | `app-module-uebersicht` | `/module` (Start, `''` leitet hierhin) | Liste aller Module (Modulkatalog). ⚠️ Vorschlag `ModuleList` / `module-list/` / `app-module-list` | ✅ `GET /modules` |
| `ModuleDetail` | `module-detail/` | `app-module-detail` | `/module/:id` | Ein Modul im Detail | ✅ `GET /modules/{id}` |
| `Moduleplanner` | `moduleplanner/` | `app-modulplaner` ⚠️ | `/moduleplanner` | Semesterkarten + Modulkatalog mit Einplanen / Drag & Drop. ⚠️ **Angleichen:** vier Schreibweisen für eine Seite → Vorschlag einheitlich `ModulePlanner` / `module-planner/` / `app-module-planner` / `/module-planner`. Betroffen: Ordner `src/app/moduleplanner/` (+ Dateinamen `moduleplanner.*`) · Klasse `moduleplanner.ts:24` (`export class Moduleplanner`) · Selector `moduleplanner.ts:20` (`'app-modulplaner'`) · Route `app.routes.ts:8` (`path: 'moduleplanner'`) + Import `app.routes.ts:3` · Link `navbar.html:7` (`routerLink="/moduleplanner"`) · Test `moduleplanner.spec.ts` (Import + `describe`) | ✅ `GET /semesterplans` · ✅ `GET /modules` · ✅ `POST /semesterplans/{semesterPlanId}/enrollments` · ✅ `POST /semesterplans` (vom FE noch nicht genutzt) |
| `ModulePrerequisites` | `module-detail/module-prerequisites/` | `app-module-prerequisites` | – (Baustein in `ModuleDetail`, `input` `moduleId`) | Vorgänger und Nachfolger eines Moduls. 🟡 nur auf FE-Branch `188-…` | 🟡 `GET /predecessor/{id}` · 🟡 `GET /successor/{id}` (BE-Branch `166-…`) · 🔴 `GET /prerequisites` (TODO im FE, ersetzt Mock) ⚠️ FE ruft mit `moduleNumber` auf, BE erwartet `id` |
| **Seiten, die noch kommen können** | | | | | |
| `Login` | `login/` | `app-login` | `/login` | Anmelden mit Hochschul-E-Mail und Passwort | 🔴 `POST /auth/login` · 🔴 `POST /auth/logout` |
| `Register` | `register/` | `app-register` | `/register` | Konto anlegen (Name, E-Mail, Passwort) | 🔴 `POST /auth/register` |
| `Dashboard` | `dashboard/` | `app-dashboard` | `/dashboard` (Start nach Login, `''` leitet dann hierhin) | Kennzahlen (ECTS, Notenschnitt, abgeschlossene Module), Termine, aktuelles Semester | 🔴 `GET /users/me` · ✅ `GET /semesterplans` · 🔴 `GET /statistics/me` |
| `Statistics` | `statistics/` | `app-statistics` | `/statistics` | Studienstatistiken (Studierende), später Jahrgangsstatistik (Lehrende) | 🔴 `GET /statistics/me` · 🔴 `GET /statistics/cohorts/{year}` (Lehrende) |
| `Profile` | `profile/` | `app-profile` | `/profile` | Eigene Daten, Passwort, Benachrichtigungen, Abmelden | 🔴 `GET /users/me` · 🔴 `PUT /users/me` · 🔴 `PUT /users/me/password` · 🔴 `POST /auth/logout` |
| `NotFound` | `not-found/` | `app-not-found` | `**` | Seite für unbekannte URLs | – (kein Backend) |
| `Imprint` | `imprint/` | `app-imprint` | `/imprint` | Impressum | – (statischer Text) |
| `PrivacyPolicy` | `privacy-policy/` | `app-privacy-policy` | `/privacy-policy` | Datenschutzhinweis | – (statischer Text) |
| **Bausteine, die noch kommen können** | | | | | |
| `ModuleCard` | `module-card/` | `app-module-card` | – (`input` `module`) | Ein Modul als Karte/Listeneintrag, wiederverwendbar in Katalog und Planer | – (Daten per `input` von der Seite) |
| `SemesterCard` | `semester-card/` | `app-semester-card` | – (`input` `plan`, `output` `moduleDropped`) | Eine Semesterkarte im Planer, ausgelagert aus `Moduleplanner` | – (meldet per `output`, die Seite ruft auf): ✅ `POST /semesterplans/{semesterPlanId}/enrollments` · 🔴 `PUT /semesterplans/{semesterPlanId}/enrollments/{id}` (verschieben) · 🔴 `DELETE /semesterplans/{semesterPlanId}/enrollments/{id}` (löschen, BE-Branch `170-…` ohne Endpunkt) |
| `ModuleFilter` | `module-filter/` | `app-module-filter` | – (`output` mit Such-/Filter-/Sortierwerten) | Suche, Filter (ECTS, SWS, Modulart, Turnus) und Sortierung in der Modulübersicht | – (filtert die geladene Liste im FE, laut US #115 ohne weitere Aufrufe) |
| `EctsProgress` | `ects-progress/` | `app-ects-progress` | – (`input` erreichte / Ziel-ECTS) | ECTS-Fortschrittsbalken (Dashboard, Semesterkarte) | – (Daten per `input`; Ziel aus 🔴 `SemesterPlan.targetEcts`, noch nicht im DTO) |


Die Routen hängen an der offenen Entscheidung „Sprache der Namen“ in [Frontend-Architektur](Frontend-Architektur#4-offene-entscheidungen).


**Wichtige Methoden im `Moduleplanner`:**
* `loadModules()` / `loadPlans()`: Katalog bzw. Pläne laden
* `addModule(module, plan)`: Modul in einen Semesterplan einplanen (ruft `addEnrollModule`) ⚠️ Vorschlag `addModuleToPlan()` (ruft dann `createEnrollment`)
* `drop(event, plan)`: Drag & Drop-Handler → ruft `addModule` ⚠️ Vorschlag `onDrop()` (passend zu `onSearch`)
* `onSearch(event)`: Suchbegriff übernehmen
* `isPlanned(moduleId)`: Ist das Modul schon in irgendeinem Plan?
* `getTotalEcts(plan)`: ECTS-Summe eines Plans
* `cycleLabel(cycle)`: Kurz-Turnus, siehe ⚠️ bei `cycle` in Abschnitt 1.3

---

### 3. Zu verbessern

Stellen im Code mit ⚠️-Vorschlägen. Erst gemeinsam entscheiden, dann umbenennen.

- In den Services einigen auf Methodennamen
  - POST -> createXYZ()
  - PUT/ POST -> updateXYZ(id)
  - READ -> getXYZById(id) / getAllXYZ()
  - DELETE -> deleteXYZById(id) / deleteAllXYZ()

#### 3.1 Services (Datenzugriff)

Ordner: `src/app/services/`. Klassen mit `@Injectable({ providedIn: 'root' })`, sprechen per `HttpClient` mit dem Backend.

##### `ModulApi`
* **Datei:** `services/modul-api.ts`
* **Bedeutung:** Liest Module aus dem Modulkatalog.

| Methode | HTTP | Rückgabe | Vorschlag |
|---|---|---|---|
| `getModule()` | `GET /modules` | `Observable<Module[]>` | ⚠️ `getModules()` (liefert Liste) |
| `getModuleById(id: string)` | `GET /modules/{id}` | `Observable<Module>` | ⚠️ Parameter `id: number` |

⚠️ Klassenname deutsch/englisch gemischt. Vorschlag: `ModuleApi` / `module-api.ts`.

##### `SemesterplanApi`
* **Datei:** `services/semesterplan-api.ts`
* **Bedeutung:** Liest Semesterpläne und legt Belegungen an.

| Methode | HTTP | Rückgabe | Vorschlag |
|---|---|---|---|
| `getSemesterplan()` | `GET /semesterplans` | `Observable<Semesterplan[]>` | ⚠️ `getSemesterPlans()` |
| `getModules()` | `GET /modules` | `Observable<Module[]>` | ⚠️ doppelt zu `ModulApi`, entfernen |
| `addEnrollModule(planId, moduleId)` | `POST /semesterplans/{planId}/enrollments` → BE `EnrollmentController.createEnrollment()` → `EnrollmentService.enrollToSemesterPlan()` | `Observable<Enrollment>` | ⚠️ `createEnrollment(planId, moduleId)`: gleicher Name wie die BE-Controller-Methode |

⚠️ Basis-URL heißt hier `baseUrl`, in `ModulApi` `url`. Beide hartcodiert auf `http://localhost:8080`.

---

#### 3.2 Zustände & wiederkehrende Namen

| Name | Wo | Typ | Bedeutung | Vorschlag |
|---|---|---|---|---|
| `status` | Übersicht, Detail | `'loading' \| 'error' \| 'ok'` (+ `'not-found'` im Detail) | Ladezustand der Seite | gemeinsamer Typ `LoadStatus` |
| `status` | Planer | `string` mit `'laden' \| 'fehler' \| 'ok'` | Ladezustand der Semesterpläne | ⚠️ `plansStatus: LoadStatus` |
| `catalogStatus` | Planer | `string` mit `'laden' \| 'fehler' \| 'ok'` | Ladezustand des Katalogs | ⚠️ `LoadStatus` |
| `module` | Übersicht | `Module[]` | alle Module | ⚠️ `modules` |
| `modul` | Detail | `Module \| null` | das angezeigte Modul | ⚠️ `module` |
| `modules` | Planer | `Module[]` | Modulkatalog | ✅ |
| `semesterplan` | Planer | `Semesterplan[]` | alle Pläne | ⚠️ `semesterPlans` |
| `search` | Planer | `string` | Suchbegriff | ✅ |
| `filteredModules` | Planer | `computed<Module[]>` | Katalog gefiltert nach Name/Kürzel | ✅ |
| `plannedModuleIds` | Planer | `computed<Set<number>>` | IDs aller eingeplanten Module | ✅ |
| `typeLabel`, `cycleLabel`, `formLabel` | Übersicht, Detail | Verweis auf Label-Konstante | fürs Template | ⚠️ `cycleLabel` ist im Planer eine Methode |

---

Siehe auch: [Backend-Glossar](Backend-Glossar) · [Frontend-Fachbegriffe](Frontend-Fachbegriffe) · [Frontend-Architektur](Frontend-Architektur) · [[Glossar]]
