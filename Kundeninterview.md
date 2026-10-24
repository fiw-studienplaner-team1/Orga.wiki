# Ergebnisse des Kundeninterviews

> **Stand:** 16.10.2026 · **Verantwortlich:** Protokollführende

## Kundeninterview am 15.10.2026, 10:00–10:45 Uhr

| | |
|---|---|
| **Teilnehmende Profs** | Prof. Dr. H. Mihaljevic (online), Prof. Dr. J. Freiheit (vor Ort) |
| **Teilnehmende Studentinnen** | Anna Stepper, Brenda Ngapinsi, Elwira Karlin, Jessica Stolzenburg, Janina Mitwalli, Kassandra Rexin, Lucija Pöhlmann |
| **Protokoll** | Janina Mitwalli |

---

## Wichtigste Wünsche (Top 3)

1. Anonymisierte, aggregierte Daten, aus denen detaillierte Informationen zum Studienverlauf eines Jahrgangs entnommen werden können
2. Datenbasierte Unterstützung bei der Planung und Organisation der Semester (z. B. Anzahl von Auftraggebern für die Projekte im 5. Semester)
3. Mehrwert gegenüber LSF

---

## Rückmeldungen im Gespräch

### Typische Situationen, in denen Sie das Tool öffnen würden

Aggregierte Daten zu einzelnen Jahrgängen erhalten (Hinweis: ca. 30 ECTS pro Semester möglich).

**Welche Informationen kann die Anwendung im Gegensatz zu LSF liefern? Zum Beispiel:**

- Wie viele haben Prog 1 bestanden oder nicht bestanden?
- Wie sehen Median, Quartile und Durchschnitt für den Jahrgang aus?
- Wie viele beabsichtigen, ein bestimmtes Modul erst später als empfohlen/vorgesehen abzulegen, bzw. wie viele zielen darauf ab, länger als sechs Semester zu studieren?
- Wie viele beabsichtigen, im 5. Semester das Projekt zu absolvieren?
  > **WICHTIG:** Die Beantwortung dieser Frage kann beim Einholen von Auftraggebern für die Profs enorm hilfreich sein.
- Wie viele ECTS hat ein Jahrgang im Durchschnitt zu einem bestimmten Zeitpunkt?
- Was ist die größte und die geringste bisher erreichte Punktzahl?
- Besteht ein Zusammenhang zwischen dem Studienverlauf im 1. und 2. Semester und dem erfolgreichen Abschluss des Studiums? Ist die Wahrscheinlichkeit des Studienerfolgs bereits nach zwei Semestern erkennbar?

**Nice-to-Haves in diesem Zusammenhang:**

- Durchschnittsnote eines Jahrgangs
- Anzahl von Studierenden in Teilzeit

### Empfehlung

- Anonymisierungskonzept entwickeln, z. B. **K-Anonymität** mit einer Mindestanzahl von 3 oder 5 Studierenden für die Ausgabe einer Statistik.
  *Hinweis: Die Daten werden vor allem für interne, ggf. aber auch für externe Zwecke genutzt.*

### Darstellungsweise der Statistiken

- **Fokus:** Funktionalität implementieren, einfachste Darstellungsform wählen (z. B. einfach nur Zahlen)
- Im Backend APIs bereitstellen, die die Darstellungen ausliefern, z. B. als Drop-down zur Auswahl im Frontend
- Über die einzelnen Sprints dann verfeinern

### Weiteres

- Profs fänden einen Zugriff auf den Modulplaner, z. B. mittels Test-User, hilfreich.
- Die Modulbewertung durch die Studierenden wurde als positive, spannende Idee gewertet (Vorschlag: Sichtbarkeit der Kommentare auf Studierende begrenzen).
- Die E-Mail-Adressen der Profs könnten für die Rollenzuweisung genutzt werden.
- **Datenqualität:** Profs würden den Angaben der Studierenden vertrauen. Zusätzlich gibt es die Idee, dass Profs Prüfungsergebnisse händisch eintragen, wie aktuell auch in LSF.
- Anreize schaffen, damit Studierende die Anwendung nutzen (z. B. Hinweis auf Tipps zu den Modulen, Nutzung auf mobilen Endgeräten usw.).
- Es ist angedacht, dass die nächste Kohorte die Anwendung in ihrem 3. Semester weiterentwickelt (langfristige Perspektive, Erweiterungen mitdenken).
- Prüfen, ob es über cURL die Möglichkeit gibt, Noten aus LSF in die Anwendung zu übertragen.

