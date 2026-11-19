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
index.html          Startseite: Seitenleiste mit Fachregister + Suche
404.html            Fehlerseite
favicon.svg         Wortmarke
logo-bfsu.jpg       Schullogo (zugeschnitten, 640 px)
netlify.toml        Deploy-Konfiguration (publish = Repo-Root, kein Build)
summaries/<fach>/   Eigenständige HTML-Zusammenfassungen
```

Kein Framework, keine Abhängigkeiten, kein Build. Reines HTML/CSS/JS.

Die Startseite besteht aus einer festen Seitenleiste (Schullogo, Wortmarke,
Fachregister) und einer Hauptspalte mit Suchfeld und einem Abschnitt pro Fach.
Auf schmalen Bildschirmen wird die Leiste zur Kopfzeile mit horizontal
scrollbarer Fachreihe.

## Neue Zusammenfassung hinzufügen

Die Seiten entstehen mit dem Claude-Code-Skill `/studyhub-summary`, aufgerufen im
Ordner mit dem Prüfungsmaterial. Das Skill legt die Seite unter
`summaries/<fach>/<name>.html` ab und trägt den Link in `index.html` ein.

Von Hand ist es genau eine Zeile in der `<ul class="eintraege">` des passenden
`<section class="fach">`:

```html
<li><a href="./summaries/frw/buchungssaetze.html" target="_blank" rel="noopener">Buchungssätze</a></li>
```

Mehr nicht. Das Skript der Startseite baut beim Laden das Fachregister in der
Seitenleiste, zählt die Einträge je Fach, setzt und entfernt den Hinweis
„Noch nichts hier." und versorgt die Suche. Zähler und Registereinträge
deshalb nie von Hand ins HTML schreiben – sie werden beim Laden überschrieben.

Dateinamen: Kleinbuchstaben, `snake_case`, ASCII (Umlaute umschreiben –
`pruefung`, `loesung`), Endung `.html`.

## Design

Farbpalette (Dopely Palette 04):

| Token | Hex | Verwendung |
|---|---|---|
| Dusk Purple | `#120A2A` | Fuss des Leisten-Verlaufs, Theme-Color |
| Deep Violet | `#4C1D95` | Fachüberschriften und ihre Trennlinie |
| Bright Purple | `#7C3AED` | Fokus, Hover-Marker |
| Lavender Glow | `#C4B5FD` | Text und Zähler in der Seitenleiste |
| Violet White | `#F5F3FF` | Seitenhintergrund |

Schrift: **Bricolage Grotesque** für Überschriften, **Public Sans** für den
Rest, beide über Google Fonts.

Auf der Startseite erscheint bewusst keine Fachsprache – keine Dateipfade,
Endungen, Klassennamen oder Befehle. Die Seite ist für Lernende, nicht für
Entwickler.

## Lokale Vorschau

```bash
python3 -m http.server 8000
```

## Deployment

Netlify deployt `main` automatisch. Publish-Verzeichnis ist das Repo-Root,
es gibt keinen Build-Befehl.
