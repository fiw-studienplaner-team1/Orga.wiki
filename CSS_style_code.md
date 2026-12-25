Diese Seite enthält das Stylesheet des planIT Design Systems (Stand: Dezember 2026). Es legt fest, wie Farben, Schrift, Abstände und Bausteine im Studienplaner aussehen. Siehe auch: [[Design_System]]

## Einbinden

```html
<link rel="stylesheet" href="planit.css">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap">
```

## So benutzt du es

**Variablen** speichern Werte zentral. Ändert sich das Grün, passen wir nur eine Stelle an.

```css
/* richtig */
color: var(--pi-green-text);

/* falsch */
color: #3F6600;
```

**Klassen** sind fertige Bausteine fürs HTML. `pi-btn` ist die Grundform, der Teil nach `--` die Variante.

```html
<button class="pi-btn pi-btn--primary">Speichern</button>
<button class="pi-btn pi-btn--secondary">Abbrechen</button>
<span class="pi-mod-code pi-mod--M05">M05</span>
```

## Regeln

- Immer Variablen benutzen, nie Hex-Werte direkt in Komponenten.
- Höchstens ein Primär-Button pro Bereich.
- Status nie nur über Farbe zeigen, immer mit Icon und Text.
- Vor dem Löschen immer eine Sicherheitsabfrage.
- Icon-Buttons brauchen immer ein `aria-label`.
- Pink sparsam einsetzen.

## Welche Klasse wofür?

| Ich brauche … | Klasse |
|---|---|
| Hauptaktion | `pi-btn pi-btn--primary` |
| Nebenaktion | `pi-btn pi-btn--secondary` |
| Löschen | `pi-btn pi-btn--danger` |
| Karte | `pi-card` |
| Liste oder Tabelle | `pi-list`, `pi-table` |
| Formularfeld | `pi-field` mit `pi-input`, `pi-select` oder `pi-textarea` |
| Status | `pi-chip` mit `pi-chip--success`, `--info`, `--neutral`, `--warning` oder `--error` |
| Hinweis im Inhalt | `pi-alert` mit `pi-alert--success`, `--info`, `--warning` oder `--error` |
| Pop-up | `pi-overlay` und `pi-dialog` |
| Kurze Rückmeldung | `pi-toast` |
| Modulfarbe | `pi-mod--M01` bis `pi-mod--M14` |
| Untereinander / nebeneinander | `pi-stack` / `pi-row` |
| Raster | `pi-grid-2`, `pi-grid-3`, `pi-grid-5` |

## Der CSS-Code

Der Code ist in 10 Abschnitte geteilt. Zum Aufklappen auf „Code anzeigen“ klicken. Alle Abschnitte der Reihe nach ergeben zusammen die vollständige Datei `planit.css`.

### 1. Design Tokens (Variablen)

Alle Farben, Schriftgrößen, Abstände, Radien und Schatten als benannte Variablen. Änderungen am Design passieren zuerst hier.

<details>
<summary>Code anzeigen</summary>

