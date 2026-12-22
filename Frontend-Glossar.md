# Frontend-Glossar

> Stand des Branches `222-t-beim-fehlen-von-modulvoraussetzungen-bei-der-planung-gewarnt-werden` (22.12.2026) · Gegenstück zum [Backend-Glossar](Backend-Glossar)

Dieses Glossar zeigt, wie Fachbegriffe im Angular-Code heißen und welchem Backend-Feld sie entsprechen.
**Ziel:** Gleiche Sache = gleicher Name, vom Datenbankfeld bis zum Template.
Angular-Grundbegriffe (Signal, Service, Route …) stehen in [Frontend-Fachbegriffe](Frontend-Fachbegriffe).

**Legende:** ✅ wie im Backend · *nur FE* = kein Backend-Gegenstück · ⚠️ = weicht noch von den Namensregeln ab (offen aus dem [Refinement Frontend](Refinement-Frontend))

---

## Namensregeln

| Was | Schreibweise | Beispiel |
|---|---|---|
| Interface / Type / Klasse | `PascalCase`, Name wie Backend-Klasse | `Module`, `SemesterPlan` |
| Feld / Signal / Methode | `camelCase`, Feld = JSON-Feld vom Backend | `weeklyHours` |
| Liste vs. Einzelwert | Liste im Plural, Einzelwert im Singular | `modules` / `module` |
| Konstante | `UPPER_SNAKE_CASE` | `CYCLE_LABEL` |
| Enum-Wert | wie im Backend, als String-Union | `'PFLICHT'` |
| Datei / Ordner | `kebab-case`, Englisch, ohne `.component` / `.service` | `pages/module-list/module-list.ts` |
| Selector | `app-` + Ordnername | `app-module-list` |
| Route | `kebab-case` | `/module-planner` |
| Service-Klasse | `@Service()`, Name `<Fachbegriff>Api` | `ModuleApi` |
| Service-Methode | `getAllXyz()` · `getXyzById()` · `createXyz()` · `updateXyz()` / fachliches Verb · `deleteXyzById()` | `getAllModules()`, `moveEnrollment()` |
| Sprache | Code Englisch, sichtbare Texte Deutsch | |

Regel für eine Seite: **Ordner = Selector = Klasse** (`module-planner/` · `app-module-planner` · `ModulePlanner`).

**Ordner:** Seiten liegen in `src/app/pages/`, wiederverwendbare Bausteine und Dialoge in `src/app/shared/`, Models in `src/app/models/`, Services in `src/app/services/` (Anmeldung in `services/auth/`).

---

## 1. Models (`src/app/models/`)

Models sind nur Typen und kleine Hilfsfunktionen. Sie bilden die JSON-Antworten des Backends 1:1 ab.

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
| `gradable` | `boolean` | ✅ benotet (1,0 bis 5,0) oder nur bestanden / nicht bestanden |

Hilfsfunktionen in `module.ts`:
- `getModuleShortLabel(module)` liefert `shortName`, sonst `moduleNumber`. Für wenig Platz (Handy, Snackbar).
- `getModuleSlug(module)` erzeugt den lesbaren URL-Teil, z. B. `b34-softwareentwicklungsprojekt`. Geladen wird immer über `id`.
- `getModuleLink(module)` baut den Link zur Detailseite mit Slug, z. B. `['/module', 1, 'b11-programmierung-1']`. Alle Links auf die Detailseite sollen darüber gebaut werden.
- `matchesSearch(module, search)` prüft, ob ein Modul zur Suche passt (Modulnummer, Name oder Kurzname).
- `fitsCycle(cycle, semesterLabel)` prüft, ob ein Semester zum Turnus passt. Ohne festen Turnus passt jedes Semester.

### `ModuleWithDetails` / `ModuleDescription`, Backend: `ModuleDetailResponseDTO` / `ModuleDescriptionDTO`

| Feld | Typ | Bedeutung |
|---|---|---|
| `module` | `Module` | das Modul |
| `moduleDescription.learningContent` | `string[]` | Lerninhalte |
| `moduleDescription.tools` | `string[]` | Werkzeuge |
| `moduleDescription.practicalSkills` | `string[]` | praktische Fähigkeiten |
| `moduleDescription.methodologicalCompetence` | `string[]` | Methodenkompetenz |

### `SemesterPlan` (`semester-plan.ts`), Backend: `SemesterPlanResponseDTO`

