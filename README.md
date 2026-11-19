# LernHub

Lernplattform für die KV-Ausbildung an der **BFSU**. Sammelt Zusammenfassungen und
Prüfungsvorbereitungen als eigenständige HTML-Seiten, übersichtlich pro Fach.

Schwesterprojekt von [StudyHub](https://studyhub-bmsw.netlify.app/) – gleiche Idee,
abgespeckt: keine PDF-Verwaltung, kein Upload, kein Build-Schritt.

## Fächer

| Fach | Ordner |
|---|---|
| Deutsch | `summaries/deutsch/` |
| Französisch | `summaries/franzoesisch/` |
| English | `summaries/english/` |
| W&R – Wirtschaft & Recht | `summaries/wirtschaft-recht/` |
| FRW – Finanz- & Rechnungswesen | `summaries/frw/` |
| Mathe | `summaries/mathe/` |
| G&P – Geschichte & Politik | `summaries/geschichte-politik/` |
| TdA | `summaries/tda/` |

## Projektstruktur

```
index.html          Startseite: Fächerübersicht + Live-Suche
favicon.svg         Wortmarke
netlify.toml        Deploy-Konfiguration (publish = Repo-Root, kein Build)
summaries/<fach>/   Eigenständige HTML-Zusammenfassungen
```

Kein Framework, keine Abhängigkeiten, kein Build. Reines HTML/CSS/JS.

## Neue Zusammenfassung hinzufügen

Die Seiten entstehen mit dem Claude-Code-Skill `/studyhub-summary`, aufgerufen im
Ordner mit dem Prüfungsmaterial. Das Skill legt die Seite unter
`summaries/<fach>/<name>.html` ab und trägt den Link in `index.html` ein.

Von Hand geht es genauso – Link in die `.link-list` der passenden `.subject-card`:

```html
<li><a href="./summaries/frw/buchungssaetze.html" target="_blank" rel="noopener">Buchungssätze</a></li>
```

Die Live-Suche braucht keinen separaten Index: sie liest ihre Einträge beim Laden
aus dem DOM. Der Platzhalter „Noch keine Zusammenfassungen" verschwindet
automatisch, sobald eine Karte einen Link enthält.

Dateinamen: Kleinbuchstaben, `snake_case`, ASCII (Umlaute umschreiben –
`pruefung`, `loesung`), Endung `.html`.

## Design

Farbpalette (Dopely Palette 04):

| Token | Hex | Verwendung |
|---|---|---|
| Dusk Purple | `#120A2A` | Hero-Grund, Theme-Color |
| Deep Violet | `#4C1D95` | Überschriften, Wortmarke |
| Bright Purple | `#7C3AED` | Akzent, Buttons, Links |
| Lavender Glow | `#C4B5FD` | Hero-Highlights, Netz-Knoten |
| Violet White | `#F5F3FF` | Seitenhintergrund |

## Lokale Vorschau

```bash
python3 -m http.server 8000
```

## Deployment

Netlify deployt `main` automatisch. Publish-Verzeichnis ist das Repo-Root,
es gibt keinen Build-Befehl.
