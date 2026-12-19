<p><strong>Status: Entwurf zur Abnahme durch das Team</strong>
Grundlage: StuPO 2024, Arbeitsversion der Modulbeschreibungen von Prof. Freiheit (<code>20241108_Modulbeschreibungen_jf.docx</code>), seine Antworten per Mail vom 16.12.2026 und die aktuelle <code>data.sql</code> aus PR #238.</p>
</blockquote>
<h2>Worum es geht</h2>
<p>Die Texte auf dieser Seite landen in der App in den Moduldetails. Sie sollen für Studierende <strong>verständlich</strong> sein, auch im ersten Semester. Die offiziellen Modulbeschreibungen sind dafür oft zu fachsprachlich.</p>
<p><strong>Schreibregeln, an die sich alle Texte halten:</strong></p>
<ul>
<li>Kurze Stichpunkte, ein Gedanke pro Zeile</li>
<li>Fachbegriffe bleiben, wenn man sie im Studium sowieso braucht, bekommen aber eine kurze Erklärung in Klammern</li>
<li>Konkret statt abstrakt: „Eine eigene Webanwendung bauen“ statt „Kompetenz zur Entwicklung von Webanwendungen“</li>
<li>Keine Anrede („du“/„Sie“) in den Stichpunkten, damit die Texte überall in der App passen</li>
</ul>
<h2>So funktioniert die Abnahme</h2>
<ol>
<li>Lies die Module durch, die dich betreffen (oder alle 🙂).</li>
<li>Passt ein Modul: Seite bearbeiten, bei <strong>Abgenommen</strong> <code>[ ]</code> zu <code>[x]</code> ändern und deinen Namen dahinterschreiben.</li>
<li>Passt etwas nicht: Schreib es direkt unter das Modul als <strong>Anmerkung</strong>, oder ändere den Text und schreib dazu, was du geändert hast.</li>
<li>Sind alle Module abgenommen, übernimmt eine Person die Texte in die <code>data.sql</code> (die <code>UPDATE modules SET … WHERE module_number = …</code>-Blöcke).</li>
</ol>
<p><strong>So passen die Abschnitte zur Datenbank:</strong></p>

Abschnitt auf dieser Seite | Spalte in modules
-- | --
Was du lernst | learning_content
Werkzeuge | tools
Das kannst du danach | practical_skills
So arbeitest du | methodological_competence
Prüfung | noch keine Spalte, siehe Offene Fragen