```css
/* ==========================================================================
   planIT Design System – Stylesheet
   Studienplaner für den FIW · HTW Berlin · Team 1
   Stand: Dezember 2026 · passt zum Design-Prototyp "planIT – Design-Prototyp"

   Einbinden:  <link rel="stylesheet" href="planit.css">
   Schrift:    <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap">

   Aufbau:
     1. Design Tokens (CSS-Variablen)     6. Formulare
     2. Basis                             7. Status-Chips & Meldungen
     3. Layout (Kopf, Navigation, Footer) 8. Dialog & Toast
     4. Buttons                           9. Modulfarben
     5. Karten, Listen, Tabellen         10. Hilfsklassen
   ========================================================================== */


/* --------------------------------------------------------------------------
   1. DESIGN TOKENS
   Immer die Variablen benutzen, nie Hex-Werte direkt in Komponenten.
   -------------------------------------------------------------------------- */
:root {
  /* Markenfarben */
  --pi-green:            #76B900;  /* HTW-Grün: Primär-Buttons, aktive Navigation */
  --pi-green-ink:        #1F2A10;  /* Text auf --pi-green (Kontrast 6,2:1) */
  --pi-green-text:       #3F6600;  /* grüner Text auf Weiß (Kontrast 6,7:1) */
  --pi-green-dark:       #2F4D00;
  --pi-pink:             #E6007E;  /* Akzent: Planet, "Du bist hier" – sparsam! */
  --pi-pink-text:        #B8006A;  /* Links, pinker Text auf Weiß */
  --pi-pink-dark:        #A3005E;  /* Löschen-Buttons, Fehlertext */

  /* Flächen */
  --pi-bg:               #F1F7E6;  /* Seitenhintergrund (hellgrün) */
  --pi-topbar:           #E2EFCC;  /* Kopfzeile */
  --pi-topbar-border:    #C9DDA8;
  --pi-surface:          #FFFFFF;  /* Karten */
  --pi-surface-muted:    #F4F5F6;  /* Sidebar, Eingabefelder, Banner-Flächen */
  --pi-surface-sunken:   #EEF0F2;
  --pi-border:           #E4E7E2;  /* Kartenrand */
  --pi-border-strong:    #D5DAD0;  /* Eingabefelder */
  --pi-divider:          #EEF0EC;  /* Trennlinien in Listen */

  /* Text */
  --pi-ink:              #2B2B2B;  /* Haupttext */
  --pi-muted:            #5A6169;  /* Nebentext (Kontrast 6,3:1 auf Weiß) */
  --pi-muted-2:          #4F565D;  /* Labels */
  --pi-placeholder:      #6B7178;

  /* Status (immer mit Text + Icon verwenden, nie nur Farbe!) */
  --pi-success-bg:       #EEF6E0;  --pi-success-fg: #3F6600;  /* bestanden, bestätigt, aktuell */
  --pi-info-bg:          #E6F0FB;  --pi-info-fg:    #1F4F8A;  /* geplant */
  --pi-neutral-bg:       #EEF0F2;  --pi-neutral-fg: #3E454C;  /* offen, abgeschlossen */
  --pi-error-bg:         #FCE6F1;  --pi-error-fg:   #A3005E;  /* nicht bestanden, entfällt, Fehler */
  --pi-warning-bg:       #FFF1DC;  --pi-warning-fg: #7A4300;  /* Warnung, letzter Versuch, Frist */

  /* Diagramm-Grüntöne (alle ≥ 3:1 auf Weiß) */
  --pi-chart-1:          #5C9A14;
  --pi-chart-2:          #3F7A0A;
  --pi-chart-3:          #2F4D00;
  --pi-chart-track:      #E1E4E8;

  /* Typografie */
  --pi-font:             "Inter", system-ui, -apple-system, "Segoe UI", sans-serif;
  --pi-text-xs:          11px;   /* Chips, Eyebrows */
  --pi-text-sm:          13px;   /* Labels, Nebentext */
  --pi-text-md:          14px;   /* Fließtext Desktop */
  --pi-text-lg:          15px;   /* Fließtext Mobil */
  --pi-text-h3:          15px;
  --pi-text-h2:          18px;
  --pi-text-h1:          34px;   /* Seitentitel im Banner (mobil 28px) */

  /* Abstände (4er-Raster) */
  --pi-space-1: 4px;  --pi-space-2: 8px;  --pi-space-3: 12px;  --pi-space-4: 16px;
  --pi-space-5: 20px; --pi-space-6: 24px; --pi-space-8: 32px;  --pi-space-10: 40px;

  /* Radien */
  --pi-radius-sm:        8px;    /* kleine Buttons, Code-Kästchen */
  --pi-radius:           10px;   /* Buttons, Inputs */
  --pi-radius-lg:        16px;   /* Karten (mobil 14px) */
  --pi-radius-xl:        20px;   /* Banner, Dialog */
  --pi-radius-pill:      99px;   /* Chips */

  /* Schatten */
  --pi-shadow-dialog:    0 24px 60px rgba(0, 0, 0, .25);
  --pi-shadow-toast:     0 12px 30px rgba(0, 0, 0, .25);

  /* Größen */
  --pi-btn-h:            44px;   /* Desktop-Standard, auch Mindest-Touchfläche */
  --pi-btn-h-sm:         36px;   /* kleine Buttons in Listenzeilen (nur Desktop) */
  --pi-btn-h-mobile:     48px;
  --pi-sidebar-w:        248px;
}


```

