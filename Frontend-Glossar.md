> Stand: 19.11.2026 · verantwortlich: Elwira · **Entwurf** · Issue: _(eintragen)_

Begriffe, die im Frontend-Code, in Reviews und in [Frontend-Architektur](Frontend-Architektur) / [Frontend-Schichten (Angular)](Frontend-Schichten-(Angular)) vorkommen. Kurz erklärt, mit Beispiel aus unserem Code.

🔴 = nutzen wir noch nicht

---

## 1. Fachbegriffe: Frontend ↔ Backend

Gleiche Sache = gleicher Name. Bis die [Namensfrage](Frontend-Architektur#4-offene-entscheidungen) entschieden ist, gilt diese Zuordnung:

| Fachbegriff | Backend (Entity / DTO) | Frontend heute | JSON-Feld |
|---|---|---|---|
| Modul | `StudyModule` / `ModuleResponseDTO` | `Modul` (`models/modul.ts`) | `id`, `name`, `semester`, `ects`, `sws`, `art`, `turnus` |
| Modulart | `ModulArt` | `ModulArt` | `'PFLICHT'`, `'WAHLPFLICHT'` |
| Turnus | `ModulTurnus` | `ModulTurnus` | `'WISE'`, `'SOSE'`, `'SONST'` |
| Semesterplan | `Semesterplan` / `SemesterplanResponseDTO` | 🔴 | `planId`, `semesterId`, `semesterLabel` |
| Belegung (eingeplantes Modul) | `Belegung` / `PlannedModuleDTO` | 🔴 | `enrollmentId`, `moduleId`, … |
| Modulangebot | `Modulangebot` | 🔴 | |

---

## 2. Angular-Grundbegriffe

| Begriff | Bedeutung | Bei uns |
|---|---|---|
| **Komponente** | Klasse mit `@Component` + HTML-Template + CSS. Ein Stück Oberfläche. | `Navbar`, `ModuleUebersicht` |
| **Seite** (Page) | Komponente, die direkt über eine Route angezeigt wird. Lädt Daten. | `ModuleUebersicht` unter `/module` |
| **Standalone** | Komponente bringt ihre Abhängigkeiten selbst mit (`imports: [...]`), kein `NgModule` nötig. Standard seit Angular 19. | alle Komponenten |
| **Selector** | HTML-Tag, unter dem die Komponente eingebaut wird. | `app-navbar` → `<app-navbar>` |
| **Template** | HTML der Komponente mit Angular-Syntax (`{{ }}`, `@if`, `@for`). | `module-uebersicht.html` |
| **Service** | Klasse mit `@Injectable`, die Logik oder Datenzugriff kapselt. Wird von Komponenten benutzt. | `ModulApi` |
| **Dependency Injection** | Angular erzeugt Services und reicht sie weiter, statt `new`. | `private api = inject(ModulApi)` |
| **`providedIn: 'root'`** | Es gibt genau eine Instanz des Service für die ganze App. | `ModulApi` |
| **Model / Interface** | TypeScript-Beschreibung, welche Felder ein Objekt hat. Kein Code zur Laufzeit. | `interface Modul` |
| **Lifecycle-Hook** | Methode, die Angular zu einem bestimmten Zeitpunkt aufruft. | `ngOnInit()` startet das Laden |

---

## 3. Template-Syntax

| Begriff | Bedeutung | Beispiel |
|---|---|---|
| **Interpolation** | Wert ins HTML schreiben | `{{ m.name }}` |
| **`@if` / `@else`** | Block nur unter Bedingung anzeigen | `@if (status() === 'laden') { … }` |
| **`@for` + `track`** | Liste wiederholen; `track` sagt Angular, woran es Einträge erkennt | `@for (m of module(); track m.id)` |
| **Property-Binding** | Wert an ein Attribut/Input binden | `[routerLink]="['/module', m.id]"` |
| **Event-Binding** | auf ein Ereignis reagieren | `(click)="hinzufuegen(m)"` |
| **Pipe** | kleine Umwandlung im Template | 🔴 `{{ datum \| date }}` |

---

## 4. Reaktivität: Signals und Observables

| Begriff | Bedeutung | Bei uns |
|---|---|---|
| **Signal** | Wert, bei dessen Änderung Angular die Ansicht neu zeichnet. Lesen mit `()`, ändern mit `.set()`. | `status = signal('laden')`, `module.set(daten)` |
| **`computed()`** | Signal, das aus anderen Signals berechnet wird | 🔴 ECTS-Summe im Planer |
| **Zoneless / ohne zone.js** | Angular merkt Änderungen **nur** über Signals (und Events im Template). Normale Variablen aktualisieren die Ansicht nicht. | ganze App |
| **Observable** (RxJS) | Datenstrom, der später einen oder mehrere Werte liefert. HTTP-Aufrufe geben eins zurück. | `getModule(): Observable<Modul[]>` |
| **`subscribe`** | Observable „starten“ und auf `next` / `error` reagieren. Ohne `subscribe` wird kein Request geschickt. | in `ngOnInit()` der Seite |
| **`toSignal`** | macht aus einem Observable ein Signal | 🔴 Option, siehe Architektur §3 |
| **`httpResource` / `rxResource`** | lädt Daten und liefert `value()`, `isLoading()`, `error()` als Signals | 🔴 Option, siehe Architektur §3 |

---

## 5. Komponenten verbinden

| Begriff | Bedeutung | Beispiel |
|---|---|---|
| **`input()`** | Daten von der Eltern-Komponente annehmen | 🔴 `modul = input.required<Modul>()` |
| **`output()`** | Ereignis an die Eltern-Komponente melden | 🔴 `hinzufuegen = output<Modul>()` |
| **Eltern / Kind** | Komponente, die eine andere im Template einbaut, und die eingebaute | `App` → `Navbar` |
| **„dumme“ / „schlaue“ Komponente** | dumm: nur `input`/`output`, keine Services. Schlau: lädt Daten (= Seite). | siehe Schichten §2 |

---

## 6. Routing

| Begriff | Bedeutung | Bei uns |
|---|---|---|
| **Route** | Zuordnung URL-Pfad → Komponente | `{ path: 'module', component: ModuleUebersicht }` |
| **Route-Parameter** | variabler Teil der URL | `module/:id` → `B11` |
| **`ActivatedRoute`** | Service, über den eine Seite ihre Parameter liest | `route.snapshot.paramMap.get('id')` |
| **`<router-outlet>`** | Platz im HTML, an dem die aktuelle Seite erscheint | `app.html` |
| **`routerLink` / `routerLinkActive`** | Link ohne Neuladen der Seite / CSS-Klasse für den aktiven Link | Navbar |
| **Redirect** | leerer Pfad leitet weiter | `'' → 'module'` |
| **Wildcard `**`** | fängt alle unbekannten Pfade | 🔴 |

---

## 7. HTTP und Backend

| Begriff | Bedeutung | Bei uns |
|---|---|---|
| **`HttpClient`** | Angular-Service für Requests. In `app.config.ts` mit `provideHttpClient()` aktiviert. | in `ModulApi` |
| **`HttpErrorResponse`** | Fehlerobjekt mit `status` (404, 409 …; `0` = Server nicht erreichbar) | Detailseite unterscheidet 404 |
| **Interceptor** | Funktion, die jeden Request/jede Response durchläuft, z. B. für Login-Token oder zentrale Fehler | 🔴 |
| **CORS** | Browser-Regel: Frontend (`:4200`) darf Backend (`:8080`) nur aufrufen, wenn das Backend es erlaubt | `CorsConfig` im Backend |
| **Dev-Proxy** | `ng serve` leitet `/api/...` ans Backend weiter, dann kein CORS nötig | 🔴 Option, siehe Architektur §2 |
| **DTO** | Form der Daten, die das Backend schickt/erwartet. Unser Interface bildet sie 1:1 ab. | `ModuleResponseDTO` ↔ `Modul` |

---

## 8. Aussehen

| Begriff | Bedeutung | Bei uns |
|---|---|---|
| **Angular Material** | Komponenten-Bibliothek von Google (Karten, Buttons, Formularfelder …) im Material-3-Design | `mat-card`, `mat-form-field` im Planer |
| **Theme** | zentrale Farben, Schrift, Dichte | `material-theme.scss` (Azure/Blue, Roboto) |
| **System-Variablen** | CSS-Variablen aus dem Theme, statt Farben fest einzutragen | `var(--mat-sys-surface)` |
| **Komponenten-CSS** | gilt nur für die eigene Komponente (View Encapsulation) | `moduleplanner.css` |
| **Snackbar** | kurze Meldung unten im Bild | 🔴 `MatSnackBar` für 409-Fehler |
| **Style-Budget** | Build warnt ab 4 kB CSS pro Komponente | `angular.json` |

---

## 9. Werkzeuge und Tests

| Begriff | Bedeutung | Bei uns |
|---|---|---|
| **Angular CLI** | Befehle zum Starten, Bauen, Generieren | `npm start`, `npx ng generate component …` |
| **Vitest** | Test-Runner | `npm test` |
| **TestBed** | baut eine Komponente samt Abhängigkeiten für den Test auf | `*.spec.ts` |
| **`HttpTestingController`** | fängt HTTP-Requests im Test ab, Antwort wird mit `flush()` vorgegeben | `module-uebersicht.spec.ts` |
| **`detectChanges()`** | Ansicht im Test neu zeichnen | nach `flush()` |
| **Prettier** | formatiert Code einheitlich (100 Zeichen, einfache Anführungszeichen) | `.prettierrc` |

---

Siehe auch: [Frontend-Architektur](Frontend-Architektur) · [Frontend-Schichten (Angular)](Frontend-Schichten-(Angular)) · [[Glossar]]
