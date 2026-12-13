# Exercises: 演習

Designing an exercise (subject, surprise): [engaging-lecture-design.md](engaging-lecture-design.md) §演習の設計.

- **Exercise/task statements:** a 演習 uses the exam-problem register — directive and concise beats polite filler, as long as it doesn't turn harsh:
   - **Problem statement**: one prose sentence in **命令形** (`…を自分のコードで確かめよ`, `…を実装せよ`), wrapped in `::: {.prompt}` (the plain problem-statement frame). Name the concrete action (`CSVで読み込み`), not vague framing (`〜を使って`).
   - **Steps**: a numbered list in **体言止め** — drop trailing する/出す (`columns で列名を確認`, `平均を比較`). Setup (data download) is **step 0** so the whole list aligns.
   - **Required outputs are explicit**: state them in parentheses (`（差分値も表示）`) instead of leaving what to print implicit.
   - Do NOT cram instructions into bullets or arrow chains (`まず予想 → 何度ちがう？ → 自分で書く`), and don't spoon-feed what students can discover with a taught tool (make checking `columns` a step instead of printing the column names in the text).
- **Never require untaught syntax.** Exercises (演習/Tweak) must be solvable with only what earlier slides have introduced — a one-line preview in a callout is fine, quizzing on it is not. Related consistency checks: introduce a feature on its **first** use (not silently one slide early), and back-references must be literally true (「前ページのコード」 only if it *is* the previous page; otherwise 「さっきのコード」).

## 演習スライドの書き方（`.prompt` 枠＋設問レジスタ）

演習は**試験問題のレジスタ**で書く。指示的で簡潔なほど良い（嫌なニュアンスに
ならない範囲で）。「〜しましょう」等の丁寧フィラーは使わない。

- **問題文**：命令形の散文1文（「〜を自分のコードで**確かめよ**」「〜を**実装せよ**」）。
  「〜を使って」のような曖昧な枠組みではなく、具体的な動作（「CSVで読み込み」）を書く。
  `::: {.prompt}` の素の角丸枠で囲む（色つきヘッダの callout とは別物 —
  「この段落が問題文」と示すだけのプレーンな枠）。
- **手順**：番号リストで**体言止め**（「`columns` で列名を**確認**」「平均を**比較**」—
  語尾の「する／出す」は省く）。データDLなどの準備は**ステップ0**にして左端を揃える。
- **要求する出力は明示**：「（差分値も表示）」のように括弧で添える。
- 教えた道具で生徒が自分で調べられること（列名など）は、答えを書かずに手順にする。

```markdown
## 演習：◯◯ {.badge-practice}

::: {.prompt}
△△をCSVで読み込み、**□□がどうなるのか**を自分のコードで確かめよ。
:::

0. [foo.csv](data/foo.csv) をダウンロードして `data` フォルダに置く
1. `pd.read_csv()` で読み込み、`columns` で列名を確認
2. 条件抽出で◯◯の行に分ける
3. それぞれの平均を比較（差分値も表示）
```

- `.prompt` の CSS は cleanslidekit 拡張の `custom.css`（`.reveal .prompt`）。
