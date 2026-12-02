Zurück zu [Projekt-Board: Roadmap](Projekt-Board-Roadmap) · Stand: 02.12.2026

Diese Seite zeigt, wann wir welche User Story am besten angehen. Die Reihenfolge ergibt sich aus der **Priorität** (Urgent → High → Medium → Low) und den **Abhängigkeiten** („Blocked by“ im Issue): Eine geblockte Story startet erst, wenn ihre Blocker fertig sind.

Die Daten stehen als *Start date* / *Target date* in den Issues und sind auf dem Projekt-Board in der View **Roadmap** zu sehen. Wenn sich etwas verschiebt, bitte dort anpassen und diese Seite aktualisieren.

## Timeline

```mermaid
gantt
    title planIT – Roadmap Sprint 4 und 5
    dateFormat YYYY-MM-DD
    axisFormat %d.%m.

    section Meilensteine
    Review Sprint 3                         :milestone, r3, 2026-12-03, 0d
    Review Sprint 4                         :milestone, r4, 2027-01-07, 0d
    Code Freeze Sprint 5                    :milestone, cf5, 2027-01-27, 0d
    Review Sprint 5                         :milestone, r5, 2027-01-28, 0d

    section Sprint 4 – laufend
    US 15 Registrieren, anmelden, abmelden  :crit, us15, 2026-12-04, 2026-12-09
    US 20 Modulplan bearbeiten              :crit, us20, 2026-12-04, 2026-12-09
    US 110 Pruefungsversuche verwalten      :crit, us110, 2026-12-04, 2026-12-12
    US 115 Moduluebersicht filtern          :us115, 2026-12-04, 2026-12-12
    FE 24 Konsistentes Design-Konzept       :fe24, 2026-12-04, 2026-12-12

    section Sprint 4 – neu
    US 23 Modulstatus und Noten erfassen    :crit, us23, 2026-12-04, 2026-12-12
    US 21 Voraussetzungen pruefen           :us21, 2026-12-04, 2026-12-12
    US 127 Modulplan leeren und schuetzen   :us127, 2026-12-10, 2026-12-16
    US 113 Profil verwalten                 :crit, us113, 2026-12-10, 2026-12-16
    US 16 Anmelden und abmelden             :us16, 2026-12-10, 2026-12-16
    US 17 Rollen anlegen                    :crit, us17, 2026-12-10, 2026-12-19
    US 129 Fachsemester berechnen           :us129, 2026-12-17, 2026-12-22
    US 202 Profiluebersicht anzeigen        :us202, 2026-12-23, 2027-01-07

    section Sprint 5
    US 27 Responsive UI                     :us27, 2027-01-08, 2027-01-14
    US 28 Barrierefreiheit                  :us28, 2027-01-08, 2027-01-14
    US 114 Empfohlener Studienverlauf       :us114, 2027-01-08, 2027-01-14
    US 130 Offene Pflichtmodule anzeigen    :us130, 2027-01-08, 2027-01-14
    US 128 ECTS-Huerden pruefen             :us128, 2027-01-08, 2027-01-14
    US 54 Datenschutzkonzept                :us54, 2027-01-08, 2027-01-14
    US 118 Rollen verwalten                 :us118, 2027-01-08, 2027-01-14
    US 117 Studienstand im Ueberblick       :us117, 2027-01-15, 2027-01-21
    US 126 Planungseinstellungen            :us126, 2027-01-15, 2027-01-21
    US 138 Kohorte auswaehlen               :us138, 2027-01-15, 2027-01-21
    US 151 Datenschutzhinweise              :us151, 2027-01-15, 2027-01-21
    US 52 Studienverlaufs-Abweichungen      :us52, 2027-01-22, 2027-01-27
    US 53 ECTS pro Jahrgang                 :us53, 2027-01-22, 2027-01-27
    US 50 Anonymisierte Statistiken         :us50, 2027-01-22, 2027-01-27
```

