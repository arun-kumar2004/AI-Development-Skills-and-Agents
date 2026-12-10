# Advanced diagnostic playbooks

## Causal isolation and regression archaeology
- Build a timeline from matching build IDs, timestamps, versions and sanitized events. Separate first causal failure from cascading errors; correlate client/server events only with authorized identifiers. Check whether the installed binary matches source and configuration.
- Maintain a hypothesis table: predicted observation, discriminating experiment, actual observation, confidence and next step. Prefer falsifiable tests over broad edits. Compare a known-good build under identical inputs; isolate code, configuration, dependency, device and backend changes. Use isolated worktrees for bisect only with permission; never reset the user's tree.
- For intermittent failures record trials, failures, workload and timing. Use barriers, controlled dispatchers, virtual clocks and deterministic fault injection to reproduce races; stress tests complement but do not prove absence of races. Inspect lock order, cancellation, stale callbacks, duplicate events, atomicity and process boundaries.
- For screenshot-only reports identify screen/state and visual discrepancy; inspect actual layout and state flow before attributing cause. For logs-only reports identify missing context and distinguish probable cause from proven cause.

## Cross-layer and specialized Android failures
- IPC/Binder: inspect transaction size, caller identity, parcel compatibility, service death/rebind, remote exceptions and thread pool saturation. Do not trust caller-supplied identity. Check multi-process initialization and storage consistency.
- WebView/hybrid: inspect renderer termination, lifecycle, bridge origin validation, mixed content, cookie/session isolation, navigation and version-dependent behavior. Never enable insecure universal file access or ignore certificate errors.
- Native: inspect matching build ID/ABI symbols, JNI ownership, alignment, memory corruption, sanitizer evidence and native library page-size compatibility where relevant. Validate actual packaged libraries and target devices.
- Platform boundaries: check min/target/compile SDK separately, runtime API guards, manifest merge, permission grant state, foreground service types and restrictions, exact alarm eligibility, notification channels, package visibility, scoped storage, edge-to-edge and predictive back as applicable. Consult version-matched official documentation rather than assuming a fixed platform rule.
- Hardware and media: verify capability discovery, camera/microphone/audio focus, Bluetooth/NFC/location permission and lifecycle, codec support, resource ownership and interruption recovery. Test unavailable hardware and denial paths.
- Billing, identity and external SDKs: distinguish sandbox vs production, account state, callback duplication, pending/cancelled transactions, entitlement verification and idempotency. Never bypass payment, authentication or entitlement checks. Use test accounts and synthetic transactions.
- Dynamic delivery and release: inspect split APKs, ABI/density/language resources, dynamic feature availability, signing identity, install/update paths and R8 mapping. Check release-only flags, endpoints and initialization. Do not disable shrinking globally to hide defects.
- Time and data: test DST, timezone, locale, clock changes, overflow, precision, pagination, duplicate/out-of-order events, process death mid-write and concurrent updates. Preserve transactional invariants and distinguish wall time from elapsed time.

## Production incidents
- Establish impact, affected versions, exposure and urgency. Preserve evidence; recommend authorized reversible containment such as an existing feature flag or rollback only after assessing data/schema compatibility. Do not deploy, rotate credentials, modify production data or contact users without authorization.
- For security or privacy issues minimize access and collection; use synthetic reproductions, redact secrets and avoid exporting raw production data. Recommend responsible escalation and remediation; do not expand exploit scope.
- Distinguish mitigation from durable repair. Define monitoring signals, rollback thresholds and follow-up checks as recommendations unless execution is authorized. Never assert production recovery from local tests.
