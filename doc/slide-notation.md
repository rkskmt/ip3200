# Quarto スライド 画像・引用 記法

両プロジェクト（`IP3200/`、`ai/`）共通の記法。

## セットアップ

CSS と Lua フィルター（`cite-image.lua`・`plotly-iframe.lua` 等）は cleanslidekit 拡張（`_extensions/rkskmt/cleanslidekit/`）が同梱。プロジェクト側の追加設定は不要。

---

## 1. 部分画像 + 引用オーバーレイ

```markdown
::: {.fig-cite src="imgs/image.png" height="400px"}

::: {.cite}
出典: <https://example.com>
:::

:::
```

- `src` — 画像パス（`imgs/` 相対）
- `height` — div の高さ（省略時 `60%`）
- 画像は `background-size: contain` で縦横比を保って収まる
- `.cite` が右下にオーバーレイ表示される
- **注意**: `:::` の対応を必ず揃える。最後の `:::` が `.fig-cite` を閉じる

---

## 2. 全画面スライド + 引用オーバーレイ

```markdown
## スライドタイトル {.bg-cover src="imgs/image.png"}

::: {.cite}
出典: <https://example.com>
:::
```

- スライドの `<section>` 要素を背景画像で塗りつぶす（レターボックス外には影響しない）
- `background-size: cover` で全面を埋める
- スライドタイトル（h2）は自動的に非表示になる（`.no-header` が付与される）
- タイトルなしにしたい場合は `## {.bg-cover src="..."}` と空にする

---

## 3. コンテンツボックス（`.content-box`）

背景画像の上にテキストを半透明ボックスで重ねる。`.fig-cite` 内でも `.bg-cover` スライド内でも使える。

### デフォルト（中央）

```markdown
::: {.content-box}
内容
:::
```

### 右下（`.pos-br`）

```markdown
::: {.content-box .pos-br}
内容
:::
```

### 中央・左寄せ（`.pos-cl`）

```markdown
::: {.content-box .pos-cl}
内容
:::
```

### 組み合わせ例（`.fig-cite` + `.content-box` + `.cite`）

```markdown
::: {.fig-cite src="imgs/image.png" height="90%"}

::: {.content-box .pos-br}
- ポイント1
- ポイント2
:::

::: {.cite}
出典: <https://example.com>
:::

:::
```

- コンテンツ幅は最大 `60%` に制限される
- `position: absolute` なので親要素（`.fig-cite` or section）を基準に配置される

---

## 4. `.cite` 単体

`position: absolute` なので、親要素（`position: relative`）の右下に表示される。

- `.fig-cite` の中 → 画像右下
- `.bg-cover` スライド直下 → スライド右下

---

## 5. ブレイクスライド（`.break-slide`）

セクション区切り用の白背景タイトルスライド。

```markdown
## {background-color="white" .center .break-slide}

::: {.break-title}
タイトルテキスト
:::
```

