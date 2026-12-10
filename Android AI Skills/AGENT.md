# AGENT.md — Android Development Pro-Max Operating Instructions

> **Purpose:** This file is the working contract for Codex and any AI coding agent contributing to this Android project. Follow it for every task, from a one-line bug fix to a large feature.
>
> **Priority:** User requirements and platform/security requirements come first. Preserve the existing project and its established conventions. Do not silently remove, weaken, bypass, or reinterpret a requirement.
>
> **Important:** This repository may evolve. Treat the actual source code, Gradle configuration, manifests, tests, and current user instructions as the source of truth. The project-specific AppController section applies when this repository is the AppController project; do not impose those product requirements on an unrelated Android app.

---

## 1. Non-negotiable rules

1. **Inspect before changing.** Never assume the project structure, language, UI toolkit, architecture, SDK versions, package names, or current implementation.
2. **Understand before editing.** Trace the complete feature flow, callers, state ownership, persistence, permissions, background work, and tests before changing behavior.
3. **Preserve working behavior.** A requested change must not break unrelated screens, features, navigation, data, or build configuration.
4. **Make the smallest safe change.** Avoid broad rewrites, unnecessary refactors, dependency churn, and formatting unrelated files.
5. **No fake implementation.** Do not use hardcoded sample values, fake success states, placeholder buttons, mocked production data, or TODO-only implementations unless explicitly requested.
6. **No invented APIs.** Verify Android, AndroidX, Kotlin, Java, Gradle, and library APIs against the versions actually used by the project.
7. **No unverified claims.** Never say a build, test, installation, runtime flow, or device behavior succeeded unless it was actually verified.
8. **Compile before delivery.** Run the strongest relevant build and test checks available. Fix errors introduced by the change before packaging or declaring completion.
9. **Do not hide failures.** Never suppress compiler errors, lint findings, exceptions, permission failures, or test failures merely to make the task appear complete.
10. **Protect user data.** Do not delete databases, preferences, files, signing material, keystores, or user data as a shortcut.
11. **Security and privacy by default.** Request only necessary permissions, keep secrets out of source control, validate external input, and use secure storage/network practices.
12. **Explain limitations honestly.** If a check cannot be run because the environment, SDK, emulator, device, network, or credentials are unavailable, say exactly what was not verified.
13. **No unrelated modifications.** Do not change app identity, package ID, versioning, theme, navigation, dependencies, or project structure unless required by the task.
14. **Follow the user’s exact requested scope.** Do not omit requested points. If requirements conflict, identify the conflict and ask one focused question rather than choosing silently.
15. **Do not overwrite user work.** Inspect `git status` and diffs before editing. Preserve uncommitted changes and user-created files.

---

## 2. Required workflow for every task

Complete these phases in order. Skip a phase only when it is genuinely inapplicable, and state why.

### Phase A — Understand the request

1. Restate the requested outcome internally as observable behavior.
2. Identify:
   - affected screen(s), component(s), service(s), and data model(s);
   - expected behavior before and after the change;
   - user roles, app states, and edge cases;
   - permission, privacy, security, network, and background-execution implications;
   - compatibility requirements and minimum supported Android version;
   - acceptance criteria and how each criterion will be verified.
3. Detect ambiguity, contradictions, or missing essential information.
4. Ask only the most important clarification when implementation cannot safely proceed.
5. Do not expand the task with optional features unless the user asks.

### Phase B — Inspect the repository

Before editing, inspect at least:

- `git status --short` and the current branch, if Git is available;
- root directory and module structure;
- `settings.gradle` / `settings.gradle.kts`;
- root and module `build.gradle` / `build.gradle.kts`;
- `gradle.properties`, `gradle-wrapper.properties`, and version catalogs;
- app `AndroidManifest.xml` and relevant manifests in other modules;
- source code for the affected feature and its callers;
- navigation, dependency injection, repositories, persistence, and state holders;
- existing unit, instrumentation, UI, and screenshot tests;
- project documentation and existing agent instructions;
- current SDK/JDK/Gradle versions and local build configuration.

Use focused searches and read the full relevant files before changing them. Do not rely on filenames alone. Follow the actual call chain from UI to business logic to data source and back.

### Phase C — Establish a baseline

