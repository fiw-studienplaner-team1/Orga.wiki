### Git Cheat Sheet
[Git Cheat Sheet](https://git-scm.com/cheat-sheet.pdf)


# Anonymisierungskonzept für Statistiken (k-Anonymität)
 
> **Stand:** 08.12.2026 
 
## 1. Ziel
 
Statistiken für Lehrende (z. B. Bestehensquoten, Notenverteilung, ECTS-Durchschnitt pro Jahrgang) dürfen **nie Rückschlüsse auf einzelne Studierende** zulassen. Dieses Dokument legt fest, nach welchen Regeln aggregierte Daten vor der Auslieferung geprüft, unterdrückt oder verändert werden müssen.
 
Diese Regeln gelten für **jeden** Statistik-Endpunkt der Anwendung, unabhängig davon, welche Dimension (Modul, Jahrgang, Semester, Studienform, ...) abgefragt wird.
 
## 2. Grundprinzip: Mindestgruppengröße (k)
 
Jede Auswertung bezieht sich auf eine Gruppe von Studierenden. Eine Auswertung wird nur ausgeliefert, wenn die Gruppengröße **mindestens `k` Personen** umfasst.
 
- **Default:** `k = 5`
- Konfigurierbar über die Entität `AnonymizationConfig` (siehe Statistik-Konzept-Dokument), nicht als feste Konstante im Code – damit der Wert ohne Deployment angepasst werden kann, falls sich in den Sprints zeigt, dass z. B. `k = 3` nötig ist, um überhaupt Statistiken zu erhalten.
- **Ausnahme:** Eine Gruppengröße von **0** darf immer angezeigt werden. Eine Null trifft keine Aussage über eine einzelne Person, da niemand in der Gruppe ist, auf den sie sich beziehen könnte.
 
Liegt eine Gruppe unter `k` (aber über 0), wird **kein Näherungswert** ausgegeben, sondern ein standardisiertes Ergebnis, z. B.:
 
```json
{ "status": "SUPPRESSED", "reason": "GROUP_TOO_SMALL" }
```
 
Kein `null`, kein `0` als Platzhalter, kein gerundeter Schätzwert – das würde die Mindestgruppengröße unterlaufen.
 
## 3. Differencing-Schutz
 
**Problem:** Auch wenn jede einzelne Abfrage für sich die Mindestgruppengröße einhält, kann man durch **Vergleich mehrerer überlappender Abfragen** einzelne Personen isolieren.
 
Beispiel: "Jahrgang 2024" (20 Personen) minus "Jahrgang 2024 ohne Modul X bestanden" (17 Personen) → 3 Personen, die Modul X bestanden haben, lassen sich durch Subtraktion exakt bestimmen, obwohl beide Einzelabfragen über `k` liegen.
 
**Regel:** Die Anzahl gleichzeitig kombinierbarer Filterdimensionen pro Abfrage wird serverseitig begrenzt.
 
- Jeder Statistik-Endpunkt definiert vorab, **welche Filterdimensionen** er unterstützt (z. B. Jahrgang, Modul, Semester, Studienform).
- Pro Abfrage ist nur eine **feste, von vornherein definierte Kombination** dieser Dimensionen zulässig – kein generisches "beliebige Felder kombinieren und filtern"-Interface.
- Wird ein neuer Endpunkt mit neuen Filterdimensionen gebaut, muss **vor der Freigabe** geprüft werden, ob sich durch Kombination mit bereits bestehenden Endpunkten Rückschlüsse auf Einzelpersonen ziehen lassen (z. B. durch zwei sich nur in einem Kriterium unterscheidende Abfragen).
- Diese Prüfung ist Teil des Pull-Request-Reviews für jeden neuen oder geänderten Statistik-Endpunkt (siehe Abschnitt 6 – Review-Checkliste).
 
## 4. Komplementäre Sperrung
 
**Problem:** Innerhalb einer Aufschlüsselung (z. B. "bestanden" / "nicht bestanden") kann eine unterdrückte Kategorie durch die bekannte Gesamtsumme zurückgerechnet werden.
 
Beispiel: 10 Teilnehmende insgesamt, "bestanden: 8" wird angezeigt, "nicht bestanden" ist wegen `k`-Unterschreitung unterdrückt → trotzdem errechenbar: 10 − 8 = 2.
 
**Regel:** Ist innerhalb einer Aufschlüsselung mindestens eine Kategorie unterdrückt, wird **mindestens eine weitere Kategorie derselben Aufschlüsselung ebenfalls unterdrückt** – auch wenn diese für sich genommen über `k` läge. Die Gesamtsumme darf in diesem Fall ebenfalls nicht separat ausgegeben werden, wenn sich daraus die unterdrückten Werte zurückrechnen ließen.
 
## 5. Rundung als zweite Schutzschicht
 
Zusätzlich zur `k`-Schwelle werden **Zählwerte (Anzahl Studierende)** auf das nächste Vielfache von 5 gerundet, bevor sie ausgeliefert werden (z. B. 7 → 5, 12 → 10, 23 → 25).
 
- Gilt **nur für Zählwerte** (Anzahl Studierende, Teilnehmerzahlen).
- Gilt **nicht** für Noten-Durchschnitt, Median, Quartile oder ECTS-Mittelwerte – diese bleiben exakt, da Rundung auf 5er-Schritte bei diesen Werten die fachliche Aussagekraft zu stark verfälschen würde.
- Die Rundung schützt zusätzlich bei Werten knapp über der `k`-Schwelle vor Re-Identifikation durch Vergleich mit extern bekannten Informationen (z. B. wenn jemand von außen weiß, dass eine bestimmte Person in einer Gruppe ist).
 
## 6. Review-Checkliste für neue Statistik-Endpunkte
 
Wir könnten folgende Punkte in unser Template aufnehmen, wenn Statistiken geprüft werden:
 
- [ ] Prüft der Endpunkt die Gruppengröße gegen `AnonymizationConfig.minGroupSize`, bevor er Daten zurückgibt?
- [ ] Ist die Ausnahme für Gruppengröße 0 korrekt implementiert?
- [ ] Sind die unterstützten Filterdimensionen fest definiert und nicht frei kombinierbar?
- [ ] Wurde geprüft, ob sich durch Kombination mit bestehenden Endpunkten Einzelpersonen isolieren lassen (Differencing)?
- [ ] Ist komplementäre Sperrung innerhalb jeder Aufschlüsselung umgesetzt?
- [ ] Werden Zählwerte korrekt auf 5er-Schritte gerundet, Notenwerte/Mediane/ECTS-Mittelwerte aber exakt belassen?
 
## 7. Offene DSGVO-Punkte (noch nicht Teil des Konzepts)
 
Folgende Punkte sind noch offen und müssen wir separat klären und dokumentieren:
 
- Rechtsgrundlage/Einwilligung für die Verarbeitung der Studierendendaten?
- Speicherdauer und Löschkonzept?
- Einordnung, ob und wie diese TOM in eine vollständige DSGVO-Dokumentation (Verarbeitungsverzeichnis) einfließt?
- Gibt es hier eventuell schon etwas, was eine Person mit Studienbeginn einwilligt (unsere Angaben liegen ja auch auf LSF)?

 
