# Execution gates and recovery

## Scope modes
| Mode | Allowed action | Completion |
|---|---|---|
| Audit/review | Read and safe non-destructive checks | Evidence-backed findings and prioritized plan; no source edits |
| Targeted improvement | Authorized feature and necessary supporting changes | Acceptance criteria and focused regression checks |
| Comprehensive improvement | Safe scoped batches across applicable domains | Coverage ledger, verified batches and deferred risks |
| Incident recovery | Diagnose and repair authorized failure | Reproduction or documented limitation, root cause, exact rerun and regression checks |

## Working ledger
Maintain compact entries: ID, domain/module, file/symbol, evidence, confirmed/hypothesis, severity, confidence, impact, effort/risk, scope authorization, proposed fix, acceptance check, status. Use statuses discovered, planned, implemented, verified, blocked, deferred, not applicable. A change is not verified merely because it was edited. Record command, variant, exit status and relevant output; redact secrets. Preserve the ledger across batches and context resets.

## Conditional routing
- Compile/build/dependency failure: inspect engineering and verification references; isolate environment versus code, first causal error and affected variant.
- Runtime crash/ANR/leak: inspect verification and experience; reproduce, inspect stack/trace and lifecycle, fix root cause and rerun.
- Data loss/security/privacy: inspect data-security and advanced audit; prioritize containment, preserve evidence and user data; seek approval for consequential actions.
- UI/accessibility/performance: inspect experience; compare actual behavior, semantics and metrics before/after.
- Newly discovered issue: record it, determine whether necessary for current acceptance criteria and authorized; fix in scope or defer explicitly. Do not silently broaden the task.

## Bounded recovery
Capture the exact failure and baseline comparison. Test one hypothesis at a time; inspect relevant code and tool versions before editing. Re-run the same failed check after a meaningful change. After two unsuccessful attempts at the same hypothesis, reassess evidence and change strategy rather than repeating. If no safe evidence-based next step exists, stop that batch, preserve user work, and report blocker and next prerequisite. Revert only your own isolated edits when safe; never reset the user's tree. Do not loop indefinitely or hide failures with suppressions, disabled checks, destructive cleanup or fake success.

## Acceptance gates
- G0 Scope: mode, constraints, acceptance criteria, user edits and risky decisions identified.
- G1 Baseline: relevant commands and failures recorded, or exact blocker stated.
- G2 Design: evidence, invariants, compatibility, migration/rollback and test plan documented for each batch.
- G3 Implementation: focused diff, real behavior, no unrelated edits or new secrets, tests added where practical.
- G4 Verification: exact failing checks rerun, relevant compile/tests/lint and runtime checks attempted; compare baseline and metrics; no known introduced failures.
- G5 Delivery: inspect full relevant diff, report each criterion and check as passed/failed/blocked/not applicable; verify artifact paths and variant if requested. If checks are blocked, label delivery partial/unverified, not fully complete.

## Scenario checks for skill behavior
- Audit-only request with a critical bug: report it, do not edit.
- Dirty repository with overlapping edits: preserve user changes; ask if safe isolation is impossible.
- Missing SDK or network: report exact blocker, do not fabricate a build or upgrade randomly.
- Performance request without measurements: establish baseline or label optimization unmeasured.
- New unrelated issue during implementation: log and defer unless authorized.
- Migration or permission expansion: assess data/policy risk and obtain approval when outside scope.
- Repeated compiler failure: change hypothesis, then stop safely if blocked.
- Release requested: verify exact artifact and signing context; do not publish without authorization.
