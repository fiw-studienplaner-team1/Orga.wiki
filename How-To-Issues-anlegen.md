# How-to: Issues anlegen
 
**Stand:** 17.11.2026
 
Jede Aufgabe im Projekt ist ein Issue im Board **Studienplaner Team1**. Damit alle Issues gleich aufgebaut sind und man sie schnell versteht, legen wir sie nach diesen Regeln an.
 
## 1. Checkliste
 
- [ ] Richtiges Repository gewählt (siehe 2)
- [ ] Kein bestehendes Issue zum gleichen Thema vorhanden
- [ ] Titel folgt der Konvention, ohne Umlaute (siehe 4.1)
- [ ] Passende Vorlage verwendet, Beschreibung vollständig (siehe 4.2 und 8)
- [ ] Issue-Typ und Projektfelder gesetzt (siehe 5)
- [ ] Task als Sub-Issue der User Story angelegt (siehe 6)
- [ ] Issue ist dem Projekt **Studienplaner Team1** zugeordnet
---
 
## 2. Repository auswählen
 
| Repository | Verwendung |
|---|---|
| **Orga** | Anforderungsanalyse, Konzepte, Projektorganisation, Dokumentation, teamübergreifende Abstimmungen. Auch Ideen und Vorschläge als To Dos. |
| **backend** | Datenbanken, Schnittstellen, serverseitige Funktionen. |
| **frontend** | Benutzeroberflächen, Komponenten, Umsetzung von Designs. |
 
> [!IMPORTANT]
> Das Repository richtet sich danach, **wo die Aufgabe bearbeitet wird**, nicht danach, wer das Issue erstellt.
 
Betrifft eine User Story Backend und Frontend, wird sie einem der beiden Repositories zugewiesen. Die Aufteilung läuft über Tasks, die jeweils im passenden Repository liegen.
 
---
 
## 3. Issue anlegen
 
1. Im GitHub Project die gewünschte Ansicht öffnen.
2. **Add item → New issue** wählen.
3. Repository und Vorlage auswählen.
4. Titel, Beschreibung und Felder ausfüllen, dann **Create** klicken.
Alternativ geht es im Repository unter **Issues → New issue**. Dann muss das Issue anschließend dem Project zugeordnet werden: rechts in der Leiste unter **Projects** das Projekt **Studienplaner Team1** auswählen.
 
---
 
## 4. Titel und Beschreibung
 
### 4.1 Titel
 
| Typ | Format | Beispiel |
|---|---|---|
| Epic | `E: ` + Thema (optional, für die Dozierenden nicht relevant) | `E: Nutzerverwaltung` |
| User Story | `US: ` + kurze Funktion | `US: Registrierungsformular erstellen` |
| Task | `T: ` + konkrete Aufgabe | `T: Issue-Vorlagen im Orga-Repo anlegen` |
| To Do | aussagekräftiger Titel, kein Präfix | |
 
Eigene Nummern wie „US 1.2“ gibt es nicht. Die Hierarchie entsteht über Sub-Issues (siehe 6).
 
> [!WARNING]
> **Keine Umlaute und kein ß im Titel** (stattdessen ae, oe, ue, ss). GitHub übernimmt den Titel in den Branch-Namen, und den dürfen wir nicht mehr ändern.
 
### 4.2 Beschreibung
 
Die Beschreibung muss ausreichen, damit andere das Issue verstehen und bearbeiten können: Hintergrund, Ziel, Umsetzung und Ergebnis. Die Vorlagen (siehe 8) geben die Struktur vor.
 
GitHub unterstützt Markdown, z. B. `- [ ] Aufgabe` (Checkliste), `**fett**`, `[Text](URL)`, `#12` (Issue verlinken).
 
---
 
## 5. Issue-Typ und Felder
 
| Typ | Wofür |
|---|---|
| **User Story** | Anforderung aus Sicht der Nutzer:innen |
| **Task** | konkrete technische oder organisatorische Aufgabe |
| **To Do** | einzelne Aufgaben, Ideen oder Konzepte, v. a. im Orga-Repo |
 
| Feld | Beschreibung |
|---|---|
| **Status** | Aktueller Bearbeitungsstand, wird laufend im Project gepflegt. |
| **Priority** | Wird im Sprint Planning festgelegt, im Refinement optional angepasst. |
| **Estimate** | Aufwandsschätzung nach Fibonacci (1, 2, 3, 5, 8, 13). |
| **Iteration** | Zuordnung zum Sprint, erfolgt in der Sprintplanung. |
 
Die Felder können beim Erstellen oder später im Project gesetzt werden. Labels werden aktuell nicht verwendet.
 
**User Stories**
 
