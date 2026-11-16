# How-to: Issues anlegen

**Stand:** 16.11.2026

## Inhaltsverzeichnis

1. [Checkliste](#1-checkliste)
2. [Repository auswählen](#2-repository-auswählen)
3. [Issue anlegen](#3-issue-anlegen)
4. [Titel und Beschreibung](#4-titel-und-beschreibung)
   - [4.1 Titel](#41-titel)
   - [4.2 Beschreibung](#42-beschreibung)
5. [Issue-Typ und Felder](#5-issue-typ-und-felder)
6. [Nach dem Anlegen](#6-nach-dem-anlegen)
7. [Issue-Templates](#7-issue-templates)
   - [7.1 Vorlagen verwenden](#71-vorlagen-verwenden)
   - [7.2 Übersicht](#72-übersicht)
   - [7.3 Technische Voraussetzungen](#73-technische-voraussetzungen)
   - [7.4 Vorlagen anpassen](#74-vorlagen-anpassen)

## 1. Checkliste

- [ ] Richtiges Repository gewählt (siehe 2)
- [ ] Kein bestehendes Issue zum gleichen Thema vorhanden
- [ ] Titel folgt der Konvention (siehe 4.1)
- [ ] Passende Vorlage verwendet, Beschreibung vollständig (siehe 4.2 und 7)
- [ ] Issue-Typ und Projektfelder gesetzt (siehe 5)
- [ ] Issue ist dem Projekt **Studienplaner Team1** zugeordnet

## 2. Repository auswählen

| Repository | Verwendung |
|---|---|
| **Orga** | Anforderungsanalyse, Konzepte, Projektorganisation, Dokumentation, teamübergreifende Abstimmungen. Auch Ideen und Vorschläge als To Dos. |
| **backend** | Datenbanken, Schnittstellen, serverseitige Funktionen. |
| **frontend** | Benutzeroberflächen, Komponenten, Umsetzung von Designs. |

**Wichtig:** Das Repository richtet sich danach, wo die Aufgabe bearbeitet wird, nicht danach, wer das Issue erstellt.

## 3. Issue anlegen

1. Im GitHub Project die gewünschte Ansicht öffnen.
2. **Add item → New issue** wählen.
3. Repository und Vorlage auswählen.
4. Titel, Beschreibung und Felder ausfüllen, dann **Create** klicken.

Alternativ geht es im Repository unter **Issues → New issue**. Dann muss das Issue anschließend dem Project zugeordnet werden.

## 4. Titel und Beschreibung

### 4.1 Titel

| Typ | Format | Beispiel |
|---|---|---|
| User Story | `US: ` + kurze Funktion | `US: Registrierungsformular erstellen` |
| Task | `T: ` + konkrete Aufgabe | `T: Issue-Vorlagen im Orga-Repo anlegen` |
| To Do | aussagekräftiger Titel, kein Präfix | |

Für alle Titel gilt: **keine Umlaute und kein ß** (stattdessen ae, oe, ue, ss), da GitHub den Titel in den Branch-Namen übernimmt. Eigene Nummern wie "US 1.2" gibt es nicht.

### 4.2 Beschreibung

Die Beschreibung muss ausreichen, damit andere das Issue verstehen und bearbeiten können: Hintergrund, Ziel, Umsetzung und Ergebnis. Die Vorlagen (siehe 7) geben die Struktur vor.

GitHub unterstützt Markdown, z. B. `- [ ] Aufgabe` (Checkliste), `**fett**`, `[Text](URL)`, `#12` (Issue verlinken).

## 5. Issue-Typ und Felder

**Typen:** **User Story** (Anforderung aus Sicht der Nutzer:innen), **Task** (konkrete technische oder organisatorische Aufgabe), **To Do** (einzelne Aufgaben, Ideen oder Konzepte, v. a. im Orga-Repo).

| Feld | Beschreibung |
|---|---|
| **Status** | Aktueller Bearbeitungsstand, wird laufend im Project gepflegt. |
| **Priority** | Wird im Sprint Planning festgelegt, im Refinement optional angepasst. |
| **Estimate** | Aufwandsschätzung nach Fibonacci (1, 2, 3, 5, 8, 13). |
| **Iteration** | Zuordnung zum Sprint, erfolgt in der Sprintplanung. |

Die Felder können beim Erstellen oder später im Project gesetzt werden. Labels werden aktuell nicht verwendet.

**User Stories**

- Beschreibung im Format "Als … möchte ich …, um …".
- Messbare Akzeptanzkriterien.
- Estimate und Iteration sind gesetzt.

**Tasks**

- Ein Task ist Sub-Issue genau einer User Story, optional und ohne weitere Verschachtelung. Maximal 10 Tasks pro Story.
- Er wird in dem Repository angelegt, in dem die Arbeit stattfindet.
- In der Beschreibung steht, zu welcher Story er gehört: `Gehört zu: #<Nummer>`.

To Dos im Orga-Repo müssen diese Vorgaben nur erfüllen, soweit sie sinnvoll sind.

## 6. Nach dem Anlegen

- **Branch:** Im Issue unter **Development → Create a branch** einen Branch im passenden Repository erstellen. Branch und Pull Request entstehen aus dem Task. Der Name wird automatisch aus dem Titel gebildet und muss nicht angepasst werden.
- **Status:** Im Project immer dem tatsächlichen Stand entsprechend aktualisieren.

## 7. Issue-Templates

Alle Vorlagen liegen zentral im Repository [`.github`](https://github.com/fiw-studienplaner-team1/.github) der Organisation, im Ordner `.github/ISSUE_TEMPLATE/`. GitHub bietet sie beim Anlegen eines Issues in allen Repositories der Organisation an.

### 7.1 Vorlagen verwenden

Beim Anlegen die Vorlage wählen, die zum Issue-Typ passt, und die vorgesehenen Abschnitte ausfüllen.

### 7.2 Übersicht

### 7.2 Übersicht

| Vorlage | Datei | Verwendung |
|---|---|---|
| **Epic** | `epic.md` | Übergeordnetes Thema, das in mehrere User Stories aufgeteilt wird. |
| **User Story** | `user-story.md` | Anforderung aus Sicht der Nutzer:innen, in allen Repositories. |
| **Task** | `task.md` | Konkrete Aufgabe zu einer User Story, in dem Repository, in dem die Arbeit stattfindet. |
| **To Do** | `to-do.md` | Einzelne Aufgaben, Ideen, Anforderungen oder konzeptionelle Themen, v. a. im Orga-Repository. |

### 7.3 Technische Voraussetzungen

- Das Repository muss `.github` heißen und öffentlich sein. Die Vorlagen sind Markdown-Dateien (`.md`) im Ordner `.github/ISSUE_TEMPLATE/`.
- Repositories ohne eigenen Ordner `.github/ISSUE_TEMPLATE/` nutzen automatisch die zentralen Vorlagen. Ein eigener Ordner ersetzt sie komplett (kein Zusammenführen). Deshalb legen wir in den einzelnen Repositories keine eigenen Vorlagen ab.

### 7.4 Vorlagen anpassen

1. Im Repository `.github` den Ordner `.github/ISSUE_TEMPLATE/` öffnen.
2. Die gewünschte Markdown-Datei ändern oder eine neue anlegen.
3. Die Änderung per Branch und Pull Request nach dem [Git-Workflow](https://github.com/fiw-studienplaner-team1/Orga/wiki/Git-Workflow) einbringen.

Die Änderung gilt danach für alle Repositories. Anpassungen bitte mit dem Team abstimmen.