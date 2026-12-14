Hier sammeln wir alle Fragen von Sprint an die Betreuenden und ihre Antworten.

## 13.12.2026 – Nachfrage: Statistiken ohne Zuordnung Lehrende ↔ Module

Gefragt von: Anna (per E-Mail an Fr. Mihaljevic und Hr. Freiheit)
Antwort von: Fr. Mihaljevic, 14.12.2026

| Frage | Antwort |
|---|---|
| Wenn es keine Zuordnung zwischen Lehrenden und Modulen gibt: Wie finden Lehrende die Statistiken zu ihren eigenen Modulen? (Optionen: alle sehen alles und filtern selbst / Name der Lehrperson als Text am Modulangebot / andere Lösung) | Ein Filter nach eigenen Modulen ist **nicht nötig**. Die statistischen Auswertungen dürfen für das ganze Lehrenden-Team sichtbar sein, da sich die Lehrenden intern ohnehin austauschen. |

### Was das für uns heißt
- Alle Prof-/Admin-Accounts sehen die Statistiken zu **allen** Modulen.
- Kein Filter „Meine Module“ und kein Feld für den Namen der Lehrperson am Modulangebot.
- Damit ist auch die Frage aus dem Protokoll vom 10.12. geklärt: Lehrende werden nicht mit den Modulangeboten verknüpft.


## Sprint 4 10.12.2026 – Lehrende, Admin-Rolle, Semesterprojekt

Gefragt von: Anna (per E-Mail an Fr. Mihaljevic und Hr. Freiheit)
Antwort von: Fr. Mihaljevic, 11.12.2026

| # | Frage | Antwort |
|---|---|---|
| 1 | Dürfen wir die 3–4 betroffenen Lehrenden erst einmal selbst anlegen, statt eine Registrierung für Lehrende zu bauen? | Ja. Es reicht ein Admin-Zugang, z. B. über fiw@htw-berlin.de. Eine Registrierung für Profs ist **nicht gefordert**. |
| 2 | Sollen Lehrende mit den Modulangeboten verknüpft werden (wer unterrichtet welches Modul pro Semester)? | Nein, nicht nötig. Die Zuordnung ändert sich ständig, und die Pflege wäre Arbeit, die nicht eingeplant ist. |
| 3 | Wer ist Admin? Gehört die Modulpflege dazu? | Die Prof-Accounts sind gleichzeitig Admins. |
| 4 | Ist es hilfreich zu sehen, wie viele Studierende das Semesterprojekt im 5. Semester planen bzw. belegen könnten? | Ja, sehr nützlich. |
| – | UX-Test am 17.12. nach der Mittagspause (C546) | Fr. Mihaljevic ist nicht an der HTW. Evtl. kann Hr. Freiheit kommen. |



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

### Fragerunde 2 · Antwort vom 30.10.2026

**Gefragt von:** Anna (29.10.2026) · **Antwort von:** Prof. Dr.-Ing. Jörn Freiheit

#### 1. Technische Stories aus Sicht der Entwicklerinnen ✅
**Frage:** Einige Stories haben keinen direkten Nutzen für die Userin, sondern dienen der Vorbereitung im Team, z. B. „Als Entwicklerin möchte ich Client-Server-Architektur und REST-APIs am Beispiel des Moduls erarbeiten, um die Schnittstelle zwischen Frontend und Backend einheitlich zu planen.“ Dürfen wir solche Stories aus Sicht der Entwicklerinnen formulieren, oder sollen wir sie als Task unter einer passenden User Story abbilden?

**Antwort:** Wenn überhaupt, dann gibt es nur im **ersten Sprint** User Stories aus Entwicklerinnensicht, z. B. zum Einarbeiten oder zum Aufsetzen der Infrastruktur. Unser Beispiel kann aus Nutzerinnensicht formuliert werden, etwa: *„Als Administratorin möchte ich Module erstellen können, um diese den Studentinnen zur Verfügung zu stellen.“*

Die Tasks dazu wären dann z. B.:
- Formular im Frontend erstellen
- Eingabe im Frontend validieren
- POST-Endpunkt erstellen
- Daten in der Datenbank speichern
- Verschiedene HTTP-Statuscodes aus dem Backend senden
- Statuscodes im Frontend verarbeiten

➡️ **Generell User Stories aus Entwicklerinnensicht vermeiden.**

**Was folgt daraus?**
- Alle Stories im Backlog prüfen, die mit „Als Entwicklerin …“ beginnen.
- Diese Stories aus Sicht der Nutzerin (Studentin, Lehrende, Admin) umformulieren. Die technische Arbeit wird zu **Tasks** darunter.
- Brenda übernimmt das als PO.

#### 2. Zuordnung der Lehrenden zu Modulen ✅
**Frage:** Für die Statistiken brauchen wir die Zuordnung der Lehrenden zu den Modulen. Wie soll diese ins System kommen, und wie viel Pflegeaufwand können wir Studiengangsleitungen und Admins zumuten?

**Antwort:**
- Es gibt **keine feste Zuordnung**, sie kann sich **jedes Semester ändern**.
- Wenn wir semesterbezogene Infos einpflegen wollen (Tage, Uhrzeiten, Dozierende), könnten wir höchstens die **.ics-Datei aus dem LSF importieren und verarbeiten**. Eine Beispieldatei war der Mail angehängt: `LSF_Plan_FIW_WiSe2627.ics`.
- Das geht aber **weit über die formulierten Anforderungen hinaus**.
- **Zumutbar** ist: einmal pro Semester aus dem LSF exportieren und in die App importieren. **Mehr nicht.**

**Was folgt daraus?**
- Die Zuordnung Lehrende ↔ Modul ist semesterabhängig und kein Pflichtteil.
- Der ICS-Import ist höchstens ein **Nice-to-have** und kommt auf die Seite [[Features]].
- Die ICS-Datei liegt im Repo bzw. im Wiki unter Ressourcen, falls wir sie später brauchen.
- Brenda entscheidet, ob die Statistiken mit Lehrenden überhaupt im Backlog bleiben.

#### 3. Personendaten ✅
**Frage:** Im Sinne der Datensparsamkeit würden wir für Studierende nur einen Benutzernamen speichern statt Vor- und Nachname. Spricht etwas dagegen?

**Antwort:** Nein.

**Was folgt daraus?**
- Für Studierende speichern wir nur einen **Benutzernamen**, keine Vor- und Nachnamen.
- Im ER-Diagramm und im Datenmodell anpassen.
- Eintrag ins [[Entscheidungslog]].

#### 4. Definition of Ready und Definition of Done ✅
**Frage:** Wir haben DoR und DoD nach Ihrem Feedback angepasst. Passt das so?

**Antwort:** Sieht erstmal gut aus. Wir sollen dazu ruhig noch einmal die Expertin **Frau Gashi** fragen.

**Was folgt daraus?**
- Die neue DoR und DoD gelten: [[Definition of Done and Ready]].
- DoR und DoD in die bestehenden User Stories übernehmen.
- Frau Gashi zur DoR und DoD fragen (offen).

---


Siehe auch: [[Entscheidungslog]] · [[Interview-Ergebnisse]] · [[Features]]