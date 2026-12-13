# ビルド

## ローカルプレビュー

```bash
quarto preview --port 4321
```

ブラウザで `http://localhost:4321` が開く。ファイルを保存するとホットリロードされる。

## ビルド

```bash
quarto render   # _site/ に出力
```

デプロイ（GitHub Pages）は [deploy.md](deploy.md) を参照。

## Build commands

```bash
quarto preview --port 4321   # local dev server (fixed port)
quarto render                # build to _site/
```

- `render: ["*.qmd"]` in `_quarto.yml` prevents `.md` files (e.g. CLAUDE.md) from being rendered
