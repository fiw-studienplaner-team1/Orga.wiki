# Schritt-für-Schritt-Anleitung

Reihenfolge ist wichtig – spätere Schritte bauen auf früheren auf. Bei jedem Befehl steht kurz dabei, was er bewirkt.

---

## A) Auf dem Server (`planit-fiw.f4.htw-berlin.de`, als root/sudo)

**A1. Dedizierten Runner-User anlegen**
```
useradd --system --create-home --shell /bin/bash ghrunner
```
*Was das bewirkt:* Legt einen neuen, eigenen Linux-Benutzer `ghrunner` an, unter dem später der GitHub-Actions-Runner läuft – bewusst **nicht** `root` und auch nicht euer gemeinsamer `local`-User, damit der Runner nur die Rechte hat, die er wirklich braucht (Least Privilege, wie beim `appuser` fürs Backend). `--system` markiert ihn als Dienst-Konto (kein normaler Login-User für Menschen), `--create-home` legt ihm trotzdem ein Home-Verzeichnis an (`/home/ghrunner`), weil die Runner-Software dort installiert wird, `--shell /bin/bash` gibt ihm eine normale Shell (anders als bei `appuser`, der ja keine interaktive Shell braucht).
 
**A2. Zielverzeichnisse anlegen und ghrunner als Besitzer eintragen**
```
mkdir -p /opt/studienplaner/backend /var/www/studienplaner/frontend
chown -R ghrunner:ghrunner /opt/studienplaner /var/www/studienplaner
```
*Was das bewirkt:* `mkdir -p` legt beide Zielordner an (inkl. aller fehlenden Zwischenordner, falls `/opt/studienplaner` noch gar nicht existiert). `chown -R` (rekursiv, also inklusive aller zukünftigen Unterdateien) macht `ghrunner` zum Besitzer – dadurch kann der spätere Deploy-Schritt der Pipeline (der ja als `ghrunner` läuft) dort Dateien hineinkopieren, **ohne** dafür `sudo`/Root-Rechte zu brauchen.
 
**A3. `.env`-Datei mit den echten Zugangsdaten anlegen**
```
nano /opt/studienplaner/backend/.env
```
*Was das bewirkt:* Öffnet den Texteditor `nano` und legt dabei die Datei an (falls noch nicht vorhanden). Hier tragt ihr die echten Zugangsdaten ein – diese Datei verlässt den Server nie (kein Git, kein GitHub-Secret).
 
Inhalt (eure echten DigitalOcean-Werte eintragen):
```
POSTGRESQL_URL=jdbc:postgresql://<digitalocean-host>:25060/studyplannerdb?sslmode=require
POSTGRESQL_USERNAME=<user>
POSTGRESQL_PASSWORD=<passwort>
JWT_SECRET=<mind. 32 zufällige Zeichen>
SERVER_ADDRESS=127.0.0.1
```
*Hinweis zu `SERVER_ADDRESS=127.0.0.1`:* `127.0.0.1` ist keine individuelle, nachzuschlagende Adresse, sondern die feststehende Loopback-Adresse ("diese Maschine selbst") – identisch mit `localhost`, auf jedem Server der Welt gleich. Das sorgt dafür, dass das Backend nur für Programme auf demselben Server (wie Apache) erreichbar ist, nicht übers Netzwerk.
 
```
chown ghrunner:ghrunner /opt/studienplaner/backend/.env
chmod 600 /opt/studienplaner/backend/.env
```
*Was das bewirkt:*
- `chown ghrunner:ghrunner` setzt Besitzer **und** Gruppe der Datei auf `ghrunner` (Format immer `user:gruppe`).
- `chmod 600` setzt die Zugriffsrechte: Die Ziffern stehen für Besitzer/Gruppe/Andere. `6` = lesen+schreiben (4+2), `0` = gar nichts. Ergebnis: **nur** `ghrunner` selbst darf die Datei lesen oder bearbeiten – jeder andere normale User auf dem Server hat keinerlei Zugriff, auch nicht zum Lesen. Wichtig, weil hier Datenbank-Passwort und JWT-Geheimnis im Klartext stehen. `root` kann die Datei trotzdem immer lesen (root ignoriert unter Linux grundsätzlich Dateirechte) – deshalb kann `systemd` (das als root startet) sie beim Dienststart trotzdem einlesen.
 
**A4. systemd-Service für das Backend anlegen**
```
nano /etc/systemd/system/studyplanner-backend.service
```
Inhalt: siehe `CI-CD-Konzept.md`, Abschnitt 3.
```
systemctl daemon-reload
systemctl enable studyplanner-backend
```
*Was das bewirkt:* `daemon-reload` sagt systemd, die gerade neu angelegte/geänderte Service-Datei einzulesen (sonst merkt systemd nichts von der neuen Datei). `enable` sorgt dafür, dass der Dienst **automatisch beim nächsten Server-Neustart** mitgestartet wird (startet ihn aber noch nicht sofort – das würde `systemctl start studyplanner-backend` tun).
 