</details>

### 2. Basis

Grundeinstellungen für die ganze Seite: Schrift, Überschriften, Links und der sichtbare Fokusrahmen für die Tastaturbedienung.

<details>
<summary>Code anzeigen</summary>

```css
/* --------------------------------------------------------------------------
   2. BASIS
   -------------------------------------------------------------------------- */
*, *::before, *::after { box-sizing: border-box; }

body {
  margin: 0;
  font-family: var(--pi-font);
  font-size: var(--pi-text-md);
  line-height: 1.5;
  color: var(--pi-ink);
  background: var(--pi-bg);
}

h1, h2, h3 { margin: 0; font-weight: 700; line-height: 1.2; }
h1 { font-size: var(--pi-text-h1); letter-spacing: -0.02em; }
h2 { font-size: var(--pi-text-h2); }
h3 { font-size: var(--pi-text-h3); }

a { color: var(--pi-pink-text); font-weight: 600; }
a:hover { color: var(--pi-pink-dark); }

/* Sichtbarer Fokus für Tastatur-Nutzer:innen (WCAG 2.4.7) */
:focus-visible {
  outline: 3px solid var(--pi-pink);
  outline-offset: 2px;
  border-radius: 4px;
}

.pi-eyebrow {               /* kleine Überschrift über Titeln, z. B. "DEIN FORTSCHRITT" */
  margin: 0;
  font-size: var(--pi-text-xs);
  font-weight: 700;
  letter-spacing: .08em;
  text-transform: uppercase;
  color: var(--pi-pink-dark);
}
.pi-muted { color: var(--pi-muted); }

.pi-sr-only {               /* nur für Screenreader sichtbar */
  position: absolute; width: 1px; height: 1px; overflow: hidden;
  clip: rect(0 0 0 0); white-space: nowrap;
}


```

</details>

### 3. Layout

Seitenaufbau: Sidebar, Kopfzeile, Inhalt, Footer und Banner. Auf schmalen Bildschirmen (bis 700px) wird die Sidebar ausgeblendet, dafür gibt es die Bottom-Navigation.

<details>
<summary>Code anzeigen</summary>

