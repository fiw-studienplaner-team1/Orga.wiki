> Stand: 16.10.2026 · verantwortlich: Lucija


Wie unser Wiki aufgebaut ist und wie man Seiten schreibt, verlinkt und formatiert. Alle Vorlagen kannst du direkt kopieren.

---

## Aufbau

Das GitHub-Wiki kennt keine Unterseiten. Alle Seiten liegen auf einer Ebene, die Struktur entsteht nur über die **Sidebar** rechts.

Die automatische Liste „Pages“ ist alphabetisch sortiert. Zum Navigieren nutzen wir deshalb die Sidebar.

---

## Neue Seite anlegen

1. Oben rechts auf **New Page** klicken
2. Titel nach unseren Konventionen vergeben (siehe unten)
3. Bei Sprint- oder Meeting-Seiten den Inhalt aus der passenden Vorlage kopieren ([Sprint](https://github.com/fiw-studienplaner-team1/Orga/wiki/Vorlage-%E2%80%93-Sprint), [Protokoll](https://github.com/fiw-studienplaner-team1/Orga/wiki/Vorlage-%E2%80%93-Agenda-&-Protokoll))
4. Speichern
5. **Die Seite in die Sidebar eintragen**, sonst findet sie niemand

### In die Sidebar eintragen
1. In der Sidebar rechts auf den Stift oben rechts klicken
2. Die neue Seite an der passenden Stelle einfügen:
```markdown
- [[Name der Seite]]
```
3. Unterpunkte mit **zwei Leerzeichen** einrücken:
```markdown
- [[Sprint 2]]
  - [[Name der Meeting-Seite]]
```

### Namenskonventionen
| Seitenart | Format | Beispiel |
|---|---|---|
| Sprint | `Sprint <nr>` | `Sprint 2` |
| Meeting / Protokoll | KONVENTION EINTRAGEN | |
| Vorlage | `Vorlage – <Name>` | `Vorlage – Sprint` |
| Persönliche Seite | `Notizen – <Name>` | `Notizen – Anna` |

### Kopfzeile
Jede Seite, auf der Regeln oder Ergebnisse stehen, beginnt mit:
```markdown
> Stand: TT.MM.JJJJ · verantwortlich: NAME
```
Bei Beschlüssen zusätzlich `· beschlossen am TT.MM.JJJJ`.

---

## Links

### Andere Wiki-Seite
```markdown
[[Git-Workflow]]
```

### Andere Wiki-Seite mit eigenem Text
Vor dem Strich steht der angezeigte Text, dahinter der Seitenname:
```markdown
[[hier klicken|Git-Workflow]]
```

### Externe Seite
```markdown
[Miro-Board](https://miro.com/...)
```

### Issue auf dem Board
`#15` wird im Wiki nicht automatisch verlinkt, deshalb immer die volle URL:
```markdown
[US 1](https://github.com/ORG/backend/issues/15)
```

### Sonderfall: Bindestrich im Seitennamen
Ein Bindestrich im Seitentitel wird von GitHub als Sonderzeichen `‐` gespeichert. Ein normaler `-` im Link funktioniert dann nicht. Am sichersten kopierst du den Namen direkt aus der Pages-Liste oder vom Seitentitel.

---

## Markdown

### Überschriften
```markdown
# Seitentitel
## Abschnitt
### Unterabschnitt
```

### Text
```markdown
**fett**
*kursiv*
`Code im Text`
~~durchgestrichen~~
```

### Zeilenumbruch
Ein einfacher Zeilenumbruch wird ignoriert. Für einen echten Umbruch:
```markdown
Erste Zeile<br>
Zweite Zeile
```
Eine Leerzeile dazwischen macht einen neuen Absatz.

### Listen
```markdown
- Punkt
- Punkt
  - Unterpunkt (zwei Leerzeichen eingerückt)

1. Erstens
2. Zweitens
```

### Checkliste
```markdown
- [ ] offen
- [x] erledigt
```

### Tabelle
```markdown
| Spalte 1 | Spalte 2 |
|---|---|
| Inhalt | Inhalt |
```

### Zitat
```markdown
> Das ist ein Zitat.
```

### Hinweis-Box
```markdown
> [!NOTE]
> Wichtiger Hinweis.<br>
> Zweite Zeile.
```
Statt `NOTE` geht auch `TIP`, `IMPORTANT`, `WARNING` oder `CAUTION`.

### Code-Block
~~~markdown
```java
public class Example {
}
```
~~~

### Trennlinie
```markdown
---
```

---

## Bilder

1. Cursor in eine **leere Zeile** setzen
2. Bild per Drag & Drop ins Textfeld ziehen oder mit `Cmd/Strg + V` einfügen
3. Warten, bis aus `Uploading…` eine URL geworden ist, erst dann speichern

### Bild kleiner und zentriert
Aus dem, was GitHub einfügt, **nur die URL** in `src` kopieren:
```html
<p align="center"><img width="600" alt="Beschreibung" src="https://github.com/user-attachments/assets/..." /></p>
```
`height` weglassen, dann bleibt das Seitenverhältnis erhalten.

---

## HTML

GitHub erlaubt einige HTML-Tags. CSS (`style`) und JavaScript werden herausgefiltert,