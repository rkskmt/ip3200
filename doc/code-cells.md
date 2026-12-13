# Code cells

Error-handling rules for all code: [error-handling.md](error-handling.md). The figure limit: [tools/README.md](../tools/README.md).

## Conventions

- **Assume students run Python in VSCode as normal `.py` scripts, not notebooks.** Code examples must be copy-pasteable into a Python file and still show the intended output.
- **Echoed executed cells (`echo: true`) must be self-contained** — include their own `import` and `read_csv`. Quarto runs all cells in one kernel, so a cell missing an import renders fine but breaks for the student who copies just that cell. Hidden authoring cells (`echo: false`) may share kernel state freely.
- **`eval: false` cells (解答例) are never executed at render — run them manually before shipping** (including live-API solutions). Every 演習 slide carries a `code-fold` 解答例; keep this invariant when adding exercises.
- **String literals in student-visible code use double quotes** (`"数学I"`, `{"User-Agent": "..."}`). Inside f-string braces keep single quotes for Python <3.12 compatibility (`f"{d['title']}"`); genuine Python repr output shows singles — leave real output as-is.

## コードセルの書き方（自己完結）

学生は各スライドのコードを単体で `.py` にコピペして実行する前提（→ 上の Conventions）。
したがって:

- **各 `{python}` セルは単体で動く**。必要な `import` とデータ用意
  （`pd.read_csv(...)` や toy の `pd.DataFrame(...)`）をそのセルに含め、前スライドの
  変数（`df` など）に依存しない。
- **`print` の細切れ禁止**。1スライド原則1セル。複数の値を見せたいときは1セル内に
  `print()` を並べる（セルを分割しない）。

```python
# 良い例：このセルだけで動く
import pandas as pd

df = pd.read_csv("data/students.csv")

print(df.head())
print(df.shape)
print(df.columns)
```