```css
/* --------------------------------------------------------------------------
   3. LAYOUT
   <div class="pi-app">
     <nav class="pi-sidebar">…</nav>
     <div class="pi-main">
       <header class="pi-topbar">…</header>
       <main class="pi-content">…</main>
       <footer class="pi-footer">…</footer>
     </div>
   </div>
   -------------------------------------------------------------------------- */
.pi-app {
  display: flex;
  height: 100vh;
  overflow: hidden;
  background: var(--pi-bg);
}

.pi-sidebar {
  flex: 0 0 var(--pi-sidebar-w);
  height: 100vh;
  overflow-y: auto;
  padding: var(--pi-space-6) var(--pi-space-4);
  background: var(--pi-surface-muted);
  border-right: 1px solid #E1E4E8;
  display: flex;
  flex-direction: column;
  gap: var(--pi-space-6);
}

.pi-nav-group-label {
  margin: 0 0 6px 12px;
  font-size: var(--pi-text-xs);
  font-weight: 700;
  letter-spacing: .08em;
  color: var(--pi-muted);
}

.pi-nav-link {
  display: flex;
  align-items: center;
  gap: 12px;
  height: 44px;
  padding: 0 12px;
  border-radius: var(--pi-radius);
  color: var(--pi-ink);
  font-size: var(--pi-text-md);
  font-weight: 500;
  text-decoration: none;
}
.pi-nav-link:hover { background: var(--pi-surface-sunken); color: var(--pi-ink); }
.pi-nav-link[aria-current="page"] {
  background: var(--pi-green);
  color: var(--pi-green-ink);
  font-weight: 700;
}

.pi-main {
  flex: 1;
  min-width: 0;
  height: 100vh;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
}

.pi-topbar {
  position: sticky;
  top: 0;
  z-index: 5;
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: var(--pi-space-4);
  padding: var(--pi-space-4) var(--pi-space-10);
  background: var(--pi-topbar);
  border-bottom: 1px solid var(--pi-topbar-border);
}

.pi-content {
  flex: 1;
  padding: var(--pi-space-8) var(--pi-space-10);
  display: flex;
  flex-direction: column;
  gap: 22px;
}

.pi-footer {
  display: flex;
  justify-content: center;
  gap: 18px;
  padding: var(--pi-space-4);
  font-size: 12px;
}
.pi-footer a { color: var(--pi-muted-2); font-weight: 500; }

/* Seiten-Banner mit Planet (SVG-Planet aus dem Prototyp als Kind einfügen) */
.pi-banner {
  position: relative;
  isolation: isolate;
  overflow: hidden;
  padding: 30px 32px;
  border-radius: var(--pi-radius-xl);
  background: var(--pi-surface-sunken);
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  gap: var(--pi-space-6);
}
.pi-banner__planet { position: absolute; right: -40px; top: -30px; z-index: -1; }

/* Mobil: Bottom-Navigation */
.pi-bottom-nav {
  position: fixed;
  left: 0; right: 0; bottom: 0;
  display: grid;
  grid-auto-flow: column;
  grid-auto-columns: minmax(0, 1fr);
  padding: 6px 8px 10px;
  background: var(--pi-surface-muted);
  border-top: 1px solid #E1E4E8;
}
.pi-bottom-nav a {
  display: flex; flex-direction: column; align-items: center; gap: 2px;
  min-height: 48px; padding-top: 4px;
  font-size: var(--pi-text-xs); font-weight: 600; color: var(--pi-ink); text-decoration: none;
}
.pi-bottom-nav a[aria-current="page"] .pi-bottom-nav__icon {
  background: var(--pi-green); color: var(--pi-green-ink);
}
.pi-bottom-nav__icon { padding: 4px 16px; border-radius: var(--pi-radius-pill); }

@media (max-width: 700px) {
  .pi-app { display: block; height: auto; overflow: visible; }
  .pi-sidebar { display: none; }
  .pi-main { height: auto; overflow: visible; padding-bottom: 84px; }
  .pi-topbar { padding: var(--pi-space-3) var(--pi-space-4); }
  .pi-content { padding: var(--pi-space-5) var(--pi-space-4); gap: 14px; }
  h1 { font-size: 28px; }
  body { font-size: var(--pi-text-lg); }
}


```

</details>

### 4. Buttons

Primär für die Hauptaktion, Sekundär für Nebenaktionen, Danger zum Löschen. Dazu kleine Buttons und Icon-Buttons.

<details>
<summary>Code anzeigen</summary>

```css
/* --------------------------------------------------------------------------
   4. BUTTONS
   Primär = Hauptaktion (max. 1 pro Bereich), Sekundär = Nebenaktion,
   Löschen = zerstörende Aktion (immer mit Sicherheitsabfrage).
   <button class="pi-btn pi-btn--primary">Speichern</button>
   <button class="pi-btn pi-btn--secondary">Abbrechen</button>
   <button class="pi-btn pi-btn--danger">Konto löschen</button>
   <button class="pi-btn pi-btn--primary pi-btn--sm">Eintragen</button>
   <button class="pi-icon-btn" aria-label="Schließen">…svg…</button>
   -------------------------------------------------------------------------- */
.pi-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  height: var(--pi-btn-h);
  padding: 0 18px;
  border: 0;
  border-radius: var(--pi-radius);
  font: inherit;
  font-size: var(--pi-text-md);
  font-weight: 700;
  line-height: 1;
  text-decoration: none;
  white-space: nowrap;
  cursor: pointer;
}
.pi-btn svg { width: 16px; height: 16px; flex: none; }

.pi-btn--primary   { background: var(--pi-green); color: var(--pi-green-ink); }
.pi-btn--primary:hover { background: #6AA600; color: var(--pi-green-ink); }

.pi-btn--secondary {
  background: var(--pi-surface);
  color: var(--pi-ink);
  border: 1.5px solid var(--pi-ink);
  font-weight: 600;
}
.pi-btn--secondary:hover { background: var(--pi-surface-muted); color: var(--pi-ink); }

.pi-btn--danger    { background: var(--pi-pink-text); color: #FFFFFF; }
.pi-btn--danger:hover { background: var(--pi-pink-dark); color: #FFFFFF; }

.pi-btn--sm   { height: var(--pi-btn-h-sm); padding: 0 12px; border-radius: var(--pi-radius-sm); font-size: var(--pi-text-sm); }
.pi-btn--block { width: 100%; }

/* "Hinzufügen"-Kachel mit gestricheltem Rand (Modulplaner) */
.pi-btn--add {
  background: #FAFCF6;
  color: var(--pi-ink);
  border: 1.5px dashed #8FA77A;
  font-weight: 600;
}

.pi-btn:disabled, .pi-btn[aria-disabled="true"] { opacity: .5; cursor: not-allowed; }

/* Reiner Icon-Button (immer aria-label setzen!) */
.pi-icon-btn {
  width: 44px; height: 44px;
  display: inline-flex; align-items: center; justify-content: center;
  border: 1px solid var(--pi-border-strong);
  border-radius: var(--pi-radius);
  background: var(--pi-surface);
  color: var(--pi-ink);
  cursor: pointer;
}
.pi-icon-btn--ghost { border-color: transparent; background: transparent; }

@media (max-width: 700px) {
  .pi-btn { height: var(--pi-btn-h-mobile); font-size: var(--pi-text-lg); }
  .pi-btn--sm { height: 44px; border-radius: var(--pi-radius); font-size: var(--pi-text-md); }
}


```

