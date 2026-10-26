Hier sammeln wir alle Fragen von Sprint an die Betreuenden und ihre Antworten.

## Sprint 2

**Gefragt von:** Anna · **Antwort von:** Prof. Dr.-Ing. Jörn Freiheit · **Datum der Antwort:** 26.10.2026

### 1. Studien- und Prüfungsordnung ✅
**Frage:** Welche StuPO-Version soll der Studienplaner abbilden, nur die aktuelle oder beide?

**Antwort:** **Muss** ist die aktuelle StuPO. **Nice-to-have** ist die Möglichkeit, weitere StuPOs hinzufügen zu können.

**Was folgt daraus?**
- Wir bauen nur die aktuelle StuPO.
- Das Datenmodell so planen, dass später weitere StuPOs ergänzt werden können.
- „Mehrere StuPOs“ auf der Seite [[Features]] als Nice-to-have markieren.

### 2. Qualitätssicherung ✅
**Frage:** Welche konkreten QS-Anforderungen gelten für das Projekt?

**Antwort:**
- Funktionale Tests (Unit-Tests) im **Front- und Backend**, möglichst vollständig
- API-Dokumentation mit **OpenAPI**
- Technische Dokumentation, z. B. **Klassendiagramme**

**Was folgt daraus?**
- Tests gehören zu jeder Story, die Code enthält.
- Swagger/OpenAPI für alle Endpunkte.
- Klassendiagramme auf der Seite [[Architektur]] ergänzen.
- Seite [[Qualitätsanforderungen]] aktualisieren.

### 3. Datenbank bei Ocean ✅
**Frage:** Können wir die Datenbank bei Ocean betreiben? Für den Zugriff von außerhalb bräuchten wir dann eine VPN-Verbindung, ist das richtig?

**Antwort:** Ja, genau. Das können wir so machen.

**Was folgt daraus?**
- Die Datenbank läuft bei Ocean.
- In der [[Setup-Anleitung]] beschreiben, wie man sich per VPN verbindet.

### 4. Exmatrikulierte Studierende ✅
**Frage:** Wie sollen Exmatrikulierte auf „inaktiv“ gesetzt werden, automatisch oder manuell durch die Fachbereichsleitung?

**Antwort:** Manuell wird nicht funktionieren, das macht niemand. Gut wäre eine **Ansicht, welche Studierenden seit z. B. 2 Semestern keine Leistungen absolviert haben**. Dabei ist zu beachten, dass sie vielleicht auch einfach keine Leistungen mehr eingetragen haben.

**Was folgt daraus?**
- Kein manuelles Deaktivieren.
- Idee für ein Feature: eine Ansicht „Studierende ohne neue Leistungen seit X Semestern“, z. B. für die Admin-Rolle.
- Brenda entscheidet, ob und wann das ins Backlog kommt.

### 5. Aktivitäten speichern ✅
**Frage:** Wann und welche Aktivitäten der Nutzer*innen soll das System speichern?

**Antwort:** Das können und müssen wir selbst entscheiden. Wenn wir z. B. auf „inaktiv“ setzen wollen, bräuchten wir vielleicht das **Datum des letzten Logins**. Ansonsten gilt immer das Prinzip der **Datensparsamkeit**.

**Was folgt daraus?**
- Nur speichern, was wir wirklich brauchen.
- Möglich: Datum des letzten Logins.
- Entscheidung ins [[Entscheidungslog]].

### 6. Rückmeldung zur Definition of Ready 🔁
**Anmerkung der Betreuenden:** In die DoR gehört noch, dass Feature-Branches reviewed und dann gemergt wurden und dass alle Tests erfolgreich durchlaufen, sobald es Tests gibt. Er hat dann gesehen, dass das schon in unserer DoD steht. Wir können aber ein paar Punkte schon nach vorne in die DoR ziehen.

**Was folgt daraus?**
- Im Team besprechen, welche Punkte aus der DoD auch in die DoR gehören.
- Seite [[Definition of Done and Ready]] anpassen.

**Allgemeines Feedback:** „Ansonsten sind das alles schonmal sehr erfreuliche (und richtige) Gedanken!“ 🎉


Siehe auch: [[Entscheidungslog]] · [[Interview-Ergebnisse]] · [[Features]]