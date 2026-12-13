# Slide design: what a slide holds

## Teaching Philosophy

Use Python as the vehicle, but frame concepts as broadly as possible. Where a concept is universal (e.g., iteration, container, method), note that it exists across languages. Prefer language-agnostic expressions alongside Python-specific ones.

## Conventions

- **Decide each slide from its purpose; never apply a pattern uniformly.** Every convention in these documents exists for a purpose, and so does every form that works on one slide. Before writing a slide, name what its reader cannot yet read or do and what the slide must add; each title, code line, comment and note is there for that. When a form fits one slide, do not copy it to the others: ask, slide by slide, whether the same reason holds there.
   - A supplement (an equivalent written with syntax the student already knows, a preview of the intermediate value, an extra variant) goes only on the slides where the main code cannot be read without it, and it follows the main code, because the main code is what the slide teaches.
   - Setup lines exist only when the slide uses them. Do not define data in a roundabout form because another slide needed that form.
   - A title says what the student wants to do. It does not restate the syntax.
   - Symptoms of the failure: the same supplement on every slide; a line that exists only to force a pattern; a title that reads like a code comment.
- **One slide = one idea.** If bullets + code + output + note don't fit the 720px slide, split the slide at the conceptual seam (e.g. 条件抽出 splits into "mask を作る" and "行を残す") rather than shrinking the content. Some scroll on code+figure slides is idiomatic in this course; a caption or callout stranded far below the fold is not.
