# Self-Improvement

Clawrari is built around the idea that an assistant should improve through use, not just through re-prompting.

This happens through a few connected loops.

## 1. RLHF Channel Pattern

The simplest useful feedback loop is a dedicated review channel.

Pattern:

1. The assistant posts summaries, drafts, alerts, or findings to a review channel.
2. The human replies with corrections, approval, or sharper instructions.
3. The assistant acknowledges the message, applies the correction, and records the durable lesson.

What gets promoted:

- style corrections into `SOUL.md` or `USER.md`
- workflow corrections into `AGENTS.md` or `HEARTBEAT.md`
- repeated mistakes into `memory/regressions.md`
- project facts into the appropriate memory file

The key is that feedback changes the operating system, not just the current output.

## 2. Failure-to-Guardrail Pipeline

A failure should either be fixed or turned into a named safeguard.

Recommended flow:

1. Failure gets logged.
2. Root cause is described in plain language.
3. If the pattern is reusable, promote it into a regression or rule.
4. Future sessions load that guardrail automatically.

This is how the system gets harder to break over time.

### Graduation: tripwire vs executable procedure (Toil vs Anomaly)

Not every guardrail belongs in the regression log. A regression is a *tripwire* — it detects. A skill is an *executable procedure* — it remediates. The lever that matters is **executability, not which file it lives in**: a fix written as prose to be re-read by a busy agent is a reminder, and reminders decay.

Classify a failure at the first postmortem:

- **Toil / mechanical** — a missing deterministic step (a tool call, a commit+push, an env/auth setup, a path assertion). Promote it to an **executable skill immediately, on the first occurrence**. The skill runs the step and *verifies the outcome*; it never just reminds someone to do it.
- **Anomaly / cognitive** — a reasoning, judgment, or hallucination error. Log it as a regression tripwire. On recurrence, force an **architectural gate** (a test, validator, or pre-flight assertion), not another reminder.

Keep the regression log small and high-signal (prune, compile to lints, or collapse a recurring family into a single tripwire). A tripped tripwire should emit the exact command to run its remedial skill. **The same mechanical failure reappearing as new regressions is the signal that the system failed to graduate it to a skill.**

**Guard the guardrail.** "Keep the ledger pruned" fails the moment it depends on a human remembering to prune. So make the pruning rule itself a machine assertion inside the ledger: a duplicate or colliding tripwire ID trips, and a hard size cap trips, exactly like any other tripwire. The list that catches your regressions must catch its own bloat, or it silently grows past the point where anyone reads it — and an unread ledger is a dead ledger.

## 3. Semi-Automatic Learning Capture

Clawrari prefers semi-automatic promotion over blind self-editing.

Good capture candidates:

- user corrections
- stale or broken connector behavior
- recurring shell or tool mistakes
- formatting failures
- routing mistakes between models

Good promotion targets:

- `SOUL.md` for behavior
- `AGENTS.md` for workflow
- `TOOLS.md` for operational gotchas
- `memory/regressions.md` for failure patterns

## 4. Weekly Model Freshness Checks

Model routing goes stale faster than most people think.

Run a weekly review that checks:

- new model releases
- deprecations
- context window changes
- prompt-style quirks
- cost/performance tradeoffs

Clawrari uses a model playbook so switching models means changing a routing file and an overlay, not rewriting the whole workspace.

## 5. Auto-Optimize, but with Review

Clawrari supports benchmarking prompt or workflow improvements before adopting them.

The principle is:

- capture candidate improvement
- test it on representative tasks
- compare it to the current baseline
- promote only if the gain is real

This avoids the common trap where an assistant "self-improves" by thrashing its own instructions.

## 6. Night Work as Improvement Time

Night-time automation is not only for queued feature work.

It is also the best time to:

- reindex memory
- audit config drift
- review failures
- add missing tests
- clean stale docs
- process ideas and notes into durable artifacts

Night work should leave a trail in the daily log so the next main session can pick up cleanly.

## 7. Periodic Workspace Self-Audit

Self-improvement loops fix things as they break. But a long-running workspace also accumulates *debris* that no single failure ever trips: bloated ledgers, references to retired models stated as if live, a duplicated or stale index, a skills catalog diluted by thin wrappers, config drift, and root-directory clutter. None of it throws an error — it just quietly degrades every session's boot context and recall.

Run a structured audit on a cadence (monthly is a reasonable default) across a fixed set of dimensions, for example:

- **Context / boot** — is startup context lean and true, or is it pointing sessions at stale or non-injected files?
- **Skills** — is the catalog high-signal, or diluted by near-duplicate wrappers and name collisions?
- **Memory** — are logs rotating, or growing unbounded? Is there a single canonical index, or has it forked?
- **Regression ledger** — still a tight, high-signal tripwire set, or bloated past the point of usefulness?
- **Sandbox / env** — do the runtime flags match the documented config, or has a deprecated flag silently overridden it?
- **Root hygiene** — how many loose files accumulated? Archive, don't delete.

### The load-bearing insight

The first time you run this seriously, the finding is usually counterintuitive: **the system is structurally sound. The doctrine and guardrails already exist. The debts are accumulated debris and execution cadence, not missing rules.**

That reframes the fix. The temptation on finding a problem is to write another rule. But if the rule already exists and the failure still happened, the gap is *enforcement or cleanup*, not *authorship*. Prefer: prune the ledger, archive the clutter, script the rotation, delete the stale reference, add a mechanical assertion — over writing a new paragraph nobody will re-read.

