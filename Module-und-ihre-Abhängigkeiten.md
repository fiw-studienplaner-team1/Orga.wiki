# Modulvoraussetzungen
 
Auf dieser Seite steht im ersten Teil, was unsere StuPO zu den Voraussetzungen von Modulen sagt. Hier kann man nachlesen, welches Modul welche Voraussetzungen hat und welche Regeln für Bachelorarbeit und Kolloquium gelten. Im zweiten Teil steht, wie das im Backend umgesetzt ist.
 
Quelle: Studien- und Prüfungsordnung Informatik und Wirtschaft, Amtliches Mitteilungsblatt der HTW Berlin Nr. 08/24.
 
---
 
## Teil 1: Voraussetzungen laut StuPO
 
### Arten von Voraussetzungen
 
- **NV (notwendige Voraussetzung):** muss bestanden sein, bevor man das Modul belegt
- **EV (empfohlene Voraussetzung):** nur eine Empfehlung
- Eine Voraussetzung kann sein:
  - ein **Modul**, das bestanden sein muss
  - eine **Mindestanzahl an ECTS**
- Das Studium umfasst insgesamt **180 ECTS**.
 
### Bachelorarbeit (§ 12)
 
- Zugelassen wird, wer **mindestens 151 ECTS** bestanden hat.
- **Ausnahme:** Der Prüfungsausschuss *kann* auch zulassen, wenn noch **bis zu 10 ECTS** fehlen, also ab **141 ECTS**. Darauf gibt es keinen Anspruch.
- Anmeldeschluss ist das Ende der **Vorlesungszeit des 5. Studienplansemesters**.
- Die BA hat **12 ECTS** und eine Bearbeitungszeit von **18 Wochen**.
 
### Abschlusskolloquium (§ 13)
 
- Zugelassen wird, wer **177 ECTS inklusive bestandener BA** nachweisen kann.
- 180 − 177 = 3 ECTS: Das ist das Modul „Bachelorseminar und Abschlusskolloquium“ selbst. Außer diesem Modul muss also alles bestanden sein.
 
### Modulabhängigkeiten
 
Pfeile laufen von links nach rechts: Je weiter rechts ein Modul steht, desto mehr baut es auf anderen auf. Die Spalten sind keine Semester.
 
- **pinker Pfeil (NV):** notwendige Voraussetzung, muss bestanden sein
- **gestrichelter Pfeil (EV):** empfohlene Voraussetzung
 
```mermaid
flowchart LR
  %% Unsichtbare Anker, einer pro Stufe
  A0[" "] ~~~ A1[" "] ~~~ A2[" "] ~~~ A3[" "] ~~~ A4[" "]
 
  %% Stufe 0: keine Voraussetzung
  B11["6 LP<br/>Prog 1"]
  B13["5 LP<br/>GKI"]
  B15["5 LP<br/>Mathe 1"]
  B14["5 LP<br/>BWL 1"]
  B16["4 LP<br/>Fremdsprache 1"]
  B12["5 LP<br/>RABS"]
  B42["5 LP<br/>Wiss. Schreiben"]
 
  %% Stufe 1
  B21["5 LP<br/>Prog 2"]
  B24["5 LP<br/>Webtech"]
  B23["5 LP<br/>SWE 1"]
  B22["6 LP<br/>Mathe 2"]
  B25["5 LP<br/>BWL 2"]
  B26["4 LP<br/>Fremdsprache 2"]
  B53["5 LP<br/>Datenschutz"]
  B55["5 LP<br/>Inf. u. Gesellschaft"]
 
  %% Stufe 2
  B34["10 LP<br/>SE-Projekt"]
  B33["5 LP<br/>Datenbanken"]
  B32["5 LP<br/>SWE 2"]
  B35["5 LP<br/>Projektmanagement"]
  B31["5 LP<br/>Data Science"]
  B62["5 LP<br/>BWL 3"]
 
  %% Stufe 3
  B56["6 LP<br/>Proj. i. d. Wirtschaft"]
  B51["5 LP<br/>HCI"]
  B52["5 LP<br/>Verteilte Systeme"]
 
  %% Stufe 4
  B61["5 LP<br/>Modellierung IS"]
 
  %% NV
  B11 ==> B34
  B34 ==> B56
 
  %% EV
  B11 -.-> B21
  B13 -.-> B21
  B15 -.-> B22
  B11 -.-> B23
  B13 -.-> B23
  B11 -.-> B24
  B14 -.-> B25
  B16 -.-> B26
  B22 -.-> B31
  B23 -.-> B32
  B24 -.-> B33
  B21 -.-> B34
  B24 -.-> B34
  B23 -.-> B35
  B32 -.-> B51
  B24 -.-> B52
  B31 -.-> B52
  B12 -.-> B53
  B42 -.-> B55
  B21 -.-> B56
  B33 -.-> B61
  B51 -.-> B61
  B14 -.-> B62
  B25 -.-> B62
 
  %% Unsichtbare Verbindungen: halten jedes Modul in seiner Stufe
  B11 & B12 & B13 & B14 & B15 & B16 & B42 ~~~ A1
  A0 ~~~ B21 & B22 & B23 & B24 & B25 & B26 & B53 & B55
  B21 & B22 & B23 & B24 & B25 & B26 & B53 & B55 ~~~ A2
  A1 ~~~ B31 & B32 & B33 & B34 & B35 & B62
  B31 & B32 & B33 & B34 & B35 & B62 ~~~ A3
  A2 ~~~ B51 & B52 & B56
  B51 & B52 & B56 ~~~ A4
  A3 ~~~ B61
 
  classDef modul fill:#f2f2f2,stroke:#85b737,stroke-width:2px,color:#000
  classDef anker fill:none,stroke:none,color:transparent
  class B11,B12,B13,B14,B15,B16,B21,B22,B23,B24,B25,B26,B31,B32,B33,B34,B35,B42,B51,B52,B53,B55,B56,B61,B62 modul
  class A0,A1,A2,A3,A4 anker
  linkStyle 4,5 stroke:#e91e8c,stroke-width:2.5px
```
 