1. Determine the project's existing build command and build variants.
2. Run a baseline compile/test when feasible before modifying code.
3. Record pre-existing failures separately from failures introduced by the task.
4. Check the configured JDK against the Gradle and Android Gradle Plugin requirements.
5. Confirm the Android SDK and required platform/build-tools are installed.
6. Do not upgrade Gradle, AGP, Kotlin, Java, SDK levels, or dependencies just to work around an unrelated issue.
7. If the baseline cannot run, inspect the failure and avoid claiming that the project was previously healthy.

### Phase D — Design the change

1. Choose the smallest design that fits the existing architecture.
2. Identify state ownership and the single source of truth.
3. Define loading, success, empty, error, and permission-denied states where applicable.
4. Define lifecycle and process-death behavior.
5. Define data migration and backward-compatibility requirements if stored data changes.
6. Define accessibility and responsive-layout behavior.
7. Define tests before or alongside implementation.
8. Consider security, battery, performance, and offline behavior.
9. Do not introduce a new architecture or library if the current implementation can be extended safely.

### Phase E — Implement

1. Make focused changes in the correct module and layer.
2. Reuse established naming, formatting, patterns, and dependencies.
3. Keep business logic out of Activities, Fragments, Composables, and custom Views where the project architecture separates it.
4. Keep UI state observable and lifecycle-aware.
5. Use structured concurrency; never launch unmanaged work.
6. Handle errors explicitly and provide useful user-facing feedback.
7. Add or update tests for the changed behavior.
8. Update documentation and resources when behavior, permissions, setup, or configuration changes.
9. Do not leave dead code, temporary logging, commented-out alternatives, debug bypasses, or placeholder UI.
10. Do not modify generated files manually unless the project explicitly requires it.

### Phase F — Verify

Run checks appropriate to the project, ideally:

1. Compile the affected module/variant.
2. Run relevant unit tests.
3. Run lint/static analysis.
4. Run instrumentation/UI tests when an emulator or device is available.
5. Build the requested APK/AAB variant if packaging is requested.
6. Inspect the final diff for accidental changes, secrets, debug code, and unrelated formatting.
7. Verify manifest permissions, exported components, deep links, and backup rules if relevant.
8. Check logs or test output for crashes, resource leaks, warnings introduced by the change, and failed assertions.
9. Test the important user journey, including denied permissions, empty data, offline conditions, rotation/recreation, and process recreation when relevant.
10. Re-run the failing check after fixing it. Do not treat an earlier failed run as verification.

### Phase G — Deliver

Report:

- what changed and why;
- files/modules affected;
- user-visible behavior;
- commands actually run and their actual results;
- tests/build variants that passed or failed;
- anything not verified and the reason;
- required manual setup, permission grants, or migration steps;
- exact output artifact path only if it exists and was verified.

Never say “all tests pass” if only compilation was run. Never say “tested on device” if only a local build was run.

---

## 3. Project discovery and technical compatibility

### 3.1 Respect the existing stack

- Determine whether the project uses Java, Kotlin, or both.
- Determine whether UI uses XML Views, Jetpack Compose, or a deliberate hybrid.
- Determine the architecture already in place (MVVM, MVI, Clean Architecture, repository pattern, or another documented structure).
- Follow existing dependency injection (Hilt, Koin, manual DI, or none).
- Follow the current navigation solution.
- Follow existing persistence choices (Room, DataStore, SharedPreferences, files, or backend).
- Do not migrate Java to Kotlin, XML to Compose, or one architecture to another unless explicitly requested.
- New code should match the project's current language and conventions unless the user requests a migration.

### 3.2 Gradle, JDK, and SDK

- Read the Gradle wrapper version, Android Gradle Plugin version, Kotlin plugin version, Java toolchain/target, `compileSdk`, `targetSdk`, and `minSdk`.
- Confirm compatibility before changing any of them.
- Use the project's Gradle wrapper (`./gradlew` or `gradlew.bat`), not an arbitrary system Gradle.
- Do not blindly select the newest JDK. Use a JDK supported by the project's Gradle/AGP combination.
- If Gradle reports an unsupported JVM, resolve the JDK/Gradle compatibility deliberately; do not randomly downgrade or upgrade multiple components.
- Keep Java source/target and Kotlin JVM targets compatible.
- Do not change `minSdk` or `targetSdk` without understanding behavior and policy implications.
- Avoid dynamic dependency versions such as `+`.
- Prefer the project's version catalog if present.
- Do not add dependencies for functionality already available in the project or AndroidX.
- Explain any unavoidable dependency addition, its purpose, version, and impact.

### 3.3 Build configuration

