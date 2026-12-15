Skill, workflow, and orchestration changes that ship without verification leave regressions invisible until they fire in production. This template is the eval artifact that closes that gap: a minimum-shape report you produce alongside any change to a skill, core workflow, prompt template, or cron policy that future agents will rely on as infrastructure. It pairs directly with the repo's PR template — which asks contributors to confirm an eval artifact link exists for skill or core-workflow changes — by giving you the artifact to link. The rule is short: no document of this shape → the change is not Done. Style matches the rest of `reference/`: direct, practical, no marketing.

# Skill / Core-Workflow Change Eval Template

Minimum eval shape for any change to a skill, core workflow, orchestration playbook, prompt template, cron policy, or other operating rule that future agents will rely on as infrastructure. No artifact following this shape → the change is not Done. See SOUL.md, AGENTS.md, and `reference/sop-agent-task-workflow.md` for the rule. Source regressions: REG-032, REG-034.

A heavier complement to `reference/eval-artifact-template.md` — use this one for skill/core-workflow surfaces specifically.

## Header

- **Change under test:** one-line description + links to changed files / commits / PRs / ticket.
- **Surface class:** skill | core workflow | orchestration playbook | prompt template | cron policy | other.
- **Linked ticket:** <TICKET-ID> (or N/A + reason). Example shown below uses a Linear-style ID for clarity; substitute your issue tracker's format.
- **Fault side (if this change fixes a failure):** which component was actually at fault — `model` | `harness` | `memory` | `tool` | `grader` | `owner` | `environment`. State the interaction edge + fault side, e.g. `tool—model · fault:harness`. Route the repair to that component; do NOT patch a harness/tool/grader fault with a model-side prose reminder (that class of fix cannot work). Source: Raj et al., "Model or Harness?" (arXiv:2607.28802). See your regression log's fault-localization convention.

## Task Set

At least 3 representative tasks the skill / workflow should handle. Pick tasks that exercise the *changed behavior*, not generic happy paths. State each task in one sentence.

1. …
2. …
3. …

## Baseline vs New

For each task, record what the *old* version did and what the *new* version does. If a real A/B isn't possible (cost, quota, time), simulate the reasoning and say so explicitly — never silently substitute a thought experiment for a run.

| Task | Baseline behavior | New behavior | Delta |
| --- | --- | --- | --- |
| 1 | … | … | … |
| 2 | … | … | … |
| 3 | … | … | … |

## Metrics

Pick what fits the surface. Don't over-instrument:

- Task success (pass / partial / fail per task)
- Latency (wall-clock per task; per-lane if a council)
- Cost (tokens / $ if material)
- Qualitative verdict (1–2 sentence judgement on whether the new behavior is actually better)

## Evidence for Search or Retrieval Changes

Record where the failure occurs before choosing a repair. The fault categories in the header apply to each failed question, not only the overall result.

| Observed failure | Evidence to collect | Repair boundary |
| --- | --- | --- |
| Source content competes with the maintained record | Exact question, duplicate locations, and returned source order | Correct redundant content through the authorized writing process. |
| A saved edit is absent from the published index | Current source content, indexed content, and the revision used by the query | Keep publication pending; writer success does not prove that search uses the edit. |
| Retrieval misses an eligible source | Candidate sources, ranking, routing, and exact-token coverage | Test the retrieval code without weakening source restrictions. |
| The expected source is excluded by policy | Expected answer, source eligibility, and the unchanged policy | Review the evaluation requirement; do not bypass the policy to improve the score. |
| An earlier failure cannot be reproduced | Available historical evidence and current query results | Record the cause as unknown until evidence distinguishes it. |

For each edited source, distinguish saved, published, and measured states. Check the content used by the query, using a digest or an exact relevant-content comparison where available. A matching revision label or successful write alone is insufficient. If publication is paused, preserve that boundary and report the measurement as pending.

