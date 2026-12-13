# doc/knowhow/: know-how for when the situation comes up

Ordinary deck editing does not need these files. Find the row for your situation and read that file. The rules for editing decks are in [../README.md](../README.md).

## Something does not behave as expected

| Situation | Read |
|---|---|
| a figure's size does not change | [figure-sizing.md](figure-sizing.md) |
| a displayed figure has fewer pixels or colors than the code asked for | [tools/README.md](../../tools/README.md) |
| a CSS change does not show | [css.md](css.md), then [stale-cache.md](stale-cache.md) |
| a change to `_metadata.yaml`, the extension's CSS or JavaScript, or a `.qmd` does not appear | [stale-cache.md](stale-cache.md) |
| `quarto render` stops with a `rename` error on `index.html` | [rename-error.md](rename-error.md) |
| a fresh clone does not build | [fresh-clone.md](fresh-clone.md), then [setup.md](setup.md) |
| a render in a shell without `conda activate` does not find plotly or `d2` | [deploy.md](deploy.md) |
| a deleted or renamed deck or image is still on the public site | [deploy.md](deploy.md) |
| the site search lists a slide that was renamed or deleted | [site-search.md](site-search.md) |

## Before you do or change something

| Before … | Read |
|---|---|
| setting up the environment on a machine | [setup.md](setup.md) |
| previewing or building the site | [build.md](build.md) |
| deploying to GitHub Pages | [deploy.md](deploy.md) |
| making handout PDFs | [handout.md](handout.md) |
| changing `environment.yml`, `_quarto.yml`, `_extensions/` or `setup.py` | [fresh-clone.md](fresh-clone.md) |
| changing CSS or the theme | [css.md](css.md) |
| changing JavaScript or `_metadata.yaml` | [style-changes.md](style-changes.md) |
| changing `tools/` (figure limit, terminal-picture template) | [tools/README.md](../../tools/README.md) |
