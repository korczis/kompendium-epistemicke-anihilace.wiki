# Provenience

Kniha rostla od března 2025 v několika liniích. Všechny jsou v repozitáři ve složce
[`archive/`](https://github.com/korczis/kompendium-epistemicke-anihilace/tree/main/archive) **s původní historií** (převzato pomocí
`git filter-repo`, skript `scripts/import-lineage.sh`); plná kniha je v `content/kompendium/`.

```text
2025-03  gisty a prismatic-legacy     taxonomie, rejstříky, výkladový slovník, první texty
2025-07  gist, korczis/prismatic       disoluční komora; první struktura o osmi oddílech
2025-09  Prismatic Platform, docs/     strukturovaná verze 29 souborů
2026-04  Prismatic Platform, web       plná kniha: kapitoly, katalog technik, případy, obrana
2026-11  tento repozitář               samostatné vydání, web, wiki, grafika
```

| Linie | Zdroj | Kde je teď |
|---|---|---|
| Gist „Epistemická a kognitivní anihilace: kompletní taxonomie“ | gist `918701a9…` | `archive/gists/918701a95ea28eb31f3f3b717ea56e9b/` |
| Gisty „Hypersyntaktická anihilace“, „Absolutní epistemická disoluční komora“ | gisty `70f09b48…`, `67b1c617…` | `archive/gists/` |
| prismatic-legacy | `gitlab.com/korczis/prismatic-legacy` | `archive/prismatic-legacy/` |
| korczis/prismatic | `gitlab.com/korczis/prismatic` | `archive/prismatic/` |
| Prismatic Platform, `docs/kompendium` | soukromý monorepozitář | `archive/docs-kompendium/` |
| psychonautic | `gitlab.com/korczis/psychonautic`, znalostní báze | `archive/psychonautic/` |
| Prismatic Platform, plná kniha | soukromý monorepozitář | `content/kompendium/` (zdroj webu) |

## Jak se hledalo

Před vydáním proběhlo prohledání všech dosažitelných strojů přes SSH (každý git repozitář,
každý ref, celá historie, plus soubory mimo git), GitLabu (vyhledávání ve všech projektech)
a gistů. Podrobnosti a výjimky jsou v
[`archive/README.md`](https://github.com/korczis/kompendium-epistemicke-anihilace/blob/main/archive/README.md).

## Úpravy při vydání

1. Zola 0.23 zrušila shortcodes; obsah je převeden na komponenty (`scripts/migrate-content.py`,
   idempotentní, kontrolováno v CI).
2. Odkazy na stránky platformy mimo knihu vedou na její původní veřejný web; odkazy na soukromý
   monorepozitář vedou do tohoto repozitáře.
3. Soukromé e-mailové adresy byly ze souborů odstraněny v celé historii; autorství a data commitů
   zůstala.

Repozitář je pod dohledem [Majordomus](https://majordomus.dev); rozhodnutí jsou v `.ai/repo/adrs/`.
