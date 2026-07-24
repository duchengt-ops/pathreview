# Solution plan

**Issue:** Relevance scorer "partial overlap" test fixture actually has full query overlap — https://github.com/ascherj/pathreview/issues/157

### Understand
The unit test `test_query_with_partial_overlap` in
[`tests/unit/test_relevance_scorer.py`](tests/unit/test_relevance_scorer.py#L47-L60)
is meant to verify that `RelevanceScorer` returns a *middle-range* score
(`0.3 < score < 0.9`) when a query only **partially** matches a chunk. The
production scorer in
[`rag/evaluator/relevance_scorer.py`](rag/evaluator/relevance_scorer.py#L40-L41)
is already correct: it scores `overlap / len(query_tokens)`, i.e. the fraction
of *query* words found in the chunk.

The root cause is bad **test data**, not bad logic:

- Query `"Python Django web framework"` tokenizes to
  `{python, django, web, framework}` — 4 tokens.
- Chunk `"Django is a Python web framework for rapid development"` contains
  **all four** of those tokens.
- So the score is `4 / 4 = 1.0`, and the assertion `0.3 < 1.0 < 0.9` fails on
  `1.0 < 0.9`.

**Expected:** a fixture that represents genuine partial overlap, producing a
score strictly inside `(0.3, 0.9)` so the test passes for the right reason and
actually guards the scoring logic.
**Actual:** the fixture describes *full* overlap, so a correct scorer is wrongly
flagged as broken (`assert 1.0 < 0.9`).

### Map
Files involved:

- **`tests/unit/test_relevance_scorer.py`** — the *only* file I expect to
  change. Specifically the `query`/`chunks` fixture inside
  `test_query_with_partial_overlap` (lines ~49–53).
- `rag/evaluator/relevance_scorer.py` — read-only reference to confirm the
  scoring formula (`overlap / len(query_tokens)`); **no production change.**

### Plan
1. Redesign the fixture so overlap is genuinely partial — keep the 4-token
   query but use a chunk that is missing one query term (e.g. drop `"django"`),
   giving `3 / 4 = 0.75`, which lands inside `(0.3, 0.9)`.
2. Compute the expected score by hand and confirm it against the scorer's
   formula so the assertion range is honest (0.75 is comfortably mid-range).
3. Run the single test:
   `pytest tests/unit/test_relevance_scorer.py::TestRelevanceScorer::test_query_with_partial_overlap -v`.
4. Run the full unit suite (`make test-unit`) to confirm no other test relied on
   the old fixture and nothing regressed.
5. Update the test's docstring/comment if needed so the intent ("partial
   overlap") matches the new data.

### Inputs & outputs
- **Input:** the `query` string and `chunks` list defined inside the test.
- **Output / change:** revised fixture data such that
  `scorer.score(query, chunks)` returns a value strictly between 0.3 and 0.9,
  making `test_query_with_partial_overlap` pass. No behavior change to the
  shipped `RelevanceScorer`.

### Risks & unknowns
- **Accidental boundary landing:** a poorly chosen chunk could score exactly
  1.0 (all terms present) or below 0.3 (only one term). Mitigation: pick a
  chunk missing exactly one of four query terms → 0.75.
- **Hidden coupling:** another test or fixture might reuse this data. Mitigation:
  grep the test file / repo for the strings before changing them, and run
  `make test-unit`.
- **Assertion philosophy:** unclear whether maintainers prefer a tight equality
  (`== 0.75`) or the existing range. I'll keep the range assertion to stay
  consistent with the sibling tests, and note the option in the PR.
- **Tokenization quirks:** `_tokenize` is a naive `lower().split()`, so
  punctuation stays attached to words. I'll avoid punctuation in the fixture so
  the overlap count is unambiguous.

### Edge cases
- Scores that sit exactly on the boundaries (0.3 or 0.9) — avoid by targeting
  0.75.
- Case differences between query and chunk (already covered by
  `test_case_insensitive_matching`) — keep casing natural.
- Duplicate words in the chunk (the scorer uses a `set`, so duplicates don't
  change the count) — don't rely on repetition to change the score.
- A chunk with zero query terms (would score 0.0 and fail the `> 0.3` bound) —
  ensure at least three of four terms remain.