### Module ohne Verbindung zu anderen Modulen
 
| Modul | LP | Voraussetzung |
|---|---|---|
| B41 WP Informatik 1 | 5 | – |
| B43 Fachpraktikum | 20 | NV: mind. 60 LP bestanden |
| B54 WP Informatik 2 | 5 | – |
| B63 AWE-Modul 1 | 2 | – |
| B64 AWE-Modul 2 | 2 | – |
| B65 Kolloquium | 3 | NV: 177 LP inkl. Bachelorarbeit |
| B66 Bachelorarbeit | 12 | NV: mind. 151 LP (bis zu 10 LP dürfen offen sein) |
 
Die Wahlpflichtmodule WP1–WP15 haben nur EV und sind nicht eingezeichnet.
 
---
 
## Teil 2: Umsetzung im Backend
 
### Wie eine Voraussetzung gespeichert ist
 
Es gibt zwei Tabellen, je nachdem, was vorausgesetzt wird.
 
**`module_prerequisites`** (Entity `Prerequisite`): „Modul A braucht Modul B“
 
| Modul | braucht Modul | Type |
|---|---|---|
| SE-Projekt | Prog 1 | NOTWENDIG |
| Prog 2 | Prog 1 | EMPFOHLEN |
| Kolloquium | BA | NOTWENDIG_ABER_IM_SELBEN_SEMESTER_ERLAUBT |
 
**`module_ects_prerequisites`** (Entity `EctsPrerequisite`): „Modul A braucht X ECTS“
 
| Modul | braucht ECTS | Type |
|---|---|---|
| Fachpraktikum | 60 | NOTWENDIG |
| BA | 141 | NOTWENDIG |
| BA | 151 | EMPFOHLEN |
| Kolloquium | 177 | NOTWENDIG_ABER_IM_SELBEN_SEMESTER_ERLAUBT |
 
Beide Tabellen verweisen über die `moduleNumber` auf die Module. Pro Modul gibt es höchstens eine NOTWENDIG- und eine EMPFOHLEN-Grenze für ECTS.
 
Werte für `type` (Enum `PrerequisiteMode`):
 
- **EMPFOHLEN:** fehlt sie, gibt es einen Hinweis
- **NOTWENDIG:** fehlt sie, gibt es eine Warnung; muss in einem **früheren** Semester liegen
- **NOTWENDIG_ABER_IM_SELBEN_SEMESTER_ERLAUBT:** wie NOTWENDIG, darf aber auch im **selben** Semester liegen
 
Warnungen und Hinweise blockieren nichts, man kann trotzdem einplanen.
 
### Status
 
Der Status wird nicht gespeichert, sondern aus den Prüfungsversuchen errechnet (`EnrollmentStatusService`, Enum `EnrollmentStatus`).
 