| Feld | Typ | Bedeutung |
|---|---|---|
| `id` | `number \| null` | ✅ `null` = Lücke: Semester ohne angelegten Plan, aus `GET /semesterplans` |
| `semesterId` | `number` | ✅ |
| `semesterLabel` | `string` | ✅ fertiger Anzeigetext vom Backend, z. B. `"WiSe 2026/27"` |
| `modules` | `Enrollment[]` | ✅ Belegungen in diesem Semester. ⚠️ Soll `enrollments` heißen, nur gleichzeitig mit dem Backend umbenennen |
| `locked` | `boolean` | ✅ `true` = Plan gesperrt, keine Änderungen möglich |
| `semesterPlanType` | `SemesterPlanType` | ✅ Art des Semesters: Regulär / Urlaub / Ausland |

Hilfsfunktionen in `semester-plan.ts`:
- `getSemesterByDate(date)` liefert das Semester zu einem Datum als `SemesterPeriod` (gleiche Regel wie im Backend).
- `getSemesterLabel(cycle, year)` baut die Bezeichnung `"WiSe 2026/27"` bzw. `"SoSe 2026"`. Einzige Stelle im Frontend, die das tut.
- `getSemesterLabelByDate(date)` = beides zusammen, z. B. für das aktuelle Semester im Planer.
- `isSelectableSemesterPlan(plan)` prüft, ob man in den Plan einplanen oder verschieben darf (nicht gesperrt, kein Urlaubssemester).
- `semesterPlanSelectionHint(plan)` liefert den Hinweistext, warum ein Plan nicht auswählbar ist.

### `Enrollment` (Belegung = eingeplantes Modul, `semester-plan.ts`), Backend: `EnrollmentResponseDTO`

| Feld | Typ | Bedeutung |
|---|---|---|
| `id` | `number` | ✅ ID der Belegung, für Verschieben und Löschen |
| `semesterPlanId` | `number` | ✅ |
| `moduleId` | `number` | ✅ technische Modul-ID |
| `moduleName` | `string` | ✅ |
| `ects` | `number` | ✅ |
| `weeklyHours` | `number` | ✅ |
| `hasExamAttempt` | `boolean` | ✅ `true` = es gibt schon einen Prüfungsversuch zu dieser Belegung |

Das Modulangebot (`ModuleOffering`) geht nie ans Frontend (Teamregel). Das Backend sucht es beim Einplanen selbst.
Die Modulnummer holt der Planer über `moduleId` aus dem Modulkatalog (`moduleById`).

### Voraussetzungen (`prerequisite.ts`)

#### `PrerequisiteEdge`, Backend: `PrerequisitePredecessorAndSuccessorResponseDTO`

Eine Kante = „Modul A ist Voraussetzung für Modul B“. Für den Graphen auf der Detailseite.

| Feld | Typ | Bedeutung |
|---|---|---|
| `id` | `number` | ✅ |
| `predecessorModuleId` / `predecessorModuleNumber` | `number` / `string` | ✅ Vorgänger (muss vorher absolviert werden) |
| `successorModuleId` / `successorModuleNumber` | `number` / `string` | ✅ Nachfolger |
| `prerequisiteMode` | `PrerequisiteMode` | ✅ notwendig, notwendig aber im selben Semester erlaubt, oder empfohlen |

#### `AllPrerequisitesOfModule`, aus `GET /prerequisites/{moduleId}?semesterPlanId=…`

Ergebnis der Voraussetzungsprüfung für **ein** Modul in **einem** Semesterplan. Ob eine Voraussetzung erfüllt ist, entscheidet das Backend (`fulfilled`). Daraus baut das Frontend vor dem Einplanen den Warn-Dialog.

| Feld | Typ | Bedeutung |
|---|---|---|
| `id` | `number` | ID des geprüften Moduls |
| `moduleNumber` | `string` | Modulnummer des geprüften Moduls |
| `modulePrerequisites` | `PredecessorModule[]` | Vorgänger-Module |
| `ectsPrerequisites` | `EctsPrerequisite[]` | Mindest-ECTS |

`PredecessorModule`:

| Feld | Typ | Bedeutung |
|---|---|---|
| `moduleId` / `moduleNumber` / `moduleName` | `number` / `string` / `string` | das Vorgänger-Modul |
| `prerequisiteMode` | `PrerequisiteMode` | Art der Voraussetzung |
| `enrollmentStatus` | `EnrollmentStatus` | Stand des Vorgängers bei der Studentin |
| `fulfilled` | `boolean` | erfüllt ja/nein |

