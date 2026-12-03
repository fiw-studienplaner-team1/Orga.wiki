> Stand: 19.11.2026 · verantwortlich: Elwira · **Entwurf**, Entscheidungen in [Abschnitt 4](#4-offene-entscheidungen) noch offen · Issue: _(eintragen)_

Diese Seite legt fest, **wie wir das Frontend aufbauen**. Sie ist die Grundlage zum Programmieren („Wo kommt das hin?“), zum Reviewen („Liegt das an der richtigen Stelle?“) und für Team-Entscheidungen. Welche Seiten und Komponenten es gerade gibt, steht im Code, nicht hier. Was in welchen Baustein gehört, steht in [Frontend-Schichten (Angular)](Frontend-Schichten-(Angular)), Begriffe im [Frontend-Glossar](Frontend-Glossar).

Technik: Angular 22 (Standalone-Komponenten, Signals, **ohne zone.js**), Angular Material, Vitest, Prettier.


---

## 1. Ordnerstruktur

**Vorschlag: Variante B, nach Art des Bausteins** (wie im Backend „nach Schichten“)

```
src/app/
├── app.config.ts · app.routes.ts · app.ts
├── pages/          eine Seite pro Route
│   ├── module-overview/
│   ├── module-detail/
│   └── module-planner/
├── shared/         wiederverwendbare Bausteine (Navbar, Modulkarte, Semesterkachel …)
├── services/       Backend-Aufrufe, eine Datei pro Fachthema; Interceptor; api.config.ts
└── models/         TypeScript-Typen + Anzeige-Texte (Labels)
```

---

## 2. Backend-Anbindung

| Thema | Heute | Optionen |
|---|---|---|
| API-Adresse | `http://localhost:8080` fest in 3 Services (`modul-api`, `semesterplan-api`, `module-prerequisites-api`); Backend erlaubt per CORS nur `localhost:4200` | ① so lassen · ② Konstante `API_URL` in `services/api.config.ts` · ③ Dev-Proxy (`proxy.conf.json`), dann relative Pfade und kein CORS nötig |
| Typen | von Hand nach dem Backend-DTO (`models/`) | ① von Hand · ② aus Swagger generieren (springdoc ist im Backend schon eingebunden) |
| IDs | `number` (Backend: `Long`) | passt, keine Änderung nötig |

## 3. Lade- und Fehlerzustände

Siehe Exeptions(https://github.com/fiw-studienplaner-team1/Orga/wiki/Fehlerbehandlung-%28Exception-Handling%29)


---

Siehe auch: [Frontend-Schichten (Angular)](Frontend-Schichten-(Angular)) · [Frontend-Glossar](Frontend-Glossar) · [Backend-Architektur](Backend-Architektur) · [[Entscheidungslog]]
