# Code Naming Conventions, Dictionary & Meanings

>Stand 17.12.2026

🚨 **MÜSSEN WIR FESTLEGEN**: Diese Datei ist die **Single Source of Truth** für alle Benennungen im Quellcode und der Datenbank. Sie stellt sicher, dass das Team in Fachgesprächen, im Java-Code, in der REST-API und in der Datenbank exakt dieselben Begriffe verwendet.

## Allgemeine Formatierungsregeln
* **Java-Klassen / Enums:** `PascalCase` (z. B. `StudyModule`)
* **Java-Felder / API-Properties (JSON):** `camelCase` (z. B. `weeklyHours`)
* **Datenbank (Tabellen & Spalten):** `snake_case` (z. B. `weekly_hours`) und ACHTUNG: Entity als EInzahl, aber der Name der Tabelle in Plural


- [1. Benutzerverwaltung & Rollen (User Management)](#1-benutzerverwaltung--rollen-user-management)
    - [`User` (Klasse) / `users` (Tabelle)](#user-klasse--users-tabelle)
    - [`Student` (Klasse) / `students` (Tabelle)](#student-klasse--students-tabelle)
    - [`Lecturer` (Klasse) / `lecturers` (Tabelle)](#lecturer-klasse--lecturers-tabelle)
    - [`Role` (Enum) / keine eigene Tabelle](#role-enum--keine-eigene-tabelle)
    - [`UserRole` (Entity) / `user_roles` (Tabelle)](#userrole-entity--user_roles-tabelle)
- [2. Ordnungen & Strukturen (Regulations)](#2-ordnungen--strukturen-regulations)
    - [`StudyProgram` (Klasse) / `study_programs` (Tabelle)](#studyprogram-klasse--study_programs-tabelle)
    - [`StudyRegulation` (Klasse) / `study_regulations` (Tabelle)](#studyregulation-klasse--study_regulations-tabelle)
    - [`FrameworkRegulation` (Klasse) / `framework_regulations` (Tabelle)](#frameworkregulation-klasse--framework_regulations-tabelle)
- [3. Module & Voraussetzungen (Course Catalog)](#3-module--voraussetzungen-course-catalog)
    - [`StudyModule` (Klasse) / `modules` (Tabelle)](#studymodule-klasse--modules-tabelle)
    - [`Prerequisite` (Klasse) / `prerequisites` (Tabelle)](#prerequisite-klasse--prerequisites-tabelle)
    - [`EctsPrerequisite` (Klasse) / `module_ects_prerequisites` (Tabelle)](#ectsprerequisite-klasse--module_ects_prerequisites-tabelle)
- [4. Durchführung & Semesterplanung (Execution & Planning)](#4-durchführung--semesterplanung-execution--planning)
    - [`Semester` (Klasse) / `semesters` (Tabelle)](#semester-klasse--semesters-tabelle)
    - [`ModuleOffering` (Klasse) / `module_offerings` (Tabelle)](#moduleoffering-klasse--module_offerings-tabelle)
    - [`LecturerAssignment` (Klasse) / `offering_lecturers` (Tabelle)](#lecturerassignment-klasse--offering_lecturers-tabelle)
    - [`SemesterPlan` (Klasse) / `semester_plans` (Tabelle)](#semesterplan-klasse--semester_plans-tabelle)
    - [`Enrollment` (Klasse) / `enrollments` (Tabelle)](#enrollment-klasse--enrollments-tabelle)
    - [`ExamAttempt` (Klasse) / `exam_attempts` (Tabelle)](#examattempt-klasse--exam_attempts-tabelle)

---

## 📖 Das vollständige Projekthandbuch (Dictionary)

### 1. Benutzerverwaltung & Rollen (User Management)

#### `User` (Klasse) / `users` (Tabelle)
* **Bedeutung:** Die gemeinsame Basis-Tabelle für alle Personen im System. Sie hält die zentralen Login- und Accountdaten, um Redundanzen zu vermeiden.
* **Attribute:**
  * `id` (`id`): Eindeutiger, numerischer Primärschlüssel.
  * `emailAddress` (`email_address`): E-Mail-Adresse für den Login (Eindeutig).
  * `username` (`username`): Der Benutzername im System.
  * `password` (`password`): Das verschlüsselte Passwort (Hash).
  * `createdAt` (`created_at`): Zeitstempel der Registrierung.
  * `archivedAt` (`archived_at`): Datum der Archivierung (Soft-Delete, falls der Account inaktiv ist).
  * `lastLogin` (`last_login`): Zeitstempel des letzten erfolgreichen Logins.
  * `userRoles` (keine eigene Spalte): Die Rollen des Kontos, mindestens eine. Siehe `UserRole`.

#### `Student` (Klasse) / `students` (Tabelle)
* **Bedeutung:** Erweitert den `User` um spezifische Daten für Studierende. Steht in einer `1:0..1` Beziehung zu `User`.
* **Attribute:**
  * `id` (`fk_user_id`): Primärschlüssel und gleichzeitig Fremdschlüssel auf `User`.
  * `studyMode` (`study_mode`): Studienform (z. B. "Vollzeit" / "Teilzeit").
  * `matriculationNumber` (`matriculation_number`): Die eindeutige Matrikelnummer.
  * `matriculationSemester` (`matriculation_semester`): Das immatrikulationssemester.
  * `regulationVersion(.id)` (`fk_regulation_version_id`): Fremdschlüssel auf die Studienordnung (`StuPO`), nach der studiert wird.

//TODO: 
Fachsemster/Studienbeginn?

#### `Lecturer` (Klasse) / `lecturers` (Tabelle)
* **Bedeutung:** Erweitert den `User` um spezifische Daten für das Lehrpersonal. Steht in einer `1:0..1` Beziehung zu `User`.
* **Stand:** Noch nicht umgesetzt, kommt mit dem Profil für Lehrende (#124, #231). Bis dahin gibt es nur die Rolle `LECTURER`.
* **Attribute:**
  * `id` (`fk_user_id`): Primärschlüssel und gleichzeitig Fremdschlüssel auf `User`.
  * `lastName` (`last_name`): Der Nachname der lehrenden Person.
  * `title` (`title`): Akademischer Titel (z. B. "Prof. Dr.").
  * `officeHours` (`office_hours`): Sprechzeiten der lehrenden Person.
  * `officeLocation` (`office_location`): Raum/Ort der Sprechstunde (z. B. "WH C543").

#### `Role` (Enum) / keine eigene Tabelle
* **Bedeutung:** Die Rollen im System. Feste Werte, deshalb ein Enum und keine Entity (wie `Cycle` und `StudyMode`).
* **Werte:** `STUDENT`, `LECTURER`, `ADMIN`
* **Warum ein Enum?**
  * Die Rollen stehen fest und haben keine eigenen Daten.
  * Eine neue Rolle braucht sowieso neuen Code (Menüpunkte, Startseite, Zugriffsregeln).
  * Eine Tabelle weniger, und Rollen müssen nicht erst aus der Datenbank geladen werden.
* **Was trotzdem geht:**
  * Ein Konto kann mehrere Rollen haben.
  * Admins können Konten später Rollen zuweisen (#118), aber keine neuen Rollen anlegen.
  * Statistiken lassen sich nach Rolle filtern (z. B. alle Konten mit `STUDENT` oder nur Konten, die ausschließlich diese Rolle haben). Welche Regel gilt, klären wir in der Statistik-Story.
* **Wann wäre eine Entity besser?** Wenn Admins selbst neue Rollen anlegen sollen oder Rollen eigene Daten bekommen, z. B. einzeln einstellbare Berechtigungen.

#### `UserRole` (Entity) / `user_roles` (Tabelle)
* **Bedeutung:** Welches Konto welche Rolle seit wann hat. Ein Konto kann mehrere Rollen haben. Welche Rollen es gibt, legt das Enum `Role` fest.
* **Attribute:**
  * `id` (`id`): Eindeutiger Primärschlüssel.
  * `user(.id)` (`fk_user_id`): Fremdschlüssel auf den User.
  * `role` (`role`): Die Rolle als Enum-Wert (`STUDENT`, `LECTURER`, `ADMIN`).
  * `assignedAt` (`assigned_at`): Seit wann das Konto die Rolle hat.
* *Constraint:* Die Kombination aus `fk_user_id` und `role` ist einzigartig (`Unique`).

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
  * `shortName` (`short_name`): Kurzname des Moduls für die Anzeige (z. B. "Prog1", "DB").
  * `moduleNumber`(`module_number`): String Modul Nummer (z. B. "B31" oder "B32") als fachliches Kürzel
  * `moduleType` (`module_type`): Die Art des Moduls (PFLICHT, WAHLPFLICHT). **ENUM**
  * `ects` (`ects`): Die Leistungspunkte bei erfolgreichem Bestehen.
  * `weeklyHours` (`weekly_hours`): Semesterwochenstunden (Präsenzzeit).
  * `recommendedSemester` (`recommended_semester`): Das Semester, in dem das Modul laut StuPO gehört (Regelsemester).
  * `moduleForm` (`module_form`): Form der Lehrveranstaltung laut Studienplanübersicht der StuPO: `SL`, `PCÜ`, `PÜ`, `PS`, die Kombinationen `SL_PCÜ` und `SL_PÜ` (in der StuPO "SL/PCÜ" bzw. "SL/PÜ"), `PRAKTIKUM` (Fachpraktikum) und `BA` (Bachelorarbeit, Bachelorseminar und Abschlusskolloquium). Kann `null` sein, wenn die StuPO keine Form angibt (z. B. B35). **ENUM**
  * `cycle`(`cycle`): WISE, SOSE, SONST, Semester Rotation, mit Kommentar drin, dass ist des Turnus für Modul und Semester benutzt.  **ENUM**
  * `moduleDescription` (keine eigene Spalte): Modulbeschreibung, siehe `ModuleDescription`. Mit `@Embedded` eingebunden, die vier Felder liegen als eigene Spalten direkt in `modules`.
  * `gradable` (`gradable`): Ob das Modul benotbar ist.

**//TODO: Später sobald wir es brauchen:**
  * `validFrom` (`valid_from`): Gültigkeitsbeginn des Moduls in der StuPO.
  * `validTo` (`valid_to`): Gültigkeitsende des Moduls.
  * `stupo.id` (`id`): Fremdschlüssel auf die zugehörige StuPO.

#### `ModuleDescription` (Klasse, `@Embeddable`) / keine eigene Tabelle
* **Bedeutung:** Die Modulbeschreibung, nach der StuPO 2024 aufbereitet. Keine eigene Entität und keine eigene Tabelle: Die Felder werden als Spalten in `modules` gespeichert. Im Code ist sie trotzdem eine eigene Klasse, damit `StudyModule` übersichtlich bleibt.
* **Attribute:** Alle Felder sind `String` (`varchar(2000)`). Ein Feld enthält mehrere Stichpunkte, getrennt durch Zeilenumbrüche. Die Felder können `null` sein.
  * `learningContent` (`learning_content`): Lerninhalte. Was lerne ich in dem Modul?
  * `tools` (`tools`): Werkzeuge. Mit welchen Werkzeugen, Sprachen oder Technologien wird gearbeitet? Bleibt leer, wenn die StuPO keine nennt.
  * `practice` (`practice`): Praxis. Was macht man im Modul praktisch?
  * `methodCompetence` (`method_competence`): Methodenkompetenz, inklusive Soft Skills wie Teamarbeit und Präsentieren.
* **Im API:** Die Beschreibung gibt es nur über `GET /modules/{id}/details` (`ModuleDetailResponseDTO`). Der `ModuleDescriptionMapper` zerlegt die Texte dort in `List<String>` (`ModuleDescriptionDTO`). Ist ein Feld leer, kommt eine leere Liste. `GET /modules` und `GET /modules/{id}` liefern die Beschreibung nicht mit.

#### `Prerequisite` (Klasse) / `module_prerequisites` (Tabelle)
* **Bedeutung:** Drückt Modulabhängigkeiten aus. Ein Modul kann ein anderes Modul als Voraussetzung haben.
* **Attribute:**
  * `id` (`id`): Eindeutige ID der Regelung.
  * `prerequisiteMode` (`prerequisite_mode`): Wie streng die Voraussetzung ist. **ENUM** `PrerequisiteMode`:
    * `NOTWENDIG`: notwendige Voraussetzung (NV), muss in einem früheren Semester liegen
    * `EMPFOHLEN`: empfohlene Voraussetzung (EV), nur ein Hinweis
    * `NOTWENDIG_ABER_IM_SELBEN_SEMESTER_ERLAUBT`: wie `NOTWENDIG`, darf aber auch im selben Semester liegen (z. B. Bachelorarbeit für das Kolloquium)
  * `predecessorModule` (`fk_predecessor_module_number`): Das Modul, das vorher absolviert werden muss (Vorgänger). Verweist auf `modules.module_number`.
  * `successorModule` (`fk_successor_module_number`): Das Modul, das die Voraussetzung hat (Nachfolger). Verweist auf `modules.module_number`.
  * *Constraint:* Die Kombination aus `fk_successor_module_number` und `fk_predecessor_module_number` ist einzigartig (`Unique`).

#### `EctsPrerequisite` (Klasse) / `module_ects_prerequisites` (Tabelle)
* **Bedeutung:** Eine Voraussetzung, die kein Modul ist, sondern eine Mindestanzahl an ECTS (z. B. Bachelorarbeit braucht 141 ECTS). Eigene Tabelle, damit in `module_prerequisites` der Vorgänger nie leer ist.
* **Attribute:**
  * `id` (`id`): Eindeutige ID der Regelung.
  * `studyModule` (`fk_module_number`): Das Modul, das die ECTS voraussetzt. Verweist auf `modules.module_number`.
  * `minimumEcts` (`minimum_ects`): So viele ECTS müssen vorher erreicht sein.
  * `prerequisiteMode` (`prerequisite_mode`): Wie bei `Prerequisite` (dasselbe **ENUM** `PrerequisiteMode`).
  * *Constraint:* Die Kombination aus `fk_module_number` und `prerequisite_mode` ist einzigartig (`Unique`): pro Modul höchstens eine NOTWENDIG- und eine EMPFOHLEN-Grenze.

---

### 4. Durchführung & Semesterplanung (Execution & Planning)

#### `Semester` (Klasse) / `semesters` (Tabelle)
* **Bedeutung:** Ein konkreter Zeitraum in der Realität (z. B. "Wintersemester 2026/27").
* **Attribute:**
  * `id` (`id`): Eindeutiger Primärschlüssel.
  * cycle`(`cycle`): WISE, SOSE, SONST wie im StuyModule (dasselbe **ENUM**)
  * `year` (`year`): Das Kalenderjahr.
  * `startDate` (`start_date`): Beginn des Semesters (`LocalDate` als Wertetyp).
  * `endDate` (`end_date`): Ende des Semesters (`LocalDate` als WerteTyp ).
  * *Constraint:* Die Kombination aus `cycel` und `year` ist einzigartig (`Unique`).

#### `ModuleOffering` (Klasse) / `module_offerings` (Tabelle)
* **Bedeutung:** Das **Modulangebot**. Die konkrete Instanz eines Moduls, die in einem bestimmten Semester stattfindet.
* **Attribute:**
  * `id` (`id`): Eindeutiger Primärschlüssel.
  * `examType` (`exam_type`): kann null sein, weil später im FE kann befüllt werden 
  * `studyModule(.id)` (`fk_module_id`): Fremdschlüssel auf das abstrakte Modul.
  * `semester(.id)` (`fk_semester_id`): Fremdschlüssel auf das Semester, in dem es stattfindet.
  * *Constraint:* Die Kombination aus `fk_module_id` und `fk_semester_id` ist einzigartig (`Unique`).

#### `LecturerAssignment` (Klasse) / `offering_lecturers` (Tabelle)
* **Bedeutung:** Die Lehrendenzuordnung. Verknüpft ein konkretes Modulangebot mit den Lehrenden, die es in dem Semester unterrichten.
* **Attribute:**
  * `moduleOffering(.id)` (`module_offering_id`): Fremdschlüssel auf das Modulangebot.
  * `lecturerId` (`lecturer_id`): Fremdschlüssel auf die lehrende Person.


#### `SemesterPlan` (Klasse) / `semester_plans` (Tabelle)
* **Bedeutung:** Der persönliche Semesterplan eines Users. Alle Rollen können planen. Hier plant der User, wie viele ECTS/SWS er in einem bestimmten Semester belegen möchte.
* **Attribute:**
  * `id` (`id`): Eindeutiger Primärschlüssel.
  * `targetEcts` (`target_ects`): Die gewünschte/geplante ECTS-Anzahl für dieses Semester, kann null sein (im FE kann ein Default Wert sein)
  * `targetWeeklyHours` (`target_weekly_hours`): Die gewünschte SWS-Anzahl, kann null sein (im FE kann ein Default Wert sein).
  * Constraint:* Die Kombination aus (fk_user_id, fk_semester_id) ist einzigartig (`Unique`).

 
**//TODO:** Naming nochmal anschauen 
  * `user(.id)` (`fk_user_id`): Fremdschlüssel auf den User, der dieser Plan gehört.
  * `semester(.id)` (`fk_semester_id`): Fremdschlüssel auf das betroffene Semester.

#### `Enrollment` (Klasse) / `enrollments` (Tabelle)
* **Bedeutung:** Die **Belegung**. Ein konkreter Eintrag im Plan eines Users, dass sie an einem bestimmten Modulangebot teilnimmt.
* **Attribute:**
  * `id` (`id`): Eindeutiger Primärschlüssel.
  * `semesterPlan(.id)` (`fk_semester_plan_id`): Fremdschlüssel zum übergeordneten Semesterplan.
  * `moduleOffering(.id)` (`fk_module_offering_id`): Fremdschlüssel zum belegten Modulangebot.
  * Constraint:* Die Kombination aus (fk_semester_plan_id, fk_module_offering_id) ist einzigartig (`Unique`).
* **Status (keine Spalte):** Wird aus den Prüfungsversuchen der Belegung errechnet (`EnrollmentStatusService`). **ENUM** `EnrollmentStatus`:
  * `BELEGT`: noch kein Prüfungsversuch
  * `BESTANDEN`: mindestens ein Versuch bestanden
  * `NICHT_BESTANDEN`: nur nicht bestandene Versuche
  * `OFFEN`: nur auf Modul-Ebene, wenn ein Modul gar keine Belegung hat (z. B. in der Voraussetzungsprüfung)
 

**//TODO: mit Statistiken besprechen und in Datenbank anpassen**
#### `ExamAttempt` (Klasse) / `exam_attempts` (Tabelle)
* **Bedeutung:** Ein konkreter **Prüfungsversuch** innerhalb einer Belegung (Fortlaufend gezählt: 1. Versuch, 2. Versuch etc.).
* **Attribute:**
  * `id` (`id`): Eindeutiger Primärschlüssel.
  * `attemptNumber` (`attempt_number`): Die Versuchsnummer (`Integer`).
  * `enrollment(.id)` (`fk_enrollment_id`): Fremdschlüssel zur zugehörigen Belegung.
  * `grade` (`grade`): Die erzielte Note (z. B. `1.3`, `BigDecimal`)., kann null sein
  * `status` (`status`): Der Modulstatus (z. B. "belegt", "bestanden", "nicht_bestanden", null). **ENUM**

---

## 🛠️ Wichtige Architektur-Richtlinien für JPA-Entitäten

1. **Strikte Trennung von ID-Generierung:** 
