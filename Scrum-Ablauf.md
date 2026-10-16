> Stand: 15.10.2026 · verantwortlich: Anna und Brenda · **Entwurf, bitte bis Di, 20.10. kommentieren**

# Unser Scrum-Ablauf

So arbeiten wir in Team 1 mit Scrum. Grundlage sind die Folien der Betreuenden („Organisatorisches“) und der Scrum Guide.

---

## Überblick: ein Sprint
```
Produktvision → Product Backlog → Sprint Planning → Sprint Backlog → Sprint (3 Wochen) → Review → Retro → nächster Sprint
                     ▲                                                    │
                     └──────────────── Refinement ◀───────────────────────┘
```

| Sprint | Zeitraum | Review |
|---|---|---|
| Sprint 1 | 02.10. – 22.10. | Do, 22.10. |
| Sprint 2 | 23.10. – 12.11. | Do, 12.11. |
| Sprint 3 | 13.11. – 03.12. | Do, 03.12. |
| Sprint 4 | 04.12. – 07.01. (inkl. Weihnachtspause) | Do, 07.01. |
| Sprint 5 | 08.01. – 28.01. | Do, 28.01. |

Weitere Termine: Zwischenprüfung **26.11.** · Release **03.02.2027** · Abschlusspräsentation und Messe **10.02.2027**

---

## Rollen
| Rolle | Wer | Aufgaben |
|---|---|---|
| **Product Owner** | Brenda | verantwortlich für das **Was**: priorisiert das Backlog, koordiniert User Stories und Refinement, nimmt fertige Stories ab, moderiert das Review (vorzugsweise) |
| **Scrum Master** | Anna | verantwortlich für den **Prozess**: hat das Board im Blick, Kontakt zu den Betreuenden, achtet auf Timeboxen, dokumentiert die Retro, achtet auf unsere Vereinbarungen |
| **Entwicklerinnen** | alle | verantwortlich für das **Wie**: Refinement, Tasks, Umsetzung; selbstorganisiert, jede nimmt sich ihre Tasks selbst |
| **Betreuende** | Prof. Freiheit, Prof. Mihaljevic, Prof. Kristan | bei allen Reviews dabei, verschieben Karten nach „Done“ |

PO und SM arbeiten ganz normal im Team mit.

---

## Unser Board
| Spalte | Bedeutung | Wer verschiebt |
|---|---|---|
| **Backlog** | alle Ideen und Stories, sortiert nach Priorität (oben = wichtigste) | Brenda sortiert |
| **Sprint Backlog** | im Sprint Planning beschlossen, bereit zum Bearbeiten | Team im Sprint Planning |
| **In progress** | jemand arbeitet gerade daran | wer die Karte übernimmt |
| **Ready for Review** | Definition of Done erfüllt, wartet aufs Review | wer die Karte fertig hat |
| **Done** | im Review abgenommen | **nur die Betreuenden** |

---

## Labels und Nummern
| Label | Wofür |
|---|---|
| `user-story` | Funktion aus Sicht der Nutzerinnen („Als … möchte ich …, um …“) |
| `epic` | großes Thema, das in mehrere Stories aufgeteilt wird |
| `task` | technische Teilaufgabe einer Story |
| `orga` | Organisation, Doku, Planung |
| `bug` | Fehler |
| `nfa` | nicht-funktionale Anforderung, z. B. Barrierefreiheit, Mobile first |

