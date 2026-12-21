<html><body>
<!--StartFragment--><html><head></head><body><h1>CI/CD-Konzept – Studienplaner</h1>
<h2>1. Architektur-Entscheidung</h2>
<p><strong>Zwei Pipelines pro Repository</strong> (Backend- und Frontend-Repo erhalten je eigene Dateien):</p>

Pipeline | Datei | Trigger | Läuft auf
-- | -- | -- | --
PR-Pipeline | .github/workflows/backend-ci.yml bzw. frontend-ci.yml | pull_request gegen main | GitHub-gehosteter Runner (ubuntu-latest)
Deploy-Pipeline | .github/workflows/backend-deploy.yml bzw. frontend-deploy.yml | push auf main (= nach Merge) | Self-hosted Runner auf dem Server (planIT FIW)


<p><strong>Begründung der Aufteilung, insbesondere des Self-hosted Runners nur für den Deploy-Schritt:</strong></p>
<ul>
<li>Die Firewall des Servers lässt bewusst nur Zugriffe aus dem HTW-Netz/VPN zu. GitHub-gehostete Runner laufen auf öffentlichen, wechselnden IP-Adressen und könnten den Server (<code>planit-fiw.f4.htw-berlin.de</code>) daher nie per SSH erreichen.</li>
<li>Ein Self-hosted Runner <strong>direkt auf dem Server</strong> löst dieses Problem: Der Deploy-Job läuft lokal auf der Zielmaschine, es ist kein Netzwerkzugriff von außen nötig und kein SSH-Deploy-Key als Geheimnis erforderlich.</li>
<li><strong>Sicherheitsgrund für die Trennung:</strong> Self-hosted Runner sollten <strong>nicht</strong> für <code>pull_request</code>-Trigger verwendet werden, da PRs (potenziell mit weniger vertrauenswürdigem Code) sonst Code auf der Zielmaschine ausführen könnten. Deshalb läuft die PR-Pipeline auf GitHub-Runnern (sicher, isoliert, kostenlos für Organisationsmitglieder), während die Deploy-Pipeline nur bei <code>push</code> auf das geschützte <code>main</code> (also nur nach Review/Merge, somit vertrauenswürdig) auf dem Self-hosted Runner ausgeführt wird.</li>
</ul>
<hr>
<h2>2. Self-hosted Runner auf dem Server (planIT FIW) einrichten (einmalig)</h2>
<p><strong>Empfehlung: Registrierung auf Organisationsebene</strong> (<code>fiw-studienplaner-team1</code>), nicht pro Repo – so kann derselbe Runner für Backend- <strong>und</strong> Frontend-Deploy genutzt werden.</p>
<ol>
<li>Im Browser: <code>https://github.com/organizations/fiw-studienplaner-team1/settings/actions/runners/new</code> → Linux, x64 auswählen. GitHub zeigt dort einen <strong>Registrierungs-Token</strong> (kurzlebig, nur für den Setup-Vorgang) sowie die genauen Download-Befehle an.</li>
<li>Auf dem Server (erreichbar unter <code>planit-fiw.f4.htw-berlin.de</code>) wird dafür ein dedizierter, <strong>unprivilegierter</strong> User (nicht root) namens <code>ghrunner</code> angelegt:</li>
</ol>
<pre><code>useradd --system --create-home --shell /bin/bash ghrunner
su - ghrunner
mkdir actions-runner &amp;&amp; cd actions-runner
curl -o actions-runner-linux-x64.tar.gz -L &lt;von GitHub kopierte URL&gt;
tar xzf actions-runner-linux-x64.tar.gz
./config.sh --url https://github.com/fiw-studienplaner-team1 --token &lt;TOKEN von GitHub&gt;
</code></pre>
<p>(Bei der Konfigurationsabfrage nach Namen/Labels: Label <code>planit-fiw-server</code> vergeben.)</p>
<ol start="3">
<li>Installation als Dienst, damit der Runner auch nach einem Server-Neustart automatisch läuft (zurück als root):</li>
</ol>
<pre><code>exit   # zurück zu root
cd /home/ghrunner/actions-runner
./svc.sh install ghrunner
./svc.sh start
</code></pre>
<ol start="4">
<li>Kontrolle: In GitHub unter Organisations-Settings → Actions → Runners sollte der Runner nun als "Idle" erscheinen.</li>
</ol>
<hr>
<h2>3. Server-Vorbereitung (einmalig, Voraussetzung für die Deploy-Pipeline)</h2>
<p><strong>Verzeichnisse anlegen und <code>ghrunner</code> als Besitzer eintragen</strong> (damit der Runner ohne <code>sudo</code> dorthin schreiben kann):</p>
<pre><code>mkdir -p /opt/studienplaner/backend /var/www/studienplaner/frontend
chown -R ghrunner:ghrunner /opt/studienplaner /var/www/studienplaner
</code></pre>
<p><strong><code>.env</code>-Datei für die Backend-Zugangsdaten</strong> (wird nicht von der Pipeline verwaltet, sondern bleibt dauerhaft und manuell gepflegt auf dem Server):</p>
<pre><code>nano /opt/studienplaner/backend/.env
</code></pre>
<p>Inhalt (Platzhalter durch die tatsächlichen DigitalOcean-Zugangsdaten ersetzen):</p>
<pre><code>POSTGRESQL_URL=jdbc:postgresql://&lt;digitalocean-host&gt;:25060/studyplannerdb?sslmode=require
POSTGRESQL_USERNAME=&lt;user&gt;
POSTGRESQL_PASSWORD=&lt;passwort&gt;
JWT_SECRET=&lt;mind. 32 Zeichen, zufällig generiert&gt;
SERVER_ADDRESS=127.0.0.1
</code></pre>
<pre><code>chown ghrunner:ghrunner /opt/studienplaner/backend/.env
chmod 600 /opt/studienplaner/backend/.env
</code></pre>
<p><strong>Ergänzung in <code>application.properties</code></strong> (im Backend-Repo, damit der Server nur lokal lauscht – entsprechend der Festlegung "Backend im Server: localhost"):</p>
<pre><code class="language-properties">server.address=${SERVER_ADDRESS:0.0.0.0}
</code></pre>
<p>Lokal bzw. in Tests bleibt das Verhalten unverändert (Default <code>0.0.0.0</code>); auf dem Server wird über die <code>.env</code>-Datei <code>127.0.0.1</code> erzwungen.</p>
<p><strong>systemd-Service anlegen:</strong></p>
<pre><code>nano /etc/systemd/system/studyplanner-backend.service
</code></pre>
<pre><code class="language-ini">[Unit]
Description=FIW Studienplaner Backend
After=network.target

