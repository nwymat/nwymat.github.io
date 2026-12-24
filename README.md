# nwymat.github.io

Persönliche Website unter **<https://wymann.eu/>**, erzeugt mit
[Hugo](https://gohugo.io) und dem Theme
[Systemone](https://github.com/zetxek/systemone) – editorialer Neubrutalismus
mit handgeschriebenem CSS, ohne Build-Schritt und ohne Webfonts.

## Voraussetzungen

- Hugo ≥ 0.146.0 (laut `theme.toml` des Themes; die Extended Edition ist nicht
  nötig, da Systemone kein Sass verwendet)
- **Kein Go nötig**: Systemone ist als klassisches Theme über ein Git-Submodule
  eingebunden, nicht als Hugo Module.

## Lokal entwickeln

```bash
hugo server -D
```

Die Site läuft dann unter <http://localhost:1313/> und baut bei Änderungen
automatisch neu (Live-Reload). `-D` zieht auch Entwürfe (`draft: true`) mit.

Wer nur den gebauten Stand ansehen will, kann stattdessen einen statischen
Mini-Server auf `public/` starten (nach einem Build mit `hugo --minify`):

```bash
python3 -m http.server 8000 -d public
```

Dann unter <http://localhost:8000/>. **Nicht beides gleichzeitig** – Server und
manuelle Builds schreiben beide nach `public/` und überschreiben sich sonst
gegenseitig. HTML-Dateien direkt per Doppelklick zu öffnen funktioniert nicht
(absolute Pfade wie `/css/…` zeigen dann ins Leere).

## Neue Beiträge anlegen

```bash
hugo new content posts/mein-beitrag.md
```

Der Pfad ist relativ zum Ordner `content/`. Das Theme bringt einen eigenen
Archetypen mit (`themes/systemone/archetypes/default.md`); neue Beiträge sind
damit standardmäßig Entwürfe (`draft: true`).

## Die Titel auf der Startseite

Die Startseite zeigt mehrere Titel-Ebenen, die aus verschiedenen Dateien
stammen:

| Element | Wo konfiguriert | Zweck |
|---|---|---|
| „00 / Index" (kleines Label über dem Titel) | Theme-Template `home.html` (i18n `homeEyebrow`) | Dekorative Abschnitts-Nummerierung des Themes |
| Großer Titel (Hero-Headline) | `config/_default/params.toml` → `[home] headline` | Die große Display-Type auf der Startseite; `highlight` markiert ein Wort davon mit `<mark>` |
| Site-Titel im Header / Browser-Tab | `config/_default/hugo.toml` → `title` | Branding, `<title>`-Suffix, RSS; dient als Fallback, wenn `[home] headline` fehlt |
| Titel der Startseite | `content/_index.md` → `title` | `<title>` der Startseite |

## Projektstruktur

```
├── config/_default/
│   ├── hugo.toml      # Site-Konfiguration, theme = "systemone"
│   ├── params.toml    # Theme-Parameter (Home-Hero, Buttons, Beschreibung)
│   └── menus.toml     # Haupt- und Footer-Menü
├── content/
│   ├── _index.md      # Startseite
│   ├── about.md       # /about/ – „Über mich"
│   ├── antilibrary.md # /antilibrary/ – Antilibrary (permanent)
│   ├── rwri.md        # /rwri/ – Kursnotizen (Platzhalter)
│   ├── politik/       # /politik/ – Übersicht + fixe Seiten
│   │   ├── _index.md  # Titel/Beschreibung der Übersichtsseite
│   │   └── grundsaetze.md
│   ├── technik/       # /technik/ – Übersicht + fixe Seiten
│   │   ├── _index.md
│   │   └── beispiel.md
│   ├── categories/    # Titel/Beschreibung pro Kategorie
│   └── posts/         # /posts/ – datierte Beiträge
├── static/CNAME       # Eigene Domain (wymann.eu) für GitHub Pages
├── themes/systemone   # Git-Submodule, gepinnt auf v0.1.1
└── .github/workflows/hugo.yaml  # Build & Deploy auf GitHub Pages
```

## Neue Seiten anlegen

- **Fixe Seite (ohne Datum):** Datei direkt in `content/` legen, z. B.
  `content/antilibrary.md` → `/antilibrary/`. Oder in einen Themen-Ordner:
  `content/politik/piraten.md` → `/politik/piraten/`.
- **Neue Seite in einem vorhandenen Ordner:** einfach eine `.md`-Datei in
  `content/politik/` oder `content/technik/` legen – sie erscheint automatisch
  auf der jeweiligen Übersichtsseite.
- **Datierter Beitrag:** Datei in `content/posts/` mit `date:` im Front Matter.
  Kategorien/Tags ebenfalls ins Front Matter (`categories: ["geschaefte"]`).
- **Menü-Eintrag:** in `config/_default/menus.toml` unter `[[main]]` (Header)
  oder `[[footer]]` (Footer) ergänzen – Menüs entstehen **nicht** automatisch.
- **Hero-Buttons:** in `config/_default/params.toml` unter `[home]` →
  `[[home.actions]]` (max. 2 werden angezeigt).
- **Übersichtsseite eines Ordners:** Titel und Beschreibung stehen im
  `_index.md` des Ordners; Fließtext rendert das Theme dort nicht.
- **Bilder:** Datei nach `static/images/` legen und im Markdown referenzieren:
  `![Alt-Text](/images/bild.jpg)`. Bilder selbst verkleinern/komprimieren –
  das Theme hat noch keine Bild-Pipeline.

## Theme aktualisieren

Systemone liegt als Submodule unter `themes/systemone` und ist auf das
Release-Tag `v0.1.1` gepinnt. Für ein Update:

```bash
cd themes/systemone
git fetch --tags
git checkout v0.1.2   # bzw. ein neueres Tag oder "main"
cd ../..
git add themes/systemone
git commit -m "Systemone-Theme aktualisieren"
```

Die verfügbare Params-API (Farben, Appearance, Features) ist in der
[Theme-README](https://github.com/zetxek/systemone#params-api) dokumentiert.

## Deployment auf GitHub Pages

`.github/workflows/hugo.yaml` baut die Site bei jedem Push auf `main` mit Hugo
und deployt sie über GitHub Actions. Dabei werden Submodules mit ausgecheckt
(`submodules: recursive`), damit das Theme auf dem Runner vorhanden ist.
Die Base-URL kommt aus `config/_default/hugo.toml` (`https://wymann.eu/`).

**Einmaliger manueller Schritt 1 – GitHub:** Im Repository unter
**Settings → Pages → Source** die Option **„GitHub Actions"** auswählen
(nicht „Deploy from a branch").

**Einmaliger manueller Schritt 2 – DNS beim Domain-Anbieter:** Die Domain
`wymann.eu` ist über `static/CNAME` hinterlegt (wird beim Build nach
`public/` kopiert und mit deployt). Damit sie auf GitHub zeigt:

- **Apex-Domain `wymann.eu`:** ALIAS/ANAME-Eintrag auf `nwymat.github.io` -
  oder A-Records auf die GitHub-IPs `185.199.108.153`, `185.199.109.153`,
  `185.199.110.153`, `185.199.111.153`
- **Optional `www.wymann.eu`:** CNAME-Eintrag auf `nwymat.github.io`

Danach erscheint die Site unter <https://wymann.eu/>.
