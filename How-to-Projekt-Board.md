# Work in Progress bitte ergänzen

# How-to Projekt-Board

Unser Projekt-Board **Studienplaner Team1** ist der zentrale Ort für alle Aufgaben im Projekt. Hier sieht man, was ansteht, wer woran arbeitet und was fertig ist.

---

## Das Wichtigste vorweg: ein Projekt, mehrere Views

*Backlog board*, *Priority board*, *Team items*, *Roadmap* und *My items* sind **keine getrennten Boards**, sondern verschiedene Ansichten (*Views*) auf **dieselben Issues**. Sie zeigen die Issues nur unterschiedlich an: als Spalten, als Tabelle, als Zeitleiste oder gefiltert.

Das heißt: Wird ein Issue in einer View verschoben oder geändert, ist es in allen anderen Views genauso geändert.

Die Views sind oben als Tabs zu sehen:

| View | Wofür | Unterseite |
|---|---|---|
| **Backlog board** | Spalten nach Status, Hauptarbeitsansicht | [Backlog board](Projekt-Board-Backlog-board) |
| **Priority board** | Issues nach Priorität | [Priority board](Projekt-Board-Priority-board) |
| **Team items** | Tabelle mit allen Issues | [Team items](Projekt-Board-Team-items) |
| **Roadmap** | Zeitleiste | [Roadmap](Projekt-Board-Roadmap) |
| **My items** | Nur die eigenen Issues | [My items](Projekt-Board-My-items) |

<img width="1300" alt="image" src="https://github.com/user-attachments/assets/7bb5f904-e9ed-4761-808d-20150e7c77df" />

---

## Die Spalten (Status)

Jedes Issue hat einen **Status**. Im Backlog board entspricht jeder Status einer Spalte.

| Status | Bedeutung | Wer verschiebt hierhin | Wann |
|---|---|---|---|
| **Backlog** | Noch nicht begonnen | automatisch / wer das Issue anlegt | beim Anlegen |
| **Sprint Backlog** | Für den aktuellen Sprint eingeplant | *(ergänzen)* | im Sprint Planning |
| **In progress** | Wird gerade bearbeitet | die zugewiesene Person | sobald sie mit der Arbeit anfängt |
| **Ready for Team-Review** | Fertig, wartet auf Review durchs Team | die zugewiesene Person | wenn die Arbeit erledigt ist |
| **Ready for Review** | Vom Team geprüft, wird den Profs im Review gezeigt | *(ergänzen)* | *(ergänzen)* |
| **Done** | Abgeschlossen | **nur die Profs** | im Sprint-Review |

> [!IMPORTANT]
> Issues werden automatisch **geschlossen**, sobald sie nach *Ready for Team-Review* verschoben werden. Sie bleiben trotzdem auf dem Board und wandern weiter durch die Spalten.

> [!WARNING]
> Nach **Done** verschieben ausschließlich die Profs. Bitte keine Issues selbst nach Done ziehen.

Verschieben geht per Drag-and-drop im Backlog board oder im Issue selbst über **Projects → Studienplaner Team1 → Status**.

---

## Was man auf einer Karte sieht

<img width="400" alt="image" src="https://github.com/user-attachments/assets/d66ebe31-e266-418f-b170-e3a0db0ee6fe" />

- **Repository und Nummer**, z. B. `Orga #12` oder `backend #48`
- **Titel** des Issues
- **Icon**: offener Kreis = Issue ist offen, lila Haken = Issue ist geschlossen
- **Avatare** der zugewiesenen Personen (oben rechts)
- **Sprint**, z. B. `Sprint 1`
- **Issue type**: Epic, User Story, Task, Feature, Bug
- **Fortschrittsbalken** (bei Issues mit Sub-Issues), z. B. `2 / 5` = 2 von 5 Sub-Issues erledigt

Ein Klick auf die Karte öffnet das Issue in einer Seitenleiste, wo alle Felder bearbeitet werden können.

---

## Spaltenkopf

Im Kopf jeder Spalte stehen:

- die **Anzahl** der Issues in der Spalte
- **Estimate**: die Summe aller Estimate-Werte der Issues in dieser Spalte
- **…**: Menü der Spalte (z. B. Spaltenbeschreibung bearbeiten)
- **+**: neues Issue direkt in dieser Spalte anlegen (siehe [How-to Issues anlegen](How-to-Issues-anlegen))

