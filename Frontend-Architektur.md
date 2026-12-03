> Stand: 19.11.2026 · verantwortlich: Elwira · **Entwurf**, Entscheidungen in [Abschnitt 4](#4-offene-entscheidungen) noch offen · Issue: _(eintragen)_

Diese Seite legt fest, **wie wir das Frontend aufbauen**. Sie ist die Grundlage zum Programmieren („Wo kommt das hin?“), zum Reviewen („Liegt das an der richtigen Stelle?“) und für Team-Entscheidungen. Welche Seiten und Komponenten es gerade gibt, steht im Code, nicht hier. Was in welchen Baustein gehört, steht in [Frontend-Schichten (Angular)](Frontend-Schichten-(Angular)), Begriffe im [Frontend-Glossar](Frontend-Glossar).

Technik: Angular 22 (Standalone-Komponenten, Signals, **ohne zone.js**), Angular Material, Vitest, Prettier.

🔴 = gibt es noch nicht, wird bei Bedarf eingeführt

---

## 1. Ordnerstruktur 

Pfad: `src/app/`
```

**Variante B: nach Art des Bausteins** (wie Backend „nach Schichten“)
```
├── app.config.ts ·        app.routes.ts · app.ts
├── pages/                 eine Landinpage pro Route
│   ├── module-overview/
│   ├── module-detail/
│   └── module-planner/
├── shared/              wiederverwendbare Bausteine (Navbar, Modulkarte, Semesterkachel …)
├── services/            Backend-Aufrufe, eine Datei pro Fachthema / Interceptor, API-Adresse
├── models/              TypeScript-Typen + Anzeige-Texte (Labels)

```


---

## 2. Backend-Anbindung

| Thema | Heute | Optionen |
|---|---|---|
| API-Adresse | `'http://localhost:8080/modules'` fest im Service | ① so lassen · ② eine Konstante `API_URL` in `core/api.config.ts` · ③ Dev-Proxy (`proxy.conf.json`), dann relative Pfade und kein CORS nötig |
| Typen | von Hand nach dem Backend-DTO | ① von Hand · ② 🔴 aus Swagger generieren |
| IDs | sind  `Long` passt zum Backend|

---

## 3. Lade- und Fehlerzustände

Siehe Exeptions(https://github.com/fiw-studienplaner-team1/Orga/wiki/Fehlerbehandlung-%28Exception-Handling%29)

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