**Status einer Belegung:**
 
- **BELEGT:** noch kein Prüfungsversuch
- **BESTANDEN:** mindestens ein Versuch bestanden
- **NICHT_BESTANDEN:** nur nicht bestandene Versuche
 
**Status eines Moduls:** Ein Modul kann mehrere Belegungen haben, z. B. wenn es wiederholt wird. Dann zählt der beste Status: BESTANDEN vor BELEGT vor NICHT_BESTANDEN. Hat ein Modul gar keine Belegung, ist es **OFFEN**.
 
### Wie geprüft wird
 
Geprüft wird immer gegen ein **Zielsemester**, also den Semesterplan, in den das Modul eingeplant werden soll.
 
- **Modul-Voraussetzung:** erfüllt, wenn eine Belegung des Vorgängers bestanden ist oder in einem früheren Semester belegt ist (bzw. im selben Semester, wenn der Type das erlaubt). Nicht bestandene Belegungen zählen nicht.
- **ECTS-Voraussetzung:**
  1. Alle Belegungen nehmen, die bestanden oder belegt sind.
  2. Nur die behalten, deren Semester vor dem Zielsemester liegt (bzw. vor oder gleich, wenn der Type das erlaubt).
  3. Das geprüfte Modul selbst nicht mitzählen. Sonst würden beim Kolloquium im selben Semester seine eigenen 3 ECTS mitgezählt.
  4. Jedes Modul nur einmal zählen, auch wenn es mehrere Belegungen hat.
  5. ECTS zusammenzählen und mit der geforderten Zahl vergleichen.
 
Belegte ECTS zählen mit. Nur so kann man schon im 1. Semester die BA im 6. Semester planen.
 
### Endpunkt
 
`GET /prerequisites/{moduleId}?semesterPlanId=...`
 
Liefert alle Voraussetzungen des Moduls, geprüft gegen den Plan der Studentin:
 
- `modulePrerequisites`: pro Vorgänger-Modul `moduleId`, `moduleNumber`, `moduleName`, `prerequisiteMode`, `enrollmentStatus` und `fulfilled`
- `ectsPrerequisites`: pro ECTS-Grenze `minimumEcts`, `achievedEcts`, `prerequisiteMode` und `fulfilled`
 
Die Studentin kommt vorerst über `TEST_STUDENT_ID`, bis der Login gemergt ist.
 
### Sonderfälle
 
- **Bachelorarbeit:**
  - nur ECTS prüfen, keine Module als Voraussetzung
  - unter 141 ECTS: beide Zeilen nicht erfüllt, Warnung
  - 141–150 ECTS: 141 erfüllt, 151 nicht. Hinweis, dass sie nur im Ausnahmefall mit Antrag möglich ist. Der Text muss sich also vom normalen EV-Hinweis („empfohlen“) unterscheiden.
  - Wird eine schon eingeplante BA nachträglich ungültig (z. B. weil ein Modul nicht bestanden wurde), sind unter 141 beide Zeilen nicht erfüllt. Noch zu entscheiden: dann nur die Markierung für NOTWENDIG anzeigen?
- **Kolloquium:**
  - BA und die 177 ECTS dürfen auch im selben Semester liegen.
  - Die BA kann aber auch in einem früheren Semester liegen, z. B. wenn sie über das Semesterende hinausgeht oder wiederholt wird.
  - Geprüft wird „ohne das Kolloquium mindestens 177“, nicht „zusammen 180“. Wer mehr WP-Module belegt als nötig, kommt sonst über 180.
 
### Neu validieren
 
- Nach jeder Änderung am Plan wird neu geprüft, auch wenn ein Modul **nicht bestanden** wurde.
- Module, deren Voraussetzungen danach nicht mehr erfüllt sind, werden markiert.
 
### Fragen
 
- Kann man mit mehr Wahlpflichtmodulen die 180 vollbekommen?
- Was ist mit Prog1 als NV für Semesterprojekt, aber in Ausnahmefällen geht auch Prog2?
- Ketten: Ein eingeplantes Modul zählt aktuell als „belegt“, auch wenn seine eigenen Voraussetzungen fehlen. Beispiel: Prog 1 nicht bestanden → SE-Projekt nicht mehr okay, aber Proj. i. d. Wirtschaft sieht das SE-Projekt weiter als belegt. Soll sich das durch die Kette ziehen?
 