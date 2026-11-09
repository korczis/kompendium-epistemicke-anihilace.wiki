# Building

```sh
git clone https://github.com/korczis/kompendium-epistemicke-anihilace.git
cd kompendium-epistemicke-anihilace
npm ci
npm run build      # Tailwind + Flowbite CSS, then zola build -> public/
npm run dev        # zola serve on http://127.0.0.1:1111
npm run check      # migration idempotent, references current, internal links resolve
npm run graphics   # re-render static/img (needs rsvg-convert)
```

Requires Node.js 22+, [Zola](https://www.getzola.org/) at the version in `.zola-version`, and
Python 3.

| Generated file | Generator | Checked in CI |
|---|---|---|
| `content/references.md` | `scripts/build-references.py` | yes (`--check`) |
| migrated content | `scripts/migrate-content.py` | yes (`--check`) |
| `static/img/*` | `scripts/render-graphics.py`, `scripts/render-graphics.sh` | no |
| this wiki | `scripts/build-wiki.py <wiki-checkout>` | no |

Every push to `main` runs CI (conventional commits, `majordomus doctor`, build with internal
links as errors), deploys to GitHub Pages and verifies that production serves the commit.

## Contributing

Corrections and sources are welcome as [issues](https://github.com/korczis/kompendium-epistemicke-anihilace/issues) or pull requests. Commit
subjects follow Conventional Commits (`scripts/lint-commits.sh`). The site's UI follows the
owner's Flowbite Pro design system.
