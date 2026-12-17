# Statistik-Konzept für Lehrende
 
> Stand: 17.12.2026 · Autorin: Janina · Grundlage: Kundeninterview 15.10.2026 + Projektbeschreibung

## Grundlage
 
Am 15.10.2026 fand ein "Kundeninterview" mit den Profs statt, in dem die Anforderungen an die Statistiken sowie Bedarfe und Wünsche seitens der Profs formuliert wurden (siehe Ergebnisse des [[Kundeninterview]]s).
Am 17.12.2026 hat ein weiterer Austausch mit Prof. Freiheit stattgefunden, in dem zum einen das Anonymisierungskonzept, als auch die mögliche Darstellung der Statistiken besprochen wurden.
 

| Statistik-Wunsch | Rohdaten vorhanden? |
|---|---|
| Bestanden/nicht bestanden pro Modul | ✅ `ExamAttempt.status` + `StudyModule` |
| Median/Quartile/Ø Noten | ✅ `ExamAttempt.grade` |
| Anzahl Teilzeit-Studierende | ✅ `Student.studyMode` |
| Modul später als empfohlen | ✅ `StudyModule.recommendedSemester` vs. `Semester` über `Enrollment` |
| Ø ECTS pro Jahrgang zu Zeitpunkt X | ✅ `StudyModule.ects`, Jahrgang über `Student.matriculationSemester` |
| Projekt im 5. Semester geplant | ✅ ableitbar über `SemesterPlan`/`Enrollment` |
| Größte/kleinste erreichte Punktzahl | ⚠️ Daten da, Definition "Punktzahl" offen |
| Länger als 6 Semester studieren (Absicht) | ⚠️ nur indirekt ableitbar, kein explizites Feld |
| Zusammenhang 1./2. Sem. ↔ Studienerfolg | ❌ Studienerfolg nicht messbar ohne `StudyRegulation.totalEcts` |
 
## 1. Bereits durch das bestehende Datenmodell fachlich abgedeckt (Rohdaten), aber ohne Endpunkt
 
- Bestanden/nicht bestanden pro Modul → `ExamAttempt.status` gruppiert über `Enrollment → ModuleOffering → StudyModule`
- Median/Quartile/Durchschnitt (Noten) → `ExamAttempt.grade`
- Anzahl Teilzeit-Studierende → `Student.studyMode`
- Projektbelegung im 5. Semester → `SemesterPlan`/`Enrollment` + `ModuleOffering` des SE-Projekt-Moduls (B34)
- Durchschnittsnote eines Jahrgangs (Nice-to-have) → Aggregation über `ExamAttempt.grade`
 
## 2. Modell-Ergänzungen
 
### Kohorte / Jahrgang
Studierende geben bei der Registrierung selbst an, wann sie begonnen haben zu studieren. **Im Code bereits umgesetzt:**
 
```
Student.matriculationSemester (fk: matriculation_semester) → FK auf Semester
```
 
Dient als Gruppierungskriterium "Jahrgang" für alle Statistik-Endpunkte.
 
### Studienerfolg (für Korrelationsstatistik 1./2. Semester → Abschluss)
 
Kein neues Feld auf `Student` nötig, aber **`StudyRegulation`-Entität mit `totalEcts` fehlt noch vollständig** im Code und muss zuerst gebaut werden. Vorläufige abgeleitete Berechnungsregel als Diskussionsgrundlage:
 
```
erfolgreich(student) :=
   ExamAttempt(B66 Bachelorarbeit).status == BESTANDEN
   AND SUM(ects WHERE status == BESTANDEN) >= studyRegulation.totalEcts
```
 
Offen: ob B65 (Kolloquium, NV 177 LP inkl. Bachelorarbeit) als zweite Bedingung mit rein soll, und ob `totalEcts` nur Pflicht- oder auch Wahlpflicht/AWE-ECTS umfasst — vor Umsetzung mit StuPO abgleichen.
 
### Anonymisierungskonzept (k-Anonymität)
 
Noch nicht im Code vorhanden. Grundkonzept (ausführlich im separaten Wiki-Dokument [[Anonymisierungskonzept für Statistiken (k‐Anonymität)]]):
 