`EctsPrerequisite`:

| Feld | Typ | Bedeutung |
|---|---|---|
| `minimumEcts` | `number` | geforderte ECTS |
| `achievedEcts` | `number` | ECTS im Plan bis zu diesem Semester |
| `prerequisiteMode` | `PrerequisiteMode` | Art der Voraussetzung |
| `fulfilled` | `boolean` | erfüllt ja/nein |

### Prüfungsversuche (`exam-attempt.ts`)

#### `ExamAttempt`, Backend: `ExamAttemptResponseDTO`

| Feld | Typ | Bedeutung |
|---|---|---|
| `id` | `number` | ✅ |
| `enrollmentId` | `number` | ✅ Belegung, zu der der Versuch gehört |
| `attemptNumber` | `number` | ✅ 1, 2, … vergibt das Backend |
| `grade` | `number \| null` | ✅ Note, `null` bei unbenoteten Modulen |
| `passed` | `boolean` | ✅ |
| `status` | `ExamStatus` | ✅ bestanden / nicht bestanden |

#### `ModuleExamOverview`, Backend: `ModuleExamOverviewDTO` (aus `GET /exam-attempts/by-module`)

| Feld | Typ | Bedeutung |
|---|---|---|
| `moduleNumber` / `moduleName` | `string` | ✅ das Modul |
| `gradable` | `boolean` | ✅ benotet ja/nein |
| `usedAttempts` | `number` | ✅ genutzte Versuche |
| `remainingAttempts` | `number \| null` | ✅ übrige Versuche, `null` = keine Begrenzung (unbenotet) |
| `moduleExamStatus` | `ModuleExamStatus` | ✅ Stand über alle Versuche |
| `critical` | `boolean` | ✅ `true` = nur noch ein Versuch übrig |
| `examAttempts` | `ExamAttempt[]` | ✅ alle Versuche |

#### `ExamAttemptRequest`, Backend: `ExamAttemptRequestDTO`

| Feld | Typ | Bedeutung |
|---|---|---|
| `grade` | `number \| null` | ✅ Note bei benoteten Modulen, sonst `null` |
| `passed` | `boolean \| null` | ✅ nur bei unbenoteten Modulen setzen, sonst bestimmt das Backend es aus der Note |

Hilfsfunktionen: `formatGrade(grade)` (1.3 → „1,3“), `getResultLabel(attempt)`, `getMaxAttempts(overview)`, `getStatusByGrade(grade)` (nur Anzeige, verbindlich entscheidet das Backend).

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
| `SemesterCycle` | `models/semester-plan.ts` | Turnus eines Semesters: nur `WISE` / `SOSE` (`SONST` gibt es nur bei Modulen) |
| `SemesterPeriod` | `models/semester-plan.ts` | Semester als `cycle` + `year`; beim Wintersemester ist `year` das Startjahr |
| `SemesterOption` | `shared/semester-select/` | Eintrag im Semester-Dropdown (`label`, `cycle`, `year`) |
| `GraphNode`, `GraphEdge`, `GraphData`, `GraphLayout`, `LayoutConfig` | `pages/module-detail/module-prerequisites/` | Darstellung des Voraussetzungs-Graphen |
| `ConfirmDialogData` / `ConfirmDialogSection` | `shared/confirm-dialog/` | Inhalt für den Bestätigungsdialog: Titel, Text, Abschnitte mit Aufzählung, optional Checkbox (`acknowledgeText`) |
| `ClearSemesterPlanDialogData` / `ClearSemesterPlanDialogResult` | `shared/clear-semester-plan-dialog/` | Dialog „nur Module entfernen“ oder „Module und Semester entfernen“ |
| `ExamAttemptDialogData` / `ExamAttemptDialogResult` / `SemesterChoice` | `pages/exam-attempts/exam-attempt-dialog/` | Eingaben und Ergebnis des Prüfungsversuch-Dialogs |
| `MovedEnrollment`, `DeleteSemesterPlanAction` | `pages/module-planner/semester-plan-card/` | gezogene Belegung / Zustand des Mülleimers einer Semesterkachel |
| `MenuSection`, `MenuItem` | `shared/navbar/menu-sections.ts` | Abschnitte und Menüpunkte der Navbar je Rolle |
| `LoginRequest`, `RegisterRequest`, `LogoutReason` | `services/auth/auth-service.ts` | Anmelden, Registrieren, Grund fürs Abmelden (`manual` / `expired`) |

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
| `PrerequisiteMode` | `NOTWENDIG` · `NOTWENDIG_ABER_IM_SELBEN_SEMESTER_ERLAUBT` · `EMPFOHLEN` | – (Texte baut `buildPrerequisiteWarning`) |
| `EnrollmentStatus` | `BESTANDEN` · `BELEGT` · `NICHT_BESTANDEN` · `OFFEN` | – |
| `SemesterPlanType` | `REGULAER` → Regulär · `URLAUB` → Urlaubssemester · `AUSLAND` → Auslandssemester | `SEMESTER_PLAN_TYPE_LABEL` |
| `ExamStatus` | `BESTANDEN` → bestanden · `NICHT_BESTANDEN` → nicht bestanden | `EXAM_STATUS_LABEL` |
| `ModuleExamStatus` | `NOCH_NICHT_BESTANDEN` · `BESTANDEN` · `ENDGUELTIG_NICHT_BESTANDEN` | – |
| `Role` | `STUDENT` → Studentin · `LECTURER` → Lehrende · `ADMIN` → Admin | `ROLE_LABELS` ⚠️ (Plural, alle anderen Label-Konstanten im Singular) |

