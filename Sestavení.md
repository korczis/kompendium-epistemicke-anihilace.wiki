# Sestavení

```sh
git clone https://github.com/korczis/kompendium-epistemicke-anihilace.git
cd kompendium-epistemicke-anihilace
npm ci
npm run build      # CSS (Tailwind + Flowbite), pak zola build → public/
npm run dev        # zola serve na http://127.0.0.1:1111
npm run check      # migrace obsahu, aktuálnost referencí, interní odkazy
npm run graphics   # obálka, social card, banner (SVG → PNG, potřebuje rsvg-convert)
```

Potřeba: Node.js 22+, [Zola](https://www.getzola.org/) ve verzi z `.zola-version`, Python 3.

| Generovaný výstup | Generátor | Kontrola v CI |
|---|---|---|
| `content/references.md` | `scripts/build-references.py` | ano (`--check`) |
| převedený obsah | `scripts/migrate-content.py` | ano (`--check`) |
| `static/img/*.svg`, `*.png` | `scripts/render-graphics.py`, `scripts/render-graphics.sh` | ne |
| `static/img/rozpad*.gif` | `scripts/render-p5-gif.cjs` (p5.js, Playwright, ImageMagick) | ne |
| tato wiki | `scripts/build-wiki.py <klon-wiki>` | ne |
| linie v `archive/` | `scripts/import-lineage.sh` | ne |

Každý push do `main` spustí CI (konvenční commity, `majordomus doctor`, sestavení s interními
odkazy jako chybou), nasadí web na GitHub Pages a ověří, že produkce servíruje daný commit.

## Jak přispět

Opravy a prameny jsou vítány jako [issues](https://github.com/korczis/kompendium-epistemicke-anihilace/issues) nebo pull requesty. Zprávy commitů
dodržují Conventional Commits (`scripts/lint-commits.sh`). Vzhled webu vychází z design systému
Flowbite Pro.
