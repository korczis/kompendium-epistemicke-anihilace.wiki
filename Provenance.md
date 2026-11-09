# Provenance

The Kompendium had no repository of its own until 2026-11-09. It was found in these places
and recovered into [`korczis/kompendium-epistemicke-anihilace`](https://github.com/korczis/kompendium-epistemicke-anihilace):

| Source | What it held | Where it is now |
|---|---|---|
| Prismatic Platform monorepo (private), `apps/prismatic_web/priv/content/kompendium/` | the full book, 2026 | `content/kompendium/`, with its commit history |
| Prismatic Platform, `docs/kompendium/` | the first structured version, 2025 | `archive/docs-kompendium/` |
| Prismatic Platform glossary and philosophy | the entries the book links to | `content/glossary/`, `content/philosophy/` |
| `prismatic-legacy` (private), `unsorted/kompendium`, `blog/content/kompendium`, `blog/content/anihilace` | early texts, indexes, dictionaries, 2025 | `archive/legacy-2025/` |
| Three secret gists, including "Epistemická a kognitivní anihilace: kompletní taxonomie" | contents, indexes, dictionary, 2025 | `archive/gists/` |
| [prismatic-promo](https://prismatic-reality-com.github.io/prismatic-promo/kompendium/) | the platform-era rendered site | still online; links to platform pages outside the book point there |

## How it was recovered

1. `git filter-repo` extracted every commit that touched the book from the monorepo, so the
   history from 2025-09-30 keeps its original authorship and dates.
2. One migration commit made the book stand alone on Zola 0.23: shortcodes became Tera
   components, links outside the book point at the platform's public site, links to the private
   monorepo point at this repository, and e-mail addresses became links to Issues
   (`scripts/migrate-content.py`, idempotent, checked in CI).
3. Before publication the imported history was rewritten once with
   `git filter-repo --replace-text` to remove e-mail addresses from file contents.

The repository is supervised by [Majordomus](https://majordomus.dev); decisions are recorded in
`.ai/repo/adrs/`.