</details>

### 5. Karten, Listen, Tabellen

Bausteine für Inhalte: Karten, Kennzahl-Kacheln, Listen, Tabellen, Modul-Kürzel und Fortschrittsbalken.

<details>
<summary>Code anzeigen</summary>

```css
/* --------------------------------------------------------------------------
   5. KARTEN, LISTEN, TABELLEN
   -------------------------------------------------------------------------- */
.pi-card {
  padding: var(--pi-space-6);
  border-radius: var(--pi-radius-lg);
  background: var(--pi-surface);
  border: 1px solid var(--pi-border);
  display: flex;
  flex-direction: column;
  gap: 14px;
}
.pi-card--highlight { border: 2px solid var(--pi-green); }   /* z. B. "Dein Status" */
.pi-card--muted     { background: var(--pi-surface-muted); border-color: transparent; }

/* Kennzahl-/Highlight-Kachel */
.pi-stat {
  padding: var(--pi-space-4);
  border-radius: 14px;
  background: var(--pi-success-bg);
  display: flex; flex-direction: column; gap: 8px;
}
.pi-stat__value { margin: 0; font-size: 22px; font-weight: 700; line-height: 1.1; }
.pi-stat__label { margin: 0; font-size: var(--pi-text-sm); font-weight: 700; }
.pi-stat__hint  { margin: 0; font-size: 12px; color: var(--pi-ink); }
.pi-stat--tone-2 { background: #E2EFCC; }
.pi-stat--tone-3 { background: #D3EAAE; }
.pi-stat--tone-4 { background: #C5E19A; }
.pi-stat--tone-5 { background: #B8DA86; }

@media (max-width: 700px) {
  .pi-card { padding: 18px var(--pi-space-4); border-radius: 14px; }
}

/* Liste mit Trennlinien (Module, Termine …) */
.pi-list { margin: 0; padding: 0; list-style: none; }
.pi-list > li {
  display: flex;
  align-items: center;
  gap: var(--pi-space-3);
  padding: var(--pi-space-3) 0;
  border-top: 1px solid var(--pi-divider);
}

/* Tabelle */
.pi-table { width: 100%; border-collapse: collapse; font-size: var(--pi-text-md); }
.pi-table th {
  padding: 0 0 8px;
  text-align: left;
  font-size: var(--pi-text-xs);
  font-weight: 700;
  letter-spacing: .06em;
  text-transform: uppercase;
  color: var(--pi-muted);
}
.pi-table td { padding: var(--pi-space-3) 0; border-top: 1px solid var(--pi-divider); vertical-align: middle; }

/* Modul-Kürzel-Kästchen (Farbe über .pi-mod--M01 … unten) */
.pi-mod-code {
  display: inline-flex; align-items: center; justify-content: center;
  min-width: 44px; height: 30px; padding: 0 8px;
  border-radius: var(--pi-radius-sm);
  font-size: var(--pi-text-xs); font-weight: 700;
  color: #1F1F1F;
}

/* Fortschrittsbalken */
.pi-progress { height: 8px; border-radius: var(--pi-radius-pill); background: var(--pi-chart-track); overflow: hidden; }
.pi-progress__bar { height: 100%; border-radius: inherit; background: var(--pi-green); }


```