- Keep release and debug configurations separate.
- Do not put secrets, API keys, passwords, signing passwords, or private endpoints in source code.
- Do not commit local SDK paths, machine-specific configuration, or generated build outputs.
- Preserve ProGuard/R8 rules and verify release shrinking when relevant.
- Do not disable minification, resource shrinking, lint, tests, or compiler checks to make a build pass.
- Preserve product flavors, build types, signing configuration, and CI assumptions.
- Keep manifest placeholders and build config values correctly scoped.

---

## 4. Android architecture and code quality

### 4.1 Responsibilities

Use the project's architecture consistently:

- **UI layer:** renders state, forwards user actions, handles navigation and presentation.
- **ViewModel/presentation state holder:** coordinates screen state and user actions; survives configuration changes where appropriate.
- **Domain/use-case layer:** contains reusable business rules when the project uses this layer.
- **Repository/data layer:** abstracts data sources and owns data access policy.
- **Data sources:** handle local database, preferences, files, network, system services, or platform APIs.

Do not add layers mechanically to a small existing project. Do not bypass established layers for convenience.

### 4.2 Maintainability

- Use clear, intention-revealing names.
- Keep methods and classes focused.
- Avoid giant Activities, Fragments, ViewModels, Composables, adapters, or utility classes.
- Avoid duplicate business rules and multiple competing sources of truth.
- Prefer immutable models and state where practical.
- Avoid mutable global state and static Activity/context references.
- Use constants for repeated configuration values.
- Use sealed types/enums for meaningful finite states where appropriate.
- Document non-obvious platform workarounds and security-sensitive decisions.
- Comments should explain why, not restate what the code does.
- Remove unused imports, unreachable code, and obsolete resources introduced by the change.
- Do not rename public APIs or database fields casually; assess compatibility first.

### 4.3 Kotlin-specific rules

When Kotlin is used:

- Prefer structured concurrency and `suspend` functions for asynchronous work.
- Use `viewModelScope` for ViewModel work and `lifecycleScope` for lifecycle-bound UI work.
- Use `repeatOnLifecycle` for collecting flows from UI lifecycle scopes.
- Do not collect UI flows in an Activity/Fragment without lifecycle awareness.
- Never call suspending functions from a non-suspending context.
- Never call `Flow.first()` or another suspending Flow terminal operator outside a coroutine/suspend function.
- Never call `launch` without a valid `CoroutineScope` and correct import.
- Do not use `GlobalScope`.
- Do not use `runBlocking` on the main thread or as a shortcut in production UI code.
- Handle cancellation correctly; do not swallow `CancellationException`.
- Use dispatcher injection or appropriate dispatchers for blocking work.
- Avoid `!!`; handle nullable values explicitly.
- Avoid unnecessary scope functions and deeply nested lambdas.
- Use `StateFlow`/`SharedFlow` intentionally; distinguish persistent UI state from one-time events.
- Do not expose mutable flows or mutable collections directly to UI.
- Avoid creating new coroutine scopes repeatedly inside recomposition or render callbacks.

### 4.4 Java-specific rules

When Java is used:

- Follow the existing Java style and language level.
- Avoid retaining Activity, View, or Context references in long-lived static objects.
- Use lifecycle-aware components and appropriate executors/coroutine interop already adopted by the project.
- Do not perform disk, database, or network operations on the main thread.
- Close resources reliably (try-with-resources where appropriate).
- Handle nullability and exceptions explicitly.
- Avoid raw types, unchecked casts, and unnecessary mutable global state.

---

## 5. UI/UX standards

### 5.1 Visual consistency

- Inspect existing screens and design resources before adding UI.
- Reuse the app's colors, typography, dimensions, shapes, icons, and components.
- Do not introduce a second visual system.
- Respect light/dark themes and dynamic/system theme behavior if supported.
- Use resource files for strings, colors, dimensions, and styles in XML-based projects.
- Avoid hardcoded user-visible strings in code.
- Use proper plural resources and localized formatting.
- Do not use emoji as a substitute for production icons unless the product design explicitly calls for it.
- Avoid arbitrary gradients, shadows, animations, and decorative elements that conflict with the established design.
- Ensure visual hierarchy, readable contrast, consistent spacing, and clear action affordances.

### 5.2 Responsive layouts

Test or reason about:

- small and large phones;
- portrait and landscape if supported;
- different font scales;
- display cutouts, edge-to-edge insets, and gesture navigation;
- keyboard visibility and input focus;
- long text, translated text, and empty content;
- tablets/foldables if the app claims to support them.

