* Benutzerin: {[ Benutzer_ID: integer, Email-Adresse: String, Username: String,Passwort: String, created_at: Date, archived_at: Date ]},
* Studentin: {[ Benutzer_ID: integer, Email-Adresse: String, Username: String,Passwort: String, created_at: Date, archived_at: Date, Vollzeit/Teilzeit: String, Matrikelnummer: integer, Letzter Login: Date, StuPO_Versions_ID: integer ]},
* Lehrende: {[ Benutzer_ID: integer, Email-Adresse: String, Username: String, Passwort: String, created_at: Date, archived_at: Date, Nachname: string, Titel: string, Sprechstunde: Date, Ort_Sprechstunde: String ]},
* Rolle: {[Rollen_ID: integer , Name: string]},
* zuweisen: {[ Rollen_ID: integer, Benutzer_ID: integer, vergeben_am: Date]},
* Studiengang: {[ Studiengang_ID: integer, Name: String, Abschluss: String, Gueltig_ab: Date, Gueltig_bis: Date ]},
* StuPO: {[StuPO-Version_ID: integer, Bezeichnung: String, Regelstudienzeit: string, ECTS_gesamt: integer, Gültig_ab: date, Gültig_bis: date, Studiengang_ID: integer , FK_RStPO-Version_ID: integer]},
* RStPO: {[RStPO_Version_ID: integer, Bezeichung: String, Gültig_ab: Date, Gültig_bis: date]},
* Modul: {[modul_ID: integer, name:String, Art: String, ECTS: integer, SWS: integer, empfohlenes_Semester: String(integer?), Modulform: String, gueltig_ab: Date, gueltig_bis: Date, FK_Stupo_Versions_ID: integer]},
* Modulangebot: {[Modulangebot_ID: integer, Pruefungsform: String, FK_Modul_ID: integer, FK_Semester_ID: integer]},
* Lehrendenzuordnung: {[FK_Modulangebot_ID: integer, FK_Lehrende_ID: integer]},
* Voraussetzung: {[Voraussetzung_ID: integer, Art: string, Vorgänger_Modul_ID: integer, Nachfolger_Modul_ID: integer]},
* ECTS_Voraussetzung: {[ECTS_Voraussetzung_ID: integer, Art: string, Mindest_ECTS: integer, FK_Modul_ID: integer]},
* Semester: {[Semester_ID: integer, Typ: String, Jahr: integer, Beginn: Date, Ende: Date]},
* Semesterplan: {[Plan_ID:integer, gewuenschte_ECTS: integer, gewuenschte_SWS: integer, FK_Benutzer_ID: integer, FK_Semester_ID: integer]},
* Belegung: {[Belegung_ID: integer, Note: Numeric, FK_Plan_ID: integer, FK_Modulangebot_ID: integer]},
* Pruefungsversuch: {[Versuch_ID: integer, Versuchsnummer: integer, FK_Belegung_ID: integer]}