- **Nummern vergibt GitHub automatisch** (#12, #13 …). Diese Nummer nutzen wir in Branch-Namen und Commits (ohne `#`), siehe [[Team-Vereinbarungen]].
- **Nicht-funktionale Anforderungen** wie Barrierefreiheit und Mobile first kommen als eigene Karten mit Label `nfa` ins Backlog und werden bei den passenden Stories als Akzeptanzkriterium mitgedacht.
- **Frontend-Issues:** im `frontend`-Repo anlegen (Issues → New issue) und danach von Hand zum Board hinzufügen (rechts „Projects“).

---

## Die Termine im Sprint

### 1. Sprint Planning (Sprintbeginn, Projekttag)
Aufgeteilt in drei Teile:

| Teil | Frage | Wer führt |
|---|---|---|
| **SP I** | **Warum?** → Sprintziel | Brenda schlägt vor, Team beschließt |
| **SP II** | **Was?** → welche Stories kommen ins Sprint Backlog | Brenda nennt die Reihenfolge, **die Entwicklerinnen entscheiden, wie viel sie schaffen** |
| **SP III** | **Wie?** → Stories in Tasks aufteilen | Entwicklerinnen |

**Wer befüllt das Sprint Backlog?** Das ganze Team im Sprint Planning. Brenda priorisiert, die Entwicklerinnen entscheiden über die Menge. Es kommen nur Stories rein, die die **Definition of Ready** erfüllen.

### 2. Daily / Check-in
- **Dienstag:** kurzer Check-in in der Mittagspause
- **Donnerstag:** zu Beginn des Projekttags

Drei Fragen pro Person, max. 1 Minute:
1. Was habe ich seit dem letzten Mal geschafft?
2. Was mache ich als Nächstes?
3. Was hält mich auf?

### 3. Refinement (laufend)
Brenda bereitet die Stories für den nächsten Sprint vor, das Team schärft sie gemeinsam: Akzeptanzkriterien ergänzen, zu große Stories teilen, offene Fragen klären. Ziel: Die obersten Stories im Backlog erfüllen die Definition of Ready.

### 4. Sprint-Review (Sprintende, 30 Min.)
Gezeigt wird der Stand auf GitHub (Board und `main`), keine Folien.
- **Teil 1, ca. 20 Min.:** Sprintziel, dann pro Story im Wechsel Board und Anwendung: Formulierung, Akzeptanzkriterien, Ergebnis, Test. Danach verschieben die Betreuenden nach „Done“ oder in den nächsten Sprint.
- **Teil 2, ca. 10 Min.:** Blitzlicht reihum, jede Person stellt ihre erledigten Tasks vor.

Vorher: **Code-Freeze ab Mittwoch, 18 Uhr.**

### 5. Retrospektive
Mit Gjylijete Gashi (Konfliktmanagement), Termin pro Team. Fragen: Was lief gut? Was verbessern wir? Welche Maßnahme nehmen wir in den nächsten Sprint mit? Anna dokumentiert die Ergebnisse auf der jeweiligen Sprint-Seite im Wiki.

---

## Definition of Ready (Vorschlag)
Eine Story darf ins Sprint Backlog, wenn:
- [ ] sie im Format „Als … möchte ich …, um …“ geschrieben ist
- [ ] sie **Akzeptanzkriterien** hat
- [ ] sie **klein genug für einen Sprint** ist
- [ ] alle verstehen, was zu tun ist, und keine offenen Fragen blockieren
- [ ] Brenda sie priorisiert hat

Das Gegenstück dazu, wann eine Story fertig ist, steht in der [[Definition of Done]].

---

## Wo was hingehört
| Wo | Was |
|---|---|
| **GitHub-Board** | Stories, Tasks, Status: was zu tun ist und wer es macht |
| **GitHub-Wiki** | Point of Truth: Doku, Regeln, Protokolle, Agenda |
| **Miro** | Übersicht, Brainstorming, Prozesse, aber **nie Point of Truth** |
| **Matrix** | Kommunikation im Team |

---

## Offene Fragen
- To-dos als Draft-Issues oder in einem eigenen Orga-Repo? → Anna fragt Herrn Freiheit
- Wann und wie kleinteilig mergen wir? → besprechen, sobald die ersten Stories fertig sind
- Wird die Definition of Ready so beschlossen?

Siehe auch: [[Team-Vereinbarungen]] · [[Definition of Done]] · [[Git-Workflow]] · [[Sprint 1]]