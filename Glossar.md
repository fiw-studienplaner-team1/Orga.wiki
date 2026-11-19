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


# Code Naming Conventions, Dictionary & Meanings

>Stand 17.11.2026

🚨 **MÜSSEN WIR FESTLEGEN**: Diese Datei ist die **Single Source of Truth** für alle Benennungen im Quellcode und der Datenbank. Sie stellt sicher, dass das Team in Fachgesprächen, im Java-Code, in der REST-API und in der Datenbank exakt dieselben Begriffe verwendet.

## Allgemeine Formatierungsregeln
* **Java-Klassen / Enums:** `PascalCase` (z. B. `StudyModule`)
* **Java-Felder / API-Properties (JSON):** `camelCase` (z. B. `weeklyHours`)
* **Datenbank (Tabellen & Spalten):** `snake_case` (z. B. `weekly_hours`) und ACHTUNG: Entity als EInzahl, aber der Name der Tabelle in Plural


- [1. Benutzerverwaltung & Rollen (User Management)](#1-benutzerverwaltung--rollen-user-management)
    - [`User` (Klasse) / `users` (Tabelle)](#user-klasse--users-tabelle)
    - [`Student` (Klasse) / `students` (Tabelle)](#student-klasse--students-tabelle)
    - [`Teacher` (Klasse) / `teachers` (Tabelle)](#teacher-klasse--teachers-tabelle)
    - [`Role` (Klasse) / `roles` (Tabelle)](#role-klasse--roles-tabelle)
    - [`UserAssignment` (Klasse) / `user_roles` (Tabelle)](#userassignment-klasse--user_roles-tabelle)
- [2. Ordnungen & Strukturen (Regulations)](#2-ordnungen--strukturen-regulations)
    - [`StudyProgram` (Klasse) / `study_programs` (Tabelle)](#studyprogram-klasse--study_programs-tabelle)
    - [`StudyRegulation` (Klasse) / `study_regulations` (Tabelle)](#studyregulation-klasse--study_regulations-tabelle)
    - [`FrameworkRegulation` (Klasse) / `framework_regulations` (Tabelle)](#frameworkregulation-klasse--framework_regulations-tabelle)
- [3. Module & Voraussetzungen (Course Catalog)](#3-module--voraussetzungen-course-catalog)
    - [`StudyModule` (Klasse) / `modules` (Tabelle)](#studymodule-klasse--modules-tabelle)
    - [`Prerequisite` (Klasse) / `prerequisites` (Tabelle)](#prerequisite-klasse--prerequisites-tabelle)
- [4. Durchführung & Semesterplanung (Execution & Planning)](#4-durchführung--semesterplanung-execution--planning)
    - [`Semester` (Klasse) / `semester` (Tabelle)](#semester-klasse--semester-tabelle)
    - [`ModuleOffering` (Klasse) / `module_offerings` (Tabelle)](#moduleoffering-klasse--module_offerings-tabelle)
    - [`TeacherAssignment` (Klasse) / `offering_teachers` (Tabelle)](#teacherassignment-klasse--offering_teachers-tabelle)
    - [`SemesterPlan` (Klasse) / `semester_plans` (Tabelle)](#semesterplan-klasse--semester_plans-tabelle)
    - [`Enrollment` (Klasse) / `enrollments` (Tabelle)](#enrollment-klasse--enrollments-tabelle)
    - [`ExamAttempt` (Klasse) / `exam_attempts` (Tabelle)](#examattempt-klasse--exam_attempts-tabelle)

---

## 📖 Das vollständige Projekthandbuch (Dictionary)

### 1. Benutzerverwaltung & Rollen (User Management)

#### `User` (Klasse) / `users` (Tabelle)
* **Bedeutung:** Die gemeinsame Basis-Tabelle für alle Personen im System. Sie hält die zentralen Login- und Accountdaten, um Redundanzen zu vermeiden.
* **Attribute:**
  * `id` (`user_id`): Eindeutiger, numerischer Primärschlüssel.
  * `emailAddress` (`email_address`): E-Mail-Adresse für den Login (Eindeutig).
  * `username` (`username`): Der Benutzername im System.
  * `password` (`password`): Das verschlüsselte Passwort (Hash).
  * `createdAt` (`created_at`): Zeitstempel der Registrierung.
  * `archivedAt` (`archived_at`): Datum der Archivierung (Soft-Delete, falls der Account inaktiv ist).
  * `lastLogin` (`last_login`): Zeitstempel des letzten erfolgreichen Logins.

#### `Student` (Klasse) / `students` (Tabelle)
* **Bedeutung:** Erweitert den `User` um spezifische Daten für Studierende. Steht in einer `1:0..1` Beziehung zu `User`.
* **Attribute:**
  * `id` (`user_id`): Primärschlüssel und gleichzeitig Fremdschlüssel auf `User`.
  * `studyMode` (`study_mode`): Studienform (z. B. "Vollzeit" / "Teilzeit").
  * `enrollmentNumber` (`enrollment_number`): Die eindeutige Matrikelnummer.
  * `regulationVersionId` (`regulation_version_id`): Fremdschlüssel auf die Studienordnung (`StuPO`), nach der studiert wird.

#### `Teacher` (Klasse) / `teachers` (Tabelle)
* **Bedeutung:** Erweitert den `User` um spezifische Daten für das Lehrpersonal. Steht in einer `1:0..1` Beziehung zu `User`.
* **Attribute:**
  * `id` (`user_id`): Primärschlüssel und gleichzeitig Fremdschlüssel auf `User`.
  * `lastName` (`last_name`): Der Nachname der lehrenden Person.
  * `title` (`title`): Akademischer Titel (z. B. "Prof. Dr.").
  * `officeHours` (`office_hours`): Sprechzeiten der lehrenden Person.
  * `officeLocation` (`office_location`): Raum/Ort der Sprechstunde (z. B. "WH C543").

#### `Role` (Klasse) / `roles` (Tabelle)
* **Bedeutung:** Definiert die Berechtigungsstufen im System (z. B. "Student", "Teacher", "Admin").
* **Attribute:**
  * `id` (`role_id`): Eindeutige ID der Rolle.
  * `name` (`name`): Name der Rolle (z. B. "ROLE_ADMIN").

#### `UserAssignment` (Klasse) / `user_roles` (Tabelle)
* **Bedeutung:** Verknüpfungstabelle (Zuweisung), um Benutzern ihre Rollen zuzuordnen (`m:n`).
* **Attribute:**
  * `roleId` (`role_id`): Fremdschlüssel auf die Rolle.
  * `userId` (`user_id`): Fremdschlüssel auf den Benutzer.
  * `assignedAt` (`assigned_am`): Datum, an dem die Rolle vergeben wurde.

---

### 2. Ordnungen & Strukturen (Regulations)

#### `StudyProgram` (Klasse) / `study_programs` (Tabelle)
* **Bedeutung:** Repräsentiert einen angebotenen Studiengang (z. B. "Frauenstudiengang Informatik und Wirtschaft").
* **Attribute:**
  * `id` (`study_program_id`): Eindeutige ID des Studiengangs.
  * `name` (`name`): Name des Studiengangs.
  * `degree` (`degree`): Angestrebter Abschluss (z. B. "Bachelor of Science").
  * `validFrom` (`valid_from`): Datum, ab wann der Studiengang angeboten wird.
  * `validTo` (`valid_to`): Datum, ab wann der Studiengang ausläuft.

#### `StudyRegulation` (Klasse) / `study_regulations` (Tabelle)
* **Bedeutung:** Die Studien- und Prüfungsordnung (**StuPO**). Sie bestimmt die Regeln und Pflichtmodule für einen Jahrgang.
* **Attribute:**
  * `id` (`study_regulation_id`): Eindeutige ID der StuPO-Version.
  * `title` (`title`): Bezeichnung der StuPO (z. B. "StuPO 2024").
  * `standardPeriodOfStudy` (`standard_period_of_study`): Regelstudienzeit (z. B. "6 Semester").
  * `totalEcts` (`total_ects`): Gesamtzahl der zu erreichenden Leistungspunkte (z. B. 180).
  * `validFrom` (`valid_from`): Gültigkeitsbeginn dieser StuPO-Version.
  * `validTo` (`valid_to`): Gültigkeitsende dieser StuPO-Version.
  * `studyProgramId` (`study_program_id`): Fremdschlüssel zum zugehörigen Studiengang.
  * `frameworkRegulationId` (`framework_regulation_id`): Fremdschlüssel zur übergeordneten Rahmenordnung.

#### `FrameworkRegulation` (Klasse) / `framework_regulations` (Tabelle)
* **Bedeutung:** Die Rahmenstudien- und Prüfungsordnung (**RStPO**). Übergeordnete gesetzliche Regeln der Hochschule.
* **Attribute:**
  * `id` (`framework_regulation_id`): Eindeutige ID der RStPO-Version.
  * `title` (`title`): Bezeichnung (z. B. "RStPO 2021").
  * `validFrom` (`valid_from`): Gültigkeitsbeginn.
  * `validTo` (`valid_to`): Gültigkeitsende.

---

### 3. Module & Voraussetzungen 

#### `StudyModule` (Klasse) / `modules` (Tabelle)
* **Bedeutung:** Ein abstraktes Modul laut Studienordnung (z. B. "Programmierung 1"). Es existiert unabhängig davon, ob es in einem bestimmten Semester stattfindet. StudyModul ist nur in der Entität so benannt. Überall anders ist es Module. 
* **Attribute:**
  * `id` (`id`): Long in Java, Big_Int in Datenbank
  * `name` (`name`): Name des Moduls. (dazu gehören auch AWE, Praktikum, Bachelorarbeit)
  * `moduleNumber`(`module_number`): String Modul Nummer (z. B. "B31" oder "B32") als fachliches Kürzel
  * `moduleType` (`art`): Die Art des Moduls (z. B. "Pflichtmodul", "Wahlpflicht"). **ENUM**
  * `ects` (`ects`): Die Leistungspunkte bei erfolgreichem Bestehen.
  * `weeklyHours` (`sws`): Semesterwochenstunden (Präsenzzeit).
  * `recommendedSemester` (`recommended_semester`): Das Semester, in dem das Modul laut StuPO gehört (Regelsemester).
  * `moduleForm` (`module_form`): Form der Lehrveranstaltung (z. B. "SL", "PCÜ", "PÜ", "PS", "Bachelorarbeit", "null"). **ENUM**
  * `cycle`(`cycle`): WISE, SOME, SONST, Semester Rotation, mit Kommentar drin, dass ist des Turnus für Modul und Semester benutzt.  **ENUM**

**//TODO: Später sobald wir es brauchen:**
  * `validFrom` (`valid_from`): Gültigkeitsbeginn des Moduls in der StuPO.
  * `validTo` (`valid_to`): Gültigkeitsende des Moduls.
  * `stupo.id` (`id`): Fremdschlüssel auf die zugehörige StuPO.

#### `Prerequisite` (Klasse) / `prerequisites` (Tabelle)
* **Bedeutung:** Drückt Modulabhängigkeiten aus. Ein Modul kann ein anderes Modul als Voraussetzung haben.
* **Attribute:**
  * `id` (`id`): Eindeutige ID der Regelung.
  * `rerequisiteMode` (`prequisite_mode`): Unterscheidung zwischen **Notwendiger Voraussetzung (NV)** (`REQUIRED`) und **Empfohlener Voraussetzung (EV)** (`RECOMMENDED`). **ENUM**
  * `predecessor` (`fk_predecessor_id`): Das Modul, das vorher absolviert werden muss (Vorgänger).
  * `successor` (`fk_successor_id`): Das Modul, das freigeschaltet wird (Nachfolger).

---

### 4. Durchführung & Semesterplanung (Execution & Planning)

#### `Semester` (Klasse) / `semesters` (Tabelle)
* **Bedeutung:** Ein konkreter Zeitraum in der Realität (z. B. "Wintersemester 2026/27").
* **Attribute:**
  * `id` (`id`): Eindeutiger Primärschlüssel.
  * cycle`(`cycle`): WISE, SOME, SONST wie im StuyModule (dasselbe **ENUM**)
  * `year` (`year`): Das Kalenderjahr.
  * `startDate` (`start_date`): Beginn des Semesters (`LocalDate` als Wertetyp).
  * `endDate` (`end_date`): Ende des Semesters (`LocalDate` als WerteTyp ).
  * *Constraint:* Die Kombination aus `cycel` und `year` ist einzigartig (`Unique`).

#### `ModuleOffering` (Klasse) / `module_offerings` (Tabelle)
* **Bedeutung:** Das **Modulangebot**. Die konkrete Instanz eines Moduls, die in einem bestimmten Semester stattfindet.
* **Attribute:**
  * `id` (`id`): Eindeutiger Primärschlüssel.
  * `examType` (`exam_type`): kann null sein, weil später im FE kann befüllt werden 
  * `studyModule.id` (`fk_module_id`): Fremdschlüssel auf das abstrakte Modul.
  * `semester.id` (`fk_semester_id`): Fremdschlüssel auf das Semester, in dem es stattfindet.
  * *Constraint:* Die Kombination aus `fk_module_id` und `fk_semester_id` ist einzigartig (`Unique`).

**//TODO: noch besprechen!!** ehe Lecturer nehmen 
#### `TeacherAssignment` (Klasse) / `offering_teachers` (Tabelle)
* **Bedeutung:** Die Lehrendenzuordnung. Verknüpft ein konkretes Modulangebot mit den Lehrenden, die es in dem Semester unterrichten.
* **Attribute:**
  * `offeringId` (`module_offering_id`): Fremdschlüssel auf das Modulangebot.
  * `teacherId` (`teacher_id`): Fremdschlüssel auf die lehrende Person.


#### `SemesterPlan` (Klasse) / `semester_plans` (Tabelle)
* **Bedeutung:** Der persönliche Semesterplan einer Studentin. Hier plant sie, wie viele ECTS/SWS sie in einem bestimmten Semester belegen möchte.
* **Attribute:**
  * `id` (`id`): Eindeutiger Primärschlüssel.
  * `targetEcts` (`target_ects`): Die gewünschte/geplante ECTS-Anzahl für dieses Semester, kann null sein (im FE kann ein Default Wert sein)
  * `targetWeeklyHours` (`target_weekly_hours`): Die gewünschte SWS-Anzahl, kann null sein (im FE kann ein Default Wert sein).
 
**//TODO:** Naming nochmal anschauen 
  * `user.id` (`fk_user_id`): Fremdschlüssel auf den User, der dieser Plan gehört.
  * `semester.id` (`fk_semester_id`): Fremdschlüssel auf das betroffene Semester.

#### `Enrollment` (Klasse) / `enrollments` (Tabelle)
* **Bedeutung:** Die **Belegung**. Ein konkreter Eintrag im Plan eines Users, dass sie an einem bestimmten Modulangebot teilnimmt. Hält den aktuellen Status und die Endnote.
* **Attribute:**
  * `id` (`id`): Eindeutiger Primärschlüssel.
  * `semsterplan.id` (`fk_plan_id`): Fremdschlüssel zum übergeordneten Semesterplan.
  * `moduleOffering.id` (`fk_module_offering_id`): Fremdschlüssel zum belegten Modulangebot.
 

**//TODO: mit Statistiken besprechen und in Datenbank anpassen**
#### `ExamAttempt` (Klasse) / `exam_attempts` (Tabelle)
* **Bedeutung:** Ein konkreter **Prüfungsversuch** innerhalb einer Belegung (Fortlaufend gezählt: 1. Versuch, 2. Versuch etc.).
* **Attribute:**
  * `id` (`id`): Eindeutiger Primärschlüssel.
  * `attemptNumber` (`attempt_number`): Die Versuchsnummer (`Integer`).
  * `enrollment.id` (`fk_enrollment_id`): Fremdschlüssel zur zugehörigen Belegung.
  * `grade` (`grade`): Die erzielte Note (z. B. `1.3`, `BigDecimal`)., kann null sein
  * `status` (`status`): Der Modulstatus (z. B. "belegt", "bestanden", "nicht_bestanden", null). **ENUM**

---

## 🛠️ Wichtige Architektur-Richtlinien für JPA-Entitäten

1. **Strikte Trennung von ID-Generierung:** 

---
Siehe auch: [[Modulliste]] · [[Features]]