```mermaid
erDiagram
    Studentin {
        integer Benutzer_ID PK
        string Email_Adresse
        string Username
        string Passwort
        date created_at
        date archived_at
        string Vollzeit_Teilzeit
        integer Matrikelnummer
        date Letzter_Login
        integer StuPO_Versions_ID FK
    }
    Lehrende {
        integer Benutzer_ID PK
        string Email_Adresse
        string Username
        string Passwort
        date created_at
        date archived_at
        string Nachname
        string Titel
        date Sprechstunde
        string Ort_Sprechstunde
    }
    Rolle {
        integer Rollen_ID PK
        string Name
    }
    zuweisen {
        integer Rollen_ID PK, FK
        integer Benutzer_ID PK, FK
        date vergeben_am
    }
    Studiengang {
        integer Studiengang_ID PK
        string Name
        string Abschluss
        date Gueltig_ab
        date Gueltig_bis
    }
    StuPO {
        integer StuPO_Version_ID PK
        string Bezeichnung
        string Regelstudienzeit
        integer ECTS_gesamt
        date Gueltig_ab
        date Gueltig_bis
        integer Studiengang_ID FK
        integer FK_RStPO_Version_ID FK
    }
    RStPO {
        integer RStPO_Version_ID PK
        string Bezeichnung
        date Gueltig_ab
        date Gueltig_bis
    }
    Modul {
        integer Modul_ID PK
        string Name
        string Art
        integer ECTS
        integer SWS
        integer empfohlenes_Semester
        string Modulform
        date Gueltig_ab
        date Gueltig_bis
        integer FK_StuPO_Versions_ID FK
    }
    Modulangebot {
        integer Modulangebot_ID PK
        string Pruefungsform
        integer FK_Modul_ID FK
        integer FK_Semester_ID FK
    }
    Lehrendenzuordnung {
        integer FK_Modulangebot_ID PK, FK
        integer FK_Lehrende_ID PK, FK
    }
    Voraussetzung {
        integer Voraussetzung_ID PK
        string Art
        integer Vorgaenger_Modul_ID FK
        integer Nachfolger_Modul_ID FK
    }
    ECTS_Voraussetzung {
        integer ECTS_Voraussetzung_ID PK
        string Art
        integer Mindest_ECTS
        integer FK_Modul_ID FK
    }
    Semester {
        integer Semester_ID PK
        string Typ
        integer Jahr
        date Beginn
        date Ende
    }
    Semesterplan {
        integer Plan_ID PK
        integer gewuenschte_ECTS
        integer gewuenschte_SWS
        integer FK_Benutzer_ID FK
        integer FK_Semester_ID FK
    }
    Belegung {
        integer Belegung_ID PK
        numeric Note
        integer FK_Plan_ID FK
        integer FK_Modulangebot_ID FK
    }
    Pruefungsversuch {
        integer Versuch_ID PK
        integer Versuchsnummer
        integer FK_Belegung_ID FK
    }

    Studentin ||--o{ zuweisen : erhaelt
    Lehrende ||--o{ zuweisen : erhaelt
    Rolle ||--o{ zuweisen : wird_vergeben

    Studiengang ||--o{ StuPO : hat
    RStPO ||--o{ StuPO : gilt_fuer
    StuPO ||--o{ Studentin : studiert_nach
    StuPO ||--o{ Modul : enthaelt

    Modul ||--o{ Modulangebot : wird_angeboten
    Semester ||--o{ Modulangebot : findet_statt_in
    Modulangebot ||--o{ Lehrendenzuordnung : hat
    Lehrende ||--o{ Lehrendenzuordnung : haelt

    Modul ||--o{ Voraussetzung : ist_Vorgaenger
    Modul ||--o{ Voraussetzung : ist_Nachfolger
    Modul ||--o{ ECTS_Voraussetzung : setzt_voraus

    Studentin ||--o{ Semesterplan : erstellt
    Semester ||--o{ Semesterplan : gehoert_zu
    Semesterplan ||--o{ Belegung : umfasst
    Modulangebot ||--o{ Belegung : wird_belegt
    Belegung ||--o{ Pruefungsversuch : hat
```


### hier eine Alternative für eine sauberere Darstellung der Beziehungen von _Benutzerin IS A -Lehrende -Studentin_
`Benutzerin` hält die gemeinsamen Attribute, `Studentin` und `Lehrende` enthalten nur das Spezifische. Ihr Primärschlüssel ist zugleich Fremdschlüssel auf `Benutzerin` (1:0..1-Beziehung).

