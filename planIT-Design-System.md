Diese Seite erklärt, welche CSS-Klasse für welches Element gedacht ist. Alle Stile stehen in **`planit.css`**. Kopiert die Klassen, nicht die Farben: Hex-Werte gehören nur in die Variablen.

> **Referenz:** Design-Prototyp „planIT – Design-Prototyp“ (Claude Design-Canvas). Basis ist Issue #86 (Design-Tokens, Statuscodes, WCAG AA).

> **So benutzt du diese Seite:** Jedes Element hat ein Bild, wie es aussieht, und darunter den Code. Bei jedem Code-Block oben rechts auf das Kopier-Symbol klicken und in euren Code einfügen. Voraussetzung ist, dass `planit.css` eingebunden ist (Abschnitt 1).

**Inhalt:** [1. Einbinden](#1-einbinden) · [2. Farben](#2-farben) · [3. Schrift](#3-schrift-und-abstände) · [4. Buttons](#4-buttons) · [5. Formulare](#5-formulare) · [6. Karten & Tabellen](#6-karten-listen-tabellen) · [7. Meldungen](#7-meldungen) · [8. Dialog](#8-dialog-und-sicherheitsabfrage) · [9. Grundlayout](#9-grundlayout) · [10. Banner](#10-seiten-banner-angular-komponente) · [11. Barrierefreiheit](#11-barrierefreiheit-backend28) · [Spickzettel](#kurz-spickzettel)

---

## 1. Einbinden

```html
<head>
  <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap">
  <link rel="stylesheet" href="planit.css">
</head>
```

Alle Klassen beginnen mit `pi-`, damit sie nicht mit anderen Bibliotheken kollidieren. Alle Variablen beginnen mit `--pi-`.

---

## 2. Farben

### Marke

![Markenfarben](images/colors-brand.png)

| Variable | Wert | Wofür |
|---|---|---|
| `--pi-green` | `#76B900` | HTW-Grün: Primär-Buttons, aktiver Menüpunkt, Filter-Dropdowns |
| `--pi-green-ink` | `#1F2A10` | Text **auf** Grün |
| `--pi-green-text` | `#3F6600` | Grüner Text auf Weiß |
| `--pi-pink` | `#E6007E` | Nur als **Akzent**: Planet im Banner, „Du bist hier“, Fokus-Rahmen |
| `--pi-pink-text` | `#B8006A` | Links, Löschen-Buttons |
| `--pi-pink-dark` | `#A3005E` | Fehlertext, Hover von Löschen |

### Flächen und Text

![Flächen- und Textfarben](images/colors-surface.png)

| Variable | Wert | Wofür |
|---|---|---|
| `--pi-bg` | `#F1F7E6` | Seitenhintergrund (hellgrün) |
| `--pi-topbar` | `#E2EFCC` | Kopfzeile |
| `--pi-surface` | `#FFFFFF` | Karten |
| `--pi-surface-muted` | `#F4F5F6` | Sidebar, Eingabefelder |
| `--pi-surface-sunken` | `#EEF0F2` | Seiten-Banner |
| `--pi-border` | `#E4E7E2` | Kartenrand |
| `--pi-ink` | `#2B2B2B` | Haupttext |
| `--pi-muted` | `#5A6169` | Nebentext |

### Status: immer mit Icon **und** Text

![Status-Chips](images/chips.png)

| Status | Klasse | Hintergrund / Text | Beispiele |
|---|---|---|---|
| Erfolg | `pi-chip--success` | `#EEF6E0` / `#3F6600` | Bestanden, Bestätigt, Aktuell |
| Info | `pi-chip--info` | `#E6F0FB` / `#1F4F8A` | Geplant, Noch 3 Versuche |
| Neutral | `pi-chip--neutral` | `#EEF0F2` / `#3E454C` | Offen, Abgeschlossen, vorbei |
| Fehler | `pi-chip--error` | `#FCE6F1` / `#A3005E` | Nicht bestanden, Entfällt |
| Warnung | `pi-chip--warning` | `#FFF1DC` / `#7A4300` | Letzter Versuch, Frist, > 30 ECTS |

### Modulfarben (Pastell, Text immer dunkel)

![Modulfarben M01 bis M14](images/colors-modules.png)

| Modul | Variable | Wert | | Modul | Variable | Wert |
|---|---|---|---|---|---|---|
| M01 | `--pi-mod-M01` | `#E2A3C1` | | M08 | `--pi-mod-M08` | `#C9B4DA` |
| M02 | `--pi-mod-M02` | `#DC8FB3` | | M09 | `--pi-mod-M09` | `#C39BC9` |
| M03 | `--pi-mod-M03` | `#F5EBA8` | | M10 | `--pi-mod-M10` | `#D7B2DC` |
| M04 | `--pi-mod-M04` | `#CFE57E` | | M11 | `--pi-mod-M11` | `#C4E2DC` |
| M05 | `--pi-mod-M05` | `#CED6B4` | | M12 | `--pi-mod-M12` | `#F1ECCD` |
| M06 | `--pi-mod-M06` | `#B1E4E3` | | M13 | `--pi-mod-M13` | `#E8C6D6` |
| M07 | `--pi-mod-M07` | `#BBD8E8` | | M14 | `--pi-mod-M14` | `#DCD3EA` |

### Diagramme

![Diagramm-Grüntöne](images/colors-chart.png)

Für Diagramme nutzen wir nur diese drei Grüntöne. Alle haben auf Weiß mindestens 3:1 Kontrast.

| Variable | Wert |
|---|---|
| `--pi-chart-1` | `#5C9A14` (hell) |
| `--pi-chart-2` | `#3F7A0A` (mittel) |
| `--pi-chart-3` | `#2F4D00` (dunkel) |
| `--pi-chart-track` | `#E1E4E8` (leere Spur) |

---

## 3. Schrift und Abstände

![Schriftgrößen](images/type.png)

| Element | Größe | Gewicht |
|---|---|---|
| Seitentitel `h1` | 34 px (mobil 28 px) | 700 |
| Kartenüberschrift `h2` | 18 px | 700 |
| Unterüberschrift `h3` | 15 px | 700 |
| Fließtext | 14 px (mobil 15 px) | 400 |
| Labels, Nebentext | 13 px | 600 |
| Chips, Eyebrow (`.pi-eyebrow`) | 11–12 px | 600–700 |

Schriftart ist **Inter**. Abstände folgen einem 4er-Raster (`--pi-space-1` = 4 px bis `--pi-space-10` = 40 px).

Radien: Buttons und Inputs `10px`, Karten `16px` (mobil `14px`), Banner `20px`, Chips rund (`99px`).

---

## 4. Buttons

![Buttons](images/buttons.png)

*Von links: Primär, Sekundär, Löschen, Klein, Hinzufügen, Icon-Button, deaktiviert*

| Button | Klasse | Aussehen | Wann |
|---|---|---|---|
| **Primär** | `pi-btn pi-btn--primary` | Grün, dunkle Schrift | Hauptaktion. **Max. 1 pro Bereich** (Speichern, Eintragen, Modulplaner öffnen) |
| **Sekundär** | `pi-btn pi-btn--secondary` | Weiß, 1,5 px dunkler Rand | Nebenaktion (Abbrechen, Alle einklappen) |
| **Löschen** | `pi-btn pi-btn--danger` | Dunkelpink, weiße Schrift | Zerstörende Aktion. **Immer mit Sicherheitsabfrage** |
| Klein | zusätzlich `pi-btn--sm` | 36 px hoch | Nur in Listenzeilen auf Desktop (z. B. „Eintragen“) |
| Volle Breite | zusätzlich `pi-btn--block` | 100 % breit | Mobil, Karten-Fußzeile |
| Hinzufügen | `pi-btn pi-btn--add` | Gestrichelter grüner Rand | „+ Modul hinzufügen“ im Modulplaner |
| Nur Icon | `pi-icon-btn` | 44 × 44 px | Schließen, Einklappen. **`aria-label` ist Pflicht** |

Höhen: Desktop 44 px, mobil automatisch 48 px. Kleine Buttons sind mobil 44 px hoch, so groß muss eine Touchfläche mindestens sein.

```html
<button class="pi-btn pi-btn--primary">Speichern</button>
<button class="pi-btn pi-btn--secondary">Abbrechen</button>
<button class="pi-btn pi-btn--danger">Konto löschen</button>

<button class="pi-btn pi-btn--primary pi-btn--sm">
  <svg aria-hidden="true" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linecap="round"><path d="M12 5v14M5 12h14"/></svg>
  Eintragen
</button>

<button class="pi-icon-btn" aria-label="Dialog schließen">
  <svg aria-hidden="true" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round"><path d="M18 6 6 18M6 6l12 12"/></svg>
</button>
```

Links sehen aus wie Links (`<a>`, pink, fett). Wenn ein Link wie ein Button aussehen soll, bekommt er dieselben Klassen: `<a class="pi-btn pi-btn--primary" href="…">`.

---

## 5. Formulare

![Formularfelder](images/forms.png)

*Textfeld, Feld mit Fehler, Dropdown, grünes Filter-Dropdown, Suchfeld*

| Element | Klasse |
|---|---|
| Label + Feld | `<label class="pi-field">` mit dem Feld darin |
| Textfeld | `pi-input` |
| Dropdown | `pi-select` |
| Grünes Filter-Dropdown | `pi-select pi-select--filter` (z. B. „Zeitraum“, „Anzeigen“) |
| Mehrzeilig | `pi-textarea` |
| Suchfeld mit Lupe | `<div class="pi-search">` + Icon + `pi-input` |
| Fehlermeldung | `<p class="pi-field-error" role="alert">` |

```html
<label class="pi-field">E-Mail
  <input class="pi-input" type="email" autocomplete="email" aria-invalid="true" aria-describedby="mail-err">
</label>
<p id="mail-err" class="pi-field-error" role="alert">Fehler: Bitte gib eine gültige E-Mail-Adresse ein.</p>

<label class="pi-field">Zeitraum
  <select class="pi-select pi-select--filter">
    <option>Alle Semester</option>
  </select>
</label>

<div class="pi-search">
  <svg aria-hidden="true" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><path d="M11 18a7 7 0 1 0 0-14 7 7 0 0 0 0 14zM20 20l-3.5-3.5"/></svg>
  <input class="pi-input" type="search" placeholder="Module durchsuchen …" aria-label="Module durchsuchen">
</div>
```

Regeln:
- Jedes Feld braucht ein sichtbares Label, ein Placeholder allein reicht nicht.
- Fehlertexte beginnen mit „Fehler:“ und sagen, was zu tun ist.

---

## 6. Karten, Listen, Tabellen

![Karten](images/cards.png)

*Links eine normale Karte mit Liste und Fortschritt, rechts eine hervorgehobene Karte*

| Element | Klasse | Wann |
|---|---|---|
| Karte | `pi-card` | Standard-Container für jeden Bereich |
| Hervorgehobene Karte | `pi-card pi-card--highlight` | Persönliches, z. B. „Dein Status“ (grüner Rand) |
| Graue Karte | `pi-card pi-card--muted` | Hintergrund-Infos, Diagramm-Flächen |
| Kennzahl-Kachel | `pi-stat` (+ `pi-stat--tone-2` … `-5`) | „Deine Highlights“, Töne abwechseln |
| Liste mit Trennlinien | `<ul class="pi-list">` | Module, Termine, Benutzer |
| Tabelle | `<table class="pi-table">` | Prüfungsversuche, Admin-Listen |
| Modul-Kürzel | `pi-mod-code pi-mod--M05` | Farbiges Kästchen mit „M05“ |
| Helle Modulfläche | `pi-mod-tint--M05` | Karten im Modulplaner |
| Fortschritt | `pi-progress` + `pi-progress__bar` | ECTS-Fortschritt |

**Kennzahl-Kacheln** (`pi-stat`):

![Kennzahl-Kacheln](images/stats.png)

**Tabelle** (`pi-table`):

![Tabelle](images/table.png)

```html
<section class="pi-card" aria-labelledby="akt">
  <div class="pi-between">
    <h2 id="akt">Aktuelles Semester</h2>
    <span class="pi-muted">WiSe 2026/27</span>
  </div>
  <ul class="pi-list">
    <li>
      <span class="pi-mod-code pi-mod--M05">M05</span>
      <span style="flex: 1">Web Engineering</span>
      <span class="pi-chip pi-chip--info">
        <svg aria-hidden="true" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M5 5h14a2 2 0 0 1 2 2v12a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V7a2 2 0 0 1 2-2zM16 3v4M8 3v4M3 11h18"/></svg>
        Geplant
      </span>
    </li>
  </ul>
</section>

<div class="pi-grid-5">
  <div class="pi-stat">
    <p class="pi-stat__value">1,0</p>
    <p class="pi-stat__label">Beste Note</p>
    <p class="pi-stat__hint">Mathematik</p>
  </div>
  <div class="pi-stat pi-stat--tone-3">…</div>
</div>

<table class="pi-table">
  <thead><tr><th>Modul</th><th>Status</th><th></th></tr></thead>
  <tbody>
    <tr>
      <td><span class="pi-mod-code pi-mod--M03">M03</span> Objektorientierte Programmierung</td>
      <td><span class="pi-chip pi-chip--warning"><svg aria-hidden="true">…</svg>Letzter Versuch</span></td>
      <td><button class="pi-btn pi-btn--primary pi-btn--sm">Eintragen</button></td>
    </tr>
  </tbody>
</table>

<div class="pi-progress" role="progressbar" aria-valuenow="108" aria-valuemin="0" aria-valuemax="180" aria-label="108 von 180 ECTS">
  <div class="pi-progress__bar" style="width: 60%"></div>
</div>
```

---

## 7. Meldungen

![Meldungen](images/alerts.png)

*Warnung, Fehler, Info, Erfolg*

| Meldung | Klasse | Wann |
|---|---|---|
| Status-Chip | `pi-chip pi-chip--success / --info / --neutral / --error / --warning` | Status eines Moduls, Angebots, Termins |
| Hinweis im Inhalt | `<p class="pi-alert pi-alert--warning" role="alert">` | z. B. „2 Voraussetzungen fehlen“ |
| Fehler im Inhalt | `pi-alert pi-alert--error` | Speichern fehlgeschlagen o. ä. |
| Toast | `<div class="pi-toast" role="status">` | Kurze Bestätigung nach einer Aktion, verschwindet nach ca. 3 s |

![Toast](images/toast.png)

```html
<p class="pi-alert pi-alert--warning" role="alert">
  <svg aria-hidden="true" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 9v4M12 17h.01M10.3 3.9 1.8 18a2 2 0 0 0 1.7 3h17a2 2 0 0 0 1.7-3L13.7 3.9a2 2 0 0 0-3.4 0z"/></svg>
  <span><strong>Mehr als 30 ECTS</strong> in diesem Semester.</span>
</p>

<div class="pi-toast" role="status">
  <svg aria-hidden="true" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M20 6 9 17l-5-5"/></svg>
  Plan gespeichert.
</div>
```

**Icons für Status**, damit alle dieselben nehmen:

| Status | Icon (SVG-Pfad, 24er Raster) |
|---|---|
| Bestanden / Bestätigt | Haken `M20 6 9 17l-5-5` |
| Geplant | Kalender `M5 5h14a2 2 0 0 1 2 2v12a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V7a2 2 0 0 1 2-2zM16 3v4M8 3v4M3 11h18` |
| Offen / Noch x Versuche | Uhr `M12 6v6l4 2M12 2a10 10 0 1 0 0 20 10 10 0 0 0 0-20z` |
| Nicht bestanden / Entfällt | Kreuz `M18 6 6 18M6 6l12 12` |
| Warnung / Frist | Dreieck `M12 9v4M12 17h.01M10.3 3.9 1.8 18a2 2 0 0 0 1.7 3h17a2 2 0 0 0 1.7-3L13.7 3.9a2 2 0 0 0-3.4 0z` |

---

## 8. Dialog und Sicherheitsabfrage

![Sicherheitsabfrage](images/dialog.png)

Auf Desktop erscheint der Dialog mittig, mobil kommt er automatisch von unten.

```html
<div class="pi-overlay">
  <div class="pi-dialog" role="dialog" aria-modal="true" aria-labelledby="del-t">
    <h2 id="del-t">Konto wirklich löschen?</h2>
    <p>Alle Pläne und Noten werden gelöscht. Das kann nicht rückgängig gemacht werden.</p>
    <div class="pi-dialog__actions">
      <button class="pi-btn pi-btn--secondary">Abbrechen</button>
      <button class="pi-btn pi-btn--danger">Endgültig löschen</button>
    </div>
  </div>
</div>
```

Regeln:
- **Abbrechen steht links, die Aktion rechts.**
- Der Button-Text sagt, was passiert („Endgültig löschen“, nicht „OK“).
- Mit Escape schließt sich der Dialog, und der Fokus springt danach zurück auf den Auslöser.

---

## 9. Grundlayout

![Grundlayout](images/layout.png)

*Sidebar links, grüne Kopfzeile oben, Inhalt mit Banner und Karten*

Jede eingeloggte Seite hat dasselbe Grundgerüst:

```html
<div class="pi-app">
  <nav class="pi-sidebar" aria-label="Hauptnavigation">
    <p class="pi-nav-group-label">STUDIUM</p>
    <a class="pi-nav-link" href="/uebersicht" aria-current="page">Übersicht</a>
    <a class="pi-nav-link" href="/modulplaner">Modulplaner</a>
  </nav>
  <div class="pi-main">
    <header class="pi-topbar">… Suche · Name · Abmelden …</header>
    <main class="pi-content">
      <div class="pi-banner">
        <div>
          <p class="pi-eyebrow">Dein Fortschritt</p>
          <h1>Studienstatistiken</h1>
        </div>
      </div>
      …
    </main>
    <footer class="pi-footer">
      <a href="/datenschutz">Datenschutz</a>
      <a href="/impressum">Impressum</a>
    </footer>
  </div>
</div>
```

- Unter 700 px Breite wird die Sidebar ausgeblendet. Stattdessen gibt es unten eine `pi-bottom-nav`.
- Der aktive Menüpunkt bekommt `aria-current="page"` und wird dadurch automatisch grün.
- Der Footer enthält **immer** einen Link „Datenschutz“ (backend#151).
- In der Angular-App ersetzt `<pi-page-banner>` den `pi-banner`-Block, siehe Abschnitt 10.

---

## 10. Seiten-Banner (Angular-Komponente)

![Seiten-Banner](images/banner.png)

*Drei Beispiele: mit Button, mit Filter, ohne Aktionen*

Der Banner oben auf jeder Seite ist **kein Bild**. Er ist HTML, und der Planet ist Inline-SVG. Für die Web-App gibt es dafür **eine** Komponente: `<pi-page-banner>`. Sie besteht aus den Dateien `page-banner.component.ts`, `.html` und `.scss`.

| Eingabe | Pflicht | Wofür | Beispiel |
|---|---|---|---|
| `title` | ja | Seitentitel, wird als `<h1>` ausgegeben (nur einer pro Seite) | „Hallo Lea!“, „Studienstatistiken“ |
| `eyebrow` | nein | Kleine pinke Überzeile | Datum, „Dein Fortschritt“ |
| `subtitle` | nein | Ein erklärender Satz unter dem Titel | „Hier ist dein Überblick für diese Woche.“ |
| `showPlanet` | nein | Planet ausblenden (Standard: `true`) | `[showPlanet]="false"` |
| *Inhalt dazwischen* | nein | Erscheint rechts: Buttons, Filter, Links, beliebig viele | `<button mat-flat-button>…</button>` |

```html
<!-- Startseite: Begrüßung mit einem Button -->
<pi-page-banner eyebrow="Donnerstag, 26. November"
                title="Hallo Lea!"
                subtitle="Hier ist dein Überblick für diese Woche.">
  <a mat-flat-button routerLink="/modulplaner">Semester planen</a>
</pi-page-banner>

<!-- Statistiken: mit grünem Filter -->
<pi-page-banner eyebrow="Dein Fortschritt" title="Studienstatistiken">
  <mat-form-field class="pi-filter">
    <mat-label>Zeitraum</mat-label>
    <mat-select value="alle"><mat-option value="alle">Alle Semester</mat-option></mat-select>
  </mat-form-field>
</pi-page-banner>

<!-- Mehrere Buttons -->
<pi-page-banner title="Modulplaner">
  <button mat-stroked-button>Alle einklappen</button>
  <button mat-flat-button>Speichern</button>
</pi-page-banner>

<!-- Ganz ohne Buttons -->
<pi-page-banner title="Alle Module" subtitle="Durchsuche den Modulkatalog." />
```

```ts
// In der Seiten-Komponente importieren
imports: [PageBannerComponent, MatButtonModule]
```

Regeln:
- **Ein Banner pro Seite**, immer ganz oben im Inhalt. Er enthält das einzige `<h1>` der Seite.
- **Höchstens ein grüner Primär-Button** im Banner. Weitere Aktionen sind sekundär (`mat-stroked-button`).
- **Mobil (< 700 px):** Die Buttons rutschen automatisch unter den Text und gehen über die volle Breite, der Planet wird kleiner.
- **Grünes Material-Design:** Damit Material-Buttons und -Selects planIT-grün werden, nutzt ihr die Klassen `pi-btn-primary` und `pi-filter` aus den Beispiel-Dateien `BEISPIEL-uebersicht.component.ts` und `BEISPIEL-statistiken.component.ts`.
- **Deutsches Datum:** Für ein Datum wie „Donnerstag, 26. November“ muss das Locale einmal in `app.config.ts` registriert werden (`registerLocaleData(localeDe)` und `LOCALE_ID` auf `'de-DE'`).
- Voraussetzung: Angular 17.1+ (Signal-Inputs, `@if`) und Angular Material 17+. Getestet ist die Komponente mit Angular 19.

Ohne Angular, zum Beispiel in einem statischen Prototyp, bekommt dieselbe Optik die CSS-Klasse `pi-banner` aus `planit.css`.

---

## 11. Barrierefreiheit (backend#28)

- **Kontrast:** Alle Textfarben-Kombinationen in `planit.css` erfüllen mindestens **4,5:1**. Bitte keine eigenen Farben dazuerfinden.
- **Nie nur Farbe:** Ein Status braucht immer Text und ein Icon. Ein Diagramm braucht immer eine Legende oder Zahlen.
- **Fokus:** `:focus-visible` zeigt einen pinken Rahmen. Bitte nicht mit `outline: none` entfernen.
- **Touchflächen:** Alles Klickbare ist mindestens 44 × 44 px groß.
- **Icons:** Dekorative SVGs bekommen `aria-hidden="true"`. Buttons, die nur ein Icon zeigen, bekommen ein `aria-label`.
- **Bewegung:** Bei `prefers-reduced-motion` sind Animationen aus.

---

## Kurz-Spickzettel

| Ich brauche … | Klasse |
|---|---|
| Hauptbutton | `pi-btn pi-btn--primary` |
| Abbrechen-Button | `pi-btn pi-btn--secondary` |
| Löschen-Button | `pi-btn pi-btn--danger` |
| Kleiner Button in Zeile | `pi-btn pi-btn--primary pi-btn--sm` |
| Icon-Button | `pi-icon-btn` + `aria-label` |
| Karte | `pi-card` |
| Status „Bestanden“ | `pi-chip pi-chip--success` |
| Status „Geplant“ | `pi-chip pi-chip--info` |
| Status „Offen“ | `pi-chip pi-chip--neutral` |
| Status „Nicht bestanden“ / „Entfällt“ | `pi-chip pi-chip--error` |
| Warnung | `pi-chip pi-chip--warning` / `pi-alert pi-alert--warning` |
| Eingabefeld | `pi-field` + `pi-input` |
| Grünes Filter-Dropdown | `pi-select pi-select--filter` |
| Modul-Kürzel M03 | `pi-mod-code pi-mod--M03` |
| Bestätigung nach Speichern | `pi-toast` |
| Sicherheitsabfrage | `pi-overlay` > `pi-dialog` |
| Seiten-Banner (Angular) | `<pi-page-banner title="…">` + Buttons dazwischen |
| Seiten-Banner (nur CSS) | `pi-banner` |