[Service]
User=appuser
Group=appuser
WorkingDirectory=/opt/studienplaner/backend
EnvironmentFile=/opt/studienplaner/backend/.env
ExecStart=/usr/bin/java -jar /opt/studienplaner/backend/studyPlanner.jar
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
</code></pre>
<pre><code>systemctl daemon-reload
systemctl enable studyplanner-backend
</code></pre>
<p><strong>Eng begrenzte <code>sudo</code>-Regel für <code>ghrunner</code></strong> (einziges Root-Recht, das der Runner benötigt – nur dieser eine Befehl, kein <code>NOPASSWD:ALL</code>):</p>
<pre><code>visudo
</code></pre>
<p>Zeile ergänzen:</p>
<pre><code>ghrunner ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart studyplanner-backend
</code></pre>
<p><strong>Frontend: <code>API_URL</code> für den Produktions-Build umstellen</strong></p>
<p>Die Backend-Adresse steht aktuell fest als <code>http://localhost:8080</code> in <code>src/app/services/api.config.ts</code> und wird von dort in praktisch allen Services importiert (<code>module-api.ts</code>, <code>auth-service.ts</code>, <code>exam-attempt-api.ts</code> u. a.). Das funktioniert nur lokal (Frontend und Backend auf demselben Rechner); im Browser der Besucherinnen würde <code>localhost:8080</code> auf den jeweils eigenen Rechner zeigen, nicht auf den Server.</p>
<p>Im Projekt existieren keine klassischen Angular-Umgebungsdateien (<code>environment.ts</code>/<code>environment.prod.ts</code>) – stattdessen wird derselbe Austausch-Mechanismus (<code>fileReplacements</code>) direkt auf die bestehende <code>api.config.ts</code> angewendet, um möglichst wenig am vorhandenen Code zu ändern:</p>
<pre><code class="language-ts">// src/app/services/api.config.ts (lokale Entwicklung, bleibt unverändert)
export const API_URL = 'http://localhost:8080';

