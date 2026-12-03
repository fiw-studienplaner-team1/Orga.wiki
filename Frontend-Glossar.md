## Refinement Frontend: Namen & Aufräumen 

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


 