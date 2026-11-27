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
index.html          Startseite: Fächerkarten + Suche
404.html            Fehlerseite
favicon.svg         Wortmarke
logo-bfsu.jpg       Schullogo (zugeschnitten, 640 px)
netlify.toml        Deploy-Konfiguration (publish = Repo-Root, kein Build)
summaries/<fach>/   Eigenständige HTML-Zusammenfassungen
```

Kein Framework, keine Abhängigkeiten, kein Build. Reines HTML/CSS/JS.

Die Startseite ist lila (Begrüssung, Suchfeld) und zeigt pro Fach eine Karte in
der Farbe des Fachs. Jede Zusammenfassung übernimmt die Farbe ihres Fachs
(Akzente, Kopfbereich, Hervorhebungen); Warn-/Fehler-/OK-Farben bleiben fest.

| Fach | Farbe | Hauptton | Hell | Dunkel |
|---|---|---|---|---|
| Deutsch | Pink | `#db2777` | `#fce7f3` | `#9d174d` |
| Französisch | Cyan | `#0891b2` | `#cffafe` | `#155e75` |
| English | Rot | `#dc2626` | `#fee2e2` | `#991b1b` |
| W&R | Türkis | `#0d9488` | `#ccfbf1` | `#115e59` |
| FRW | Blau | `#2563eb` | `#dbeafe` | `#1e40af` |
| Mathe | Orange | `#ea580c` | `#ffedd5` | `#9a3412` |
| G&P | Gelb | `#ca8a04` | `#fef9c3` | `#854d0e` |
| TdA | Limette | `#65a30d` | `#ecfccb` | `#3f6212` |

Neue Seiten: die Lila-Variablen (`--bright`, `--deep`, `--lavender`, `--paper`,
`--dusk`, `--rule`) im `:root` durch die Töne des Fachs ersetzen.

## Mobile first (Pflicht für alle Seiten)

Alle Seiten werden **zuerst fürs Handy** gebaut und erst danach für grosse
Bildschirme erweitert. Das gilt für die Startseite und jede Zusammenfassung.

- Die Basis-CSS gilt für das Handy (ab 320 px). Anpassungen für grössere Bildschirme
  kommen ausschliesslich über `@media (min-width: …)`, **nie** über `max-width`.
- **Hamburger-Menü auf dem Handy, überall.** Jede Seite hat oben eine feste
  Kopfzeile mit einer 44-px-Menütaste (`#menu-btn`, `aria-expanded`,
  `aria-controls`). Sie öffnet die Navigation als Vollbild-Menü. Das Menü schliesst
  per Tippen auf einen Link, per Escape und beim Wechsel auf Desktop; solange es
  offen ist, scrollt die Seite dahinter nicht. Zusammenfassungen: Menü = Seitenverzeichnis,
  ab 981 px stattdessen die feste Seitenleiste. Startseite: Menü = Sprungliste der Fächer,
  ab 521 px stattdessen das Kartenraster ohne Menütaste.
- Anker-Ziele brauchen `scroll-margin-top` (≈ 80 px), damit die feste Kopfzeile sie
  nicht verdeckt.
- Keine festen Breiten, die auf 320 px überlaufen. Breite Tabellen stehen in einem
  `.tw`-Wrapper mit `overflow-x: auto`. Raster mit `auto-fit/minmax`.
- Tippflächen mindestens ca. 40 px hoch (Navigations-Chips, `summary`, Links).
- Eingabefelder mindestens 16 px Schrift (sonst zoomt iOS hinein).
- Vor dem Abschluss prüfen: kein horizontales Scrollen der Seite bei 320 px und
  390 px, Navigation bedienbar, Tabellen scrollen nur innerhalb ihres Rahmens.

## Neue Zusammenfassung hinzufügen

Die Seiten entstehen mit dem Claude-Code-Skill `/studyhub-summary`, aufgerufen im
Ordner mit dem Prüfungsmaterial. Das Skill legt die Seite unter
`summaries/<fach>/<name>.html` ab und trägt den Link in `index.html` ein.

Von Hand ist es genau eine Zeile in der `<ul class="eintraege">` des passenden
`<section class="fach">`:

```html
<li><a href="./summaries/frw/buchungssaetze.html" target="_blank" rel="noopener">Buchungssätze</a></li>
```

Mehr nicht. Das Skript der Startseite zählt die Einträge je Fach, setzt und
entfernt den Hinweis „Noch keine Zusammenfassungen." und versorgt die Suche.
Zähler deshalb nie von Hand ins HTML schreiben – sie werden beim Laden gesetzt.
Neue Seiten müssen die Regeln zu „Mobile first" oben erfüllen.

Dateinamen: Kleinbuchstaben, `snake_case`, ASCII (Umlaute umschreiben –
`pruefung`, `loesung`), Endung `.html`.

## Design

Farbpalette (Dopely Palette 04):

| Token | Hex | Verwendung |
|---|---|---|
| Dusk Purple | `#120A2A` | Dunkle Flächen |
| Deep Violet | `#4C1D95` | Fachüberschriften und ihre Trennlinie |
| Bright Purple | `#7C3AED` | Akzent, Fokus, Theme-Color |
| Lavender Glow | `#C4B5FD` | Helle Akzentflächen |
| Violet White | `#F8F6FD` | Seitenhintergrund |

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