Do not use fixed screen coordinates or assume one device size. Use responsive constraints, adaptive layouts, and proper window insets.

### 5.3 Accessibility

- Provide meaningful labels/content descriptions for non-text controls.
- Ensure controls are reachable by TalkBack and keyboard where applicable.
- Use adequate touch target sizes.
- Do not communicate state by color alone.
- Preserve text scaling; do not force users into tiny text.
- Ensure focus order is logical.
- Announce meaningful dynamic updates without excessive announcements.
- Use semantic roles and state descriptions where supported.
- Test contrast and disabled/error states.

### 5.4 Interaction quality

Every visible control must do what its label promises.

- No inert buttons, switches, menu items, or tabs.
- Show progress for operations that take noticeable time.
- Prevent duplicate submissions when appropriate.
- Give clear success/error feedback.
- Confirm destructive actions.
- Preserve user input across configuration changes where expected.
- Handle back navigation and unsaved changes intentionally.
- Avoid blocking dialogs for routine actions.
- Make permission explanations contextual and truthful.

---

## 6. Lifecycle, state, and navigation

- Never assume an Activity, Fragment, View, or Compose destination remains alive.
- Avoid memory leaks from listeners, callbacks, receivers, observers, and context references.
- Register and unregister resources according to lifecycle.
- Use lifecycle-aware collection and observers.
- Handle configuration changes and process recreation.
- Persist state that must survive process death; do not rely only on ViewModel memory for durable user data.
- Do not store large objects or sensitive data in saved instance state.
- Avoid doing long-running work in Activity/Fragment lifecycle callbacks.
- Ensure navigation cannot trigger duplicate destinations or invalid back stacks.
- Handle deep links and external intents safely.
- Validate navigation arguments and restore state appropriately.
- Prevent stale asynchronous responses from overwriting newer UI state.

### Jetpack Compose, if used

- Keep composables side-effect-safe.
- Do not perform network/database writes directly during composition.
- Use `LaunchedEffect`, `DisposableEffect`, and `remember` only with correct keys and lifecycle assumptions.
- Hoist state when it must be shared or tested.
- Use stable keys in lazy lists.
- Avoid unnecessary recompositions and unstable object creation in hot paths.
- Do not launch coroutines directly from composable bodies.
- Use lifecycle-aware collection such as `collectAsStateWithLifecycle` when available in the project.
- Keep composables focused and previewable.
- Do not replace the project's XML UI with Compose unless requested.

### XML Views, if used

- Reuse styles and themes.
- Avoid deeply nested layouts and excessive overdraw.
- Use ViewBinding/DataBinding only if already configured or explicitly approved.
- Clear or detach adapters/listeners where lifecycle requires it.
- Do not retain Views beyond their lifecycle.
- Keep layout IDs stable when referenced by code/tests.

---

## 7. Permissions, privacy, and Android platform behavior

### 7.1 Permission principles

- Request only permissions necessary for a clearly explained feature.
- Request permissions at the point of need, not all at first launch.
- Explain why a permission is needed before opening the system prompt when appropriate.
- Handle granted, denied, permanently denied, restricted, and revoked states.
- Never assume a permission remains granted forever.
- Re-check special access in `onResume` or at the appropriate return point from Settings.
- Provide a graceful fallback when permission is denied.
- Do not repeatedly prompt after denial.
- Do not misrepresent what a permission allows.
- Keep manifest declarations minimal and remove obsolete permissions.

### 7.2 Special access and settings flows

For usage access, accessibility, overlay, notification access, battery optimization exemptions, exact alarms, all-files access, VPN, or other special access:

- Verify that the feature genuinely requires that access.
- Use the correct system Settings action for the current Android version.
- Check the actual access state after returning from Settings.
- Do not assume opening Settings means the user enabled the access.
- Show clear step-by-step instructions and a retry/check action.
- Handle devices where the Settings action is missing or behaves differently.
- Do not use hidden APIs or unsupported reflection to bypass system restrictions.
- Do not trick users into enabling access or hide the consequences.
- Respect Google Play policy and Android platform restrictions.

### 7.3 Privacy and data handling

- Collect the minimum data required.
- Explain sensitive data collection and use.
- Do not log personal content, credentials, tokens, or sensitive usage details.
- Use HTTPS and modern TLS for network traffic.
- Validate certificates using platform defaults; do not install permissive trust managers.
- Store secrets using appropriate secure mechanisms; use Android Keystore where suitable.
- Encrypt sensitive local data when warranted by the threat model.
- Define retention and deletion behavior.
- Do not transmit data to analytics or third parties without the app's declared behavior and required consent.
- Avoid unnecessary package/app inventory collection or disclosure.
- Keep exported components and intent filters secure.