<p>„–“ bedeutet: Das Feld bleibt leer (<code>NULL</code>).</p>
<p><strong>Hinweis zur Prüfung:</strong> Die Prüfungsform ist die aus der Modulbeschreibung. Laut StuPO darf die Lehrkraft sie zu Semesterbeginn ändern, wenn sie das bis zum Ende der Belegfrist schriftlich bekannt gibt.</p>
<hr>
<h2>Inhalt</h2>
<ul>
<li><strong>1. Semester:</strong> <a href="https://claude.ai/chat/eec32978-8f04-4b25-a530-96339629f7ae#b11-programmierung-1">B11</a> · <a href="https://claude.ai/chat/eec32978-8f04-4b25-a530-96339629f7ae#b12-rechnerarchitekturbetriebssysteme">B12</a> · <a href="https://claude.ai/chat/eec32978-8f04-4b25-a530-96339629f7ae#b13-grundlegende-konzepte-der-informatik">B13</a> · <a href="https://claude.ai/chat/eec32978-8f04-4b25-a530-96339629f7ae#b14-bwl-1-grundlagen-der-bwl">B14</a> · <a href="https://claude.ai/chat/eec32978-8f04-4b25-a530-96339629f7ae#b15-mathematik-1">B15</a> · <a href="https://claude.ai/chat/eec32978-8f04-4b25-a530-96339629f7ae#b16-1-fremdsprache-1">B16</a></li>
<li><strong>2. Semester:</strong> <a href="https://claude.ai/chat/eec32978-8f04-4b25-a530-96339629f7ae#b21-programmierung-2">B21</a> · <a href="https://claude.ai/chat/eec32978-8f04-4b25-a530-96339629f7ae#b22-mathematik-2">B22</a> · <a href="https://claude.ai/chat/eec32978-8f04-4b25-a530-96339629f7ae#b23-software-engineering-1">B23</a> · <a href="https://claude.ai/chat/eec32978-8f04-4b25-a530-96339629f7ae#b24-webtechnologien">B24</a> · <a href="https://claude.ai/chat/eec32978-8f04-4b25-a530-96339629f7ae#b25-bwl-2-rechnungswesen">B25</a> · <a href="https://claude.ai/chat/eec32978-8f04-4b25-a530-96339629f7ae#b26-1-fremdsprache-2">B26</a></li>
<li><strong>3. Semester:</strong> <a href="https://claude.ai/chat/eec32978-8f04-4b25-a530-96339629f7ae#b31-data-science">B31</a> · <a href="https://claude.ai/chat/eec32978-8f04-4b25-a530-96339629f7ae#b32-software-engineering-2">B32</a> · <a href="https://claude.ai/chat/eec32978-8f04-4b25-a530-96339629f7ae#b33-datenbanksysteme">B33</a> · <a href="https://claude.ai/chat/eec32978-8f04-4b25-a530-96339629f7ae#b34-softwareentwicklungsprojekt">B34</a> · <a href="https://claude.ai/chat/eec32978-8f04-4b25-a530-96339629f7ae#b342-arbeitswelt-it">B34.2</a> · <a href="https://claude.ai/chat/eec32978-8f04-4b25-a530-96339629f7ae#b35-projektmanagement">B35</a></li>
<li><strong>4. Semester:</strong> <a href="https://claude.ai/chat/eec32978-8f04-4b25-a530-96339629f7ae#b41-und-b54-wahlpflichtmodul-wirtschafts-informatik-1-und-2">B41</a> · <a href="https://claude.ai/chat/eec32978-8f04-4b25-a530-96339629f7ae#b42-wissenschaftliches-schreiben">B42</a> · <a href="https://claude.ai/chat/eec32978-8f04-4b25-a530-96339629f7ae#b43-fachpraktikum">B43</a></li>
<li><strong>5. Semester:</strong> <a href="https://claude.ai/chat/eec32978-8f04-4b25-a530-96339629f7ae#b51-human-computer-interaction">B51</a> · <a href="https://claude.ai/chat/eec32978-8f04-4b25-a530-96339629f7ae#b52-verteilte-systeme">B52</a> · <a href="https://claude.ai/chat/eec32978-8f04-4b25-a530-96339629f7ae#b53-datenschutz-und-datensicherheit">B53</a> · <a href="https://claude.ai/chat/eec32978-8f04-4b25-a530-96339629f7ae#b41-und-b54-wahlpflichtmodul-wirtschafts-informatik-1-und-2">B54</a> · <a href="https://claude.ai/chat/eec32978-8f04-4b25-a530-96339629f7ae#b55-informatik-und-gesellschaft">B55</a> · <a href="https://claude.ai/chat/eec32978-8f04-4b25-a530-96339629f7ae#b56-projekte-in-der-wirtschaft">B56</a></li>
<li><strong>6. Semester:</strong> <a href="https://claude.ai/chat/eec32978-8f04-4b25-a530-96339629f7ae#b61-modellierung-von-informationssystemen">B61</a> · <a href="https://claude.ai/chat/eec32978-8f04-4b25-a530-96339629f7ae#b62-bwl-3-berufspraxis-it-wirtschaft">B62</a> · <a href="https://claude.ai/chat/eec32978-8f04-4b25-a530-96339629f7ae#b63-und-b64-awe-modul-1-und-2">B63/B64</a> · <a href="https://claude.ai/chat/eec32978-8f04-4b25-a530-96339629f7ae#b65-bachelorseminar-und-abschlusskolloquium">B65</a> · <a href="https://claude.ai/chat/eec32978-8f04-4b25-a530-96339629f7ae#b66-bachelorarbeit">B66</a></li>
<li><a href="https://claude.ai/chat/eec32978-8f04-4b25-a530-96339629f7ae#offene-fragen">Offene Fragen</a></li>
</ul>
<hr>
<h2>1. Semester</h2>
<h3>B11 Programmierung 1</h3>
<p><strong>Was du lernst</strong></p>
<ul>
<li>Die Grundbausteine jedes Programms: Variablen, Datentypen, Schleifen, Bedingungen und Methoden</li>
<li>Objektorientierung: Programme aus Klassen und Objekten aufbauen, Code mit Vererbung wiederverwenden und Daten mit Kapselung schützen</li>
<li>Einfache Datenstrukturen wie Arrays (Listen fester Länge) und Collections (flexible Listen und Mengen)</li>
<li>Was ein Algorithmus ist und wie man einschätzt, ob er schnell oder langsam ist</li>
</ul>
<p><strong>Werkzeuge</strong></p>
<ul>
<li>Java</li>
<li>Eine Entwicklungsumgebung (IDE), z. B. IntelliJ oder Eclipse</li>
<li>Debugger zum Fehlersuchen</li>
</ul>
<p><strong>Das kannst du danach</strong></p>
<ul>
<li>Eigene Programme schreiben, die Aufgaben lösen oder automatisieren</li>
<li>Fehler im Programm finden und so abfangen, dass es nicht abstürzt</li>
</ul>
<p><strong>So arbeitest du</strong></p>
<ul>
<li>Ein Problem in einzelne Schritte zerlegen und daraus einen Algorithmus machen</li>
<li>Systematisch nach Fehlern suchen (Debugging)</li>
</ul>
<p><strong>Prüfung:</strong> Klausur am Rechner (Programmieren, 90–120 Minuten). Vorher musst du 8–10 Übungsaufgaben abgeben, sie werden nicht benotet.</p>
<ul>
<li>[ ] Abgenommen von:</li>
</ul>
<hr>
<h3>B12 Rechnerarchitektur/Betriebssysteme</h3>
<p><strong>Was du lernst</strong></p>
<ul>
<li>Woraus ein Computer besteht (Prozessor, Arbeitsspeicher, Festplatte, Ein- und Ausgabegeräte) und wie die Teile zusammenarbeiten</li>
<li>Was ein Betriebssystem macht: Programme starten und verwalten, Speicher verteilen, Dateien organisieren</li>
<li>Wie ein Betriebssystem schützt, wer worauf zugreifen darf</li>
</ul>
<p><strong>Werkzeuge</strong></p>
<ul>
<li>Echte PC-Hardware</li>
</ul>
<p><strong>Das kannst du danach</strong></p>
<ul>
<li>Einen PC auseinander- und wieder zusammenbauen</li>
<li>Herausfinden, ob ein Problem an der Hardware oder an der Software liegt, und es beheben</li>
</ul>
<p><strong>So arbeitest du</strong></p>
<ul>
<li>Ein Problem Schritt für Schritt eingrenzen, bis die Ursache klar ist</li>
<li>Verschiedene Lösungen vergleichen und Vor- und Nachteile abwägen</li>
</ul>
<p><strong>Prüfung:</strong> Klausur am PC (ca. 90 Minuten). Vorher musst du die Übungsaufgaben abgeben, sie werden nicht benotet.</p>
<ul>
<li>[ ] Abgenommen von:</li>
</ul>
<hr>
<h3>B13 Grundlegende Konzepte der Informatik</h3>
<p><strong>Was du lernst</strong></p>
<ul>
<li>Die theoretischen Grundlagen der Informatik: Logik, Graphen (Punkte und Verbindungen, z. B. ein Straßennetz), formale Sprachen und Automaten (einfache Rechenmodelle)</li>
<li>Wie man Aussagen über Programme und Systeme beweist</li>
<li>Welche Probleme ein Computer grundsätzlich nicht lösen kann</li>
</ul>
<p><strong>Werkzeuge</strong>
–</p>
<p><strong>Das kannst du danach</strong></p>
<ul>
<li>Ein Problem aus der Praxis exakt (formal) beschreiben</li>
<li>Mit dieser Beschreibung zeigen, dass ein System bestimmte Eigenschaften hat</li>
<li>Ausrechnen, wie viel Aufwand ein einfacher Algorithmus hat</li>
</ul>
<p><strong>So arbeitest du</strong></p>
<ul>
<li>Erkennen, zu welcher Art von Problem eine Aufgabe gehört, und sie mit der passenden Methode lösen</li>
<li>Algorithmen danach vergleichen, wie schnell sie sind</li>
</ul>
<p><strong>Prüfung:</strong> Klausur (90 Minuten). Vorher musst du 80 % der wöchentlichen Hausaufgaben abgeben und am Algorithm-Slam teilnehmen, beides ohne Note.</p>
<ul>
<li>[ ] Abgenommen von:</li>
</ul>
<hr>
<h3>B14 BWL 1: Grundlagen der BWL</h3>
<p><strong>Was du lernst</strong></p>
<ul>
<li>Wie Unternehmen und Märkte funktionieren: Angebot und Nachfrage, Konjunktur, Wirtschaftspolitik</li>
<li>Wie Unternehmen aufgebaut und organisiert sind</li>
<li>Führung und Management: Welche Führungsstile es gibt und was dahintersteckt</li>
<li>Personal, Investition und Finanzierung</li>
<li>Wie in Produktion, Logistik und Dienstleistung Werte entstehen</li>
<li>Grundlagen des Marketings</li>
</ul>
<p><strong>Werkzeuge</strong>
–</p>
<p><strong>Das kannst du danach</strong></p>
<ul>
<li>Theorie aus dem Lehrbuch mit echten Beispielen und Studien verbinden</li>
</ul>
<p><strong>So arbeitest du</strong></p>
<ul>
<li>Im Team arbeiten</li>
<li>Wissenschaftlich recherchieren</li>
<li>Dir Wissen selbst erarbeiten und anderen erklären</li>
</ul>
<p><strong>Prüfung:</strong> Klausur (90 Minuten).</p>
<ul>
<li>[ ] Abgenommen von:</li>
</ul>
<hr>
<h3>B15 Mathematik 1</h3>
<p><strong>Was du lernst</strong></p>
<ul>
<li>Mengen, Relationen und Abbildungen: die Sprache, in der Mathe und Informatik Dinge beschreiben</li>
<li>Logik und Beweise, z. B. die vollständige Induktion (eine Aussage für alle Zahlen beweisen)</li>
<li>Teilbarkeit und Rechnen mit Resten, die Grundlage vieler Verschlüsselungen</li>
<li>Lineare Algebra: Vektoren und Matrizen</li>
<li>Wo Mathe in der Informatik steckt, z. B. in der RSA-Verschlüsselung</li>
</ul>
<p><strong>Werkzeuge</strong>
–</p>
<p><strong>Das kannst du danach</strong></p>
<ul>
<li>Mathe nutzen, um Algorithmen und Datenstrukturen zu entwickeln und zu bewerten</li>
<li>Verstehen, wie Verschlüsselung mathematisch funktioniert</li>
<li>Vektoren und Matrizen für Aufgaben aus Grafik und Datenverarbeitung einsetzen</li>
</ul>
<p><strong>So arbeitest du</strong></p>
<ul>
<li>Sauber beweisen und logisch argumentieren</li>
</ul>
<p><strong>Prüfung:</strong> Klausur (90 Minuten).</p>
<ul>
<li>[ ] Abgenommen von:</li>
</ul>
<hr>
<h3>B16 1. Fremdsprache 1</h3>
<p><strong>Was du lernst</strong></p>
<ul>
<li>Die Fachsprache für Technik oder Wirtschaft in einer Fremdsprache</li>
<li>Niveau je nach Sprache: Englisch B2.1 (Technik); Französisch, Russisch oder Spanisch B1.2 (Wirtschaft); Deutsch als Fremdsprache B2.2 (Technik oder Wirtschaft, nur mit ausländischer Hochschulzugangsberechtigung)</li>
</ul>
<p><strong>Werkzeuge</strong>
–</p>
<p><strong>Das kannst du danach</strong></p>
<ul>
<li>Fachtexte lesen und verstehen</li>
<li>Gespräche führen</li>
<li>Fachtexte schreiben</li>
<li>Über Fachthemen sprechen und präsentieren</li>
</ul>
<p><strong>So arbeitest du</strong></p>
<ul>
<li>Deinen Standpunkt zu einem Fachthema begründen und vertreten</li>
</ul>
<p><strong>Prüfung:</strong> Steht nicht in der Modulbeschreibung des Fachbereichs (vermutlich, weil die Sprachmodule zentral organisiert werden).</p>
<ul>
<li>[ ] Abgenommen von:</li>
</ul>
<hr>
<h2>2. Semester</h2>
<h3>B21 Programmierung 2</h3>
<p><strong>Was du lernst</strong></p>
<ul>
<li>Exceptions: wie Programme mit Fehlern umgehen, statt abzustürzen</li>
<li>Abstrakte Klassen und Interfaces: Baupläne, die festlegen, was eine Klasse können muss</li>
<li>Testen, vor allem Unit-Tests (kleine automatische Tests für einzelne Teile des Codes)</li>
<li>Grafische Benutzeroberflächen: Buttons, Fenster und was passiert, wenn man klickt</li>
</ul>
<p><strong>Werkzeuge</strong></p>
<ul>
<li>Java</li>
</ul>
<p><strong>Das kannst du danach</strong></p>
<ul>
<li>Eigene Exceptions schreiben, damit dein Programm robuster wird</li>
<li>Interfaces entwerfen und umsetzen</li>
<li>Eine komplette Anwendung mit Oberfläche planen, programmieren und testen</li>
</ul>
<p><strong>So arbeitest du</strong></p>
<ul>
<li>Programme systematisch testen</li>
</ul>
<p><strong>Prüfung:</strong> Klausur am Rechner (Programmieren, 90–120 Minuten). Vorher musst du 8–10 Übungsaufgaben abgeben, sie werden nicht benotet.</p>
<ul>
<li>[ ] Abgenommen von:</li>
</ul>
<hr>
<h3>B22 Mathematik 2</h3>
<p><strong>Was du lernst</strong></p>
<ul>
<li>Wahrscheinlichkeitsrechnung: wie wahrscheinlich etwas ist und wie man das berechnet</li>
<li>Statistik: Daten auswerten und beschreiben</li>
<li>Grundlagen der Differentialrechnung (Ableitungen)</li>
</ul>
<p><strong>Werkzeuge</strong>
–</p>
<p><strong>Das kannst du danach</strong></p>
<ul>
<li>Messdaten statistisch auswerten und mit Wahrscheinlichkeiten beschreiben</li>
<li>Mathe auf echte Fragen aus Data Science, Machine Learning und Wirtschaftsinformatik anwenden</li>
</ul>
<p><strong>So arbeitest du</strong></p>
<ul>
<li>Komplexe Probleme mit einem mathematischen Modell lösen</li>
<li>Daten statistisch auswerten und richtig deuten</li>
<li>Mathematisch argumentieren und beweisen</li>
</ul>
<p><strong>Prüfung:</strong> Klausur (90 Minuten). Vorher musst du zwei Hausaufgaben vorrechnen, ohne Note.</p>
<ul>
<li>[ ] Abgenommen von:</li>
</ul>
<hr>
<h3>B23 Software-Engineering 1</h3>
<p><strong>Was du lernst</strong></p>
<ul>
<li>Wie Software entsteht: von der Idee über Planung, Bau und Test bis zur Wartung</li>
<li>Anforderungen: herausfinden, was eine Software können soll und für wen (Stakeholder)</li>
<li>Software entwerfen: erst grob, dann im Detail</li>
<li>Was gute Software ausmacht und warum sich Ziele manchmal widersprechen (z. B. schnell vs. sicher)</li>
</ul>
<p><strong>Werkzeuge</strong>
–</p>
<p><strong>Das kannst du danach</strong></p>
<ul>
<li>Anforderungen sammeln, prüfen und sauber aufschreiben</li>
<li>Modelle zeichnen, die zeigen, wie eine Software aufgebaut ist und wie sie abläuft (z. B. UML)</li>
<li>Eine Software in sinnvolle Teile zerlegen</li>
<li>Testfälle formulieren</li>
</ul>
<p><strong>So arbeitest du</strong></p>
<ul>
<li>Agil mit Scrum entwickeln</li>
<li>Vorgehensmodelle vergleichen und das passende auswählen</li>
<li>Bewährte Lösungen für typische Probleme erkennen und nutzen (Entwurfsmuster)</li>
</ul>
<p><strong>Prüfung:</strong> Klausur (90 Minuten). Vorher musst du 80 % der wöchentlichen Hausaufgaben abgeben, ohne Note.</p>
<ul>
<li>[ ] Abgenommen von:</li>
</ul>
<hr>
<h3>B24 Webtechnologien</h3>
<p><strong>Was du lernst</strong></p>
<ul>
<li>Wie Internet und Web funktionieren</li>
<li>Client-Server-Prinzip: Der Browser (Client) fragt, der Server antwortet</li>
<li>Single-Page-Applications: Webseiten, die sich wie Apps anfühlen</li>
<li>REST-APIs: wie Frontend und Backend miteinander sprechen</li>
<li>Daten im Backend speichern, lesen, ändern und löschen (CRUD)</li>
</ul>
<p><strong>Werkzeuge</strong></p>
<ul>
<li>HTML, CSS und JavaScript</li>
<li>Angular</li>
<li>Node.js und Express.js</li>
<li>Datenbanken wie MongoDB</li>
</ul>
<p><strong>Das kannst du danach</strong></p>
<ul>
<li>Eine komplette Webanwendung mit Frontend, Backend und Datenbank programmieren</li>
<li>Webanwendungen für Laptop und Handy bereitstellen</li>
</ul>
<p><strong>So arbeitest du</strong></p>
<ul>
<li>Bestehende Webanwendungen systematisch untersuchen und testen</li>
</ul>
<p><strong>Prüfung:</strong> Du programmierst im Semester eine eigene Webanwendung (Frontend, Backend, Datenbank), stellst sie vor und sprichst über deinen Code (ca. 25 Minuten). Die Webanwendung ist 100 % der Note. Die Anforderungen gibt es zu Semesterbeginn.</p>
<ul>
<li>[ ] Abgenommen von:</li>
</ul>
<hr>
<h3>B25 BWL 2: Rechnungswesen</h3>
<p><strong>Was du lernst</strong></p>
<ul>
<li>Buchführung: wie ein Unternehmen jede Einnahme und Ausgabe festhält</li>
<li>Jahresabschluss: die Bilanz am Ende des Jahres</li>
<li>Kostenrechnung: was etwas wirklich kostet</li>
<li>Controlling: wie Unternehmen ihre Zahlen steuern</li>
</ul>
<p><strong>Werkzeuge</strong>
–</p>
<p><strong>Das kannst du danach</strong></p>
<ul>
<li>Buchungen aus verschiedenen Bereichen eines Unternehmens selbst machen</li>
<li>Beratungsleistungen in der Softwareentwicklung richtig verbuchen</li>
<li>Einen einfachen Jahresabschluss erstellen</li>
<li>Kosten berechnen, z. B. was die Herstellung eines Produkts kostet</li>
</ul>
<p><strong>So arbeitest du</strong></p>
<ul>
<li>Jahresabschlüsse lesen und verstehen</li>
<li>Die passende Methode wählen, um Kosten zu berechnen</li>
</ul>
<p><strong>Prüfung:</strong> E-Klausur (90 Minuten).</p>
<ul>
<li>[ ] Abgenommen von:</li>
</ul>
<hr>
<h3>B26 1. Fremdsprache 2</h3>
<p><strong>Was du lernst</strong></p>
<ul>
<li>Vertiefung der Fachsprache aus Fremdsprache 1, in derselben Sprache</li>
<li>Niveau je nach Sprache: Englisch B2.2 (Technik); Französisch, Russisch oder Spanisch B2.1 (Wirtschaft); Deutsch als Fremdsprache C1.1 (Technik oder Wirtschaft)</li>
</ul>
<p><strong>Werkzeuge</strong>
–</p>
<p><strong>Das kannst du danach</strong></p>
<ul>
<li>Auch schwierige Fachtexte lesen und verstehen</li>
<li>In Fachdiskussionen mitreden</li>
<li>Klar gegliederte Fachtexte schreiben</li>
<li>Fachthemen präsentieren</li>
</ul>
<p><strong>So arbeitest du</strong></p>
<ul>
<li>Deinen Standpunkt vertreten und Vor- und Nachteile verschiedener Ansätze benennen</li>
</ul>
<p><strong>Prüfung:</strong> Steht nicht in der Modulbeschreibung des Fachbereichs (vermutlich, weil die Sprachmodule zentral organisiert werden).</p>
<ul>
<li>[ ] Abgenommen von:</li>
</ul>
<hr>
<h2>3. Semester</h2>
<h3>B31 Data Science</h3>
<p><strong>Was du lernst</strong></p>
<ul>
<li>Was Data Science ist: aus Daten Wissen gewinnen</li>
<li>Machine Learning: Algorithmen, die aus Daten lernen</li>
<li>Statistische Methoden, um Daten zu analysieren und Vorhersagen zu treffen</li>
</ul>
<p><strong>Werkzeuge</strong></p>
<ul>
<li>Python</li>
</ul>
<p><strong>Das kannst du danach</strong></p>
<ul>
<li>Daten sammeln, aufräumen, umwandeln und auswerten</li>
<li>Ein Data-Science-Projekt von den Rohdaten bis zum Ergebnis durchziehen</li>
<li>Machine-Learning-Algorithmen auf echte Daten anwenden</li>
</ul>
<p><strong>So arbeitest du</strong></p>
<ul>
<li>Ergebnisse präsentieren und erklären</li>
<li>Kritisch prüfen, wie gut Daten und Modelle sind</li>
<li>Einschätzen, welche ethischen Folgen eine Datenanalyse haben kann</li>
</ul>
<p><strong>Prüfung:</strong> Klausur (90 Minuten).</p>
<ul>
<li>[ ] Abgenommen von:</li>
</ul>
<hr>
<h3>B32 Software-Engineering 2</h3>
<p><strong>Was du lernst</strong></p>
<ul>
<li>Moderne Software-Architekturen, z. B. Microservices (eine große Anwendung aus vielen kleinen Diensten)</li>
<li>Entwurfsmuster wie Singleton, Factory und Observer</li>
<li>Refactoring: Code verbessern, ohne dass sich sein Verhalten ändert</li>
<li>CI/CD und DevOps: Code automatisch testen und ausliefern</li>
<li>Login und Rechte: wer sich anmelden darf und was er dann darf</li>
</ul>
<p><strong>Werkzeuge</strong></p>
<ul>
<li>CI/CD-Pipelines</li>
<li>Cloud-Anbieter wie AWS oder Azure</li>
<li>Docker und Kubernetes (Software in Containern verpacken und betreiben)</li>
</ul>
<p><strong>Das kannst du danach</strong></p>
<ul>
<li>Neue Software entwerfen, programmieren und testen</li>
<li>Bestehende Software auf eine neue Architektur umbauen</li>
<li>Mit einer CI/CD-Pipeline arbeiten</li>
<li>Software in der Cloud und in Containern bereitstellen</li>
</ul>
<p><strong>So arbeitest du</strong></p>
<ul>
<li>Bestehenden Code analysieren und verbessern</li>
<li>Nach DevOps-Prinzipien arbeiten (Entwicklung und Betrieb gehen Hand in Hand)</li>
</ul>
<p><strong>Prüfung:</strong> E-Klausur (90 Minuten).</p>
<ul>
<li>[ ] Abgenommen von:</li>
</ul>
<hr>
<h3>B33 Datenbanksysteme</h3>
<p><strong>Was du lernst</strong></p>
<ul>
<li>Was Datenbanken sind und was sie können</li>
<li>ER-Diagramme: Daten und ihre Beziehungen als Bild planen</li>
<li>Relationale Algebra: die Mathe hinter Datenbankabfragen</li>
<li>Transaktionen: warum Daten auch bei Fehlern nicht kaputtgehen (ACID)</li>
</ul>
<p><strong>Werkzeuge</strong></p>
<ul>
<li>SQL</li>
<li>Ein Datenbanksystem, z. B. PostgreSQL</li>
</ul>
<p><strong>Das kannst du danach</strong></p>
<ul>
<li>Eine Datenbank als ER-Diagramm planen und in Tabellen übersetzen</li>
<li>Tabellen anlegen und Daten einfügen, abfragen und ändern</li>
<li>Regeln festlegen, damit nur gültige Daten in die Datenbank kommen (Constraints)</li>
</ul>
<p><strong>So arbeitest du</strong></p>
<ul>
<li>Tabellen so aufbauen, dass nichts doppelt gespeichert wird (Normalformen)</li>
<li>Abfragen logisch aufbauen</li>
</ul>
<p><strong>Prüfung:</strong> Klausur (90 Minuten). Vorher musst du 80 % der wöchentlichen Hausaufgaben abgeben, ohne Note.</p>
<ul>
<li>[ ] Abgenommen von:</li>
</ul>
<hr>
<h3>B34 Softwareentwicklungsprojekt</h3>
<p><strong>Was du lernst</strong></p>
<ul>
<li>Den kompletten Weg einer Software im Team: Anforderungen, Planung, Programmieren, Testen</li>
<li>Eine Anwendung mit Frontend, Backend und Datenbank entwerfen</li>
<li>Die eigene Software und ihre Schnittstellen dokumentieren</li>
<li>Agil im Team arbeiten</li>
</ul>
<p><strong>Werkzeuge</strong></p>
<ul>
<li>Team-Chats und Boards (z. B. GitHub Projects)</li>
<li>Moderne Frameworks</li>
</ul>
<p><strong>Das kannst du danach</strong></p>
<ul>
<li>Im Team eine echte Anwendung bauen, testen und online stellen</li>
<li>Eine REST-API dokumentieren</li>
<li>Eure Ergebnisse präsentieren und verteidigen</li>
</ul>
<p><strong>So arbeitest du</strong></p>
<ul>
<li>Teamregeln aufstellen und mit Feedback und Retros verbessern</li>
<li>Fragen im Team diskutieren und Lösungen gemeinsam abwägen</li>
<li>Aufgaben und Zuständigkeiten transparent auf einem Board pflegen</li>
</ul>
<p><strong>Prüfung:</strong> Dokumentation eures agilen Vorgehens sowie Abgabe und Präsentation der Projektergebnisse. Das Projekt wird benotet. Voraussetzung: Du hast <strong>Arbeitswelt IT</strong> (B34.2) bestanden.</p>
<ul>
<li>[ ] Abgenommen von:</li>
</ul>
<hr>
<h3>B34.2 Arbeitswelt IT</h3>
<p><strong>Was du lernst</strong></p>
<ul>
<li>Wie Arbeiten in der IT wirklich aussieht: bei Exkursionen in Unternehmen</li>
<li>Kontakte knüpfen: bei IT-Meetups, Konferenzen oder Treffen der Gesellschaft für Informatik</li>
<li>Von Menschen aus der IT-Branche lernen, z. B. durch Begleiten oder ein Interview</li>
<li>Abgleichen, was du im Studium lernst und was in der Praxis gebraucht wird (Technik, Abläufe, Methoden)</li>
</ul>
<p><strong>Werkzeuge</strong>
–</p>
<p><strong>Das kannst du danach</strong></p>
<ul>
<li>Verschiedene Arbeitsfelder und Projekte in der IT einschätzen</li>
<li>Typische Karrierewege kennen und Ideen für deine eigene Karriere entwickeln</li>
</ul>
<p><strong>So arbeitest du</strong></p>
<ul>
<li>Dein eigenes berufliches Netzwerk aufbauen und pflegen</li>
</ul>
<p><strong>Prüfung:</strong> Unbenotet, muss aber bestanden werden. Erst dann gibt es die Note für B34.</p>
<ul>
<li>[ ] Abgenommen von:</li>
</ul>
<hr>
<h3>B35 Projektmanagement</h3>
<p><strong>Was du lernst</strong></p>
<ul>
<li>Agile Methoden wie Scrum im Vergleich</li>
<li>Das agile Manifest, agile Prinzipien und den Scrum Guide</li>
<li>Welche Rollen es in agilen Projekten gibt (z. B. Product Owner, Scrum Master)</li>
<li>Anforderungen agil verwalten: Vorteile und typische Probleme</li>
<li>Lean: Verschwendung im Projekt erkennen und vermeiden</li>
<li>Motivation und Disziplin im Team</li>
<li>Meetings moderieren</li>
<li>Feedback geben und annehmen, gemeinsam zurückblicken (Reflexion)</li>
<li>Professionell mit Konflikten umgehen</li>
</ul>
<p><strong>Werkzeuge</strong></p>
<ul>
<li>Werkzeuge, um Anforderungen zu erfassen</li>
<li>Boards und Kollaborations-Tools</li>
</ul>
<p><strong>Das kannst du danach</strong></p>
<ul>
<li>Eine Vision und Ziele formulieren und prüfen, ob sie erreichbar sind</li>
<li>Anforderungen als Epics und User Stories aufschreiben und ordnen</li>
<li>Aufgaben und Zuständigkeiten auf einem Board pflegen</li>
</ul>
<p><strong>So arbeitest du</strong></p>
<ul>
<li>Agile Methoden wie Scrum anwenden</li>
<li>Teamregeln aufstellen und weiterentwickeln</li>
<li>Dein eigenes Handeln reflektieren und mit Feedback verbessern</li>
</ul>
<p><strong>Prüfung:</strong> Schriftliche Klausur zu agilem Projektmanagement (benotet). Voraussetzung: Du hast den Teil Konfliktmanagement und Mediation abgeschlossen (unbenotet).</p>
<ul>
<li>[ ] Abgenommen von:</li>
</ul>
<hr>
<h2>4. Semester</h2>
<h3>B41 und B54 Wahlpflichtmodul (Wirtschafts-)Informatik 1 und 2</h3>
<p><em>Beide Module haben dieselbe Beschreibung. Das erste Wahlpflichtmodul, das du belegst, zählt als B41, das zweite als B54 (Info von Prof. Freiheit).</em></p>
<p><strong>Was du lernst</strong></p>
<ul>
<li>Ein Thema deiner Wahl vertiefen</li>
<li>Zur Wahl stehen: Machine Learning, Deep Learning, Datenbanken und Datenstrukturen, Datenschutz und Datensicherheit, IT-Security, Programmierung mit Python, DevOps, Cloud Computing, Microservice-Architekturen, Ethik in der Informatik, Business Intelligence, Design Patterns, Progressive Web Apps, Besondere Kapitel der (Wirtschafts-)Informatik</li>
<li>Pro Semester werden je zwei dieser Themen angeboten</li>
</ul>
<p><strong>Werkzeuge</strong>
–</p>
<p><strong>Das kannst du danach</strong></p>
<ul>
<li>Schwierigere Probleme analysieren und Lösungswege entwickeln</li>
<li>Das Gelernte auf neue Fragen aus Praxis und Forschung anwenden</li>
</ul>
<p><strong>So arbeitest du</strong></p>
<ul>
<li>Die passenden Methoden und Werkzeuge kritisch auswählen</li>
<li>Selbst recherchieren, Wissen aufbereiten und präsentieren</li>
<li>Neue Trends kritisch einordnen</li>
</ul>
<p><strong>Prüfung:</strong> Klausur (90 Minuten). Beide Module werden benotet.</p>
<ul>
<li>[ ] Abgenommen von:</li>
</ul>
<hr>
<h3>B42 Wissenschaftliches Schreiben</h3>
<p><strong>Was du lernst</strong></p>
<ul>
<li>Wie wissenschaftliches Arbeiten funktioniert</li>
<li>Wie eine Bachelorarbeit aufgebaut ist</li>
<li>Forschungsmethoden wie Interviews und Umfragen</li>
</ul>
<p><strong>Werkzeuge</strong></p>
<ul>
<li>LaTeX (Textsatz für wissenschaftliche Arbeiten)</li>
<li>Literaturverwaltung, z. B. Citavi oder Zotero</li>
</ul>
<p><strong>Das kannst du danach</strong></p>
<ul>
<li>Ein Ziel, eine Forschungsfrage und Hypothesen formulieren</li>
<li>Eine Idee für deine Bachelorarbeit entwickeln und als Exposé (Plan der Arbeit) aufschreiben</li>
<li>Literatur gezielt suchen und richtig zitieren</li>
<li>Interviews und Umfragen planen, durchführen und auswerten</li>
<li>Klare wissenschaftliche Texte schreiben</li>
</ul>
<p><strong>So arbeitest du</strong></p>
<ul>
<li>Deine Arbeit und deinen Schreibprozess organisieren</li>
<li>Eigene Texte mit Feedback überarbeiten</li>
<li>Wissenschaftliche Präsentationen vorbereiten und halten</li>
</ul>
<p><strong>Prüfung:</strong> Du erarbeitest im Semester in mehreren Schritten ein Exposé: Thema und Forschungsfrage, Forschungsstand, Gliederung und Präsentation. Jeder Schritt zählt anteilig zur Note.</p>
<ul>
<li>[ ] Abgenommen von:</li>
</ul>
<hr>
<h3>B43 Fachpraktikum</h3>
<p><strong>Was du lernst</strong></p>
<ul>
<li>Wo und wie Informatik in Unternehmen eingesetzt wird</li>
<li>Typische Berufe in der Informatik</li>
<li>Wie technische, organisatorische, wirtschaftliche und soziale Abläufe in einem Betrieb zusammenhängen</li>
</ul>
<p><strong>Werkzeuge</strong>
–</p>
<p><strong>Das kannst du danach</strong></p>
<ul>
<li>In einem echten Projekt im Unternehmen mitarbeiten</li>
</ul>
<p><strong>So arbeitest du</strong></p>
<ul>
<li>Mit Kundinnen und Kunden an konkreten Themen zusammenarbeiten</li>
</ul>
<p><strong>Prüfung:</strong> Das Praktikum selbst (unbenotet). Voraussetzung: mindestens 60 ECTS.</p>
<ul>
<li>[ ] Abgenommen von:</li>
</ul>
<hr>
<h2>5. Semester</h2>
<h3>B51 Human Computer Interaction</h3>
<p><strong>Was du lernst</strong></p>
<ul>
<li>Wie Menschen mit Computern und Apps umgehen</li>
<li>Wie man testet, ob eine Oberfläche gut bedienbar ist, und welcher Test wann passt</li>
<li>Human-Centered Design: Software von Anfang an für die Menschen planen, die sie nutzen</li>
</ul>
<p><strong>Werkzeuge</strong></p>
<ul>
<li>Prototyping-Tools, z. B. Figma</li>
</ul>
<p><strong>Das kannst du danach</strong></p>
<ul>
<li>Eine gut bedienbare Oberfläche entwerfen und als Prototyp (klickbarer Entwurf) bauen</li>
<li>Oberflächen mit Nutzertests prüfen</li>
</ul>
<p><strong>So arbeitest du</strong></p>
<ul>
<li>Den passenden Test für eine Oberfläche auswählen</li>
<li>Nach Human-Centered Design vorgehen</li>
</ul>
<p><strong>Prüfung:</strong> Klausur und Vorstellung eines Prototyps (Teamarbeit). Vorher musst du die Hausarbeiten abgeben, ohne Note.</p>
<ul>
<li>[ ] Abgenommen von:</li>
</ul>
<hr>
<h3>B52 Verteilte Systeme</h3>
<p><strong>Was du lernst</strong></p>
<ul>
<li>Verteilte Systeme: Anwendungen, die auf vielen Rechnern gleichzeitig laufen</li>
<li>Wie diese Rechner miteinander kommunizieren</li>
<li>Wie sie sich abstimmen, z. B. wer was zuerst gemacht hat</li>
<li>Daten auf mehrere Rechner kopieren (Replikation) und trotzdem überall gleich halten (Konsistenz)</li>
<li>Grundlagen der Cloud am Beispiel eines Anbieters</li>
</ul>
<p><strong>Werkzeuge</strong></p>
<ul>
<li>Ein Cloud-Anbieter und seine Dienste</li>
</ul>
<p><strong>Das kannst du danach</strong></p>
<ul>
<li>Software auf mehreren Rechnern installieren, betreiben und verbessern</li>
<li>Cloud-Ressourcen einrichten und verwalten</li>
<li>Ein verteiltes System planen und umsetzen</li>
</ul>
<p><strong>So arbeitest du</strong></p>
<ul>
<li>Die passende Art der Kommunikation für eine Anforderung auswählen</li>
<li>Technische und organisatorische Probleme erkennen und lösen</li>
</ul>
<p><strong>Prüfung:</strong> Klausur (90 Minuten). Im Semester gibt es Übungen, sie werden nicht benotet.</p>
<ul>
<li>[ ] Abgenommen von:</li>
</ul>
<hr>
<h3>B53 Datenschutz und Datensicherheit</h3>
<p><strong>Was du lernst</strong></p>
<ul>
<li>Was IT-Sicherheit schützen soll: Vertraulichkeit, Integrität und Verfügbarkeit</li>
<li>Wie man Software von Anfang an sicher plant</li>
<li>Zugriffsrechte im Betriebssystem (Unix)</li>
<li>Verschlüsselung</li>
<li>Typische Angriffe auf Webanwendungen</li>
<li>Datenschutz nach DSGVO: Regeln für personenbezogene Daten</li>
</ul>
<p><strong>Werkzeuge</strong></p>
<ul>
<li>Antivirenprogramme</li>
</ul>
<p><strong>Das kannst du danach</strong></p>
<ul>
<li>Einfache Sicherheitslücken finden, die über Umwege Informationen verraten (Seitenkanäle)</li>
<li>Einschätzen, ob ein Antivirenprogramm gegen eine bestimmte Schadsoftware hilft</li>
</ul>
<p><strong>So arbeitest du</strong></p>
<ul>
<li>Sicherheitsrisiken einschätzen</li>
<li>Erkennen, was in Organisationen der IT-Sicherheit im Weg steht</li>
</ul>
<p><strong>Prüfung:</strong> Klausur (90 Minuten). Vorher musst du vier Übungsaufgaben bearbeiten.</p>
<ul>
<li>[ ] Abgenommen von:</li>
</ul>
<hr>
<h3>B54 Wahlpflichtmodul (Wirtschafts-)Informatik 2</h3>
<p>Siehe <a href="https://claude.ai/chat/eec32978-8f04-4b25-a530-96339629f7ae#b41-und-b54-wahlpflichtmodul-wirtschafts-informatik-1-und-2">B41 und B54</a>.</p>
<hr>
<h3>B55 Informatik und Gesellschaft</h3>
<p><strong>Was du lernst</strong></p>
<ul>
<li>Wo Informatik und Gesellschaft heute aneinandergeraten und wie darüber diskutiert wird</li>
<li>Wie die Digitalisierung das Leben Einzelner und der Gesellschaft verändert</li>
<li>Berufsethik und Recht in der Informatik</li>
</ul>
<p><strong>Werkzeuge</strong>
–</p>
<p><strong>Das kannst du danach</strong></p>
<ul>
<li>Über die gesellschaftliche Bedeutung von IT mitdiskutieren</li>
<li>Beim Entwickeln mitdenken, welche Folgen eine Software haben kann</li>
</ul>
<p><strong>So arbeitest du</strong></p>
<ul>
<li>Kritisch bewerten und diskutieren</li>
<li>Deine eigene Rolle und Verantwortung als Informatiker*in reflektieren</li>
</ul>
<p><strong>Prüfung:</strong> Benotete Hausarbeit. Außerdem: Termine vor- und nachbereiten und aktiv mitdiskutieren.</p>
<ul>
<li>[ ] Abgenommen von:</li>
</ul>
<hr>
<h3>B56 Projekte in der Wirtschaft</h3>
<p><strong>Was du lernst</strong></p>
<ul>
<li>Den kompletten Weg einer Software, diesmal für echte Kundinnen und Kunden</li>
<li>Anspruchsvollere Software-Architekturen entwerfen</li>
<li>Software und Schnittstellen dokumentieren</li>
<li>Verstehen, was Kundinnen und Kunden wirklich brauchen</li>
</ul>
<p><strong>Werkzeuge</strong></p>
<ul>
<li>Moderne Frameworks</li>
</ul>
<p><strong>Das kannst du danach</strong></p>
<ul>
<li>Mit einem externen Partner eine Software bauen, testen und ausliefern</li>
<li>Anforderungen an den Bedürfnissen der Kundschaft ausrichten</li>
<li>Eure Ergebnisse präsentieren und verteidigen</li>
</ul>
<p><strong>So arbeitest du</strong></p>
<ul>
<li>Professionell mit externen Partnern kommunizieren</li>
<li>Agil im Team entwickeln</li>
</ul>
<p><strong>Prüfung:</strong> Dokumentation eures agilen Vorgehens sowie Abgabe und Präsentation der Projektergebnisse. Voraussetzung: Du hast das Softwareentwicklungsprojekt (B34) bestanden.</p>
<ul>
<li>[ ] Abgenommen von:</li>
</ul>
<hr>
<h2>6. Semester</h2>
<h3>B61 Modellierung von Informationssystemen</h3>
<p><strong>Was du lernst</strong></p>
<ul>
<li>Was Modellierung ist: Abläufe und Systeme als Diagramm darstellen</li>
<li>Verschiedene Modellierungstechniken und wofür man sie nutzt</li>
<li>Woran man erkennt, ob ein Prozessmodell korrekt ist</li>
</ul>
<p><strong>Werkzeuge</strong></p>
<ul>
<li>BPMN (Standard-Notation, um Geschäftsprozesse zu zeichnen)</li>
</ul>
<p><strong>Das kannst du danach</strong></p>
<ul>
<li>Geschäftsprozesse mit BPMN modellieren</li>
<li>Nachweisen, dass ein Prozessmodell richtig funktioniert</li>
</ul>
<p><strong>So arbeitest du</strong></p>
<ul>
<li>Die passende Modellierungstechnik auswählen</li>
<li>Prozessmodelle bewerten</li>
</ul>
<p><strong>Prüfung:</strong> Klausur (90 Minuten) und ein BPMN-Prozessmodell (Teamarbeit). Vorher musst du 80 % der wöchentlichen Hausaufgaben abgeben, ohne Note.</p>
<ul>
<li>[ ] Abgenommen von:</li>
</ul>
<hr>
<h3>B62 BWL 3: Berufspraxis IT-Wirtschaft</h3>
<p><strong>Was du lernst</strong></p>
<ul>
<li>Deine Karriere in der IT planen</li>
<li>Einschätzen, wie ein Arbeitgeber wirklich tickt (Unternehmenskultur und Werte)</li>
</ul>
<p><strong>Werkzeuge</strong>
–</p>
<p><strong>Das kannst du danach</strong></p>
<ul>
<li>Bewerbungsunterlagen für unterschiedliche Arbeitgeber erstellen</li>
<li>Dein eigenes Profil reflektieren und erkennen, wo du dich weiterentwickeln kannst</li>
</ul>
<p><strong>So arbeitest du</strong></p>
<ul>
<li>Deine Ziele selbstbewusst vertreten</li>
<li>Netzwerken</li>
<li>Dein Kommunikations- und Verhandlungsverhalten reflektieren</li>
</ul>
<p><strong>Prüfung:</strong> Hausarbeit und Präsentation.</p>
<ul>
<li>[ ] Abgenommen von:</li>
</ul>
<hr>
<h3>B63 und B64 AWE-Modul 1 und 2</h3>
<p><em>AWE = Allgemeinwissenschaftliche Ergänzung. Beide Module haben dieselbe Beschreibung.</em></p>
<p><strong>Was du lernst</strong></p>
<ul>
<li>Wie andere Fächer denken und arbeiten: Geistes-, Kommunikations-, Gesellschafts- und Kulturwissenschaften</li>
<li>Chancen und Probleme, wenn Menschen aus verschiedenen Fächern zusammenarbeiten</li>
</ul>
<p><strong>Werkzeuge</strong>
–</p>
<p><strong>Das kannst du danach</strong>
–</p>
<p><strong>So arbeitest du</strong></p>
<ul>
<li>Soziale und kommunikative Fähigkeiten stärken</li>
<li>Andere Kulturen besser verstehen</li>
</ul>
<p><strong>Prüfung:</strong> Steht nicht in der Modulbeschreibung des Fachbereichs (vermutlich, weil die AWE-Module zentral angeboten werden).</p>
<ul>
<li>[ ] Abgenommen von:</li>
</ul>
<hr>
<h3>B65 Bachelorseminar und Abschlusskolloquium</h3>
<p><strong>Was du lernst</strong></p>
<ul>
<li>Wie man eine wissenschaftliche Arbeit erstellt und verteidigt</li>
</ul>
<p><strong>Werkzeuge</strong>
–</p>
<p><strong>Das kannst du danach</strong></p>
<ul>
<li>Ein Informatik-Thema aus der Praxis wissenschaftlich darstellen</li>
<li>Dein Vorgehen und deine Ergebnisse präsentieren</li>
</ul>
<p><strong>So arbeitest du</strong></p>
<ul>
<li>Deine Ergebnisse überzeugend begründen</li>
<li>Vorgehen und Ergebnisse bewerten und kritisch diskutieren</li>
</ul>
<p><strong>Prüfung:</strong> Mündliche Prüfung: Vortrag (ca. 20 Minuten) und Fragen (ca. 40 Minuten). Voraussetzung: mindestens 177 ECTS. Das Kolloquium darf im selben Semester wie die Bachelorarbeit liegen.</p>
<ul>
<li>[ ] Abgenommen von:</li>
</ul>
<hr>
<h3>B66 Bachelorarbeit</h3>
<p><strong>Was du lernst</strong></p>
<ul>
<li>Ein eigenes Thema aus der Praxis eigenständig und wissenschaftlich bearbeiten</li>
</ul>
<p><strong>Werkzeuge</strong>
–</p>
<p><strong>Das kannst du danach</strong></p>
<ul>
<li>Eine klar abgegrenzte Fragestellung aus der Praxis selbstständig lösen</li>
</ul>
<p><strong>So arbeitest du</strong></p>
<ul>
<li>Alles, was du im Studium gelernt hast, mit wissenschaftlichem Anspruch anwenden</li>
</ul>
<p><strong>Prüfung:</strong> Schriftliche Arbeit, betreut von zwei Betreuer*innen. Voraussetzung: mindestens 141 ECTS (empfohlen: 151 ECTS).</p>
<ul>
<li>[ ] Abgenommen von:</li>
</ul>
<hr>
<h2>Offene Fragen</h2>
<p>Bitte im Team klären, bevor die Texte in die <code>data.sql</code> gehen:</p>
<ol>
<li><strong>Prüfungsform in der Datenbank:</strong> Es gibt nur <code>exam_type</code> am <strong>Modulangebot</strong>. Die Angebote, die <code>ensureOfferings</code> automatisch anlegt, hätten immer <code>NULL</code>. Sollen wir die Prüfungsform zusätzlich als Standardwert am <strong>Modul</strong> speichern? (Wäre eine eigene Task.)</li>
<li><strong>Turnus von B43, B41 und B54:</strong> Die Modulbeschreibung sagt „Fachpraktikum nur im Sommersemester“ und „B41 im SoSe, B54 im WiSe“. Prof. Freiheit schreibt in seiner Mail (16.12.2026), dass alle drei <strong>jedes Semester</strong> möglich sind. Die Mail ist neuer, deshalb bleiben sie bei <code>SONST</code>.</li>
<li><strong>ECTS von B51:</strong> In der Arbeitsversion stehen <strong>4 ECTS</strong>, in unserer <code>data.sql</code> <strong>5 ECTS</strong>. Bitte in der StuPO nachschauen.</li>
<li><strong>B34 mit 10 ECTS:</strong> Die Modulbeschreibung führt B34 mit 10 ECTS (Projekt + Arbeitswelt IT). Wir bleiben wie im Team besprochen bei <strong>5 + 5</strong> (B34 und B34.2).</li>
<li><strong>Beispiel-Werkzeuge:</strong> Bei einigen Modulen habe ich Beispiele ergänzt, die nicht in der Modulbeschreibung stehen (IntelliJ/Eclipse bei B11, PostgreSQL bei B33, Figma bei B51, Citavi/Zotero bei B42, GitHub Projects bei B34, Java bei B21). Wer das Modul belegt hat, bitte kurz prüfen, ob das stimmt, sonst streichen.</li>
<li><strong>Neue Inhalte:</strong> B34.2 Arbeitswelt IT hatte bisher keine Beschreibung, bei B35 fehlte Konfliktmanagement und Mediation, und B66 hatte keinen Text bei „Was du lernst“. Diese Texte sind neu und brauchen besonders einen Blick.</li>
</ol></body></html><!--EndFragment-->
</body>
</html>