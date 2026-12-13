# Deck markup: slides, theme classes, math, site navigation

Notation with examples (overlays, `.mini-slide`, figures): [doc/slide-notation.md](slide-notation.md).

## Conventions

### Slides and theme classes

- `##` delimits slides (do not use `---`)
- `_metadata.yaml` applies the `cleanslidekit-revealjs` format (+ `d2` filter and `lightbox: auto`) to all `.qmd` files; theme, CSS, and UI JS ship from `_extensions/rkskmt/cleanslidekit/`
- **Theme classes and their attributes are catalogued in `_extensions/rkskmt/cleanslidekit/_schema.yml`** (`.table-style`, `.table-compact`, `.fig`, `.peek`, badges, …, each with its attributes); the kit's snippets sit beside it in `_snippets.json`. Read the schema before proposing or writing layout markup instead of guessing class names. It ships inside the vendored theme, so it is current on every clone.
- **To show a slide inside a slide, use `.mini-slide`** (a sample of the slides students hand in, a before/after of a slide design, a page of a report). Do not build one from a deck-local `<style>` or paste a screenshot of slide software: the mini slide is ordinary markdown, its text scales with the frame, and it prints in the handout as on screen. Sizes inside are in points of the page drawn (a page is 540pt high), so a rule such as "18pt minimum" can be shown true to scale. Content that does not fit is clipped without a warning, so check every page in the render. Parts and attributes: `_schema.yml`; usage: [doc/slide-notation.md](slide-notation.md) §9; worked example: `presentation.qmd`.
- **Never add numbers to slide section headers or `index.qmd` link text.** Numbered slides (e.g. `## １. ...`) and numbered links (e.g. `第N回`) break on reorder — every insert or swap requires renaming every entry after it. Use plain titles only (e.g. `## \`in\` 演算子で存在確認`, `[dict改めて](dict.qmd)`).
- Use Quarto callouts for key concepts. **Give a callout its title with the `title="…"` attribute** (`::: {.callout-tip title="…"}`), never with a `##` heading inside it: `##` is the slide delimiter, and only a callout reads it as a title; the same line in a `.takeaway` or any other div starts a new slide.
- **Figure/image sizing: `#| out-width` and pixel `width` attributes do NOT work.** The theme's `.reveal img { width: auto; height: auto }` (custom.css) overrides HTML width/height attributes, so Quarto's `out-width` silently renders at natural size. Shrink figures with `#| classes: fig-small` (max-height 300px) / `fig-medium` (400px) on the cell, or wrap in `::: {.fig width="60%"}` — figscale.lua moves a *percentage* width onto the img as an inline style, which does win over the theme CSS. After resizing, check the rendered slide: a callout pushed below the fold by an oversized figure is the usual symptom.
- **Highlight marker (`==text==`):** `hl.lua` filter turns `==text==` into a highlighted span (white text + cyan outline). Since cleanslidekit v1.4.0 phrases with spaces work too (`==a b==`); a literal `a == b` or an unclosed `==` stays untouched. `[a b]{.hl}` also still works.
- **`**bold**` in a slide title (`##`) becomes a solid label chip** (white on the title's near-black, rounded — a content color like blue would compete with code/links in the body), not bold (the title is already bold, so plain bold is invisible). `## **Tweak** 線の見た目` renders `Tweak` as a blue chip. Write the chip directly followed by the title with **no colon after it** — the chip's own margin separates it (`## **Tweak** …`, `## **重要** …`, `## **例** …`). This is generic and universal — any `**word**` directly in a title becomes a chip showing that word, so it is not Tweak-specific. In *body* text `**bold**` is still ordinary bold. Exception: `**…**` inside `{.en}` (abbreviation spell-out, e.g. `## LUT（[**Look-Up Table**]{.en}）`) is nested, not a direct child, so it stays plain bold. Styled via `.reveal h2 > strong` in `custom.css`.

### `index.qmd` and the site

- **Do not add frontmatter to `index.qmd`.**  Quarto **merges** (not overwrites) `format` from `_metadata.yaml` and the file, so adding `format: html` causes it to render in both formats and trigger a `rename` error. Raw HTML (e.g. `<details>/<summary>`) is fine — it needs no frontmatter.
- **Do not use `listing:` in `index.qmd` either.** Same reason — it requires `format: html`, which conflicts.
- `render: ["*.qmd"]` in `_quarto.yml` prevents `.md` files (e.g. CLAUDE.md) from being rendered
- **When adding a new `.qmd`, add it to `index.qmd`.** It is the site's only navigation: every page renders as revealjs slides, so the Quarto website navbar is never displayed — do not maintain a `navbar` in `_quarto.yml`.
- **`search-ui.js` provides site-wide full-text search**: a 検索 button + modal on every deck (shipped by the cleanslidekit extension) and the inline box on `index.qmd` (`#search-input`/`#search-results`). It reads Quarto's generated `search.json` and deep-links to slides via `#/slide-id` — no per-lecture maintenance. Quarto never removes the entries of renamed or deleted slides when single decks are rendered, so the `post-render` script in `_quarto.yml` (shipped by the extension) does it after every render.

### Math

- **MathJax `\vec{}` height fix:** `\vec{a}` and `\vec{b}` render at different heights because `b` has an ascender. Use `\vec{\vphantom{b}a}` to match the arrow height of shorter letters to `b`.
- **Double-struck letters (`\mathbb{w}`)** render for small letters too, from a font cleanslidekit ships (MathJax v2's own fonts hold capitals only). In a D2 label write the same `\mathbb{w}`: the vendored d2 filter (local patch 3 in `_extensions/data-intuitive/d2/d2.lua`) turns it into the Unicode letter and embeds cleanslidekit's font in the SVG, because d2 drops every letter past U+FFFF from the fonts it embeds.
