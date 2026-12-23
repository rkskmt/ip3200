# Slide prose

- **Consider bullet points when parallel items would read better as a list; it depends on the slide.**
- **A deck is general teaching material, not tied to one class, year or school.** Leave out whatever holds only for one run of the course, such as deadlines, where to submit and announcements: those are posted in Classroom. Their absence from a deck is not a gap.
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
- **Do not write 「○○を××で△△させる」 or 「○○を、××で△△する」.** What the sentence wants to say is usually △△ or ××: bring that to the front and write it short. Once it is in front, the comma after 「○○を」 is not needed either. Examples: 「勾配降下法という1つの探し方で、回帰も分類も NN も学習させる」→「回帰と分類と NN を勾配降下法で学習可能」; 「データに合う直線を、勾配降下法で求める」→「勾配降下法でデータに合う直線を求める」.
- **Do not restate the slide title in the body.** A line that repeats the title adds nothing and lowers what each character on the slide is worth. Start the body with what the title does not say. Example: under the title 「べき乗則が現れる場所」, 「べき乗則は**順位と量**の関係によく現れる（本の売上、フォロワー数など）」→「**順位と量**：本の売上、フォロワー数など」.
