### Git Cheat Sheet
[Git Cheat Sheet](https://git-scm.com/cheat-sheet.pdf)

### Server einrichten

# Server-Befehle
### planIt FiW 
[141.45.191.170](141.45.191.170)
[planit-fiw.f4.htw-berlin.de](https://planit-fiw.f4.htw-berlin.de/)
 
## 1. Verbindung aufbauen
 
| Befehl | Zweck |
|---|---|
| `ssh local@141.45.191.170` | Login als `local` (per Key, kein Passwort mehr nötig) |
| `ssh planit` | individuell, habe ich so für mich eingerichtet |
| `ssh -v planit` | Login mit Debug-Ausgabe (hilfreich bei Verbindungsproblemen) |
| `exit` | Sitzung beenden / zurück zur vorherigen Shell |
| `su -` | Zu `root` wechseln (Root-Passwort nötig) |
| `sudo <befehl>` | Einzelnen Befehl als root ausführen (eigenes `local`-Passwort nötig) |
| `sudo -l` | Zeigt, welche `sudo`-Rechte der aktuelle User hat |
| `whoami` | Zeigt, als welcher User man gerade eingeloggt ist |
 
---

## 2. Paketverwaltung (apt)
 
| Befehl | Zweck |
|---|---|
| `apt update` | Paketlisten aktualisieren |
| `apt install -y <paket>` | Paket installieren |
| `apt list --installed` | Installierte Pakete auflisten |
| `apt list --upgradable` | Verfügbare Updates anzeigen |
| `which <befehl>` | Zeigt, wo ein installiertes Programm liegt |
 
---

## 3. Benutzerverwaltung
 
| Befehl | Zweck |
|---|---|
| `id <user>` | Infos zu einem User (UID, Gruppen) |
| `groups <user>` | Gruppenzugehörigkeit eines Users |
| `cat /etc/passwd` | Liste aller Systembenutzer |
| `useradd --system --no-create-home --shell /usr/sbin/nologin appuser` | Dienst-User ohne Login anlegen |
| `usermod -aG sudo local` | User zur `sudo`-Gruppe hinzufügen |
| `passwd <user>` | Passwort eines Users ändern |
| `visudo` | sudoers-Datei sicher bearbeiten |

---
 
## 4. System-Infos (Orientierung)
 
| Befehl | Zweck |
|---|---|
| `hostname` | Name des Servers |
| `uname -a` | Kernel-Version, Architektur |
| `cat /etc/os-release` | Debian-Version |
| `uptime` | Wie lange läuft der Server schon, aktuelle Last |
| `df -h` | Festplattenbelegung (pro Partition) |
| `du -sh <ordner>` | Größe eines bestimmten Ordners |
| `free -h` | Arbeitsspeicher-Belegung |
| `w` / `who` | Wer ist gerade eingeloggt |
| `journalctl _COMM=sshd \| grep -i accepted` | Login-**Historie** (auf diesem Server kein klassisches `last` verfügbar – Debian 13 nutzt kein `/var/log/wtmp` mehr) |
| `date` | Aktuelles Datum/Uhrzeit auf dem Server |
 
---
 
## 5. Dienste & Prozesse
 
| Befehl | Zweck |
|---|---|
| `systemctl status apache2` | Status eines Dienstes (läuft er, seit wann, PID) |
| `systemctl start/stop/restart apache2` | Dienst starten/stoppen/neu starten |
| `systemctl enable apache2` | Dienst beim Boot automatisch starten |
| `systemctl list-units --type=service` | Alle laufenden Dienste auflisten |
| `ps aux` | Alle laufenden Prozesse |
| `ps aux \| grep apache` | Nur Prozesse mit "apache" im Namen |
| `top` / `htop` | Laufende Prozesse live beobachten (`q` zum Beenden) |
 
---
 
## 6. Logs
 
| Befehl | Zweck |
|---|---|
| `ls -la /var/log/apache2` | Verfügbare Apache-Logdateien anzeigen |
| `cat /var/log/apache2/error.log` | Komplettes Error-Log anzeigen |
| `tail -n 50 /var/log/apache2/error.log` | Letzte 50 Zeilen |
| `tail -f /var/log/apache2/error.log` | Log live mitverfolgen (`Strg+C` zum Beenden) |
| `tail -n 20 /var/log/apache2/access.log` | Letzte eingehende Anfragen |
| `journalctl -u apache2` | systemd-Log für einen bestimmten Dienst |
| `journalctl -xe` | Letzte Systemmeldungen/Fehler allgemein |
 
---
 
## 7. Netzwerk
 
| Befehl | Zweck |
|---|---|
| `ip a` | Eigene IP-Adressen/Netzwerkschnittstellen anzeigen |
| `ss -tlnp` | Welche Programme auf welchen Ports lauschen |
| `ss -tlnp \| grep :80` | Gezielt prüfen, ob/wer auf Port 80 lauscht |
| `curl http://localhost` | Lokal testen, ob ein Webserver antwortet |
| `curl -v http://<ip>/` | Verbindungsaufbau im Detail testen (von außen) |
| `iptables -L -n -v` | Aktive Firewall-Regeln (falls iptables genutzt wird) |
| `nft list ruleset` | Aktive Firewall-Regeln (falls nftables genutzt wird) |
 
 
---
 
## 8. Dateisystem & Navigation
 
| Befehl | Zweck |
|---|---|
| `pwd` | Aktueller Ordner |
| `ls -la` | Inhalt des aktuellen Ordners (inkl. versteckter Dateien, Rechte) |
| `cd <pfad>` | Ordner wechseln |
| `mkdir -p <pfad>` | Ordner(-struktur) anlegen |
| `chown -R user:group <pfad>` | Besitzer rekursiv setzen |
| `chmod <rechte> <pfad>` | Zugriffsrechte setzen |
| `find / -name "<name>"` | Datei/Ordner mit bestimmtem Namen suchen |
| `grep -r "<text>" <pfad>` | Textsuche in Dateien |
| `nano <datei>` / `vim <datei>` | Datei im Terminal bearbeiten |
| `less <datei>` | Datei seitenweise ansehen (`q` zum Beenden) |
 
---
 
## 9. PostgreSQL (erste Orientierung)
 
| Befehl | Zweck |
|---|---|
| `systemctl status postgresql` | Läuft der Datenbankdienst? |
| `sudo -u postgres psql` | Als PostgreSQL-Admin in die DB-Konsole wechseln |
| `\l` (innerhalb von `psql`) | Alle Datenbanken auflisten |
| `\du` (innerhalb von `psql`) | Alle DB-Benutzer auflisten |
| `\q` (innerhalb von `psql`) | psql-Konsole verlassen |
 
---
 
## 10. Git
 
| Befehl | Zweck |
|---|---|
| `git clone <url>` | Repository einmalig klonen |
| `git pull` | Neuesten Stand holen |
| `git status` | Lokale Änderungen/Branch-Stand anzeigen |
| `git log --oneline -n 10` | Letzte 10 Commits kompakt anzeigen |