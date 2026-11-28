# Theory Q3 — Boolean model and postings lists (4 points)

**Role B — to be written on paper / pasted in the theory document**

## Assumptions (state these first, they earn marks)

- The corpus is the toy corpus of the exercise: **U = {D1, D2, D3, D4, D5}**, N = 5.
- Each document is represented by its **normalized terms**: lowercased, Unicode-normalized (NFKC),
  punctuation replaced by spaces, English stopwords removed, Snowball stemming applied.
- Consequences of that preprocessing used below:
  - `outdoors` → `outdoor` (stemming merges them),
  - `children` stays `children`, and `child` is a **different** term (stemming does not know they are related),
  - `a`, `the`, `in`, `on`, `with`, `and`, `is` are removed as stopwords.
- Documents (the toy set used in my notebook, so the numbers can be reproduced):

| Doc | Text | Normalized terms |
|---|---|---|
| D1 | children playing outdoor with a dog in the park | children, play, outdoor, dog, park |
| D2 | a dog runs on the beach outdoors | dog, run, beach, outdoor |
| D3 | two children indoor in a classroom | two, children, indoor, classroom |
| D4 | an outdoor dog and children running | outdoor, dog, children, run |
| D5 | a cat sleeping on a sofa | cat, sleep, sofa |

- **Postings lists** are available (given by the exercise):

| term | P(term) |
|---|---|
| children | {D1, D3, D4} |
| child | ∅ (not a term of this corpus) |
| outdoor | {D1, D2, D4} |
| dog | {D1, D2, D4} |
| indoor | {D3} |
| beach | {D2} |
| park | {D1} |
| cat | {D5} |

- Query **Q = "children outdoor dog"**.
- Notation: `P(t) ⊆ U` is the postings list of term `t`; `U \ A` is the complement of `A` in `U`.

---

## 1. One AND expression

**Q_AND = children AND outdoor**

A conjunction of terms is the **intersection** of their postings lists:

```
P(children AND outdoor) = P(children) ∩ P(outdoor)
                        = {D1, D3, D4} ∩ {D1, D2, D4}
                        = {D1, D4}
```

Only documents containing **both** terms survive. D3 is rejected (no `outdoor`), D2 is rejected
(no `children`).

## 2. One OR expression

**Q_OR = park OR beach**

A disjunction of terms is the **union** of their postings lists:

```
P(park OR beach) = P(park) ∪ P(beach)
                 = {D1} ∪ {D2}
                 = {D1, D2}
```

A document survives if **at least one** term is present. Union can only grow the result set, so OR
increases recall and decreases precision.

## 3. One NOT expression

**Q_NOT = outdoor AND NOT indoor**

`NOT` is the **difference** of sets — it is never a standalone operator, it needs the universe U:

```
P(NOT indoor) = U \ P(indoor) = {D1, D2, D3, D4, D5} \ {D3} = {D1, D2, D4, D5}

P(outdoor AND NOT indoor) = P(outdoor) \ P(indoor)
                          = {D1, D2, D4} \ {D3}
                          = {D1, D2, D4}
```

Here the exclusion removes nothing, because no document contains both `outdoor` and `indoor`.
A case where it does bite:

```
P(children AND NOT indoor) = {D1, D3, D4} \ {D3} = {D1, D4}
```

## Complete query

Combining the three operators for the full query:

```
(children ∩ outdoor) \ indoor = ({D1, D3, D4} ∩ {D1, D2, D4}) \ {D3}
                              = {D1, D4} \ {D3}
                              = {D1, D4}
```

**Note for the report / viva:** if we also add the singular form
`(children ∪ child) ∩ outdoor`, the result is unchanged here because `P(child) = ∅` in this toy
corpus. On the real Flickr8k corpus the same union changes the answer a lot (14 → 31 photos),
because there `child` and `children` are each used by different captions.

---

## 4. Why Boolean retrieval filters exactly but does not rank

**It is exact** because the answer is computed purely by set membership: a document is returned
iff its term set satisfies the Boolean expression. There is no approximation, no cutoff, no score
threshold — the result is a *set of documents*, guaranteed to contain exactly the documents that
satisfy the condition. This gives perfect precision **with respect to the stated expression**: every
returned document really does contain the requested terms.

**It cannot rank** for three structural reasons:

1. **The output is a set, not a sequence.** `{D1, D4}` has no internal order. Any presentation order
   is arbitrary (e.g. by document id) and carries no meaning.
2. **The model is binary.** A document either satisfies the expression or it does not — 1 or 0.
   The postings lists do store term frequency, but the Boolean operator only asks *"is the term
   present?"*, so all the frequency information is thrown away. Two returned documents matching
   many query terms and one weakly matching document are indistinguishable.
3. **No notion of partial relevance.** The model cannot express "this document is a better match
   than that one", so it cannot answer the real user need, which is *"show me the best ones first"*.

A practical consequence for evaluation: precision/recall at a cutoff *k* is meaningless for a
Boolean system, because for any k ≥ |S| the retrieved set is the same. Ranking requires a weighting
scheme — TF-IDF with cosine similarity — which is exactly the next block of the project.

**Complementary weakness (recall, not ranking):** Boolean matching is literal. `child` does not
match `kids`, `bicycle` does not match `bike`. Since it cannot partially match, vocabulary mismatch
silently loses relevant documents — which is the motivation for stemming, WordNet expansion and
Rocchio feedback later in the project.