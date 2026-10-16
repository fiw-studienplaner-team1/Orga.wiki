> Stand: 13.10.2026 · verantwortlich: Anna

# Projektaufgabe

Softwareentwicklungsprojekt (B34.1) · WiSe 2026/27 · HTW Berlin · FIW

## Worum es geht
Wir entwickeln einen **Studienplaner** für FIW-Studierende. Das LSF zeigt nur bereits erreichte Noten, aber nicht, welche Module noch fehlen. Viele planen deshalb auf Papier. Unsere Web-App soll das lösen.

**Kernidee:** Eine App mit Login für zwei Nutzergruppen:
- **Studierende** planen ihren Stundenplan und verfolgen ihren Fortschritt.
- **Lehrende** sehen anonymisierte Statistiken pro Jahrgang.

## Mindestanforderungen (Note 2,7–4,0)
**Studierende können:**
- sich registrieren und anmelden
- einen gültigen Stundenplan für das aktuelle und kommende Semester erstellen, mit Modulen aus der aktuellen FIW-StuPO (gültig = keine StuPO-Regel wird verletzt)
- ihren Fortschritt pro Modul festhalten: belegt, nicht bestanden, bestanden mit Note

**Lehrende können:**
- sich registrieren und anmelden
- anonymisierte Statistiken pro Jahrgang sehen

**Regel zur Bachelorarbeit:** Zulassung ab 151 ECTS, bis zu 10 ECTS dürfen fehlen. Anmeldeschluss: Ende der Vorlesungszeit im 5. Semester.

## Nice-to-haves (für eine Note besser als 2,7)
- Vorschlagsalgorithmus für einen „optimalen“ Stundenplan
- Prognose von Studiendauer und Notendurchschnitt
- Zusatzinfos, z. B. Module anderer Studiengänge, Voraussetzungen, mehrere StuPOs
- Frontend-Extras: Drag-and-drop, Designkonzept, mobile first

## Technik
| Bereich | Vorgabe |
|---|---|
| Backend | Spring Boot, Endpunkte dokumentiert mit OpenAPI/Swagger |
| Frontend | Angular |
| Datenbank | PostgreSQL |
| Versionierung | Git/GitHub |
| Code-Doku | JavaDoc |
| Sonstiges | grober Architekturentwurf, möglichst hohe Testabdeckung |

## Wichtige Termine
| Datum | Was |
|---|---|
| 22.10., 12.11., 3.12., 7.1., 28.1. | Sprint-Reviews (je 30 Min.) |
| 26.11. | Zwischenprüfung (unbenotet, Zulassung zur Prüfung) |
| 3.2.2027 | Release der Projektergebnisse |
| 10.2.2027 | Abschlusspräsentation und Messe |

## Bewertung
| Teil | Punkte |
|---|---|
| Durchführung im Semester: Scrum-Board, Reviews, Beteiligung in Git | 50 |
| Endpräsentation, Messestand, Projektwebseite | 20 |
| Projektergebnisse als nutzbare Abgabe (Repository) | 30 |

## Betreuung
Prof. Dr. J. Freiheit · Prof. Dr. H. Mihaljevic · Prof. Dr. J. Kristan