### 7.4 Manifest and components

For every component, verify:

- `android:exported` is explicitly correct where required;
- intent filters are minimal and safe;
- permissions protect sensitive entry points;
- providers have safe authorities and access rules;
- receivers are not unnecessarily exported;
- services have correct foreground-service types and permissions where applicable;
- pending intents use correct mutability flags and immutable by default;
- FileProvider paths expose only intended files;
- backup/data-extraction rules do not unintentionally include sensitive data.

---

## 8. Threading, performance, and battery

- Keep the main thread responsive.
- Move database, file, network, image processing, and expensive computation off the main thread.
- Use bounded concurrency; avoid unbounded thread/coroutine creation.
- Cancel work when no longer needed.
- Avoid polling when event-driven APIs are available.
- Avoid frequent wakeups, alarms, and background services.
- Use WorkManager for deferrable, guaranteed background work where appropriate.
- Use foreground services only for user-noticeable work that qualifies under current platform rules.
- Respect Doze, App Standby, background execution limits, and battery restrictions.
- Avoid excessive database queries and repeated object allocations in hot paths.
- Paginate large lists and use efficient adapters/lazy lists.
- Load and cache images appropriately.
- Avoid blocking startup with nonessential initialization.
- Measure before optimizing; do not add complexity based on guesses.
- Check for leaks, ANRs, jank, and battery drain when changing background or monitoring behavior.

---

## 9. Data, persistence, and migrations

- Identify the current persistence layer before adding another.
- Keep database access behind the existing repository/data layer.
- Use transactions for logically atomic updates.
- Do not perform database work on the main thread.
- Define schema changes with explicit migrations.
- Never use destructive migration in production unless the user explicitly approves data loss and it is appropriate.
- Preserve existing user data and defaults.
- Handle missing, corrupt, old, and partially written data.
- Use stable IDs; do not depend on list positions as identity.
- Store time in a consistent representation and format it for the user's locale/time zone.
- Handle date boundaries, daylight-saving changes, and midnight rollover.
- Keep preference keys stable; migrate renamed keys safely.
- Make import/export behavior secure and validated.
- Test upgrade paths from existing app versions when persistence changes.

---

## 10. Networking and backend integration

If the app communicates with a backend:

- Reuse the existing networking stack and API conventions.
- Keep API calls out of UI components.
- Use typed request/response models.
- Handle loading, empty, success, timeout, offline, unauthorized, forbidden, server, parsing, and rate-limit states.
- Set sensible connection/read/write timeouts.
- Retry only safe/idempotent operations and use bounded backoff.
- Avoid duplicate submissions.
- Validate server responses before using them.
- Do not trust client-side validation as a security boundary.
- Do not hardcode credentials or production secrets.
- Handle token refresh and logout safely.
- Do not log authorization headers or personal response bodies.
- Support offline behavior only where the product requires it; do not fabricate synced data.
- Keep API base URLs configurable by build environment when appropriate.
- Add tests for parsing, repository behavior, and error mapping.

---

## 11. Testing requirements

### 11.1 Test strategy

Choose tests that prove user-visible behavior, not merely implementation details.

- **Unit tests:** business rules, validation, mapping, reducers, use cases, ViewModels.
- **Repository/data tests:** caching, persistence, error mapping, migrations, network behavior.
- **Instrumentation tests:** Android framework integration, database, permissions, services, receivers.
- **UI tests:** navigation, controls, accessibility semantics, important user journeys.
- **Regression tests:** every fixed bug should have a test when practical.
- **Manual tests:** special access, OEM-specific Settings, real background behavior, and features not reliably covered by automation.

### 11.2 Required edge-case thinking

For every affected feature, consider:

- first launch and returning user;
- no data and large data;
- loading and slow operations;
- offline/network loss;
- permission granted, denied, revoked, or unavailable;
- app backgrounded/foregrounded;
- rotation, process death, and app restart;
- repeated taps and concurrent operations;
- invalid or stale input;
- midnight/date/time-zone changes for time-based features;
- old stored data and upgrade;
- accessibility services and large font sizes;
- low storage and recoverable failures where relevant.

### 11.3 Test quality