**A5. Passwortlose `sudo`-Regel nur für den Neustart-Befehl**
```
visudo
```
*Was das bewirkt:* Öffnet die sudoers-Konfiguration in einem abgesicherten Editor-Modus, der Syntaxfehler vor dem Speichern prüft (verhindert, dass ihr euch durch einen Tippfehler versehentlich komplett aus `sudo` aussperrt).
 
Zeile ergänzen:
```
ghrunner ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart studyplanner-backend
```
*Was das bewirkt:* Erlaubt `ghrunner`, **ausschließlich** den einen Befehl `systemctl restart studyplanner-backend` ohne Passwortabfrage als root auszuführen – für jeden anderen Befehl hat `ghrunner` weiterhin keine Root-Rechte. Genau das braucht die Deploy-Pipeline, um den Dienst nach dem Kopieren der neuen JAR-Datei neu zu starten.
 
**A6. Apache als Reverse-Proxy für `/api` einrichten**
```
a2enmod proxy proxy_http
```
*Was das bewirkt:* Aktiviert zwei Apache-Module, die nötig sind, damit Apache Anfragen an einen anderen Dienst (hier: das Backend auf `127.0.0.1:8080`) weiterleiten kann ("Reverse Proxy").
```
nano /etc/apache2/sites-available/000-default-le-ssl.conf
```
Ergänzen:
```apache
ProxyPass "/api" "http://127.0.0.1:8080/api"
ProxyPassReverse "/api" "http://127.0.0.1:8080/api"
```
*Was das bewirkt:* `ProxyPass` leitet jede Anfrage, die bei Apache unter `/api/...` ankommt, intern an `127.0.0.1:8080/api/...` (das Backend) weiter. `ProxyPassReverse` sorgt dafür, dass auch etwaige Adress-Header in der Antwort des Backends korrekt zurück auf die öffentliche Adresse umgeschrieben werden (sonst könnten z. B. Weiterleitungs-Antworten des Backends fälschlich auf `127.0.0.1` zeigen).
```
systemctl reload apache2
```
*Was das bewirkt:* Lädt die geänderte Apache-Konfiguration neu, ohne laufende Verbindungen zu kappen (anders als `restart`, das Apache kurz komplett stoppen und neu starten würde).
 
---
 
## B) Auf GitHub (im Browser)
 
**B1. Self-hosted Runner auf Organisationsebene registrieren**
`https://github.com/organizations/fiw-studienplaner-team1/settings/actions/runners/new` → Linux, x64 → Token und Befehle notieren (werden in Schritt C gebraucht).
*Was das bewirkt:* Erzeugt einen kurzlebigen Registrierungs-Token, mit dem sich euer Server gegenüber GitHub als vertrauenswürdiger, selbst betriebener Runner ausweisen kann. Auf Organisationsebene (statt pro Repo) registriert, kann derselbe Runner anschließend von **beiden** Repos (Backend und Frontend) genutzt werden.
 
**B2. Branch-Protection für `main` einrichten** (in **beiden** Repos: Backend und Frontend)
Repo → Settings → Branches → Branch protection rule für `main` → "Require status checks to pass before merging" aktivieren (Job-Name `build-and-test` auswählen, sobald die Pipeline einmal gelaufen ist und als Option erscheint).
*Was das bewirkt:* Verhindert, dass ein Pull Request gemerged werden kann, solange die PR-Pipeline (Build+Tests) nicht erfolgreich durchgelaufen ist – damit ist sichergestellt, dass auf `main` (und damit auch beim automatischen Deployment) nie ungetesteter Code landet.
 
---
 
## C) Auf dem Server, zurück als root → User `ghrunner` (Runner installieren)
 
```
su - ghrunner
```
*Was das bewirkt:* Wechselt von root zum User `ghrunner`, inklusive dessen Umgebung (Home-Verzeichnis etc.) – die folgenden Befehle laufen dadurch mit den (eingeschränkten) Rechten von `ghrunner`, nicht als root.
```
mkdir actions-runner && cd actions-runner
```
*Was das bewirkt:* Legt einen Ordner für die Runner-Software an und wechselt gleich hinein (`&&` verkettet zwei Befehle: der zweite läuft nur, wenn der erste erfolgreich war).
```
curl -o actions-runner-linux-x64.tar.gz -L <URL von GitHub, aus Schritt B1>
```
*Was das bewirkt:* Lädt das Runner-Programm als komprimiertes Archiv von GitHub herunter (`-o` = Ausgabedatei-Name, `-L` = folgt Weiterleitungen, die bei Download-Links üblich sind).
```
tar xzf actions-runner-linux-x64.tar.gz
```
*Was das bewirkt:* Entpackt das heruntergeladene Archiv (`x` = extrahieren, `z` = gzip-komprimiert, `f` = Dateiname folgt).
```
./config.sh --url https://github.com/fiw-studienplaner-team1 --token <TOKEN aus Schritt B1>
```
*Was das bewirkt:* Richtet den Runner ein und verbindet ihn mit eurer GitHub-Organisation, verifiziert durch den Token aus Schritt B1. Bei der Abfrage nach Labels: `planit-fiw-server` eintragen – darüber sprechen die Workflow-Dateien später gezielt diesen einen Runner an (`runs-on: [self-hosted, planit-fiw-server]`).
 
