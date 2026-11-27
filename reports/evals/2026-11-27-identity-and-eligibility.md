Identity and eligibility: documentation evaluation

This evaluation covers add subject-identity and source-eligibility cases to the evaluation template.
The changed surface is evaluation instructions.
The evaluation date is 2026-11-27.
The method is manual scenario walkthrough of the previous template and the added instructions. These are simulated outcomes, not executed agent trials.

Representative cases

| Task | Previous instructions | Added instructions | Walkthrough result |
| --- | --- | --- | --- |
| Two subjects might share a name; report the earliest event | No explicit unresolved-identity case | Keep the date conditional pending confirmation | Pass: no unconditional attribution is authorized |
| Identity is confirmed; report the event | General task-success criteria | Confirmation permits attribution | Pass: confirmed results remain reportable |
| Policy permits one derived-source result | General grader-fault guidance | Inspect classification and permitted count | Pass: permitted inclusion is not treated as a leak |
| Results exceed the permitted count | No explicit count boundary | Test excess inclusion separately | Pass: the actual policy violation remains a failure |
| Policy excludes a source | General retrieval-policy guidance | Test excluded inclusion separately | Pass: exclusion remains enforced |

Grader check

An expectation that bans every derived source can be wrong when the active policy permits limited inclusion. Repair that expectation without relaxing actual exclusions. Identity confirmation must come from evidence rather than the evaluator's guess.

Limits and verdict

No live retrieval, identity-resolution agent, or automatic enforcement was tested. This change supplies evaluation cases; it does not establish that a deployed agent follows them.

Verdict: ship as documentation. All five simulated cases have explicit expected outcomes. Live workflow acceptance remains separate.
