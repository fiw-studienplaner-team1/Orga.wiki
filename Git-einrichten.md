<html><head></head><body><h1>Git einrichten</h1>
<h2>Warum?</h2>
<p>Jeder Commit speichert, wer ihn gemacht hat: einen Namen und eine E-Mail. Damit deine Commits dir zugeordnet werden und in die Bewertung einfließen, müssen sie mit deinem echten Namen und deiner <strong>HTW-E-Mail</strong> gemacht werden.</p>
<p>Wir stellen das <strong>pro Repo</strong> ein und nicht global für den ganzen Rechner. So gilt die HTW-E-Mail nur für unsere Projekt-Repos und nicht für private Projekte.</p>
<blockquote>
<p>[!IMPORTANT]
Das musst du <strong>in jedem Repo einzeln</strong> machen (backend, frontend, Orga, git-uebung), und auf jedem Rechner, den du benutzt.</p>
</blockquote>
<hr>
<h2>Ablauf</h2>
<h3>1. Terminal im Repo-Ordner öffnen</h3>
<p>Nach dem <code>git clone</code> in den Ordner des Repos wechseln:</p>
<pre><code>cd &lt;repo-ordner&gt;
</code></pre>
<p>Oder direkt das Terminal in der IDE öffnen, dort ist man meistens schon im richtigen Ordner:</p>

IDE | Terminal öffnen
-- | --
VS Code | Menü Terminal → New Terminal
IntelliJ | View → Tool Windows → Terminal
Eclipse | Window → Show View → Terminal


<hr>
<h2>Kurzfassung</h2>
<pre><code>cd &lt;repo-ordner&gt;
git config user.name "Vorname Nachname"
git config user.email "vorname.nachname@student.htw-berlin.de"
git config user.email           # muss die HTW-E-Mail anzeigen
</code></pre>
<p>Einmalig: GitHub → Settings → Emails → HTW-E-Mail hinzufügen.</p>
<hr>
<p>Zurück zur Übersicht: [[Git-Workflow]]</p></body></html>