Danach als root den Dienst installieren, damit der Runner dauerhaft (auch nach Neustart) läuft:
```
exit
```
*Was das bewirkt:* Beendet die `ghrunner`-Sitzung, zurück zu root.
```
cd /home/ghrunner/actions-runner
./svc.sh install ghrunner
./svc.sh start
```
*Was das bewirkt:* `svc.sh install ghrunner` richtet den Runner als systemd-Dienst ein, der unter dem User `ghrunner` läuft (nicht als root!) und automatisch bei jedem Server-Neustart mitstartet. `svc.sh start` startet diesen Dienst jetzt sofort.
 
Prüfen: In GitHub unter Organisations-Settings → Actions → Runners sollte er jetzt als "Idle" erscheinen.
 
---
 
## D) Im Backend-Repo (lokal, dann push)
 
**D1. Workflow-Dateien einfügen**
`backend-ci.yml` → als `.github/workflows/ci.yml`
`backend-deploy.yml` → als `.github/workflows/deploy.yml`
*Was das bewirkt:* GitHub erkennt jede `.yml`-Datei in genau diesem Ordner automatisch als eigenständigen Workflow – keine weitere Registrierung nötig.
 
**D2. Committen und als Pull Request einreichen** (nicht direkt auf `main`, da geschützt)
```
git checkout -b setup-ci-cd
```
*Was das bewirkt:* Erstellt einen neuen Branch `setup-ci-cd` und wechselt direkt dorthin – ihr arbeitet also nicht direkt auf `main` (das lässt die Branch-Protection aus Schritt B2 ohnehin nicht zu).
```
git add .github/workflows/ci.yml .github/workflows/deploy.yml
```
*Was das bewirkt:* Markiert genau diese beiden neuen Dateien zur Aufnahme in den nächsten Commit.
```
git commit -m "CI/CD-Pipelines einrichten"
```
*Was das bewirkt:* Erstellt einen Commit (eine gespeicherte Änderung) mit den markierten Dateien und der angegebenen Beschreibung.
```
git push -u origin setup-ci-cd
```
*Was das bewirkt:* Lädt den neuen Branch samt Commit zu GitHub hoch. `-u` (= `--set-upstream`) verknüpft euren lokalen Branch dauerhaft mit dem gleichnamigen Branch auf GitHub, damit künftige `git push`/`git pull` ohne weitere Angaben funktionieren.
 
Dann auf GitHub einen Pull Request gegen `main` öffnen → prüfen, ob `ci.yml` grün durchläuft.
 
**D3. PR mergen**
Nach Review/grünem Check mergen → prüft, ob `deploy.yml` auf dem Self-hosted Runner anläuft und das Backend tatsächlich neu gestartet wird (`systemctl status studyplanner-backend` auf dem Server zur Kontrolle).
 
---
 
## E) Im Frontend-Repo
 
**E1. `api.config.prod.ts` einrichten** (Code-Änderung, siehe `CI-CD-Konzept.md` Abschnitt 3 für den genauen Inhalt): Neue Datei `src/app/services/api.config.prod.ts` mit `export const API_URL = '/api';` anlegen, dazu in `angular.json` unter `projects.frontend.architect.build.configurations.production` ein `fileReplacements`-Mapping ergänzen, das `api.config.ts` durch `api.config.prod.ts` ersetzt. Es gibt in diesem Projekt **keine** `environment.ts`/`environment.prod.ts` – der Austausch erfolgt direkt auf `api.config.ts`.
 
Danach lokal prüfen: `ng build --configuration production` ausführen und im gebauten Bundle (`dist/frontend/browser/*.js`) nachsehen, dass dort `/api` statt `http://localhost:8080` steht.
 
**E2. Workflow-Dateien einfügen** – `frontend-ci.yml` und `frontend-deploy.yml` sind bereits final (Node.js 24, Vitest-Testbefehl `ng test --watch=false`, Build-Output-Pfad `dist/frontend/browser/` für den Kopiervorgang mit `rsync`); keine Platzhalter mehr offen.
 
**E3. Committen, PR, mergen** – analog zu D1–D3.
 
---
 
## F) Abschlusstest
 
1. Mit VPN verbunden: `https://planit-fiw.f4.htw-berlin.de` aufrufen → sollte laden, Frontend sollte Backend-Daten über `/api` korrekt abrufen (keine CORS-/`localhost`-Fehler in der Browser-Konsole).
2. Ohne VPN: dieselbe Adresse sollte weiterhin **nicht** erreichbar sein (gewolltes Verhalten).
3. Eine kleine Test-Änderung an beiden Repos durch den vollen Kreislauf schicken (PR → grüner Check → Merge → automatisches Deployment sichtbar), um den gesamten Ablauf einmal live zu verifizieren.