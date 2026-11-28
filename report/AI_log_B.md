# Use of AI - person B

**What I asked.** I used DeepSeek to explain the IR concepts of my block before coding: what a
postings list is, how AND, OR and NOT map onto intersection, union and difference, and why the
Boolean model cannot rank. I then asked it for a notebook skeleton for the index and the three
Boolean queries, and for feedback on my draft answers to theory Q3 and the report section.

**What I used.** The structure `term -> [(image_id, tf)]` with a parallel `df` dictionary; the
`docs_with` / `AND` / `OR` / `NOT` helpers, where `NOT` is `all_ids - set`; the three queries
(`(child AND outdoor) AND NOT indoor`, `(dog OR puppy) AND beach`,
`(bicycle OR bike) AND NOT indoor`); the set-notation skeleton for Q3; and the paragraph
structure of the report section.

**What I changed.** The example numbers in the guide are not the numbers of our corpus, so I
re-ran the notebook on our corpus and kept the values my run produced. I added a guard that
merges rows if the corpus ever arrives with one row per caption instead of one per photo. I
added `OR children` to Query 1 after seeing the literal query returned only 14 photos. I used
`VARIANT='stem'` so the index matches the TF-IDF block. I exported the query results to
`boolean_results.csv` and inspected the one photo that `NOT indoor` removes in Query 3.

**What I verified myself.** That `index.json` reloads and `df[term] == len(index[term])` for
every term; that the vocabulary is 5,167 terms over 8,092 photos; that the notebook runs top to
bottom with *Run all* in Google Colab; and that adding `kid`/`kids` to Query 1 changes the result
by 2 photos, which is the measured synonym gap. The photo removed by `NOT indoor` in Query 3
(`2982881046_45765ced2c.jpg`) is captioned "a jump on bicycle in an indoor skate and bike
center", so the exclusion is correct.