---

## Filtern

Oben über dem Board ist das Feld **Filter by keyword or by field**. Man kann einfach ein Stichwort eintippen oder nach Feldern filtern.

### Nützliche Filter

| Filter | Zeigt |
|---|---|
| `sprint:"Sprint 1"` | alle Issues aus Sprint 1 |
| `sprint:@current` | alle Issues aus dem aktuellen Sprint (passt sich automatisch an) |
| `sprint:@next` | alle Issues aus dem nächsten Sprint |
| `assignee:@me` | alle Issues, die mir zugewiesen sind |
| `assignee:github-name` | alle Issues einer bestimmten Person |
| `no:assignee` | alle Issues ohne zugewiesene Person |
| `status:"In progress"` | alle Issues mit diesem Status |
| `milestone:"Review 1"` | alle Issues für Review 1 |
| `repo:fiw-studienplaner-team1/backend` | nur Issues aus dem Backend-Repo |
| `is:open` / `is:closed` | nur offene / nur geschlossene Issues |
| `-status:Done` | alles außer Done (ein `-` davor schließt aus) |

Mehrere Filter können kombiniert werden, einfach mit Leerzeichen getrennt, z. B. `sprint:@current assignee:@me`.

<img width="1300" alt="image" src="https://github.com/user-attachments/assets/01ec354d-f31b-46d1-948b-a2237f3d430c" />

### Gefilterte Ansicht teilen

Der Filter steht automatisch in der Adresszeile des Browsers. Um eine gefilterte Ansicht mit anderen zu teilen:

1. Filter eingeben
2. URL aus der Adresszeile kopieren
3. Link teilen, z. B. im Chat oder im Wiki

### Save oder Discard?

Sobald gefiltert wird, erscheinen rechts neben dem Filterfeld **Discard** und **Save**.

> [!CAUTION]
> **Save** speichert den Filter dauerhaft in der View, und zwar **für alle**. Danach sehen alle anderen die View nur noch gefiltert.
> Zum Teilen reicht es, den Link zu kopieren. Danach bitte **Discard** klicken.

---

## View-Einstellungen

Über den Pfeil neben dem Namen der View (bzw. das Zahnrad **View** rechts) lassen sich einstellen:

- **Layout**: Board, Table oder Roadmap
- **Group by**: wonach gruppiert wird (z. B. Status, Priority, Sprint)
- **Sort by**: wonach sortiert wird
- **Fields**: welche Felder auf den Karten bzw. in der Tabelle angezeigt werden
- **Slice by**: schnelles Aufteilen nach einem Feld in einer Seitenleiste

> [!CAUTION]
> Auch hier gilt: Änderungen an einer View, die gespeichert werden, gelten für alle. Wer etwas ausprobieren will, legt sich lieber über **+ New view** eine eigene View an.

---

## Das Menü an einer Karte

Über **…** an einer Karte gibt es u. a.:

| Option | Was passiert |
|---|---|
| **Archive** | Karte verschwindet vom Board, bleibt aber im Projekt und kann wiederhergestellt werden |
| **Remove from project** | Karte wird aus dem Projekt entfernt, das Issue selbst bleibt im Repository bestehen |

Ein Issue wird **nicht** über das Board gelöscht, sondern nur im Issue selbst. Bitte vorher im Team absprechen.

---

## Weitere Funktionen oben rechts

| Funktion | Wofür |
|---|---|
| **Add status update** | Kurzer Statusbericht zum Projekt (z. B. „on track“) mit Text |
| **Insights** | Diagramme zum Projekt, z. B. wie viele Issues in welchem Status sind oder ein Burndown pro Sprint |
| **Workflows** | Automatisierungen, die Karten selbstständig verschieben oder Felder setzen (siehe unten) |

### Aktive Workflows

Damit sich niemand wundert, warum eine Karte von selbst wandert, hier die aktiven Automatisierungen:

| Workflow | Was er macht |
|---|---|
| *(ergänzen)* | *(ergänzen)* |
| *(ergänzen)* | *(ergänzen)* |