```
AnonymizationConfig
- id
- minGroupSize (Integer, Default-Vorschlag: 3)
- validFrom / validTo (Historisierung, analog StudyRegulation)
```
 
Jede Statistik-Abfrage liefert nur bei Gruppengröße >= `minGroupSize` einen Wert zurück; darunter ein standardisiertes "nicht genug Daten"-Ergebnis, nie einen Näherungswert. Zusatzregeln (Differencing-Schutz, komplementäre Sperrung, Rundung auf Zählwerte, Ausnahme bei Gruppengröße 0) siehe Wiki-Dokument.
 
**Offene Fragen, die das Team vor der Umsetzung klären sollte:**
 
1. **Ein globaler Wert oder mehrere?** Reicht ein einziger, für alle Statistiken geltender `minGroupSize`-Wert, oder sollen sensiblere Auswertungen (z. B. Noten) strenger behandelt werden als unkritischere (z. B. reine Teilnehmerzahlen)? Für den MVP spricht vieles für **einen** globalen Wert — mehrere Schwellen bedeuten mehr Komplexität in jedem einzelnen Endpunkt.
2. **Wer darf den Wert ändern?** Vorschlag: nur Admins (siehe Rollenkonzept oben), nicht alle Lehrenden. Das bedingt einen eigenen, admin-geschützten Endpunkt (`PUT /admin/anonymization-config`), der noch nirgends in der Endpunkt-Liste (Abschnitt 3) steht und ergänzt werden sollte.
3. **Braucht es wirklich Historisierung (`validFrom`/`validTo`)?** Das war ursprünglich analog zu `StudyRegulation` gedacht. Für den Projektrahmen reicht vermutlich eine einzige, überschreibbare Zeile ohne Versionsverlauf — Historisierung lohnt sich nur, wenn ihr nachträglich nachvollziehen müsst, welcher Schwellenwert zu welchem Zeitpunkt galt. Einfacher-zu-bauende Alternative: `AnonymizationConfig` ohne `validFrom`/`validTo`, einfach ein Singleton-Datensatz, der per PUT überschrieben wird.
4. **Wo wird die Prüfung technisch verankert?** Damit die Logik (Schwellenwert-Prüfung, Rundung, komplementäre Sperrung, Differencing-Schutz) nicht achtmal einzeln in jedem Statistik-Endpunkt nachgebaut wird, empfiehlt sich **ein gemeinsamer Service** (z. B. `AnonymizationService`), den alle acht Endpunkte aus Abschnitt 3 nutzen. Das sollte entstehen, *bevor* der erste Endpunkt gebaut wird, nicht danach nachgezogen werden.
5. **Antwortformat bei Unterdrückung**: Damit das Frontend nicht pro Endpunkt unterschiedlich reagieren muss, braucht es ein einheitliches Antwortformat (z. B. ein Wrapper-Typ, der entweder den Wert oder eine standardisierte "SUPPRESSED"-Markierung trägt). Dieses Format sollte früh mit dem Frontend-Team abgestimmt werden, da es die UI-Logik direkt betrifft (siehe auch die Statistik-Mockups im Design-Canvas).
 
## 3. Vorgeschlagene Statistik-Endpunkte (noch nicht implementiert)
 
- `GET /statistics/cohorts/{cohortId}/modules/{moduleId}/pass-fail`
- `GET /statistics/cohorts/{cohortId}/modules/{moduleId}/grades` (Median/Quartile/Ø)
- `GET /statistics/cohorts/{cohortId}/ects?asOfSemester={semesterId}` (Ø/Min/Max)
- `GET /statistics/cohorts/{cohortId}/plans/project-semester5`
- `GET /statistics/cohorts/{cohortId}/delay` (später als empfohlen / länger als 6 Semester geplant)
- `GET /statistics/cohorts/{cohortId}/success-correlation`
- `GET /statistics/cohorts/{cohortId}/average-grade`
- `GET /statistics/cohorts/{cohortId}/part-time-count`
- `PUT /admin/anonymization-config` (neu, siehe oben — admin-geschützt)
 
