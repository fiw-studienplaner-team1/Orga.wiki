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


## Die Haupttabelle - Code und Kommunikation

- Java: camelCase für Felder, PascalCase für Klassen
- JSON/API: camelCase, Sprache der Bezeichner: Englisch 
- Datenbank: snake_case
- Wo Fachbegriffe und Code-Namen voneinander abweichen, steht das in der Tabelle.

> Der Name in der Spalte „Im Code (Englisch)“ gilt gleich in Entity, DTO/JSON und Frontend. Nur die DB-Spalte kann abweichen (`snake_case`).


**Legende:** ✅ passt zum Backend-Code · ⚠️ unklar oder Konflikt, im Team klären · ⏳ im Backend-Code noch nicht vorhanden (Frontend habe ich nicht gesehen)

| Fachbegriff (DE) | Bedeutung | Im Code (Englisch) | Typ | DB-Spalte | Beispiel | Status |
|---|---|---|---|---|---|---|
| AWE | Allgemeinwissenschaftliches Ergänzungsfach | `generalElective` | – | – | – | ⏳ |
| ECTS | Leistungspunkte, die man für ein bestandenes Modul bekommt | `ects` | Integer | `ects` | `5` | ✅ |
| EV | **Empfohlene Voraussetzung**: Modul, das man vorher belegt haben sollte | `recommendedPrerequisite` | – | – | – | ⏳ |
| Fachsemester | Semester, in dem sich eine Person in diesem Studium befindet | `semester` | – | – | – | ⚠️ Name kollidiert mit `semester` am Modul (siehe Regelsemester) |
| Fortschritt | Status pro Modul: belegt, nicht bestanden, bestanden mit Note | `moduleProgress` | – | – | – | ⏳ |
| Jahrgang | Alle, die im selben Semester angefangen haben | `cohort` | – | – | – | ⏳ |
| Kalender | Wie der Stundenplan, aber über einen **Zeitraum**, mit Terminen aus dem akademischen Kalender und eigenen Terminen | `calendar` | – | – | – | ⏳ |
| Modul | Eine Lehrveranstaltung aus der StuPO | `studyModule` | Entity | `modules` (Tabelle) | Programmierung 1 | ✅ |
| Modul-ID | Eindeutige ID eines Moduls | `id` | String | `id` | – | ⚠️ Beispiel offen (vermutlich StuPO-Kürzel wie `B31`, bitte in der DB prüfen) |
| Moduldetailansicht *(Arbeitstitel)* | Konkrete Infos zu **einem** Modul | `moduleDetail` | – | – | – | ⚠️ Name noch Arbeitstitel |
| Modulhandbuch | Beschreibung aller Module, **ändert sich jedes Semester** | `moduleHandbook` | – | – | – | ⏳ |
| Modulname | Name eines Moduls (Pflichtfeld) | `name` | String | `name` | Programmierung 1 | ✅ |
| Modulplan | Die Module, die eine Person pro Semester einplant (das Ergebnis im Modulplaner) | `modulePlan` | – | – | – | ⏳ |
| Modulplaner | Die Ansicht, in der man Module per **Drag-and-Drop** in Semester einplant | `modulePlanner` | – | – | – | ⏳ |
| Modulübersicht | Alle FIW-Module als **Kacheln mit Filter** | `moduleOverview` | – | – | – | ⏳ |
| NV | **Notwendige Voraussetzung**: Modul, das man vorher bestanden haben muss | `requiredPrerequisite` | – | – | – | ⏳ |
| Regelsemester *(Vorschlag)* | Semester, in dem ein Modul laut StuPO vorgesehen ist | `semester` | Integer | `semester` | `3` | ⚠️ Bedeutung und Name im Team klären; DB erlaubt leer, DTO hat `int` (Risiko für `NullPointerException`) |
| Rolle | Studierende, Lehrende oder Admin | `role` | – | – | – | ⏳ |
| RStPO | Rahmenstudien- und Prüfungsordnung, regelt u. a., bis wann man die **ersten 3 Semester** erledigt haben muss | `frameworkRegulation` | – | – | – | ⏳ |
| Studienplaner | Name unseres **Projekts**, also der ganzen Anwendung | `studyPlanner` | – | – | – | ✅ (Package `studyPlanner`) |
| Stundenplan | Ansicht mit den **konkreten Zeiten** der Module | `timetable` | – | – | – | ⏳ |
| StuPO | Studien- und Prüfungsordnung, legt Module und Regeln fest | `studyRegulation` | – | – | – | ⏳ |
| SWS | Semesterwochenstunden, Aufwand pro Woche | `weeklyHours` | – | – | – | ⏳ |
| Wahlpflichtmodul | Modul, das man aus einer Auswahl wählen muss | `electiveModule` | – | – | – | ⏳ |
| Zulassung Bachelorarbeit | Ab 151 ECTS, bis zu 10 ECTS dürfen fehlen | `thesisEligibility` | – | – | – | ⏳ |
---
Siehe auch: [[Modulliste]] · [[Features]]