</details>

### 6. Formulare

Eingabefelder, Dropdowns, Suchfeld und Fehlermeldungen.

<details>
<summary>Code anzeigen</summary>

```css
/* --------------------------------------------------------------------------
   6. FORMULARE
   <label class="pi-field">E-Mail
     <input class="pi-input" type="email">
   </label>
   <p class="pi-field-error" role="alert">Fehler: …</p>
   -------------------------------------------------------------------------- */
.pi-field {
  display: flex;
  flex-direction: column;
  gap: 6px;
  font-size: var(--pi-text-sm);
  font-weight: 600;
  color: var(--pi-muted-2);
}

.pi-input, .pi-select, .pi-textarea {
  height: var(--pi-btn-h);
  padding: 0 12px;
  border: 2px solid var(--pi-border-strong);
  border-radius: var(--pi-radius);
  background: var(--pi-surface-muted);
  font: inherit;
  font-size: var(--pi-text-md);
  font-weight: 400;
  color: var(--pi-ink);
}
.pi-textarea { height: auto; min-height: 96px; padding: 10px 12px; }
.pi-input::placeholder { color: var(--pi-placeholder); }
.pi-input:focus, .pi-select:focus, .pi-textarea:focus { border-color: var(--pi-green-text); outline: none; box-shadow: 0 0 0 3px var(--pi-success-bg); }
.pi-input[aria-invalid="true"] { border-color: var(--pi-pink-dark); }

/* Grünes Filter-Dropdown (z. B. "Anzeigen", "Zeitraum") */
.pi-select--filter {
  border: 0;
  background: var(--pi-green);
  color: var(--pi-green-ink);
  font-weight: 700;
  cursor: pointer;
}

/* Suchfeld mit Lupe: Icon absolut links, Input mit Platz */
.pi-search { position: relative; }
.pi-search svg { position: absolute; left: 14px; top: 50%; transform: translateY(-50%); color: var(--pi-muted); }
.pi-search .pi-input { width: 100%; padding-left: 42px; }

.pi-field-error {
  margin: 0;
  font-size: var(--pi-text-sm);
  font-weight: 600;
  color: var(--pi-pink-dark);
}

@media (max-width: 700px) {
  .pi-input, .pi-select { height: var(--pi-btn-h-mobile); font-size: var(--pi-text-lg); }
}


```

</details>

### 7. Status-Chips und Meldungen

Kleine Status-Labels (Chips) und größere Hinweise im Inhalt (Alerts).

<details>
<summary>Code anzeigen</summary>

```css
/* --------------------------------------------------------------------------
   7. STATUS-CHIPS & MELDUNGEN
   Regel: Farbe NIE allein – immer Icon + Text.
   <span class="pi-chip pi-chip--success"><svg…/>Bestanden</span>
   -------------------------------------------------------------------------- */
.pi-chip {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 4px 10px;
  border-radius: var(--pi-radius-pill);
  font-size: 12px;
  font-weight: 600;
  line-height: 1.2;
  white-space: nowrap;
}
.pi-chip svg { width: 12px; height: 12px; flex: none; }

.pi-chip--success { background: var(--pi-success-bg); color: var(--pi-success-fg); } /* Bestanden · Bestätigt · Aktuell */
.pi-chip--info    { background: var(--pi-info-bg);    color: var(--pi-info-fg); }    /* Geplant · Noch x Versuche */
.pi-chip--neutral { background: var(--pi-neutral-bg); color: var(--pi-neutral-fg); } /* Offen · Abgeschlossen · vorbei */
.pi-chip--error   { background: var(--pi-error-bg);   color: var(--pi-error-fg); }   /* Nicht bestanden · Entfällt */
.pi-chip--warning { background: var(--pi-warning-bg); color: var(--pi-warning-fg); } /* Letzter Versuch · Frist · > 30 ECTS */

/* Meldung im Inhalt (Banner-Meldung) */
.pi-alert {
  margin: 0;
  display: flex;
  align-items: flex-start;
  gap: 8px;
  padding: 10px 14px;
  border-radius: var(--pi-radius-sm);
  font-size: var(--pi-text-sm);
  line-height: 1.4;
}
.pi-alert svg { flex: none; width: 16px; height: 16px; margin-top: 1px; }
.pi-alert--warning { background: var(--pi-warning-bg); color: var(--pi-warning-fg); }
.pi-alert--error   { background: var(--pi-error-bg);   color: var(--pi-error-fg); }
.pi-alert--info    { background: var(--pi-info-bg);    color: var(--pi-info-fg); }
.pi-alert--success { background: var(--pi-success-bg); color: var(--pi-success-fg); }


```

