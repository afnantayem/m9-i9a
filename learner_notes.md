# Integration 9A — Query Suite Notes

## Q1 — Authors at NeurIPS

**Intent:** Find every distinct author who has at least one paper published at NeurIPS.

**Result:** 17 authors.
:author000
:author001
:author100
:author004
:author111

## Q2 — Papers per topic

**Intent:** For each topic in the graph, count how many papers are tagged with it, ordered from most to least popular.

**Result:** 24 topics total. Top 5:
| topic | n |
|---|---|
| :topic_vision-transformers | 8 |
| :topic_language-models | 6 |
| :topic_knowledge-graphs | 5 |
| :topic_multimodal | 5 |
| :topic_self-supervised | 5 |


## Q3 — Canonical coauthor pairs

**Intent:** List every unordered pair of authors who have co-authored at least one paper together, with each pair appearing exactly once (lexicographic URI order, DISTINCT to collapse multi-paper collaborations).

**Result:** 215 pairs. First 5:
| a | b |
|---|---|
| :author000 | :author001 |
| :author000 | :author100 |
| :author000 | :author004 |
| :author000 | :author111 |
| :author000 | :author039 |


## Q4 — Papers and DOIs

**Intent:** List every paper in the graph alongside its DOI, keeping papers that have no DOI (DOI column left unbound rather than dropping the row).

**Result:** 80 rows (all papers). First 5, including unbound DOIs:

| paper | doi |
|---|---|
| :paper000 | 10.1000/p000 |
| :paper001 | (unbound) |
| :paper002 | (unbound) |
| :paper003 | 10.1000/p003 |
| :paper004 | (unbound) |


## Q5 — Prolific authors (ASK)

**Intent:** Check whether any single author has contributed to more than 10 papers in the dataset.

**Result:** `true`


## Q6 — 2023 papers with authors (CONSTRUCT)

**Intent:** Build a sub-graph containing only papers published in 2023, each linked to its authors via `:authoredBy` triples — ready to be merged into another graph or serialised as Turtle.

**Result:** 31 triples emitted across 10 papers. Fuseki's Turtle serialisation uses `;` to group multiple `:authoredBy` values per paper, so the output has 10 subject lines ending with `.` — but the graph contains 31 actual triples.

## Q7 — Top 5 most-cited

**Intent:**  Return the five papers with the highest `:citationCount` literal, ranked from most to least cited.

**Result:** 
| paper | citationCount |
|---|---|
| :paper063 | 485 |
| :paper043 | 475 |
| :paper004 | 473 |
| :paper007 | 470 |
| :paper048 | 470 |

## Q8 — "Hinton" via SKOS

**Intent:** Find all authors whose canonical name (`skos:prefLabel`) or alternate name (`skos:altLabel`) is exactly "Hinton", covering both primary entries and disambiguation aliases.

**Result:** 2 authors matched.
- :author000 — matched via `skos:prefLabel "Hinton"`
- :author007 — matched via `skos:altLabel "Hinton"`
 