# Report section — Inverted index and Boolean retrieval (person B)

## 1. Objective

This block turns the cleaned corpus into two artefacts: a **serialized inverted index** that the
TF-IDF block reuses, and a **Boolean search layer** that answers strict AND / OR / NOT queries. It
answers a deliberately narrow question: *which photos provably contain these terms?* — leaving the
question *which of them is the best match?* to the vector model.

## 2. Document representation

- **Document = one photo**, represented by its 4 remaining captions concatenated (`doc_text`).
  The 5th caption is the held-out query, never indexed.
- **Term** = a token after the shared `preprocess(text, 'stem')`: NFKC normalization, lowercase,
  punctuation → space, English stopwords removed, Snowball stemming.
- **Variant**: `stem`. This must match the variant used by the TF-IDF block, otherwise the index and
  the query vectors do not live in the same vocabulary. This is the single most important interface
  decision of the project.
- **Corpus**: 8,092 photos, one row per photo, no duplicate `image_id` and no missing values
  (verified — a guard cell merges rows if A's file ever ships one row per caption instead).

## 3. Index construction

Each posting stores the **document identifier and the term frequency**: `term → [(image_id, tf), …]`.
`df(term)` is the number of *photos* containing the term. Both are saved together.

| Property | Value |
|---|---|
| Photos (N) | 8,092 |
| Vocabulary size after stemming | 5,167 terms |
| `index.json` size | 4.14 MB |
| Structure | `{"index": {term: [[image_id, tf], …]}, "df": {term: count}, "variant": "stem"}` |

Sample document frequencies:

| term | df |
|---|---|
| dog | 2,013 |
| child | 784 |
| children | 485 |
| bike | 377 |
| beach | 375 |
| bicycle | 229 |
| outdoor | 214 |
| puppy | 66 |
| indoor | 55 |

`dog` alone appears in ~25% of the corpus, while `indoor` appears in 0.7% — the intuition behind
IDF is already visible in these numbers.

## 4. Boolean queries

`docs_with(t)` returns the photo set of a term; `AND` is `&`, `OR` is `|`, `NOT` is `all_ids - set`.

### Query 1 — `(child AND outdoor) AND NOT indoor`

| Step | Set size |
|---|---|
| `child` | 784 |
| `children` | 485 |
| `outdoor` | 214 |
| `indoor` | 55 |
| `child AND outdoor` | 14 |
| `(child OR children) AND outdoor` | **31** |
| `… AND NOT indoor` | **31** |
| photos excluded by `NOT indoor` | 0 |
| extra photos recovered by `OR children` | **+17** |

### Query 2 — `(dog OR puppy) AND beach`

| Step | Set size |
|---|---|
| `dog` | 2,013 |
| `puppy` | 66 |
| `dog OR puppy` | 2,020 |
| `beach` | 375 |
| `(dog OR puppy) AND beach` | **153** |

### Query 3 (own query) — `(bicycle OR bike) AND NOT indoor`

| Step | Set size |
|---|---|
| `bicycle` | 229 |
| `bike` | 377 |
| `bicycle OR bike` | 413 |
| `indoor` | 55 |
| `… AND NOT indoor` | **412** |
| photos excluded | 1 |

## 5. Findings

**a) Stemming does not merge `child` and `children`.** Snowball reduces `bicycles → bicycle` and
`kids → kid`, but `children` is irregular and stays `children`. The literal query
`child AND outdoor` returns only 14 photos; adding `OR children` returns 31. **17 relevant photos
(>50% of the final result) would be lost** by relying on the stemmer alone. This is the single
biggest observed effect of morphology in this block, and it is invisible unless the intermediate
sets are printed.

**b) `NOT` operates on whole photos, through all four captions.** A photo is excluded as soon as
*any* of its captions contains the negative term. In Query 3 exactly one photo is excluded —
`2982881046_45765ced2c.jpg` — and inspection shows the exclusion is **correct**:

> "A man is doing a jump on bicycle in an indoor skate and bike center . A man is doing a trick on a
> bike in the air over a ramp . A person jumping with a bicycle over a ramp a skateboarding ramp
> located in a room with multicolored graffti painted on the wall ."

The same mechanism can produce **false exclusions**: a caption such as "a dog indoors looking out
of a window" removes an otherwise outdoors photo. This is the cost of the five-caption
concatenation — more text per photo means more chances for a negative term to appear.

**c) The synonym gap is measurable.** Stemming merges `kid`/`kids` (360 photos) but it does **not**
know that `kid` and `child` mean the same thing. Adding the synonym to Query 1:

| Query | Photos |
|---|---|
| `(child OR children) AND outdoor` | 31 |
| `(kid OR kids) AND outdoor` | 12 |
| `(child OR children OR kid OR kids) AND outdoor` | **33** |

So synonyms add 2 more photos on top of morphology. This is the empirical justification for the
WordNet expansion of the next block — and a warning that expansion must be inspected by hand, since
a wrong sense would add noise instead.

## 6. Error analysis and limits

- **No ranking.** The output is a set. For Query 3, 412 photos are returned with no indication of
  which are the best matches; ordering by `image_id` is meaningless. Precision at cutoff *k* cannot
  even be defined, because for any k ≥ |S| the retrieved set is identical. This is the structural
  reason the vector model is required.
- **Noise (false positives).** `dog` matches 2,013 photos including captions that mention a dog in
  the background of an unrelated scene. Boolean matching cannot weigh "dog" against "beach".
- **Missed relevant photos (false negatives).** Vocabulary mismatch: `child` ≠ `kid`, `bicycle` ≠
  `bike`, and captions are written by different annotators with different vocabularies.
- **Small negative sets.** Only 55 photos contain `indoor`, so `NOT indoor` is a weak filter on this
  corpus — it removed nothing in Query 1 and one photo in Query 3.
- **Caption near-duplication.** Flickr8k's five captions per photo are often paraphrases, so a photo's
  `doc_text` repeats the same content four times. This inflates term frequencies and makes retrieval
  easier than a truly independent-caption corpus would be; the absolute scores should be read with
  that in mind.

## 7. Reproducibility

`preprocess(text, 'stem')` shared with A and C; `VARIANT='stem'`; seed 42 (A's split);
dataset `Flickr8k.token.txt`, download date 26/11/2026; notebook `notebooks/B_index_boolean.ipynb`
runs top-to-bottom with *Run all* (verified locally and in Google Colab); outputs
`outputs/index.json` and `outputs/boolean_results.csv`.