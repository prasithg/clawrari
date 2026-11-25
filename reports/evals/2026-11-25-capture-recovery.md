# Scheduled capture recovery: documentation evaluation

## Change under test

Recovery guidance in [self-improvement](../../docs/self-improvement.md#recover-work-outside-a-schedulers-lookback-window) and one mapped [evaluation template](../../reference/skill-change-eval-template.md#scheduled-collection-recovery-evidence). Surface: documentation and evaluation instructions. No runtime changes.

## Method and task set

Manual reasoning comparisons performed on 2026-11-25. These are simulated examples, not collector executions. The baseline public template has general fault classification and source-publication checks but no explicit scheduled-collection recovery task set.

| Task | Baseline | Added guidance | Result |
| --- | --- | --- | --- |
| Outage exceeds the normal scan window | General checks do not require a missed-input inventory | Compare last success with reachable inputs and bound the catch-up | Pass by inspection |
| Malformed response resembles no findings | No collector-specific retry requirement | Keep the source eligible for retry | Pass by inspection |
| Valid response contains no eligible findings | No collector-specific empty-response requirement | Validate the response contract before recording processing | Pass by inspection |
| Scheduled startup has no pending inputs | General success reporting can lack extraction evidence | State that startup does not prove extraction | Pass by inspection |
| Manual catch-up succeeds | General evidence requirements do not separate schedule from catch-up | Require separate schedule evidence and inspect saved records and write history | Pass by inspection |

## Grader check and limits

These cases grade instruction coverage only. They do not demonstrate scheduler operation, extraction quality, retry correctness, duplicate prevention, concurrent writers, or recovery under load. No production records, credentials, private names, or internal identifiers are included. No numerical performance improvement is claimed.

## Result

Ship the documentation. Runtime adoption needs executed cases in the adopting workspace. Raw evaluation evidence is the five manual comparisons above; no hidden run transcript is implied.

Lesson: repairing future runs and recovering missed work require separate evidence.