`cohortId` referenziert `Student.matriculationSemester`. Jeder Statistik-Endpunkt prüft vor Auslieferung über den gemeinsamen `AnonymizationService`: `count(Studierende in Gruppe) >= AnonymizationConfig.minGroupSize`.
 
## 4. Schritt-für-Schritt: Was bis zum ersten Statistik-Endpunkt fertig sein muss
 
Die vier Bausteine sind unterschiedlich weit und blockieren sich teils gegenseitig.
 
1. **Rollenkonzept technisch umsetzen** *(Blocker für alle 8 Endpunkte)*
   - Entscheidung zu den drei offenen Punkten oben treffen (Teacher-Accounts, Admin-Modellierung, JWT-Erweiterung).
   - `Teacher`-Entität anlegen (1:0..1 zu `User`, analog `Student`).
   - Registrierungs-/Anlage-Weg für Teacher-Accounts bauen.
   - JWT + `JwtAuthenticationFilter` + Spring-Security-Konfiguration um Rollen/Authorities erweitern, `@PreAuthorize`-fähig machen.
   - *Hinweis:* Das ist aktuell der größte Einzelposten, weil an der Security-Kette noch nichts für Rollen vorbereitet ist (nicht nur die Entität fehlt, sondern die gesamte Token-/Filter-Logik).
 
2. **`AnonymizationService` + `AnonymizationConfig` bauen** *(Blocker für alle 8 Endpunkte, kann parallel zu Schritt 1 starten)*
   - Die 5 offenen Fragen oben im Team klären (insbesondere: ein globaler Wert, Historisierung ja/nein, Antwortformat bei Unterdrückung).
   - Entität + admin-geschützter Konfigurations-Endpunkt.
   - Gemeinsamer Service mit Schwellenwert-Prüfung, Rundung (nur Zählwerte), komplementärer Sperrung und Differencing-Schutz (siehe Wiki-Dokument), den alle Statistik-Endpunkte aufrufen.
 
3. **Die 6 Endpunkte bauen, die ohne `StudyRegulation` auskommen** *(kann starten, sobald 1 + 2 stehen)*
   - pass-fail, grades, ects, project-semester5, part-time-count, average-grade.
   - `delay` (später als empfohlen / >6 Semester) teilweise möglich, hängt aber an der noch offenen Frage zur "Absicht länger zu studieren" (Abschnitt 5).
 
4. **Fachlich klären: Studienerfolg + `StudyRegulation`** *(kann parallel zu 1–3 laufen, blockiert nur `success-correlation`)*
   - **Hinweis für euch als Team:** Das steht noch aus und sollte zeitnah zusammengetragen werden, idealerweise bevor Schritt 5 drankommt — sonst bleibt am Ende ein Endpunkt übrig, der nicht fertig werden kann.
   - `StudyRegulation`-Entität mit `totalEcts` bauen (inkl. Anbindung an `Student.regulationVersion`, das aktuell nur ein Platzhalter-`Long` ist).
   - Offene Detailfragen aus Abschnitt 2 klären (B65/B66-Abgrenzung, Pflicht- vs. Gesamt-ECTS).
 
5. **`success-correlation`-Endpunkt bauen** *(Blocker: Schritt 4 muss fertig sein)*
 
 
## 5. Noch offene fachliche Punkte
 
- **"Beabsichtigt, länger als 6 Semester zu studieren"**: reine Absichtserklärung, aktuell nur indirekt über `SemesterPlan` ableitbar (z. B. Pflichtmodule tauchen erst in später von der Studentin selbst geplanten Semestern auf). Ggf. explizites Feld nötig, falls die indirekte Ableitung nicht robust genug ist.
- **Zeitpunktbezug für ECTS-Stand**: `ExamAttempt` hat kein eigenes Datum, nur die Verknüpfung über `Enrollment → ModuleOffering → Semester`. Für Semestergranularität ausreichend; für taggenaue Snapshots fehlt ein Zeitstempel.
- Definition "größte/kleinste erreichte Punktzahl" fachlich klären (ECTS-Summe pro Studentin? Prüfungspunkte?).
- AnonymizationConfig: globaler vs. differenzierter Schwellenwert, Historisierung ja/nein, Antwortformat bei Unterdrückung (siehe Abschnitt 2).
 