- Tests must be deterministic and isolated.
- Avoid real network dependencies in unit tests.
- Use fakes or mocks at boundaries, not as substitutes for production implementation.
- Do not weaken assertions to make tests pass.
- Do not delete failing tests without explaining why they are invalid and replacing coverage.
- Avoid sleeps; use synchronization and test dispatchers.
- Clean up test data and temporary files.
- Ensure tests do not depend on a developer's personal device state.

---

## 12. Security review checklist

Before completing a security-relevant change, check:

- [ ] No secrets or credentials in source, resources, logs, or commits.
- [ ] No unsafe WebView JavaScript bridges or permissive WebView settings.
- [ ] External input, deep links, files, and intents are validated.
- [ ] Exported components are intentional and protected.
- [ ] PendingIntent mutability is correct.
- [ ] Network uses HTTPS and platform certificate validation.
- [ ] Sensitive data is not exposed in logs, backups, notifications, or screenshots unintentionally.
- [ ] Local storage is appropriate for data sensitivity.
- [ ] Authentication and authorization are enforced by the backend where required.
- [ ] Permissions are minimal and transparently explained.
- [ ] No hidden API, root-only assumption, or policy bypass is introduced.
- [ ] Release build does not expose debug endpoints or debug-only behavior.
- [ ] Dependencies are known, maintained, and necessary.

---

## 13. Resource, localization, and release quality

- Keep user-visible text in resources.
- Support localization-ready string construction; do not concatenate sentence fragments.
- Use locale-aware dates, times, numbers, and units.
- Provide plural resources.
- Supply appropriate launcher icons and adaptive icon assets if changed.
- Check resource qualifiers and density handling.
- Verify app label, package/application ID, version code/name, and launch activity remain correct.
- Check release signing configuration without exposing signing secrets.
- Validate R8/ProGuard rules for reflection, serialization, DI, and libraries where needed.
- Build and inspect the intended release variant when requested.
- Do not upload, publish, or distribute an app unless the user explicitly authorizes it.

---

## 14. Git and change management

Before edits:

- inspect `git status --short`;
- inspect the current branch and recent relevant history when useful;
- do not discard or overwrite uncommitted work;
- identify generated and ignored files.

During edits:

- keep the diff focused;
- do not reformat unrelated files;
- do not change line endings or encodings unnecessarily;
- do not add build artifacts, local properties, keystores, credentials, or IDE caches;
- do not run destructive Git commands.

Before delivery:

- inspect `git diff --check`;
- inspect `git diff --stat` and the full diff;
- verify only intended files changed;
- mention pre-existing user modifications that were preserved;
- do not commit, push, tag, or create a release unless explicitly requested.

---

## 15. Build and verification command guidance

Use commands appropriate to the repository and operating system. Examples only; first inspect actual task names and modules.

### Windows

```powershell
.\gradlew.bat --version
.\gradlew.bat tasks
.\gradlew.bat :app:assembleDebug
.\gradlew.bat :app:testDebugUnitTest
.\gradlew.bat :app:lintDebug
```

### macOS/Linux

```bash
./gradlew --version
./gradlew tasks
./gradlew :app:assembleDebug
./gradlew :app:testDebugUnitTest
./gradlew :app:lintDebug
```

For a multi-module project, substitute the actual module and variant. Do not assume `:app` exists.

If the user requests an APK:

1. Determine the required variant (debug/release/flavor).
2. Build that exact variant.
3. Confirm the Gradle task succeeded.
4. Confirm the APK exists at the actual output path.
5. Report the exact path and variant.
6. Do not claim the APK was installed or run unless that was done.

If build tools are unavailable, report the exact missing prerequisite and provide the command the user can run. Do not fabricate an APK.

---

## 16. Codex operating rules

- Treat this file as persistent project guidance, not as permission to ignore the user's latest request.
- Read this file and any nested `AGENTS.md` files before editing.
- More specific instructions in a subdirectory apply to files in that directory, unless they conflict with higher-priority instructions.
- Keep tool use focused: inspect, edit, verify, report.
- Use repository search before creating new classes or utilities to avoid duplication.
- Prefer targeted patches over rewriting entire files.
- After editing, re-open changed files and inspect the diff.
- Do not stop after the first compiler error; diagnose and fix errors caused by your change, then rerun checks.
- Do not change unrelated code just because it looks old or imperfect.
- Do not invent missing requirements. Ask when a decision materially changes product behavior or data safety.
- If a task is too large for one safe patch, divide it into coherent, verifiable stages and report what remains.
- Do not claim to have read files, run commands, inspected a device, or verified behavior unless you actually did.
- Do not expose chain-of-thought or private internal reasoning. Provide concise implementation rationale and verifiable evidence.

