> Stand: 16.10.2026

# Work in Progress, bitte ergänzen
# Issue anlegen

Diese Seite erklärt Schritt für Schritt, wie ein neues Issue im Projekt-Board **Studienplaner Team1** angelegt wird und welche Felder dabei ausgefüllt werden.

---

## 1. Issue im Board starten

1. Das Projekt **Studienplaner Team1** öffnen und den Tab **Backlog board** auswählen.
2. Ganz unten in der Spalte **Backlog** in das Feld **„+ Hier den Namen des Issues eingeben"** klicken und den Titel des Issues eintippen.
3. Im aufklappenden Menü **Create new issue** auswählen (oder einfach `Enter` drücken).
   - *Create a draft* legt nur einen Entwurf an, der noch keinem Repository gehört – das wollen wir in der Regel nicht.
   - *Add item from repository* fügt ein bereits bestehendes Issue zum Board hinzu.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/9f2d4950-ce41-425b-8190-d52f0c11d403" /><br>

> [!NOTE]
> Oben im Dialog steht, in welchem Repository das Issue angelegt wird (z. B. `fiw-studienplaner-team1/backend`). Vor dem Anlegen prüfen, ob das das richtige Repository ist (backend, frontend oder Orga).

---

## 2. Titel und Beschreibung ausfüllen

Es öffnet sich der Dialog **Create new issue in …**.

| Feld | Was hinein gehört |
|---|---|
| **Add a title** (Pflichtfeld) | Kurzer, eindeutiger Name des Issues. Ist schon mit dem Text aus dem Board vorausgefüllt. |
| **Add a description** | Möglichst ausführliche Beschreibung: worum es geht, was zu tun ist, Akzeptanzkriterien usw. |

<img width="500" alt="image" src="https://github.com/user-attachments/assets/8dcae061-d5b3-444c-9181-3f47b8019a68" />

### Was man in der Beschreibung alles machen kann

Die Beschreibung unterstützt Markdown. Über den Tab **Preview** sieht man, wie das Ergebnis aussieht.

| Funktion | Schreibweise |
|---|---|
| Checkliste | `- [ ] Aufgabe` |
| Personen erwähnen | `@github-name` |
| Anderes Issue verlinken | `#47` (Nummer des Issues) |
| Hinweis-Box | `> [!IMPORTANT]` und darunter `> Text` (auch `[!NOTE]`, `[!TIP]`, `[!WARNING]`, `[!CAUTION]`) |
| Code-Block | drei Backticks + Sprache, z. B. ` ```java `, Code, dann wieder drei Backticks |
| Einklappbarer Text | `<details><summary>Titel</summary>` … `</details>` |

Beispiel:

````markdown
Und dann hier möglichst viel Beschreibung hin

- [ ] Man kann auch Check-Listen machen

@lucija-phl oder Leute erwähnen

#47 Issues verlinken

> [!IMPORTANT]
> Markdown Commands einfügen

```java
System.out.println("Etwas in Code schreiben");
```

<details><summary>Details</summary>
<p>

Und Text schreiben der einklappbar ist

</p>
</details>
````

Über **Paste, drop, or click to add files** können außerdem Screenshots oder andere Dateien angehängt werden.

---

## 3. Felder unter der Beschreibung setzen

Unter der Beschreibung befindet sich eine Leiste mit weiteren Feldern. Diese bitte vor dem Anlegen setzen:

| Feld | Bedeutung | Bei uns |
|---|---|---|
| **Assignee** | Wer am Issue arbeitet | *(Konvention ergänzen)* |
| **Label** | Kategorie des Issues | *(Konvention ergänzen)* |
| **Issue type** | Art des Issues, z. B. Task | *(Konvention ergänzen)* |
| **Priority** | Priorität | *(Konvention ergänzen)* |
| **Effort** | Aufwand (erscheint, sobald ein Issue type gewählt ist) | *(Konvention ergänzen)* |
| **Studienplaner Team1** | Projekt-Board, auf dem das Issue landet – ist bereits gesetzt | muss gesetzt sein |
| **Milestone** | Zu welchem Review das Issue gehört (Review 1, Review 2, …) | *(Konvention ergänzen)* |

<img width="500" alt="image" src="https://github.com/user-attachments/assets/1b0fda45-aa16-49f1-9947-231c84e1e75a" />

---

## 4. Issue erstellen

- Auf **Create** klicken (oder `Cmd + Enter` / `Strg + Enter`).
- Wer direkt mehrere Issues hintereinander anlegen will, setzt vorher den Haken bei **Create more** – dann bleibt der Dialog nach dem Anlegen offen.
- Mit **Cancel** wird der Vorgang abgebrochen.

---

## 5. Nach dem Anlegen: Seitenleiste vervollständigen

Nach dem Erstellen öffnet sich das Issue. Rechts in der Seitenleiste können alle Angaben nachträglich geändert und weitere ergänzt werden:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/fa839caa-1c80-4036-bbf7-0032a416fc68" />


| Bereich | Was einstellen | Bei uns |
|---|---|---|
| **Assignees** | Zuständige Person(en) | *(ergänzen)* |
| **Labels** | Label(s) | *(ergänzen)* |
| **Type** | Issue type | *(ergänzen)* |
| **Fields → Priority / Effort** | Priorität und Aufwand | *(ergänzen)* |
| **Projects → Studienplaner Team1 → Status** | Spalte auf dem Board (Backlog, Sprint Backlog, In progress, …) | *(ergänzen)* |
| **Projects → Gewichtung** | Gewichtung des Issues | *(ergänzen)* |
| **Projects → Estimate** | Schätzung als Zahl | *(ergänzen)* |
| **Projects → Sprint** | Sprint, in dem das Issue bearbeitet wird | *(ergänzen)* |
| **Milestone** | Review, zu dem das Issue gehört | *(ergänzen)* |
| **Relationships → Parent issue** | Übergeordnetes Issue, z. B. das Epic zu einer User Story | *(ergänzen)* |
| **Relationships → Relates to** | Verwandte Issues | *(ergänzen)* |
| **Development** | Über **Create a branch** direkt einen Branch zum Issue anlegen oder einen Pull Request verlinken | *(ergänzen)* |

Unter der Beschreibung gibt es außerdem den Button **Create sub-issue**, mit dem untergeordnete Issues angelegt werden können (z. B. User Stories zu einem Epic oder Tasks zu einer User Story).

Im Verlauf unter der Beschreibung wird jede Änderung am Issue protokolliert.

---

## Checkliste zum Abhaken

- [ ] Richtiges Repository gewählt
- [ ] Aussagekräftiger Titel
- [ ] Ausführliche Beschreibung
- [ ] Assignee gesetzt
- [ ] Label gesetzt
- [ ] Issue type gesetzt
- [ ] Priority und Effort gesetzt
- [ ] Milestone gesetzt
- [ ] Status, Gewichtung, Estimate und Sprint im Projekt gesetzt
- [ ] Parent issue verknüpft (falls vorhanden)
