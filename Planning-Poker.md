> Stand: 26.10.2026 · verantwortlich: Janina · beschlossen am 26.10.2026
# How to Planning Poker

Mit Planning Poker schätzen wir den Aufwand (Achtung :D - Stichwort "Komplexität") von Product Backlog Items gemeinsam und in Story Points statt in Stunden. Wir nutzen es im Backlog Refinement oder im Sprint Planning.

## Vorbereitung

1. **Stories klären:** Jede Story braucht eine verständliche Beschreibung und Akzeptanzkriterien. Der Product Owner hat das Backlog vorab priorisiert.
2. **Skala festlegen:** Wir nutzen eine Fibonacci-Folge, z. B. 1, 2, 3, 5, 8, 13.
3. **Anzahl der Runden festlegen:** Es gibt max. 3 Runden pro User Story. Drei gelten als absolutes Maximum, in der Regel sollten wir in 2 Runden einen Konsens finden bzw. die Punkte nah beieinander liegen.
4. **Referenzstory wählen bzw. parat haben:** Wir einigen uns auf eine bekannte, abgeschlossene Story als Maßstab (z. B. „Die Erstellung von einem CRUD-API-Endpunkt ist für uns eine X"). Alle neuen Stories vergleichen wir damit.
5. **Moderation bestimmen:** Wir könnten je Runde die Rolle reihum wechseln.
6. **Karten bereithalten:** Ein Kartenspiel genügt. Remote nutzen wir eine Poker-App und lassen die Kameras an, z. B. diese hier: [planningpoker.consileon.de](https://planningpoker.consileon.de/)

## Ablauf pro Runde / User Story

1. **Story vorstellen:** Der Product Owner (oder die Moderation) stellt die Story kurz vor, nur so viel Kontext, dass wir alle das Ziel verstehen.
2. **Fragen klären:** Wir stellen Verständnisfragen. Keine Lösungsdiskussion und keine Zahlen in den Raum werfen, sondern nur eventuelle Rückfragen klären!
3. **Verdeckt wählen:** Jede von uns wählt für sich eine Karte, bezogen auf die jeweilige User Story. Wir berücksichtigen den gesamten Aufwand: Entwicklung, Testing, Review, Deployment.
4. **Gleichzeitig aufdecken:** Auf „3, 2, 1" zeigen wir alle unsere Karte. Erst jetzt sehen wir, wo wir stehen.
5. **Ausreißer besprechen:** Die Personen mit der höchsten und der niedrigsten Schätzung erklären ihre Überlegungen. Hier steckt der größte Lerneffekt, denn oft liegen unterschiedliche Annahmen dahinter („Ich dachte, damit ist x, y gemeint ..."). Aber auch die in der Mitte liegenden können erklären, warum sie so geschätzt haben.
6. **(Im Fall von Ausreißern) Neu schätzen:** Nach der Diskussion wählen wir erneut verdeckt. Das wiederholen wir, bis wir einen Konsens oder einen sehr engen Bereich erreichen.
7. **Ergebnis festhalten:** Wir tragen die finale Schätzung direkt an der Story ein (geht im Git-Board über die Einstellungen) und gehen zur nächsten User Story.

## Nach jeder Runde

1. **Konsens erreicht:** Wir tragen die vereinbarte Story-Point-Zahl sofort im Backlog bzw. Tool ein. Wer die Story Points einträgt, legen wir vorher fest, z. B. die Moderation.
2. **Kein Konsens erreicht:** Wenn wir die Story nicht schätzen konnten (nach 3 Runden ohne Konsens), markieren wir sie als „nicht schätzbar". Wir klären sie außerhalb der Session oder splitten sie und nehmen sie in einer späteren Session wieder auf.

## Am Ende der Session

- Wir prüfen kurz, ob alle Schätzungen im Backlog eingetragen sind.
- Wir halten offene Punkte fest, etwa Spikes oder zu klärende Fragen, und legen fest, wer sie bis wann klärt.

## Spielregeln

- Pokerface ist ein Muss. Keine Absprachen vor dem Aufdecken. Auch keine Andeutungen durch Mimik oder Kommentare.
- Wir planen 2 Minuten pro Runde ein. Kommen wir nach drei Runden nicht zusammen, ist die Story vermutlich zu groß oder zu unklar. Dann klären wir sie offline oder splitten sie.
- Wir rechnen nicht einfach den Durchschnitt aus. Das Gespräch ist der eigentliche (Mehr-)Wert.
- Wir schätzen maximal 30–40 Minuten am Stück, denn danach lässt die Qualität spürbar nach. Lieber planen wir mehrere kurze Sessions.
- Ein vollständiger Konsens ist nicht zwingend nötig. Das Ziel ist eine Schätzung, hinter der alle stehen können, und keine Einstimmigkeit um jeden Preis.
- Das Entwicklungsteam nimmt die Schätzung vor. Der Product Owner kann Fragen beantworten, schätzt aber nicht mit und gibt keine Zahl vor.