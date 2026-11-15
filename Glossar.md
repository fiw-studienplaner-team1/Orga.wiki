Damit alle dieselben Wörter benutzen, im Gespräch und im Code.

> Stand: 22.10.2026 · Begriffe im Code beginnen immer **klein**, Folgewörter werden großgeschrieben (camelCase), z. B. `moduleProgress`.

## Projekt und Ansichten

| Begriff | Bedeutung | Im Code (Englisch) |
|---|---|---|
| Studienplaner | Name unseres **Projekts**, also der ganzen Anwendung | `studyPlanner` |
| Team 1 | Unser **Teamname** | – |
| Modulplaner | Die Ansicht, in der man Module per **Drag-and-Drop** in Semester einplant | `modulePlanner` |
| Modulplan | Die Module, die eine Person pro Semester einplant (das Ergebnis im Modulplaner) | `modulePlan` |
| Modulübersicht | Alle FIW-Module als **Kacheln mit Filter** | `moduleOverview` |
| Moduldetailansicht *(Arbeitstitel)* | Konkrete Infos zu **einem** Modul | `moduleDetail` |
| Stundenplan | Ansicht mit den **konkreten Zeiten** der Module | `timetable` |
| Kalender | Wie der Stundenplan, aber über einen **Zeitraum**, mit Terminen aus dem akademischen Kalender und eigenen Terminen | `calendar` |

## Studium und Regeln

| Begriff | Bedeutung | Im Code (Englisch) |
|---|---|---|
| Modul | Eine Lehrveranstaltung aus der StuPO, z. B. Programmierung 1 | `studyModule` |
| Modulhandbuch | Beschreibung aller Module, **ändert sich jedes Semester** | `moduleHandbook` |
| StuPO | Studien- und Prüfungsordnung, legt Module und Regeln fest | `studyRegulation` |
| RStPO | Rahmenstudien- und Prüfungsordnung, regelt u. a., bis wann man die **ersten 3 Semester** erledigt haben muss | `frameworkRegulation` |
| ECTS | Leistungspunkte, die man für ein bestandenes Modul bekommt | `ects` |
| SWS | Semesterwochenstunden, Aufwand pro Woche | `weeklyHours` |
| Fachsemester | Semester, in dem sich eine Person in diesem Studium befindet | `semester` |
| Jahrgang | Alle, die im selben Semester angefangen haben | `cohort` |
| Fortschritt | Status pro Modul: belegt, nicht bestanden, bestanden mit Note | `moduleProgress` |
| EV | **Empfohlene Voraussetzung**: Modul, das man vorher belegt haben sollte | `recommendedPrerequisite` |
| NV | **Notwendige Voraussetzung**: Modul, das man vorher bestanden haben muss | `requiredPrerequisite` |
| AWE | Allgemeinwissenschaftliches Ergänzungsfach | `generalElective` |
| Wahlpflichtmodul | Modul, das man aus einer Auswahl wählen muss | `electiveModule` |
| Rolle | Studierende, Lehrende oder Admin | `role` |
| Zulassung Bachelorarbeit | Ab 151 ECTS, bis zu 10 ECTS dürfen fehlen | `thesisEligibility` |


## Wie wir im Team sprechen

| Statt … | … sagen wir | Bedeutung |
|---|---|---|
| ~~Board~~ | **Projekt** | das GitHub-Projekt als Ganzes |
| ~~Board~~ | **Backlog** | die Liste aller User Stories |
| ~~Board~~ | **Backlog-Board** | die Spaltenansicht auf GitHub (Backlog → Done) |
| ~~Board~~ | **Miro-Board** | unser Miro für Retro, Planning usw. |

**„Board“ allein benutzen wir nicht mehr**, weil sonst niemand weiß, welches gemeint ist.


## Die Haupttabelle - Beispiel 

- Java: camelCase für Felder, PascalCase für Klassen
- JSON/API: camelCase, Sprache der Bezeichner: Englisch 
- Datenbank: snake_case
- Wo Fachbegriffe und Code-Namen voneinander abweichen, steht das in der Tabelle.

| Fachbegriff (DE) | Beschreibung | Im Code (Englisch) | Typ | DB-Spalte | Entity (Java) | DTO / JSON-Feld | FE-Variable | Beispiel |
|---|---|---|---|---|---|---|---|---|
| Modul | Eine Lehrveranstaltung aus der StuPO | `studyModule` | – | – | – | – | – | Programmierung 1 |
| Modul-ID | Eindeutige ID eines Moduls | `id` | Long | `id` | `id` | `id` | `module.id` | `12` |
| Modulhandbuch | Beschreibung aller Module, **ändert sich jedes Semester** | `moduleHandbook` | – | – | – | – | – | – |
| StuPO | Studien- und Prüfungsordnung, legt Module und Regeln fest | `studyRegulation` | – | – | – | – | – | – |
| RStPO | Rahmenstudien- und Prüfungsordnung, regelt u. a., bis wann man die **ersten 3 Semester** erledigt haben muss | `frameworkRegulation` | – | – | – | – | – | – |
| ECTS | Leistungspunkte, die man für ein bestandenes Modul bekommt | `ects` | Integer | `ects` | `ects` | `ects` | `module.ects` | `5` |
| SWS | Semesterwochenstunden, Aufwand pro Woche | `weeklyHours` | – | – | – | – | – | – |
| Fachsemester | Semester, in dem sich eine Person in diesem Studium befindet | `semester` | – | – | – | – | – | – |
| Jahrgang | Alle, die im selben Semester angefangen haben | `cohort` | – | – | – | – | – | – |
| Fortschritt | Status pro Modul: belegt, nicht bestanden, bestanden mit Note | `moduleProgress` | – | – | – | – | – | – |
| EV | **Empfohlene Voraussetzung**: Modul, das man vorher belegt haben sollte | `recommendedPrerequisite` | – | – | – | – | – | – |
| NV | **Notwendige Voraussetzung**: Modul, das man vorher bestanden haben muss | `requiredPrerequisite` | – | – | – | – | – | – |
| AWE | Allgemeinwissenschaftliches Ergänzungsfach | `generalElective` | – | – | – | – | – | – |
| Wahlpflichtmodul | Modul, das man aus einer Auswahl wählen muss | `electiveModule` | – | – | – | – | – | – |
| Rolle | Studierende, Lehrende oder Admin | `role` | – | – | – | – | – | – |
| Zulassung Bachelorarbeit | Ab 151 ECTS, bis zu 10 ECTS dürfen fehlen | `thesisEligibility` | – | – | – | – | – | – |

---
Siehe auch: [[Modulliste]] · [[Features]]