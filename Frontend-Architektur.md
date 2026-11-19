> Stand: 19.11.2026 · verantwortlich: Elwira · **Entwurf**, Entscheidungen in [Abschnitt 4](#4-offene-entscheidungen) noch offen · Issue: _(eintragen)_

Diese Seite legt fest, **wie wir das Frontend aufbauen**. Sie ist die Grundlage zum Programmieren („Wo kommt das hin?“), zum Reviewen („Liegt das an der richtigen Stelle?“) und für Team-Entscheidungen. Welche Seiten und Komponenten es gerade gibt, steht im Code, nicht hier. Was in welchen Baustein gehört, steht in [Frontend-Schichten (Angular)](Frontend-Schichten-(Angular)), Begriffe im [Frontend-Glossar](Frontend-Glossar).

Technik: Angular 22 (Standalone-Komponenten, Signals, **ohne zone.js**), Angular Material, Vitest, Prettier.

🔴 = gibt es noch nicht, wird bei Bedarf eingeführt

---

## 1. Ordnerstruktur (zur Abstimmung)

Pfad: `src/app/`

**Variante A: flach** (so ist es heute)
```
├── app.config.ts · app.routes.ts · app.ts
├── models/              modul.ts
├── services/            modul-api.ts
├── navbar/
├── module-uebersicht/   Seite
├── moduleplanner/       Seite
└── module-detail/       Seite (Branch 165)
```

**Variante B: nach Art des Bausteins** (wie Backend „nach Schichten“)
```
├── app.config.ts · app.routes.ts · app.ts
├── pages/               eine Komponente pro Route
│   ├── module-overview/
│   ├── module-detail/
│   └── module-planner/
├── components/          wiederverwendbare Bausteine (Navbar, Modulkarte, Semesterkachel …)
├── services/            Backend-Aufrufe, eine Datei pro Fachthema
├── models/              TypeScript-Typen + Anzeige-Texte (Labels)
└── core/                🔴 Interceptor, API-Adresse
```

**Variante C: nach Fachthemen**
```
├── core/                Navbar, Interceptor, API-Adresse
├── shared/              Bausteine, die überall vorkommen
├── module/              Übersicht, Detail, modul-api.ts, modul.ts
└── modulplan/           Planer-Seite, Semesterkachel, semesterplan-api.ts, semesterplan.ts
```

| | A: flach | B: nach Baustein | C: nach Fachthemen |
|---|---|---|---|
| Seite vs. Baustein erkennen | ⚪ nur am Namen | ✅ am Ordner | ⚪ nur am Namen |
| Bei vielen Komponenten | ⚪ `app/` wird lang | ✅ | ✅ |
| Eine User Story ändern | ⚪ mehrere Ordner | ⚪ 3–4 Ordner | ✅ meist ein Ordner |
| Passt zum Backend (Variante A) | ⚪ | ✅ gleiche Denkweise | ⚪ |
| Umstellung | ✅ keine | ⚪ 4 Ordner verschieben, offene Branches betroffen | ⚪ alles verschieben |
| Zuordnung unklarer Teile | ✅ | ✅ | ⚪ z. B. Modulkarte: `module/` oder `modulplan/`? |

**Vorschlag:** B. Die App ist noch klein, die Umstellung kostet jetzt wenig. C erst, wenn es deutlich mehr Fachthemen gibt (Login, Profil, Prüfungen …).

---

## 2. Backend-Anbindung

| Thema | Heute | Optionen |
|---|---|---|
| API-Adresse | `'http://localhost:8080/modules'` fest im Service | ① so lassen · ② eine Konstante `API_URL` in `core/api.config.ts` · ③ Dev-Proxy (`proxy.conf.json`), dann relative Pfade und kein CORS nötig |
| Typen | von Hand nach dem Backend-DTO | ① von Hand · ② 🔴 aus Swagger generieren (sobald es im Backend ist, siehe [Backend-Architektur](Backend-Architektur#2-endpunkte--swagger)) |
| IDs | `Modul.id` ist `string` (`'B11'`), passt zum Backend | Semesterplan, Belegung: `number` (Backend `Long`) |

---

## 3. Lade- und Fehlerzustände

### Heute
Jede Seite hat ein eigenes `status`-Signal und behandelt Fehler im `error`-Callback selbst. Die Statuswerte unterscheiden sich schon (`'laden' | 'fehler' | 'ok'` vs. zusätzlich `'nicht-gefunden'`).

### Optionen für das Laden

| | Vorteile | Nachteile |
|---|---|---|
| **heute:** `subscribe` + `signal` | ✅ alle kennen es · ✅ Fehler pro Seite steuerbar | ⚪ Boilerplate in jeder Seite |
| `toSignal(observable)` | ✅ kürzer, kein `subscribe` | ⚪ Lade-/Fehlerzustand muss man trotzdem selbst bauen |
| `httpResource` / `rxResource` | ✅ `isLoading()`, `error()`, `value()` eingebaut | ⚪ neue API, wenig Material dazu im Skript |

### Fehlerfälle, die das Frontend unterscheiden muss

Hängt von der [Backend-Fehlerbehandlung](Backend-Architektur#3-fehlerbehandlung-und-exceptions) ab: Mit einheitlichem Fehler-JSON kann das Frontend die Meldung des Backends direkt anzeigen.

| Fall | Status | Anzeige heute | Vorschlag |
|---|---|---|---|
| Backend läuft nicht | 0 | „konnte nicht geladen werden“ | gleich, plus Hinweis „Server nicht erreichbar“ |
| Objekt nicht gefunden | 404 | Detailseite: eigener Text, sonst allgemein | eigener Zustand `'nicht-gefunden'` auf jeder Detailseite |
| Konflikt (Modul schon im Plan …) | 409 | 🔴 | Meldung des Backends als Snackbar (`MatSnackBar`) |
| Eingabe ungültig | 400 | 🔴 | Feld markieren (`mat-error`), Backend-Meldung als Fallback |
| Nicht eingeloggt / fremder Plan | 401 / 403 | 🔴 | Interceptor leitet zum Login |
| Programmierfehler | 500 | allgemein | allgemeiner Text, Details nur in der Konsole |

Zentral im **Interceptor** 🔴: 401/403 und „Server nicht erreichbar“. **In der Seite**: 404, 409, 400, weil nur die Seite weiß, was sie dann anzeigt.

---

## 4. Offene Entscheidungen

| Thema | Optionen | Vorschlag | Status |
|---|---|---|---|
| Ordnerstruktur | A flach · B nach Baustein · C nach Fachthemen (siehe 1.) | B | offen |
| Sprache der Namen | alles Englisch · Fachbegriffe Deutsch nach [Glossar](Frontend-Glossar) · wie heute gemischt | Fachbegriffe wie im Backend, Rest Englisch; Ordner = Selector = Route | offen |
| Laden | `subscribe` + `signal` · `toSignal` · `httpResource` (siehe 3.) | `subscribe` + `signal`, einheitliche Statuswerte | offen |
| Fehlerbehandlung | nur pro Seite · Interceptor + pro Seite (siehe 3.) | Interceptor + pro Seite, sobald Backend-Fehler-JSON steht | offen |
| API-Adresse | fest im Service · Konstante · Dev-Proxy (siehe 2.) | Konstante | offen |
| Labels (`artLabel`, `turnusLabel`) | in jeder Seite · Konstante im Model · Pipe | Konstante im Model | offen |
| Formatierung | Prettier freiwillig · `npm run format` + vor jedem PR | `npm run format` | offen |

Beschlossene Punkte werden oben als Regel übernommen.

### Ist-Stand: Was dabei aufgeräumt würde
- Namen uneinheitlich: Ordner `moduleplanner`, Selector `app-modulplaner`, Klasse `Moduleplanner`; daneben `module-uebersicht` (deutsch) und `module-detail` (englisch).
- `artLabel` / `turnusLabel` stehen doppelt (Übersicht und Detailseite in Branch 165).
- URL `http://localhost:8080` fest im Service.
- Navbar und `<h5>this is frontend</h5>` stehen mit TODO in `app.html`.
- Keine `**`-Route für unbekannte Pfade.

---

Siehe auch: [Frontend-Schichten (Angular)](Frontend-Schichten-(Angular)) · [Frontend-Glossar](Frontend-Glossar) · [Backend-Architektur](Backend-Architektur) · [[Entscheidungslog]]
