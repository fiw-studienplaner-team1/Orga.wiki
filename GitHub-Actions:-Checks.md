<html><head></head><body><h1>GitHub Action ausprobieren: Anleitung in einfacher Sprache</h1>
<p>Diese Anleitung zeigt Schritt für Schritt, wie ich einen <strong>automatischen Check</strong> (GitHub Action) in ein Repo einbaue und teste.</p>
<p>Ich habe das im Übungs-Repo <code>git-uebung</code> gemacht. Im echten Projekt geht es genauso, nur der Check ist dann ein anderer (siehe ganz unten).</p>
<hr>
<h2>1. Was ist das?</h2>
<p>Eine <strong>GitHub Action</strong> ist ein kleines Programm, das GitHub <strong>von allein</strong> startet, zum Beispiel wenn jemand einen Pull Request öffnet.</p>
<p>Das Programm prüft etwas. Danach zeigt GitHub:</p>
<ul>
<li><strong>grüner Haken</strong> = alles in Ordnung</li>
<li><strong>rotes Kreuz</strong> = etwas stimmt nicht</li>
</ul>
<p>Mein Test-Check prüft die Steckbriefe im Ordner <code>team</code>:</p>
<ol>
<li>Die Datei ist <strong>nicht leer</strong>.</li>
<li>Die erste Zeile beginnt mit einer Überschrift, zum Beispiel <code># Elwira</code>.</li>
</ol>
<hr>
<h2>2. Wörter kurz erklärt</h2>

Wort | Das heißt
-- | --
Branch | Eine eigene Arbeitskopie, damit main unverändert bleibt
Commit | Ich speichere meine Änderung in Git (lokal bei mir)
Push | Ich lade meine Commits auf GitHub hoch
Pull Request (PR) | Ich bitte darum, meine Änderung nach main zu übernehmen
Check | Ein automatischer Test, der im PR angezeigt wird
YAML | Das Dateiformat, in dem eine GitHub Action beschrieben wird


<hr>
<h2>8. Für das echte Projekt</h2>
<p>Das Gerüst bleibt gleich: gleiche Datei, gleicher Ordner, gleiche Schritte. Nur der Teil unter <code>run:</code> ändert sich. Statt der Steckbrief-Prüfung starte ich die echten Tests.</p>
<p>Beispiel für das Backend (Java, Maven):</p>
<pre><code class="language-yaml">name: Tests
on: pull_request

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '21'
      - run: mvn test
</code></pre>
<p>Beispiel für das Frontend (Node):</p>
<pre><code class="language-yaml">name: Frontend-Tests
on: pull_request

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npm test
</code></pre>
<p>Die Versionen (Java 21, Node 20) müssen zu dem passen, was das Projekt wirklich nutzt.</p>
<p><strong>Vorher im Team klären:</strong></p>
<ul>
<li>Welche Checks sollen laufen (Tests, Build, Code-Stil)?</li>
<li>Darf <code>main</code> erst gemergt werden, wenn der Check grün ist? Das stellt man unter <strong>Settings → Branches</strong> ein.</li>
<li>Es ändert alle PRs im Repo. Deshalb immer über Branch und Pull Request einführen und kurz im Team absprechen.</li>
</ul>
<hr>
<h2>9. Kurz-Spickzettel</h2>
<pre><code>git switch main
git pull
git switch -c feature/&lt;name&gt;
# Datei anlegen oder ändern
git add &lt;datei&gt;
git status
git commit -m "Was ich geändert habe"
git push -u origin feature/&lt;name&gt;
# Pull Request auf GitHub erstellen, Check ansehen
</code></pre></body></html>