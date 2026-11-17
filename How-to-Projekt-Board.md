# How-to Projekt-Board
 
**Stand:** 17.11.2026
 
Unser Projekt-Board **Studienplaner Team1** ist der zentrale Ort für alle Aufgaben im Projekt: Hier sieht man, was ansteht, wer woran arbeitet und was fertig ist.
 
## 1. Rahmen
 
- Pro Team gibt es genau ein GitHub Project und je ein Repo für Frontend und Backend (bei uns zusätzlich Orga).
- Die Dozierenden haben Zugriff auf alle Repos und das Project.
- Links, GitHub-Handles und E-Mail-Adressen aller Teammitglieder gehen im 1. Sprint möglichst früh an die Dozierenden.
---
 
## 2. Ein Projekt, mehrere Views
 
Die Tabs oben sind **keine getrennten Boards**, sondern verschiedene Ansichten (*Views*) auf **dieselben Issues**. Wird ein Issue in einer View geändert, ist es in allen anderen Views genauso geändert.
 
| View | Wofür |
|---|---|
| [Backlog board](Projekt-Board-Backlog-board) | Spalten nach Status, Hauptarbeitsansicht |
| [Priority board](Projekt-Board-Priority-board) | Issues nach Priorität |
| [Team items](Projekt-Board-Team-items) | Tabelle mit allen Issues |
| [Roadmap](Projekt-Board-Roadmap) | Zeitleiste |
| [My items](Projekt-Board-My-items) | nur die eigenen Issues |
 
<img width="1300" alt="image" src="https://github.com/user-attachments/assets/7bb5f904-e9ed-4761-808d-20150e7c77df" />

---
 
## 3. Die Spalten (Status)
 
Jedes Issue hat einen **Status**, im Backlog board entspricht jeder Status einer Spalte. Der Weg eines Issues:
 
**Backlog → Sprint Backlog → In progress → Ready for Team-Review → Review → Done**
 
| Status | Bedeutung | Wer verschiebt / wann |
|---|---|---|
| **Backlog** | Vorhaben und Ideen, noch nicht begonnen | automatisch, beim Anlegen |
| **Sprint Backlog** | Aufgaben zum Sprintziel | *(ergänzen)*, im Sprint Planning |
| **In progress** | Jemand arbeitet daran | die zugewiesene Person, sobald sie anfängt |
| **Ready for Team-Review** | Wird vom Team geprüft | Tasks: **automatisch**, sobald der Pull Request verknüpft ist · User Stories: **von Hand** (siehe unten) |
| **Review** | Für uns „Done“: gemergt, Issue geschlossen, bereit für die Profs | **automatisch**, wenn der Pull Request gemergt wird |
| **Done** | Von den Profs abgenommen | **nur die Profs**, im Sprint Review |
 
Bis einschließlich *Ready for Team-Review* ist das Issue offen.
 
Jede Person weist sich Aufgaben selbst zu (**Assignees** im Issue), unter Berücksichtigung der gemeinsamen Priorisierung.
 
### Tasks und User Stories laufen unterschiedlich
 
**Tasks** haben einen Branch und einen Pull Request. Ab dem Pull Request läuft alles automatisch, sofern der Pull Request mit dem Task **verknüpft** ist: im Issue unter **Development** oder mit `Closes #<Nummer>` in der Beschreibung des Pull Requests. Beim Merge wird der Task geschlossen.
 
**User Stories** haben keinen Branch und keinen Pull Request. Wenn alle Tasks erledigt sind, schiebt die zuständige Person die Story **von Hand** von *In progress* nach *Ready for Team-Review*, damit noch jemand drüberschaut.
 
> [!IMPORTANT]
> Eine User Story schließt sich **nicht** automatisch, wenn alle ihre Tasks geschlossen sind.
 
> [!WARNING]
> Nach **Done** verschieben ausschließlich die Profs. Bitte keine Issues selbst nach Done ziehen.
 
Verschieben geht per Drag-and-drop im Backlog board oder im Issue über **Projects → Studienplaner Team1 → Status**.
 
---
 
## 4. Karten und Spaltenkopf
 
<img width="400" alt="image" src="https://github.com/user-attachments/assets/d66ebe31-e266-418f-b170-e3a0db0ee6fe" />

Auf einer Karte sieht man:
 
- **Repository und Nummer**, z. B. `Orga #12`, und den **Titel**
- **Icon**: offener Kreis = Issue offen, lila Haken = geschlossen
- **Avatare** der zugewiesenen Personen
- **Sprint** und **Issue type** (Epic, User Story, Task, Feature, Bug)
- **Fortschrittsbalken** bei Issues mit Sub-Issues, z. B. `2 / 5` = 2 von 5 Sub-Issues erledigt
Ein Klick auf die Karte öffnet das Issue in einer Seitenleiste, in der alle Felder bearbeitet werden können.
 
Im Kopf jeder Spalte stehen die **Anzahl** der Issues, die Summe der **Estimates**, das Menü **…** (z. B. Spaltenbeschreibung bearbeiten) und **+**, um direkt in dieser Spalte ein Issue anzulegen (siehe [[How-to Issues anlegen]]).
 
