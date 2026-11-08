# How-to: Issues anlegen

**Stand:** 07.11.2026 (Dokument erstellt am 16.10.26)
**Status:** Entwurf – einzelne Konventionen müssen noch im Team abgestimmt werden.

## Inhaltsverzeichnis

1. [Checkliste](#1-checkliste)
2. [Das passende Repository auswählen](#2-das-passende-repository-auswählen)
3. [Issue im GitHub Project anlegen](#3-issue-im-github-project-anlegen)
4. [Titel und Beschreibung ausfüllen](#4-titel-und-beschreibung-ausfüllen)
5. [Issue-Typ und weitere Felder setzen](#5-issue-typ-und-weitere-felder-setzen)
6. [Issue erstellen und anschließend ergänzen](#6-issue-erstellen-und-anschließend-ergänzen)
7. [Automatische Issue-Templates](#7-automatische-issue-templates)

---

## 1. Checkliste

Vor dem Erstellen bzw. Abschließen eines neuen Issues kannst du diese Punkte prüfen:

- [ ] Richtiges Repository ausgewählt (`Orga`, `backend` oder `frontend`)
- [ ] Aussagekräftigen, lesbaren Titel vergeben
- [ ] Bei User Stories und Tasks das richtige Präfix verwendet
- [ ] Keine Umlaute und kein `ß` im Issue-Titel verwendet
- [ ] Beschreibung und gegebenenfalls Akzeptanzkriterien ergänzt
- [ ] Assignee zugewiesen
- [ ] Issue type geprüft
- [ ] User Story einer passenden Iteration zugeordnet
- [ ] Parent issue und weitere Verknüpfungen gesetzt, falls erforderlich
- [ ] Issue dem Project Board **Studienplaner Team1** hinzugefügt

---

## 2. Das passende Repository auswählen

Bevor du ein Issue erstellst, überlege, in welchem Repository die Aufgabe umgesetzt oder dokumentiert werden soll.

| Repository | Wann ist es passend? |
|---|---|
| `Orga` | Für organisatorische Themen, teamübergreifende Absprachen und Aufgaben rund um die Projektorganisation oder Dokumentation. Hier kannst du auch Vorschläge machen. Bei Bedarf können Issues in ein anderes Repository verschoben werden. |
| `backend` | Für Aufgaben an Backend-Logik, Services, APIs und Datenverarbeitung. |
| `frontend` | Für Aufgaben an der Benutzeroberfläche, Formularen, Navigation und Frontend-Komponenten. |

**Wichtig:** Wenn eine User Story sowohl Backend als auch Frontend betrifft, wird sie gemäß unserem Workflow einem der beiden Produkt-Repositories zugeordnet. Die Umsetzung wird anschließend über einzelne Tasks für Backend und Frontend aufgeteilt.

### Repository beim Anlegen kontrollieren

Wenn du ein Issue über das GitHub Project erstellst, wird im Erstellungsdialog angezeigt, in welchem Repository das Issue angelegt wird. Standardmäßig ist häufig das `backend`-Repository vorausgewählt.

Kontrolliere deshalb vor dem Erstellen immer, ob das richtige Repository ausgewählt ist.

---

## 3. Issue im GitHub Project anlegen

1. Öffne das GitHub Project **Studienplaner Team1**.
2. Wechsle zum **Backlog board**.
3. Scrolle im Backlog-Feld nach unten.
4. Klicke auf **„+ Hier den Namen des Issues eingeben“**.
5. Gib den Titel des Issues ein.
6. Wähle **„Create new issue“** oder bestätige mit Enter.

Achte darauf, die richtige Option auszuwählen:

- **Create new issue:** Erstellt ein neues Issue im ausgewählten Repository.
- **Create a draft:** Erstellt zunächst nur einen Entwurf im Project. Dieser ist nicht direkt mit einem Repository verknüpft. Für reguläre Aufgaben ist das normalerweise nicht die gewünschte Option.
- **Add item from repository:** Fügt ein bereits vorhandenes Issue aus einem Repository zum Project hinzu. Beispiel bei uns: Ein Teammitglied legt ein Issue direkt im `backend`-Repository an (Tab *Issues* → *New issue*) und es ist noch nicht im Backlog board. Über diese Option holst du es ins Project **Studienplaner Team1**.

Im Erstellungsdialog kannst du sehen, in welchem Repository das neue Issue angelegt wird. Prüfe die Auswahl, bevor du fortfährst.

---

## 4. Titel und Beschreibung ausfüllen

### 4.1 Titel

Der Titel soll kurz und eindeutig beschreiben, worum es in dem Issue geht.

Für Entwicklungs-Issues gelten die im Team-Workflow festgelegten Bezeichnungen:

- `E: ...` für ein Epic (optional)
- `US: ...` für eine User Story
- `T: ...` für einen Task

Beispiele:

```text
US: Benutzerkonto erstellen
T: Eingabeformular fuer die Registrierung umsetzen
E: Benutzerverwaltung aufbauen
```

**Wichtig:**

- Der Titel enthält ein Verb und beschreibt kurz, was gemacht werden soll.
- Keine Umlaute und kein `ß` verwenden – auch nicht in Issue-Titeln. Der Branch-Name wird aus dem Titel erzeugt und darf nicht geändert werden.
- Ersetze `ä` durch `ae`, `ö` durch `oe`, `ü` durch `ue` und `ß` durch `ss`.
- Keine zusätzlichen Nummerierungen wie `US 1.2` oder `T3` verwenden.
- Die Präfixe `E:`, `US:` und `T:` gelten in allen Repositories. Auch im `Orga`-Repository verwenden wir dieselbe Notation.

### 4.2 Beschreibung

Die Beschreibung erklärt, was gemacht werden soll und welches Ergebnis erwartet wird. Sie sollte so konkret sein, dass andere Teammitglieder die Aufgabe nachvollziehen und bearbeiten können.

Je nach Issue-Typ gehören unterschiedliche Informationen hinein:

**User Story**

Eine User Story beschreibt eine Anforderung aus Sicht der Nutzerinnen und Nutzer. Sie benötigt klare und überprüfbare Akzeptanzkriterien.

Beispielstruktur:

```markdown
## Beschreibung
Als [Nutzergruppe] möchte ich [Funktion], damit [Nutzen].

## Akzeptanzkriterien
- [ ] Kriterium 1 ist erfüllt.
- [ ] Kriterium 2 ist erfüllt.
- [ ] Kriterium 3 ist erfüllt.
```

**Task**

Ein Task beschreibt eine konkrete Teilaufgabe, die zur Umsetzung einer User Story beiträgt.

Beispielstruktur:

```markdown
## Aufgabe
Was soll konkret umgesetzt werden?

## Erwartetes Ergebnis
Woran ist erkennbar, dass die Aufgabe abgeschlossen ist?
```

### 4.3 Markdown in der Beschreibung

GitHub unterstützt Markdown. Damit kannst du Beschreibungen übersichtlich strukturieren.

Nützliche Möglichkeiten:

| Funktion | Schreibweise |
|---|---|
| Überschrift | `## Überschrift` |
| Aufzählung | `- Punkt` |
| Nummerierte Liste | `1. Punkt` |
| Checkbox | `- [ ] Aufgabe` |
| Erledigte Checkbox | `- [x] Aufgabe` |
| Issue verlinken | `#47` |
| Teammitglied erwähnen | `@github-name` |
| Code markieren | `` `Code` `` |
| Codeblock | Drei Backticks vor und nach dem Code |

Du kannst außerdem Links, Dateien, Bilder und weitere Markdown-Elemente in die Beschreibung einfügen.

---

## 5. Issue-Typ und weitere Felder setzen

Im Erstellungsdialog können – abhängig vom Repository und der Project-Konfiguration – verschiedene Felder ausgefüllt werden.

### Felder beim Erstellen

| Feld | Bedeutung / Vorgehen |
|---|---|
| **Assignees** | Personen, die dem Issue zugeordnet sind. Laut Workflow weist sich jede Person ihre Tasks selbst zu. |
| **Labels** | Werden bei uns nicht gesetzt. |
| **Issue type** | Legt fest, ob es sich beispielsweise um ein Epic, eine User Story oder einen Task handelt. |
| **Priority** | Kennzeichnet die Priorität. Sie wird im Sprint Planning festgelegt und im Refinement bei Bedarf angepasst. |
| **Project** | Das Issue soll dem Project **Studienplaner Team1** zugeordnet sein. |

### Weitere Felder nach dem Erstellen

Nach dem Anlegen kannst du in der rechten Seitenleiste weitere Angaben ergänzen.

| Feld | Verwendung |
|---|---|
| **Status** | Zeigt den aktuellen Bearbeitungsstand im Project an. |
| **Estimate** | Für jede User Story ist laut Workflow eine Schätzung aus der Fibonacci-Reihe einzutragen: `1`, `2`, `3`, `5`, `8` oder `13`. Die Schätzung erfolgt über dieses Feld. |
| **Iteration** | Jede geplante User Story wird einzeln der passenden Iteration zugeordnet. Nicht nur die Tasks oder das übergeordnete Epic zuweisen. |
| **Parent issue** | Verknüpft ein untergeordnetes Issue mit seinem übergeordneten Issue, beispielsweise einen Task mit einer User Story. |
| **Relates to** | Stellt eine Beziehung zu einem anderen Issue her, ohne eine übergeordnete/untergeordnete Struktur abzubilden. |
| **Development** | Hier kannst du einen Branch erstellen oder einen Pull Request mit dem Issue verknüpfen. |

**Nicht verwendet:** Labels, Effort, Weight (Gewichtung) und Milestones.

### Regeln für die Issue-Struktur

Für die Entwicklungsplanung gelten folgende Regeln:

- Ein Epic (`E:`) ist optional.
- Eine User Story (`US:`) kann direkt im Backlog stehen oder einem Epic untergeordnet sein.
- Ein Task (`T:`) gehört immer genau zu einer User Story.
- Tasks werden nicht weiter verschachtelt.
- Pro User Story sind maximal zehn Tasks vorgesehen.
- Jede User Story erhält eine eigene Estimate-Schätzung aus der Fibonacci-Reihe.
- Jede geplante User Story wird einzeln einer Iteration zugeordnet.

---

## 6. Issue erstellen und anschließend ergänzen

Wenn Titel, Beschreibung und die verfügbaren Felder ausgefüllt sind, kannst du das Issue erstellen.

Dafür gibt es im Dialog die Schaltfläche **Create**. Alternativ kannst du `Cmd + Enter` (Mac) bzw. `Ctrl + Enter` (Windows) verwenden.

Nach dem Erstellen kannst du das Issue öffnen und die noch fehlenden Angaben in der rechten Seitenleiste ergänzen.

### Branch erstellen

Für Entwicklungsaufgaben wird der Branch direkt aus dem Issue heraus erstellt:

1. Öffne das Issue.
2. Gehe zum Bereich **Development**.
3. Wähle **Create a branch**.
4. Verwende den automatisch erzeugten Branch-Namen unverändert.

Branches werden immer direkt aus dem zugehörigen Issue erstellt und nicht nachträglich umbenannt.

### Status im Project

Der Status wird entsprechend dem tatsächlichen Bearbeitungsstand gepflegt:

- **Backlog:** Vorhaben und Ideen.
- **Sprint Backlog:** Todos zum Sprintziel.
- **In Progress:** Jemand arbeitet daran. Bei Entwicklungs-Issues wird der Branch aus dem Issue erstellt.
- **Review for Team:** Das Ergebnis wird im Team gezeigt, besprochen und reviewt. Bei Entwicklungs-Issues ist das der Pull Request.
  - Bei Entwicklungs-Issues muss das Issue nach dem Erstellen des Pull Requests händisch in diese Spalte verschoben werden.
  - Hier bleiben Issues, die schon im Review sind, aber noch nicht gemergt und damit noch nicht fertig für die Lehrenden sind.
- **Ready for Review:** Fertig für die Lehrenden. Bei Entwicklungs-Issues ist das Issue geschlossen und auf `main` gemergt. Bei Issues ohne Code liegt das Ergebnis zum Beispiel im Wiki, und offene Fragen sind geklärt oder gekennzeichnet.
- **Done:** Nur die Lehrenden entscheiden, ob ein Issue auf „Done“ kommt. Issues werden nicht eigenständig auf „Done“ gesetzt.

**Beispiel für ein Issue ohne Code (Datenbank):**

1. Solange Kassandra und Brenda an der Datenbank arbeiten, steht das Issue auf **In Progress**.
2. Sobald sie sagen, dass sie das Ergebnis dem Team zeigen und besprechen können, kommt es auf **Review for Team**.
3. Sobald die Datenbank im Wiki abliegt und Fragen geklärt oder gekennzeichnet sind, kommt es auf **Ready for Review**.

---

## 7. Automatische Issue-Templates

Wir haben Issue-Templates eingerichtet. Dadurch sind beim Erstellen eines Issues bereits bestimmte Felder und Hinweise vorgegeben. Das hilft dabei, Informationen einheitlich und vollständig zu erfassen.

Die aktuelle Version der Templates findest du im Wiki:

- [Templates zu Epics und Tasks](https://github.com/fiw-studienplaner-team1/Orga/wiki/Templates-Issues)
- [Templates zu User Story](https://github.com/fiw-studienplaner-team1/Orga/wiki/Templates-zu-User-Story)

Wir verwenden **Markdown-Templates (`.md`)**.

### 7.1 Template beim Anlegen auswählen

Wenn du ein Issue direkt im Repository anlegst (Tab **Issues** → **New issue**), bietet GitHub dir die Vorlagen zur Auswahl an. Wähle passend zur Aufgabe die Vorlage für **Epic**, **User Story** oder **Task** und klicke auf **Get started**. In den Vorlagen sind Titel-Präfix (z. B. `E: `) und Issue type bereits vorbelegt. Ergänze danach Titel und Beschreibung.

### 7.2 Wo werden die Templates abgelegt?

Issue-Templates werden im jeweiligen Repository auf dem Default Branch im Ordner `.github/ISSUE_TEMPLATE/` gespeichert.

Beispiel:

```text
.github/
└── ISSUE_TEMPLATE/
    ├── epic.md
    └── task.md
```

Markdown-Templates haben die Dateiendung `.md`. Optional kann zusätzlich eine `config.yml` verwendet werden, um die Auswahl bzw. Darstellung der Vorlagen zu konfigurieren.

**Wichtig:** Die Vorlagen sind für jedes Repository individuell eingerichtet. Ein Template im `backend`-Repository steht nicht automatisch auch im `frontend`- oder `Orga`-Repository zur Verfügung.

### 7.3 Welche Templates gibt es?

Jedes Repository (`Orga`, `backend`, `frontend`) hat Templates für Epic, User Story und Task. Für das `Orga`-Repository gibt es eine eigene User-Story-Vorlage, die zu Orga-Aufgaben passt.

### 7.4 Wie werden Templates eingerichtet?

1. Öffne das betreffende Repository.
2. Erstelle auf dem Default Branch den Ordner `.github/ISSUE_TEMPLATE/`, falls er noch nicht existiert.
3. Lege darin eine Markdown-Datei (`.md`) für das gewünschte Template an.
4. Hinterlege die Fragen, Hinweise und Felder, die beim Erstellen eines Issues angezeigt werden sollen.
5. Committe die Dateien auf den Default Branch.
6. Prüfe anschließend über **New issue**, ob die Vorlage im Repository angeboten wird.

Die Einrichtung erfolgt für jedes Repository separat.

Weiterführende Dokumentation von GitHub:  
[About issue and pull request templates](https://docs.github.com/de/communities/using-templates-to-encourage-useful-issues-and-pull-requests/about-issue-and-pull-request-templates)

---

Siehe auch: [Git und GitHub Workflow](https://github.com/fiw-studienplaner-team1/Orga/wiki/Git-und-GitHub-Workflow) · [Pull-Requests-Workflow](https://github.com/fiw-studienplaner-team1/Orga/wiki/Pull%E2%80%90Requests%E2%80%90Workflow) · [Templates zu Epics und Tasks](https://github.com/fiw-studienplaner-team1/Orga/wiki/Templates-Issues) · [Templates zu User Story](https://github.com/fiw-studienplaner-team1/Orga/wiki/Templates-zu-User-Story)
