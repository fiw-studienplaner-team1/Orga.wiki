

Bitte tragt hier euer Betriebssystem, eure IDEs und eure installierten Versionen ein. Das hilft Probleme schneller zu finden, wenn etwas bei einer Person läuft und bei einer anderen nicht.

### Übersicht

| Name      | Betriebssystem | IDE Frontend | IDE Backend | Java-Version (JDK) | Node-Version |
|-----------|----------------|--------------|-------------|--------------------|--------------|
| Anna      |                |              |             |                    |              |
| Brenda    |    MacOs       |    VS        |  IntelliJ   |                    |              |
| Elwira    |    MacOs       |              |  IntelliJ   |       26           |   v24.16.0   |
| Janina    |    Windows     |   VS         |      VS     |     21.0.12.1      |   v24.16.0   |
| Jesse     | Linux (Debian) |   VSCodium   |   Eclipse   |     25.0.4.1       |   v24.16.0   |
| Kassandra |    Windows     |   WebStorm   |  IntelliJ   |       25           |   v24.16.0   |
| Lucija    |     MacOS      |              |  IntelliJ   |     21.0.10        |   v24.16.0   |

### So findet ihr eure Versionen heraus

1. Terminal öffnen:
   - **Windows:** Windows-Taste drücken, `cmd` oder `PowerShell` eingeben, Enter
   - **macOS:** Cmd + Leertaste, `Terminal` eingeben, Enter
   - **Linux:** Terminal über das Anwendungsmenü öffnen (oft Strg + Alt + T)
   - Alternativ geht auch das integrierte Terminal in eurer IDE.
2. Folgende Befehle nacheinander eingeben und jeweils mit Enter bestätigen:

| Was               | Befehl           |
|-------------------|------------------|
| Java-Version (JDK) | `javac -version` |
| Node-Version      | `node -v`        |

3. Die angezeigte Versionsnummer in die Tabelle unten eintragen (z.B. `21.0.4` bzw. `v20.17.0`).

Erscheint eine Meldung wie "Befehl nicht gefunden" oder "is not recognized", ist das Programm entweder nicht installiert oder nicht im PATH. In dem Fall bitte "nicht installiert" eintragen und im Chat melden.

## Was zu beachten ist:
... du gefragt hast, ob es schlimm ist, dass manche VS Code, Eclipse oder IntelliJ benutzen:
Für Git ist es egal, welche IDE jemand benutzt. Damit es trotzdem keine Probleme gibt, solltet ihr auf vier Dinge achten:
IDE-Dateien gehören nicht ins Repo. IntelliJ legt .idea/ und *.iml an, Eclipse .project, .classpath und .settings/, VS Code .vscode/. Diese Dateien gehören in die .gitignore. Sonst gibt es ständig Änderungen und Konflikte an Dateien, die nichts mit dem Code zu tun haben.
Formatierung: Jede IDE formatiert anders (Einrückung, Zeilenumbrüche, Import-Reihenfolge). Wenn jemand eine Datei automatisch formatiert, sieht im Diff plötzlich die ganze Datei geändert aus. Abhilfe schafft eine .editorconfig im Repo, die verstehen alle drei IDEs.
Zeilenenden (das ist der Punkt mit den Betriebssystemen): Windows benutzt andere Zeilenenden als macOS und Linux. Eine .gitattributes mit * text=auto sorgt dafür, dass das einheitlich bleibt.
Wiki: Die Terminal-Befehle funktionieren überall gleich. IDE-spezifische Hinweise sollten deshalb nur als Ergänzung dastehen. Das ist in der Git-Übung und im Git-Workflow inzwischen so umgesetzt.
Punkt 1 bis 3 sind einmalige Dateien pro Repo, also für backend und frontend. Wenn du willst, schreib ich dir eine passende .gitignore, .editorconfig und .gitattributes für Spring Boot und Angular.