- Beschreibung im Format „Als … möchte ich …, um …“.
- Messbare Akzeptanzkriterien.
- Estimate und Iteration sind gesetzt.
- Jede geplante User Story wird **selbst** der passenden Iteration zugeordnet. Nicht darauf verlassen, dass sie vom Epic geerbt wird, und ganze Stories zuordnen, nicht nur Tasks.
**Tasks**
 
- Ein Task ist Sub-Issue genau einer User Story, optional und ohne weitere Verschachtelung. Maximal 10 Tasks pro Story.
- Er wird in dem Repository angelegt, in dem die Arbeit stattfindet.
To Dos im Orga-Repo müssen diese Vorgaben nur erfüllen, soweit sie sinnvoll sind.
 
---
 
## 6. Tasks einer User Story zuordnen
 
1. Die User Story öffnen.
2. Unten bei **Sub-issues** auf **Create sub-issue** (neuer Task) oder **Add existing issue** (vorhandener Task) klicken.
3. Beim Anlegen das Repository wählen, in dem die Arbeit stattfindet.
Zusätzlich steht in der Beschreibung des Tasks, zu welcher Story er gehört:
 
```
Gehört zu: #<Nummer>
```
 
Liegt die Story in einem anderen Repository als der Task, muss das Repository mit dazu, sonst verweist `#12` auf das falsche Issue:
 
```
Gehört zu: fiw-studienplaner-team1/backend#12
```
 
---
 
## 7. Nach dem Anlegen
 
- **Branch:** Branches gibt es nur für Tasks, User Stories haben keinen eigenen Branch. Den Branch im Task unter **Development → Create a branch** im passenden Repository erstellen, siehe [[Branch anlegen]].
- **Status:** Im Project immer dem tatsächlichen Stand entsprechend aktualisieren, siehe [[How-to Projekt-Board]].
---
 
## 8. Issue-Templates
 
Alle Vorlagen liegen zentral im Repository [`.github`](https://github.com/fiw-studienplaner-team1/.github) der Organisation, im Ordner `.github/ISSUE_TEMPLATE/`. GitHub bietet sie beim Anlegen eines Issues in allen Repositories der Organisation an.
 
### 8.1 Vorlagen verwenden
 
Beim Anlegen die Vorlage wählen, die zum Issue-Typ passt, und die vorgesehenen Abschnitte ausfüllen.
 
| Vorlage | Datei | Verwendung |
|---|---|---|
| **Epic** | `epic.md` | Übergeordnetes Thema, das in mehrere User Stories aufgeteilt wird. |
| **User Story** | `user-story.md` | Anforderung aus Sicht der Nutzer:innen, in allen Repositories. |
| **Task** | `task.md` | Konkrete Aufgabe zu einer User Story, in dem Repository, in dem die Arbeit stattfindet. |
| **To Do** | `to-do.md` | Einzelne Aufgaben, Ideen, Anforderungen oder konzeptionelle Themen, v. a. im Orga-Repository. |
 
### 8.2 Vorlagen anpassen
 
1. Im Repository `.github` den Ordner `.github/ISSUE_TEMPLATE/` öffnen.
2. Die gewünschte Markdown-Datei ändern oder eine neue anlegen.
3. Die Änderung per Branch und Pull Request nach dem [[Git-Workflow]] einbringen.
Die Änderung gilt danach für alle Repositories. Anpassungen bitte mit dem Team abstimmen.
 
### 8.3 Technische Voraussetzungen
 
- Das Repository muss `.github` heißen und öffentlich sein. Die Vorlagen sind Markdown-Dateien (`.md`) im Ordner `.github/ISSUE_TEMPLATE/`.
- Repositories ohne eigenen Ordner `.github/ISSUE_TEMPLATE/` nutzen automatisch die zentralen Vorlagen. Ein eigener Ordner ersetzt sie komplett (kein Zusammenführen).
> [!CAUTION]
> In den einzelnen Repositories **keine eigenen Vorlagen** ablegen. Sonst sind dort die zentralen Vorlagen weg.
 
---
 
## 9. Wenn etwas schiefgeht
 
| Problem | Was tun |
|---|---|
| Issue im falschen Repository angelegt | Im Issue rechts unten **Transfer issue** wählen und das richtige Repository auswählen. |
| Issue taucht nicht im Board auf | Im Issue rechts unter **Projects** das Projekt **Studienplaner Team1** auswählen. |
| Umlaut im Titel, Branch gibt es noch nicht | Titel einfach korrigieren, dann erst den Branch erzeugen. |
| Umlaut im Titel, Branch gibt es schon | Branch-Namen nicht ändern. Beim nächsten Issue darauf achten. |
| Die Vorlagen werden nicht angeboten | Das Repository hat wahrscheinlich einen eigenen Ordner `.github/ISSUE_TEMPLATE/` (siehe 8.3). |
| Task hängt unter der falschen Story | In der Story bei **Sub-issues** den Task entfernen und in der richtigen Story hinzufügen. |
 