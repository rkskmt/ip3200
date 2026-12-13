# tools/

## `fig_cap.py`: the limit on displayed figures

- **Displayed figures are limited to 1920x1080 and 256 colors by `tools/fig_cap.py`.** Pixels beyond Full HD only add weight. matplotlib sets a size only through `figsize` x dpi, so the module replaces its PNG output and redraws a figure that is over the limit at a lower dpi (shrinking a finished PNG blurs it and makes the file larger). It loads at kernel start through `_environment` (`IPYTHONDIR=.ipython`) and `.ipython/profile_default/startup/`; decks need no code for it.

## `terminal-figure.html`: template for terminal pictures

Usage: [doc/slide-notation.md](../doc/slide-notation.md) §11.
