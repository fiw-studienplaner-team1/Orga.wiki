<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Code Naming Conventions, Dictionary &amp; Meanings</h1>
<blockquote>
<p>Stand 25.12.2026</p>
</blockquote>
<p>🚨 <strong>MÜSSEN WIR FESTLEGEN</strong>: Diese Datei ist die <strong>Single Source of Truth</strong> für alle Benennungen im Quellcode und der Datenbank. Sie stellt sicher, dass das Team in Fachgesprächen, im Java-Code, in der REST-API und in der Datenbank exakt dieselben Begriffe verwendet.</p>
<h2>Allgemeine Formatierungsregeln</h2>
<ul>
<li><strong>Java-Klassen / Enums:</strong> <code>PascalCase</code> (z. B. <code>StudyModule</code>)</li>
<li><strong>Java-Felder / API-Properties (JSON):</strong> <code>camelCase</code> (z. B. <code>weeklyHours</code>)</li>
<li><strong>Datenbank (Tabellen &amp; Spalten):</strong> <code>snake_case</code> (z. B. <code>weekly_hours</code>) und ACHTUNG: Entity als EInzahl, aber der Name der Tabelle in Plural</li>
</ul>
<ul>
<li><a href="https://claude.ai/chat/336956ff-13b0-4722-bc1c-7421f5365d3f#1-benutzerverwaltung--rollen-user-management">1. Benutzerverwaltung &amp; Rollen (User Management)</a>
<ul>
<li><a href="https://claude.ai/chat/336956ff-13b0-4722-bc1c-7421f5365d3f#user-klasse--users-tabelle"><code>User</code> (Klasse) / <code>users</code> (Tabelle)</a></li>
<li><a href="https://claude.ai/chat/336956ff-13b0-4722-bc1c-7421f5365d3f#student-klasse--students-tabelle"><code>Student</code> (Klasse) / <code>students</code> (Tabelle)</a></li>
<li><a href="https://claude.ai/chat/336956ff-13b0-4722-bc1c-7421f5365d3f#lecturer-klasse--lecturers-tabelle"><code>Lecturer</code> (Klasse) / <code>lecturers</code> (Tabelle)</a></li>
<li><a href="https://claude.ai/chat/336956ff-13b0-4722-bc1c-7421f5365d3f#role-enum--keine-eigene-tabelle"><code>Role</code> (Enum) / keine eigene Tabelle</a></li>
<li><a href="https://claude.ai/chat/336956ff-13b0-4722-bc1c-7421f5365d3f#userrole-entity--user_roles-tabelle"><code>UserRole</code> (Entity) / <code>user_roles</code> (Tabelle)</a></li>
</ul></li>
<li><a href="https://claude.ai/chat/336956ff-13b0-4722-bc1c-7421f5365d3f#2-ordnungen--strukturen-regulations">2. Ordnungen &amp; Strukturen (Regulations)</a>
<ul>
<li><a href="https://claude.ai/chat/336956ff-13b0-4722-bc1c-7421f5365d3f#studyprogram-klasse--study_programs-tabelle"><code>StudyProgram</code> (Klasse) / <code>study_programs</code> (Tabelle)</a></li>
<li><a href="https://claude.ai/chat/336956ff-13b0-4722-bc1c-7421f5365d3f#studyregulation-klasse--study_regulations-tabelle"><code>StudyRegulation</code> (Klasse) / <code>study_regulations</code> (Tabelle)</a></li>
<li><a href="https://claude.ai/chat/336956ff-13b0-4722-bc1c-7421f5365d3f#frameworkregulation-klasse--framework_regulations-tabelle"><code>FrameworkRegulation</code> (Klasse) / <code>framework_regulations</code> (Tabelle)</a></li>
</ul></li>
<li><a href="https://claude.ai/chat/336956ff-13b0-4722-bc1c-7421f5365d3f#3-module--voraussetzungen-course-catalog">3. Module &amp; Voraussetzungen (Course Catalog)</a>
<ul>
<li><a href="https://claude.ai/chat/336956ff-13b0-4722-bc1c-7421f5365d3f#studymodule-klasse--modules-tabelle"><code>StudyModule</code> (Klasse) / <code>modules</code> (Tabelle)</a></li>
<li><a href="https://claude.ai/chat/336956ff-13b0-4722-bc1c-7421f5365d3f#prerequisite-klasse--module_prerequisites-tabelle"><code>Prerequisite</code> (Klasse) / <code>module_prerequisites</code> (Tabelle)</a></li>
<li><a href="https://claude.ai/chat/336956ff-13b0-4722-bc1c-7421f5365d3f#ectsprerequisite-klasse--module_ects_prerequisites-tabelle"><code>EctsPrerequisite</code> (Klasse) / <code>module_ects_prerequisites</code> (Tabelle)</a></li>
</ul></li>
<li><a href="https://claude.ai/chat/336956ff-13b0-4722-bc1c-7421f5365d3f#4-durchf%C3%BChrung--semesterplanung-execution--planning">4. Durchführung &amp; Semesterplanung (Execution &amp; Planning)</a>
<ul>
<li><a href="https://claude.ai/chat/336956ff-13b0-4722-bc1c-7421f5365d3f#semester-klasse--semesters-tabelle"><code>Semester</code> (Klasse) / <code>semesters</code> (Tabelle)</a></li>
<li><a href="https://claude.ai/chat/336956ff-13b0-4722-bc1c-7421f5365d3f#moduleoffering-klasse--module_offerings-tabelle"><code>ModuleOffering</code> (Klasse) / <code>module_offerings</code> (Tabelle)</a></li>
<li><a href="https://claude.ai/chat/336956ff-13b0-4722-bc1c-7421f5365d3f#lecturerassignment-klasse--offering_lecturers-tabelle"><code>LecturerAssignment</code> (Klasse) / <code>offering_lecturers</code> (Tabelle)</a></li>
<li><a href="https://claude.ai/chat/336956ff-13b0-4722-bc1c-7421f5365d3f#semesterplan-klasse--semester_plans-tabelle"><code>SemesterPlan</code> (Klasse) / <code>semester_plans</code> (Tabelle)</a></li>
<li><a href="https://claude.ai/chat/336956ff-13b0-4722-bc1c-7421f5365d3f#enrollment-klasse--enrollments-tabelle"><code>Enrollment</code> (Klasse) / <code>enrollments</code> (Tabelle)</a></li>
<li><a href="https://claude.ai/chat/336956ff-13b0-4722-bc1c-7421f5365d3f#examattempt-klasse--exam_attempts-tabelle"><code>ExamAttempt</code> (Klasse) / <code>exam_attempts</code> (Tabelle)</a></li>
</ul></li>
<li><a href="https://claude.ai/chat/336956ff-13b0-4722-bc1c-7421f5365d3f#5-enums-feste-wertelisten">5. Enums (feste Wertelisten)</a></li>
<li><a href="https://claude.ai/chat/336956ff-13b0-4722-bc1c-7421f5365d3f#6-berechnete-werte-nicht-gespeichert">6. Berechnete Werte (nicht gespeichert)</a></li>
</ul>
<hr>
<h2>📖 Das vollständige Projekthandbuch (Dictionary)</h2>
<h3>1. Benutzerverwaltung &amp; Rollen (User Management)</h3>
<h4><code>User</code> (Klasse) / <code>users</code> (Tabelle)</h4>
<ul>
<li><strong>Bedeutung:</strong> Die gemeinsame Basis-Tabelle für alle Personen im System. Sie hält die zentralen Login- und Accountdaten, um Redundanzen zu vermeiden.</li>
<li><strong>Attribute:</strong>
<ul>
<li><code>id</code> (<code>id</code>): Eindeutiger, numerischer Primärschlüssel.</li>
<li><code>emailAddress</code> (<code>email_address</code>): E-Mail-Adresse für den Login (Eindeutig).</li>
<li><code>username</code> (<code>username</code>): Der Benutzername im System.</li>
<li><code>password</code> (<code>password</code>): Das verschlüsselte Passwort (Hash).</li>
<li><code>createdAt</code> (<code>created_at</code>): Zeitstempel der Registrierung.</li>
<li><code>archivedAt</code> (<code>archived_at</code>): Datum der Archivierung (Soft-Delete, falls der Account inaktiv ist).</li>
<li><code>lastLogin</code> (<code>last_login</code>): Zeitstempel des letzten erfolgreichen Logins.</li>
<li><code>userRoles</code> (keine eigene Spalte): Die Rollen des Kontos, mindestens eine. Siehe <code>UserRole</code>.</li>
</ul></li>
</ul>
<h4><code>Student</code> (Klasse) / <code>students</code> (Tabelle)</h4>
<ul>
<li><strong>Bedeutung:</strong> Erweitert den <code>User</code> um spezifische Daten für Studierende. Steht in einer <code>1:0..1</code> Beziehung zu <code>User</code>.</li>
<li><strong>Attribute:</strong>
<ul>
<li><code>id</code> (<code>fk_user_id</code>): Primärschlüssel und gleichzeitig Fremdschlüssel auf <code>User</code> (<code>@MapsId</code>). Die ID einer Studentin ist also ihre User-ID.</li>
<li><code>studyMode</code> (<code>study_mode</code>): Studienform, <strong>ENUM</strong> <code>StudyMode</code> (<code>VOLLZEIT</code>, <code>TEILZEIT</code>). Dient vor allem der Statistik für Lehrende und ändert die Regelstudienzeit nicht.</li>
<li><code>matriculationSemester</code> (<code>matriculation_semester</code>): Das Startsemester (Studienbeginn). Fremdschlüssel auf <code>Semester</code>, wird bei der Registrierung angegeben, Pflichtfeld.</li>
<li><code>regulationVersion</code> (<code>fk_regulation_version_id</code>): Fremdschlüssel auf die Studienordnung (<code>StuPO</code>), nach der studiert wird. Vorerst nur eine ID, später <code>@ManyToOne</code> auf <code>StudyRegulation</code>.</li>
</ul></li>
<li><strong>Nicht gespeichert, sondern berechnet:</strong>
<ul>
<li><strong>Fachsemester:</strong> wird aus <code>matriculationSemester</code> und dem heutigen Datum berechnet und nie gespeichert, damit es zu jedem Semesterwechsel automatisch stimmt (#129).</li>
</ul></li>
<li><strong>Bewusst nicht vorhanden:</strong> Matrikelnummer (Entscheidung 03.12.2026: wird bei der Registrierung nicht abgefragt).</li>
</ul>
<h4><code>Lecturer</code> (Klasse) / <code>lecturers</code> (Tabelle)</h4>
<ul>
<li><strong>Bedeutung:</strong> Erweitert den <code>User</code> um spezifische Daten für das Lehrpersonal. Steht in einer <code>1:0..1</code> Beziehung zu <code>User</code>.</li>
<li><strong>Stand:</strong> Noch nicht umgesetzt, kommt mit dem Profil für Lehrende (#124, #231). Bis dahin gibt es nur die Rolle <code>LECTURER</code>.</li>
<li><strong>Attribute:</strong>
<ul>
<li><code>id</code> (<code>fk_user_id</code>): Primärschlüssel und gleichzeitig Fremdschlüssel auf <code>User</code>.</li>
<li><code>lastName</code> (<code>last_name</code>): Der Nachname der lehrenden Person.</li>
<li><code>title</code> (<code>title</code>): Akademischer Titel (z. B. "Prof. Dr.").</li>
<li><code>officeHours</code> (<code>office_hours</code>): Sprechzeiten der lehrenden Person.</li>
<li><code>officeLocation</code> (<code>office_location</code>): Raum/Ort der Sprechstunde (z. B. "WH C543").</li>
</ul></li>
</ul>
<h4><code>Role</code> (Enum) / keine eigene Tabelle</h4>
<ul>
<li><strong>Bedeutung:</strong> Die Rollen im System. Feste Werte, deshalb ein Enum und keine Entity (wie <code>Cycle</code> und <code>StudyMode</code>).</li>
<li><strong>Werte:</strong> <code>STUDENT</code>, <code>LECTURER</code>, <code>ADMIN</code></li>
<li><strong>Warum ein Enum?</strong>
<ul>
<li>Die Rollen stehen fest und haben keine eigenen Daten.</li>
<li>Eine neue Rolle braucht sowieso neuen Code (Menüpunkte, Startseite, Zugriffsregeln).</li>
<li>Eine Tabelle weniger, und Rollen müssen nicht erst aus der Datenbank geladen werden.</li>
</ul></li>
<li><strong>Was trotzdem geht:</strong>
<ul>
<li>Ein Konto kann mehrere Rollen haben.</li>
<li>Admins können Konten später Rollen zuweisen (#118), aber keine neuen Rollen anlegen.</li>
<li>Statistiken lassen sich nach Rolle filtern (z. B. alle Konten mit <code>STUDENT</code> oder nur Konten, die ausschließlich diese Rolle haben). Welche Regel gilt, klären wir in der Statistik-Story.</li>
</ul></li>
<li><strong>Wann wäre eine Entity besser?</strong> Wenn Admins selbst neue Rollen anlegen sollen oder Rollen eigene Daten bekommen, z. B. einzeln einstellbare Berechtigungen.</li>
</ul>
<h4><code>UserRole</code> (Entity) / <code>user_roles</code> (Tabelle)</h4>
<ul>
<li><strong>Bedeutung:</strong> Welches Konto welche Rolle seit wann hat. Ein Konto kann mehrere Rollen haben. Welche Rollen es gibt, legt das Enum <code>Role</code> fest.</li>
<li><strong>Attribute:</strong>
<ul>
<li><code>id</code> (<code>id</code>): Eindeutiger Primärschlüssel.</li>
<li><code>user(.id)</code> (<code>fk_user_id</code>): Fremdschlüssel auf den User.</li>
<li><code>role</code> (<code>role</code>): Die Rolle als Enum-Wert (<code>STUDENT</code>, <code>LECTURER</code>, <code>ADMIN</code>).</li>
<li><code>assignedAt</code> (<code>assigned_at</code>): Seit wann das Konto die Rolle hat.</li>
</ul></li>
<li><em>Constraint:</em> Die Kombination aus <code>fk_user_id</code> und <code>role</code> ist einzigartig (<code>Unique</code>).</li>
</ul>
<hr>
<h3>2. Ordnungen &amp; Strukturen (Regulations)</h3>
<h4><code>StudyProgram</code> (Klasse) / <code>study_programs</code> (Tabelle)</h4>
<ul>
<li><strong>Bedeutung:</strong> Repräsentiert einen angebotenen Studiengang (z. B. "Frauenstudiengang Informatik und Wirtschaft").</li>
<li><strong>Attribute:</strong>
<ul>
<li><code>id</code> (<code>study_program_id</code>): Eindeutige ID des Studiengangs.</li>
<li><code>name</code> (<code>name</code>): Name des Studiengangs.</li>
<li><code>degree</code> (<code>degree</code>): Angestrebter Abschluss (z. B. "Bachelor of Science").</li>
<li><code>validFrom</code> (<code>valid_from</code>): Datum, ab wann der Studiengang angeboten wird.</li>
<li><code>validTo</code> (<code>valid_to</code>): Datum, ab wann der Studiengang ausläuft.</li>
</ul></li>
</ul>
<h4><code>StudyRegulation</code> (Klasse) / <code>study_regulations</code> (Tabelle)</h4>
<ul>
<li><strong>Bedeutung:</strong> Die Studien- und Prüfungsordnung (<strong>StuPO</strong>). Sie bestimmt die Regeln und Pflichtmodule für einen Jahrgang.</li>
<li><strong>Attribute:</strong>
<ul>
<li><code>id</code> (<code>study_regulation_id</code>): Eindeutige ID der StuPO-Version.</li>
<li><code>title</code> (<code>title</code>): Bezeichnung der StuPO (z. B. "StuPO 2024").</li>
<li><code>standardPeriodOfStudy</code> (<code>standard_period_of_study</code>): Regelstudienzeit (z. B. "6 Semester").</li>
<li><code>totalEcts</code> (<code>total_ects</code>): Gesamtzahl der zu erreichenden Leistungspunkte (z. B. 180).</li>
<li><code>validFrom</code> (<code>valid_from</code>): Gültigkeitsbeginn dieser StuPO-Version.</li>
<li><code>validTo</code> (<code>valid_to</code>): Gültigkeitsende dieser StuPO-Version.</li>
<li><code>studyProgramId</code> (<code>study_program_id</code>): Fremdschlüssel zum zugehörigen Studiengang.</li>
<li><code>frameworkRegulationId</code> (<code>framework_regulation_id</code>): Fremdschlüssel zur übergeordneten Rahmenordnung.</li>
</ul></li>
</ul>
<h4><code>FrameworkRegulation</code> (Klasse) / <code>framework_regulations</code> (Tabelle)</h4>
<ul>
<li><strong>Bedeutung:</strong> Die Rahmenstudien- und Prüfungsordnung (<strong>RStPO</strong>). Übergeordnete gesetzliche Regeln der Hochschule.</li>
<li><strong>Attribute:</strong>
<ul>
<li><code>id</code> (<code>framework_regulation_id</code>): Eindeutige ID der RStPO-Version.</li>
<li><code>title</code> (<code>title</code>): Bezeichnung (z. B. "RStPO 2021").</li>
<li><code>validFrom</code> (<code>valid_from</code>): Gültigkeitsbeginn.</li>
<li><code>validTo</code> (<code>valid_to</code>): Gültigkeitsende.</li>
</ul></li>
</ul>
<hr>
<h3>3. Module &amp; Voraussetzungen</h3>
<h4><code>StudyModule</code> (Klasse) / <code>modules</code> (Tabelle)</h4>
<ul>
<li><strong>Bedeutung:</strong> Ein abstraktes Modul laut Studienordnung (z. B. "Programmierung 1"). Es existiert unabhängig davon, ob es in einem bestimmten Semester stattfindet. StudyModul ist nur in der Entität so benannt. Überall anders ist es Module.</li>
<li><strong>Attribute:</strong>
<ul>
<li><code>id</code> (<code>id</code>): Long in Java, Big_Int in Datenbank</li>
<li><code>name</code> (<code>name</code>): Name des Moduls. (dazu gehören auch AWE, Praktikum, Bachelorarbeit)</li>
<li><code>shortName</code> (<code>short_name</code>): Kurzname des Moduls für die Anzeige (z. B. "Prog1", "DB").</li>
<li><code>moduleNumber</code> (<code>module_number</code>): String, fachliches Kürzel (z. B. "B31"). Eindeutig (<code>unique</code>) und Pflicht (<code>not null</code>).</li>
<li><code>moduleType</code> (<code>module_type</code>): Die Art des Moduls (PFLICHT, WAHLPFLICHT). <strong>ENUM</strong></li>
<li><code>ects</code> (<code>ects</code>): Die Leistungspunkte bei erfolgreichem Bestehen.</li>
<li><code>weeklyHours</code> (<code>weekly_hours</code>): Semesterwochenstunden (Präsenzzeit).</li>
<li><code>recommendedSemester</code> (<code>recommended_semester</code>): Das Semester, in dem das Modul laut StuPO gehört (Regelsemester).</li>
<li><code>moduleForm</code> (<code>module_form</code>): Form der Lehrveranstaltung laut Studienplanübersicht der StuPO: <code>SL</code>, <code>PCÜ</code>, <code>PÜ</code>, <code>PS</code>, die Kombinationen <code>SL_PCÜ</code> und <code>SL_PÜ</code> (in der StuPO "SL/PCÜ" bzw. "SL/PÜ"), <code>PRAKTIKUM</code> (Fachpraktikum) und <code>BA</code> (Bachelorarbeit, Bachelorseminar und Abschlusskolloquium). Kann <code>null</code> sein, wenn die StuPO keine Form angibt (z. B. B35). <strong>ENUM</strong></li>
<li><code>cycle</code>(<code>cycle</code>): WISE, SOSE, SONST, Semester Rotation, mit Kommentar drin, dass ist des Turnus für Modul und Semester benutzt.  <strong>ENUM</strong></li>
<li><code>moduleDescription</code> (keine eigene Spalte): Modulbeschreibung, siehe <code>ModuleDescription</code>. Mit <code>@Embedded</code> eingebunden, die vier Felder liegen als eigene Spalten direkt in <code>modules</code>.</li>
<li><code>gradable</code> (<code>gradable</code>): Ob das Modul benotet wird (<code>boolean</code>, Pflicht). <code>true</code> = Note 1,0–5,0, <code>false</code> = nur bestanden / nicht bestanden. Wird auch in <code>GET /modules</code> und <code>GET /modules/{id}</code> mitgeliefert (#230).</li>
</ul></li>
</ul>
<p><strong>//TODO: Später sobald wir es brauchen:</strong></p>
<ul>
<li><code>validFrom</code> (<code>valid_from</code>): Gültigkeitsbeginn des Moduls in der StuPO.</li>
<li><code>validTo</code> (<code>valid_to</code>): Gültigkeitsende des Moduls.</li>
<li><code>stupo.id</code> (<code>id</code>): Fremdschlüssel auf die zugehörige StuPO.</li>
</ul>
<h4><code>ModuleDescription</code> (Klasse, <code>@Embeddable</code>) / keine eigene Tabelle</h4>
<ul>
<li><strong>Bedeutung:</strong> Die Modulbeschreibung, nach der StuPO 2024 aufbereitet. Keine eigene Entität und keine eigene Tabelle: Die Felder werden als Spalten in <code>modules</code> gespeichert. Im Code ist sie trotzdem eine eigene Klasse, damit <code>StudyModule</code> übersichtlich bleibt.</li>
<li><strong>Attribute:</strong> Alle Felder sind <code>String</code> (<code>varchar(2000)</code>). Ein Feld enthält mehrere Stichpunkte, getrennt durch Zeilenumbrüche. Die Felder können <code>null</code> sein.
<ul>
<li><code>learningContent</code> (<code>learning_content</code>): Lerninhalte. Was lerne ich in dem Modul?</li>
<li><code>tools</code> (<code>tools</code>): Werkzeuge. Mit welchen Werkzeugen, Sprachen oder Technologien wird gearbeitet? Bleibt leer, wenn die StuPO keine nennt.</li>
<li><code>practicalSkills</code> (<code>practical_skills</code>): Praxis. Was macht man im Modul praktisch?</li>
<li><code>methodologicalCompetence</code> (<code>methodological_competence</code>): Methodenkompetenz, inklusive Soft Skills wie Teamarbeit und Präsentieren.</li>
</ul></li>
<li><strong>Im API:</strong> Die Beschreibung gibt es nur über <code>GET /modules/{id}/details</code> (<code>ModuleDetailResponseDTO</code>). Der <code>ModuleDescriptionMapper</code> zerlegt die Texte dort in <code>List&lt;String&gt;</code> (<code>ModuleDescriptionDTO</code>). Ist ein Feld leer, kommt eine leere Liste. <code>GET /modules</code> und <code>GET /modules/{id}</code> liefern die Beschreibung nicht mit.</li>
</ul>
<h4><code>Prerequisite</code> (Klasse) / <code>module_prerequisites</code> (Tabelle)</h4>
<ul>
<li><strong>Bedeutung:</strong> Drückt Modulabhängigkeiten aus. Ein Modul kann ein anderes Modul als Voraussetzung haben.</li>
<li><strong>Attribute:</strong>
<ul>
<li><code>id</code> (<code>id</code>): Eindeutige ID der Regelung.</li>
<li><code>prerequisiteMode</code> (<code>prerequisite_mode</code>): Wie streng die Voraussetzung ist. <strong>ENUM</strong> <code>PrerequisiteMode</code>:
<ul>
<li><code>NOTWENDIG</code>: notwendige Voraussetzung (NV), muss in einem früheren Semester liegen</li>
<li><code>EMPFOHLEN</code>: empfohlene Voraussetzung (EV), nur ein Hinweis</li>
<li><code>NOTWENDIG_ABER_IM_SELBEN_SEMESTER_ERLAUBT</code>: wie <code>NOTWENDIG</code>, darf aber auch im selben Semester liegen (z. B. Bachelorarbeit für das Kolloquium)</li>
</ul></li>
<li><code>predecessorModule</code> (<code>fk_predecessor_module_number</code>): Das Modul, das vorher absolviert werden muss (Vorgänger). Verweist auf <code>modules.module_number</code>.</li>
<li><code>successorModule</code> (<code>fk_successor_module_number</code>): Das Modul, das die Voraussetzung hat (Nachfolger). Verweist auf <code>modules.module_number</code>.</li>
<li><em>Constraint:</em> Die Kombination aus <code>fk_successor_module_number</code> und <code>fk_predecessor_module_number</code> ist einzigartig (<code>Unique</code>).</li>
</ul></li>
</ul>
<h4><code>EctsPrerequisite</code> (Klasse) / <code>module_ects_prerequisites</code> (Tabelle)</h4>
<ul>
<li><strong>Bedeutung:</strong> Eine Voraussetzung, die kein Modul ist, sondern eine Mindestanzahl an ECTS (z. B. Bachelorarbeit braucht 141 ECTS). Eigene Tabelle, damit in <code>module_prerequisites</code> der Vorgänger nie leer ist.</li>
<li><strong>Attribute:</strong>
<ul>
<li><code>id</code> (<code>id</code>): Eindeutige ID der Regelung.</li>
<li><code>studyModule</code> (<code>fk_module_number</code>): Das Modul, das die ECTS voraussetzt. Verweist auf <code>modules.module_number</code>.</li>
<li><code>minimumEcts</code> (<code>minimum_ects</code>): So viele ECTS müssen vorher erreicht sein.</li>
<li><code>prerequisiteMode</code> (<code>prerequisite_mode</code>): Wie bei <code>Prerequisite</code> (dasselbe <strong>ENUM</strong> <code>PrerequisiteMode</code>).</li>
<li><em>Constraint:</em> Die Kombination aus <code>fk_module_number</code> und <code>prerequisite_mode</code> ist einzigartig (<code>Unique</code>): pro Modul höchstens eine NOTWENDIG- und eine EMPFOHLEN-Grenze.</li>
</ul></li>
</ul>
<hr>
<h3>4. Durchführung &amp; Semesterplanung (Execution &amp; Planning)</h3>
<h4><code>Semester</code> (Klasse) / <code>semesters</code> (Tabelle)</h4>
<ul>
<li><strong>Bedeutung:</strong> Ein konkreter Zeitraum in der Realität (z. B. "Wintersemester 2026/27"). Gilt für alle Userinnen gleich, nicht zu verwechseln mit dem Fachsemester einer Studentin.</li>
<li><strong>Attribute:</strong>
<ul>
<li><code>id</code> (<code>id</code>): Eindeutiger Primärschlüssel.</li>
<li><code>cycle</code> (<code>cycle</code>): <code>WISE</code> oder <code>SOSE</code> (dasselbe <strong>ENUM</strong> <code>Cycle</code> wie bei <code>StudyModule</code>; <code>SONST</code> ist für Semester nicht erlaubt).</li>
<li><code>year</code> (<code>year</code>): Das Kalenderjahr, in dem das Semester beginnt (WiSe 2026/27 = <code>WISE 2026</code>).</li>
<li><code>startDate</code> (<code>start_date</code>): Beginn des Semesters (<code>LocalDate</code>): SoSe 01.04., WiSe 01.10.</li>
<li><code>endDate</code> (<code>end_date</code>): Ende des Semesters (<code>LocalDate</code>): SoSe 30.09., WiSe 31.03. des Folgejahres.</li>
<li><em>Constraint:</em> Die Kombination aus <code>cycle</code> und <code>year</code> ist einzigartig (<code>Unique</code>).</li>
</ul></li>
<li><strong>Nicht gespeichert, sondern berechnet:</strong>
<ul>
<li><code>semesterLabel</code>: Lesbare Bezeichnung, z. B. "SoSe 2027" oder "WiSe 2026/27" (<code>getSemesterLabel()</code>).</li>
</ul></li>
<li><strong>Entstehung:</strong> Semester haben keinen eigenen Endpunkt. Sie werden über den <code>SemesterService</code> bei Bedarf angelegt (<code>getOrCreate</code>).</li>
</ul>
<h4><code>ModuleOffering</code> (Klasse) / <code>module_offerings</code> (Tabelle)</h4>
<ul>
<li><strong>Bedeutung:</strong> Das <strong>Modulangebot</strong>. Die konkrete Instanz eines Moduls, die in einem bestimmten Semester stattfindet.</li>
<li><strong>Attribute:</strong>
<ul>
<li><code>id</code> (<code>id</code>): Eindeutiger Primärschlüssel.</li>
<li><code>examType</code> (<code>exam_type</code>): kann null sein, weil später im FE kann befüllt werden</li>
<li><code>module(.id)</code> (<code>fk_module_id</code>): Fremdschlüssel auf das abstrakte Modul (<code>StudyModule</code>).</li>
<li><code>semester(.id)</code> (<code>fk_semester_id</code>): Fremdschlüssel auf das Semester, in dem es stattfindet.</li>
<li><em>Constraint:</em> Die Kombination aus <code>fk_module_id</code> und <code>fk_semester_id</code> ist einzigartig (<code>Unique</code>).</li>
</ul></li>
</ul>
<h4><code>LecturerAssignment</code> (Klasse) / <code>offering_lecturers</code> (Tabelle)</h4>
<ul>
<li><strong>Bedeutung:</strong> Die Lehrendenzuordnung. Verknüpft ein konkretes Modulangebot mit den Lehrenden, die es in dem Semester unterrichten.</li>
<li><strong>Attribute:</strong>
<ul>
<li><code>moduleOffering(.id)</code> (<code>module_offering_id</code>): Fremdschlüssel auf das Modulangebot.</li>
<li><code>lecturerId</code> (<code>lecturer_id</code>): Fremdschlüssel auf die lehrende Person.</li>
</ul></li>
</ul>
<h4><code>SemesterPlan</code> (Klasse) / <code>semester_plans</code> (Tabelle)</h4>
<ul>
<li><strong>Bedeutung:</strong> Der persönliche Semesterplan eines Users, im Modulplaner eine Karte. Alle Rollen können planen.</li>
<li><strong>Attribute:</strong>
<ul>
<li><code>id</code> (<code>id</code>): Eindeutiger Primärschlüssel.</li>
<li><code>targetEcts</code> (<code>target_ects</code>): Die gewünschte ECTS-Anzahl für dieses Semester, kann <code>null</code> sein (im FE kann ein Default-Wert stehen).</li>
<li><code>targetWeeklyHours</code> (<code>target_weekly_hours</code>): Die gewünschte SWS-Anzahl, kann <code>null</code> sein.</li>
<li><code>user(.id)</code> (<code>fk_user_id</code>): Fremdschlüssel auf den User, dem der Plan gehört.</li>
<li><code>semester(.id)</code> (<code>fk_semester_id</code>): Fremdschlüssel auf das Semester.</li>
<li><code>locked</code> (<code>locked</code>): Gesperrter Plan (<code>boolean</code>, Standard <code>false</code>). Einplanen, Verschieben und Entfernen von Modulen ist nicht möglich, und „Plan leeren“ überspringt ihn.</li>
<li><code>semesterPlanType</code> (<code>semester_plan_type</code>): Art des Semesters, <strong>ENUM</strong> <code>SemesterPlanType</code> (<code>REGULAER</code>, <code>URLAUB</code>, <code>AUSLAND</code>). Neue Pläne sind immer <code>REGULAER</code>.</li>
<li><em>Constraint:</em> Die Kombination aus (<code>fk_user_id</code>, <code>fk_semester_id</code>) ist einzigartig (<code>Unique</code>): pro User ein Plan je Semester.</li>
</ul></li>
</ul>
<h4><code>Enrollment</code> (Klasse) / <code>enrollments</code> (Tabelle)</h4>
<ul>
<li><strong>Bedeutung:</strong> Die <strong>Belegung</strong>. Ein konkreter Eintrag im Plan eines Users, dass sie an einem bestimmten Modulangebot teilnimmt.</li>
<li><strong>Attribute:</strong>
<ul>
<li><code>id</code> (<code>id</code>): Eindeutiger Primärschlüssel.</li>
<li><code>semesterPlan(.id)</code> (<code>fk_semester_plan_id</code>): Fremdschlüssel zum übergeordneten Semesterplan.</li>
<li><code>moduleOffering(.id)</code> (<code>fk_module_offering_id</code>): Fremdschlüssel zum belegten Modulangebot.</li>
<li>Constraint:* Die Kombination aus (fk_semester_plan_id, fk_module_offering_id) ist einzigartig (<code>Unique</code>).</li>
</ul></li>
<li><strong>Status (keine Spalte):</strong> Wird aus den Prüfungsversuchen der Belegung errechnet (<code>EnrollmentStatusService</code>). <strong>ENUM</strong> <code>EnrollmentStatus</code>:
<ul>
<li><code>BELEGT</code>: noch kein Prüfungsversuch</li>
<li><code>BESTANDEN</code>: mindestens ein Versuch bestanden</li>
<li><code>NICHT_BESTANDEN</code>: nur nicht bestandene Versuche</li>
<li><code>OFFEN</code>: nur auf Modul-Ebene, wenn ein Modul gar keine Belegung hat (z. B. in der Voraussetzungsprüfung)</li>
</ul></li>
</ul>
<h4><code>ExamAttempt</code> (Klasse) / <code>exam_attempts</code> (Tabelle)</h4>
<ul>
<li><strong>Bedeutung:</strong> Ein konkreter <strong>Prüfungsversuch</strong> innerhalb einer Belegung, fortlaufend gezählt (1. Versuch, 2. Versuch …). Höchstens 4 Versuche pro benotetem Modul (<code>MAX_ATTEMPTS</code> im <code>ExamAttemptService</code>).</li>
<li><strong>Attribute:</strong>
<ul>
<li><code>id</code> (<code>id</code>): Eindeutiger Primärschlüssel.</li>
<li><code>attemptNumber</code> (<code>attempt_number</code>): Die Versuchsnummer (<code>Integer</code>).</li>
<li><code>enrollment(.id)</code> (<code>fk_enrollment_id</code>): Fremdschlüssel zur zugehörigen Belegung.</li>
<li><code>grade</code> (<code>grade</code>): Die Note (<code>BigDecimal</code>, z. B. <code>1.3</code>). Nur bei benoteten Modulen, sonst <code>null</code>. Erlaubt sind nur die Werte aus dem <strong>ENUM</strong> <code>Grade</code>.</li>
<li><code>status</code> (<code>status</code>): Ergebnis dieses einen Versuchs, <strong>ENUM</strong> <code>ExamStatus</code> (<code>BESTANDEN</code>, <code>NICHT_BESTANDEN</code>), Pflicht. Bei benoteten Modulen aus der Note berechnet (bis 4,0 bestanden), bei unbenoteten von der Studentin angegeben.</li>
</ul></li>
</ul>
<hr>
<h3>5. Enums (feste Wertelisten)</h3>

Enum | Werte | Wo benutzt | Bedeutung
-- | -- | -- | --
Cycle | WISE, SOSE, SONST | StudyModule.cycle, Semester.cycle | Turnus. SONST nur bei Modulen ohne festen Rhythmus
ModuleType | PFLICHT, WAHLPFLICHT | StudyModule.moduleType | Art des Moduls
ModuleForm | SL, PCÜ, PÜ, PS, SL_PCÜ, SL_PÜ, PRAKTIKUM, BA | StudyModule.moduleForm | Lehrform laut StuPO
PrerequisiteMode | NOTWENDIG, EMPFOHLEN, NOTWENDIG_ABER_IM_SELBEN_SEMESTER_ERLAUBT | Prerequisite, EctsPrerequisite | Wie streng eine Voraussetzung ist
Role | STUDENT, LECTURER, ADMIN | UserRole.role | Rollen eines Kontos
StudyMode | VOLLZEIT, TEILZEIT | Student.studyMode | Studienform, vor allem für die Statistik
SemesterPlanType | REGULAER, URLAUB, AUSLAND | SemesterPlan.semesterPlanType | Art des Semesters
ExamStatus | BESTANDEN, NICHT_BESTANDEN | ExamAttempt.status | Ergebnis eines Prüfungsversuchs
Grade | EINS_NULL (1,0) … VIER_NULL (4,0), FUENF_NULL (5,0) | Prüfung der Note beim Eintragen | Erlaubte Noten; alles außer 5,0 ist bestanden
EnrollmentStatus | BELEGT, BESTANDEN, NICHT_BESTANDEN, OFFEN | berechnet, keine Spalte | Status einer Belegung (siehe Enrollment)
ModuleExamStatus | NOCH_NICHT_BESTANDEN, BESTANDEN, ENDGUELTIG_NICHT_BESTANDEN | berechnet, keine Spalte (ModuleExamOverviewDTO) | Status eines Moduls über alle Versuche (Seite „Prüfungsversuche“)


<hr>
<h2>🛠️ Wichtige Architektur-Richtlinien für JPA-Entitäten</h2>
<ol>
<li><strong>Strikte Trennung von ID-Generierung:</strong></li>
</ol></body></html><!--EndFragment-->
</body>
</html>