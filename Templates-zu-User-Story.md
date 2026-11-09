# Templates zu User Story

Das „Als … möchte ich …, um …" steht in der Beschreibung, nicht im Titel.
- Jede Story hat messbare Akzeptanzkriterien, einen Estimate (1, 2, 3, 5, 8, 13) und eine Iteration. 
- Die Iteration wird der Story selbst zugeordnet, nicht nur den Tasks.
- Betrifft eine Story Backend und Frontend, wird sie einem der beiden Repos zugewiesen. Die Aufteilung läuft über Tasks.
- Die Story schließt sich nicht automatisch, wenn alle Tasks geschlossen sind.

## Inhalt

- [Regeln für Titel](#regeln-für-titel)
- [Vorlage Backend/Frontend-UserStory](#backendfrontend-userstory)
- [Vorlage OrgaRepo-UserStory](#orgarepo-userstory)

***

**Regeln für Titel:** 

Der Titel beginnt mit "US: " und beschreibt kurz die Funktion, z. B.
"US: Registrierungsformular erstellen". Er enthaelt keine Umlaute und
kein ss-Zeichen (ae, oe, ue, ss), da GitHub ihn in den Branch-Namen
uebernimmt. Eigene Nummern wie "US 1.2" gibt es nicht. Das
"Als ... moechte ich ..., um ..." steht in der Beschreibung, dazu
messbare Akzeptanzkriterien, ein Estimate (1, 2, 3, 5, 8, 13) und die
Zuordnung zu einer Iteration.

Quelle: (Stand 31.10.2026):
https://github.com/fiw-studienplaner-team1/Orga/wiki/Git-und-GitHub-Workflow

---
***

# Backend/Frontend-UserStory

***

### User Story

Als XXX möchte ich ....., um ....

### Akzeptanzkriterien

<!-- Einzeln prüfbare Kriterien. Jedes Kriterium ist entweder erfüllt oder nicht. -->

- [ ] Kriterium 1
- [ ] Kriterium 2
- [ ] Kriterium 3

### Test / Nachweis

<!-- Wie wird getestet und im Review gezeigt? Z. B. automatisierte Tests und ein Live-Aufruf mit Postman oder im Browser. -->

### Definition of Ready

- [ ] User Story im Format „Als … möchte ich …, um …“
- [ ] Akzeptanzkriterien sind formuliert, testbar und stehen in der Beschreibung
- [ ] Es ist klar, wie getestet wird
- [ ] Die Story ist geschätzt
- [ ] Klein genug für einen Sprint
- [ ] Keine blockierenden offenen Fragen und Abhängigkeiten

### Definition of Done

- [ ] Alle Akzeptanzkriterien sind erfüllt (Tasks erledigt)
- [ ] Alle Tests, die wir geschrieben haben, laufen erfolgreich durch
- [ ] Code-Review nach dem Vier-Augen-Prinzip: Mindestens eine andere Person hat den Pull Request geprüft
- [ ] Der Code hat keine bekannten Fehler
- [ ] Der Code ist erfolgreich auf `main` gemergt
- [ ] Die Story steht auf dem Board in „Ready for Review“

---

***

# OrgaRepo-UserStory

***


### Beschreibung

Als <Rolle> möchte ich <Ziel>, um <Nutzen>. 2-3 Sätze, worum es geht.

### Akzeptanzkriterien

<!-- Einzeln prüfbare Kriterien. Jedes Kriterium ist entweder erfüllt oder nicht. -->

- [ ] Kriterium 1
- [ ] Kriterium 2
- [ ] Kriterium 3

### Definition of Ready

- [ ] Akzeptanzkriterien sind formuliert
- [ ] Aufwand ist geschätzt
- [ ] Klein genug für einen Sprint

### Definition of Done

- [ ] Alle Akzeptanzkriterien sind erfüllt
- [ ] Alle Tasks sind abgeschlossen
- [ ] Vier-Augen-Prinzip: Ergebnis wurde von einer zweiten Person geprüft

### Ergebnis: 
<!-- Wenn es ein Artefakt gibt (Wiki-Seite, Prototyp usw.), kann es hier verlinkt oder angehängt werden. -->
