# PRME26 BA VL02 – Aufgabenkatalog Statistik I

Dieses Repository enthält Aufgaben und Bewertungsrubriken für die automatisierte
Klassifikation von Studierendenantworten mit einem lokalen LLM (Gemma 4).

## Struktur

```
├── katalog.json                  # Verzeichnis aller Aufgaben
├── aufgaben/
│   ├── varianz-quadrierung.json  # Beispielaufgabe
│   └── ...                       # Weitere Aufgaben
└── _vorlage.json                 # Template fuer neue Aufgaben
```

## Aufgabenformat

Jede Aufgabe ist eine JSON-Datei mit folgenden Feldern:

| Feld           | Beschreibung                                                    |
|----------------|-----------------------------------------------------------------|
| `id`           | Eindeutiger Bezeichner (kebab-case)                             |
| `titel`        | Kurztitel der Aufgabe                                           |
| `frage`        | Aufgabentext (LaTeX via `$...$` moeglich)                       |
| `regeln`       | Bewertungsregeln als Freitext                                   |
| `rubriken`     | Array mit Kategorien (je: `id`, `label`, `farbe`, `beschreibung`, `beispiel`) |
| `goldstandard` | Optional: Referenzantworten mit erwartetem Label zur Validierung |

## Neue Aufgabe hinzufuegen

1. `_vorlage.json` kopieren nach `aufgaben/mein-thema.json`
2. Felder ausfuellen
3. In `katalog.json` einen neuen Eintrag im `aufgaben`-Array ergaenzen
4. Commit und Push (oder Pull Request)

## Verwendung in der App

Die PWA / Shiny-App laedt den Katalog ueber die GitHub-Pages-URL:

```
https://kroehne.github.io/PRME26-BA-VL02-Content-Statistic01/katalog.json
```

Dazu muss GitHub Pages in den Repo-Settings aktiviert sein (Source: `main`, Ordner: `/ (root)`).

Alternativ funktioniert auch die Raw-URL:

```
https://raw.githubusercontent.com/kroehne/PRME26-BA-VL02-Content-Statistic01/main/katalog.json
```

## Lizenz

CC BY 4.0 – Frei verwendbar mit Namensnennung.