Rot markiert = Priorität **Urgent** (darauf bauen viele andere Stories auf).

## Sprint 4 (04.12.2026 – 07.01.2027)

Die ersten fünf Stories sind aus Sprint 3 noch in Arbeit und werden zuerst abgeschlossen.

| Zeitraum | Story | Priorität | Wartet auf |
|---|---|---|---|
| 04.12. – 09.12. | [#15](https://github.com/fiw-studienplaner-team1/backend/issues/15) Registrieren, anmelden und abmelden *(in Arbeit)* | Urgent | – |
| 04.12. – 09.12. | [#20](https://github.com/fiw-studienplaner-team1/backend/issues/20) Modulplan bearbeiten *(in Arbeit)* | Urgent | – |
| 04.12. – 12.12. | [#110](https://github.com/fiw-studienplaner-team1/backend/issues/110) Prüfungsversuche verwalten *(in Arbeit)* | Urgent | – |
| 04.12. – 12.12. | [#115](https://github.com/fiw-studienplaner-team1/backend/issues/115) Modulübersicht durchsuchen, filtern & sortieren *(in Arbeit)* | Low | – |
| 04.12. – 12.12. | [#24](https://github.com/fiw-studienplaner-team1/frontend/issues/24) Konsistentes Design-Konzept implementieren *(in Arbeit)* | – | – |
| 04.12. – 12.12. | [#23](https://github.com/fiw-studienplaner-team1/backend/issues/23) Modulstatus und Noten erfassen | Urgent | – |
| 04.12. – 12.12. | [#21](https://github.com/fiw-studienplaner-team1/backend/issues/21) Voraussetzungen bei der Planung prüfen | High | – |
| 10.12. – 16.12. | [#127](https://github.com/fiw-studienplaner-team1/backend/issues/127) Modulplan leeren und schützen | Low | – |
| 10.12. – 16.12. | [#113](https://github.com/fiw-studienplaner-team1/backend/issues/113) Profil verwalten | Urgent | #15 |
| 10.12. – 16.12. | [#16](https://github.com/fiw-studienplaner-team1/backend/issues/16) Anmelden und abmelden | High | #15 |
| 10.12. – 19.12. | [#17](https://github.com/fiw-studienplaner-team1/backend/issues/17) Rollen anlegen und passende Ansicht sehen | Urgent | #15 |
| 17.12. – 22.12. | [#129](https://github.com/fiw-studienplaner-team1/backend/issues/129) Fachsemester berechnen | High | #113 |
| 23.12. – 07.01. | [#202](https://github.com/fiw-studienplaner-team1/backend/issues/202) Profilübersicht anzeigen | High | #113, #129 |

## Sprint 5 (08.01. – 28.01.2027, Code Freeze 27.01. 18:00)

| Zeitraum | Story | Priorität | Wartet auf |
|---|---|---|---|
| 08.01. – 14.01. | [#27](https://github.com/fiw-studienplaner-team1/backend/issues/27) Responsive UI | Medium | – |
| 08.01. – 14.01. | [#28](https://github.com/fiw-studienplaner-team1/backend/issues/28) Barrierefreiheit | Medium | – |
| 08.01. – 14.01. | [#114](https://github.com/fiw-studienplaner-team1/backend/issues/114) Empfohlener Studienverlauf | Medium | #113, #129, #169 |
| 08.01. – 14.01. | [#130](https://github.com/fiw-studienplaner-team1/backend/issues/130) Offene Pflichtmodule anzeigen | Medium | #23, #129, #169 |
| 08.01. – 14.01. | [#128](https://github.com/fiw-studienplaner-team1/backend/issues/128) ECTS-Hürden prüfen | Medium | #23, #20, #21 |
| 08.01. – 14.01. | [#54](https://github.com/fiw-studienplaner-team1/backend/issues/54) Datenschutz & Anonymisierungskonzept | Medium | #123, #113 |
| 08.01. – 14.01. | [#118](https://github.com/fiw-studienplaner-team1/backend/issues/118) Rollen verwalten und Änderungen nachvollziehen | Medium | #17, #123 |
| 15.01. – 21.01. | [#117](https://github.com/fiw-studienplaner-team1/backend/issues/117) Studienstand im Überblick sehen | Medium | #23, #129, #130 |
| 15.01. – 21.01. | [#126](https://github.com/fiw-studienplaner-team1/backend/issues/126) Planungseinstellungen festlegen | Medium | #20, #130 |
| 15.01. – 21.01. | [#138](https://github.com/fiw-studienplaner-team1/backend/issues/138) Kohorte auswählen | Medium | #113, #54 |
| 15.01. – 21.01. | [#151](https://github.com/fiw-studienplaner-team1/backend/issues/151) Datenschutzhinweise und Einwilligungen | Medium | #15, #54 |
| 22.01. – 27.01. | [#52](https://github.com/fiw-studienplaner-team1/backend/issues/52) Analyse von Studienverlaufs-Abweichungen | Medium | #54, #138, #114, #169 |
| 22.01. – 27.01. | [#53](https://github.com/fiw-studienplaner-team1/backend/issues/53) ECTS pro Jahrgang | Medium | #54, #138, #114, #23 |
| 22.01. – 27.01. | [#50](https://github.com/fiw-studienplaner-team1/backend/issues/50) Anonymisierte Statistiken | Medium | #54, #138, #23 |

> **Achtung:** Sprint 5 ist mit 14 Stories sehr voll. Im Sprint Planning am 07.01. prüfen wir, was realistisch ist, und stufen ggf. Stories zurück.

## Noch nicht eingeplant (Priorität Low)

Diese Stories haben kein Datum, weil nach dem Review am 28.01. kein weiterer Sprint geplant ist. Sie kommen dran, wenn in einem Sprint Zeit übrig bleibt.

| Story | Wartet auf |
|---|---|
| [#135](https://github.com/fiw-studienplaner-team1/backend/issues/135) Notendurchschnitt vorhersagen | #117, #23 |
| [#119](https://github.com/fiw-studienplaner-team1/backend/issues/119) StuPo-Version wählen | #15, #113 |
| [#51](https://github.com/fiw-studienplaner-team1/backend/issues/51) Belegungsplanung | #54, #138, #169 |
| [#125](https://github.com/fiw-studienplaner-team1/backend/issues/125) Konto archivieren und reaktivieren | #118, #15 |
| [#105](https://github.com/fiw-studienplaner-team1/backend/issues/105) StuPo-Versionen und Rahmenordnungen verwalten | #119, #123 |
| [#142](https://github.com/fiw-studienplaner-team1/backend/issues/142) Module anlegen und beschreiben | #123 |
| [#143](https://github.com/fiw-studienplaner-team1/backend/issues/143) Modul bearbeiten und Gültigkeit beenden | #142 |
| [#124](https://github.com/fiw-studienplaner-team1/backend/issues/124) Lehrenden-Profil pflegen | #17 |
| [#109](https://github.com/fiw-studienplaner-team1/backend/issues/109) Modulangebote verwalten | #17, #123 |
| [#149](https://github.com/fiw-studienplaner-team1/backend/issues/149) Eigene Modulangebote ansehen | #109 |
| [#148](https://github.com/fiw-studienplaner-team1/backend/issues/148) Studierende über entfallende Angebote informieren | #109, #169 |
| [#154](https://github.com/fiw-studienplaner-team1/backend/issues/154) Akzeptable Ladezeiten | – |
| [#145](https://github.com/fiw-studienplaner-team1/backend/issues/145) Angebotsturnus pflegen | – |
| [#141](https://github.com/fiw-studienplaner-team1/backend/issues/141) Semester verwalten | – |