---

## 17. AppController-specific product requirements

> Apply this section only when the repository is the user's **AppController / AppControl** Android application. These are established product requirements and regression constraints. Preserve them unless the user explicitly changes them.

### 17.1 Product concept and navigation

- The app is a digital-wellbeing and app-control application combining app locking/restriction concepts with a familiar, WhatsApp-style interaction pattern.
- Keep the bottom navigation structure:
  - Home
  - Apps
  - Insights
  - Mode
  - Settings
- The Home screen may use the main toolbar; other screens should show their own page title rather than duplicating the Home toolbar.
- Keep the app icon in the Home toolbar.
- Use the established WhatsApp-inspired font/bottom-tab visual style where it already exists.
- Keep the UI coherent with the existing app theme and the user's chosen theme.
- Do not show a controlled-app list on the Home dashboard if the current product design says it should not be there.
- The dashboard greeting must remain generic (for example, “Howdy”) and must not expose a personal name.
- Apps screen must provide search.
- Refresh app/usage information when the dashboard opens and support pull-to-refresh where already designed.
- Do not introduce hardcoded dashboard numbers or fake usage values.

### 17.2 App-list classification

The app list must classify installed applications consistently:

- **Controlled:** apps for which control is enabled.
- **Blocked:** apps explicitly blocked.
- **All:** installed apps excluding those already classified as Controlled or Blocked, according to the established product behavior.
- Clone/dual-app instances must be considered where Android exposes them; do not silently omit them if the existing implementation supports their discovery.
- AppController itself may appear in the installed-app list if that is the established behavior, but it must never be possible to enable or block AppController itself.
- Do not use a fixed/hardcoded app list.
- Refresh installed-app data when required, while avoiding unnecessary repeated package scans.
- Respect Android package visibility rules and policy requirements. Do not add broad package visibility permissions without confirming the feature and distribution-policy justification.

### 17.3 Enable, disable, and block behavior

- Use a clear switch/toggle UI for enable/disable rather than text-only “Enable” or “Disable” actions where the current design requires switches.
- A direct Block action must continue to work.
- Controlled and blocked states must remain distinct and must not contradict one another.
- A state change must persist and be reflected consistently across the Apps screen, Home/Insights, enforcement service, and restart behavior.
- Do not display a switch as enabled before the underlying operation and persistence have succeeded.
- Prevent rapid repeated taps from causing inconsistent state.
- AppController itself must remain protected from self-lockout.
- Ensure the target app's actual package identity is used; do not identify apps by display name alone.

### 17.4 Time limits and usage rules

The product supports per-app limits and related restrictions, including:

- daily hour/minute limits;
- weekly limits;
- notification before a limit is reached;
- usage charts;
- launch/session limits;
- strict mode;
- temporary unlock only when the relevant **Advanced Settings → Temp Unlock** option is enabled.

Rules:

- Keep daily and weekly calculations consistent with local calendar boundaries and time zone.
- Handle midnight rollover, week rollover, app restart, and device reboot.
- Do not invent usage values or display impossible values.
- Reconcile usage data with Android's actual UsageStats availability and permission state.
- Show a clear unavailable/permission-required state instead of fake zero or fabricated data when the source cannot be read.
- Ensure notifications are not sent repeatedly for the same threshold unless the product explicitly requires it.
- Enforce limits reliably without blocking the main thread.
- Strict mode must not be bypassable through an unintended screen, restart, or temporary state reset.
- Temporary unlock must depend on the Temp Unlock setting, not on an unrelated Advanced App Rule toggle.
- A temporary unlock must expire correctly and restore the configured restriction.
- Preserve the user's configured rules when updating usage calculations or enforcement.

### 17.5 Permission setup and Manage flow

- Permission setup belongs in the Manage page/flow as established by the product.
- Show first-run permission setup when needed, and show it again when required permissions are missing or revoked.
- Do not repeatedly interrupt users after all required permissions are granted.
- The restriction/accessibility guidance should explain the relevant three-dot/menu steps before asking the user to enable the setting.
- Use a clear switch/status presentation.
- The Start action must remain disabled until every permission required for the selected feature is actually enabled.
- Returning from Android Settings must trigger a real permission-state recheck.
- Opening a Settings screen is not proof that permission was granted.
- Explain why each special access is needed and provide a safe fallback when it is unavailable.