---

## 3. Seiten & Bausteine

**Seite** = Komponente mit eigener Route (Ordner unter `pages/`). **Baustein** = ohne Route, wird in Seiten eingebaut.

| Klasse | Ordner | Selector | Route | Bedeutung |
|---|---|---|---|---|
| `App` | `app.ts` | `app-root` | – | Wurzel: nur `<router-outlet>` |
| `Login` | `pages/login/` | `app-login` | `/login` | Anmelden und Registrieren, ohne Navbar |
| `AppLayout` | `pages/app-layout/` | `app-layout` | – | Rahmen aller Seiten nach der Anmeldung: Navbar, Header, Inhalt. Zeigt eine Meldung, wenn die Rollen nicht geladen werden können |
| `Dashboard` | `pages/dashboard/` | `app-dashboard` | `/home` | „Übersicht“, Startseite für Studentinnen |
| `ModuleList` | `pages/module-list/` | `app-module-list` | `/module` | Modulkatalog: Liste aller Module |
| `ModuleDetail` | `pages/module-detail/` | `app-module-detail` | `/module/:id` und `/module/:id/:slug` | ein Modul mit Beschreibung, Workload und Voraussetzungen |
| `ModulePlanner` | `pages/module-planner/` | `app-module-planner` | `/module-planner` | Modulplan: Semesterkacheln, Einplanen per Drag & Drop, Verschieben, Entfernen, Sperren, Semesterart |
| `ExamAttempts` | `pages/exam-attempts/` | `app-exam-attempts` | `/exam-attempts` | „Prüfungsversuche“: alle Module als Kacheln mit Versuchen, Suche und Filter (nur Studentinnen) |
| `Statistics` | `pages/statistics/` | `app-statistics` | `/statistics` | „Statistiken“, Startseite für Lehrende, Inhalt folgt |
| `ManageModules` | `pages/manage-modules/` | `app-manage-modules` | `/manage-modules` | „Module verwalten“, Startseite für Admins, Inhalt folgt |
| `Profile` | `pages/profile/` | `app-profile` | `/profile` | „Mein Profil“, eine Seite für alle Rollen |
| `NoAccess` | `pages/no-access/` | `app-no-access` | `/no-access` | „Kein Zugriff“, wenn die passende Rolle fehlt |
| `NotFound` | `pages/not-found/` | `app-not-found` | `**` | Seite für unbekannte URLs (Navbar bleibt sichtbar) |
| `UserInfo` | `pages/profile/user-info/` | `app-user-info` | – · `input` `user` | Name und Rollen, sehen alle |
| `StudentProfile` | `pages/profile/student-profile/` | `app-student-profile` | – | Abschnitt für Studentinnen, Inhalt folgt |
| `LecturerProfile` | `pages/profile/lecturer-profile/` | `app-lecturer-profile` | – | Abschnitt für Lehrende, Inhalt folgt |
| `ModulePrerequisites` | `pages/module-detail/module-prerequisites/` | `app-module-prerequisites` | – · `input` `moduleId` | Graph mit Vorgängern und Nachfolgern |
| `ModuleCatalog` | `pages/module-planner/module-catalog/` | `app-module-catalog` | – · `input` `modules`, `modulesLoadStatus`, `plannedModuleIds`, `assignableSemesterPlans` · `output` `enrolled` | Modulkatalog im Planer mit Suche, Module zum Reinziehen |
| `SemesterPlanCard` | `pages/module-planner/semester-plan-card/` | `app-semester-plan-card` | – · `input` `plan`, `assignableSemesterPlans`, `moduleById`, `isCurrentSemester`, `deleteSemesterPlanAction` · `output` `dropped`, `moveEnrollment`, `deleteEnrollment`, `deleteSemesterPlan`, `toggleLocked`, `setSemesterPlanType` | eine Semesterkachel im Planer |
| `ExamAttemptDialog` | `pages/exam-attempts/exam-attempt-dialog/` | `app-exam-attempt-dialog` | – | Prüfungsversuch eintragen, bearbeiten, löschen; geöffnet über `ExamAttemptDialogService.open()` |
| `Navbar` | `shared/navbar/` | `app-navbar` | – | Navigation mit den Abschnitten „Studium“, „Lehre“, „Verwaltung“ je nach Rolle. Menüpunkte stehen in `menu-sections.ts` |
| `Header` | `shared/header/` | `app-header` | – | Kopfzeile mit Link zu „Mein Profil“ und „Abmelden“ |
| `PageBanner` | `shared/page-banner/` | `app-page-banner` | – · `input` `eyebrow`, `heading`, `subtitle`, `info` | Kopfbereich einer Seite mit Titel und optionalem Info-Icon |
| `EnrollButton` | `shared/enroll-button/` | `app-enroll-button` | – · `input` `module`, `semesterPlans`, `showPlannerLink` · `output` `enrolled` | Modul in ein Semester einplanen (prüft vorher die Voraussetzungen über `ModuleEnrollment`) |
| `BackButton` | `shared/back-button/` | `app-back-button` | – · `input` `fallbackUrl` | zurück zur vorigen Seite |
| `SemesterSelect` | `shared/semester-select/` | `app-semester-select` | – · `input` `control`, `label`, `yearsBack` | Dropdown zur Auswahl eines Semesters, z. B. Studienbeginn |
| `ConfirmDialog` | `shared/confirm-dialog/` | `app-confirm-dialog` | – | Bestätigungsdialog, optional mit Abschnitten und Checkbox; geöffnet über `ConfirmService.confirm()` |
| `ClearSemesterPlanDialog` | `shared/clear-semester-plan-dialog/` | `app-clear-semester-plan-dialog` | – | Dialog mit drei Ergebnissen (Abbrechen / nur Module / Module und Semester); geöffnet über `ClearSemesterPlanDialogService.confirm()` |