---
 
## 5. Filtern
 
Im Feld **Filter by keyword or by field** über dem Board kann man ein Stichwort eintippen oder nach Feldern filtern. Mehrere Filter werden mit Leerzeichen kombiniert, z. B. `sprint:@current assignee:@me`.
 
### 5.1 Nützliche Filter
 
| Filter | Zeigt |
|---|---|
| `sprint:@current` | Issues aus dem aktuellen Sprint (passt sich automatisch an) |
| `sprint:"Sprint 1"` | Issues aus einem bestimmten Sprint |
| `assignee:@me` | Issues, die mir zugewiesen sind |
| `no:assignee` | Issues ohne zugewiesene Person |
| `status:"In progress"` | Issues mit diesem Status |
| `repo:fiw-studienplaner-team1/backend` | nur Issues aus dem Backend-Repo |
| `is:open` / `is:closed` | nur offene / nur geschlossene Issues |
| `-status:Done` | alles außer Done (ein `-` davor schließt aus) |
 
<img width="1300" alt="image" src="https://github.com/user-attachments/assets/01ec354d-f31b-46d1-948b-a2237f3d430c" />

### 5.2 Filter teilen und speichern
 
Der Filter steht automatisch in der Adresszeile. Zum Teilen die URL kopieren und z. B. im Chat oder Wiki einfügen. Danach rechts neben dem Filterfeld **Discard** klicken.
 
> [!CAUTION]
> **Save** speichert den Filter dauerhaft in der View, und zwar **für alle**. Danach sehen alle anderen die View nur noch gefiltert.
 
---
 
## 6. View-Einstellungen
 
Über den Pfeil neben dem Namen der View (oder das Zahnrad **View**) lassen sich **Layout** (Board, Table, Roadmap), **Group by**, **Sort by**, **Fields** und **Slice by** einstellen.
 
Gespeicherte Änderungen gelten für alle. Zum Ausprobieren legt man sich über **+ New view** eine eigene View an.
 
---
 
## 7. Menü an einer Karte
 
| Option | Was passiert |
|---|---|
| **Archive** | Die Karte verschwindet vom Board, bleibt im Projekt und kann wiederhergestellt werden. |
| **Remove from project** | Die Karte wird aus dem Projekt entfernt, das Issue bleibt im Repository bestehen. |
 
Gelöscht wird ein Issue nicht über das Board, sondern nur im Issue selbst. Bitte vorher im Team absprechen.
 
---
 
## 8. Weitere Funktionen und Workflows
 
Oben rechts gibt es drei Funktionen:
 
- **Add status update**: kurzer Statusbericht zum Projekt (z. B. „on track“)
- **Insights**: Diagramme, z. B. Issues pro Status oder ein Burndown pro Sprint
- **Workflows**: Automatisierungen, die Karten selbstständig verschieben oder Felder setzen
### 8.1 Aktive Workflows
 
Damit sich niemand wundert, warum eine Karte von selbst wandert:
 
| Workflow | Was er macht |
|---|---|
| **Pull request linked to issue** | Wird ein Pull Request mit einem Issue verknüpft, springt das Issue auf *Ready for Team-Review*. |
| **Pull request merged** | Wird ein Pull Request gemergt, wird der Status auf *Review* gesetzt. |
| **Item closed** | Wird ein Issue geschlossen, wird der Status auf *Ready for Team-Review* gesetzt. |
| **Auto-close issue** | Wechselt der Status auf *Review*, wird das Issue automatisch geschlossen. |
| **Auto-add sub-issues to project** | Sub-Issues eines Items im Project werden automatisch ins Project aufgenommen. |
 
Die Workflows findet man im Project oben rechts über **…** → **Workflows**.
 
---
 
## 9. Was wir wo dokumentieren
 
Entscheidungen, Reviews und gegenseitige Unterstützung dokumentieren wir in Issues, Pull Requests, Discussions oder im Wiki.
 
---
 
## 10. Wenn etwas schiefgeht
 
| Problem | Was tun |
|---|---|
| Karte wandert von selbst in eine andere Spalte | Das sind die Workflows, siehe 8.1. |
| Issue taucht nicht im Board auf | Im Issue rechts unter **Projects** das Projekt **Studienplaner Team1** auswählen. Oder es ist archiviert: im Board über **…** → **Archived items** wiederherstellen. |
| View zeigt plötzlich nur noch einen Teil der Issues | Jemand hat einen Filter mit **Save** gespeichert. Filter leeren und erneut **Save**, oder im Team Bescheid geben. |
| Task nach dem Merge nicht in *Review* | Prüfen, ob der Pull Request mit dem Task verknüpft war (**Development** oder `Closes #<Nummer>`). Sonst den Status von Hand setzen. |
| Issue aus Versehen nach *Done* gezogen | Zurück in die vorherige Spalte schieben. Nach Done verschieben nur die Profs. |
 