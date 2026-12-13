# Deck writing: language, slide text, exercises

Code cells, data and figures: [doc/deck-code.md](deck-code.md). Slide markup, theme classes and math: [doc/deck-markup.md](deck-markup.md).

## Language

- Content is written in **Japanese**
- Code comments and commit messages are in **English**
- **English/Japanese mix in slides — intentional, not a defect:**
  - Explanatory prose, annotations, and callouts: **Japanese**. Japanese data/column names stay Japanese where natural.
  - **Key technical terms get English alongside Japanese at first appearance** (e.g. 内積（inner product）, 正規化（normalization）). This is a feature — students must learn the English. When auditing, **add the English where a term first appears without it** (this is worth a dedicated inspection pass).
  - **Standard English in matplotlib figures is fine — leave it.** Axis/label/title text that is itself a term a student should know (e.g. `Iteration Trajectory`) is good exposure; do not Japanize it just for uniformity. Use Japanese in figures only when the text is *explanation* aimed at understanding, not a term.

## Teaching Philosophy

Use Python as the vehicle, but frame concepts as broadly as possible. Where a concept is universal (e.g., iteration, container, method), note that it exists across languages. Prefer language-agnostic expressions alongside Python-specific ones.

## Conventions

- **Consider bullet points when parallel items would read better as a list; it depends on the slide.** **Exercise/task statements:** a 演習 uses the exam-problem register — directive and concise beats polite filler, as long as it doesn't turn harsh:
   - **Problem statement**: one prose sentence in **命令形** (`…を自分のコードで確かめよ`, `…を実装せよ`), wrapped in `::: {.prompt}` (the plain problem-statement frame). Name the concrete action (`CSVで読み込み`), not vague framing (`〜を使って`).
   - **Steps**: a numbered list in **体言止め** — drop trailing する/出す (`columns で列名を確認`, `平均を比較`). Setup (data download) is **step 0** so the whole list aligns.
   - **Required outputs are explicit**: state them in parentheses (`（差分値も表示）`) instead of leaving what to print implicit.
   - Do NOT cram instructions into bullets or arrow chains (`まず予想 → 何度ちがう？ → 自分で書く`), and don't spoon-feed what students can discover with a taught tool (make checking `columns` a step instead of printing the column names in the text).
- **Decide each slide from its purpose; never apply a pattern uniformly.** Every convention in these documents exists for a purpose, and so does every form that works on one slide. Before writing a slide, name what its reader cannot yet read or do and what the slide must add; each title, code line, comment and note is there for that. When a form fits one slide, do not copy it to the others: ask, slide by slide, whether the same reason holds there.
   - A supplement (an equivalent written with syntax the student already knows, a preview of the intermediate value, an extra variant) goes only on the slides where the main code cannot be read without it, and it follows the main code, because the main code is what the slide teaches.
   - Setup lines exist only when the slide uses them. Do not define data in a roundabout form because another slide needed that form.
   - A title says what the student wants to do. It does not restate the syntax.
   - Symptoms of the failure: the same supplement on every slide; a line that exists only to force a pattern; a title that reads like a code comment.
- **Every sentence on a slide must be written for the student — author-side circumstances are never slide content.** Litmus test: *does the student gain anything from reading this line?* Banned categories:
   - **Authoring/build decisions**: 「（この節だけでも実行できるよう、読み込みから用意）」「本スライドは `"directory"` を使っている — 教室のWi-Fiが切れても動くように」
   - **Curriculum decisions** — especially naming untaught material only to exclude it: 「`.plot.bar()` は今回は使わない」「だから3Dはこの回で扱った」
   - **Lecture-structure narration / pedagogical-effect claims**: 「今回は「◯◯」の回」「〜が体感できる」 "this builds intuition for △△"
   - Meta-information may stay only if reframed as a fact useful to the student: 「ここまで触ってきた動くグラフも、こうして保存したHTMLの埋め込み」 is fine; 「実は本スライドは以下のように埋め込んでいる」 is not.
   Teaching intent belongs in conversation, design notes, or `doc/` — never in the deck.
- **Do not introduce an established term with 「〜を X と呼ぶ」.** It reads as if the author were naming the thing on the spot. Put the term first and write what it is as a definition (`X：定義`).
   - Write out what 「この」「これ」 points to: 「ボタン操作に応じて呼ばれる関数を**コールバック関数**と呼ぶ」→「**コールバック関数**（[callback function]{.en}）：ボタン操作に応じて呼ばれる関数」. Swapping only the verb and keeping the pronoun (「これが X」) is not a fix.
   - The title of a slide that defines a term is the term itself (`## LUT（[**Look-Up Table**]{.en}）`).
   - 「と呼ぶ」 stays when the question "who calls it that?" has an answer: the subject is written (「scikit-learn は SSE を `inertia_` と呼ぶ」), the sentence states common usage (「と呼ばれる」「と呼ぶことが多い」), the deck picks one of several existing names, or the author declares a way of seeing something (「この距離を、その点の**誤差**と呼ぼう」).
   - Finding candidates by search is fine; decide whether and how to rewrite each sentence from its context. No bulk replacement.
- **Numbers are mostly unnecessary.** Do not use a count for emphasis (「1つの」「3本だけで」「たった2つ」). Write a number only when the number itself is the content (「引数は2個」「152件すべてを使う」).
- **Do not write 「○○を××で△△させる」 or 「○○を、××で△△する」.** What the sentence wants to say is usually △△ or ××: bring that to the front and write it short. Once it is in front, the comma after 「○○を」 is not needed either. Examples: 「勾配降下法という1つの探し方で、回帰も分類も NN も学習させる」→「回帰と分類と NN を勾配降下法で学習可能」; 「データに合う直線を、勾配降下法で求める」→「勾配降下法でデータに合う直線を求める」.
- **Do not copy the output into the prose, and never state running times.** The printed output and the figure already show the numbers; prose that repeats them only creates text to re-check whenever the output changes. Write only what the output cannot say: the property it shows, or a prediction made before running. Running times (「約20分」「このPCで」「数秒」) depend on the machine: never write them. (Times for classroom activities, such as 「30秒で説明」, are instructions and are fine.)
- **Never require untaught syntax.** Exercises (演習/Tweak) must be solvable with only what earlier slides have introduced — a one-line preview in a callout is fine, quizzing on it is not. Related consistency checks: introduce a feature on its **first** use (not silently one slide early), and back-references must be literally true (「前ページのコード」 only if it *is* the previous page; otherwise 「さっきのコード」).
- **One slide = one idea.** If bullets + code + output + note don't fit the 720px slide, split the slide at the conceptual seam (e.g. 条件抽出 splits into "mask を作る" and "行を残す") rather than shrinking the content. Some scroll on code+figure slides is idiomatic in this course; a caption or callout stranded far below the fold is not.