---

## 4. Services

Die Backend-Adresse steht nur in `API_URL` (`services/api.config.ts`), jeder API-Service hat das Feld `baseUrl`.
Alle Services mit `@Service()`, Ausnahme ⚠️ `DragState` (noch `@Injectable({ providedIn: 'root' })`).

### API-Services (`src/app/services/`)

| Service | Methode | HTTP | Bedeutung |
|---|---|---|---|
| `ModuleApi` (`module-api.ts`) | `getAllModules()` | `GET /modules` | alle Module |
| | `getModuleById(id)` | `GET /modules/{id}` | ein Modul (zurzeit nicht genutzt, bleibt) |
| | `getModuleWithDetails(id)` | `GET /modules/{id}/details` | Modul + Beschreibung |
| | `getWorkloadPerSemester(ects)` / `getWorkloadPerWeek(ects)` | – | Workload: 30 h pro ECTS, 15 Vorlesungswochen |
| `SemesterPlanApi` (`semester-plan-api.ts`) | `getAllSemesterPlans()` | `GET /semesterplans` | alle Pläne inkl. Lücken |
| | `createSemesterPlan()` | `POST /semesterplans` | nächstes Semester anlegen |
| | `deleteSemesterPlanById(planId)` | `DELETE /semesterplans/{id}` | Semester entfernen (409, wenn noch Module drin) |
| | `createEnrollment(planId, moduleId)` | `POST /semesterplans/{id}/enrollments` | Modul einplanen |
| | `moveEnrollment(sourcePlanId, enrollmentId, targetPlanId)` | `PUT /semesterplans/{id}/enrollments/{id}/move` | Belegung verschieben |
| | `deleteEnrollmentById(planId, enrollmentId)` | `DELETE /semesterplans/{id}/enrollments/{id}` | Belegung entfernen |
| | `setLocked(planId, locked)` | `PUT /semesterplans/{id}/locked` | Plan sperren / entsperren |
| | `setSemesterPlanType(planId, type)` | `PUT /semesterplans/{id}/semester-plan-type` | Art des Semesters setzen |
| | `clearEnrollments()` | `POST /semesterplans/clear-enrollments` | alle Belegungen ohne Prüfungsversuch aus allen ungesperrten Plänen entfernen, Antwort `ClearEnrollmentsResponse` (`removedCount`) |
| `ModulePrerequisitesApi` (`module-prerequisites-api.ts`) | `getAllPrerequisites()` | `GET /prerequisites` | alle Voraussetzungs-Kanten |
| | `getCheckedPrerequisitesOfModule(moduleId, semesterPlanId)` | `GET /prerequisites/{moduleId}?semesterPlanId=…` | Voraussetzungen eines Moduls, geprüft für diesen Plan |
| `ExamAttemptApi` (`exam-attempt-api.ts`) | `getAllExamAttemptsByModule()` | `GET /exam-attempts/by-module` | Versuche je Modul (nur Module mit mindestens einem Versuch) |
| | `createExamAttempt(planId, enrollmentId, request)` | `POST /semesterplans/{id}/enrollments/{id}/exam-attempts` | Versuch eintragen (409, wenn bestanden oder alle Versuche verbraucht) |
| | `updateExamAttempt(id, request)` | `PUT /exam-attempts/{id}` | Versuch korrigieren |
| | `deleteExamAttemptById(id)` | `DELETE /exam-attempts/{id}` | Versuch löschen, Backend nummeriert neu |
| | `getAllGrades()` | `GET /grades` | gültige Noten für die Auswahl |
| `UserApi` (`user-api.ts`) | `getCurrentUser()` | `GET /users/me` | Name und Rollen des angemeldeten Kontos |

