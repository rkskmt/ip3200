# `quarto render` rename error

```
ERROR: NotFound: No such file or directory (os error 2): rename '.../index.html' -> '.../_site/index.html'
```

**Cause**: Adding `format: html` or `listing:` to `index.qmd` causes Quarto to
merge it with `cleanslidekit-revealjs` from `_metadata.yaml`, producing
conflicting outputs for the same `index.html`.

**Fix**: Remove all frontmatter from `index.qmd` and keep it as a plain link list.