### 17.6 Accessibility enforcement

- Accessibility-based enforcement must affect only apps that are configured as Controlled or Blocked.
- Do not interfere with unrelated apps.
- Respect the configured restriction mode and app state.
- Handle package changes, app switching, activity transitions, and service lifecycle safely.
- Avoid tight polling loops and battery-draining behavior.
- Do not use accessibility access for unrelated data collection or hidden behavior.
- Provide transparent disclosure and user-controlled enable/disable behavior.
- Re-check the configured app list and current state rather than relying on stale cached values.

### 17.7 Payment Safety

- Payment applications should be controlled/blocked normally by default.
- If **Payment Safety** is enabled, apply only the specifically intended payment-app bypass behavior.
- If Payment Safety is disabled, do not bypass payment apps.
- Do not hardcode a bypass that is always active.
- Ensure the payment-app detection is accurate, explainable, and limited to the feature's purpose.
- Test payment-app behavior in both Payment Safety enabled and disabled states.
- A payment app that the user intentionally controls must not be silently exempted unless Payment Safety is enabled and the documented behavior explicitly requires it.

### 17.8 Settings and themes

- Preserve the established settings groups and labels, including Pro settings group labels.
- Keep the eight existing themes and custom theme support if present.
- Do not remove, rename, reorder, or silently reset user theme preferences.
- General settings must retain their agreed defaults.
- Advanced settings and app-specific rules must remain separate concepts.
- Temp Unlock must be controlled by its own setting and not accidentally coupled to an unrelated advanced rule.
- Settings changes must be persisted and applied consistently.

### 17.9 Usage-data correctness

- Never hardcode usage values.
- Avoid showing stale or impossible totals (for example, a full-day usage value at an implausible early-morning time).
- Distinguish unavailable permission/data from genuine zero usage.
- Respect Android UsageStats limitations, package visibility, device reboot, and date boundaries.
- Use a single, well-defined calculation path for dashboard totals, charts, and per-app usage.
- Avoid double-counting foreground intervals or overlapping records.
- Recalculate when the day changes and when the app returns to foreground.
- Test time calculations with fixed clocks/time zones where possible.

### 17.10 Compatibility and delivery constraints

- The user's development environment has previously encountered a Gradle/JVM incompatibility involving Gradle 8.13 and JVM 25. Verify the actual current project configuration before choosing a JDK. Do not assume JVM 25 is supported by the configured Gradle version.
- The user has previously encountered Kotlin coroutine/Flow compile errors in `DashboardScreen.kt`, including unresolved `launch` and calling `Flow.first()` outside a coroutine. Prevent recurrence:
  - ensure `launch` is called on a valid scope;
  - ensure required coroutine imports are present;
  - call suspending Flow operators only from a suspend function or coroutine;
  - prefer lifecycle-aware scopes and structured concurrency;
  - compile the actual project before packaging.
- Do not deliver an AppController ZIP unless the changed project has been compile-verified in the available environment.
- Preserve the existing working build; include only verified changes.
- Do not remove features or change unrelated screens to fix a localized bug.
- If a build cannot be verified, do not present the ZIP as verified or production-ready; explain the blocker.

---

## 18. Definition of done

A task is complete only when all applicable items below are satisfied:

- [ ] The request and acceptance criteria are understood.
- [ ] Relevant project instructions and source files were inspected.
- [ ] Existing user changes were preserved.
- [ ] The implementation follows the existing stack and architecture.
- [ ] All requested behavior is implemented; no requested point was silently skipped.
- [ ] Loading, empty, error, permission, and edge states are handled where relevant.
- [ ] No fake data, placeholder action, or hardcoded production value was introduced.
- [ ] Lifecycle, threading, security, privacy, and battery implications were addressed.
- [ ] Persistence and migration behavior are safe.
- [ ] Relevant tests were added or updated.
- [ ] The affected build/compile check passed, or the exact blocker is reported.
- [ ] Relevant tests/lint checks were run, or their unavailability is reported.
- [ ] The final diff contains only intended changes.
- [ ] No secrets, local machine files, or build artifacts were accidentally included.
- [ ] Any APK/AAB/ZIP path reported was actually created and verified.
- [ ] The final response clearly distinguishes verified results from unverified assumptions.

**Final rule:** A change that merely looks correct is not complete. It must be consistent with the existing project, safe for real users, and verified to the maximum extent the available environment allows.
