# nwymat.github.io

Persönliche Website, erzeugt mit [Hugo](https://gohugo.io) und dem Theme
[Systemone](https://github.com/zetxek/systemone) – editorialer Neubrutalismus
mit handgeschriebenem CSS, ohne Build-Schritt und ohne Webfonts.

## Voraussetzungen

- Hugo ≥ 0.146.0 (laut `theme.toml` des Themes; die Extended Edition ist nicht
  nötig, da Systemone kein Sass verwendet)
- **Kein Go nötig**: Systemone ist als klassisches Theme über ein Git-Submodule
  eingebunden, nicht als Hugo Module.

## Lokal entwickeln

```bash
hugo server
```

Die Site läuft dann unter <http://localhost:1313/> und baut bei Änderungen
automatisch neu.

## Neue Beiträge anlegen

```bash
hugo new content content/posts/mein-beitrag.md
```

Das Theme bringt einen eigenen Archetypen mit (`themes/systemone/archetypes/default.md`);
neue Beiträge sind damit standardmäßig Entwürfe (`draft: true`).

## Projektstruktur

```
├── config/_default/
│   ├── hugo.toml      # Site-Konfiguration, theme = "systemone"
│   ├── params.toml    # Theme-Parameter (Home-Bereich, Beschreibung)
│   └── menus.toml     # Haupt- und Footer-Menü
├── content/
│   ├── _index.md      # Startseite
│   ├── about.md       # Einzelne Seite (/about/)
│   └── posts/         # Beiträge (/posts/)
├── themes/systemone   # Git-Submodule, gepinnt auf v0.1.1
└── .github/workflows/hugo.yaml  # Build & Deploy auf GitHub Pages
```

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
(`submodules: recursive`), damit das Theme auf dem Runner present ist.

**Einmaliger manueller Schritt:** Im Repository auf GitHub unter
**Settings → Pages → Source** die Option **„GitHub Actions"** auswählen
(nicht „Deploy from a branch").

Danach erscheinen Site unter <https://nwymat.github.io/>.
