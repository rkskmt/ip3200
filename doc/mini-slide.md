# ミニスライド `.mini-slide`（スライドの中に描くスライド）

- **To show a slide inside a slide, use `.mini-slide`** (a sample of the slides students hand in, a before/after of a slide design, a page of a report). Do not build one from a deck-local `<style>` or paste a screenshot of slide software: the mini slide is ordinary markdown, its text scales with the frame, and it prints in the handout as on screen. Sizes inside are in points of the page drawn (a page is 540pt high), so a rule such as "18pt minimum" can be shown true to scale. Content that does not fit is clipped without a warning, so check every page in the render. Parts and attributes: `_schema.yml`; usage: below; worked example: `presentation.qmd`.

スライドの見本を、スライドの中に小さなページとして描く。学生が提出するスライドの
見本、スライドデザインの修正前・修正後、レポートの1ページなどに使う。
使用例は `presentation.qmd`（発表のテンプレート）。

```markdown
::::: {.mini-slide width="60%" label="見本"}

::: {.mini-title}
課題
:::

:::: {.mini-row}

::: {.mini-col}
- **ペルソナ**：佐藤 葵（3年生、バスケットボール部）
- **不便なこと**：締め切りの連絡が、科目ごとに別の手段で届く
:::

::: {.mini-fig}
[数学：口頭]{.mini-chip}
[英語：メール]{.mini-chip}
↓
[見落とす]{.mini-chip .warn}
:::

::::

::: {.mini-foot}
担当：青木
:::

:::::
```

- 中身は普通の Markdown（段落・箇条書き・表・画像・コード）
- ページは縦横比を保ち、文字は枠の幅に合わせて拡大・縮小する。ハンドアウト PDF
  でも画面と同じレイアウトで出る
- 文字の大きさは「描いているページ上のポイント」で決まる。ページの高さを 540pt
  （PowerPoint の 16:9 スライドは 960pt × 540pt）として扱うので、既定の本文は
  24pt、いちばん小さい `.mini-foot` が 18pt 相当になる
- **収まらない内容は警告なしに切れる**。レンダリング結果を1ページずつ確認し、
  切れたら `text` を下げるか内容を減らす
- ミニスライドの中にミニスライドは置けない（レンダリングが止まる）

### 枠の属性

| 属性 | 意味 | 既定 |
|---|---|---|
| `width` | 枠の幅（`60%`、`640px`）。指定すると中央に寄る | 親ブロック（カラムなど）の幅いっぱい |
| `ratio` | ページの縦横比 `W:H` | `16:9` |
| `text` | 本文の大きさ（ページ上のポイント）。タイトルなどは連動する | `24` |
| `accent` | タイトルの下線・`.mini-lead`・`.mini-chip .accent` の色 | `#2f6fb7` |
| `label` | 右上の小さなラベル（`見本`、`修正前` など） | なし |

### 中に置く部品

| 部品 | 役割 |
|---|---|
| `.mini-title` | ページのタイトル（アクセント色の下線つき） |
| `.mini-lead` | 色つきの帯に載せた一言（コンセプトなど） |
| `.mini-row` | 横並び。`.mini-col` は幅を等分し、`.mini-fig` は図の幅だけを取る |
| `.mini-fig` | 中央寄せの図。画像か、`[文字]{.mini-chip}` と矢印の文字を1行ずつ積んだ簡単な図 |
| `[文字]{.mini-chip}` | 角丸の小さな箱。`.accent` でアクセント色、`.warn` で赤 |
| `.mini-foot` | ページ右下の1行（担当者名、ページ番号、出典） |
| `.cover`（枠に付ける） | タイトルページ。全体が中央寄せになり、`.mini-title` が大きくなる |

### 画像

画像の大きさは **ページに対する割合** で書く。枠の幅が変わっても同じ比率で出る。

```markdown
![](imgs/presentation/screen_home.png){height="66%"}
```

- `height="66%"` はページの高さの 66%、`width="40%"` はページの幅の 40%
- `px` など割合以外の単位はレンダリングが止まる（枠に追従しないため）
- ミニスライド内の画像はクリックで拡大しない（`.nolightbox` が自動で付く）

### カラムに入れるとき

`width` を付けずにカラムへ入れると、カラムの幅に合う。横に説明を並べる形：

```markdown
::::: {.columns}

:::: {.column width="62%"}
::: {.mini-slide label="見本"}
…
:::
::::

:::: {.column width="38%"}
#### 入れる項目

- …
::::

:::::
```

実装は cleanslidekit 拡張の `mini-slide.lua` と `custom.css`。部品と属性の一覧は
`_extensions/rkskmt/cleanslidekit/_schema.yml` にもある。