```mermaid
erDiagram
    Benutzerin {
        integer Benutzer_ID PK
        string Email_Adresse
        string Username
        string Passwort
        date created_at
        date archived_at
        date Letzter_Login
    }
    Studentin {
        integer Benutzer_ID PK, FK
        string Vollzeit_Teilzeit
        integer Matrikelnummer
        integer StuPO_Versions_ID FK
    }
    Lehrende {
        integer Benutzer_ID PK, FK
        string Nachname
        string Titel
        date Sprechstunde
        string Ort_Sprechstunde
    }
    Rolle {
        integer Rollen_ID PK
        string Name
    }
    zuweisen {
        integer Rollen_ID PK, FK
        integer Benutzer_ID PK, FK
        date vergeben_am
    }
    Studiengang {
        integer Studiengang_ID PK
        string Name
        string Abschluss
        date Gueltig_ab
        date Gueltig_bis
    }
    StuPO {
        integer StuPO_Version_ID PK
        string Bezeichnung
        string Regelstudienzeit
        integer ECTS_gesamt
        date Gueltig_ab
        date Gueltig_bis
        integer Studiengang_ID FK
        integer FK_RStPO_Version_ID FK
    }
    RStPO {
        integer RStPO_Version_ID PK
        string Bezeichnung
        date Gueltig_ab
        date Gueltig_bis
    }
    Modul {
        integer Modul_ID PK
        string Name
        string Art
        integer ECTS
        integer SWS
        integer empfohlenes_Semester
        string Modulform
        date Gueltig_ab
        date Gueltig_bis
        integer FK_StuPO_Versions_ID FK
    }
    Modulangebot {
        integer Modulangebot_ID PK
        string Pruefungsform
        integer FK_Modul_ID FK
        integer FK_Semester_ID FK
    }
    Lehrendenzuordnung {
        integer FK_Modulangebot_ID PK, FK
        integer FK_Lehrende_ID PK, FK
    }
    Voraussetzung {
        integer Voraussetzung_ID PK
        string Art
        integer Vorgaenger_Modul_ID FK
        integer Nachfolger_Modul_ID FK
    }
    ECTS_Voraussetzung {
        integer ECTS_Voraussetzung_ID PK
        string Art
        integer Mindest_ECTS
        integer FK_Modul_ID FK
    }
    Semester {
        integer Semester_ID PK
        string Typ
        integer Jahr
        date Beginn
        date Ende
    }
    Semesterplan {
        integer Plan_ID PK
        integer gewuenschte_ECTS
        integer gewuenschte_SWS
        integer FK_Benutzer_ID FK
        integer FK_Semester_ID FK
    }
    Belegung {
        integer Belegung_ID PK
        numeric Note
        integer FK_Plan_ID FK
        integer FK_Modulangebot_ID FK
    }
    Pruefungsversuch {
        integer Versuch_ID PK
        integer Versuchsnummer
        integer FK_Belegung_ID FK
    }

    Benutzerin ||--o| Studentin : ist
    Benutzerin ||--o| Lehrende : ist
    Benutzerin ||--o{ zuweisen : erhaelt
    Rolle ||--o{ zuweisen : wird_vergeben

    Studiengang ||--o{ StuPO : hat
    RStPO ||--o{ StuPO : gilt_fuer
    StuPO ||--o{ Studentin : studiert_nach
    StuPO ||--o{ Modul : enthaelt

    Modul ||--o{ Modulangebot : wird_angeboten
    Semester ||--o{ Modulangebot : findet_statt_in
    Modulangebot ||--o{ Lehrendenzuordnung : hat
    Lehrende ||--o{ Lehrendenzuordnung : haelt

    Modul ||--o{ Voraussetzung : ist_Vorgaenger
    Modul ||--o{ Voraussetzung : ist_Nachfolger
    Modul ||--o{ ECTS_Voraussetzung : setzt_voraus

    Studentin ||--o{ Semesterplan : erstellt
    Semester ||--o{ Semesterplan : gehoert_zu
    Semesterplan ||--o{ Belegung : umfasst
    Modulangebot ||--o{ Belegung : wird_belegt
    Belegung ||--o{ Pruefungsversuch : hat
```

**Vorteile:**
- Gemeinsame Daten (Login, Passwort, E-Mail) stehen nur einmal da.
- `zuweisen.Benutzer_ID` verweist eindeutig auf `Benutzerin`.

**Zu beachten:**
- Mermaid kennt keine Vererbung, daher die 1:0..1-Beziehung.
- Dass jemand nicht gleichzeitig Studentin und Lehrende ist (Exklusivität), lässt sich im ER-Diagramm nicht ausdrücken, das braucht eine Zusatzregel (z. B. Constraint oder Rollenprüfung).

**ER Diagramm** Stand 16.12

<img width="140" height="150" alt="studienplaner_er_diagramm_chen" src="https://github.com/user-attachments/assets/be1049c9-266c-44dd-9e64-e51fee835d3a" />
