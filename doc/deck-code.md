# Deck code: cells, data, printed output, figures

Error-handling rules for all code: [doc/error-handling.md](error-handling.md). The figure limit: [tools/README.md](../tools/README.md).

## Matplotlib

- **Whenever using matplotlib, `import japanize_matplotlib`** — even if the current plot has no Japanese text, for consistency.
- **Do not use `rcParams['font.family']`** for Japanese — it never works reliably. `japanize_matplotlib` is the only reliable approach.
- The size and color limit of displayed figures (`tools/fig_cap.py`): [tools/README.md](../tools/README.md)

## Conventions

- **Assume students run Python in VSCode as normal `.py` scripts, not notebooks.** Code examples must be copy-pasteable into a Python file and still show the intended output.
- **Echoed executed cells (`echo: true`) must be self-contained** — include their own `import` and `read_csv`. Quarto runs all cells in one kernel, so a cell missing an import renders fine but breaks for the student who copies just that cell. Hidden authoring cells (`echo: false`) may share kernel state freely.
- **`eval: false` cells (解答例) are never executed at render — run them manually before shipping** (including live-API solutions). Every 演習 slide carries a `code-fold` 解答例; keep this invariant when adding exercises.
- **Any data file a code cell reads must have a download link in the slide body.** Students run the copied code on their own machine, so a bare `pd.read_csv("data/foo.csv")` / `np.loadtxt("data/foo.csv")` fails unless they can obtain `foo.csv`. Put `[foo.csv](data/foo.csv)` in the slide text and tell them to place it in their `data/` folder (see the tokyo_temp / datasaurus / students slides). Never show runnable student code that reads a data file without a download link for that file. (Exception: hidden `echo: false` figure cells may read committed CSVs without a link — students use the live-API code shown in the `code-fold` block instead.)
- **Never fabricate figure data.** A chart presented as the result of an API or dataset must be computed from that real data — no `np.linspace` + noise stand-ins. For network sources, fetch once, commit the CSV under `data/` (e.g. `tanabata_pageviews_2025.csv`, `tokyo_population.csv`), load it in a hidden cell, and show the live-API code in a `code-fold`. Interpretation bullets must describe features actually present in the data — verify every number/claim against the file before writing it.
- **Do not use notebook-only display style** such as a bare `df`, `df.head()`, `df.shape`, `series`, or expression as the final line when the goal is to show output. Use `print(...)` for textual/tabular output (e.g. `print(df.head())`, `print(df.shape)`). Use plotting calls like `plt.show()` when the goal is a figure.
- For large tables or arrays, show only a small, intentional preview such as `print(df.head())`; do not dump all rows unless the full output is pedagogically necessary (a 20-row dump pushes captions/callouts below the fold).
- **String literals in student-visible code use double quotes** (`"数学I"`, `{"User-Agent": "..."}`). Inside f-string braces keep single quotes for Python <3.12 compatibility (`f"{d['title']}"`); genuine Python repr output shows singles — leave real output as-is.
