# How-to: Issues anlegen

**Stand:** 07.11.2026 (Dokument erstellt am 16.10.26)
**Status:** Entwurf – einzelne Konventionen müssen noch im Team abgestimmt werden.

## Inhaltsverzeichnis

1. [Checkliste](#1-checkliste)
2. [Das richtige Repository auswählen](#2-das-richtige-repository-auswählen)
3. [Issue erstellen](#3-issue-erstellen)
4. [Titel und Beschreibung](#4-titel-und-beschreibung)
   - [4.1 Titel](#41-titel)
   - [4.2 Beschreibung](#42-beschreibung)
   - [4.3 Formatierung mit Markdown](#43-formatierung-mit-markdown)
5. [Issue-Typ und Felder](#5-issue-typ-und-felder)
   - [5.1 Issue-Typen](#51-issue-typen)
   - [5.2 Projektfelder](#52-projektfelder)
   - [5.3 Regeln für User Stories und Tasks](#53-regeln-für-user-stories-und-tasks)
6. [Issue erstellen und ergänzen](#6-issue-erstellen-und-ergänzen)
   - [6.1 Branch erstellen](#61-branch-erstellen)
   - [6.2 Status aktualisieren](#62-status-aktualisieren)
7. [Issue-Templates](#7-issue-templates)
   - [7.1 Vorlagen verwenden](#71-vorlagen-verwenden)
   - [7.2 Übersicht der Vorlagen](#72-übersicht-der-vorlagen)
   - [7.3 Ablage und technische Voraussetzungen](#73-ablage-und-technische-voraussetzungen)
   - [7.4 Vorlagen anpassen](#74-vorlagen-anpassen)

## 1. Checkliste

Bevor du ein neues Issue erstellst, prüfe bitte folgende Punkte:

- [ ] Das richtige Repository wurde ausgewählt.
- [ ] Es gibt noch kein bestehendes Issue zum gleichen Thema.
- [ ] Der Titel ist aussagekräftig und folgt der vereinbarten Titelkonvention.
- [ ] Die Beschreibung enthält alle relevanten Informationen.
- [ ] Der passende Issue-Typ wurde ausgewählt.
- [ ] Die erforderlichen Felder wurden ausgefüllt.
- [ ] Das Issue wurde dem richtigen Projekt zugeordnet.

## 2. Das richtige Repository auswählen

Je nach Inhalt und Ziel des Issues wird ein anderes Repository verwendet.

| Repository | Verwendung |
|---|---|
| **Orga** | Für die Anforderungsanalyse, konzeptionelle Aufgaben und organisatorische Themen. Dazu gehören beispielsweise das Erheben und Dokumentieren von Anforderungen, fachliche Konzepte, teamübergreifende Abstimmungen, Projektorganisation und Dokumentation. Auch Ideen und Vorschläge können hier als To Dos festgehalten werden. |
| **backend** | Für Aufgaben und Anforderungen, die die Backend-Entwicklung betreffen, beispielsweise Datenbanken, Schnittstellen oder serverseitige Funktionen. |
| **frontend** | Für Aufgaben und Anforderungen, die die Frontend-Entwicklung betreffen, beispielsweise Benutzeroberflächen, Komponenten oder die Umsetzung von Designs. |

**Wichtig:** Wähle das Repository danach aus, wo die Aufgabe bearbeitet werden soll – nicht danach, wer das Issue erstellt.

## 3. Issue erstellen

Issues werden direkt über das GitHub Project angelegt.

1. Öffne das GitHub Project.
2. Wechsle zur gewünschten Ansicht.
3. Klicke auf **Add item** bzw. füge eine neue Zeile hinzu.
4. Wähle **New issue** aus.
5. Wähle das passende Repository aus.
6. Wähle gegebenenfalls eine Issue-Vorlage aus.
7. Fülle Titel, Beschreibung und die erforderlichen Felder aus.
8. Erstelle das Issue.

Alternativ kann ein Issue direkt im jeweiligen Repository unter **Issues → New issue** erstellt werden.

Achte dabei darauf, dass das Issue anschließend dem richtigen GitHub Project zugeordnet ist.

## 4. Titel und Beschreibung

### 4.1 Titel

Der Titel soll kurz und eindeutig beschreiben, worum es in dem Issue geht.

Für User Stories und Tasks im Entwicklungsworkflow verwenden wir folgende Präfixe:

- `US:` für User Stories
- `T:` für Tasks

Beispiele:

- `US: Studienplan anzeigen`
- `T: Datenbankstruktur für Studiengänge erstellen`

Für organisatorische Issues im Orga-Repository kann ein aussagekräftiger Titel ohne zusätzliches Präfix verwendet werden.

### 4.2 Beschreibung

Die Beschreibung soll ausreichend Informationen enthalten, damit andere Teammitglieder das Issue verstehen und bearbeiten können.

Je nach Issue-Typ sollten folgende Informationen enthalten sein:

- **Hintergrund:** Warum ist die Aufgabe notwendig?
- **Ziel:** Was soll erreicht werden?
- **Umsetzung:** Was ist konkret zu tun?
- **Ergebnis:** Woran erkennen wir, dass die Aufgabe abgeschlossen ist?

Bei User Stories und Tasks sind die jeweiligen Vorlagen zu verwenden. Weitere Informationen dazu findest du in Abschnitt 7.

### 4.3 Formatierung mit Markdown

GitHub unterstützt Markdown zur Formatierung von Beschreibungen.

Beispiele:

- `# Überschrift` für eine Hauptüberschrift
- `## Unterüberschrift` für eine Unterüberschrift
- `**Fett**` für fettgedruckten Text
- `- Punkt` für eine Aufzählung
- `- [ ] Aufgabe` für eine Checkliste
- `[Linktext](URL)` für einen Link

Eine übersichtliche Formatierung erleichtert das Lesen und die spätere Bearbeitung.

## 5. Issue-Typ und Felder

Beim Erstellen eines Issues müssen der passende Issue-Typ und die relevanten Projektfelder berücksichtigt werden.

### 5.1 Issue-Typen

Die Einordnung richtet sich nach dem Inhalt der Aufgabe:

- **User Story:** Beschreibt eine Anforderung aus Sicht der Nutzerinnen und Nutzer.
- **Task:** Beschreibt eine konkrete technische oder organisatorische Aufgabe.
- **To Do:** Dient zur Erfassung einzelner Aufgaben, insbesondere im Orga-Repository, beispielsweise für Anforderungen, Konzepte oder organisatorische Themen.

### 5.2 Projektfelder

Folgende Felder werden im GitHub Project zur Planung und Organisation verwendet:

| Feld | Beschreibung |
|---|---|
| **Status** | Zeigt den aktuellen Bearbeitungsstand des Issues an. |
| **Priority** | Wird im Sprint Planning festgelegt und kann bei Bedarf im Refinement angepasst werden. |
| **Estimate** | Dient zur Aufwandsschätzung. Wir verwenden hierfür die Fibonacci-Skala. |
| **Iteration** | Ordnet das Issue dem entsprechenden Sprint zu. |

Die Felder können je nach Workflow direkt beim Erstellen oder anschließend im Project ergänzt werden.

### 5.3 Regeln für User Stories und Tasks

Für User Stories und Tasks im Entwicklungsworkflow gelten folgende Regeln:

- User Stories enthalten nachvollziehbare Akzeptanzkriterien.
- Tasks beschreiben eine konkrete, umsetzbare Arbeitseinheit.
- Die Aufwandsschätzung erfolgt über das Feld **Estimate** anhand der Fibonacci-Skala.
- Die Priorität wird im Sprint Planning festgelegt und kann im Refinement optional angepasst werden.
- Die Zuordnung zu einer Iteration erfolgt im Rahmen der Sprintplanung.

Für organisatorische Issues im Orga-Repository gelten diese Vorgaben nur, sofern sie für die jeweilige Aufgabe sinnvoll sind.

**Hinweis:** Labels werden aktuell nicht zur Priorisierung oder Kategorisierung verwendet.

## 6. Issue erstellen und ergänzen

Nach dem Erstellen des Issues können weitere Informationen ergänzt und die Bearbeitung vorbereitet werden.

### 6.1 Branch erstellen

Wenn an einem Issue im Entwicklungsworkflow gearbeitet wird, kann direkt über das Issue ein Branch erstellt werden.

1. Öffne das entsprechende Issue.
2. Suche den Bereich **Development**.
3. Klicke auf **Create a branch**.
4. Wähle das passende Repository aus.
5. Erstelle den Branch.

Der Branch-Name wird von GitHub automatisch aus dem Issue-Titel generiert. Eine manuelle Anpassung ist in der Regel nicht erforderlich.

### 6.2 Status aktualisieren

Der Status eines Issues wird im GitHub Project gepflegt.

Aktualisiere den Status entsprechend dem tatsächlichen Bearbeitungsstand, damit das Team jederzeit den Fortschritt nachvollziehen kann.

## 7. Issue-Templates

Für die Erstellung von Issues stehen zentrale Vorlagen zur Verfügung. Sie sorgen dafür, dass wichtige Informationen einheitlich erfasst werden.

### 7.1 Vorlagen verwenden

Beim Erstellen eines neuen Issues im Repository können die verfügbaren Vorlagen ausgewählt werden.

Wähle die Vorlage, die zum jeweiligen Issue-Typ passt, und fülle die vorgesehenen Abschnitte aus.

### 7.2 Übersicht der Vorlagen

| Vorlage | Verwendung |
|---|---|
| **User Story (Orga)** | Für User Stories im Orga-Repository. |
| **Task (Orga)** | Für konkrete organisatorische Aufgaben im Orga-Repository. |
| **To Do (Orga)** | Für einzelne Aufgaben, Ideen, Anforderungen oder konzeptionelle Themen im Orga-Repository. |
| **User Story** | Für User Stories im Backend- oder Frontend-Repository. |
| **Task** | Für konkrete Entwicklungsaufgaben im Backend- oder Frontend-Repository. |

### 7.3 Ablage und technische Voraussetzungen

Die Issue-Templates liegen im jeweiligen Repository im Ordner:

`.github/ISSUE_TEMPLATE/`

Die Vorlagen werden als Markdown-Dateien (`.md`) gepflegt.

Damit GitHub die Vorlagen erkennt und beim Erstellen neuer Issues anbietet, müssen sie im richtigen Repository und im entsprechenden Ordner abgelegt sein.

### 7.4 Vorlagen anpassen

Wenn eine Vorlage angepasst oder eine neue Vorlage erstellt werden soll:

1. Öffne das entsprechende Repository.
2. Navigiere zum Ordner `.github/ISSUE_TEMPLATE/`.
3. Öffne die gewünschte Markdown-Datei.
4. Nimm die Änderungen vor.
5. Speichere die Änderungen und überführe sie in den entsprechenden Branch.

Änderungen an den Vorlagen sollten mit dem Team abgestimmt werden, damit die Struktur und die Anforderungen einheitlich bleiben.