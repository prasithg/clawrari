# Changelog

## 2026-11-25

- Added [scheduled capture recovery guidance](docs/self-improvement.md#recover-work-outside-a-schedulers-lookback-window) for missed inputs beyond the normal scan window.
- Refreshed one mapped [evaluation template](reference/skill-change-eval-template.md#scheduled-collection-recovery-evidence) with recovery and retry cases.
- The [documentation evaluation](reports/evals/2026-11-25-capture-recovery.md) records manual cases and limits. No executable changes are included.

## 2026-11-21

- Strengthened [lookup identity checks](docs/self-improvement.md#17-verify-the-identity-returned-by-a-lookup) to require independent ownership evidence and caller coverage.
- Refreshed one mapped [agent prompt template](reference/agent-prompt-template.md#track-implementation-validation-and-handoff-separately) with separate implementation, validation, and handoff evidence.
- The [documentation evaluation](reports/evals/2026-11-21-identity-and-completion.md) records ten manual cases and their limits. No executable changes are included.

## 2026-11-19

- Added [decision-request guidance](docs/self-improvement.md#require-complete-decision-requests-and-confirmed-reminders) for explicit consequences, held requests, and delivery-based reminder dates.
- Refreshed one mapped [evaluation template](reference/skill-change-eval-template.md#decision-request-and-reminder-evidence) with matching cases.
- The [documentation evaluation](reports/evals/2026-11-19-decision-requests.md) records manual comparisons and limits. No executable changes are included.

## 2026-11-17

### Added

- [Bounded draft revisions](docs/self-improvement.md#bound-revisions-where-repetition-is-controlled): retain one budget across writers and hold drafts when the limit is reached.

### Changed

- [Evaluation template](reference/skill-change-eval-template.md#revision-budget-evidence): distinguish instruction checks from live compliance. This refresh covers one mapped public artifact.

The [documentation evaluation](reports/evals/2026-11-17-bounded-revisions.md) records manual cases and untested behavior. No runtime changes or private records are included.

## 2026-11-11

### Added

- **Agent-shell protection checks** ([repository guidance](docs/self-improvement.md#verify-protection-in-the-agents-actual-shell)): verify the executable used by fresh agent sessions, compare protected file contents, and name bypasses and concurrent-write limits.
- **Evidence-based completion reporting** ([reporting guidance](docs/self-improvement.md#70-require-relevant-evidence-before-reporting-delivery)): tie claims to relevant delivery evidence, preserve unapplied decisions, and separate live measurements from replayed records.

### Changed

- **Writing-research outcomes** ([writing-review skill](skills/avoid-ai-writing/SKILL.md#report-research-execution-and-source-coverage-separately)): distinguish missing optional sources, absent usable samples, and required-reviewer failures. This refresh covers one mapped skill directory.

The [documentation evaluation](reports/evals/2026-11-11-shell-coverage-and-completion-evidence.md) records twelve manual cases and their limits. This update contains no private records or executable changes.

## 2026-11-09

### Added

- **Memory-change detection** ([file integrity guidance](docs/self-improvement.md#67-detect-file-changes-outside-the-recorded-writing-process)): compare recorded writes with file content and preserve exact historical exceptions across the next normal write.
- **Self-generated event filtering** ([notification guidance](docs/self-improvement.md#68-filter-self-generated-events-before-delivery)): compare recipient identities before delivery without suppressing other subscribers.
- **Background-work survival** ([process guidance](docs/self-improvement.md#69-verify-background-work-survives-its-caller)): test caller-group termination and distinguish a confirmed start from completed work.
- **Failed-collection protection** ([saved-data guidance](docs/self-improvement.md#preserve-existing-data-when-collection-fails)): preserve existing data when collection is failed, incomplete, or not authorized to clear it.

### Changed

- **Generic praise openers** ([writing rule](skills/avoid-ai-writing/patterns/v1-lexical.md#generic-reaction-openers)): refresh one mapped skill directory with a generalized source rule and advance its documented version to v0.5.

The [evaluation](reports/evals/2026-11-09-memory-events-and-background-work.md) distinguishes manual scenario review from executed expression checks. No private records, author samples, or executable production changes are included.


## 2026-11-07

### Added

- **Completion-record parsing** ([verification guidance](docs/self-improvement.md#read-the-agents-final-record-before-launcher-messages)): distinguish the agent's final output from trailing launcher messages without accepting echoed examples or hiding termination evidence.
- **Exact historical acknowledgements** ([failure reporting](docs/self-improvement.md#bind-historical-failure-acknowledgements-to-exact-evidence)): bind each acknowledged failure to its original bytes and failure type while keeping new failures visible.

### Changed

- **Repeated setup anecdotes** ([writing-review candidate](skills/avoid-ai-writing/patterns/v4-emerging.md#v458-recycled-setup-anecdote-one-personal-setup-reused-across-unrelated-replies)): add a generalized, observation-only candidate with synthetic examples. This refresh covers one mapped skill directory and updates its documented version to v0.4.

The [documentation evaluation](reports/evals/2026-11-07-terminal-evidence-and-repeated-anecdotes.md) records twelve manual cases and their limits. No private logs, historical exceptions, writing samples, or executable changes are included.

## 2026-11-05

### Added

- **Passage-level recall diagnosis** ([search guidance](docs/self-improvement.md#identify-the-failed-passage-and-the-questions-date)): distinguish missing passages, outdated expectations, absent source labels, and limits in saved search records.

### Changed

- **Checkable procedure steps** ([agent prompt template](reference/agent-prompt-template.md#write-procedure-steps-with-completion-checks)): put conditions before actions, pair actions with completion checks, and adapt reports to their reader. This refresh covers one mapped public artifact.

The [documentation evaluation](reports/evals/2026-11-05-recall-diagnosis-and-procedure-steps.md) records nine manual cases and untested behavior. No private source records, live search changes, or test-expectation edits are included.

## 2026-11-03

### Added

- **Evidence-based record recovery** ([self-improvement guide](docs/self-improvement.md#65-recover-missing-records-without-inventing-history)): preserve surviving bytes, recover only supported events, compare underlying records, and retain unresolved data-format conflicts.
- **Protection for scheduled data** ([storage guidance](docs/self-improvement.md#66-protect-scheduled-data-from-repository-operations)): isolate repository operations from active writers and state the limits of local copies and row-count checks.

### Changed

- **Automated-report attribution** ([agent prompt template](reference/agent-prompt-template.md#identify-automated-completion-reports)): distinguish automated reports from human instructions, including when both use the same account. This refresh covers one mapped public artifact.

The [documentation evaluation](reports/evals/2026-11-03-recovery-and-report-attribution.md) records twelve manual cases and untested behavior. This update includes no private records, recovery implementation, or live responder changes.

## 2026-11-01

### Added

- **Source evidence for writing checks** ([self-improvement guide](docs/self-improvement.md#63-retain-original-sources-before-measuring-draft-accuracy)): retain original sources, distinguish unsupported claims from false claims, and preserve inconclusive results.
- **Answer-leakage checks** ([evaluation guidance](docs/self-improvement.md#64-check-answer-leakage-against-permitted-inputs)): distinguish permitted input from answer-only text without hiding failed checks or dropping malformed replies.

### Changed

- **Tests tied to acceptance criteria** ([agent prompt template](reference/agent-prompt-template.md#connect-behavior-tests-to-acceptance-criteria)): map behavior tests to stable criteria, inspect their assertions, and preserve verification evidence. This refresh covers one mapped public artifact.

The [documentation evaluation](reports/evals/2026-11-01-source-evidence-and-test-traceability.md) records ten manual cases and the behavior left untested. No private drafts, original sources, model replies, or live writing rules are published.

## 2026-10-31

### Added

- **Test preconditions before live-capable calls** ([isolation guidance](docs/self-improvement.md#check-the-isolation-contract-before-the-call)): reject missing or late checks before an operation can start, and retain the original side-effect failure after a clean rerun.

### Changed

- **Model-route maintenance** ([model playbook](reference/model-playbook/README.md#maintain-model-routes-as-one-change)): separate discovery from activation, inspect every consumer, preserve unrelated configuration, and verify the selected runtime after a switch. This targeted refresh covers one mapped public directory; its example roster is unchanged.

The [documentation evaluation](reports/evals/2026-10-31-test-isolation-and-model-maintenance.md) records eight manual cases and untested behavior. This update publishes no private records, live configuration, or switching implementation.

## 2026-10-29

### Added

- **Reports that preserve search repairs** ([self-improvement guide](docs/self-improvement.md#62-keep-task-reports-from-reintroducing-search-defects)): reference maintained identifiers, keep exact reproduction inputs outside the searched collection, and check narrow exceptions without treating them as a repair.

### Changed

- **Search evaluation evidence** ([evaluation template](reference/skill-change-eval-template.md#evidence-for-search-or-retrieval-changes)): distinguish source, publication, retrieval, and evaluation failures; verify the content used by search; and retain individual passing cases. This refresh covers one mapped public artifact.

The [documentation evaluation](reports/evals/2026-10-29-search-reporting-and-publication.md) records manual cases and the behavior left untested. No live search code, private identifiers, or source records are included.

## 2026-10-27

### Added

- **Dependencies for documented commands** ([self-improvement guide](docs/self-improvement.md#60-keep-documented-commands-in-the-dependency-inventory)): derive support from maintained instructions, check the active interpreter, and distinguish import success from command compatibility.
- **Optional-input time limits** ([self-improvement guide](docs/self-improvement.md#61-bound-optional-inputs-and-preserve-missing-data-reasons)): preserve missing-data reasons, prove the stalled operation started, and separate local tests from scheduled acceptance.

### Changed

- **Writing-rule severity** ([writing skill](skills/avoid-ai-writing/SKILL.md#separate-cosmetic-warnings-from-substantive-problems)): classify two cosmetic formatting rules as warnings while retaining rendering checks and aggregate thresholds. This refresh covers one mapped skill directory.

The [evaluation](reports/evals/2026-10-27-dependencies-timeouts-and-formatting.md) records manual documentation cases and executable rule-table checks. No runtime or private writing samples are included.

## 2026-10-25

### Added

- **Fixed reproduction windows** ([self-improvement guide](docs/self-improvement.md#58-preserve-the-time-window-that-reproduces-a-failure)): distinguish a repaired failure from an expired observation window, and keep later scheduled verification separate.
- **Operation-specific access** ([self-improvement guide](docs/self-improvement.md#59-verify-access-to-the-requested-operation)): distinguish denied reads from empty results and preserve the age and limits of historical fallback data.

### Changed

- **Recommendation time horizons** ([agent prompt template](reference/agent-prompt-template.md#state-the-recommendations-time-horizon)): name the period a recommendation must serve and the assumptions that need rechecking. This refresh covers one mapped public artifact.

The [documentation evaluation](reports/evals/2026-10-25-fixed-windows-and-access.md) records ten manual cases and the behavior left untested. No runtime or installed skill changes are included.

## 2026-10-23

### Added

- **Stored scheduler results** ([self-improvement guide](docs/self-improvement.md#verify-the-stored-scheduler-result)): distinguish review findings from failed jobs, inspect transformed status messages, and state the limits of report-shaped error detection.
- **Known diagnostic failures** ([self-improvement guide](docs/self-improvement.md#track-a-known-defect-without-calling-it-fixed)): keep stricter failures visible with an owner and clearing condition, validate saved evidence, and separate check implementation from system repair.

### Changed

- **Procedures in agent prompts** ([prompt template](reference/agent-prompt-template.md#write-procedures-with-conditions-and-completion-checks)): use numbered steps with conditions, actions, and observable completion checks. This refresh covers one mapped public artifact. No installed skill or runtime setting changes.

The [documentation evaluation](reports/evals/2026-10-23-scheduler-results-and-owned-defects.md) records twelve manual cases and the behavior left untested.

## 2026-10-21

### Added

- **Generated-file exceptions** ([self-improvement guide](docs/self-improvement.md#57-keep-generated-file-exceptions-narrow)): classify each matched file, keep instructions and source code under review inside generated directories, and report exceptions and limits.

### Changed

- **Writing-review candidates** ([pattern reference](skills/avoid-ai-writing/patterns/v4-emerging.md#2026-10-21-generalized-writing-review-candidates)): add unsupported crowd contrasts, unmeasured analogy contrasts, and decorative claim openers. Examples are synthetic. This refresh covers one mapped public artifact and does not install detector rules.

The [documentation evaluation](reports/evals/2026-10-21-generated-exceptions-and-writing-patterns.md) records twelve manual cases and the behavior left untested.

## 2026-10-19

### Added

- **Distinct delivery states** ([self-improvement guide](docs/self-improvement.md#distinguish-unsent-uncertain-and-confirmed-delivery)): distinguish unsent summaries, uncertain sends, and confirmed delivery without an identifier. Require complete destination history before a resend and retain the original scheduled date across retries.

### Changed

- **Review findings with evidence and impact** ([agent prompt template](reference/agent-prompt-template.md#report-findings-with-impact-and-confidence)): report supported findings across severity levels, separate confidence from consequence, and keep uncertain concerns explicit. This refresh covers one mapped public artifact. No runtime or installed skill changes are included.

The [documentation evaluation](reports/evals/2026-10-19-delivery-states-and-review-findings.md) records nine manual cases and the behavior left untested.

## 2026-10-17

### Added

- **Changing search inputs** ([Self-Improvement §55](docs/self-improvement.md#record-changes-to-the-data-being-searched)): record live source changes, repeat comparisons, retain unresolved differences, and report exclusions without hiding the original results.
- **Optional integrations** ([Self-Improvement §30](docs/self-improvement.md#test-optional-integrations-when-enabled)): verify the enabled path separately from the default restriction and keep unfinished implementation distinct from missing live evidence.

### Changed

- **Structure, voice, and meaning review** ([writing skill](skills/avoid-ai-writing/SKILL.md#separate-structure-and-voice-revisions)): separate the two revision passes, preserve the supporting facts, and distinguish public articles from operational reports. This refresh covers one mapped public artifact; no runtime or installed skill changes are included.

The [documentation evaluation](reports/evals/2026-10-17-changing-inputs-and-meaning-checks.md) records twelve manual cases and the behavior left untested.

## 2026-10-15

### Added

- **Implementation and live completion** ([Self-Improvement §22](docs/self-improvement.md#separate-implementation-completion-from-live-deployment)): give implementation-only work separate acceptance criteria when service deployment remains deferred.
- **Comparable test evidence** ([Self-Improvement §55](docs/self-improvement.md#55-compare-individual-results-on-verified-inputs)): verify the actual inputs, report individual gains and losses, and characterize unstable cases before changing the implementation.
- **Repeated search labels** ([Self-Improvement §56](docs/self-improvement.md#56-keep-repeated-search-labels-from-multiplying-evidence)): limit duplicate alias contributions without changing unrelated scoring behavior.

### Changed

- **Constructive delegation instructions** ([agent prompt template](reference/agent-prompt-template.md#give-positive-instructions-and-invite-supported-disagreement)): state the desired actions, retain hard boundaries, and invite evidence-based disagreement. This refresh covers one mapped public artifact; no installed skills or runtime settings change.

The [documentation evaluation](reports/evals/2026-10-15-live-completion-and-comparison-evidence.md) records twelve manual cases and what remains untested.

## 2026-10-13

### Added

- **Release requirements and comparison baselines** ([Self-Improvement §15](docs/self-improvement.md#keep-release-requirements-separate-from-comparison-baselines)): preserve explicit release minimums when a fresh comparison shows that a defect predates the candidate, and limit claims from rejected-build checks.
- **Complete-entry review** ([Self-Improvement §54](docs/self-improvement.md#54-review-the-full-entry-before-adding-a-lesson)): compare new lessons with the full record, retain only missing details, and verify a later successful run before claiming that resolved items stay resolved.

### Changed

- **Supervised implementation and verification** ([model guide](reference/model-playbook/models/gpt-6-astra.md#separate-supervised-implementation-from-verification)): align one model-specific guide with the existing effort guidance. Only this guide is refreshed; other source differences remain for review. No runtime changes or new skills are included.

The [documentation evaluation](reports/evals/2026-10-13-release-requirements-and-complete-records.md) records nine manual cases and the behavior left untested.

## 2026-10-11

### Added

- **Full-report preservation** ([Self-Improvement §52](docs/self-improvement.md#52-keep-small-test-runs-from-replacing-full-reports)): give selected-check runs separate reports and coverage records, and verify that full reports remain unchanged.
- **Executable setup examples** ([Self-Improvement §53](docs/self-improvement.md#53-execute-published-setup-examples-from-a-fresh-folder)): check prerequisites, redirection, timeout results, and copied guides using a fresh folder.

### Changed

- **Coding completion evidence** ([agent prompt template](reference/agent-prompt-template.md#coding-completion-blocks)): provide reusable blocks that separate implementation, runtime validation, and handoff. This refresh covers one mapped artifact; no new skills or runtime changes are included.

The [documentation evaluation](reports/evals/2026-10-11-report-scope-and-executable-examples.md) records twelve manual cases and the behavior left untested.

## 2026-10-09

### Added

- **Whole-process waiting limits** ([Self-Improvement §50](docs/self-improvement.md#50-verify-waiting-limits-across-the-whole-process)): include output readers in deadline tests and distinguish finished components from a finished job.
- **Reliable search-result reporting** ([Self-Improvement §51](docs/self-improvement.md#51-keep-failed-searches-separate-from-empty-results)): validate request support, returned identities, response format, and pagination before declaring an empty result.

### Changed

- **Complete draft retention** ([writing skill](skills/avoid-ai-writing/SKILL.md#retain-drafts-that-passed-review)): preserve passing drafts as well as rejected ones, keep separate attempts, and retain private text outside the public repository. This refresh covers one mapped artifact; no new skills or runtime repairs are included.

The [documentation evaluation](reports/evals/2026-10-09-waiting-results-and-draft-retention.md) records twelve manual cases and the behavior left untested.

## 2026-10-07

### Added

- **Final-outcome measurement** ([Self-Improvement §48](docs/self-improvement.md#48-measure-the-final-outcome-of-a-multi-step-process)): separate component scores from final output coverage, inspect intermediate failures, and limit conclusions from synthetic data.
- **Source authority in retrieval** ([Self-Improvement §49](docs/self-improvement.md#49-keep-generated-summaries-below-their-supporting-sources)): preserve supporting-source priority when generated summaries score higher, and distinguish an ordering repair from unresolved duplicate scoring.

### Changed

- **Evidence requirements for delegated work** ([agent prompt template](reference/agent-prompt-template.md#declare-the-evidence-behind-factual-claims)): declare permitted sources, citation requirements, unsupported claims, and the result the reader needs. This refresh covers one mapped public artifact; no new skills are included.

The [documentation evaluation](reports/evals/2026-10-07-outcome-evidence-and-source-authority.md) records ten manual cases and the runtime behavior left untested.

## 2026-10-05

### Added

- **Worker evidence before cleanup** ([Self-Improvement §46](docs/self-improvement.md#46-collect-worker-results-before-deleting-the-worker)): collect host-generated results after completion, preserve evidence, and test when records are unavailable.
- **Repeated-failure detection** ([Self-Improvement §47](docs/self-improvement.md#47-detect-repeated-failures-separately-from-overdue-work)): distinguish failure counts from overdue results, preserve uncertainty in incomplete history, and keep private inputs out of alerts.

### Changed

- **Historical-writing limits** ([writing skill](skills/avoid-ai-writing/SKILL.md#treat-past-writing-as-reference-material)): allow only supported cosmetic preferences, without treating recurring substantive mistakes as approved style. This targeted refresh covers one mapped public artifact; other differences remain for later review. No new skills or detection tools are included.

The [documentation evaluation](reports/evals/2026-10-05-worker-evidence-and-repeat-failures.md) records twelve manual cases and the runtime behavior left untested.

## 2026-10-03

### Added

- **Clear writing with unchanged facts** ([Self-Improvement §43](docs/self-improvement.md#43-make-clearer-writing-preserve-the-facts)): explain outcomes before internal names, review meaning separately from readability, and distinguish rule coverage from better writing.
- **Test isolation before import** ([Self-Improvement §44](docs/self-improvement.md#44-isolate-tests-before-loading-side-effecting-code)): block real commands before loading code, including older implementations that ignore test overrides.
- **Independent checks for unattended work** ([Self-Improvement §45](docs/self-improvement.md#45-check-unattended-work-without-relying-on-completion-messages)): verify destination artifacts on a schedule, recover missing work, and distinguish registration, notification delivery, and actual recovery.

### Changed

- **Audience-aware delegation** ([agent prompt template](reference/agent-prompt-template.md#match-instructions-and-results-to-their-readers)): separate executable agent instructions from understandable human-facing results. This refresh covers one mapped public artifact; no skills are ported in this cycle.

The [documentation evaluation](reports/evals/2026-10-03-clear-writing-and-safe-recovery.md) records twelve manual cases and the runtime behavior left untested.

## 2026-10-01

### Added

- **Worker-owned validation** ([Self-Improvement §41](docs/self-improvement.md#41-attribute-validation-to-the-worker-that-made-the-change)): distinguish complete write records from shared timestamps, preserve owned-file failures, and expose fallback limitations.
- **Retrieval source coverage** ([Self-Improvement §42](docs/self-improvement.md#42-measure-retrieved-sources-separately-from-matching-answers)): score source identity independently of answer matches, exclude abstention cases from the source denominator, and preserve measured misses under exceptions.

### Changed

- **Architecture and regression review** ([agent prompt template](reference/agent-prompt-template.md#check-architecture-and-known-regressions)): include targeted review of module boundaries and known failures before completion. This refresh covers one mapped public artifact; no skills are ported in this cycle.

The [documentation evaluation](reports/evals/2026-10-01-ownership-sources-and-review.md) records eleven manual cases and the runtime behavior left untested.

## 2026-09-29

### Added

- **Assertion failure controls** ([Self-Improvement §24](docs/self-improvement.md#prove-absence-assertions-through-the-main-runner)): prove that forbidden findings affect the main runner's diagnostics, counts, and exit status while preserving the default passing suite.
- **Retrieval feasibility** ([Self-Improvement §39](docs/self-improvement.md#39-check-data-coverage-before-building-a-retrieval-fix)): measure answer and link coverage before implementing a repair, then account for ranking and authority constraints.
- **Evidence-based context pruning** ([Self-Improvement §40](docs/self-improvement.md#40-trim-startup-instructions-from-observed-use)): review actual loaded instructions and session evidence, preserve discovery triggers, and separate token savings from unmeasured behavioral gains.

### Changed

- **Shared repository conventions** ([task workflow](reference/sop-agent-task-workflow.md#keep-repository-conventions-in-one-reference)): point task briefs to the maintained repository reference. This refresh covers one mapped public artifact; no skills are ported in this cycle.

The [documentation evaluation](reports/evals/2026-09-29-assertions-context-and-feasibility.md) records twelve manual cases and the runtime behavior left untested.

## 2026-09-27

### Added

- **Truthful dry-run evidence** ([Self-Improvement §37](docs/self-improvement.md#37-keep-dry-runs-from-creating-result-evidence)): keep shell redirection out of skipped capture paths and preserve the distinction between an absent measurement and a valid empty result.
- **Size checks at the writer** ([Self-Improvement §38](docs/self-improvement.md#38-check-shared-size-limits-at-the-writer)): check the combined input budget before reporting workflow success, while distinguishing detection from prevention.

### Changed

- **Shared-workspace safety** ([Self-Improvement §23](docs/self-improvement.md#23-keep-branch-changes-out-of-the-shared-workspace)): run baseline comparisons in isolation without stashing other writers' unfinished work.
- **Model-effort guidance** ([effort ladder](reference/model-playbook/effort-ladder.md#allocate-effort-by-failure-mode-and-phase)): distinguish uncertain approaches from missed edge cases and allocate effort separately to attended builds and verification. This is one targeted refresh within the mapped model-playbook artifact; other differences remain for later review.

The [documentation evaluation](reports/evals/2026-09-27-evidence-and-effort.md) records twelve manual walkthroughs and the behavior that remains untested.

## 2026-09-25

### Added

- **Write ownership at deadlines** ([Self-Improvement §35](docs/self-improvement.md#35-keep-ownership-of-writes-after-a-deadline)): stop and join a timed-out writer before restoring state, then verify recovery before returning failure.
- **Conservative quiet decisions** ([Self-Improvement §36](docs/self-improvement.md#36-make-quiet-decisions-preserve-the-normal-workflow)): retain the normal workflow when classification or input state is uncertain, and measure shadow decisions before enabling suppression.

### Changed

- **Delegation template** ([authorized work and verification](reference/agent-prompt-template.md#calibrate-authorized-work-and-verification)): carry forward task authorization, prepare reviewable decisions, and match verification effort to the changed behavior. This refresh covers one mapped public artifact.

The [documentation evaluation](reports/evals/2026-09-25-write-ownership-and-selection.md) records the synthetic walkthroughs and untested runtime behavior.

## 2026-09-23

### Added

- **Saved-identifier checks** ([Self-Improvement §17](docs/self-improvement.md#audit-saved-identifiers-where-instructions-teach-them)): validate the type, ownership, and lifecycle of IDs taught by reference documents. Keep read-only evidence separate from successful writes.
- **Delivery verification** ([Self-Improvement §31](docs/self-improvement.md#verify-complete-delivery-and-regenerate-retry-inputs)): read back all parts of long messages and regenerate next-period inputs when testing duplicate suppression.
- **Quoted-content notifications** ([Self-Improvement §33](docs/self-improvement.md#33-separate-quoted-names-from-notification-targets)): preserve quoted names while keeping intentional recipients and sender checks explicit.
- **Backup boundaries** ([Self-Improvement §34](docs/self-improvement.md#34-check-backup-boundaries-before-an-update)): check resolved link targets and verify dependent callers before relying on an archive for recovery.

### Changed

- **Model playbook: content lane → Opus 5.5** ([effort ladder](reference/model-playbook/effort-ladder.md#runtime-routes), [models.yaml](reference/model-playbook/models.yaml)): Opus 5.5 becomes the drafting primary for public-content / voice surfaces only (chain Opus 5.5 → Fable 5.1 high → GPT-6 Astra high), on operator direction after an 8-lane blind bake-off split 4–4 where it won the voice task but overran hard format caps. Every content prompt now states a count-before-returning length cap; style/AWDS gates and graders keep their models; main/default, Astra lanes, and the Opus 5 family backup are unchanged. Provisional pending n>=3 per prompt type.
- **Model playbook: Grok 4.7** ([effort ladder](reference/model-playbook/effort-ladder.md#council-third-seat), [models.yaml](reference/model-playbook/models.yaml), [`models/grok-4.7.md`](reference/model-playbook/models/grok-4.7.md)): Grok 4.7 replaces Grok 4.5 as the standing third council seat and resilience fallback #2 on operator direction. Grok 4.5 becomes comparison-only (`grok45`); Grok 4.6 is skipped. Provisional pending an n>=3 third-seat re-test.
- **Delegation verification scope** ([agent prompt template](reference/agent-prompt-template.md#long-horizon-goal-spec)): declare check paths separately from editable paths, make shared-fixture reads explicit, and distinguish a written contract from launcher enforcement. This refresh covers one mapped public artifact.

The [documentation evaluation](reports/evals/2026-09-23-identifiers-delivery-and-scope.md) records the manual cases and untested runtime behavior.

## 2026-09-21

### Added

- **Interrupted-job recovery** ([Self-Improvement §31](docs/self-improvement.md#31-recover-interrupted-jobs-from-verified-effects)): distinguish attempts from external actions, reconcile uncertain delivery before retrying, and test interruptions between destination acceptance and local receipt storage. A receipt alone is not a guarantee against duplicate publication.
- **Configuration comparison contracts** ([Self-Improvement §32](docs/self-improvement.md#32-define-what-must-match-before-comparing-configuration)): define byte-level versus functional comparison in advance, preserve generated metadata in evidence, and keep unrelated defects open.

### Changed

- **Observable acceptance criteria** ([agent prompt template](reference/agent-prompt-template.md#turn-vague-requirements-into-checks)): refresh one mapped public artifact with worked parser, performance, and documentation examples from its source. Examples identify required evidence without claiming that checks ran.

[Documentation evaluation and untested surfaces](reports/evals/2026-09-21-retry-boundaries-and-contracts.md).

## 2026-09-19

### Added

- **Fixture evidence limits** ([Self-Improvement §30](docs/self-improvement.md#30-separate-fixture-tests-from-live-evaluation)): distinguish synthetic, replayed, and live results, keep simulated metrics out of adoption decisions, and leave required live acceptance open.

- **Known-defect exceptions** ([Self-Improvement §29](docs/self-improvement.md#29-keep-known-defect-exceptions-separate-from-acceptance)): bind a temporary exception to the exact rejected work and its latest review. A recurring check can acknowledge the defect without accepting the task.

- **Preserved run evidence** ([Self-Improvement §27](docs/self-improvement.md#27-preserve-evidence-and-check-the-exact-run)): prevent same-day overwrites, pass the exact returned artifact path downstream, and verify current-run identity, empty outcomes, and quality verdicts separately.
- **Check completion and coverage** ([Self-Improvement §28](docs/self-improvement.md#28-count-completed-checks-separately-from-passing-checks)): distinguish a completed negative verdict from an unavailable measurement, and require the full expected check inventory before an all-clear.

### Changed

- **Post-build review** ([agent prompt template](reference/agent-prompt-template.md#post-build-validation)): give an independent reviewer the criteria, changed artifacts, handoff, and test evidence; report missing review or live verification without claiming automatic enforcement. This refresh covers one mapped public artifact. [Read the documentation evaluation for evidence and limitations](reports/evals/2026-09-19-fixture-evidence-and-review.md).
- **Model-update acknowledgements** ([effort ladder](reference/model-playbook/effort-ladder.md#weekly-model-freshness-check)): acknowledge only an exact version pair, keep later releases visible, and report missing catalog evidence as incomplete coverage. This refresh covers one mapped public artifact. [Documentation evaluation](reports/evals/2026-09-19-bounded-exceptions.md).
- **Measurement failure reporting** ([Self-Improvement §25](docs/self-improvement.md#25-recover-the-measurement-without-changing-the-score)): group missing-score consequences under their cause without suppressing genuine failures from valid measurements.
- **Execution-plan verification** ([ExecPlan template](reference/execplan-template.md)): label automated checks, independent review, and human sign-off with their required evidence. The labels are a planning convention; runner enforcement must be implemented and tested separately. This refresh covers one mapped public artifact.

[Documentation evaluation and untested surfaces](reports/evals/2026-09-19-evidence-and-verification.md).

## 2026-09-17

### Changed

- **Optional attachment failures** ([Self-Improvement §21](docs/self-improvement.md#keep-optional-attachment-failures-local)): keep a completed message read usable, report individual file failures, and restrict credentials to their authorized provider.
- **Run-record safeguards** ([agent prompt template](reference/agent-prompt-template.md#compile-the-request-before-delegating)): keep raw prompts out of process arguments and lifecycle records, reject duplicate launches, and make recovery inspection read-only. This refresh covers one mapped public artifact.

### Added

- **Measurement recovery** ([Self-Improvement §25](docs/self-improvement.md#25-recover-the-measurement-without-changing-the-score)): bound transient read-only retries, clean up failed probes, and keep unavailable measurements separate from behavioral scores.
- **Timeout diagnosis** ([Self-Improvement §26](docs/self-improvement.md#26-diagnose-timed-out-work-from-its-transcript)): classify from session evidence and distinguish an applied repair from a completed reliability observation period.

[Documentation evaluation and untested surfaces](reports/evals/2026-09-17-failure-boundaries-and-run-records.md).

## 2026-09-15

### Added

- **Repair outdated regression checks** ([Self-Improvement §24](docs/self-improvement.md#24-repair-regression-checks-against-the-current-contract)): preserve the property under test when runtime contracts change, distinguish valid failure receipts from successful work, and leave unresolved failures visible.
- **Service activation evidence** ([Self-Improvement §22](docs/self-improvement.md#22-verify-service-activation-before-grading-a-change)): distinguish missing inspection tools from absent services, verify activation before grading, and invalidate results collected against the wrong process.
- **Shared-workspace branch protection** ([Self-Improvement §23](docs/self-improvement.md#23-keep-branch-changes-out-of-the-shared-workspace)): isolate task branches, check the shared checkout and related worktrees, and distinguish warning hooks from enforcement.

### Changed

- **Task completion evidence** ([agent workflow](reference/sop-agent-task-workflow.md#3-complete)): surface the existing eval requirement in the completion checklist and require an owner plus due date for deferred verification. This refresh covers one mapped public artifact. [Documentation evaluation](reports/evals/2026-09-15-check-contracts-and-workflow.md).
- **Session handoffs** ([agent prompt template](reference/agent-prompt-template.md#record-what-the-next-session-needs)): carry discoveries, all changed files, cross-system effects, actionable remaining work, and verification results in a durable record. This refresh covers one mapped public artifact.

[Documentation evaluation and untested surfaces](reports/evals/2026-09-15-activation-branches-and-handoffs.md).

## 2026-09-13

### Added

- **Command help without side effects** (`docs/self-improvement.md` §19): parse arguments before work, reject invalid selections, and keep focused diagnostics from sending alerts.
- **Fresh-checkout dependencies and durable evidence** (`docs/self-improvement.md` §20): review untracked runtime dependencies, test ignore rules against fixtures and disposable output, and retain deferred inventories.
- **Validated attachment downloads** (`docs/self-improvement.md` §21): check response type and length before saving, distinguish skips from failures, and preserve output when the feature is off.

### Changed

- **Steer existing child runs** (`reference/agent-prompt-template.md`): resolve stable handles before messaging, identify repeated corrections, and inspect existing output before replacing a missing worker. This refresh covers one existing public template; runtime-specific wrappers remain outside the port.

[Evaluation and untested surfaces](reports/evals/2026-09-13-tool-contracts-and-child-steering.md).

## 2026-09-11

### Changed

- **Model-routing example refreshed** (`reference/model-playbook/`): Fable 5.1 remains the general default; GPT-6 Astra replaces retired coding and review routes. Current guidance separates task-specific effort, cross-provider fallback, and comparison-only models. [Evaluation](reports/evals/2026-09-11-model-playbook-refresh.md).

### Added

- **Verify returned record identity** (`docs/self-improvement.md` §17): match the full identifier and relevant scope, require one result, and use only its verified stable ID downstream.
- **Coordinate shared settings edits** (`docs/self-improvement.md` §18): detect intervening writers before applying or restoring a snapshot, verify intended fields, and distinguish a client-side revision check from an atomic update. [Evaluation for both lessons](reports/evals/2026-09-11-identity-and-shared-state.md).

## 2026-09-09

### Added
- **Golden fixtures are controlled evidence** (`docs/self-improvement.md` §16) separates the claim under test from its citation, allows citation-only repair only when the same fact survives in a canonical source, leaves vanished facts unresolved for review, derives denominators from the fixture, and classifies stale provenance as an evaluator fault before any model or threshold tuning. The three-case procedure eval is in `reports/evals/2026-09-09-eval-fixture-integrity.md`.

## 2026-09-07

### Changed
- **Emerging voice-pattern refresh** (`skills/avoid-ai-writing/patterns/v4-emerging.md`) adds three candidate checks for recurring corpus drift: recycling one credential as proof for unrelated claims, repeating a confession-shaped reversal, and ending first-person receipts with generic open questions. They remain observation-only candidates and do not affect publish verdicts until fresh recurrence justifies promotion. Synthetic positive and boundary cases are documented in `reports/evals/2026-09-07-awds-emerging-pattern-refresh.md`.

## 2026-09-05

### Changed
- **Pre-build alignment review** (`reference/agent-prompt-template.md`) adds a read-only check between writing an implementation brief and starting the build. It checks requirement traceability, file paths, constraint conflicts, run size, and verification coverage, then cites the smallest correction for each mismatch. The three-case instruction-coverage eval is in `reports/evals/2026-09-05-pre-build-alignment-review.md`.

## 2026-09-03

### Changed
- **Fable 5.1 is the primary model route** (`reference/model-playbook/`) — main sessions and routine agent work now start on Fable 5.1 at medium effort, GPT-5.6 Sol owns the backup/review/coding lane, and Opus 4.8 is retained only as a retired prompting reference. The Fable guide and overlay include the 5.1 migration hazards: conversation-bound thinking blocks, weaker implicit tool batching, quieter long-run progress, and lower retrieval at low effort.

### Added
- **Executable routing-drift guard** (`scripts/validate-model-playbook.mjs`) — a zero-dependency validator now rejects missing model references, retired or experimental models in production intents, duplicate aliases, missing prompt guides, invalid effort maps, and stale main-route documentation. Its four-fixture self-test and the model-switch comparison are documented in `reports/evals/2026-09-03-fable51-routing-refresh.md`.

## 2026-08-31

### Added
- **Source-aware summarization skill** (`skills/summarize/`) — routes article, document, podcast, and video requests to the `summarize` CLI, keeps full extraction distinct from summarization, and treats incomplete transcripts as gaps to disclose rather than text to invent. The public port is provider-neutral and includes supported commands for web pages, local files, and timestamped YouTube transcripts. Validated in `reports/evals/summarize-skill-port-2026-08-31.md`.

## 2026-08-29

### Changed
- **Memory writes now have a trust receipt** (`docs/memory-system.md`) — canonical file edits and derived retrieval state advance together through validation, a before/after hash journal, atomic apply, rebuild, and verification. The pattern also requires a bounded adoption path so fail-closed bypass detection cannot strand the index on stale truth.
- **Temporary handoffs expire** (`docs/memory-system.md`) — short session-resume phrases live in a canonical registry with exact matching, registration dates, expiry, consume-on-use cleanup, and a deterministic sweep instead of decaying in daily notes.
- **Prompt constraints name both the boundary and the likely miss** (`reference/agent-prompt-template.md`) — the public prompt template now separates hard negative constraints from known failure modes, helping executors avoid a technically complete artifact that is wrong for its audience. Validated in `reports/evals/2026-08-29-memory-integrity-and-prompt-constraints.md`.

## 2026-08-27

### Changed
- **Long-horizon goal specs** (`reference/agent-prompt-template.md`) — multi-turn work now gets an explicit scope fence, required side effects, exact verification, invariants, bounded stop rules, and stable sources of truth for recovery. This keeps persistence from becoming scope drift and makes the finish state observable. Validated in `reports/evals/2026-08-27-long-horizon-goal-spec.md`.

## 2026-08-25

### Changed
- **Durable writing baseline for model overlays** (`reference/model-playbook/overlays/`) — every main-model overlay now carries the same compact rule for durable text: lead with the point, put conditions before instructions, use active voice and present tense, keep terminology consistent, and remove unexplained shorthand. Surface-specific voice guides still take precedence. The refresh also replaces product-specific design examples with reusable technical and enterprise guidance. Validated in `reports/evals/2026-08-25-model-overlay-writing-baseline.md`.

## 2026-08-23

### Changed
- **Risk-specific eval requirements** (`reference/skill-change-eval-template.md`) — guardrails now require an explicit false-alarm cost and owner, while human-facing writing changes require fixed golden exemplars and a stable rubric instead of relying on paired rewrites alone. This makes the evaluator check the failure mode that matters for each surface: alert fatigue for automated gates and absolute quality for subjective writing. Validated in `reports/evals/2026-08-23-risk-specific-eval-requirements.md`.

## 2026-08-16

### Changed
- **Strongest-tested-default routing** (`reference/model-playbook/effort-ladder.md`) — routine ticket and agent execution now starts on Fable 5 medium, with GPT-5.6 Sol and Kimi as cross-provider fallbacks. The reusable rule is broader than this roster: do not reserve your strongest reliable reasoning route for emergencies while quietly taxing every normal task with a weaker default. Keep cheap models in explicit fast/bulk lanes, and use the strongest tested route for work that owns an outcome. The linked eval (`reports/evals/2026-08-16-strongest-tested-default-routing.md`) matched baseline quality at 13.8% fewer reported tokens across seven paired task classes.

## 2026-08-03

### Added
- **A run's status is separate from the work it did** (`docs/self-improvement.md` §14) — a tool-heavy scheduled agent run can report `error` ("couldn't generate a response") while all of its commits, messages, and state edits already landed. The cause is structural, not a crash: the agent's final turn ended on a tool call or thinking block with no closing plain-text message, so the wrapper had nothing to return and marked the turn empty. Documents the fingerprint (no correlation with token volume, not a timeout, output tokens are non-zero, model fallbacks never fire because empty-terminal-content isn't a provider error) and the two fixes cheapest-first: require a terminal plain-text line on every path in the prompt (purely additive, can't regress the work), then reduce terminal-turn pressure (lower thinking effort / a runtime "require final text" retry). Generalizes §10 from the other direction — there a green self-report is untrustworthy because the work might not have happened; here a red run status is untrustworthy because the work did happen. A run's exit state and its side effects are separate facts.

## v0.5.0 — 2026-07-27

The proof-and-execution release. The public model playbook is resynced with the live stack (`effort-ladder.md`, per-model prompt guides, updated overlays and orchestration routing, a Fable long-horizon pack), and four production skills ship sanitized for reuse: `cross-review`, `night-work`, `coding-agent`, and `loop-watcher`. The harness set matured — the night-work pipeline now survives a dead orchestrator via an external finalizer, and the regression suite, six-axis eval scorecard, and "no eval = not Done" skill gate are wired in. Adds agent observability (`trace → usage → scorecard → report` with a zero-dependency morning report), memory promotion (the dreaming pass) plus reusable templates, and ~13 distilled field-tested pattern docs landed since v0.4. Dated entries below carry the detail.

## 2026-07-27

### Changed
- **Model Playbook refresh** (`reference/model-playbook/`) — brought the public playbook back in sync with the live stack after ~3 months of drift. Rebuilt the roster around **Opus 4.8 medium** as the default orchestrator with a cross-provider fallback chain (Opus → GPT-5.6 Sol → Kimi K3), **Fable 5** as the hard-autonomous/long-horizon primary, GPT-5.6 Sol as reviewer/coding, Grok 4.5 as specialist escalation, Gemini 3.5 Flash as fast/bulk-only, and GLM 5.2 as experimental-only. New `models.yaml` (v13), `orchestration-strategy.md` routing table + decision tree, and per-model prompt files (`opus`, `fable`, `gpt-5.6`, `grok-4.5`, `kimi-k3`, `gemini-3.5-flash`, `glm-5.2`) plus refreshed `overlays/` (`main-opus`, `main-fable`, `main-gpt54`).

### Added
- **Ported four flagship execution/improvement skills from the live workspace** (`skills/`), sanitized and generalized so another OpenClaw user can install and adapt them:
  - **`cross-review`** — cross-model review handle (opposite family reviews the build), vended in full with its prompt template + per-family nudge blocks. Grades every acceptance criterion with `file:line` evidence and requires an *untested surface* section on every verdict.
  - **`night-work`** — overnight autonomous build loop: bounded task → verify → log → next, with lane-based model routing (strong-autonomous / coding-fallback / fast-bulk-only) and hard stop conditions.
  - **`coding-agent`** — bash-first delegation to Codex/Claude Code (PTY for Codex, `--print` for Claude Code), plus the mechanical *delegate-or-declare* cumulative-edit trigger that stops interactive sessions from drifting into inline editing.
  - **`loop-watcher`** — pattern scaffold for scouting external agent loops: read-only source adapters, a shared content-addressed seen-ledger, a deterministic 5-class rubric, an inventory relevance map, and a draft-only formatter that never auto-files or posts. Harness scripts are operator-specific and intentionally not vended; the skill specifies the five reusable parts instead.
- **`effort-ladder.md`** — single source of truth for effort levels (xhigh/high/medium/low/max) and the default routing chain, with guardrails on which lanes each model may enter.
- **`fable-operating-pack.md`** — a prompt library for long-horizon autonomous work (a pre-discovery prompt + 13 task templates), adapted from Every's public Fable 5 pack to an OpenClaw-style harness.
- **`models/fable.md`** — Fable 5 prompting and long-horizon constraints, including the reasoning-extraction hazard, effort/`max_tokens` pairing, orchestration patterns, and field-tested usage notes.
- **`overlays/main-fable.md`** — main-session behavior when driving Fable: reasoning handling, automatic task-entry compiler, sub-agent fan-out governor, and durable execution/recovery discipline.
- **`goal-loop-vasilescu-second-brain.md`** — an annotated reference exemplar of a well-structured Codex `/goal` spec (orientation-first, hard checkpoints, resumable state, deterministic validation gates).

### Removed
- Retired/superseded per-model files: `models/gpt-5.4.md`, `models/gemini-3.1-pro.md`, `models/glm-5.1.md`, `models/sonnet-4.6.md`, and `models/haiku-4.5.md` — replaced by the current roster above (Sonnet prompting now folds into `models/opus.md`; Haiku and Gemini Pro are retired routes).

## 2026-07-25

### Added
- **Where a guardrail's enforcement lives** (`docs/harness/regression-suite.md`) — an executable check only holds where you wire it, and the obvious spot is a trap. A pre-commit script dropped in `.git/hooks/` is untracked per-clone git metadata: it vanishes on a fresh clone, never reaches CI, and silently does nothing for every contributor who skipped your setup step — you get a green board and zero enforcement, which is worse than no hook because now you trust one. Four rules turn a check into one that actually holds: (1) **commit the hook into the tree** (`.githooks/pre-commit` + an idempotent installer that points `core.hooksPath` at it) so it ships with the repo instead of living in private metadata; (2) **back it with a CI gate** running the same check module on push — the local hook is fast feedback, CI is the gate that holds because it runs whether or not anyone installed the hook, and when they disagree CI wins; (3) **fail closed** — when the check can't run (unreadable blob, missing tool, incomplete parse) it must block, never wave through, because a guard that fails open silently converts "I couldn't check" into "looks fine"; (4) **check the staged index, not the working tree**, so you gate exactly the bytes that will land rather than a cleaner version sitting on disk. Companion discipline — **detect, don't silently repair**: a guard that auto-rewrites source turns a loud reviewable failure into a silent mutation the author never sees, and corrupts the thing it protects when its fix is wrong; report the offense, exit non-zero, let a human edit, and reserve auto-repair for outputs you fully own. Generalizes: enforcement is a property of *where the check is wired*, not whether the check exists — two points (tracked local hook + CI) sharing one module, tracked one authoritative, is the shape that can't be skipped by forgetting to install it.

## 2026-07-23

### Added
- **Don't ship a skill without an eval** (`docs/harness/skill-evals.md`, wired as the 5th harness pattern) — the executable end of a "no-eval = not Done" gate, aimed one level up from the regression suite: instead of turning prose guardrails into assertions, it turns "this skill triggers correctly and says the right thing" into a check that runs *before* the skill ships. Load-bearing insight: a skill's trigger point is a boundary that drifts silently — a clarifying description edit drops the word that made it fire, an overlapping new skill steals a prompt — and the regression only shows up as the agent quietly failing to load (or wrongly loading) it, found weeks later from a bad answer. The eval locks two distinct things: the **trigger boundary** (fires on prompts it owns, stays silent on adjacent prompts it doesn't — over-triggering is as much a bug as under-triggering, and most people only write the happy cases) and the **content guarantee** (when it does fire, the response contains the right SDK/pattern and avoids the deprecated one, via cheap `present`/`absent` regex asserts). Four trust rules: (1) load the skill in **isolation** — never let the runner see prior eval outputs or run logs, or the agent "passes" by pattern-matching its own history; (2) **derive trigger signals from the live skill file** at run time, not hardcoded, so a dropped trigger term turns the eval red automatically and the eval guards the exact text that ships; (3) **score outcomes not paths** — 3-6 trials per case, majority vote, never assert "loaded on turn 1" (rigid path asserts flake and train people to ignore the suite); (4) keep the **LLM judge optional and lazy** so the deterministic base run needs no live model call and gates CI free and fast. Non-zero exit on failure is the whole point — it lets the eval gate a pre-commit hook or completion sweep, turning "I updated the skill" from a claim you take on faith into a three-step contract (write happy+negative cases, run green, link the artifact). Generalizes: the eval doesn't prove a skill is good, it proves the skill still fires where it should, stays quiet where it shouldn't, and says the non-negotiable things when it speaks — that's the floor, and shipping without it is shipping blind.

## 2026-07-21

### Added
- **Tier your alerts by blast radius** (`docs/self-improvement.md` §12) — how a self-monitoring loop (dependency drift, config skew, expiring creds, disk) earns attention instead of training its operator to ignore it. A monitor that fires on every trivial change is worse than none: it teaches you to skim past the one alert that mattered. Three moves turn a flat "here's everything out of date" dump into signal — (1) **tier by blast radius**: split what you watch into *auto-safe* (a headless agent may act, smoke-test, move on) vs *decision-only* (never autonomous — the runtime/package-manager/anything forcing a supervised restart), where the tier is a property of the *thing* not this change, and decision-only items surface with a reason-to-upgrade attached; (2) **gate on a threshold so trivial churn stays silent** — define "trivial" and make the monitor genuinely quiet (exit clean, send nothing) when everything is, because silence is a valid, informative output; (3) **let a real signal punch through** — a live security advisory or hard dependency forces even a trivial item to flag, on a narrow time-bounded window. Plus two honesty disciplines: surface untracked items in a visible bucket (so the policy list gets maintained, not silently outgrown) and ship an actionable payload (exact upgrade command / reason-to-decide) behind a fixture-driven `--selftest`. Generalizes the observability honesty rule: a monitor earns attention by being quiet when it should be — crying wolf on every patch bump isn't vigilance, it's teaching the operator not to listen.

## 2026-07-19

### Added
- **The generator is not the grader** (`docs/self-improvement.md` §11) — the companion to §10's mechanical done-gate, for the subjective case (voice, taste, tone) where no `ast.parse` exists. Load-bearing rule: **an agent may not be the final judge of its own subjective quality** — where no mechanical assertion is possible, the verdict comes from an independent signal (the human's actual reply, a shipped-vs-rejected outcome, a separate evaluator that never saw the drafting step), never from the producer self-scoring. The tell is the self-certifying headline ("quality wasn't the gap") emitted by the very component under review, which lets a correction go uncaptured while the next cycle invents a fresh externalizing theory. Practices: treat the verdict as an input not an output, read the real feedback and the real output before diagnosing, persist corrections to a durable ledger the producer reads every run, and cross-reference sibling loops instead of grading in isolation. Generalizes: a green self-review is worth as much as a green self-report — nothing, until an independent signal confirms it.

## 2026-07-17

### Added
- **When the orchestrator itself dies** (`docs/harness/night-work-pipeline.md`) — extends the night-work pipeline past its "agent reaches the completion sweep" assumption to the nastier case where the orchestrator crashes mid-flight and cannot run its own finalizer. Load-bearing rule: **a completion guarantee must live outside the thing it guards.** Ship two external, orchestrator-independent checks on their own schedule: an idempotent `mark-failed --if-running` finalizer that heals markers stuck at `running` past a staleness window (no-op once terminal), and a launch-confirmation sweep that fails loudly and names any planned unit that produced neither a log nor a recorded skip (the silent-drop case invisible to checks that only inspect units that ran). Traps: a start-time process id is the launcher, not the work, so use marker freshness for liveness; and build the sweep with witnessed red→green evidence plus pos/neg self-tests, or a finalizer that never fires just looks like coverage. Generalizes: any autonomous agent that can die silently needs an external observer to close its books.

## 2026-07-15

### Added
- **The dispatch contract** (`docs/night-work.md`) — hardens unattended background-job handoff so a run can never report green while doing nothing. Six rules: write a liveness receipt before any external side effect (so QA can tell never-started from started-and-failed), forbid detached `nohup`/`&` launches in favor of supervised exec with recoverable process ids, pass agent prompts via files not shell quoting, make cross-model fallback part of the dispatch path rather than a manual retry, require a written build→next-stage handoff receipt, and alert on the first failed run instead of waiting for two. Encode it as a mechanical regression check so a skipped receipt or forbidden launch fails loudly.

## 2026-07-09

### Added
- **Make "done" falsifiable** (`docs/self-improvement.md` §10) — documents the discipline of turning a completion claim into machine-checkable assertions (file exists / parses / min-bytes / command exits 0) and gating every surface that reports "done" (agent wrappers, background crons, the chat loop) with the same verifier. The load-bearing rule: a red gate overrides a green agent — if the agent exited 0 but the check failed, the run is NOT done and the wrapper returns a distinct failure code. A cheap universal syntax-parse of every changed file kills the whole "literal `\n` / truncated file" class that reads clean in a diff and explodes at import. Every blocked claim logs to an append-only scorecard (system-vs-human catch rate). The proof it works is adversarial: watch it reject a deliberate fake-success. This is the executable end of the Toil/Anomaly graduation (§2).

## 2026-07-07

### Added
- **Absorb the pattern, not the dependency** (`docs/self-improvement.md` §9) — documents the discipline of reimplementing a useful third-party tool's *pattern* against your own primitives instead of installing the whole pack. Separate the idea (the transformation it performs) from the packaging (hosted service, plugin runtime, dependency tree, data-sharing boundary); if your standard stack can express the transformation, own it as a small portable script rather than importing an external failure mode. Not anti-external dogma — the point is to make it a choice, defaulting to absorption and only taking the dependency when the packaging itself is the hard part. Credit the source and record the choice so a future session doesn't re-import the dependency.

## 2026-07-01

### Added
- **Epistemic-pressure preflight** (`docs/content-engine.md`) — a cheap heuristic stop-sign that runs before the anti-AI-tell gate and refuses a draft carrying zero angle. Documents the general pattern: keep a versioned file of stated beliefs with stable ids so drafts anchor to a real position, force at least one non-consensus tag per piece, and treat the preflight as a bland-draft second-pass trigger — not a certifier of good takes. Catches the failure a voice gate never will: clean prose with no point of view.

## 2026-06-29

### Added
- **Regression → skill graduation (Toil vs Anomaly)** (`docs/self-improvement.md`) — documents when a guardrail belongs in the regression log (a *tripwire* that detects) versus an executable skill (a *procedure* that remediates). Mechanical/deterministic gaps graduate to a verified, self-checking skill on first occurrence; cognitive/judgment errors stay tripwires and escalate to an architectural gate on recurrence. The lever is executability, not the file. Established after the same sandboxed-git-commit failure was logged as 5+ separate regressions; model-council reviewed (Opus/Gemini/GPT-5.5).

## 2026-06-21

### Added
- **PRA-173 cadence recovery packet** — adds the human-facing message standard (`docs/human-facing-message-standard.md`), the cadence recovery eval (`reports/evals/2026-06-21-pra173-clawrari-cadence.md`), GitHub hygiene (`.github/workflows/ci.yml` plus issue templates), and an OpenClaw recovery note (`.openclaw/cadence-recovery-2026-06-19-pra173.md`). The packet restores the post-2026-06-19 cadence with a documented human-message rule, repo intake templates, and a lightweight CI gate that runs the harness selftests.

## 2026-06-18

### Added
- **Stacking loops pattern** (`docs/stacking-loops.md`) — documents composing nested feedback loops so quality compounds: a craft loop (generate → evaluate → diagnose → improve) inside a cross-model review loop inside a measured-gate (escape-rate) loop. Each loop emits a measurable signal the next consumes, lands those signals on the run trace, and inherits the "a metric you cannot read is null" rule. Argues stacking complementary loops beats adding parallel agents because the checks decorrelate and quality multiplies rather than sums. Cross-links `docs/observability.md` and `docs/harness/eval-scorecard.md`; linked from `docs/index.md` and `docs/harness/README.md`.

## 2026-06-15

### Added
- **Agent observability + morning report** (`docs/observability.md`) — documents the `trace → usage → scorecard → report` chain: trace every agent run, capture tokens/cost/durable artifacts, roll a window into the six-axis scorecard, and render one zero-dependency HTML page a human reads in two minutes. Covers the "green status is not success" framing, the run-trace data model, the metric-you-cannot-read-is-null rule, durable-artifact counting, and the morning-report contract. Extends `docs/harness/eval-scorecard.md`.
- **Observability templates** (`templates/observability/`) — reusable, sanitized scaffolds: `trace.schema.json` (JSON Schema draft-07 for one run record), `scorecard.template.json` (the roll-up contract the report renders), and `night-report.template.html` (self-contained, inline-CSS, offline-safe report skeleton with `{{PLACEHOLDER}}` tokens and repeat-block markers).
- **Memory promotion (the dreaming pass)** (`docs/memory-promotion.md`) — documents the graduated promotion path and the nightly consolidation step that reviews the day's log and graduates the few facts that matter into durable files. Covers the four-tier path, supersede chains, type and trust tags, decay, and the monthly deep pass.
- **Memory templates** (`templates/memory/`) — reusable scaffolds for the layered store: `MEMORY.md` (the index), `daily-log.md` (raw journal with type/trust tagging), `thematic-file.md` (promotion target with supersede chains and decay rules), and `promotion-checklist.md` (a runnable dreaming-pass checklist for night work). These join the existing `session-brief.md` and `subagent-ledger.md`.
- **Harness pattern set** (`docs/harness/`) — four reusable, dependency-free harness patterns ported from a running setup: the night-work pipeline (plan, build, test, completion sweep), the executable regression suite, the six-axis cross-agent eval scorecard, and the peer-blocker bridge. Indexed by `docs/harness/README.md`.
- **Harness scaffolds** (`scripts/`) — runnable, sanitized scaffolds, each with a `--selftest`: `night-work-pipeline.sh` (stage-hook pipeline with logging and a failure valve), `regression-check.mjs` (turns prose guardrails into machine-checkable assertions, Node builtins only), `eval-scorecard.mjs` (honest six-axis roll-up that never fabricates a score it cannot ground, Node builtins only), and `peer-blocker-watch.sh` (cross-agent deadlock watcher with dedup).
- **Sample regression spec** (`config/regression-suite.example.json`) — starter machine-checkable guardrail set for `regression-check.mjs`.

## 2026-06-13

### Added
- **`avoid-ai-writing` (AWDS) skill** (`skills/avoid-ai-writing/`) — the documented single source of truth for Clawrari's voice and anti-AI-tell rules. Ships `SKILL.md` (workflow, scoring rubric, variance rules, autoresearch loop) and a four-layer pattern set: `v1-lexical`, `v2-formatting`, `v3-structural`, `v4-emerging`, plus a skill `CHANGELOG.md`. (PRA-137)
- **`publish-pipeline` stub** (`skills/publish-pipeline/SKILL.md`) — publish-stage contract that defers to AWDS for all voice rules. (PRA-137)

### Changed
- Consolidated voice authority on AWDS: `bootstrap/templates/SOUL.md.tmpl`, `docs/content-engine.md` (Review + Learn stages), `docs/recipes/content-engine-setup.md`, `skills/README.md`, and the three content templates (`docs/content-engine/templates/*`) now cross-reference AWDS as canonical and defer to it on conflict, instead of carrying parallel banned-word lists. (PRA-137)

## 2026-06-06

### Added
- **Content engine draft generator** (`scripts/content-engine.sh`) — runnable CLI that turns recent repo activity (git commits + CHANGELOG) into reviewable **weekly** and **monthly** content drafts. Draft-only by design: writes markdown into `drafts/` and makes no network calls. Supports `--weekly`/`--monthly`, `--window`, `--output-dir`, `--as-of`, `--dry-run`, and an optional config file. (PRA-122)
- **Content engine config example** (`config/content-engine.example.conf`) — sensible defaults for output dir, window, and as-of date; copy to `config/content-engine.conf` for a local auto-loaded default. (PRA-122)
- **Content engine cron spec** (`crons/content-engine.md`) — intended schedule (weekly Fri 09:00, monthly 1st 09:00) with both system-crontab and OpenClaw-routine variants. Registration stays manual. (PRA-122)

### Changed
- Added a "Draft Generator (CLI)" usage section to `docs/content-engine.md`. (PRA-122)

## 2026-05-22

- docs(reference): add `skill-change-eval-template.md` — Phase 1 v0.5.x discipline-layer port. Pairs with the PR template's eval-artifact checkbox to enforce "no eval = not Done" on skill / workflow / orchestration changes (REG-032 / REG-034).

## v0.4.0 — 2026-04-19

### Added
- **Build Playbook** (`docs/playbook.md`) — opinionated install-and-adopt guide for taking a fresh OpenClaw setup to a working Clawrari system.
- **Mission statement** (`MISSION.md`) — tighter articulation of what Clawrari is for, who it serves, and what standard it should meet.
- **Process docs** (`docs/process.md`) — public summary of how Clawrari features are discovered, filtered, packaged, and shipped.
- **Model Playbook** (`reference/model-playbook/`) — routing table, model metadata, overlays, and per-model prompting notes for the live stack.
- **Reference publishing pass** (`reference/architecture-template.md`, `reference/execplan-template.md`, `reference/prompt-patterns.md`, `reference/sop-agent-task-workflow.md`, `reference/validation-agent-spec.md`, `reference/steering-hooks-spec.md`, `reference/agentic-engineering-patterns.md`) — public-safe versions of the internal playbooks that support agent-first engineering.
- **Persona docs** (`docs/components/persona.md`) — shared-base plus overlay model for personal and work-facing behaviors.
- **Identity channel docs** (`docs/components/identity-channel.md`) — assistant-owned communication identity pattern for Slack or equivalent channels.

### Changed
- Updated `bootstrap/init.sh` to generate the modern memory skeleton, `TOOLS.md`, split rule files, conventions, and heartbeat state.
- Fixed `bootstrap/templates/SOUL.md.tmpl` so personality conditionals render correctly instead of leaking raw template tags.
- Updated `bootstrap/templates/*` and `templates/*` to match the current workspace patterns for session briefs, subagent ledgers, queue structure, startup order, and model overlays.
- Expanded `docs/components/memory.md` with deterministic startup order, rule splitting, search-then-read retrieval, and freshness guidance.
- Expanded `docs/components/self-improvement.md` with improvement-signal framing, promotion discipline, and review-surface guidance.
- Updated `docs/components/connectors.md`, `skills/README.md`, and `crons/README.md` to reflect current connector naming, identity-channel guidance, model freshness, and night-work prep.
- Reworked `README.md` for an accurate `v0.4.0` public surface and synced the landing pages in `docs/index.html` and `site/index.html`.

### Notes
- GitHub Pages remains served from the `docs/` output on `main`; `site/index.html` is kept in sync as the editable twin.
- Custom domain setup is intentionally not changed in this release. No `CNAME` file has been added.

### Credits
- @AtlasForgeAI / @jonnym1ller for the meta-learning loop framing
- @johnsonmxe for active context holds / vasocomputation influence
- HZL, Total Recall, and Paperclip for durable workflow and memory-system inspiration

## v0.3.0 — 2026-03-08

### Added
- **Session Brief** (`memory/session-brief.md`) — Preconscious buffer for fast session startup. A ~50-line "what matters right now" file read before daily logs. Eliminates wading through 7-13KB of logs to find the 5 things that matter. Inspired by Total Recall's preconscious buffer pattern.
- **Sub-Agent Ledger** (`memory/subagent-ledger.md`) — Append-only record of every sub-agent spawned. Surfaces silent failures at the next session start instead of 4 sessions later. Read at session startup; stale rows (>2h, no output) get flagged immediately.
- **Structured Task Queue** (`templates/tasks/queue.md`) — Task format with goal ancestry, explicit acceptance criteria, type tags, and a formal state machine (`pending → claimed → in_progress → done | failed | blocked`). Atomic claiming prevents duplicate sub-agent spawning.
- **Failure Artifacts System** (`systems/failures/`) — Structured failure records when sub-agents fail or tasks go wrong. Surfaces problems rather than hiding them. Every failure is recorded, learnable-from, and retryable.
- **Agent Prompt Template** (`reference/agent-prompt-template.md`) — XML-structured prompt template for spawning sub-agents and coding agents. Includes `<goal>`, `<context>`, `<constraints>`, `<acceptance_criteria>`, `<output>`, `<persistence>`, `<context_gathering>`, and `<self_reflection>` blocks with examples.
- **Prompt Engineering Patterns** (`reference/prompt-engineering-patterns.md`) — Cheat sheet of LLM prompting patterns: XML tag library, conflict-free prompt principles, goal ancestry pattern, lean vs. rich prompt calibration, and reasoning effort guide.
- **Task Management docs** (`docs/components/task-management.md`) — Full documentation for the task management system: queue format, state machine, sub-agent ledger, failure artifacts, and heartbeat integration.
- **Memory type tagging** — Type taxonomy for all memory entries: `[type:fact]`, `[type:pref]`, `[type:rule]`, `[type:goal]`, `[type:event]`, `[type:habit]`, `[type:context]`. Enables selective loading and type-aware decay.

### Changed
- Updated `docs/components/memory.md` with session-brief and sub-agent ledger patterns, plus memory type tagging documentation
- Updated `README.md` with new architecture layout, task management component, and reference directory
- Updated architecture diagram to show new files and directories

### Credits
- HZL (tmchow/hzl) — durable task ledger, session start workflow, handoff protocol, atomic claiming
- Total Recall (gavdalf/total-recall) — preconscious buffer, memory type taxonomy, dream cycle, multi-hook retrieval
- Paperclip (paperclipai/paperclip) — goal ancestry, failure visibility, structured task state, artifact-first output

---

## v0.2.0 — 2026-02-25

### Added
- Meta-learning loop architecture (9 feedback loops for cross-session improvement)
- New memory files: regressions.md, context-holds.md, predictions.md, influences.md
- Full documentation for all 6 components (memory, self-improvement, content-engine, security, proactive, connectors)
- CONTRIBUTING.md and CODE_OF_CONDUCT.md for open-source readiness
- Bootstrap templates for new meta-learning memory files
- Trust-scored memory with three tiers (constitutional, strategic, operational)
- Prediction-outcome calibration system
- Active context holds with automatic expiry
- Recursive self-improvement cycle with explicit stop conditions

### Changed
- Updated architecture docs to reflect meta-learning additions
- Updated README with meta-learning section and current architecture
- Replaced bird CLI reference with x-api in skills docs

### Credits
- @AtlasForgeAI / @jonnym1ller for the meta-learning loop framework
- @johnsonmxe for the vasocomputation concept (active context holds)

---

## v0.1.0 — 2026-02-20

### Added
- Initial repo structure
- Bootstrap script with interactive questionnaire
- Template files for SOUL.md, USER.md, HEARTBEAT.md, AGENTS.md, MEMORY.md, IDENTITY.md
- Landing page (static HTML + Tailwind)
- Architecture and philosophy docs
- Component documentation stubs
- Skills and crons reference directories