---

## Wünsche

| Wunsch | Wunderbar / Schön / Nicht nötig | Begründung |
|---|---|---|
| Anonymisierte, aggregierte Jahrgangsstatistiken (z. B. bestanden/nicht bestanden, Median, Quartile, Durchschnitt, Min/Max) | **Wunderbar** | Top-1-Wunsch; zentraler Mehrwert gegenüber LSF |
| Planungsdaten für Semester, z. B. Anzahl der Studierenden, die im 5. Semester das Projekt belegen wollen | **Wunderbar** | Top-2-Wunsch; hilft enorm beim Einholen von Auftraggebern |
| Auswertung geplanter Abweichungen (Modul später als empfohlen, Studium länger als sechs Semester) | **Wunderbar** | Basis für Semesterplanung und Organisation |
| Durchschnittliche ECTS eines Jahrgangs zu einem Zeitpunkt | **Wunderbar** | Konkret genannte Kennzahl; ergänzt den Studienverlauf |
| Zusammenhang zwischen Studienverlauf im 1./2. Semester und Studienerfolg | **Schön** | Fachlich spannend, aber analytisch aufwendiger und abhängig von Datenmenge |
| Anonymisierungskonzept (K-Anonymität, Mindestanzahl 3 oder 5) | **Wunderbar** | Datenschutz-Voraussetzung, da Daten auch extern genutzt werden könnten |
| Einfache Darstellung der Statistiken (zunächst nur Zahlen), APIs im Backend, Auswahl per Drop-down | **Wunderbar** | Fokus liegt auf Funktionalität; Verfeinerung über Sprints |
| Durchschnittsnote eines Jahrgangs | **Schön** | Als Nice-to-have genannt |
| Anzahl Studierender in Teilzeit | **Schön** | Als Nice-to-have genannt |
| Test-User-Zugang zum Modulplaner für Profs | **Schön** | Hilfreich, aber nicht zwingend für die Kernfunktion |
| Modulbewertung durch Studierende (Kommentare nur für Studierende sichtbar) | **Schön** | Positiv aufgenommen, kein Kernwunsch |
| Rollenzuweisung über E-Mail-Adresse der Profs | **Schön** | Praktische Lösung für Rollenvergabe |
| Manuelle Eintragung von Prüfungsergebnissen durch Profs | **Schön** | Option zur Verbesserung der Datenqualität; Angaben der Studierenden werden grundsätzlich vertraut |
| Anreize zur Nutzung (Modul-Tipps, mobile Nutzung) | **Schön** | Hohe Datenqualität hängt von aktiver Nutzung ab |
| Notenübernahme aus LSF (z. B. via cURL) | **Schön** | Prüfauftrag; Machbarkeit unklar |
| Aufwendige grafische Darstellungen | **Nicht nötig** | Zunächst bewusst nicht gewünscht, einfachste Form genügt |

---

## Nutzung und Rollen

- **Studierende:** Tragen ihre Angaben ein (Modulplanung, Fortschritt, ggf. Modulbewertung) und liefern damit die Datengrundlage. Sie sehen ihren eigenen Modulplan und Modulbewertungen inkl. Kommentaren. Anreize (Modul-Tipps, mobile Nutzung) sollen die Nutzung fördern.
- **Lehrende:** Rufen anonymisierte, aggregierte Statistiken zu Jahrgängen ab, z. B. für Semesterplanung und Projektakquise. Optional: Test-User-Zugang zum Modulplaner, manuelles Eintragen von Prüfungsergebnissen. Rollenzuweisung ggf. über die E-Mail-Adresse.
- **Admins:** Verwalten Nutzer und Rollen, pflegen Module und Stammdaten und stellen sicher, dass die Anonymisierungsregeln (Mindestanzahl) eingehalten werden.

---

*Siehe auch: [Features](Features) · [Entscheidungen](Entscheidungen)*