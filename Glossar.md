Damit alle dieselben Wörter benutzen, im Gespräch und im Code.

> Team1 = unser Teamname

## Wie wir im Team sprechen

| Statt … | … sagen wir | Bedeutung |
|---|---|---|
| ~~Board~~ | **Projekt** | das GitHub-Projekt als Ganzes |
| ~~Board~~ | **Backlog** | die Liste aller User Stories |
| ~~Board~~ | **Backlog-Board** | die Spaltenansicht auf GitHub (Backlog → Done) |
| ~~Board~~ | **Miro-Board** | unser Miro für Retro, Planning usw. |

**„Board“ allein benutzen wir nicht mehr**, weil sonst niemand weiß, welches gemeint ist.

### UI-Begriffe (Deutsch) ↔ Code

| Im UI / Gespräch | Im Code | Backend |
|---|---|---|
| Modul | `Module` | `StudyModule` |
| Modulkürzel / Modulnummer (B11) | `moduleNumber` | `moduleNumber` |
| Modulkatalog / „Alle Module“ | `modules`, `ModuleUebersicht`, `catalogStatus` | `GET /modules` |
| Moduldetail | `ModuleDetail` | – (nur FE-Route `/module/:id`, Daten von `GET /modules/{id}`) |
| Modulplan / Modulplaner / „Mein Modulplan“ | `Moduleplanner` | – (nur FE-Route `/moduleplanner`) |
| Semesterplan (eine Karte im Planer) | `Semesterplan` | `SemesterPlan` |
| Einplanen / eingeplant | `addModule()` ⚠️ Vorschlag `addModuleToPlan()`, `isPlanned()` | `Enrollment` anlegen (Service: `addEnrollModule` ⚠️ Vorschlag `createEnrollment`) |
| Belegung | `Enrollment` | `Enrollment` |
| Pflicht-/Wahlpflichtmodul | `ModuleType` | `moduleType` |
| Turnus (WiSe/SoSe) | `Cycle` | `cycle` |
| Lehrform | `ModuleForm` | `moduleForm` |
| ECTS | `ects` | `ects` |
| SWS | `weeklyHours` | `weeklyHours` |
| Regelsemester | `recommendedSemester` | `recommendedSemester` |
| Voraussetzung (NV / EV) | 🟡 `Prerequisite`, `PrerequisiteMode` | `Prerequisite`, `REQUIRED` / `RECOMMENDED` |
| k. A. (keine Angabe) | Fallback bei `null` | `null` |




---
Siehe auch: [[Modulliste]] · [[Features]]