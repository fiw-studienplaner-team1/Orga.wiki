> Stand: 19.11.2026 · verantwortlich: Elwira · **Entwurf**, offene Entscheidungen in [Frontend-Architektur](Frontend-Architektur#4-offene-entscheidungen) · Issue: _(eintragen)_

Diese Seite legt fest, **was im Frontend in welchen Baustein gehört**. Sie ist die Grundlage zum Programmieren („Wo kommt das hin?“) und zum Reviewen („Liegt das an der richtigen Stelle?“). Ordnerstruktur und offene Entscheidungen stehen in [Frontend-Architektur](Frontend-Architektur), Begriffe im [Frontend-Glossar](Frontend-Glossar).

Ordnerangaben nach Variante B (`pages/`, `components/` …). Heute liegen die Seiten noch direkt in `app/`.

🔴 = gibt es noch nicht, wird bei Bedarf eingeführt

---

## 1. Bausteine

```mermaid
flowchart LR
    URL["Browser-URL<br/>/module/B11"]
    ROUTE["Routing<br/>app.routes.ts"]
    PAGE["Seite<br/>lädt Daten, hält Zustand"]
    COMP["Komponente<br/>zeigt an, meldet Klicks"]
    SVC["Service<br/>HTTP-Aufrufe"]
    INT["Interceptor<br/>Fehler zentral"]
    BE[("Backend<br/>:8080")]
    MODEL["Model<br/>Typen + Labels"]

    URL --> ROUTE --> PAGE --> SVC --> INT --> BE
    PAGE -- "input()" --> COMP
    COMP -. "output()" .-> PAGE
    MODEL -. "typisiert" .- SVC
    MODEL -. "typisiert" .- PAGE

    classDef da fill:#d4f7d4,stroke:#2e7d32,color:#000
    classDef daten fill:#e6f1fb,stroke:#185fa5,color:#000
    classDef fehlt fill:#ffd6d6,stroke:#c62828,stroke-width:2px,stroke-dasharray:6 4,color:#000
    class ROUTE,PAGE,SVC da
    class MODEL daten
    class INT,COMP fehlt
```

Heute gibt es nur Seiten. Eigene Bausteine mit `input()`/`output()` (rot gestrichelt) kommen, sobald etwas zweimal vorkommt, z. B. Modulkarte in Katalog und Semesterkachel.

### Daten laden: wer gibt wem was?

```mermaid
sequenceDiagram
    autonumber
    participant P as Seite
    participant S as Service
    participant H as HttpClient
    participant B as Backend

    Note over P: status = 'laden'
    P->>S: getModule()
    S->>H: get<Modul[]>(url)
    H->>B: GET /modules
    B-->>H: 200 + JSON
    H-->>S: Observable<Modul[]>
    S-->>P: Observable<Modul[]>
    Note over P: subscribe → module.set(daten)<br/>status = 'ok'
    Note over P: Template: @if / @for zeigt an

    rect rgb(255,214,214)
        Note over P,B: Fehlerfall: Backend antwortet 4xx/5xx oder gar nicht → error-Callback → status = 'fehler' / 'nicht-gefunden'
    end
```

Durchgezogen = Aufruf (hin), gestrichelt = Antwort (zurück). Der Service gibt das `Observable` nur weiter, **abonniert wird in der Seite**.

---

## 2. Was gehört in welchen Baustein?

### Seite · `pages/` (heute direkt in `app/`)
| Darf | Darf nicht |
|---|---|
| in `app.routes.ts` eingetragen sein | `HttpClient` direkt benutzen |
| Services per `inject()` holen, Daten laden | URLs zusammenbauen |
| Zustand als `signal()` / `computed()` halten | Labels selbst definieren (→ Model) |
| Route-Parameter lesen (`ActivatedRoute`) | |
| Lade-, Fehler-, Leer- und Ok-Zustand anzeigen | |

Name: Ordner und Datei `kebab-case`, Klasse ohne Suffix (`ModuleDetail`), Selector `app-` + Ordnername.

### Komponente · `components/` 🔴
| Darf | Darf nicht |
|---|---|
| Daten über `input()` bekommen | Services aufrufen |
| Klicks über `output()` melden | selbst Daten laden oder ändern |
| Material-Bausteine benutzen | wissen, auf welcher Seite sie steht |

Faustregel: Komponente = „dumm“, Seite = „schlau“. Dadurch lässt sich die Komponente ohne Backend testen.

### Service · `services/`
| Darf | Darf nicht |
|---|---|
| `@Injectable({ providedIn: 'root' })`, `HttpClient` per `inject()` | `subscribe()` aufrufen |
| eine Methode pro Endpunkt, Rückgabe `Observable<Typ>` | Zustand der Seite kennen |
| URL aus der zentralen API-Adresse bauen | Texte für die Oberfläche erzeugen |

Name: `<fachthema>-api.ts`, Klasse `<Fachthema>Api`. Methoden nach Endpunkt: `getModule()`, `getModuleById(id)`, 🔴 `createSemesterplan(…)`.

### Model · `models/`
| Darf | Darf nicht |
|---|---|
| `interface` für jede Response, Felder **1:1 wie im Backend-DTO** | Logik, HTTP |
| `type` für Enums (`'PFLICHT' \| 'WAHLPFLICHT'`) | eigene Feldnamen erfinden |
| Anzeige-Texte zu Enums (`MODUL_ART_LABEL`) | |

### Routing · `app.routes.ts`
- Pfade kleingeschrieben, Detailseiten mit Parameter: `module/:id`.
- Leerer Pfad leitet auf die Startseite um. 🔴 `**` → „Seite nicht gefunden“.

### Globale Einstellungen · `app.config.ts`, `material-theme.scss`, `styles.css`
`app.config.ts` registriert Router, HttpClient und 🔴 Interceptor. Farben und Schrift kommen aus dem Material-Theme (`--mat-sys-*`-Variablen), eigene Styles stehen in der `.css` der Komponente. Änderungen an globalen Dateien in der PR-Beschreibung erwähnen.

> [!IMPORTANT]
> **Kein zone.js:** Die Ansicht aktualisiert sich nur, wenn sich ein **Signal** ändert. Daten aus dem Backend also immer per `.set()` in ein Signal schreiben, nie in eine normale Variable.

---

## 3. Vom Backend-JSON zur Anzeige

Gegenstück zum [Mapping im Backend](Backend-Schichten-(Spring-Boot)#3-mapping): Das Frontend übernimmt das JSON **unverändert** als Interface. Umgewandelt wird nur für die Anzeige.

| Schritt | Wo | Beispiel |
|---|---|---|
| Backend-DTO → Interface | `models/` | `ModuleResponseDTO` ↔ `Modul` (`id`, `name`, `ects`, `art`, `turnus` …) |
| Enum-Wert → Anzeigetext | `models/`, als Konstante | `'WISE'` → „Wintersemester“ |
| fehlender Wert → Ersatztext | Template | `m.art ? MODUL_ART_LABEL[m.art] : 'k. A.'` |
| Werte berechnen (ECTS-Summe …) | Seite, als `computed()` | `ectsSumme = computed(() => …)` |

```ts
// models/modul.ts
export type ModulArt = 'PFLICHT' | 'WAHLPFLICHT';

export const MODUL_ART_LABEL: Record<ModulArt, string> = {
  PFLICHT: 'Pflichtmodul',
  WAHLPFLICHT: 'Wahlpflichtmodul',
};
```

Ändert das Backend ein Feld, muss das Interface mit. Das Interface kennt die Oberfläche nicht, **nie umgekehrt**.

---

## 4. Neue Seite bauen: Reihenfolge

1. **Model:** Interface nach dem Response-DTO des Backends (Felder 1:1), Labels für Enums.
2. **Service:** Methode pro Endpunkt, Rückgabe `Observable<Typ>`. Test mit `HttpTestingController` (richtige URL, richtige Methode).
3. **Seite:** `npx ng generate component pages/<name>`, Daten laden, Zustände `laden` / `fehler` / (`nicht-gefunden`) / `ok` als Signal.
4. **Route** in `app.routes.ts`, Link in der Navbar.
5. **Aussehen:** Material-Komponenten zuerst, eigene CSS nur in der Komponente.
6. **Tests:** jeder Zustand aus Schritt 3 einmal (siehe `module-uebersicht.spec.ts` als Vorlage).
7. **Prüfen:** mit laufendem Backend ausprobieren, auch mit gestopptem Backend (Fehlerzustand). PR-Beschreibung mit Screenshot.

---

Siehe auch: [Frontend-Architektur](Frontend-Architektur) · [Frontend-Glossar](Frontend-Glossar) · [Backend-Schichten (Spring-Boot)](Backend-Schichten-(Spring-Boot))
