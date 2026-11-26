> Stand: 26.11.2026 · Ergebnis der Recherche „Best Practice für einheitlichen Code“ (To-do aus [[19.11.26 Großes Donnerstagtreffen]])

## Das Problem
Wir haben alle eigene Gewohnheiten bei Klammern, Einrückung, Leerzeilen und Leerzeichen. Dadurch sind Pull Requests voller Änderungen, die nur die Formatierung betreffen, und das Review wird unübersichtlich.

## Was ist Best Practice?
| Ansatz | Was es macht | Aufwand | Empfehlung |
|---|---|---|---|
| **`.editorconfig`** | Eine Datei im Repo legt Einrückung, Zeilenende, Zeichensatz usw. fest. IntelliJ und VS Code lesen sie **automatisch**, ohne Plugin. | sehr gering | ✅ **jetzt, in beiden Repos** |
| **IntelliJ „Actions on Save“** | Formatiert die Datei und räumt Imports beim Speichern automatisch auf. | einmal einstellen | ✅ **jetzt, bei allen** |
| **Prettier** (Frontend) | Formatiert TypeScript, HTML und CSS automatisch. | gering | ✅ fürs Frontend (eigene To-do) |
| **Spotless / google-java-format** (Backend) | Maven-Plugin, das den Java-Code nach festen Regeln formatiert und im Build prüft. | mittel | ⏳ optional später |

**Unsere Entscheidung (Vorschlag):** `.editorconfig` in **beiden Repos** und bei allen „Actions on Save“ in IntelliJ einschalten. Das reicht für ein Studienprojekt und braucht kein zusätzliches Tool.

## Unsere Regeln
| Regel | Wert |
|---|---|
| Zeichensatz | UTF-8 |
| Zeilenende | LF (auch unter Windows) |
| Einrückung Java | 4 Leerzeichen, keine Tabs |
| Einrückung TypeScript, HTML, CSS, JSON, YAML | 2 Leerzeichen |
| Maximale Zeilenlänge | 120 Zeichen |
| Leerzeichen am Zeilenende | werden entfernt |
| Letzte Zeile der Datei | endet mit einem Zeilenumbruch |

Dazu gelten unsere Code-Vereinbarungen:
- **Alles auf Englisch** benennen, Begriffe aus dem [[Glossar]] verwenden
- **Klassen** in PascalCase (`ModuleController`), **Variablen und Methoden** in camelCase (`findAllModules`), **Konstanten** in UPPER_SNAKE_CASE
- **Tabellen** in der Datenbank im Plural (`modules`, `semesters`)
- Code, der sich noch ändert, bekommt einen `// TODO:`-Kommentar. Ist er erledigt, wird der Kommentar entfernt.

## Einrichtung (einmalig)

### 1. `.editorconfig` ins Repo legen
Die Datei kommt in den **Wurzelordner** des backend- **und** des frontend-Repos (neben `pom.xml` bzw. `package.json`):

```ini
root = true

[*]
charset = utf-8
end_of_line = lf
insert_final_newline = true
trim_trailing_whitespace = true
indent_style = space
indent_size = 4
max_line_length = 120

[*.{ts,js,json,html,css,scss}]
indent_size = 2

[*.{yml,yaml}]
indent_size = 2

[*.md]
trim_trailing_whitespace = false
```

### 2. IntelliJ einstellen (jede für sich)
1. **File → Settings → Editor → Code Style:** Haken bei **„Enable EditorConfig support“** (ist meist schon gesetzt)
2. **File → Settings → Tools → Actions on Save:** Haken bei
   - **Reformat code**
   - **Optimize imports**
3. Zum manuellen Formatieren: **Strg + Alt + L** (Datei) bzw. Rechtsklick auf Ordner → **Reformat Code**

### 3. VS Code (falls genutzt)
Extension **„EditorConfig for VS Code“** installieren. Für das Frontend zusätzlich Prettier, siehe Frontend-Checkliste.

## Wichtig beim ersten Mal
Die erste Formatierung ändert viele Zeilen auf einmal. Damit das nicht in fachliche PRs rutscht:
- **Eine Person** formatiert das ganze Repo einmal in einem eigenen Branch (z. B. `chore/format-code`) und stellt dafür einen eigenen PR.
- Erst danach formatieren alle nur noch ihre eigenen Dateien.

---
Siehe auch: [[Best Practices im Code]] · [[Glossar]] · [[Code-Review Workflow]]