// src/app/services/api.config.prod.ts (neu, nur für den Produktions-Build)
export const API_URL = '/api';
</code></pre>
<p>In <code>angular.json</code> wird unter <code>projects.frontend.architect.build.configurations.production</code> ein <code>fileReplacements</code>-Eintrag ergänzt:</p>
<pre><code class="language-json">"fileReplacements": [
  {
    "replace": "src/app/services/api.config.ts",
    "with": "src/app/services/api.config.prod.ts"
  }
]
</code></pre>
<p>Beim Production-Build (<code>ng build --configuration production</code>) wird <code>api.config.ts</code> dadurch automatisch durch <code>api.config.prod.ts</code> ersetzt. Der relative Pfad <code>/api</code> sorgt dafür, dass die Anfrage automatisch an denselben Host geht, von dem die Seite geladen wurde (<code>planit-fiw.f4.htw-berlin.de</code>), wo Apache sie anschließend wie unten beschrieben an das Backend weiterleitet. Lokale Entwicklung (<code>ng serve</code>) bleibt davon unberührt und verwendet weiterhin <code>http://localhost:8080</code>.</p>
<p><strong>Apache als Reverse-Proxy für <code>/api</code></strong> (sofern noch nicht eingerichtet – leitet Frontend-Anfragen an das lokal laufende Backend weiter):</p>
<pre><code>a2enmod proxy proxy_http
</code></pre>
<p>In der passenden Apache-Konfiguration (<code>/etc/apache2/sites-available/000-default-le-ssl.conf</code>, da HTTPS zum Einsatz kommt):</p>
<pre><code class="language-apache">ProxyPass "/api" "http://127.0.0.1:8080/api"
ProxyPassReverse "/api" "http://127.0.0.1:8080/api"
</code></pre>
<pre><code>systemctl reload apache2
</code></pre>
<hr>
<h2>4. Offene Punkte</h2>
<ul>
<li><del>Frontend-Workflows: Node-Version, Test-Runner, <code>dist/</code>-Ausgabeordner</del> → geklärt: Node.js 24, Testausführung über Vitest (<code>@angular/build:unit-test</code>, Befehl <code>ng test --watch=false</code>, kein Browser-Flag nötig), Build-Output liegt unter <code>dist/frontend/browser/</code> (nicht direkt unter <code>dist/frontend/</code>).</li>
<li><del>Bestätigung zu "Backend im Server: localhost"</del> → bestätigt und wie oben umgesetzt (Backend lauscht nur auf <code>127.0.0.1</code>, Apache als Reverse-Proxy, Frontend-<code>API_URL</code> wird für Produktion auf <code>/api</code> umgestellt).</li>
<li><strong>Noch umzusetzen:</strong> <code>api.config.prod.ts</code> und das <code>fileReplacements</code>-Mapping in <code>angular.json</code> existieren im Code noch nicht (siehe Abschnitt 3) – ohne diese Änderung funktioniert der erste echte Produktiv-Deploy des Frontends nicht, da weiterhin <code>http://localhost:8080</code> im Produktions-Build verwendet würde.</li>
<li><strong>DigitalOcean-Zugangsdaten</strong> für die <code>.env</code>-Datei – diese sind selbst einzutragen und sollten nirgends als Klartext weitergegeben werden.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>