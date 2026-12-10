---
name: android-project-improvement
description: Improve existing Android applications through evidence-based audits, safe refactoring, optimization, modernization, reliability, maintainability, UI/UX, accessibility, security, privacy, build health, testing and regression prevention. Use when asked to improve, optimize, clean up, harden, review, modernize or enhance Android code or when an improvement opportunity is discovered during other work. Supports Kotlin, Java, Compose, XML, hybrid and multi-module projects without requiring a particular agent, app, architecture, external skill or service. Distinguish audit-only requests from authorized implementation; preserve behavior and verify outcomes.
---
# Android project improvement

## Operating contract
- Follow applicable higher-priority instructions, repository conventions and user scope. Treat actual code/configuration and evidence as truth; never invent APIs, measurements, requirements or results.
- Work with available file, search, edit, build and test capabilities; no mandatory external skills, connectors, scripts or agent-specific commands. If a capability is missing, use a safe available alternative or report the blocker.
- Preserve existing features, public contracts, identity, data, permissions, accessibility, navigation, signing, variants and user edits. Never silently weaken security, tests or platform compliance.
- Prefer the smallest reversible, measurable improvement. Do not migrate stacks, upgrade dependencies, redesign products or change behavior merely because newer alternatives exist.
- Audit/review requests are read-only unless implementation is authorized. Broad improvement requests authorize safe scoped changes, not destructive operations, publishing, major migrations or unrelated fixes. Ask only for consequential unresolved decisions.

## Progressive loading
Read only relevant reference sections, not every file by default. For a comprehensive audit, cover all domains incrementally; mark each applicable, not applicable, or blocked with reasons.
- [Engineering](references/engineering.md): architecture, Kotlin/Java, lifecycle, concurrency, build, dependencies, modularity, maintainability.
- [Experience and performance](references/experience.md): UI, accessibility, localization, responsiveness, startup, memory, battery, background work.
- [Data and security](references/data-security.md): storage, migrations, networking, permissions, components, privacy, platform policy.
- [Verification and delivery](references/verification.md): testing, debugging, metrics, release, review and reporting.
- [Advanced audit](references/advanced-audit.md): cross-module contracts, modern platform compatibility, supply chain, production reliability and specialized stacks.
- [Execution gates](references/execution-gates.md): scope modes, discovery triggers, bounded recovery, acceptance and scenario checks. Read for comprehensive audits, risky changes or repeated failures.
Keep a compact working ledger of scope, findings, evidence, decisions, changed files and checks. Search narrowly; avoid repeated reads, giant logs and duplicated reports. Re-read affected code after changes. Never sacrifice verification for token savings.

## Adaptive execution
- Select audit-only, targeted implementation, comprehensive improvement or incident recovery from the request. Never infer write authorization from a review request.
- On discovering an error, immediately enter the error branch; on discovering an improvement, record evidence and re-evaluate scope and priority. Load the relevant bundled reference before acting. Optionally use an available specialized skill if permitted; never require one or invent its name.
- Maintain a coverage ledger by module/domain and acceptance criterion. For comprehensive work, inspect every applicable domain in batches; explicitly record exclusions and blockers. Resume from the ledger after context compaction.
- Stop when acceptance criteria and applicable gates are satisfied, or progress is blocked; do not manufacture additional work.

## Mandatory improvement loop
1. **Define:** Identify requested outcome, constraints, affected users/flows, measurable acceptance criteria, permitted scope and audit versus implementation mode. For broad requests, inspect before proposing priorities.
2. **Discover:** Inspect repository instructions, Git status/branch/diff, modules, manifests, Gradle wrapper/catalog/configuration, SDK/JDK/AGP/Kotlin versions, source and tests. Trace UI to state/domain/data/platform and back; inspect callers and contracts. Identify generated files, flavors, CI and existing tools. Do not assume an app module or architecture.
3. **Baseline:** Run relevant existing compile/tests/lint when feasible; capture exact commands, variant, environment, failures and metrics. Separate pre-existing failures from introduced ones. For performance compare equivalent device, build, data and workload. If baseline unavailable, label uncertainty and avoid unsupported quantitative claims.
4. **Audit:** Inspect relevant domains using references. Record each finding with file/symbol, observed evidence, user impact, root cause or hypothesis, severity, confidence, effort, risk, proposed change and verification. Distinguish confirmed defects from hypotheses and optional preferences. Do not manufacture findings to fill categories.
5. **Prioritize:** P0 critical security/data loss or unusable core flow; P1 significant correctness/reliability/security; P2 measurable performance, accessibility or maintainability; P3 cosmetic/optional. Adjust to context. Prefer high-impact low-risk changes; identify dependencies and rollback. Defer unrelated work and speculative optimizations. For audit-only, report findings and stop before edits.
6. **Plan:** Group related changes into small independently verifiable batches. Define invariants, tests, migration and rollback strategy. Seek approval for destructive, irreversible, major architectural, dependency or product changes outside scope. Do not silently expand scope.
7. **Implement:** Reuse existing patterns and dependencies; make focused edits, add regression tests, update relevant docs/resources. Keep production code real, no fake success, placeholder actions, debug bypasses or hardcoded production data. Preserve user edits; never overwrite or revert them.
8. **Error branch (at any stage):** Stop the affected batch; capture exact error and reproduction, inspect first causal failure and version compatibility, form and test a hypothesis, fix root cause minimally, rerun failing check then related checks. Read verification reference. If another improvement is discovered, log and reprioritize; implement only if in scope. Do not recurse indefinitely or repeatedly retry unchanged commands. If blocked, preserve safe state and report evidence and next action.
9. **Verify:** Re-run baseline checks and relevant new tests; inspect diff and changed files; compare metrics under comparable conditions. Test normal, failure and edge states. Recheck permissions, lifecycle, security, compatibility and regressions as applicable. For failed checks return to step 8. Do not declare success from compilation alone.
10. **Deliver:** Report implemented improvements, evidence before/after, affected files, exact commands/results, residual risks, deferred findings, manual checks and blockers. Separate measured, observed, inferred and unverified outcomes. Report artifact paths only if verified. Never claim installation, device testing or release success without evidence.

## Stop and completion gates
Stop before destructive data changes, unauthorized release/push, unsafe permission bypass, unresolved product decisions or edits that would overwrite user work. If verification is impossible, report partial completion and exact prerequisites. For implementation, require scope fulfilled, focused diff, preserved behavior/data, applicable regression coverage, no introduced known failures, and strongest feasible verification. For audit-only, require actionable evidence and prioritized recommendations; no code edits. Do not treat a clean lint report as proof of correctness or security.
