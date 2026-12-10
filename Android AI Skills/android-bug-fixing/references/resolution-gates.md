# Resolution gates and evidence ledger

## Execution modes
- Diagnose: read-only investigation, hypotheses and proposed repair; no source edits.
- Targeted fix: repair the requested defect and necessary causal dependencies, add regression coverage.
- Multi-issue: maintain independent IDs, group only demonstrated common causes, order dependencies, verify each issue separately.
- Incident: prioritize safe containment recommendations, evidence preservation and durable repair within authorization.

## Gate criteria
| Gate | Required evidence |
|---|---|
| G0 scope | Expected/actual, issue IDs, authorization, acceptance criteria |
| G1 baseline | Reproduction or explicit limitation; exact variant/environment; baseline failures |
| G2 cause | Causal chain and discriminating evidence; confidence and alternatives |
| G3 patch | Minimal diff, invariants, regression test, compatibility and rollback review |
| G4 verification | Original failure retested; relevant adjacent/negative checks; actual outcomes |
| G5 delivery | Final diff, no known introduced failures, residual risks, status per issue |

Mark each gate pass, fail, blocked or not applicable with reason. Never convert blocked runtime verification into verified fixed. A mitigation is not a root-cause repair. A passing test that did not exercise the defect is not proof.

## Compact ledger template
- Issue ID / severity / reach / mode / expected / actual / acceptance criteria.
- Environment: commit, variant, device/API, toolchain, data state; redact identifiers.
- Evidence: file/symbol or sanitized log, command, result; baseline vs current.
- Hypothesis: predicted result, experiment, observed result, confidence.
- Patch: changed files, invariant, regression test, rollback constraints.
- Checks: command or manual scenario, environment, pass/fail/blocked, relevant output.
- Status: verified fixed / partially verified / mitigated / diagnosis only / not reproduced / blocked / deferred.

## Bounded recovery
- After a failed check stop the affected batch, preserve logs, classify failure and revisit the causal model. After two materially different failed hypotheses reassess; continue only with a new discriminating experiment and available budget. Stop when evidence or authorization is missing, or repeated attempts no longer add information.
- Never change multiple independent variables to force a pass. If rollback is needed, revert only isolated own changes after checking concurrent edits; never reverse irreversible migrations automatically.
- For flaky tests compare baseline and patched failure rates under equivalent conditions; do not rerun until green and report only the successful run. Preserve all relevant outcomes.

## Scenario acceptance examples
- Build failure: original task succeeds and dependent tasks pass; no unrelated version changes.
- Runtime crash: matching reproduction no longer crashes, expected output still occurs, negative paths covered.
- Data migration: upgrade from affected supported schema retains representative records and invariants; rollback compatibility assessed.
- Release-only defect: affected release-equivalent variant verified; debug success alone insufficient.
- Permission defect: grant, denial, revocation and return from settings behave correctly; no policy bypass.
- Missing device: report static/build/test evidence separately and provide precise device reproduction steps; status partially verified or blocked.
