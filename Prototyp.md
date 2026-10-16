> Stand: 13.10.2026 · verantwortlich: Anna

[**Figma-Prototyp**](https://www.figma.com/make/EcJZGKXVN7uphv08EV3CCt/Semester-Module-Planning-Website?p=f&t=lYnTMQMAaW2gvka5-0)
Grundlage: Paper Prototype vom 10.10.2026, besprochen am 11.10.2026

## Seiten der App
| Nr. | Seite | Zweck |
|---|---|---|
| 1 | Login | Anmelden mit E-Mail und Passwort |
| 2 | Registrierung | Neues Konto anlegen (Name, Semester, Rolle, E-Mail) |
| 3 | Home / Dashboard |  |
| 4 | Modulkatalog | Alle Module mit Kurzbeschreibung |
| 5 | Moduldetailansicht | Details zu einem Modul: Aufwand und Prüfung |
| 6 | Modulplanner | Modulplan pro Semester, Module per Drag-and-drop oder „+“ hinzufügen |
| 7 | Statistiken |  |
| 8 | Profil | Eigene Daten verwalten |


## Navigation
Login → Startseite · Login ↔ Registrierung · Startseite ↔ Modulübersicht → Mehr Info · Navbar → Profil

## Seitenstruktur

### Übersicht

```mermaid
flowchart TD
    R[Registrierung] --> H[Home / Dashboard]
    L[Login] --> H
    H --> MP[Modulplaner]
    H --> MK[Modulkatalog]
    H --> S[Statistiken]
    H --> P[Profil]
    MK --> MD[Moduldetailansicht]

    classDef einstieg fill:#f3f7ff,stroke:#7eb3f7,color:#000
    classDef bereich fill:#f4faf0,stroke:#8ccf55,color:#000
    class R,L,H einstieg
    class MP,MK,S,P,MD bereich
```

### Detailstruktur

```
FIW Modulplaner
│
├── Authentifizierung
│   ├── Login
│   │   ├── Hochschul-E-Mail
│   │   ├── Passwort
│   │   ├── Eingeloggt bleiben
│   │   └── Passwort vergessen? [ohne eigene Zielseite]
│   │
│   └── Registrierung
│       ├── Vor- und Nachname
│       ├── Hochschul-E-Mail
│       └── Passwort
│
└── Angemeldeter Bereich
    │
    ├── Übersicht / Dashboard
    │   ├── Leistungskennzahlen
    │   │   ├── Notendurchschnitt
    │   │   ├── ECTS-Punkte
    │   │   └── Abgeschlossene Module
    │   ├── Wichtige Termine
    │   └── Aktuelles Semester
    │
    ├── Modulplaner
    │   ├── Wintersemester 2024/25
    │   ├── Sommersemester 2025
    │   ├── Wintersemester 2025/26
    │   ├── Modulkatalog
    │   ├── Module per Drag-and-drop einplanen
    │   └── Modul über Auswahldialog hinzufügen
    │
    ├── Alle Module
    │   ├── Modulsuche
    │   ├── Filter
    │   │   ├── Alle
    │   │   ├── Pflicht
    │   │   ├── Wahlpflicht
    │   │   └── Vertiefung
    │   └── Moduldetail
    │       ├── Modulbeschreibung
    │       ├── ECTS und Wochenstunden
    │       ├── Angebot und Prüfungsform
    │       ├── Modulinhalte und Lernziele
    │       ├── Lehrveranstaltungen
    │       ├── Modulverantwortung
    │       ├── Voraussetzungen
    │       └── Im Modulplaner einplanen
    │
    ├── Studienstatistiken
    │   ├── ECTS-Gesamtstand
    │   ├── Notendurchschnitt
    │   ├── Erfolgsquote
    │   ├── Regelstudienzeit
    │   ├── Notenverlauf
    │   ├── Notenverteilung
    │   └── Studienmeilensteine
    │
    └── Mein Profil
        ├── Profilübersicht
        ├── Persönliche Informationen
        ├── Passwort und Sicherheit
        ├── Benachrichtigungseinstellungen
        └── Abmelden
```
## Screenshots

<img width="49%" alt="image" src="https://github.com/user-attachments/assets/e2a8d82e-6a1d-4044-98f7-ebbab3553c06" />
<img width="49%" alt="image" src="https://github.com/user-attachments/assets/93198757-c9b4-49a6-b511-87e8283d5b15" />

<img width="49%" alt="image" src="https://github.com/user-attachments/assets/e5ee8c6f-535e-4310-9455-e1731076a296" />
<img width="49%" alt="image" src="https://github.com/user-attachments/assets/5ff50592-d4dd-43ed-a412-b08f26425b52" />

<img width="49%" alt="image" src="https://github.com/user-attachments/assets/d76c00c8-071b-433d-829b-2c047ee8d442" />
<img width="49%" alt="image" src="https://github.com/user-attachments/assets/57c0d1d8-0f96-466d-8bb5-076df760ec48" />

<img width="49%" alt="image" src="https://github.com/user-attachments/assets/026a1176-490f-4000-9eb7-ebada573b4ea" />
<img width="49%" alt="image" src="https://github.com/user-attachments/assets/2f3f4736-1cc8-4306-8adc-f8cbab65939a" />

<img width="49%" alt="image" src="https://github.com/user-attachments/assets/4f95000b-31df-4b69-9443-0dfff7947702" />
<img width="49%" alt="image" src="https://github.com/user-attachments/assets/7980303c-e8e0-4651-a96d-b31839e41ac3" />

## Offene Fragen
- Brauchen Lehrende eine eigene Registrierung? → Nein, laut Herrn Freiheit als Rolle vorbereitet (siehe [[Entscheidungen]])
- …

> Design zählt im Review kaum, deshalb bleibt der Prototyp bewusst einfach.