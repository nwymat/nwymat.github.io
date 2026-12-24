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
│   ├── params.toml    # Theme-Parameter (Home-Hero, Beschreibung)
│   └── menus.toml     # Haupt- und Footer-Menü
├── content/
│   ├── _index.md      # Startseite
│   ├── about.md       # Einzelne Seite (/about/)
│   └── posts/         # Beiträge (/posts/)
├── static/CNAME       # Eigene Domain (wymann.eu) für GitHub Pages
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
(`submodules: recursive`), damit das Theme auf dem Runner vorhanden ist.
Die Base-URL kommt aus `config/_default/hugo.toml` (`https://wymann.eu/`).

**Einmaliger manueller Schritt 1 – GitHub:** Im Repository unter
**Settings → Pages → Source** die Option **„GitHub Actions"** auswählen
(nicht „Deploy from a branch").

**Einmaliger manueller Schritt 2 – DNS beim Domain-Anbieter:** Die Domain
`wymann.eu` ist über `static/CNAME` hinterlegt (wird beim Build nach
`public/` kopiert und mit deployt). Damit sie auf GitHub Pages zeigt:

- **Apex-Domain `wymann.eu`:** ALIAS/ANAME-Eintrag auf `nwymat.github.io` -
  oder A-Records auf die GitHub-IPs `185.199.108.153`, `185.199.109.153`,
  `185.199.110.153`, `185.199.111.153`
- **Optional `www.wymann.eu`:** CNAME-Eintrag auf `nwymat.github.io`

Danach erscheint die Site unter <https://wymann.eu/>.
