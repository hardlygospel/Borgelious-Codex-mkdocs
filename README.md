# 𓂀 The Borgelious Codex — Material for MkDocs edition 𓂀

> *The same Codex, rebuilt with [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/) — to sit beside the [Just the Docs edition](https://github.com/hardlygospel/Borgelious-Codex) for comparison.*

## 📖 Read it

**[hardlygospel.github.io/Borgelious-Codex-mkdocs](https://hardlygospel.github.io/Borgelious-Codex-mkdocs/)**

## How it differs from the Just the Docs build

- **Build step required.** GitHub Pages won't build MkDocs on its own — `.github/workflows/deploy.yml` runs `mkdocs gh-deploy` on every push to `main` and publishes to the `gh-pages` branch.
- **Content** lives in `docs/`; navigation is declared explicitly in `mkdocs.yml` (not via per-page front matter).
- **Theme features:** instant navigation, dark/light palette toggle, code-copy buttons, search suggestions and highlighting, prev/next footer links.

Same content, same Prophet — different machinery.
