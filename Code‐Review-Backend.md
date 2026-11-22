# Code-Review Backend

> Stand: 18.11.2026 · Entwurf · Ablauf für ein Review in 6 Schritten. Details und Beispiele: [Nachschlagen](Code-Review-Backend-Nachschlagen)

🔴 = immer prüfen · ⚪ = wenn Zeit ist · 📖 = mehr dazu im Nachschlagen

## Kommentare kennzeichnen

| Präfix | Heißt | Folge |
|---|---|---|
| `Muss:` | vor dem Approve ändern | Request changes |
| `Vorschlag:` | optional | Approve möglich |
| `Hinweis:` | Thema fürs Team / später | Approve möglich |

---

## Schritt 0: Vorbereiten
**Schaue ich mir das Richtige an?**
- 🔴 Issue öffnen: Akzeptanzkriterien und Nachweis notieren.
- 🔴 **Files changed**: Passt der Code zur PR-Beschreibung? Baut der PR auf einem anderen auf?
- ⚪ Testanleitung und Beschreibung aktuell?

📖 [Gestapelte PRs, Beispiele](Code-Review-Backend-Nachschlagen#schritt-0-vorbereiten)

## Schritt 1: Code
**Versteht jemand den Code in sechs Monaten, ohne die Autorin zu fragen?**
- 🔴 Namen sagen, was sie tun, und dasselbe heißt überall gleich (auch in DTOs).
- ⚪ Offenes ist als `// TODO:` markiert, keine veralteten Kommentare.
- ⚪ Formatierung: in **einem** `Vorschlag (Kleinkram):` sammeln.

📖 [Namen, Glossar, Kommentare](Code-Review-Backend-Nachschlagen#schritt-1-code)

## Schritt 2: Logik
**Was passiert, wenn jemand etwas Unerwartetes schickt?**
- 🔴 Jedes Akzeptanzkriterium im Code wiederfinden.
- 🔴 Sonderfälle durchdenken: `null`/leer, unbekannte ID, doppelt, leere Liste → welcher Statuscode?
- ⚪ Datenbank: `nullable`, Unique-Constraint, keine Abfragen in Schleifen.

📖 [Sonderfälle, Datenbank, data.sql](Code-Review-Backend-Nachschlagen#schritt-2-logik)

## Schritt 3: Tests
**Würden die Tests sofort warnen, wenn morgen etwas kaputtgeht?**
- 🔴 Tests selbst laufen lassen (`mvn test`), alle grün?
- 🔴 Gibt es für jeden Sonderfall aus Schritt 2 einen Test, nicht nur für den Erfolgsfall?
- 🔴 Prüfen die `assert`s den **Inhalt** oder nur, dass etwas zurückkommt?

📖 [Gute und schwache Tests](Code-Review-Backend-Nachschlagen#schritt-3-tests)

## Schritt 4: Architektur
**Liegt jeder Code in der richtigen Schicht?**
- 🔴 Controller ohne Logik, Service mit den Regeln, Repository nur Abfragen.
- 🔴 API gibt nur DTOs zurück. Request ohne eigene ID und ohne `userId`.
- ⚪ Entscheidung für alle (Fehlerbehandlung, `application.properties`, `pom.xml`) still im PR getroffen? → `Hinweis:`

📖 [Schichten im Detail](Backend‐Schichten-(Spring-Boot)) · [Beispiele](Code-Review-Backend-Nachschlagen#schritt-4-architektur)

## Schritt 5: Abschicken
- **Review changes** → kurze Zusammenfassung ([Schablone](Code-Review-Backend-Nachschlagen#schablone)).
- Mindestens ein `Muss:` → **Request changes**. Sonst → **Approve**.

📖 [Kommentar-Bausteine zum Kopieren](Code-Review-Backend-Nachschlagen#kommentar-bausteine)

ACHTUNG: Neuen Endpunkt bauen: Reihenfolge
- Entity: Braucht es eine neue Tabelle oder ein neues Feld? Pflichtfelder nullable = false, Eindeutiges als @UniqueConstraint.
- Repository: Welche Abfragen braucht der Service? Als Methodenname, bei mehreren Tabellen mit @EntityGraph.
- DTOs: Request (nur Auswahl der Nutzerin) und Response (mit from()).
- Service: Regeln prüfen, Fehlerfälle → Statuscode nach [Fehlerbehandlung](https://github.com/fiw-studienplaner-team1/Orga/wiki/Backend-Architektur#3-fehlerbehandlung-und-exceptions).
- Controller: Pfad nach Konvention, Service aufrufen, Status zurückgeben.
- Tests: Erfolgsfall und jeder Fehlerfall aus Schritt 4 (siehe [Testen mit MockMvc](https://github.com/fiw-studienplaner-team1/Orga/wiki/Testen-mit-MockMvc)).
- Prüfen: in Swagger bzw. Postman ausprobieren, PR-Beschreibung mit Endpunkt und Testanleitung.

---
Siehe auch: [[Pull‐Requests‐Workflow]] · [[Definition of Done and Ready]]
