# Evaluate search ranking when query rewrites vary

Change under test: [search evaluation template](../../reference/skill-change-eval-template.md#search-ranking-with-variable-query-rewrites).
Method: manual walkthrough on 2026-12-09. The examples below are synthetic.

| Case | What the revised template requires |
| --- | --- |
| One rewrite ranks the expected source first; another misses it. | Record both runs on the same index, including the miss. |
| A cache returns the first result on every retry. | Keep cache evidence separate and use fresh rewrites for the variation test. |
| A source matches only some of the required terms. | Check that the near-match receives no priority from the exact-match rule. |
| An exact match points to an excluded source. | Check that the policy still excludes it. |
| The fixed-index trials pass; the running service was not tested. | Report the observed fixed-index result and leave live stability unverified. |

The previous template distinguished source eligibility and compared individual results. The added section makes it possible to test variation in the rewrite step without changing the index at the same time.

Verdict: the instructions cover all five cases in the walkthrough. No search system, cache, or access policy was executed. This result verifies what the template asks evaluators to test, not how a live system behaves.
