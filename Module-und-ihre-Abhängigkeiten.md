## Modulabhängigkeiten

Informatik und Wirtschaft, StuPO 2024. Pfeile laufen von links nach rechts: Je weiter rechts ein Modul steht, desto mehr baut es auf anderen auf. Die Spalten sind keine Semester.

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

### Ohne Verbindung zu anderen Modulen

| Modul | LP | Voraussetzung |
|---|---|---|
| B41 WP Informatik 1 | 5 | – |
| B43 Fachpraktikum | 20 | NV: mind. 60 LP bestanden |
| B54 WP Informatik 2 | 5 | – |
| B63 AWE-Modul 1 | 2 | – |
| B64 AWE-Modul 2 | 2 | – |
| B65 Kolloquium | 3 | NV: 177 LP inkl. Bachelorarbeit |
| B66 Bachelorarbeit | 12 | NV: mind. 151 LP (bis zu 10 LP dürfen offen sein) |

Quelle: Studien- und Prüfungsordnung Informatik und Wirtschaft, Amtliches Mitteilungsblatt der HTW Berlin Nr. 08/24. Wahlpflichtmodule WP1–WP15 haben nur EV und sind nicht eingezeichnet.