### Anmeldung (`src/app/services/auth/`)

| Service | Methode | Bedeutung |
|---|---|---|
| `AuthService` (`auth-service.ts`) | `login(request)` / `register(request)` | anmelden / registrieren, speichert das Token |
| | `logout(reason)` | abmelden (`manual` oder `expired`) |
| | `getToken()` / `hasValidSession()` | Token holen / prüfen, ob die Sitzung gültig ist |
| `CurrentUser` (`current-user.ts`) | `load()` / `loadIfNeeded()` | Konto laden / nur laden, wenn noch nicht geschehen |
| | `whenLoaded()` | meldet sich, sobald das Laden fertig ist, für Guards |
| | `clear()` | Konto beim Abmelden vergessen |
| `authInterceptor` (`auth-interceptor.ts`) | – | hängt das Token an jede Anfrage |

**Guards** entscheiden, ob eine Seite geöffnet wird:

| Guard | Bedeutung |
|---|---|
| `authGuard` | nur mit Anmeldung, sonst zu `/login` |
| `guestGuard` | `/login` nur ohne Anmeldung, sonst zur Startseite |
| `startPageGuard` | leitet von `/` zur Startseite der Rolle: Studentin → Übersicht, Lehrende → Statistiken, Admin → Module verwalten |
| `roleGuard(...)` | nur mit einer der angegebenen Rollen, sonst zu `/no-access` |

### Services in `shared/` und bei Seiten

