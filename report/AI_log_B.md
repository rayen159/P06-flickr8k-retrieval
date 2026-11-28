# AI log — person B (to append at the end of the report)

**What I asked.** I asked an AI assistant to (1) explain the Boolean/IR concepts of the project,
(2) scaffold the role-B notebook (inverted index + Boolean queries) following §7 of the team guide,
(3) help me run it on A's corpus locally and in Google Colab, and (4) review my draft answers for
the theory question Q3 and the report section.

**What I used.** The index structure `term -> [(image_id, tf)]` with a parallel `df` dictionary, the
`docs_with` / `AND` / `OR` / `NOT` helpers, the three required queries, and the Jupyter notebook
layout (markdown explanations + one code cell per step). For the theory answer I used the set-notation
skeleton (intersection / union / difference) and then checked every value by hand against the toy
postings lists.

**What I changed or added myself.** I added the duplicate-`image_id` guard (A's file has one row per
photo, but the guide's example code would silently produce duplicate postings if it did not), the
`child OR children` correction after seeing that 17 photos were lost, the export of
`boolean_results.csv`, and the PASS/FAIL sanity checks. I chose `VARIANT='stem'` and ran it on my own
data rather than trusting the numbers in the guide.

**What I verified myself.** That `index.json` reloads and that `df[term] == len(index[term])` for every
term; that `index['dog']` shows `(photo, count)` pairs; that the three queries print every
intermediate set size; that the notebook runs end-to-end with *Run all* in Colab; and that the one
photo excluded by `NOT indoor` in Query 3 is genuinely an indoor scene.

**What I did not use.** I did not copy any code without running it, and I rewrote the report section
from the numbers my own run produced.