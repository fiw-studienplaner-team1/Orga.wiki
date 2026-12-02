> Stand: 30.11.2026 · To-do #79 · Persona: [[Personas|Lea Musterfrau, die Studentin]] (#75) · passend zum Sprintziel 3 (#155)

**Sprintziel 3:** Am Ende des Sprints kann man aus den Modulen einen Semesterplan erstellen. Dazu gibt es eine strukturierte Gesamtansicht des Modulplaners (pro Semester), sowie die Modulübersicht und eine Moduldetailansicht.

Die User Journey zeigt, wie Lea den Studienplaner Schritt für Schritt nutzt. So sehen wir, ob unsere User Stories einen **durchgehenden Ablauf** ergeben oder ob Schritte fehlen.

## Szenario
Es ist Ende Wintersemester. Lea sitzt nach dem Basketball-Training mit einem Burger in der Bahn 🍔🚋 und will **auf dem Handy** schnell ihr 4. Semester planen. Sie will wissen, welche Module sie belegen kann, ob sie die Voraussetzungen erfüllt und ob sie in der Regelstudienzeit bleibt.

## Die Journey auf einen Blick

```mermaid
journey
    title Lea plant ihr nächstes Semester
    section Ankommen
      Studienplaner öffnen: 4: Lea
      Anmelden: 3: Lea
    section Module finden
      Modulübersicht ansehen: 5: Lea
      Suchen, filtern, sortieren: 5: Lea
      Moduldetails ansehen: 4: Lea
    section Planen
      Modul zum Plan hinzufügen: 5: Lea
      Module verschieben oder löschen: 4: Lea
      Voraussetzungen prüfen: 2: Lea
    section Überblick
      Semesterplan ansehen: 5: Lea
      ECTS-Fortschritt prüfen: 2: Lea
```

*Zahl = Leas Zufriedenheit (1 = frustriert, 5 = begeistert). Niedrige Werte zeigen Lücken, die wir noch nicht abdecken.*

## Schritt für Schritt

| # | Phase | Was Lea tut | Was sie denkt und fühlt | Ansicht | User Story / Task | Stand |
|---|---|---|---|---|---|---|
| 1 | Ankommen | Öffnet den Studienplaner am Handy | „Hoffentlich geht das schneller als das LSF.“ 🤞 | Startseite | Responsive UI (#27) | 🔜 Sprint 4 |
| 2 | Ankommen | Meldet sich an | „Ich will meinen Plan nicht jedes Mal neu machen.“ | Login | Anmeldung (#16), Eigenen Modulplan nach der Anmeldung nutzen (#169) | 🔜 Sprint 4 |
| 3 | Module finden | Schaut sich alle FIW-Module als Kacheln an | „Endlich alles an einem Ort!“ 😍 | Modulübersicht | US: Modulübersicht anzeigen | ✅ Sprint 3 |
| 4 | Module finden | Sucht nach „Datenbanken“, filtert nach Semester 4 | „Ich will nicht durch 40 Module scrollen.“ | Modulübersicht | T: Such-, Filter- und Sortierfunktion (Backend + Frontend) | 🟡 Sprint 3, in Arbeit |
| 5 | Module finden | Öffnet ein Modul und liest ECTS, Semester, Turnus, Voraussetzungen | „Wird das im Sommer angeboten? Brauche ich vorher Prog 2?“ | Moduldetailansicht | T: Attribute von Modul erweitern, T: Cycle vervollständigen, T: Tabelle `module_prerequisite` (#196, #205), Voraussetzungen eines Moduls abrufen (#104) | 🟡 Sprint 3, in Arbeit |
| 6 | Planen | Fügt das Modul aus der Detailansicht ihrem Plan hinzu | „Zack, drin.“ ✅ | Moduldetailansicht → Modulplaner | T: Modul aus der Detailansicht zum Modulplan hinzufügen | ✅ Sprint 3 |
| 7 | Planen | Schiebt ein Modul ins nächste Semester oder löscht es | „Das schaffe ich dieses Semester nicht, lieber später.“ | Modulplaner | T: Verschieben und Löschen von Modulen (#25) | ✅ Sprint 3 |
| 8 | Planen | Will wissen, ob sie die Voraussetzungen erfüllt und ob das Modul im Semester angeboten wird | „Darf ich das überhaupt schon belegen?“ 😬 | Modulplaner | Voraussetzungen bei der Planung prüfen (#21), Turnus-Validierung (#106), Grenzen im Modulplan beachten (#156) | ❌ noch offen |
| 9 | Überblick | Sieht ihren Plan pro Semester | „So sieht mein Studium aus.“ 🎓 | Modulplaner (Gesamtansicht) | US: Modulplan erstellen | ✅ Sprint 3 |
| 10 | Überblick | Prüft, wie viele ECTS sie hat und was noch fehlt | „Wie weit bin ich von den 151 ECTS weg?“ | Modulplaner / Fortschritt | Erreichte ECTS & SWS pro Semester (#112), Offene Pflichtmodule anzeigen (#130), ECTS-Hürden prüfen (#128) | 🔜 Sprint 4 |

**Legende:** ✅ fertig bzw. im Review · 🟡 in Arbeit · 🔜 für Sprint 4 geplant · ❌ Lücke, noch nicht geplant

## Was wir aus der Journey lernen

### ✅ Das deckt Sprint 3 ab
Lea kann **Module finden, ansehen und daraus einen Semesterplan bauen** (Schritte 3 bis 7 und 9). Damit ist das Sprintziel abgedeckt, sobald Suche, Filter und die Moduldetails fertig sind.

### ⚠️ Lücken im Ablauf
| Lücke | Warum es Lea stört | Vorschlag |
|---|---|---|
| **Kein Login** (Schritt 2) | Ihr Plan gehört noch niemandem, sie kann nicht später daran weiterarbeiten | Anmeldung (#16) und #169 in Sprint 4 früh einplanen |
| **Keine Prüfung beim Planen** (Schritt 8) | Sie kann Module einplanen, die sie noch gar nicht belegen darf | #21 und #106 für Sprint 4 priorisieren, die Daten (`module_prerequisite`, Cycle) gibt es dann schon |
| **Kein ECTS-Fortschritt** (Schritt 10) | Sie weiß nicht, ob sie in der Regelstudienzeit bleibt | #112, #130 und #128 in Sprint 4 |
| **Mobile** (Schritt 1) | Lea plant am Handy | Responsive UI (#27) beim Design in Sprint 4 mitdenken |

### 💡 Für das Review
Im Review zeigen wir die Schritte **3 bis 7 und 9 live** in der Anwendung und erklären anhand der Tabelle, welche Stories dahinterstehen und was in Sprint 4 als Nächstes kommt.

## Weitere Journeys (später)
- **Marie Givemeabreak**, die Lehrende: Statistiken pro Jahrgang ansehen, ab Sprint 4 bzw. 5
- **Admina Overworked**, die Admin: Module und Semester pflegen

---
Siehe auch: [[Personas]] · [[Feature Ideen]] · [[Prototyp]] · [[Sprint-Übersicht]]