</details>

### 8. Dialog und Toast

Pop-up für Sicherheitsabfragen und kurze Rückmeldung wie „Gespeichert.“

<details>
<summary>Code anzeigen</summary>

```css
/* --------------------------------------------------------------------------
   8. DIALOG (Sicherheitsabfrage, Pop-up) & TOAST
   <div class="pi-overlay">
     <div class="pi-dialog" role="dialog" aria-modal="true" aria-labelledby="t">
       <h2 id="t">Konto wirklich löschen?</h2>
       <p>…</p>
       <div class="pi-dialog__actions">
         <button class="pi-btn pi-btn--secondary">Abbrechen</button>
         <button class="pi-btn pi-btn--danger">Endgültig löschen</button>
       </div>
     </div>
   </div>
   <div class="pi-toast" role="status"><svg…/>Gespeichert.</div>
   -------------------------------------------------------------------------- */
.pi-overlay {
  position: fixed;
  inset: 0;
  z-index: 40;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: var(--pi-space-6);
  background: rgba(30, 35, 40, .45);
}
.pi-dialog {
  width: 520px;
  max-width: 100%;
  padding: 26px;
  border-radius: 18px;
  background: var(--pi-surface);
  box-shadow: var(--pi-shadow-dialog);
  display: flex;
  flex-direction: column;
  gap: var(--pi-space-4);
}
.pi-dialog__actions { display: flex; justify-content: flex-end; gap: 10px; flex-wrap: wrap; }

.pi-toast {
  position: fixed;
  right: var(--pi-space-6);
  bottom: var(--pi-space-6);
  z-index: 41;
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 14px 18px;
  border-radius: 12px;
  background: var(--pi-ink);
  color: #FFFFFF;
  font-size: var(--pi-text-md);
  font-weight: 500;
  box-shadow: var(--pi-shadow-toast);
}
.pi-toast svg { color: #9FDB3A; flex: none; }

@media (max-width: 700px) {
  .pi-overlay { align-items: flex-end; padding: 0; }
  .pi-dialog { width: 100%; border-radius: 20px 20px 0 0; padding: 18px 16px 24px; }
  .pi-dialog__actions .pi-btn { flex: 1; }
  .pi-toast { left: 16px; right: 16px; bottom: 88px; }
}


```

</details>

### 9. Modulfarben

Eine feste Pastellfarbe pro Modul (M01 bis M14), dazu eine hellere Tönung für Flächen.

<details>
<summary>Code anzeigen</summary>

