# Module 3 Journal

## Week 7 — Issue selection

**Issue link:** https://github.com/ascherj/pathreview/issues/157

**Issue title:** Relevance scorer "partial overlap" test fixture actually has full query overlap

**Tier:** [x] Tier 1  [ ] Tier 2  [ ] Tier 3

**Problem summary:**
The unit test `test_query_with_partial_overlap` in
`tests/unit/test_relevance_scorer.py` is meant to check how `RelevanceScorer`
behaves when a query only *partially* matches a chunk, and it asserts the score
lands between 0.3 and 0.9. The problem is the test data doesn't actually describe
partial overlap: the query `"Python Django web framework"` uses four words that
are *all* present in the chunk text, so the scorer — which divides matched query
words by total query words — correctly returns 1.0. Because 1.0 is not less than
0.9, the assertion fails (`assert 1.0 < 0.9`), so a correct scorer is wrongly
flagged as broken by a faulty test fixture. I reproduced this locally with
`pytest tests/unit/test_relevance_scorer.py`. A successful fix corrects the
fixture to represent a genuine partial-overlap case (e.g. a chunk that is missing
one of the query terms) so the test passes for the right reason and accurately
guards the scoring logic in `rag/evaluator/relevance_scorer.py`.

**Branch name:** fix/157-relevance-scorer-partial-overlap-fixture

**Setup confirmation:** [x] App runs locally at localhost:5173

**Cohort ledger:** [x] Issue added to cohort ledger

### "Is this right for me?" — scope reasoning
- **Well-bounded scope.** The fix is confined to test data in a single test file
  (`tests/unit/test_relevance_scorer.py`); the production scorer in
  `rag/evaluator/relevance_scorer.py` is already correct, so no application logic
  needs to change. No frontend, database, or external-service work is involved.
- **Reproducible with a clear pass/fail signal.** Running
  `pytest tests/unit/test_relevance_scorer.py::TestRelevanceScorer::test_query_with_partial_overlap`
  fails today with `assert 1.0 < 0.9`; the fix is done when that test passes for
  a genuinely partial-overlap fixture.
- **Right difficulty.** Labeled `tier-1`, `good first issue`, `bug` — a suitable
  first contribution to a large codebase, and a good way to learn the repo's
  testing conventions.
- **Fast feedback loop.** It only needs Python + `pytest`, so I don't need the
  full running app, Docker, or API keys while iterating.
- **Availability.** I cross-checked the cohort ledger; #157 is the one Tier-1
  issue still unclaimed, so there's no risk of duplicated effort.

## Week 8 — Reproduction & solution planning

**Reproduction commit link:** https://github.com/duchengt-ops/pathreview/commit/64a274191b670de8780b5dbb050c2f6bae0b757c

**Reproduction summary:**
I ran
`pytest tests/unit/test_relevance_scorer.py::TestRelevanceScorer::test_query_with_partial_overlap -v`
and it fails with `assert 1.0 < 0.9`. The "partial overlap" fixture uses the
query `"Python Django web framework"` (4 tokens) against a chunk that contains
all four tokens, so the correct scorer returns `4/4 = 1.0`, which violates the
test's `0.3 < score < 0.9` expectation — confirming the bug lives in the test
fixture, not in `rag/evaluator/relevance_scorer.py`.

**Reproduction steps:**
1. `make test-unit` (or the single-test command above).
2. Observe `FAILED tests/unit/test_relevance_scorer.py::TestRelevanceScorer::test_query_with_partial_overlap`
   with captured log `avg_score=1.0` and `assert 1.0 < 0.9`.

**PLAN.md link:** https://github.com/duchengt-ops/pathreview/blob/fix/157-relevance-scorer-partial-overlap-fixture/PLAN.md

**Walkthrough video (recommended):**

**Blockers or open questions:**
Deciding whether the maintainers prefer keeping the range assertion
(`0.3 < score < 0.9`) or tightening it to an exact expected value once the
fixture represents true partial overlap. I'll raise this in the PR.