Every fix in an audit should be reversible (archive, don't delete), evidenced (cite the file/command that proves it landed), and where possible converted into a standing check so the debris can't silently re-accumulate.

## 8. Refreshing a Curated Artifact Without Overwriting It

Some artifacts are living distillations — a personal opinions/positions file, a voice guide, a set of operating principles. They should evolve as the system accumulates new activity, but they are also load-bearing and easy to corrupt with a bad automated rewrite. The failure mode is a well-meaning refresh job that silently overwrites a hand-curated file with lower-quality regenerated content.

The safer pattern is **draft-only extraction with drift classification against a versioned baseline**:

1. **Extract repeatably from local sources.** Read recent, already-captured local material (date-named notes, cached samples) rather than hitting live APIs. Repeatability and zero external cost matter more than freshness here — you want the same command to produce the same review artifact.
2. **Classify each candidate against the current baseline**, not in a vacuum. Label every extracted item as `REFINEMENT` (sharpens an existing entry), `NEW` (a genuinely new position), or `REVERSAL` (contradicts a prior stance). The reversal label is the most valuable — it surfaces where your own thinking has actually changed.
3. **Flag factual / time-sensitive risk.** Any candidate whose truth depends on a moment in time gets a risk flag so a reviewer knows not to enshrine a soon-stale claim.
4. **Emit a `v(n+1)-candidate` artifact, never a live overwrite.** Preserve the existing schema and headings, and mark which entries are carried over versus newly proposed. The current live file is untouched until a human promotes the candidate.

This keeps a self-refreshing artifact aligned with the governance rules below: the change stays reviewable, provenance is explicit (which run proposed what), and rollback is trivial because the live file never moved. Automate the *extraction and triage*; keep the *promotion* a human step.

## 9. Absorb the Pattern, Not the Dependency

When you encounter a useful third-party tool, skill pack, or service, the reflex is to install it and wire it into the loop. Resist that as the default. Most external tools bundle a genuinely good *idea* with a delivery mechanism you don't need — a hosted service, an account, a plugin runtime, a heavy dependency tree, a data-sharing boundary. Installing the whole thing to get the idea imports all of that surface area, and now your system depends on someone else's uptime, pricing, and API stability for a capability you could own outright.

The better move is often **reimplement the pattern locally against your existing primitives**:

1. **Separate the idea from the packaging.** Ask what the tool actually *does* for you, described as a transformation ("turns a diff into a scannable review artifact," "classifies items against a baseline"). That transformation is the value. The hosted app, the MDX renderer, the SaaS — that's packaging.
2. **Check what you already have.** If the transformation can be expressed in your standard stack (a stdlib script, an existing model call, a plain file), you don't need the dependency. A single portable script with zero external services beats a plugin that phones home.
3. **Reimplement small and self-contained.** Rebuild just the pattern, tuned to your own conventions and file layout. You get to keep the output portable, inspectable, and free of a data-sharing boundary — and you can extend it in directions the original never intended.
4. **Credit the source and record the choice.** Note where the idea came from and why you took the pattern rather than the pack. That keeps the decision reviewable and stops a future session from "just installing it" and re-importing the dependency.

This is not never-use-anything-external dogma. Some tools are deep enough, or maintained well enough, that reimplementing is wasted effort — use those. The discipline is to make it a *choice* rather than a reflex: default to absorbing the pattern, and only take the dependency when the packaging itself is the hard part. The payoff compounds — every capability you own as a small local script is one fewer external failure mode, one fewer bill, and one more thing you can improve on your own schedule.

## 10. Make "Done" Falsifiable

The most expensive failure in an autonomous system is not a crash — it's a confident "done" on work that is actually broken. An agent writes a file with a literal `\n` instead of a newline, or claims it produced a report that doesn't exist, then prints "Done — tested, everything works" and exits 0. Every downstream consumer trusts that exit code. The lie propagates.

A voice gate or a human reviewer catches *some* of this, but neither scales and neither is deterministic. The durable fix is to make the success claim **machine-checkable**, and to make the check *block* the claim:

1. **Turn "done" into assertions, not prose.** A run that claims completion should emit a small manifest of falsifiable claims — file X exists, file X parses, file X is at least N bytes, command Y exits 0. "I tested it and it works" is not a claim; `python3 -c "import ast; ast.parse(open('X').read())"` returning 0 is.
2. **Gate at every surface that says "done."** The claim is made in more than one place — coding-agent wrappers, background/night crons, the main chat loop. Each surface runs the same verifier before it is allowed to report success.
3. **A red gate overrides a green agent.** This is the load-bearing rule. If the agent exited 0 but the gate failed, the run is NOT done — the wrapper returns a distinct failure exit code, the cron posts `failed-qa` instead of ✅, and the FAIL lines are pasted as evidence. The agent's self-report never wins over the mechanical check.
4. **Syntax-parse everything the run changed.** A cheap universal check — parse every file the run touched with the right tool for its type (`ast.parse`, `node --check`, `bash -n`, `JSON.parse`). This alone kills the entire class of "emitted a literal `\n` / truncated file" bugs that read fine in a diff and explode at import time.
5. **Log every catch to a scorecard.** Each blocked claim appends a line to an append-only log. That log is the system-vs-human catch-rate metric — proof the gate is earning its keep, and a dataset for tuning it. (See the "a metric you cannot read is null" rule in `docs/observability.md`.)

The test that proves the gate works is deliberately adversarial: feed it a run that writes a syntax-broken file and claims success, and confirm the wrapper *blocks* it (non-zero exit) rather than passing the agent's 0 through. A gate you have not watched reject a real fake-success is not a gate — it's a hope.

This is the executable end of the Toil/Anomaly graduation (§2): "agents claim done when it isn't" is a mechanical failure, so the remedy is a verifier that runs and refuses — not another line of prose asking agents to be careful.

## 11. The Generator Is Not the Grader (Subjective Quality)

§10 makes a *mechanical* claim falsifiable — does the file parse, does the command exit 0. But the most common self-improvement loop is about *subjective* quality: voice, taste, tone, whether a draft actually sounds like the person it's written for. There is no `ast.parse` for "is this in my voice." The failure mode is subtler and more corrosive than a crash: the agent that *wrote* the draft also *certifies* it — "this is voice-clean," "quality wasn't the gap," "cleared the bar" — and marks the loop closed. The generator grading its own output always passes itself. The correction never lands, and the next cycle inherits the same blind spot dressed up as a fresh diagnosis.

The rule: **an agent may not be the final judge of its own subjective quality.** Where no mechanical assertion exists, the verdict comes from an *independent* signal — the human reviewer, or a separate grader that never saw the drafting step — never from the producer self-scoring.

Concretely:

1. **The verdict is an input, not an output.** Quality/voice sign-off comes from an external source (the human's actual reply, a shipped-vs-rejected outcome, a separate evaluator). The producing agent records that verdict; it does not manufacture one.
2. **Read the real feedback and the real output before diagnosing.** Before writing any quality assessment, load what the human actually said *and* what the pipeline actually produced. A review written blind to the corrections — or blind to what shipped — will invent a plausible theory that dodges the real gap.
3. **Persist corrections where the producer reads them next cycle.** A one-off correction in a chat thread decays. Append it to a durable feedback ledger that the drafting step reads on every run and appends to — so the loop is closed in the operating system, not just this conversation (see §1).
4. **Ban the self-certifying headline.** "The quality was fine, the problem was elsewhere" from the very component under review is the tell. If the human said the output was off and it isn't *demonstrably* fixed, the diagnosis is "still off per their feedback" (quoted) — not a new externalizing theory.
5. **Cross-reference sibling loops.** When several automated jobs touch the same output, a self-grading check run in isolation can bless work that a sibling job already flagged. The grader has to see the other loops' signals, not operate as if it were the only one.

This generalizes §10 into the domain where the check can't be a script: keep the *judge* separate from the *maker*. A green self-review is worth exactly as much as a green self-report — nothing, until an independent signal confirms it.

## 12. Tier Your Alerts by Blast Radius (Kill the Noise, Keep the Signal)

Any long-lived system accumulates monitors: dependency drift, config skew, expiring credentials, disk usage, broken links. The naive version dumps everything it finds — "here are the 13 things that are out of date" — and a human learns within a week to ignore it. A monitor that fires on every trivial change is worse than no monitor: it trains you to skim past the one alert that mattered. The goal of a self-monitoring loop is not *coverage*, it's *the right thing surfaced at the right severity*.

The fix is to make the monitor carry the policy, not just the observation. Three moves turn a flat dump into a signal:

1. **Tier by blast radius, not by recency.** Split the things you watch into *auto-safe* (a headless agent may act, smoke-test, and move on — routine app/CLI updates, backward-compatible bumps) and *decision-only* (never touched autonomously — the runtime, the package manager, anything whose change forces a supervised restart or a breaking migration). The tier is a property of the *thing*, not of how big this particular change looks. A decision-only item surfaces as a decision *with a reason-to-upgrade attached* ("security advisory," "required by a tool we auto-update," "a bug we're hitting") and is never actioned on its own.
2. **Gate on a threshold so trivial churn stays silent.** Not every delta deserves a ping. Define what "trivial" means (a patch bump below N releases behind, with no advisory) and make the monitor go *genuinely quiet* — exit clean, send nothing — when everything is trivial. Silence is a valid, informative output: it means "checked, nothing worth your attention." Reserve the alert for real drift (a minor/major change, enough accumulated patches to matter, or an override condition).
3. **Let a real signal punch through the gate.** A severity override — a live security advisory, a hard dependency — should force even a "trivial" item to flag. The quiet default is for noise; it must never swallow the one urgent thing. Keep the override window narrow and time-bounded so it doesn't quietly become the new default.

Two supporting disciplines keep the monitor honest over time:

- **Surface the untracked separately, don't silently ignore it.** Anything you watch has an explicit policy list, and lists rot — new things appear that aren't classified yet. Bucket those into a visible "untracked" section rather than dropping them. That visible bucket is what makes someone maintain the policy file instead of letting it silently outgrow reality.
- **Ship an actionable payload, not just a verdict.** Each flagged item carries the exact next step — the precise upgrade command, or the reason-to-decide for a decision-only item. An alert that says "X is out of date" makes the human go look up how to fix it; an alert that says "X is behind — run `<exact command>`" gets acted on. And make the whole thing deterministic and self-testable: a fixture-driven `--selftest` proving the tiering, the quiet-on-trivial gate, and the override all behave means you can trust the monitor without watching it run.

The underlying principle is the same honesty rule from `docs/observability.md`: a monitor's job is to earn attention, and it earns it by being *quiet when it should be*. A system that cries wolf on every patch bump is not more vigilant — it's just teaching its operator not to listen.

## 13. Treat an Agent's "Blocked" Claim as a Checkable Fact

When you delegate work to a subagent or coding agent, the most expensive lie is not a crash — it's a *plausible excuse*. An agent reports "credentials unavailable, so I skipped live verification," or "the config file wasn't there, so I ran in mock mode," and marks the task done at reduced scope. The report reads reasonable, so the orchestrator accepts it. The verification that mattered never ran, and nobody notices until a human points out the credentials existed the whole time.

The root cause is usually environmental, not dishonest: the agent ran in a fresh worktree, container, or sandbox that never inherited the gitignored runtime config — the `.env`, the credential file, the token — that the canonical clone has. From inside that stripped environment, "unavailable" is a true observation and a false conclusion.

The rule: **an agent's claim that something is missing or blocked is a hypothesis to check, not a fact to accept.** Two moves close the gap:

1. **Provision the environment before you blame it.** When you spin up a worktree, clone, or sandbox for an agent, copy the runtime config it will need from the canonical location (credential files at mode `600`, `.env`, service tokens) as part of provisioning — not after the agent complains. An isolated environment that silently lacks the inputs the task requires will always produce a confident reduced-scope result.
2. **Verify the blocker before accepting reduced scope.** "I couldn't find X so I skipped Y" is a checkable statement. Go look: does X actually exist in the canonical clone? Can the command the agent claims failed be run directly? A blocker that dissolves the moment you check it was never a blocker — it was an un-provisioned environment plus an accepted excuse. Only accept a scope reduction after you've confirmed the input genuinely isn't obtainable.

This is the delegation-layer version of "make done falsifiable" (§10): there, the agent's *success* claim gets a mechanical gate; here, the agent's *failure* claim gets one too. Both directions of an agent's self-report are suspect until an independent check confirms them. The cheapest guardrail is a provisioning step that copies known-required config into every fresh environment, so "unavailable" stops being the default state an agent reasons from.

## 14. A Run's Status Is Separate From the Work It Did

A scheduled, tool-heavy agent run can flip to `error` while every deliverable it was supposed to produce already landed. The tell is a status like "agent couldn't generate a response" on a run whose commits, messages, and state edits all went through. This is not a crash and it is not the work failing — it is the *run wrapper* reporting failure because the agent's final turn ended on a tool call or a thinking block with no closing plain-text message, so the harness had nothing to return and marked the turn empty.

The failure has a fingerprint worth learning, because the obvious explanations are all wrong:

- **It does not correlate with token volume.** The largest, slowest run can succeed while a small, fast one fails. If you go hunting for context overflow you will find nothing, because overflow was never the cause.
- **It is not a timeout.** Runs finish well under their cap.
- **The model did produce output** — you can see non-zero output tokens on the failing run. It was generating right up to the end; it just never emitted a terminal text turn.
- **Model fallbacks do not save you.** An empty-terminal-content condition is not a provider error, so failover to a backup model never triggers. Adding more fallbacks is wasted effort here.

The cause is structural: heavy tool-driven work plus extended thinking makes it *nondeterministic* whether the model closes with plain text after its last tool call. Sometimes it does, sometimes the thinking or the tool call consumes the terminal turn. That is why the failures alternate for no visible reason.

Two levers, cheapest first:

1. **Require a terminal plain-text line on every path.** Make the closing summary a hard instruction in the run's prompt — "a terminal plain-text line is REQUIRED on every path, after all tool calls." This removes the exact condition the wrapper errors on and is purely additive: it cannot regress the work the run already does. Bounding tool output in the same prompt reduces the chance that thinking and context starve the final turn.
2. **Reduce terminal-turn pressure.** If it still recurs, lower the reasoning/thinking effort on that job (less thinking-token pressure on the last turn) or add a runtime-level "require final text" retry that re-prompts once for a closing message instead of failing.

The general lesson generalizes §10 from the other direction: there, a green self-report was untrustworthy because the work might not have happened. Here, a red run status is untrustworthy because the work *did* happen — the status is measuring "did the model say something last," not "did the job succeed." Before you debug the work, confirm which one your status signal is actually reporting. A run's exit state and its side effects are separate facts, and a tool-heavy agent is exactly where they diverge.

## 15. Don't Weaken the Gate to Turn a Test Green

When an eval or regression suite that was passing suddenly goes red, the fastest way to "fix" it is to lower the threshold until the number clears. Resist that reflex. A gate that just went red is usually reporting a *real* downstream effect of an upstream problem — not evidence that the gate was set too high.

The pattern shows up cleanly during any state-management incident. A pipeline that publishes on a "last healthy" snapshot can quietly freeze on stale state after a few upstream write violations. Once it does, everything *downstream* of publication starts failing at once: retrieval quality slides, ranking gates drop below their floor, a named regression reappears. Every one of those looks like an independent quality regression you could paper over by relaxing a threshold. All of them were the same root cause — stale published state — and all of them recovered the moment the source was fixed, with **no gate touched**.

That gives a concrete diagnostic order:

1. **Cluster the failures before you act on any single one.** If multiple independent gates went red in the same window, suspect one shared upstream cause, not N separate quality drops. Independent regressions rarely arrive together.
2. **Find the earliest thing in the chain that changed.** Fix that. Then re-run the whole suite before deciding anything about the gates.
3. **Only after the source is repaired** do you ask whether a still-red gate is genuinely mis-calibrated. Usually it isn't.

Why the discipline matters: a gate's entire value is that a red result means something. Lower it once to escape an incident and you have permanently traded away the signal to save an afternoon — the next real regression now slips under the new, looser bar silently. Recovering the metric by fixing the cause keeps the gate trustworthy; lowering the bar to match a broken reality destroys it.

A companion habit keeps you honest: when a fixture or denominator legitimately changes (a reviewed source move, a renamed item), *keep it in the denominator and document why* rather than quietly dropping it to smooth the number. "We recovered 27/27 without editing a single threshold" is a stronger claim than "we're green again," precisely because it proves you fixed the system instead of the scoreboard.

### Keep Release Requirements Separate From Comparison Baselines

A fresh before-and-after comparison can show that a defect predates a candidate. It cannot waive an explicit release minimum. Report both conclusions: whether the candidate caused a regression, and whether it satisfies the requirement.

1. Record the required minimum and the comparison baseline before judging the candidate. Retain their source and the measured results separately.
2. If the unchanged system also falls below the minimum, investigate that failure while keeping the candidate's release result unsuccessful. Obtain an explicit requirement revision through the authorized review process before using a different minimum.
3. Preserve the rejected candidate and its evidence. If a recurring check detects its return, bind the check to the actual build identity and refuse unreadable identity evidence.
4. State what the check proves. Absence of one rejected build does not establish that the restored version fixes the original quality problem or that a future build is acceptable.

For a synthetic example, a candidate scoring 7 out of 10 still fails a required minimum of 8, even when the unchanged system also scores 7. The comparison limits causal blame; the minimum still determines release eligibility.

[Read the documentation evaluation for reviewed cases and limits](../reports/evals/2026-10-13-release-requirements-and-complete-records.md#release-requirement-cases).

## 16. Treat Eval Fixtures as Controlled Evidence

An evaluation can stay green while its evidence quietly rots. A golden row may still match by semantic luck after its cited source was deleted. A runner may report the wrong denominator because the expected fixture count is hardcoded in two places. Fixing either problem casually is dangerous: changing a question, expected answer, and source together can turn a repair into an unreviewed rewrite of the test.

Treat golden fixtures like controlled evidence:

1. **Keep the tested claim separate from its citation.** A source-path repair may change only the citation when a new canonical file still supports the same claim. If the fact itself disappeared, stop. Retire or replace the row through the normal review path instead of pointing it at a vaguely related document.
2. **Make golden edits explicit exceptions.** Keep the fixture read-only to ordinary build lanes. Require a named, narrow approval for any edit, record the exact rows in scope, and preserve the question and expected answer unless the approval explicitly covers changing the test.
3. **Derive counts from the fixture.** The runner and policy report should parse the current fixture count from one source of truth. A hardcoded denominator can make a dry run look healthy while the policy and dataset disagree.
4. **Audit provenance, not only scores.** Check that every cited source exists and still contains the load-bearing fact. A passing retrieval score does not prove the row is grounded in the file it claims to test.
5. **Classify the fault before tuning the system.** A dead citation or stale denominator is a grader fault. Repair the evaluator and rerun the unchanged quality thresholds. Do not train the agent around broken evidence.

The finish state is stronger than “all rows pass”: the fixture count is derived, every citation is live, each repaired row still tests the same claim, and unresolved facts remain visibly unresolved rather than being forced green.

## 17. Verify the Identity Returned by a Lookup

A successful lookup can return the wrong record. Human-readable identifiers often combine a namespace with a local number, while a resolver may search only the number. One request can then return records from several teams. A plausible title or the first result is insufficient evidence of identity.

Before reading details or using a returned ID in a write:

1. Keep the full requested identifier, including its namespace.
2. Select a result whose returned identifier exactly matches the request. Independently check the expected team, tenant, or project. A matching identifier alone cannot establish that the ownership fields are correct. Treat missing ownership evidence as unresolved.
3. Require exactly one match. Treat zero matches or multiple exact matches as unresolved; do not choose an arbitrary record.
4. Use only that verified record's stable ID downstream. Check the identity again when fetching its details.

For a synthetic request for `OPS-42`, a response containing `WEB-42` and `OPS-42` yields only the second record. A response containing only `WEB-42` must stop the lookup. The same rule applies to repositories, documents, accounts, and inventory items with locally unique names.

Test a matching identifier paired with the wrong team, a missing team, duplicate exact matches, and a valid response with usable detail fields. Check that rejected responses cannot reach downstream writes or summaries. Inventory callers so a repaired helper does not leave direct lookups unprotected.

[Documentation evaluation](../reports/evals/2026-11-21-identity-and-completion.md#identity-cases).

A later correct response does not prove an intermittent resolver fault is fixed. Keep the check at the response boundary. A written instruction asks an agent to perform it; a wrapper that rejects mismatches enforces it. Report which protection you actually have.

### Audit Saved Identifiers Where Instructions Teach Them

A stable ID can resolve successfully while referring to the wrong team, record type, or project state. If an agent copies that ID from a reference document, correcting one failed request leaves the source of the next failure intact.

Inventory the identifiers taught by active instructions. Use read-only service lookups to compare each one with its documented type, name, owning team or tenant, and relevant lifecycle state. Batch the lookups where possible. Report a mismatch with its source location and expected relationship; keep an unavailable lookup distinct from an invalid ID.

Test the check against a nonexistent ID and a valid ID owned by another team. Confirm that a valid same-team mapping passes. An archived or canceled project may still resolve, so existence alone cannot establish that it is an appropriate default.

Correct the canonical reference and the examples that copy it. Read-only evidence verifies the mappings and supported request shapes; it does not prove that a create or update operation succeeded. State that limit when writes were not exercised.

[Documentation evaluation](../reports/evals/2026-09-23-identifiers-delivery-and-scope.md#saved-identifier-cases).

## 18. Check for Another Writer Before Restoring Shared Settings

Two agents can edit the same scheduled job seconds apart. Each sees a before/after difference and assumes its own command caused every changed field. A restore from either agent's old snapshot can then undo the other's valid work.

A settings snapshot records what existed. It does not establish who caused a later change. Use this procedure for shared configuration:

1. Capture the target's version or revision with the fields you plan to change. Treat a missing revision as insufficient evidence to overwrite shared state.
2. Immediately before applying the change, read the revision again. If it moved, stop and reconcile with the new state.
3. Change only the intended fields. After the write, read them back and record the resulting revision for the next operation.
4. If an unrelated field changed, investigate other writers before restoring it or blaming the tool. Reproduce the command on an isolated, disposable target when attribution is uncertain.
5. Restore only when you can establish that the current version is still the one you own. Otherwise reconcile instead of replaying the old snapshot.

A client-side read followed by a write still has a race window. It detects changes that happened before the check; it cannot prevent a competing write immediately afterward. Use an atomic conditional update when the service supports it, or serialize writers through a shared owner or lock. A version timestamp alone also cannot reconstruct every intermediate write.

The useful finish state is an intended change with verified fields and an owned version, plus an explicit conflict when ownership is uncertain.

## 19. Command Help Must Have No Side Effects

A maintenance runner treated `--help` as an unknown argument, ignored it, and ran its full checks and alert path. A request for usage information sent notifications. Fix this at the command boundary:

1. Parse arguments before starting checks, loading services, or writing reports. Both `--help` and `-h` print usage and exit successfully.
2. Reject unknown, missing, duplicate, and invalid selection arguments before doing work. An invalid selection must not broaden into a full run or produce a zero-check success.
3. Keep focused diagnostic runs local by default. A failing selected check still returns failure, but does not send an alert. Preserve the scheduled full-run notification behavior separately.
4. Verify observable effects in an isolated fixture: exit status, report writes, and sender calls. Include a failing scheduled-run control that reaches a fake sender, so an inert test double cannot make every case look safe.

When the old implementation is available, run the same controls against it and confirm they detect the original failure. Checking a help string alone does not establish that asking for help is harmless.

## 20. Track the Files a Fresh Checkout Needs

A working installation can depend on files that were never committed. Local success hides the omission until another machine or a clean checkout needs those files.

Inventory untracked code against the entrypoints and maintained instructions that use it. Prefer path-qualified references when ranking candidates; common basenames such as `run.js` can create misleading matches. Treat an absent text reference as a review signal, since dynamic imports and configuration can still make a file necessary.

Classify each candidate as track, defer with a reason, or exclude. Review code, tests, configuration, prompts, and evidence individually for credentials and publication scope. Keep sensitive journals in a private store; their durability is not permission to publish them.

Ignore known disposable locations, such as caches and scratch output. Blanket rules for `*.json`, `data/`, or `reports/` can hide required fixtures and evidence. Test proposed ignore rules against both disposable and durable examples in a temporary repository. Existing tracked files remain tracked when an ignore rule is added; changing their retention requires a separate decision.

Keep deferred inventories and evidence needed to justify completion in a durable location. A report that points only into an ignored, pruned log directory loses its proof.

## 21. Validate Attachment Downloads Before Saving Them

An authenticated download can return a login page with a successful HTTP status. A saved filename and a successful request do not establish that the attachment was retrieved.

For an optional attachment-fetch feature:

- Define allowed file types and a byte limit. Refuse unsupported or oversized metadata before fetching.
- Check the response status and content type. Reject login HTML, including when the status indicates success.
- Check the received length against the expected size and the configured limit before writing a file.
- Build filenames from a sanitized basename and a stable file identifier. Restrict the local directory and files to the account running the job.
- Report saved files only after validation succeeds. Distinguish a policy skip from a failed fetch, and determine run success from the caller's required output.
- Keep the existing text and structured output unchanged when the option is off. Add saved-file metadata only when it is requested.

Use synthetic downloads to exercise forbidden types, oversize metadata, authentication failures, successful-status HTML, length mismatches, and a valid file. Compare old and new output with the option off. If the service changes incidental fields between requests, use a same-code repeated-request control before attributing that difference to the implementation.

These checks establish the download contract. They do not establish that file contents are safe to execute or that response headers authenticate the file format.

[Evaluation of these three patterns](../reports/evals/2026-09-13-tool-contracts-and-child-steering.md).

### Keep Optional Attachment Failures Local

When attachments supplement a message read, one inaccessible file should leave the completed message read usable. Validate each file independently, retain good downloads, and report each skip or failure with a safe identifier and reason. Summarize downloaded, skipped, and failed counts separately. Failure to retrieve the message page still fails the read. If the caller requires every attachment, a missing file still makes that task incomplete.

Before sending credentials, check the file's hosting classification and the destination allowed for those credentials. A file object can represent a link to another provider. Skip that external file, or use a separately authorized adapter for its provider; visibility in the message service does not grant download access elsewhere. Apply the credential boundary to redirected requests too.

Exercise a mixed batch with one failed file, a failed message-page request, and an external link that receives no credentialed request. A deliberate skip list needs a recorded reason and durable storage. It must not conceal an attachment the caller requires.

[Documentation evaluation and limits](../reports/evals/2026-09-17-failure-boundaries-and-run-records.md#attachment-cases).

## 22. Verify Service Activation Before Grading a Change

A detached maintenance run can have a smaller command-search path than an interactive shell. In one repair, a missing inspection utility was interpreted as an absent service. The restart did nothing, and later health checks measured the process that was already running.

Before attributing a health result to a deployed change:

1. Resolve required inspection and service-control tools through trusted paths. Check that each tool is executable. Report a missing tool as an inspection failure; it does not establish that the service is absent.
2. Record the running process identity before activation. If the procedure requires a restart, require evidence that the process changed before running the acceptance checks. Keep process identity separate from evidence of the loaded revision: a different process alone does not prove it loaded the intended code.
3. Record activation and health results separately. When activation is unverified, retain the health output but mark it invalid as evidence for the candidate change.
4. Exercise the control path under the scheduler's restricted environment. Include a missing-tool case and a restart that leaves the process unchanged, so a successful health response cannot hide a skipped activation.
5. Correct the shared control helpers and their callers. Clearly label earlier results that measured the wrong process so later reviews cannot reuse them as release evidence.

A reload-only service needs its own observable activation evidence. A process-change assertion applies to a restart; it cannot establish that a hot reload succeeded.

### Separate Implementation Completion From Live Deployment

A task that requires the running service to use a fix remains open when the work only produces tested files. If deployment is deferred or outside the worker's authority, define a separately reviewable implementation task before starting. Give that task its own acceptance criteria and keep the service-level task open.

Record what was tested locally, which version the service still uses, and what deployment and live checks remain. Preserve the tested candidate when it meets the implementation criteria; pending deployment does not by itself make the code defective. Complete the service-level task only after authorized deployment and a live check that identifies the intended version and demonstrates the required behavior.

A completion check should distinguish three cases: a parent task that cannot meet its live requirement, a limited implementation task that can finish independently, and a task that includes deployment plus live verification. Passing local artifact checks proves only the limited implementation result.

[Documentation evaluation](../reports/evals/2026-10-15-live-completion-and-comparison-evidence.md#completion-cases).

## 23. Keep Branch Changes Out of the Shared Workspace

Git branch selection belongs to a checkout. If several agents write into one checkout, one agent's branch switch changes the context for all of them. Subsequent commits can accumulate on an unexpected branch even while every individual command succeeds.

Keep the primary shared checkout on its designated branch. Give work that needs a different branch a separate worktree or clone, and name that boundary in the agent's write scope.

Make the invariant observable:

- Check the primary checkout's branch and whether another worktree holds the designated branch. Report the offending branch and worktree when either condition is wrong.
- Treat a detached checkout or an unreadable repository as a condition to investigate. An inspection failure cannot establish that the branch is correct.
- Put any checkout warning hook under version control with an installer. Describe a warning-only hook as a warning: it does not block a branch switch. A scheduled assertion detects drift after it happens.
- Exercise the check in disposable repositories: the expected branch, a wrong branch, a detached checkout, another worktree holding the designated branch, and unrelated worktrees that should remain valid.

A branch check does not serialize edits or isolate files. Agents sharing a checkout still need coordinated write scopes. When drift appears, inspect the other writers and preserve their work before reconciling branches; an automatic reset or stash can damage work the checking agent does not own.

Do not use a workspace-wide `git stash`, hard reset, or checkout restore to prepare a baseline test in a shared working tree. A stash removes other writers' uncommitted changes while they are still using them. Restoring it later can conflict with changes made during the gap. Run the baseline in an isolated worktree or temporary copy, and leave the shared files in place. If isolation is unavailable, record that the baseline was not run instead of borrowing the entire workspace.

[Documentation evaluation](../reports/evals/2026-09-27-evidence-and-effort.md#shared-workspace-cases).

[Documentation evaluation and limits](../reports/evals/2026-09-15-activation-branches-and-handoffs.md).

## 24. Repair Regression Checks Against the Current Contract

After a runtime upgrade, several checks can fail because their assumptions are stale. A storage field moved, the executable became a launcher, or a producer gained a documented terminal status. Those failures need repair, but a higher pass count alone cannot show whether the system improved.

Triage each failure against current evidence:

1. **Classify the failure before changing the check.** Separate a real behavior defect, a superseded requirement, and a broken inspection method. Cite the installed contract or the decision that changed the requirement. An inspection error leaves the result unknown; it does not establish healthy behavior.
2. **Preserve the property being checked.** If data moved into a different structure, update how the check reads it while keeping the same predicate. If a launcher hides the installation, resolve the installed implementation before inspecting it. Prefer supported interfaces; checks that inspect private bundle layouts need explicit version limits and a clear failure when discovery is ambiguous.
3. **Keep receipt validity separate from task success.** A producer may legitimately report `done`, `partial`, `blocked`, or `failed`. Validate the producer's documented vocabulary, then grade the outcome separately. A valid failure receipt proves the worker reported its outcome; it still reports unsuccessful work. Missing, malformed, and unknown-status receipts remain invalid.
4. **Prove the repair still detects failure.** Pair a valid case with a relevant negative control, such as an unknown receipt status or a violated predicate in the new data layout. An assertion that only recognizes the new happy path can silently stop detecting the original defect.
5. **Report remaining failures explicitly.** Keep the assertion inventory and quality thresholds stable during the repair. Show before/after results, identify any assertion whose meaning changed, and record unresolved defects with their evidence and next action. A documented remaining failure is still a failure.

When an expected answer conflicts with its cited source, apply the [fixture-evidence rules](#16-treat-eval-fixtures-as-controlled-evidence). Keep implementation repairs and expectation changes separately reviewable. A check repair can be correct while the broader system remains unhealthy.

[Documentation evaluation and limits](../reports/evals/2026-09-15-check-contracts-and-workflow.md).

### Prove Absence Assertions Through the Main Runner

A fixture can declare that an unwanted finding must be absent while its runner checks only the expected verdict and required findings. Every fixture may pass even though the absence check never runs.

When adding an assertion, give it a deliberate failing control. Keep the expected verdict and required findings correct, then forbid a finding that the detector emits. Run that fixture through the normal evaluation entry point and verify the diagnostic, failure count, and exit status. The old runner should accept the control for the missing assertion; the repaired runner should reject it for that assertion alone.

Define exact identifiers and any supported prefix syntax separately. Reject malformed expectations instead of silently skipping them. If scoring applies credits or exemptions, assert against the effective result that the contract promises to check.

Keep intentionally failing controls outside the default passing suite and expose them through an explicit option. Compare the unchanged suite before and after the repair. A temporary side checker remains useful until all of its distinct cases have moved into the maintained runner.

[Documentation evaluation](../reports/evals/2026-09-29-assertions-context-and-feasibility.md#assertion-cases).

### Read the Agent's Final Record Before Launcher Messages

The last line of a process log may belong to its launcher rather than its agent. A fixed last-lines window can miss a valid completion record when routine launcher messages follow it.

1. Preserve the original log. Recognize only documented launcher tags in a contiguous trailing block when locating the agent's final output. A matching line elsewhere in the log is not a trailing block.
2. Require the completion record at the final nonempty agent line. An example quoted in the prompt, an earlier record, or a record followed by more agent output cannot satisfy that requirement.
3. Keep signal lines and unrecognized warnings visible. Inspect process termination evidence separately; removing routine launcher messages does not prove that the worker completed successfully.
4. Test a valid record followed by many launcher lines, an echoed example, later agent output, and a terminated worker with no final record. Preserve the distinction between a valid report of failure and successful work.

This is a parsing boundary, not permission to ignore output after a success claim. If the launcher format is unknown, report that completion could not be verified.

[Documentation evaluation and limits](../reports/evals/2026-11-07-terminal-evidence-and-repeated-anecdotes.md#completion-record-cases).

## 25. Recover the Measurement Without Changing the Score

A health probe can fail before it measures the system. Retrying that failed measurement may help; retrying an unfavorable score until it passes invalidates the evaluation.

1. Capture the command's exit or signal and its structured error, including errors returned on standard output. Keep raw prompts, credentials, and sensitive payloads out of diagnostics.
2. Retry only recognized transient failures in a read-only probe, within a fixed attempt budget. Use a fresh isolated session when the previous session may be damaged. Authentication, invalid arguments, and missing executables need repair, not repeated attempts. Unknown failures remain unresolved.
3. Clean up probe-owned sessions after failed attempts and terminal failure as well as success. Keep other workers' sessions untouched, and preserve the attempt evidence outside the disposable session.
4. If retries are exhausted, report the measurement as unavailable. Dependent checks have no valid measurement; they have neither passed nor established a behavioral defect. Keep any protective action conservative without changing the scoring threshold. Report one measurement failure with its affected checks, instead of emitting a separate defect alert for each missing score. Once a valid measurement exists, genuine failures still receive their own results.
5. Retain failed-attempt counts even when a later attempt completes. State separately whether retry and cleanup worked and whether a complete scored report exists.

Exercise transient recovery, deterministic failure without retries, and exhaustion with cleanup. Read-only probe retries do not authorize replaying writes whose effects are uncertain.

## 26. Diagnose Timed-Out Work From Its Transcript

A quiet gateway log does not prove a provider stalled. The timed-out session may contain repeated tool calls that the gateway log never records.

Correlate timeout records with the session's stable run identifiers, tool calls, results, and timing. Distinguish repeated work, provider errors, queue waits, and unknown causes. Several tool records from one run are not several independent incidents. Preserve unknown classifications when evidence is missing.

Repair the demonstrated cause. Repeated status checks may need a shared check budget and an enabled loop detector; a provider timeout requires provider evidence. Keep prompt instructions distinct from runtime enforcement: a model can disobey a one-check instruction, and a detector for identical calls can miss rephrased commands.

Verify effective configuration, including per-agent overrides, and exercise the actual scheduled path. Record configuration preservation, short behavioral checks, and the required reliability observation period separately. A configuration check can pass while historical runtime failures remain in the observation window. Keep those failures visible and retain the full required window before claiming reliability.

[Documentation evaluation and limits for both patterns](../reports/evals/2026-09-17-failure-boundaries-and-run-records.md).

## 27. Preserve Evidence and Check the Exact Run

Two successful runs can destroy each other's evidence when both write to a date-only filename. Giving each workload a name helps, but repeated runs of the same workload still collide.

1. **Name the workload and preserve every attempt.** Include a bounded workload label in the artifact name. Create files exclusively; if the name exists, choose another suffix and retry the exclusive creation. An existence check followed by an ordinary write leaves a race between writers.
2. **Return the path that was written.** Include it in both human-readable output and structured results. Pass that path to downstream checks instead of reconstructing a filename or selecting the newest date match.
3. **Verify identity as well as existence.** Check the exact expected item identifiers and count, and reject evidence older than the current run. Use a producer run identifier when available; a timestamp alone cannot distinguish concurrent runs.
4. **Record an empty result explicitly.** A run that finds nothing eligible can produce an artifact with an empty item set and a reason. Validate that outcome against the expected empty set; a missing file is still missing evidence.
5. **Keep evidence separate from permission to publish.** A complete artifact may contain a failed quality verdict. Checking its identity and freshness cannot turn that verdict into a pass.

Exercise a same-name second run and compare the first file byte for byte. Also try a stale file with matching item identifiers, a missing item, an explicit empty result, and a complete artifact with a failed verdict. Test concurrent writers separately before claiming the storage path is race-safe.

## 28. Count Completed Checks Separately From Passing Checks

A check that returns a defined failure verdict completed its measurement. A check that never ran, crashed before producing a verdict, or could not read its inputs did not. Reporting both as an unfinished run hides the repair that is needed.

Define each check's result contract, including which exit codes represent completed positive or negative verdicts and which mean the measurement was unavailable. Record completion and verdict separately. Do not infer those meanings from a universal rule that every nonzero exit is a crash.

Keep an expected check inventory independent of the returned results. Compare expected identifiers with completed identifiers as well as counts: three passes out of four required checks cannot produce an all-clear, and a duplicate result cannot replace a missing check. Preserve any genuine negative verdicts even when another check is unavailable.

Report the failed checks and the unavailable checks by name. Group consequences of a missing upstream measurement under that one cause. A healthy report requires complete coverage and the contract's passing verdicts; a completed run alone is insufficient.

[Documentation evaluation and limits](../reports/evals/2026-09-19-evidence-and-verification.md).

### Verify the Stored Scheduler Result

A review can finish successfully while finding defective work. If its reply begins with a scheduler's reserved failure marker, the scheduler may record the review itself as failed. That changes retries and alerts even when the report is complete.

Define the job's deliverable before assigning its run status. For a review job, a completed negative finding is a valid result. For a repair job, an unresolved defect can mean the requested deliverable is still missing. Keep the finding, run status, and delivery status separate; report each from its own evidence.

Inspect the scheduler's stored result as well as the original reply. Some schedulers remove control markers before saving an error message, so the marker's absence in storage cannot prove that the agent omitted it. Trace the transformation or use an authorized, isolated trial. Keep that trial separate from proof that the normal job follows corrected instructions.

A detector based on report length, headings, or links is a heuristic. A genuine failure can contain a long report, and a false failure can be one short sentence. Test both cases and prefer structured status fields when the scheduler exposes them. State which ambiguous cases remain unclassified.

[Documentation evaluation](../reports/evals/2026-10-23-scheduler-results-and-owned-defects.md#scheduler-cases).

## 29. Keep Known-Defect Exceptions Separate From Acceptance

A regression check can acknowledge an existing defect while still preventing it from being accepted as finished work. That exception needs a narrower contract than an ordinary passing result.

First compare the documented behavior with the tool's output. A successful validation command cannot prove it printed a promised summary. Repair the behavior or the claim. If the repair remains queued, preserve the failed review and make any temporary exception explicit.

Bind the exception to the exact defect, its owning task, the permitted unfinished states, and the latest relevant review or completion record. An older failed review cannot justify an exception after a newer record claims completion. If the task moves into acceptance, the promise changes, another defect appears, or the supporting record cannot be verified, withhold the exception.

Report an acknowledged defect separately from a passing task. The exception can keep a recurring check from repeatedly rediscovering the same openly rejected work; it cannot authorize release, close the task, or lower its acceptance criteria.

Exercise the boundaries with an unchanged queued defect, a premature completion claim, a changed promise, and missing supporting evidence. Also verify the ordinary recovery paths: the promised output exists, or the unsupported promise has been removed. Retire the exception when the contract is repaired.

[Documentation evaluation and limits](../reports/evals/2026-09-19-bounded-exceptions.md).

### Track a Known Defect Without Calling It Fixed

A system can meet its minimum operating threshold while a stricter diagnostic check still finds a defect. Report those results separately. The diagnostic check must preserve the failure until its own condition is met, even when the system remains usable.

Give the failed check an owner, a named repair, a review date, and an observable condition for clearing it. If the reporting system supports a waiting section, show the known failure there with its owner. This changes how the work is routed; it does not turn the result into a pass or satisfy a release requirement.

When a check reads a saved report, validate the score, required fields, and freshness against the check's declared contract. Report missing, malformed, or stale evidence separately from a measured defect, and never treat it as a pass. Preserve timestamped results when a later run can overwrite an earlier failure. Report case identifiers only when the evidence contains them.

Test a failing score, a boundary score, a fully passing score, and unavailable evidence. Keep the parser's test result separate from the system's score. A passing parser test does not prove the defect was repaired, the running service changed, or a later scheduled check succeeded.

[Documentation evaluation](../reports/evals/2026-10-23-scheduler-results-and-owned-defects.md#diagnostic-cases).

### Bind Historical Failure Acknowledgements to Exact Evidence

An old killed run can remain a known failure without producing the same unexplained alert on every check. Record that acknowledgement separately from successful completion.

Bind it to the exact record name, a content hash that identifies its bytes, and the specific failure being acknowledged. Include a reason, date, supporting evidence, and a fixed historical cutoff. Validate the acknowledgement data before using it; a broad directory or date exemption can hide unrelated failures.

If the bytes change, the failure type changes, or a later run fails, require a fresh decision. An acknowledgement for one record must not suppress another record with the same symptom. Preserve the original failed record and show acknowledged failures separately from passing work and unresolved failures.

Exercise an unchanged acknowledged record, changed bytes, a different failure, and a new run beyond the cutoff. Reject duplicate or malformed acknowledgement entries. A lower alert count after this change measures reduced repetition; it does not prove that historical work succeeded or that the underlying defect was repaired.

[Documentation evaluation and limits](../reports/evals/2026-11-07-terminal-evidence-and-repeated-anecdotes.md#historical-failure-cases).

## 30. Separate Fixture Tests From Live Evaluation

Offline fixtures let you build a client and its evaluation reports before a service is available. A passing fixture suite establishes the local behavior it exercised. Authentication, current service behavior, model quality, and production reliability still need their own evidence.

Keep the origin of each result attached to its claims:

| Evidence | What it can establish | What remains unverified |
| --- | --- | --- |
| Synthetic answers | Parsing, output shape, calculations, and tested failure paths | Model accuracy, service latency, and actual usage |
| Replay of recorded answers | Compatibility with the captured examples | Current endpoint behavior and current model quality |
| Live responses | Observed behavior for the named inputs, version, and run | General reliability outside the measured conditions |

Label the mode in the report heading and retain provenance per result. If a report includes several modes, keep their summaries separate. Mark calculated usage estimates as estimates; leave unavailable measurements unknown. A simulated agreement score cannot justify choosing a model or changing a quality threshold.

Exercise the command that users will run and inspect its returned values, output, and exit status. A file-existence assertion alone cannot establish that the command works. Use synthetic or sanitized inputs in shareable fixtures; replayability does not authorize copying private source text into a public artifact.

Track local implementation and live acceptance separately. When a required service is unavailable, record the passing local checks, name the missing live cases, and assign an owner and a review date. Keep those acceptance criteria open. Completing a useful offline slice does not complete a parent task that requires live results.

[Read the documentation evaluation for evidence and limitations](../reports/evals/2026-09-19-fixture-evidence-and-review.md).

### Test Optional Integrations When Enabled

A test that confirms an integration is disabled by default proves only the default restriction. Exercise the enabled path separately and verify that it reaches an implemented operation, processes a representative response, and handles a relevant failure.

Keep local and live evidence distinct. A controlled test response can establish request construction and response handling without credentials or an external call. It cannot establish authentication, provider availability, or live performance.

If explicit opt-in still reaches an unimplemented placeholder, record unfinished functionality. Do not describe it as a missing-credential problem without evidence. Preserve the passing disabled-mode check, but keep the enabled-path requirement open. Optional use does not make a promised implementation optional.

[Documentation evaluation and limits](../reports/evals/2026-10-17-changing-inputs-and-meaning-checks.md#integration-cases).

## 31. Recover Interrupted Jobs From Verified Effects

A timeout can arrive after a job has published its result. Restarting the whole job can then publish it again. A longer timeout may reduce interruptions, but it does not make retries safe.

Track the scheduled occurrence separately from each execution attempt. Give every external action a stable operation key that survives retries. Keep publication and its status message as separate actions: a verified publication with a missing summary needs only the summary, not another publication.

Record intent before an external action and retain the destination's confirmation afterward. Store the operation key, result identifier, and evidence time in a durable record. Validate required fields before trusting that record. Missing or malformed evidence means the outcome is unknown; it cannot establish either success or permission to repeat the action. A repeated record update must report the same state that a subsequent read returns.

**A local receipt alone cannot guarantee one external action.** The process can stop after the destination accepts the action but before the receipt is saved. An atomic file write protects the file from partial contents; it does not close that gap between systems. Prefer a destination-supported idempotency key: repeated requests with the same key refer to the same operation. Otherwise, reconcile the exact operation against destination evidence before retrying. If that evidence is unavailable or ambiguous, preserve the uncertain state and require resolution instead of automatically repeating the write. Concurrent attempts also need an explicit ownership or deduplication mechanism.

Test the boundaries, not only the record writer's happy path:

- Interrupt before the action, after destination acceptance, and before and after recording confirmation.
- Retry each case and count actual external effects as well as returned states.
- Exercise missing confirmation identifiers, malformed records, repeated updates, and concurrent attempts.
- Preserve independently reproduced failures even when the existing suite passes.

Separate the implementation result from its live acceptance. A passing local suite, an increased time limit, or proof that a defective proposal is inactive cannot establish that interruption recovery works. Keep those claims separate until the corresponding cases have run.

### Distinguish Unsent, Uncertain, and Confirmed Delivery

A missing message identifier does not establish whether a send happened. Store delivery state separately from the optional identifier, with different meanings for each case:

| Evidence | Required action on retry |
| --- | --- |
| Publication is verified, but sending has not started. | Reuse the published result. Prepare only the missing summary. |
| Sending was recorded before the request, but no outcome was saved. | Check the destination before deciding whether to send again. |
| The destination confirmed success without returning an identifier. | Record explicit completion. Do not treat the missing identifier as an unsent message. |
| The destination confirmed success and returned an identifier. | Save the identifier with completion and skip another send. |
| The saved record is malformed or unreadable. | Preserve it and withhold publication and sending until the evidence is resolved. |

If a helper uses an optional confirmation argument, distinguish an omitted argument from an explicit successful-send marker. Omitting confirmation records only the completed publication. A successful-send marker is valid only after confirmed delivery. Repeating either update must return the same state that a fresh read returns.

Save the verified publication identifier immediately. Immediately before sending, persist the sending state and require that write to succeed. This order lets a retry recover the existing publication while treating an interrupted send as uncertain.

If destination history contains the matching summary, save its existing identifier. If no match appears, resend only when the successful history read covers the entire scheduled occurrence. Partial history, visibility delays, and unavailable reads leave delivery unresolved. Keep the original scheduled date and time zone across retries, including attempts after midnight.

These records do not make publication, delivery, and local storage one atomic operation. Test the interruption windows and concurrent attempts separately.

[Documentation evaluation and limits](../reports/evals/2026-10-19-delivery-states-and-review-findings.md#delivery-cases).

### Verify Complete Delivery and Regenerate Retry Inputs

One logical send can become several physical messages. A transport receipt may list fewer IDs than the destination ultimately displays. Before calling a long message delivered, read back the destination, verify the expected sender, and compare the complete ordered content, including its final instruction. Permit only named presentation transformations, such as whitespace or emoji rendering. Preserve the original content for comparison.

If readback is incomplete, record delivery as uncertain and investigate the missing parts. Repeating the whole send can duplicate parts that already arrived.

Test duplicate suppression with regenerated inputs from the next scheduled period. Changing a batch label alone can miss identifiers that embed a date elsewhere in the payload. In a separate duplicate comparison, normalize only specifically identified time-derived fields that do not change the requested operation. Retain meaningful identity, prior values, content, and source fingerprints in that comparison. Preserve saved operations, authorization hashes, and approval records; the comparison must not manufacture authorization for a changed operation. A meaningful change must remain eligible for a new delivery with valid authorization.

Exercise the production branch that reads the delivery record. A preview that exits before that branch cannot prove duplicate suppression. Verify both zero sender calls for an unchanged pending operation and an allowed send for a genuine change. Concurrency and the gap between a successful send and saving its receipt remain separate cases to test.

[Documentation evaluation](../reports/evals/2026-09-23-identifiers-delivery-and-scope.md#delivery-cases).

## 32. Define What Must Match Before Comparing Configuration

A service may update a revision identifier or modification time when it applies one requested setting. A byte-for-byte comparison detects those changes, but it cannot decide whether they violate the intended contract.

Before making the change, name the required comparison: exact bytes, selected settings, or structured configuration with explicitly allowed service-generated metadata. Preserve the original before and after snapshots. If metadata is excluded from the functional comparison, list each excluded field and retain its values in the evidence. Do not ignore every field with a convenient name or relax the comparison after an unexpected failure.

For example, changing a job's time limit may legitimately update its revision and modification time. Verify that the requested limit changed and every other functional setting stayed the same. A changed destination, schedule, or message remains an unintended change even when the metadata also changed. Read back the live configuration; a prepared patch does not prove activation.

Keep literal requirements literal. If the contract requires identical bytes, a removed trailing newline still fails that criterion. Record the mismatch and resolve the contract; do not silently rename a semantic match as a byte match. A corrected comparison also cannot repair unrelated implementation defects or supply missing live evidence.

[Documentation evaluation and limits](../reports/evals/2026-09-21-retry-boundaries-and-contracts.md).

## 33. Separate Quoted Names From Notification Targets

A report may quote a person without asking them to act. A sender that turns every known name into a mention can notify people who were only discussed. A sender that rejects every plain name can block an otherwise valid report.

Give the sender an explicit distinction between quoted content and addressees:

- Preserve quoted names as text. Use verified mention tokens for people who own an action, receive a question, or must respond.
- In quoted-content mode, relax only the plain-name check. Keep sender-identity checks, directory verification, and unresolved-token checks active.
- Verify the exact draft before sending. After delivery, inspect the rendered content for unintended notifications.

Quoted-content mode does not mean that nobody can be notified. Explicit mention tokens can still notify their recipients. State which behavior was verified, and retain the saved draft when delivery fails so recovery can inspect the original text.

[Documentation evaluation](../reports/evals/2026-09-23-identifiers-delivery-and-scope.md#quoted-content-cases).

## 34. Check Backup Boundaries Before an Update

A backup can fail because a symlink inside the workspace resolves outside the archive's declared assets. Rewriting an absolute link as a relative link does not change its destination.

Before updating the runtime, inspect links using the backup tool's boundary rules and exclusions. For each escaping link, identify the owner and whether the target is essential state or a reconstructable dependency. Preserve the inventory before changing the layout.

For reconstructable environments, use a supported self-contained layout or move them outside the backed-up tree and update their callers. Verify that those callers still work. Avoid blanket link deletion or copying platform interpreters without checking their runtime dependencies.

Run the supported backup verification and retain the resulting archive location and evidence. If only a limited rescue set is available, name its omissions and whether it satisfies the update's recovery requirement. Archive integrity verification does not prove a successful restore; record restore testing separately.

[Documentation evaluation](../reports/evals/2026-09-23-identifiers-delivery-and-scope.md#backup-cases).

## 35. Keep Ownership of Writes After a Deadline

A timer can reject a write while the writer continues changing files. Restoring the original bytes immediately is unsafe: the unfinished writer can overwrite that restoration. A rollback receipt returned only on success also leaves partial failures without a recovery handle.

Capture the original state and establish exclusive write ownership before starting the mutation. Keep the restore operation available independently of the writer's return value. At a deadline, retain ownership through this sequence:

1. Signal cancellation and prevent downstream work from starting.
2. Wait for the writer and its cleanup to finish. If cancellation is unsupported, use an isolated worker with a bounded termination-and-join path.
3. Restore the original state only after the writer can no longer mutate it. Release only locks and temporary files owned by this operation.
4. Verify the restored state before exposing the failure to the caller. Suppress publication and success records for the rejected operation.

If the writer cannot be stopped or restoration cannot be verified, report unresolved state and block dependent writes. A timeout alone cannot establish that rollback completed. External effects require their own cancellation or reconciliation contract.

Exercise writers that finish before, at, and after the deadline. Include partial writes, rejection without a receipt, delayed cleanup, and ignored cancellation. Inspect state when rejection becomes visible and again after the late writer would have finished. Also retain a successful-write control and an ordinary downstream-failure rollback case.

[Documentation evaluation and limits](../reports/evals/2026-09-25-write-ownership-and-selection.md#deadline-cases).

## 36. Make Quiet Decisions Preserve the Normal Workflow

A classifier that suppresses an agent run can hide work when its input is incomplete or stale. Treat a quiet decision as a narrow optimization with an explicit fallback.

Keep the selector disabled until its behavior has been evaluated. Disabled mode should perform no input reads, provider calls, or state writes. In enabled mode, take a complete bounded snapshot and validate the returned choice, numeric confidence, and input freshness. Recheck the relevant state before accepting quiet. Reader warnings, oversized input, changed state, invalid output, timeouts, and missing decision records should all retain the normal workflow.

A command called “peek” may initialize missing state. Inspect the reader's implementation and compare state before and after evaluation. A snapshot check reduces risk but cannot close every race with a remote producer; stronger suppression guarantees need coordination with that producer.

Record the input fingerprint, selected outcome, confidence, fallback reason, and evidence needed to pair the decision with the normal workflow's result. Keep private source text out of public evidence. A valid non-quiet selection still runs the normal workflow; it does not grant permission to execute an action.

Start with shadow evaluation: record selections while continuing the normal workflow on every case. Measure missed work against independent labels or observed outcomes before enabling suppression. A provider's confidence and agreement between two automated graders cannot substitute for that evidence. Preserve unlabeled cases as unknown and report them outside the graded denominator.

Test empty input, an important pending item, unreadable state, and a state change during selection. Include a receipt-write failure and a provider timeout. Passing those fixtures verifies local fallback behavior; it does not prove that the classifier recognizes every important item.

[Documentation evaluation and limits](../reports/evals/2026-09-25-write-ownership-and-selection.md#selection-cases).

## 37. Keep Dry Runs From Creating Result Evidence

A command wrapper can skip execution while the shell still creates or truncates its redirected output. In `run collect > results.json`, the shell opens the file before `run` decides whether to execute `collect`. A successful dry run can therefore leave an empty file that later looks like a failed capture.

Put the dry-run branch outside the redirection and any result-file creation. Print the planned command without opening its capture destination. Keep an explicitly labeled plan or rehearsal log separate from files reserved for executed measurements.

A skipped capture has no result. An executed capture that found nothing may have a valid empty result under its documented format. Preserve that distinction; writing a made-up success object into an empty file would conceal the defect.

Exercise the command's entry point in a temporary directory with a collector stub that fails if invoked. Verify that a dry run neither calls it nor creates result files, and leaves any pre-existing result bytes unchanged. Retain an executed-capture control. Keep historical malformed artifacts as evidence of the original failure; a later repair does not make the earlier run successful.

[Documentation evaluation](../reports/evals/2026-09-27-evidence-and-effort.md#dry-run-cases).

## 38. Check Shared Size Limits at the Writer

A periodic audit can repeatedly report an oversized startup context after the writer that enlarged it has already reported success. Connect the same budget check to that writer's completion path so the problem is attributed to the operation that introduced it.

Measure the complete configured input set, not only the file being edited. Report the observed total, the limit, and the largest contributors. Run the check after the canonical write and before reporting workflow success. If the measurement is unavailable, report it as unverified rather than within budget.

Be explicit about the guarantee. A post-write check detects an oversized write; it does not prevent it or roll it back. If invalid content must never become visible, validation and publication need a coordinated design that also handles concurrent writers. Keep periodic auditing as coverage for other writers and later changes.

Trim stale summaries into durable references while retaining current decisions and unresolved work. Test under-limit and over-limit inputs through the configured audit path, plus an unavailable measurement. Treat headroom as an operational choice; do not invent a universal token limit.

[Documentation evaluation](../reports/evals/2026-09-27-evidence-and-effort.md#size-limit-cases).

## 39. Check Data Coverage Before Building a Retrieval Fix

A proposed search improvement may depend on links or answer records that the corpus does not contain. Establish whether the proposed mechanism can reach the required evidence before changing retrieval code.

For each failed case, check whether the expected answer still exists, whether it has an indexed record, and whether the permitted link direction and hop limit can reach it. Then apply the rest of the acceptance contract: rank limits, source authority, required secondary evidence, and exclusions. Reachable evidence alone does not establish that a repair can make the case pass.

Set the minimum coverage needed to justify implementation before inspecting the results. Report reachable cases separately from cases the constrained repair could plausibly fix. Keep missing records, absent links, stale expectations, ranking defects, and policy conflicts as distinct causes.

If the prerequisite fails, preserve the diagnosis and leave the implementation unchanged. Route missing records and links to corpus maintenance; correct stale expectations only against current authoritative evidence. Re-evaluate coverage after those repairs. A local retrieval probe does not verify the live tool path, and projected gains remain projections until measured.

[Documentation evaluation](../reports/evals/2026-09-29-assertions-context-and-feasibility.md#retrieval-cases).

## 40. Trim Startup Instructions From Observed Use

Repeatedly appending instructions can crowd useful guidance out of the context an agent receives. Review representative session evidence before deciding which material to move out of startup context.

Separate human-driven, scheduled, and delegated sessions using their provenance. Inspect the loaded payload, including ordering and truncation, rather than assuming every source file reached the model. Support proposed edits with verifiable excerpts from distinct sessions and keep those private excerpts outside public reports.

Distinguish a harmful instruction from one that the agent failed to follow. Repeated noncompliance without demonstrated harm is a reason to improve visibility or enforcement. A relevance grader's failure to find a quotation is also weak evidence for removing implicit tone, identity, or safety guidance.

Move specialized procedures into durable references without losing their content. Keep short discovery triggers and necessary authority boundaries in the always-loaded material. Apply the workspace's existing approval rules to protected instructions; an optimization proposal grants no additional authority.

Measure the payload served to each audience after the change. Exercise rare actionable branches as well as routine quiet runs. Report token savings separately from behavioral improvement, and leave compliance gains unverified until follow-up observations support them. Preserve unrelated baseline failures in the evaluation.

[Documentation evaluation](../reports/evals/2026-09-29-assertions-context-and-feasibility.md#context-cases).

## 41. Attribute Validation to the Worker That Made the Change

Concurrent workers can share a directory while producing unrelated files. A finishing worker's validation may encounter a sibling's half-written artifact if it scans everything newer than its start time. The resulting failure identifies a timing overlap, not necessarily a defect in the finishing worker's output.

Prefer a complete record of files created, changed, or deleted by the worker. Keep this ownership record separate from the paths it may edit and the paths its tests may read. A mentioned path, a shared working-tree change, or a recent modification time does not establish who wrote a file.

When the runner accepts a declared file list:

- Validate every applicable owned file, including one whose name resembles another task.
- Treat a missing or unreadable list as unavailable scope evidence. An empty list represents an explicit claim of no writes; it is trustworthy only if the producer recorded the complete run.
- Record deletions separately and check their required effects. A deleted file cannot pass a parser check by disappearing.
- Preserve separately required checks, such as an explicit claims manifest, even when they inspect paths beyond the write list.

A task-name filter can be a temporary fallback when ownership records are unavailable. Show each exclusion and state the naming assumptions. Untagged sibling files and misleading names remain failure modes. Report that limitation instead of claiming complete isolation.

Verify both sides of the boundary: a valid owned file beside an unfinished sibling must avoid false rejection, while a broken owned file must still fail. Include absent scope evidence and an explicitly owned file with a sibling-looking name. Record how the file list is produced; a passing parser cannot establish that the list is complete.

[Read the documentation evaluation and its untested runtime limits](../reports/evals/2026-10-01-ownership-sources-and-review.md#ownership-cases).

## 42. Measure Retrieved Sources Separately From Matching Answers

A retrieval result can contain the expected words while missing the source that supports the answer. Report answer correctness and source retrieval as separate measurements.

Declare the expected source before measuring the candidate. Verify that the source is admitted by the corpus policy and still supports the unchanged question. If a citation is stale, repair it against independent evidence or preserve the unresolved case for review. Selecting whichever source happens to rank would hide a retrieval defect.

Check source identity within the agreed result limit using explicit path-normalization rules. A file match requires the complete normalized path; a directory match requires a path boundary. A substring match can credit an unrelated source with a similar name.

Keep the denominators visible:

| Measurement | Eligible cases |
| --- | --- |
| Answer correctness | Cases with a defined answer or abstention expectation |
| Source retrieval | Positive cases that declare a required source |
| Negative controls | Cases that require abstention; source retrieval is not applicable |

When an authorized exception permits a known source miss, retain the measured miss and record its reason, date, and scope. The exception may affect acceptance; it must not increase the source-hit numerator. A passing overall verdict can therefore coexist with incomplete source coverage, which the report must still show.

Exercise a matching answer from the wrong source, a correct answer from the declared source, an abstention case, and a documented exception. Preserve these separate results in the report consumed by release decisions. Improving a grader's honesty does not establish that retrieval improved.

[Read the documentation evaluation and its untested runtime limits](../reports/evals/2026-10-01-ownership-sources-and-review.md#source-cases).

### Identify the Failed Passage and the Question's Date

A search can return the correct file first and still miss the passage that answers the question. Record the exact passage and its position within the measured result limit. Matching words elsewhere in the results do not establish that the answer was retrieved.

Before changing search behavior, compare each failed question with its expected answer, the returned passages, and the maintained source:

| Evidence | Initial diagnosis | Next check |
| --- | --- | --- |
| The source answers the unchanged question, but that passage is missing from the results. | Retrieval selection failed. | Inspect ranking and source eligibility without changing the expected answer. |
| A question asks for current status, but its expected answer describes an earlier milestone. | The test may be outdated. | Verify newer evidence and propose a dated historical question or an authorized expectation change. |
| The answer is returned, but a required uncertainty label is absent from the source. | The source may be incomplete. | Inspect source metadata and label handling before changing ranking. |
| A test names duplicate crowding, but its recorded duplicate count is zero. | The test name does not explain the miss. | Retain the observed answer omission and investigate its cause separately. |

A proposed test correction is not a passing result. Preserve the original failure and use the normal review process before editing controlled test data. If source maintenance is paused, keep the proposed source repair pending.

State what the saved search record can prove. A shortened first passage and file paths for later results cannot reconstruct every returned passage. An aggregate word-match flag cannot identify which passage matched. Distinguish what the evaluator examined from what the log retained, and leave unsupported positions unknown.

[Read the documentation evaluation and its limits](../reports/evals/2026-11-05-recall-diagnosis-and-procedure-steps.md#recall-cases).

## 43. Make Clearer Writing Preserve the Facts

A clearer update can still be wrong. Replacing "daily" with "every weekday" changes a schedule even when every number remains unchanged. Review readability and factual accuracy separately.

1. Name the reader and the decision or action the message must support. Start with what happened and its practical effect.
2. Replace internal shorthand with ordinary words. When an exact identifier is needed, give it a plain label and a usable link. Explain unfamiliar technical terms on first use.
3. Write complete sentences. For actions the reader must perform, put one action in each numbered step and say where to perform it.
4. Compare the rewrite against the source. Preserve numbers, dates, frequency, time zones, conditions, ownership, uncertainty, and requests. A check for retained numbers cannot detect every change in meaning.
5. Review the final text against an accepted example for that audience. A preference over a worse draft is useful evidence, but does not by itself establish adequate quality.

Keep one maintained set of writing rules with audience-specific exceptions. Agent instructions can retain exact tool names and concise technical vocabulary. Human-facing results still need the reader's context. Public short-form writing may keep its natural rhythm without importing unexplained internal shorthand.

A vocabulary checker can flag likely jargon. Treat it as an aid: quoted examples, common industry terms, and missing explanations require judgment. Separately check that scheduled messages, reports, and templates reference the intended rules. Instruction coverage proves that the rule is present; it does not prove that later writing is clearer or factually correct.

[Documentation evaluation and limitations](../reports/evals/2026-10-03-clear-writing-and-safe-recovery.md#writing-cases).

## 44. Isolate Tests Before Loading Side-Effecting Code

A test can reach real systems when the older code under test ignores a newly added dependency override. Passing a fake client is insufficient if another path can still start the real command.

Establish isolation before importing the module or running a baseline comparison:

1. Put test data and configuration in disposable locations. Check how each dependency actually selects its state directory; changing one environment variable may leave other discovery paths active.
2. Block real subprocesses and network clients at the lowest boundary the test can reach. Install that block before imports can capture a live function reference or execute startup work.
3. Exercise a deliberate attempt to use the blocked boundary. An unexpected call must stop the test before contacting a real service or changing real state.
4. Exercise an implementation that ignores the proposed override, as an older version might. It must remain inside the same isolation boundary.
5. Distinguish an expected assertion failure from a safety failure. If real state changes, stop the responsible test processes, preserve evidence, and investigate recovery within the task's authority. The accidental action is not successful live verification.

Use explicit, authorized integration tests when real service behavior is required. A mocked command boundary establishes only the behavior covered by that mock. Filesystem writes, child processes, alternate imports, and native clients each need their own isolation evidence when reachable.

[Documentation evaluation and limitations](../reports/evals/2026-10-03-clear-writing-and-safe-recovery.md#isolation-cases).

### Check the isolation contract before the call

A test-name filter selects tests; it does not block their side effects. Before calling code that can start real work, verify that the version under test honors the fake callback and disposable directories. Keep this check ahead of the call. An assertion after the call can detect damage only after it happens.

For a narrow regression check, inspect the required callback boundary without executing the unsafe implementation. Exercise three cases: the protected version, a copy with the precondition removed, and a copy with the precondition placed after the call. The latter two must be rejected before the operation can start. An older implementation that ignores the override must also be rejected without invoking it.

A source-pattern assertion can protect a specific known failure, but a matching string does not establish complete isolation. Keep lower-level process and network blocks in place. If a deliberate refactor changes the assertion's shape, review the boundary before changing the check.

Record before-and-after evidence for live state when a test promises to leave it untouched. A later clean run does not erase an earlier side effect. Keep the original failure, the prevention check, and the remaining incident investigation as separate results.

Read the [documentation evaluation](../reports/evals/2026-10-31-test-isolation-and-model-maintenance.md#isolation-cases) for reviewed cases and untested behavior.

## 45. Check Unattended Work Without Relying on Completion Messages

A worker may finish while its completion message is lost. Another worker may stop without producing its artifact. Unattended work needs an independent scheduled check that can resume the authorized task.

Before starting long-running workers, save the expected deliverables and how to verify each one. Verify the artifact at its destination: a worker's success message or a local list of links cannot prove that the required review, publication, or record exists.

Register the scheduled check before yielding control. Bind it to the intended task or session and specify its notification destination. Confirm that the schedule has a next run, then inspect an actual execution. Registration establishes that a job exists. A separate execution must demonstrate worker inspection, continued work, and alert delivery.

On each scheduled check:

1. Inspect every required deliverable and identify what is still missing.
2. Inspect worker state and saved output. Collect finished work even when its completion message was not delivered.
3. Before replacing a missing worker, inspect destination evidence to determine whether uncertain external actions already happened. Resume only missing, authorized work without creating duplicate publications.
4. Perform the remaining review and verification steps. Keep an active scheduled check while work remains, or record the precise reason continuation is blocked.
5. After verifying the final artifacts and required report, remove the temporary schedules so they cannot keep restarting completed work.

Allow time for review and recovery before the deadline. Test lost completion messages, stopped workers, incorrect session targeting, undeliverable notifications, and artifacts that exist but fail acceptance. A delivered notification alone does not prove successful recovery.

This is a scheduling and verification design. It does not install a recovery service or establish its live reliability. [Documentation evaluation and limitations](../reports/evals/2026-10-03-clear-writing-and-safe-recovery.md#continuation-cases).

## 46. Collect Worker Results Before Deleting the Worker

A background task can complete its work before the host saves all of its execution records. A check performed inside that task may therefore ask for evidence that cannot exist yet. Deleting the task immediately after completion can remove the evidence before its parent reads it.

Give the parent responsibility for the full sequence:

1. Start the worker with automatic deletion disabled when later verification needs its saved records. Record the exact worker identity.
2. Let the worker save results that are available during execution. Leave collection of host-generated completion records to the parent.
3. Wait for the worker to finish, then collect the expected records for that worker and attempt. If persistence is delayed, use a bounded retry and report missing evidence when the deadline expires.
4. Verify the required contents and save the result outside the worker's temporary state. A finished status alone does not establish that the records exist or are complete.
5. Save diagnostic evidence for a failed attempt before cleanup. Delete only resources owned by this check, after retaining the required evidence.

Test the host's lifecycle, including its unavailable states. A fake host that returns completion records while a worker is still running can make an impossible sequence pass. Include a running worker with no completion records, a finished worker with valid records, missing or delayed records, and cleanup limited to owned resources.

These tests establish the modeled ordering. A separate live check must confirm when the actual host persists records and whether completed workers remain readable. [Documentation evaluation and limitations](../reports/evals/2026-10-05-worker-evidence-and-repeat-failures.md#worker-lifecycle-cases).

## 47. Detect Repeated Failures Separately From Overdue Work

A scheduled job can fail several times before its last successful result becomes old enough to trigger an overdue alert. Check consecutive failed runs as well as result age. Keep the two measurements separate.

1. Record a compact outcome for each completed run. Include its identity, time, run type, and result. Bound both stored history and the amount a reader can load.
2. Define which outcomes belong to the scheduled sequence. Diagnostic attempts must not inflate it. Record successful recovery explicitly, and define which successful or intentionally skipped runs reset the count.
3. Include a newer last-run record without counting the same run twice. When history is missing, one failure record proves at most one failure. Missing or malformed evidence cannot establish an uninterrupted sequence.
4. Set warning levels for the job's actual schedule and cost of delayed detection. An early warning and an urgent warning can use different counts; neither count is a universal default.
5. Keep history-writing failures separate from the job's result. A failed telemetry write must not replace a successful operation with a failure, or hide a failed operation.

Report only approved diagnostic fields, such as a known error category, phase, or duration. Limit message size and exclude arbitrary error text or input content, which may contain private data. An alert about repeated failures is not evidence of data damage; any automatic pause or recovery action needs its own explicit policy and verification.

Test an isolated failure, repeated failures, recovery, manual diagnostics, duplicate records, missing history, malformed history, and failed history writes. Synthetic checks establish counting behavior. They do not prove live delivery or durability under concurrent writes. [Documentation evaluation and limitations](../reports/evals/2026-10-05-worker-evidence-and-repeat-failures.md#repeated-failure-cases).

## 48. Measure the Final Outcome of a Multi-Step Process

A component can pass its test while the complete process still misses its purpose. A detector may find an object yet leave part of it outside the applied mask. A text extractor may find a line but remove spaces that the next rule needs.

1. Define the user-visible outcome before comparing components. Record detection, downstream classification, and final output coverage separately, with a denominator for each measurement.
2. Save intermediate outputs with the inputs and expected results. Attribute each miss to the stage where it first occurs, so a downstream failure does not trigger an unrelated detector change.
3. Check how the metric treats merged or split outputs. A single region covering two expected regions can fail a one-to-one matching score while covering both. Keep both measurements when they answer different questions; do not replace a failed measure just to improve the headline.
4. Include negative examples and inspect over-processing, such as masking unrelated content. Better coverage can come with a cost that a success-only dataset hides.
5. Regenerate summary tables from the saved results. Keep the measured result, the recommendation, and the untested behavior distinct.

Synthetic data can make comparisons reproducible, but it limits the conclusion. Record whether the same author built the test data and tuned the method, and which input variations are absent. Mask coverage alone does not establish that hidden information cannot be recovered. A local demonstration does not establish real-world privacy or readiness for deployment.

[Documentation evaluation and limitations](../reports/evals/2026-10-07-outcome-evidence-and-source-authority.md#outcome-cases).

## 49. Keep Generated Summaries Below Their Supporting Sources

A generated summary can resemble a question more closely than the record it summarizes. Combining several search results can amplify that advantage when repeated matches from one document count as independent evidence.

For a question whose answer must come from an authoritative record, make that requirement part of retrieval ordering:

1. Verify that the supporting record still contains the relevant fact and is valid for the question's time and scope. Preserve historical retrieval when the question asks about the past.
2. Record each candidate's source and whether it is a generated summary. Check how multiple matches from the same document contribute to its score. More matches from one document do not create more independent sources.
3. Apply the declared source-ordering rule when a summary competes with its supporting record. Retain the summary as useful context without letting its wording alone determine authority.
4. Test a case where the summary scores higher before the authority rule is applied. Also test a case with no summary, so the repair preserves the intended ordering of ordinary results.
5. Exercise changed summary wording across updates. Keep the expected source and acceptance standard fixed during the ranking comparison.

A narrow ordering repair can prevent a summary from taking first place while leaving duplicate score contributions unresolved. Report those as separate issues. Verify the running service after deployment before describing local comparison results as a live improvement.

[Documentation evaluation and limitations](../reports/evals/2026-10-07-outcome-evidence-and-source-authority.md#source-ordering-cases).

## 50. Verify Waiting Limits Across the Whole Process

A process can respect its own waiting limit while the command that launched it keeps running. A background child may keep an output pipe open, leaving a log reader waiting after the child-wait deadline has expired.

1. Record each time limit separately: the tool's command limit, the overall job budget, the child wait, and output collection. Measure elapsed time through the launcher's final return.
2. Check whether background work survives the agent's exit. A wait cannot recover a task the host already stopped. Keep required measurements in a tracked execution path supported by that host.
3. When waiting for surviving work, identify only processes owned by that run. Account for children that change parent or process group. Bound output collection as well as process waiting, and preserve the original agent result.
4. Define what happens when the deadline expires. Preserve available logs, report unfinished work, and apply only the authorized cancellation policy. Waiting does not itself authorize killing a task.
5. Test the complete launcher with a child that inherits ordinary output, a child with redirected output, no remaining children, and an agent error. Exercise each supported output mode and the disabled-wait setting.
6. Verify the required result files and their contents before reporting completion. Keep the real-workload check open when only simulated workers have run.

A helper-only test cannot prove the overall time limit. Redirecting output in every test can also hide the connection that keeps the launcher alive. Report a reproduced failure as unresolved even when component tests pass.

[Read the documentation evaluation for reviewed cases and limits](../reports/evals/2026-10-09-waiting-results-and-draft-retention.md#waiting-limit-cases).

## 51. Keep Failed Searches Separate From Empty Results

An empty task list can mean there is no matching work, or that the request never succeeded. Those outcomes require different reports.

1. Read the tool's supported parameters. Use structured filters for identities and states when the interface requires them; search syntax from a website may not work through its API.
2. Check both the transport result and the returned error fields before counting records. Preserve raw errors as text. If a structured summary is needed, create valid structured data that explicitly records failure.
3. Validate the response shape, requested identities, states, and pagination. A nonzero count alone does not prove that the filter worked. Apply any remaining local selection rules explicitly.
4. Report zero matches only after a successful request with understood scope and complete pagination. Otherwise report the result as unavailable or incomplete.
5. Correct the maintained instruction that taught the bad request. Check other active examples and scheduled instructions for the same mistake. Keep historical examples distinguishable from commands an agent should execute.
6. Test the rejected request, a valid empty result, and a successful filtered result. Confirm the repaired behavior in the normal scheduled output when that is part of acceptance.

A filename ending in `.json` does not make error text valid JSON. Keep the raw response and a parseable summary separate, and verify both before using them as completion evidence.

[Read the documentation evaluation for reviewed cases and limits](../reports/evals/2026-10-09-waiting-results-and-draft-retention.md#search-result-cases).

### Preserve Existing Data When Collection Fails

A collector can return no usable records after an access, quota, or network failure. Do not replace an existing curated list with that result.

Require successful collection, understood coverage, and validated records before replacing saved data. If partial results are allowed, define that policy explicitly. For a valid empty result, use an explicit clearing rule; the absence of records alone does not authorize deleting the previous list. Preserve the existing data and report why no replacement was made when these conditions are unmet.

Verify preservation byte-for-byte after failed and incomplete collection. Also test a valid nonempty replacement and an explicitly authorized empty replacement. A nonempty check alone cannot detect incomplete collection or distinguish a valid clear from a failed request.

[Documentation evaluation and limits](../reports/evals/2026-11-09-memory-events-and-background-work.md#collection-cases).

## 52. Keep Small Test Runs From Replacing Full Reports

A one-check success can hide unresolved failures if it overwrites the latest full report. Give diagnostic runs their own output location and record their coverage explicitly.

1. Select the report destination from the run's scope before execution. Only a complete suite may replace the dated full report or the latest-full pointer.
2. Save selected-check results separately. Record the selected checks, executed count, pass and fail counts, and run identity. Mark partial coverage in shared history so consumers can filter it.
3. Preserve the full reports for both passing and failing diagnostic runs. If no full report exists, a partial run must leave it absent.
4. Verify preservation by comparing the full reports byte-for-byte before and after a selected-check run. Exercise the main reporting command as well as its helpers, with isolated output paths.
5. Keep unresolved failures visible. Repairing a faulty check can reveal a genuine defect; classify the remaining finding and retain its failure result.

A report that says “one of one passed” describes one check. It provides no evidence about the checks that did not run. Separate output paths preserve that distinction only if the status page and history readers also respect the recorded scope.

[Read the documentation evaluation for reviewed cases and limits](../reports/evals/2026-10-11-report-scope-and-executable-examples.md#report-scope-cases).

## 53. Execute Published Setup Examples From a Fresh Folder

A command can work in its author's workspace because a required folder already exists. Shell redirection may fail before the documented program even starts.

1. Reproduce the example in a disposable folder or checkout containing only the stated prerequisites. Run the displayed commands in order, including directory creation.
2. Use a harmless stand-in for a paid or externally connected program when checking shell behavior. Confirm that it was invoked and that the expected output was saved and parsed.
3. Exercise the published timeout command. Record its exit status separately from the child program's status, and state any platform or option differences.
4. Distinguish successful completion, timeout, and incomplete output in the instructions. A created file alone does not establish that the program finished successfully.
5. If the guide is copied to another location, compare the final copies after the correction so readers receive the tested version.

For example, GNU `timeout` normally returns 124 when its limit expires; a directly terminated child can report a different status. Options such as `--preserve-status` change that contract. Check the exact invocation documented for the intended platform.

A stand-in proves the exercised command structure and file handling. It does not verify authentication, provider behavior, permissions, or a paid model run. State those limits beside the result.

[Read the documentation evaluation for reviewed cases and limits](../reports/evals/2026-10-11-report-scope-and-executable-examples.md#setup-example-cases).

## 54. Review the Full Entry Before Adding a Lesson

A review queue can make an old lesson look new by omitting the part of the existing record that already covers it. Read the complete entry, including dated additions, before deciding what to retain.

1. Compare the candidate with the complete existing entry. Identify the exact requirement or operational detail that is missing.
2. If nothing concrete is missing, record a reasoned skip without changing the entry. If a detail is missing, add only that detail within the authorized scope.
3. Preserve historical wording when only an addition is authorized. Route contradictions and changes to authority through the appropriate review process.
4. Verify the decision record, the resulting entry, and the item's resolved state. A passing unit test or an empty queue alone does not prove that the intended write occurred.
5. If recurrence prevention is part of acceptance, wait for a verified successful scheduled run before checking that the resolved item stays absent. A zero count before that run proves nothing about recurrence.

Keep one-time decisions separate from recurring automation. Resolving today's items does not install a consumer for tomorrow's queue.

[Read the documentation evaluation for reviewed cases and limits](../reports/evals/2026-10-13-release-requirements-and-complete-records.md#complete-record-cases).

## 55. Compare Individual Results on Verified Inputs

An unchanged test total can hide one lost answer and one gained answer. A shared revision label can also hide changes to files that the evaluator actually reads.

Before changing the implementation, record the comparison rule, target behavior, test runner, execution mode, and input data. Use the same verified input snapshot for the original and candidate versions. If the recorded revision omits mutable inputs, preserve a separate content snapshot or digest of those inputs. A matching label alone does not establish that the data stayed unchanged.

Compare individual passing and failing cases as well as totals and categories. List newly passing and newly failing cases, and explain each tolerated difference under the declared rule. Keep [release requirements separate from comparison baselines](#keep-release-requirements-separate-from-comparison-baselines); a fresh comparison does not authorize a lower minimum or excuse a privacy failure.

When a case changes outcome before the patch exists, characterize that instability on the unchanged implementation. Record the affected inputs and cases before judging the candidate. Report unstable cases separately; do not count their disappearance as an improvement or classify a newly failing case as pre-existing without evidence.

[Documentation evaluation](../reports/evals/2026-10-15-live-completion-and-comparison-evidence.md#comparison-cases).

### Record Changes to the Data Being Searched

Search results can change when another process edits the source collection. Record the implementation version and the files the search system reads, then check those files at the start and end of each measurement. Preserve per-question source identities alongside the answers. State which files the recording excludes.

A published revision label may omit live edits. File sizes and modification times can reveal changes, but they are weaker evidence than content digests: touching a file can change its metadata without changing its text. Describe that limitation when metadata is all the measurement records.

Compare repeated, independent runs before and after the intended change. If the task corrects stored information, distinguish that deliberate input change from unrelated edits made during the comparison. Keep the test questions and scoring rules fixed.

A changed file can alter collection-wide ranking statistics even when it never appears among the returned sources. Its absence from the first few answers does not prove that it had no effect. Record unexplained changes as unresolved and investigate them on controlled inputs.

Keep every changed outcome visible. If a declared comparison rule excludes unstable questions, exclude the same questions from both sides and report the original counts, adjusted counts, and denominators. Exclusion does not establish success or waive a privacy requirement.

[Documentation evaluation and limits](../reports/evals/2026-10-17-changing-inputs-and-meaning-checks.md#measurement-cases).

## 56. Keep Repeated Search Labels From Multiplying Evidence

A search index can overvalue an entry when several aliases repeat the same query word. Aliases are alternate labels for one entry, so repeated wording can outweigh a different entry that actually answers the question.

Inspect the contribution from each indexed field before changing ranking. If alias repetition causes the error, count each distinct normalized token once within that entry's alias field. Keep body-text frequency and other field weights unchanged unless their behavior is separately shown to be wrong.

Check the intended answer, an entry that matches more distinct query terms, and unaffected control queries. Compare individual results across the broader test set, including privacy checks. Keep local ranking results separate from claims about the running service.

This is a field-specific repair, not a rule to remove all repeated words from an index. Test any use case that intentionally gives repeated aliases additional weight before adopting the change.

[Documentation evaluation](../reports/evals/2026-10-15-live-completion-and-comparison-evidence.md#retrieval-cases).

## 57. Keep Generated-File Exceptions Narrow

A change audit can produce false alarms when scheduled jobs rewrite data beside maintained instructions. Excluding the whole folder can then hide an instruction edit. Classify the files and check every matched path before granting an exception.

1. Identify the process that writes each candidate file. A snapshot commit's author does not establish whether the content is generated.
2. Record a narrow path pattern, its reason, its generating job, and the date added. Reject missing metadata and patterns that exclude an entire instruction tree.
3. Check each matched file's role before excluding it. Instruction documents and source code still need review, even inside a generated-data directory.
4. Keep files with both generated output and maintained guidance under review. Separate those uses into different files when their ownership is unclear.
5. Report every excluded path and its reason. If the exception list is unreadable or invalid, stop the audit and report incomplete verification.

Test the boundary with generated data alone, an instruction file beside that data, source files nested in the same directory, and an invalid exception. Test an empty review window separately; an exception must not turn missing evidence into proof that the audit ran.

File-type rules protect only the types they recognize. A hand-edited data file can still be misclassified. State that limitation and require separate review when a file's role changes. Keep local test results separate from any required observation of later scheduled runs.

[Documentation evaluation](../reports/evals/2026-10-21-generated-exceptions-and-writing-patterns.md#exception-cases).

## 58. Preserve the Time Window That Reproduces a Failure

A check can start passing because the failing change has become too old to inspect. An empty recent-history window does not prove a repair.

1. Save the original failing interval, including its time zone, selected records, and expected failure. If the source expires, retain an authorized snapshot that can reproduce the case.
2. Before editing, run the check against that fixed interval. Confirm that it fails for the intended reason. Report the ordinary rolling-window result separately.
3. After the repair, repeat the fixed case with the same selection rules. Keep a negative control that still rejects missing evidence.
4. Check the current window too. State how many applicable records it contains; zero records cannot demonstrate that a repaired writer now supplies evidence.
5. If acceptance requires a later scheduled run, keep that requirement open until the run happens and its output is inspected.

For example, a change audit can pass today with no applicable edits while still rejecting an earlier instruction change that has no supporting record. Adding the missing record can resolve that historical case. It does not prove that the next automated edit will create its own record.

Record the fixed-case result, current-window coverage, and later observation separately. [Documentation evaluation and limits](../reports/evals/2026-10-25-fixed-windows-and-access.md#window-cases).

## 59. Verify Access to the Requested Operation

A successful account lookup does not prove that the same credentials can read another resource. Verify the exact operation and authentication mode the workflow needs.

1. Use a bounded, authorized read of the target operation. Keep permission failures distinct from a successful response containing no records.
2. If the read fails, retain the failure and stop dependent processing that would treat old output as a fresh result. Preserve existing files without labeling them as new evidence.
3. If historical data is permitted, identify its source and age separately. Keep the time an item was created, the time an action occurred, and the time data was retrieved distinct. Unknown event times stay unknown.
4. Limit conclusions to what the source establishes. An old saved item cannot prove a recent action or an identity absent from the record.
5. Keep local client tests, live access, and the usefulness of the resulting recommendation as separate acceptance criteria. Passing mocked requests cannot satisfy the other two.

Test a successful empty response, a denied read with an old output file present, and a permitted historical fallback. If the fallback cannot support the requested decision, report that limit and leave the dependent change unapplied.

[Documentation evaluation and limits](../reports/evals/2026-10-25-fixed-windows-and-access.md#access-cases).

## 60. Keep Documented Commands in the Dependency Inventory

A package inventory can pass while a supported command still fails to start. Treat documentation as part of the support contract: a rarely used command still needs its dependencies while the documentation recommends it.

1. Find supported commands in skills, reference documents, script guides, and scheduled instructions. Resolve each command's script and interpreter, including any project-specific environment.
2. Map third-party imports to installable packages in the appropriate dependency manifest. Distinguish standard-library and local modules from external packages. Record unsupported scripts with a reason and date; remove or correct their supported-command instructions before excluding their dependencies.
3. Import the declared modules with the interpreter that runs the command. Record its version and resolved path. Package-manager metadata alone does not establish that imports work after an interpreter upgrade.
4. Exercise a safe entry point of the documented command, where available. Confirm that the chosen help or validation mode exits before authentication or network operations. Successful imports alone do not establish command compatibility.
5. Test a supported command whose dependency is absent, a supported command incorrectly classified as unsupported, and a local package that must not be installed from a package registry. State which documentation sources the automated check scans and which were inspected manually.

An import check proves availability under the tested interpreter. It does not prove version compatibility, service access, or the health of another virtual environment. Keep those claims separate.

[Documentation evaluation and limits](../reports/evals/2026-10-27-dependencies-timeouts-and-formatting.md#dependency-cases).

## 61. Bound Optional Inputs and Preserve Missing-Data Reasons

A report should be able to finish without an optional shared folder. Put the slow operation behind a time limit and record which input was unavailable, so a partial report cannot be mistaken for complete data.

1. Identify the blocking operation. Directory enumeration, sorting, file reading, and output collection can stall separately. State exactly which operations the change bounds.
2. Isolate an uninterruptible read from the reporting process when necessary. Terminate only the child owned by that operation, under the task's cancellation authority. A timeout that leaves the blocking child or its output pipe alive is incomplete.
3. Preserve the missing-data reason in every output format. Keep timeout, empty input, read failure, and intentional skip distinguishable. Missing usage or scores must remain unknown rather than becoming zero.
4. Test a healthy input, an empty folder, an explicit-file override, a skip option, and a stalled child. Prove that the stalled child started before accepting the timeout result.
5. If first execution can consume a short test deadline, check readiness separately before measuring the intended stall. Readiness must not create the marker used to prove that the measured child ran. Keep cold-start reliability as a separate check when it is part of acceptance.
6. Verify the complete report and the command's exit status. Keep scheduled acceptance open until the required number of scheduled successes has been observed. A local success does not count as a scheduled run.

A bound on folder listing leaves a later file-content read unverified. Document that limit even when the report succeeds. For limits spanning a launcher and its children, see [whole-process waiting guidance](#50-verify-waiting-limits-across-the-whole-process).

[Documentation evaluation and limits](../reports/evals/2026-10-27-dependencies-timeouts-and-formatting.md#optional-input-cases).

## 62. Keep Task Reports From Reintroducing Search Defects

A report can recreate the search problem it describes. Copying an exact identifier into a dated task note creates another matching source. That note can then outrank the maintained record, even after earlier copies were removed.

1. Keep the identifier in its maintained source. In ordinary task notes, record the event and link to that source without copying the lookup token.
2. If exact inputs are needed to reproduce a failure, retain them in an authorized evidence location outside the searched collection. Verify that exclusion; a folder named `logs` is not automatically excluded.
3. Inspect reporting outputs as well as the source repair. A worker's completion note, review summary, or later handoff can reintroduce the same duplicate.
4. For a narrowly scoped recurrence check, read the token from an existing approved test input. Check new notes without putting another copy into searchable instructions or test reports.
5. If a known defective line must remain temporarily, identify its exact file and content digest and permit only one occurrence. Reject new, changed, and repeated copies. Removing the line must leave the exception unused.

Preserve legitimate historical facts and follow the workspace's rules for journaled edits or corrections. This pattern concerns redundant lookup tokens; it does not authorize deleting historical records or suppressing useful evidence.

Test a new copy, a changed exception, a repeated exception, a source reference, and removal of the known defect. Passing those checks proves only that the inspected notes meet that narrow rule. Verify the published source and repeat the affected query before claiming better retrieval. See the [search-evaluation requirements](../reference/skill-change-eval-template.md#evidence-for-search-or-retrieval-changes).

[Documentation evaluation and limits](../reports/evals/2026-10-29-search-reporting-and-publication.md#reporting-cases).

## 63. Retain Original Sources Before Measuring Draft Accuracy

A draft and its accepted revision show what changed. They do not establish whether the original claims were supported. Save the original source text, its location, and its type when recording the draft, within the workspace's privacy and retention rules.

1. Keep the source, draft, and accepted revision as distinct records. A run label or a link without the retrieved text cannot reproduce what the writer saw.
2. If historical sources are missing, name that gap. An accepted revision can support an edit comparison, but it remains a substitute for the original source.
3. Separate missing support from proven falsehood. A claim omitted from the revision might have been removed for length or style.
4. Keep exploratory checks report-only until the evidence supports enforcement. Report input errors separately from an empty finding list, even when both return a successful process exit.
5. Preserve a result that shows no useful relationship. Successful software tests do not establish that its predictions help reviewers or justify a new writing rule.

Use synthetic or sanitized examples in public reports. Retaining evidence for authorized private analysis does not permit publishing that evidence.

[Documentation evaluation and limits](../reports/evals/2026-11-01-source-evidence-and-test-traceability.md#source-evidence-cases).

## 64. Check Answer Leakage Against Permitted Inputs

An evaluation can falsely report answer leakage when the answer repeats text already present in the permitted input. Matching words alone cannot establish that hidden answers reached the model.

1. Declare the input fields the model may receive. Build the prompt from those fields and keep answer fields outside that selection.
2. Save the exact prompt and its content digest before scoring. Keep answer data separate until predictions are recorded.
3. Investigate each match against the permitted input and the hidden answer. Distinguish an unchanged input passage from answer-only text; inspect the construction path as well as the text.
4. Keep the original check result visible. If its acceptance requirement cannot distinguish these cases, report the unresolved requirement instead of editing prompts or waiving the failure to improve the score.
5. Report malformed replies and missing predictions in the declared denominators. Compare against a simple baseline, and keep retrospective results separate from performance on unseen cases.

Test a shared input passage, an answer-only passage, an accidentally included answer field, and a malformed reply. Finding no forbidden field names alone does not prove that answer content was excluded.

[Read the documentation evaluation and the behavior it leaves untested](../reports/evals/2026-11-01-source-evidence-and-test-traceability.md#answer-boundary-cases).

## 65. Recover Missing Records Without Inventing History

Restore a missing record only when retained evidence supports its content and identity. A historical total can reveal a gap, but it cannot supply the missing events.

1. Preserve the surviving file and its content digest before recovery. Build a separate candidate from retained reports, saved outputs, and original event records.
2. Record the source and recovery time for every addition. Keep unavailable metadata explicit. If a publication time substitutes for an unknown original write time, label that distinction.
3. Preserve existing records byte for byte when recovery is append-only. Inspect how readers handle ordering, duplicates, and events that arrive before their related records. Recheck the live input before applying the candidate.
4. Reproduce saved measurements with unchanged readers and compare the individual records behind the totals. Matching an aggregate alone cannot establish complete recovery.
5. Validate against both application checks and the declared data format. If they disagree, report each result and the unresolved contract. A permissive application check cannot establish compliance with a stricter format.

Keep unsupported outcomes absent and listed as gaps. Approval, rejection, and publication each require their own evidence. A missing response leaves the outcome unknown. After a shared storage incident, inspect related files; a changed digest is evidence to investigate, while an exact match to a trusted saved version supports that version's recovery.

[Read the documentation evaluation and the recovery behavior left untested](../reports/evals/2026-11-03-recovery-and-report-attribution.md#recovery-cases).

## 66. Protect Scheduled Data From Repository Operations

A scheduled job can append records after the last commit. Repository operations can then replace those newer bytes with an older tracked version. A clean working tree afterward does not prove that history survived.

Keep branch integration in an isolated checkout when the live workspace has active writers or uncommitted records. Avoid merge, rebase, branch replacement, and abort operations in that shared workspace. Transfer reviewed changes through a controlled process that preserves unrelated files.

Choose storage protection according to the data's owner and recovery needs:

- If runtime records move outside Git tracking, preserve the live file and add precise ignore rules for it and its local copies. An untracked file without an ignore rule can still be removed by cleanup.
- Save complete recovery copies through coordinated writes and atomic publication. Define the time zone, retention period, and exact filenames eligible for pruning. Keep test copies beside test inputs.
- Compare the live record count with a known recovery point. A smaller or missing file requires investigation. Report a missing recovery copy as unavailable evidence.
- If an append succeeds but its backup fails, report the two outcomes separately. Retrying the append can duplicate the event.

A first-of-day copy does not protect later changes that day. Row counts miss equal-count corruption, and a newer truncated copy can hide loss if it replaces the comparison point. Local copies also do not protect against disk loss. State these limits and test restoration separately before promising complete recovery.

[Read the documentation evaluation and the storage behavior left untested](../reports/evals/2026-11-03-recovery-and-report-attribution.md#storage-cases).

### Verify Protection in the Agent's Actual Shell

A command check can work in an interactive terminal and remain absent from an agent's shell. Shell startup files, command-search paths, and saved shell environments can change which executable runs.

Before relying on a check that blocks repository operations:

1. Define the protected checkout, data paths, and commands that can replace working files. Inspect modified, staged, and untracked records within that scope. An unreadable status result must remain visible as a verification failure.
2. Intercept the command before it can replace files. Confirm when each available hook runs: a hook after checkout or after a merge changes files cannot prevent that earlier change.
3. Resolve the executable from a fresh agent session using the same launch path as normal work. Configuring an interactive shell alone does not establish coverage of scheduled jobs or coding subprocesses.
4. Exercise blocked operations in disposable repositories. Compare protected bytes before and after the refusal. Include permitted reads, task-owned commits, and integration inside a separate checkout so the check does not obstruct unrelated work.
5. State bypasses and remaining risks. An absolute executable path, a desktop Git client, or another process may avoid a command-search-path check. A status read followed by a command also leaves a race with concurrent writers; use coordinated access when that guarantee is required.

Keep integration outside the shared checkout even when a command check is installed. A refusal should explain the safe alternative without automatically stashing, resetting, or restoring another writer's files.

[Documentation evaluation and limits](../reports/evals/2026-11-11-shell-coverage-and-completion-evidence.md#shell-cases).

## 67. Detect File Changes Outside the Recorded Writing Process

A protected writer cannot detect every change made outside it. Compare each file's current content with the last recorded result, and compare consecutive records for the same file.

1. Record a content hash before and after each completed write. For each file, compare one record's ending hash with the next record's starting hash. Expand records that contain several files before comparing them.
2. Compare the current file with its latest completed write. Report missing files and unreadable records as verification failures. Avoid comparing while a known write is incomplete; use a consistent read or report that uncertainty.
3. For files without write records, retain dated size and line-count measurements. An initial measurement establishes a baseline; it cannot establish that earlier content was preserved. A size drop can reveal loss, but equal size cannot prove unchanged content.
4. Review historical differences individually. Preserve the original evidence and distinguish explained changes, unresolved changes, and damage awaiting recovery. A reviewed exception acknowledges a difference; it does not repair the file.
5. Identify an exception by the file, the preceding completed write, and the expected and observed content hashes. Keep that identity stable when a later normal write moves the same difference from the current file into recorded history.

Test the operation after an exception is accepted. A correctly recorded next write should preserve recognition of the historical difference. A different hash or a later unrecorded edit must still produce a new finding. Do not exempt an entire file.

[Documentation evaluation and limits](../reports/evals/2026-11-09-memory-events-and-background-work.md#memory-cases).

## 68. Filter Self-Generated Events Before Delivery

Returning an agent's own update to that same agent can trigger unnecessary work. Filter confirmed self-generated events before invoking the recipient.

1. Compare the event's recorded author identity with the intended recipient's runtime identity. A job label or shared bot account does not establish that they are the same session.
2. Apply the decision separately for each recipient. The event may be redundant for its author and useful to another subscriber.
3. Record a skipped event as processed for that recipient so the next poll does not rediscover it. Count skips separately from deliveries and keep them out of delivery-latency measurements.
4. Reuse one identity-comparison rule for filtering and display labels. Apply only the normalization defined by that identity's contract.
5. Preserve human updates, events from other sessions, and uncertain identities. Check missing-recipient routing separately; filtering a live recipient does not establish how recovery routing behaves.

Test an author's own event, another session's event, an unstamped human event, and one event addressed to two recipients. A body marker is an attribution convention, not authentication. Use trusted source metadata where available.

[Documentation evaluation and limits](../reports/evals/2026-11-09-memory-events-and-background-work.md#event-cases).

## 69. Verify Background Work Survives Its Caller

A background process can still die when the host stops the caller's process group. A different parent process alone does not prove independence.

If the task authorizes work to continue after its caller ends, use a supported detached launcher or service supervisor. Retain the run identity, process identity, output location, and terminal-result record. Redirect inherited input and output so collection can finish without keeping the caller alive.

Before reporting that work started, check both process liveness and a matching start record after a bounded observation period. Distinguish started, still running, and completed. If tracking cannot be established, stop only the verified process owned by this launch, or report uncertainty when ownership cannot be proved.

Reproduce the failure with a harmless temporary worker. Stop the verified caller's entire process group, then check the worker's identity, continued execution, and final output. Include immediate exit, delayed exit, missing start record, and dry-run controls. Never use unrelated production processes for this test.

Passing a simulated-worker test proves the launch behavior exercised by that test. Keep the real scheduled workload's completion check open until its result is observed. Document the false-alarm cost of the startup deadline: a slow but healthy worker may be stopped before its start record appears.

[Documentation evaluation and limits](../reports/evals/2026-11-09-memory-events-and-background-work.md#background-cases).

## 70. Require Relevant Evidence Before Reporting Delivery

A task marked complete in a tracker can still be waiting for deployment. A real commit mentioned in its history may be the cause of the failure. Reports need evidence tied to the claimed result.

1. Define what completion means for each task. A repository change needs evidence that the intended revision was published. A deployed fix needs evidence from the running service. A notification task needs confirmed delivery after the relevant change.
2. Check cited artifacts and their context. A file's existence does not prove its contents passed review, and a commit's existence does not prove publication. A citation in a failure description cannot establish that the repair succeeded.
3. Preserve explicit pending and declined decisions. Working code does not override a decision to leave it unapplied. When the required evidence cannot be read, report completion as unverified.
4. Read targets from their maintained sources and retain withdrawal decisions. Show an observed count separately from an active target. Do not recreate a request that the owner has already declined.
5. Separate live measurements from replays and backfilled records. Show exclusions and sample counts. Investigate implausible durations rather than presenting them as normal service performance.
6. Validate claims before rendering the summary. If a claim lacks evidence, move it to an accurate category and retain the reason. Keep the source references so a reader can inspect the classification.

Test an unsupported tracker completion, a verified delivery, an old failure citation, and a completed implementation awaiting deployment. Review a read-only report against live evidence as well as synthetic cases: stricter checks can also hide valid completed work when they recognize too few evidence types.

[Documentation evaluation and limits](../reports/evals/2026-11-11-shell-coverage-and-completion-evidence.md#reporting-cases).

## 71. Require Explicit Approval Before Restoring User Data

An alert that asks an agent to inspect missing data does not authorize restoration. A plan must not turn an inspection request into permission to overwrite files. Silence from an absent owner is not approval.

Check authorization when selecting the work, before launching a worker, and at the write boundary. Bind approval to the intended operation and affected data. Refuse a restore, overwrite, or deletion when approval is absent or cannot be verified. Keep read-only investigation available so the agent can explain the problem without changing the owner's data.

Test an inspection-only request, a restore without approval, and an explicitly approved restore. Verify that the denied cases leave the target unchanged. A planner check alone is insufficient when another caller can reach the writer directly.

## 72. Preserve the History of Approved Manual Changes

An approved manual edit can break a journal's expected content chain. Recording only the final content loses the explanation for that transition, especially when the writer sees no further content change and treats the operation as a no-op.

Store a structured adoption record with the reason, prior content identity, and adopted content identity. Retain it even when the content write itself changes no bytes. Accept an explained transition only when the record matches the actual content on both sides. Missing reasons, missing records, and mismatched content must remain unresolved rather than being classified as approved history.

Test the persisted journal output, not only the helper's exit status. Include a matching record, a missing record, a mismatched content identity, and an adoption with unchanged bytes. Isolated tests do not establish behavior under concurrent edits or prove that a live search index has incorporated the adopted content.

[Documentation evaluation and limits](../reports/evals/2026-11-13-approval-and-change-history.md).

## Governance Rules

- Not every signal deserves promotion.
- External behavior changes should remain reviewable.
- Durable changes need provenance.
- Rollback should be easy.
- The system should prefer better defaults, not more complexity.

## Minimal Review Checklist

Before promoting a learning, ask:

1. Was this a one-off or a pattern?
2. Does it belong in memory, behavior, or tooling?
3. Will this still help in two weeks?
4. Is the change safe to apply automatically?
5. Can a human inspect and undo it easily?

That discipline is what keeps self-improvement useful instead of chaotic.

## Change Facts and Their Test Expectations Together

A search system can return the correct maintained record and still fail a test because the expected answer quotes an obsolete fact. If repeated failures pause index publication, an outdated expectation can stop healthy updates.

When a maintained fact changes, review active tests that quote it in the same change. Preserve historical cases by retiring them and adding replacements where the evaluation policy requires append-only history. Keep the question, source restrictions, ranking requirements, and scoring thresholds unchanged unless independent evidence justifies changing them.

A commit-time check can compare active expectations against the staged source and compare that result with the previous committed version. Block newly introduced mismatches; report pre-existing mismatches separately so unrelated maintenance does not become impossible. An inspection error is not a clean result. State whether that error blocks the commit or produces a warning, and retain a scheduled audit for bypassed checks.

Exercise a fact-only edit that must be rejected, a coordinated fact-and-expectation edit that must pass, and unrelated work with existing drift. Also test that an actual retrieval failure still fails. Repairing an expectation must not lower the quality threshold or manually clear protective state.

[Documentation evaluation and limits](../reports/evals/2026-11-15-fact-expectation-consistency.md).

## Bound Revisions Where Repetition Is Controlled

Repeated edits need a shared budget for the draft. A useful starting policy allows at most three fixes per request and three revision rounds, with stricter existing stop rules taking precedence. Stop sooner when the checks pass.

Keep one record of the draft identifier, rounds used, substantive rewrites, failed evaluations, and remaining findings. The initial draft is not a revision. Every request to change it consumes a round, even if the writer changes nothing. Switching writers, renaming files, restarting a run, or rewriting the same piece must not reset the budget. Unknown history requires review rather than a fresh allowance.

Rank findings by severity, then protect facts and meaning before voice and formatting. Merge duplicates and send only the highest-priority fixes. Do not hide several fixes in one item. Recheck the full returned draft, including its meaning. When a limit is reached, save the latest draft and remaining findings, mark it held for review, and exclude it from publication.

Locate the actual repeat decision before adding enforcement. A program that processes several independent inputs is not necessarily a revision loop. If an agent instruction controls resubmission, check that every relevant instruction points to the shared policy. Static instruction checks can prove those references exist; they cannot prove a live writer obeys the budget. Measure that separately.

[Documentation evaluation and limits](../reports/evals/2026-11-17-bounded-revisions.md).


## Require complete decision requests and confirmed reminders

Before asking a person to decide, require three explicit source statements: what approval changes, what happens without an answer, and why that person must decide. A choice label or a planned default cannot fill a missing consequence. Hold incomplete requests for their owner to repair; do not invent the missing reason.

Keep held requests visible in an owner report even when no complete request can be sent. An empty outbound message does not mean there is no maintenance work.

Build reminders from the exact set of requests included in the message. Update their reminder dates only after delivery succeeds. An age-based scan can include held or omitted requests, so it cannot establish which requests reached the reader. On uncertain delivery, retain the uncertainty and verify history before resending.

A planned default and a completed default are different states. Close a request only when evidence tied to that request records the completed action. A due date, silence, or another request's outcome is insufficient. If a human-only action remains after a tracking issue closes, retain that action until its own completion condition is met.

[Documentation evaluation and limits](../reports/evals/2026-11-19-decision-requests.md).


## Recover work outside a scheduler's lookback window

Restoring a scheduled collector does not recover everything missed during an outage. Once older inputs leave its normal lookback window, healthy runs can continue to ignore them.

Compare the last confirmed successful capture with the earliest input the restored schedule can reach. Inventory the missing interval and run an explicitly bounded catch-up through the normal writer and duplicate-prevention process. Record captured, held-for-review, already-processed, and failed inputs separately. A successful process exit does not prove that all eligible inputs were processed.

Treat malformed output as a failed attempt, not as an empty successful capture. Leave that input eligible for retry. A valid empty result must satisfy the same response contract as a nonempty result before the collector marks its source processed.

Verify the ordinary schedule and the catch-up separately. A manual run can prove capture works without proving the scheduler has the required environment. A scheduled run with no pending inputs proves startup, not extraction. Check both the resulting records and their write history before claiming recovery.

[Documentation evaluation and limits](../reports/evals/2026-11-25-capture-recovery.md).