```css
/* --------------------------------------------------------------------------
   9. MODULFARBEN (Pastell, Text immer #1F1F1F)
   <span class="pi-mod-code pi-mod--M05">M05</span>
   Helle Variante für Flächen: .pi-mod-tint--M05
   -------------------------------------------------------------------------- */
:root {
  --pi-mod-M01: #E2A3C1;  /* Prism Pink */
  --pi-mod-M02: #DC8FB3;  /* Mauvelous */
  --pi-mod-M03: #F5EBA8;  /* Butter */
  --pi-mod-M04: #CFE57E;  /* Sharp Green */
  --pi-mod-M05: #CED6B4;  /* Seafoam Green */
  --pi-mod-M06: #B1E4E3;  /* Aqua */
  --pi-mod-M07: #BBD8E8;  /* Spun Sugar */
  --pi-mod-M08: #C9B4DA;  /* Taffy */
  --pi-mod-M09: #C39BC9;  /* Orchid */
  --pi-mod-M10: #D7B2DC;  /* Orchid Bouquet */
  --pi-mod-M11: #C4E2DC;  /* Moonlight Jade */
  --pi-mod-M12: #F1ECCD;  /* Lemon Icing */
  --pi-mod-M13: #E8C6D6;  /* Rosé */
  --pi-mod-M14: #DCD3EA;  /* Flieder */
}
.pi-mod--M01 { background: var(--pi-mod-M01); } .pi-mod--M02 { background: var(--pi-mod-M02); }
.pi-mod--M03 { background: var(--pi-mod-M03); } .pi-mod--M04 { background: var(--pi-mod-M04); }
.pi-mod--M05 { background: var(--pi-mod-M05); } .pi-mod--M06 { background: var(--pi-mod-M06); }
.pi-mod--M07 { background: var(--pi-mod-M07); } .pi-mod--M08 { background: var(--pi-mod-M08); }
.pi-mod--M09 { background: var(--pi-mod-M09); } .pi-mod--M10 { background: var(--pi-mod-M10); }
.pi-mod--M11 { background: var(--pi-mod-M11); } .pi-mod--M12 { background: var(--pi-mod-M12); }
.pi-mod--M13 { background: var(--pi-mod-M13); } .pi-mod--M14 { background: var(--pi-mod-M14); }

/* Helle Tönung (55 % weiß) für Karten-Hintergründe, z. B. im Modulplaner */
[class*="pi-mod-tint--"] { background: color-mix(in srgb, var(--pi-mod) 45%, #FFFFFF); }
.pi-mod-tint--M01 { --pi-mod: var(--pi-mod-M01); } .pi-mod-tint--M02 { --pi-mod: var(--pi-mod-M02); }
.pi-mod-tint--M03 { --pi-mod: var(--pi-mod-M03); } .pi-mod-tint--M04 { --pi-mod: var(--pi-mod-M04); }
.pi-mod-tint--M05 { --pi-mod: var(--pi-mod-M05); } .pi-mod-tint--M06 { --pi-mod: var(--pi-mod-M06); }
.pi-mod-tint--M07 { --pi-mod: var(--pi-mod-M07); } .pi-mod-tint--M08 { --pi-mod: var(--pi-mod-M08); }
.pi-mod-tint--M09 { --pi-mod: var(--pi-mod-M09); } .pi-mod-tint--M10 { --pi-mod: var(--pi-mod-M10); }
.pi-mod-tint--M11 { --pi-mod: var(--pi-mod-M11); } .pi-mod-tint--M12 { --pi-mod: var(--pi-mod-M12); }
.pi-mod-tint--M13 { --pi-mod: var(--pi-mod-M13); } .pi-mod-tint--M14 { --pi-mod: var(--pi-mod-M14); }


```

</details>

### 10. Hilfsklassen

Kleine Helfer zum Anordnen: untereinander, nebeneinander oder im Raster.

<details>
<summary>Code anzeigen</summary>

```css
/* --------------------------------------------------------------------------
   10. HILFSKLASSEN
   -------------------------------------------------------------------------- */
.pi-stack   { display: flex; flex-direction: column; gap: var(--pi-space-3); }
.pi-row     { display: flex; align-items: center; gap: var(--pi-space-3); flex-wrap: wrap; }
.pi-between { display: flex; align-items: center; justify-content: space-between; gap: var(--pi-space-3); }
.pi-grid-2  { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 20px; }
.pi-grid-3  { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 20px; }
.pi-grid-5  { display: grid; grid-template-columns: repeat(5, minmax(0, 1fr)); gap: 12px; }

@media (max-width: 700px) {
  .pi-grid-2, .pi-grid-3 { grid-template-columns: 1fr; }
  .pi-grid-5 { grid-template-columns: repeat(2, minmax(0, 1fr)); }
}

@media (prefers-reduced-motion: reduce) {
  * { animation: none !important; transition: none !important; }
}
```

</details>