Record lost and gained passing cases alongside totals. A newly passing case does not replace a required previous pass. Compare verified inputs and disclose changes that prevent causal attribution, as described in [individual-result comparisons](../docs/self-improvement.md#55-compare-individual-results-on-verified-inputs).

Keep targeted regression checks separate from the original repair's acceptance. A check that prevents another duplicate does not prove that an existing duplicate is removed or that search quality improved.

[Documentation evaluation and limits](../reports/evals/2026-10-29-search-reporting-and-publication.md#evaluation-template-cases).

### Search ranking with variable query rewrites

If search can rewrite the same question differently, test several fresh rewrites on the same index. Record the expected source's rank or absence for each attempt. A repeated result from a cache does not test variation in the rewrite step.

If a ranking rule favors an exact match, include a near-match that should receive no special treatment and a source that the access policy excludes. Report results from the fixed index separately from any tests on the running service.

[Search ranking evaluation and limits](../reports/evals/2026-12-09-search-ranking-stability.md).

## Grader / Eval-Fault Check (MANDATORY before verdict)

Before blaming the agent for any failed task, ask: **is the eval itself wrong?** Tag each failure fault-side. If `fault:grader` (broken success criterion, spec-gaming the check, flaky/wrong fixture, `fault:environment`) the repair is to **fix the eval, not the agent** — record that and do not tune the agent to a broken grader. Green ≠ correct; a passing broken grader is still a grader fault. Only failures with `fault:model` / `fault:harness` / `fault:memory` / `fault:tool` justify an agent-side change.

## Maintained Facts and Expected Answers

If the change updates a fact quoted by active tests, record the source revision and the affected expectations. Update them together. Preserve retired cases according to the evaluation policy; do not weaken ranking requirements or thresholds to accommodate a new answer.

Compare staged content with the previous committed version to distinguish newly introduced drift from existing debt. Exercise a fact-only edit, a coordinated update, unrelated work with existing drift, and a genuine behavior failure. Record inspection errors and bypass behavior separately from a clean result.

[Documentation evaluation and limits](../reports/evals/2026-11-15-fact-expectation-consistency.md).

## Verdict

One of: **ship** | **iterate** | **rollback**.
- ship — keep the change as-is.
- iterate — keep but with named follow-up fixes (list them in Gaps + Fixes).
- rollback — revert the change; the new version is worse than the baseline on the task set.

**Untested surface (MANDATORY):** before the verdict, state in one or two lines what this eval did NOT exercise — scenarios not run, assumptions simulated rather than tested, behavior under load/edge/adversarial input left unchecked. A change that goes "green" on a thin task set is satisfying the verifier, not proven correct (green ≠ correct). Naming the blind spot is required for ship/iterate verdicts.

## Artifact Path

Where the raw eval run output lives — fixtures, transcripts, JSON snapshots, model outputs. Inline the path even if the evidence is also embedded above; future agents grep by path.

## Sign-off

- Run by: human / agent name + model
- Date: YYYY-MM-DD
- Linked from: change PR / ticket / regression entry

## Revision-Budget Evidence

For workflows that resubmit drafts, record where the repeat decision occurs, the per-request fix limit, the per-draft round limit, and any stricter existing stop rules. Exercise too many findings, an exhausted budget, a writer change, and unknown prior counts. Check that held drafts cannot enter publication. Distinguish static checks of instructions from executed writer behavior; a passing instruction check does not establish live compliance.

[Documentation evaluation and limits](../reports/evals/2026-11-17-bounded-revisions.md).

## Decision-Request and Reminder Evidence

For workflows that ask a human to decide, exercise missing approval impact, missing silence impact, and missing personal authority separately. Require explicit source statements rather than borrowing choice labels or planned defaults. Check that held requests remain visible to their owner when the outbound message is empty.

Test a mixed message containing due, deferred, and held requests. Verify that only included requests receive reminder dates after confirmed delivery. Include failed and uncertain delivery. Distinguish planned defaults from completed actions tied to the same request, and tracking-issue closure from completion of a remaining human-only action.

Separate parser tests and read-only rehearsals from actual delivery evidence. State any unresolved ordering risk between closing a request and sending it.

[Documentation evaluation and limits](../reports/evals/2026-11-19-decision-requests.md).

## Risk-Specific Additions

Add these checks when the changed surface carries the matching risk:

- **Validators, scanners, and alerts:** state the expected false-alarm cost and who pays it. A noisy guardrail trains people to ignore the real signal, so precision is part of the specification.
- **Human-facing writing:** grade against fixed golden exemplars and a stable rubric. A paired rewrite comparison alone can show that one draft is better than another without proving either draft meets the real quality bar.
- **Changes to user data:** test inspection-only, unapproved write, and explicitly approved write cases. Check authorization at the writer as well as the planner, and verify denied requests leave data unchanged.
- **Adoption of manual edits:** compare recorded prior and adopted content identities with actual content. Verify that a no-content-change write preserves the approval reason and structured history. Missing or mismatched evidence must remain unresolved.

[Documentation evaluation and limits](../reports/evals/2026-11-13-approval-and-change-history.md).


---

## Example (filled-out, retroactive)

This section shows the template applied to a model-council orchestration upgrade. Full doc would live under `reports/evals/<your-run>.md`.

### Header
- **Change under test:** Quick Council vs Canvas Council modes added to model orchestration; new dedicated `skills/model-council/SKILL.md`. See the linked upgrade report.
- **Surface class:** skill + orchestration playbook.
- **Linked ticket:** <TICKET-ID> (gate codification); originating change tracked under REG-032.

### Task Set
1. Pick the next autonomous night-work target from the active project queue (your issue tracker).
2. (Optional follow-ups for future runs: pick an architecture-review target; pick a content angle for a technical post.)

### Baseline vs New
| Task | Baseline ("ask 3 models the same prompt") | New (Quick / Canvas + adversary) | Delta |
| --- | --- | --- | --- |
| Pick night-work target | Three polished summaries that average toward a safe pick; no visible disagreement | Role-specific briefs surface a real objective-function fork (compounding leverage vs shippability vs safety); adversary picks a target with named cruxes and a flip condition to a second target | Disagreement preserved + decision committed instead of averaged |

### Metrics
- Task success: PARTIAL PASS — adversary produced a committed verdict; 2 of 7 lanes timed out.
- Latency: Canvas ~30–60 min target met for completed lanes; one role and one Quick lane exceeded budget.
- Qualitative: New pattern exposes the real fork; baseline would have produced "all three are reasonable, pick one."

### Verdict
**iterate** — ship the pattern, but add per-lane timeout budgets and fallback rules in `skills/model-council/SKILL.md` before treating the upgrade as closed.

### Artifact Path
`reports/evals/model-council-quick-vs-canvas-<date>.md` (raw run) and `reports/evals/model-council-upgrade-<date>.md` (this template applied retroactively). Fixture: `reports/evals/model-council-active-snapshot-<date>.json`.

### Sign-off
- Run by: agent name + model (e.g., Opus 4.7 main session, retroactive)
- Date: YYYY-MM-DD
- Linked from: <TICKET-ID>, REG-034, change-upgrade report.


## Scheduled collection recovery evidence

For a repaired collector, identify the last successful capture, the normal lookback window, and eligible inputs outside that window. Record the bounded catch-up range and separate captured, held, already-processed, and failed inputs. Verify saved records and write history, not only process success.

Exercise malformed output, a valid empty result, a scheduled run with pending inputs, and a catch-up run. Confirm malformed output leaves its source eligible for retry. A scheduled startup with no pending work cannot establish extraction behavior. Distinguish manual recovery evidence from normal-schedule evidence.

[Documentation evaluation and limits](../reports/evals/2026-11-25-capture-recovery.md).


## Subject Identity and Source Eligibility

When a result depends on identifying a person, account, device, or other subject, test an unresolved match as well as a confirmed match. Keep dependent dates, totals, and events conditional until the match is confirmed. Accurate measurements attached to the wrong subject are incorrect results.

For retrieval policy checks, read the active source classification and permitted result count before defining a failure. A derived source is not necessarily an excluded source. Test permitted inclusion, excess inclusion, and excluded inclusion separately. Record the policy version; do not change the policy merely to satisfy an incorrect expectation.

Evaluation artifact: `reports/evals/2026-11-27-identity-and-eligibility.md`.

Can the check catch a false success?
---------------------------------------

For each changed behavior, give the checker a plausible wrong result. Record what it accepted before the change and what it rejects now. Pair each rejection with a valid case so a checker that rejects everything cannot pass.

Worked evaluation: reviewing the test plan

A checklist that asks only “did the job finish?” accepts every failure below. Use these pairs to decide what evidence to collect.

| Task | False success | Evidence to require |
| --- | --- | --- |
| Process a comment | The assistant reads its own update as a human instruction. | Replay the same words from both authors. Only the authorized human message should trigger work. Repeat after stripping the automation label. Check the saved message ID against the sender’s records. |
| Look up a ticket | The search returns the right number from another project. | Give two projects ticket 42. Accept the full requested key. Return no match if only the other project’s ticket exists. |
| Parse a report | A diagnostic line breaks the parser and the summary says “zero results.” | Send diagnostics to standard error and parse standard output alone. A valid empty list counts as zero. Malformed output counts as a failed run. |
| Replace a default | The new setting works until a scheduled repair restores the old one. | Read the effective value before and after a simulated repair cycle. Check that the repair still corrects an unrelated fault. |

Review result: In a paper review, all four failures could satisfy a completion check. Each row now names an observation that distinguishes failure from success. Keep these examples for test design. They provide no evidence that a particular implementation passed.