- `h2` の下線が自動的に非表示になる
- `.break-title` で文字の下に細い線が入る
- インラインコード（`` ` `` ）も使用可能

---

## 6. Plotly iframe 埋め込み（`.plotly-iframe`）

revealjs で Plotly の地図などを埋め込むと、スライド遷移時にレイアウトが崩れる問題がある。
これを回避するため、Plotly を別 HTML に書き出して iframe で埋め込む。

### 基本

```markdown
::: {.plotly-iframe src="iframes/cholera_map.html"}
:::
```

### サイズ指定

```markdown
::: {.plotly-iframe src="iframes/map.html" width="800" height="400"}
:::
```

- `width` — iframe の幅（デフォルト: 900）
- `height` — iframe の高さ（デフォルト: 520）
- 自動で中央寄せされる

### Python 側の書き出し

```python
fig.write_html("iframes/map.html", include_plotlyjs="directory")
```

- `iframes/` フォルダに出力
- `include_plotlyjs="directory"` で `plotly.min.js` を同フォルダに書き出す（オフラインでも動く。`"cdn"` は軽いがネット必須）
- `_quarto.yml` の `resources: ["iframes/**"]` で `_site` にコピーされる

---

## 7. その他の CSS クラス

| クラス | 効果 |
|---|---|
| `.fig-small` | 画像の最大高さを 300px に制限 |
| `.fig-medium` | 画像の最大高さを 400px に制限 |
| `.no-header` | スライドの h2 を非表示 |

---

## ファイル構成

```
プロジェクト/
├── _extensions/rkskmt/cleanslidekit/   # テーマ拡張（cite-image.lua / plotly-iframe.lua / CSS を同梱）
├── _metadata.yaml      # cleanslidekit-revealjs 形式 + d2 フィルタ + 組み込み lightbox
├── _quarto.yml         # resources: ["imgs/**", "iframes/**"] で_siteへコピー
├── imgs/               # 画像置き場
└── iframes/            # Plotly 等の埋め込み用 HTML
```

> **注意**: CSS `background-image` に使う画像は `<img>` タグ経由でないと Quarto が自動コピーしない。
> `_quarto.yml` の `resources: ["imgs/**"]` で全画像をコピーするよう設定済み。

---

## 11. 図の作り方：D2 は使わない

新しい図を D2 で描かない。複数行のラベルが行ごとに中央揃えになり、文字の大きさや配置も思いどおりにならない。
学生が作るもの・見るものを示す図は、箱に文字を入れるのではなく、実物か見本の画面を見せる。
図を描くとき、角丸の四角を使わない。淡い色の縁取りもしない。枠は直角で、濃い色の線にする（スクリーンショットに写っている実物のボタンなどはそのままでよい）。
描きたいものに合う手段を選ぶ。

| 描きたいもの | 手段 |
|---|---|
| 流れ・構成・関係（箱と矢印） | HTML/SVG で描いてスクリーンショット |
| 実際の画面（アプリ・ブラウザ） | スクリーンショット |
| ターミナルのウィンドウ | HTML で描いてスクリーンショット（下記） |

### ターミナルの絵

ターミナル1つの出力を見せるだけなら、ふつうのコードブロックでよい（例：`nicegui.qmd` の「NiceGUIのプログラムを起動する」）。
**ウィンドウを複数同時に開く様子**を見せたいときは絵にする（例：`api-spa.qmd` の「サーバーを2つ起動する」）。

- ウィンドウは**横に並べる**。重ねない（後ろの出力が隠れる）
- 文字は左寄せ。長い行は、本物のターミナルと同じくウィンドウの端で折り返す
- 出力は**実際に起動して写す**。行を省いたり、途中で改行したりしない
- エディタ（VS Code）の枠で囲まない。ターミナルだけを描く
- ウィンドウのタイトルは「ターミナル1」「ターミナル2」。本文の手順と同じ呼び方にする

作り方：

1. `tools/terminal-figure.html` をコピーし、タイトルと出力を書き換える
2. Chromium でスクリーンショットを撮る（`quarto install chromium` で入るもの、または Chrome）

   ```bash
   "$CHROME" --headless --hide-scrollbars --force-device-scale-factor=1.5 \
     --window-size=1248,376 --screenshot="$PWD/raw.png" file://$PWD/my-figure.html
   ```

   `--window-size` はテンプレートの2ウィンドウの大きさ。ウィンドウの数や高さを変えたら合わせて変え、PNG の端に白い帯や切れがないか確かめる
3. 256色に減らして `imgs/<デッキ名>/` に置く（表示する図は 1920×1080・256色以内：`tools/README.md`）

   ```bash
   python -c "from PIL import Image; Image.open('raw.png').convert('RGB').quantize(256, method=Image.Quantize.MEDIANCUT).save('imgs/api-spa/two_terminals.png', optimize=True)"
   ```

4. スライドには幅の割合で置く

   ```markdown
   ::: {.fig width="92%"}
   ![](imgs/api-spa/two_terminals.png)
   :::
   ```