| Service | Wo | Methode | Bedeutung |
|---|---|---|---|
| `ModuleEnrollment` | `shared/module-enrollment/` | `createEnrollment(module, plan, showPlannerLink)` | Modul einplanen, gemeinsam für Drag & Drop und `EnrollButton`: prüft erst die Voraussetzungen, zeigt bei offenen Voraussetzungen den Warn-Dialog, plant nur bei „Trotzdem einplanen“ ein und zeigt die Meldung |
| – | `shared/module-enrollment/prerequisite-warning.ts` | `buildPrerequisiteWarning(moduleName, result)` | baut aus `AllPrerequisitesOfModule` den Warn-Dialog: notwendig offen → strenger Dialog mit Checkbox, nur empfohlen offen → softer Dialog, alles erfüllt → `null` (kein Dialog) |
| `ConfirmService` | `shared/confirm-dialog/` | `confirm(data)` | öffnet `ConfirmDialog`, liefert `true`/`false` |
| `ClearSemesterPlanDialogService` | `shared/clear-semester-plan-dialog/` | `confirm(data)` | öffnet `ClearSemesterPlanDialog`, liefert `ClearSemesterPlanDialogResult` |
| `ErrorSnackbar` | `shared/error-snackbar/` | `showError(err, fallbackMessage)` | Backend-Fehler einheitlich als Snackbar: bei 4xx die Meldung vom Backend, sonst der eigene Text |
| `DragState` | `shared/drag-state/` | `startDragging()` / `stopDragging()` · Signal `isDragging` | merkt sich, ob gerade irgendwo ein Modul gezogen wird |
| `ExamAttemptDialogService` | `pages/exam-attempts/exam-attempt-dialog/` | `open(data)` | öffnet `ExamAttemptDialog`, liefert `ExamAttemptDialogResult` |

---

## 5. Wiederkehrende Namen in Komponenten

| Name | Typ | Bedeutung | Wo |
|---|---|---|---|
| `status` | `LoadStatus` | Ladezustand der Seite | Übersicht, Detail (zusätzlich `'not-found'`), Prüfungsversuche, `CurrentUser` |
| `semesterPlansLoadStatus` / `modulesLoadStatus` | `LoadStatus` | Ladezustand der Pläne / des Modulkatalogs | Planer, `ModuleCatalog` |
| `prerequisitesLoadStatus` | `LoadStatus` | Ladezustand der Voraussetzungen | `ModulePrerequisites` |
| `modules` | `Module[]` | Modulkatalog | Übersicht, Planer, `ModuleCatalog`, Voraussetzungen |
| `module` | `Module` | ein Modul | Detail, `EnrollButton` |
| `moduleById` | `Map<number, Module>` | Modul zu einer ID, z. B. für die Modulnummer einer Belegung | Planer, `SemesterPlanCard` |
| `semesterPlans` | `SemesterPlan[]` | alle Pläne | Planer, Detail, Prüfungsversuche, `EnrollButton` |
| `plan` | `SemesterPlan` | ein Plan | `SemesterPlanCard`, Methoden im Planer |
| `assignableSemesterPlans` | `SemesterPlan[]` | Pläne ohne Lücken (`id !== null`), in die man einplanen kann | Planer, `ModuleCatalog`, `SemesterPlanCard`, `EnrollButton` |
| `plannedModuleIds` | `Set<number>` | IDs aller eingeplanten Module | Planer, `ModuleCatalog` |
| `search` | `string` | Suchbegriff | `ModuleCatalog`, Prüfungsversuche |
| `filteredModules` | `Module[]` | Katalog gefiltert nach Suchbegriff | `ModuleCatalog` |
| `typeLabel`, `cycleLabel`, `cycleShortLabel`, `formLabel`, `semesterPlanTypeLabel`, `statusLabel` | Label-Konstante | Anzeige-Texte fürs Template | Übersicht, Detail, `ModuleCatalog`, `SemesterPlanCard`, `ExamAttemptDialog` |
| `currentSemesterLabel` | `string` | Label des aktuellen Semesters, zum Hervorheben | Planer |
| `user` | `User \| null` | das angemeldete Konto, `null` = nicht angemeldet oder noch nicht geladen | `CurrentUser`, Profil, `UserInfo` |

---

## 6. Noch nicht im Frontend

Aus dem Backend-Glossar gibt es im Frontend noch kein Gegenstück für: `Student`, `Lecturer`, `UserRole` (das Frontend bekommt nur die Rollen, nicht die Zuordnung), `StudyProgram`, `StudyRegulation`, `FrameworkRegulation`, `Semester` (nur `semesterId` + `semesterLabel`), `LecturerAssignment` sowie `SemesterPlan.targetEcts` / `targetWeeklyHours`.
`ModuleOffering` kommt bewusst nie ins Frontend.
Neue Interfaces bekommen den Namen der Backend-Klasse und die Felder des JSON.

---

Siehe auch: [Backend-Glossar](Backend-Glossar) · [Frontend-Fachbegriffe](Frontend-Fachbegriffe) · [Frontend-Architektur](Frontend-Architektur) · [Refinement Frontend](Refinement-Frontend)
