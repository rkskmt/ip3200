# Project

## Project Overview

Quarto-based website for an information processing course. Written in Japanese.

## Tech Stack

- **Quarto** website project; slides use the vendored **cleanslidekit-revealjs** extension (theme.scss + custom.css + UI JS + Lua filters, in `_extensions/rkskmt/cleanslidekit/`)
- **MathJax** for math rendering
- **D2** (quarto-d2) for box-and-arrow diagrams only. Do not force other pictures into D2: a terminal window or a screen is drawn as HTML and screenshotted ([doc/slide-notation.md](slide-notation.md) §11)
- Extensions: `cleanslidekit`, `d2`, `qmd-web` (all vendored; `qmd-web` lets the qmd web editor follow and live-update the published decks). Click-to-zoom images use Quarto's built-in lightbox (`lightbox: auto`; built in since Quarto 1.4, so the old `quarto-ext/lightbox` extension is not needed)

## Structure

- `_quarto.yml` — site config and resources
- `_metadata.yaml` — shared slide format settings (`cleanslidekit-revealjs` format + `d2` filter + `lightbox: auto`)
- `*.qmd` — lecture content files
- `imgs/` — image assets
- `_extensions/` — Quarto extensions
- `doc/` — authoring guides and reference docs
