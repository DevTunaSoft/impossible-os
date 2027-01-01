# Universal OS Running Task List

**Canonical queue:** This file is the single source of truth for Universal OS work in this fork.
**Owner/operator:** Derrick (project owner); Hermes (authorized autonomous coding and test operator).
**Current branch:** `universal-os/project-handoff`
**Updated:** 2027-01-01

## How work is queued

Tasks are deliberately small and independently completable. A task may list dependencies only when its output is genuinely needed to begin. Do not batch unrelated tasks into one commit. When a task has a dependency, Hermes should work on any other READY task and must not idle waiting.

Each task must have one outcome, a bounded set of files or evidence, concrete acceptance checks, and a handoff note. If a task grows beyond one focused change or one reviewable evidence package, split it before implementation. Keep code and evidence commits small and coherent. Assign one worker to each task ID. Parallel tasks must use separate branches/worktrees and output paths; serialize updates to this queue and rebase before pushing to avoid overwriting another task's status.

Status values: **READY** can start now; **IN PROGRESS** is active; **QUEUED** has unmet dependencies; **BLOCKED** needs a named external fact or owner decision; **DONE** meets acceptance criteria with evidence; **SUPERSEDED** was replaced by a recorded task.

## Active queue

This queue has two horizons. The **discovery and architecture gate** below is the actionable near-term work. The **long-range work map** later in this file captures the full product lifecycle without pretending architecture-dependent implementation tickets are ready. This is a thorough project map, not a claim that every future engineering ticket is already decomposed; those tickets must be split and accepted before their phase starts.

| ID | Task | Status | Depends on | Scope |
| --- | --- | --- | --- | --- |
| UOS-001 | Verify fork baseline and build reproducibility | READY | — | Read-only baseline report; no product code changes |
| UOS-002 | Inventory static memory costs | READY | — | Source/build-artifact accounting; independent of 001 |
| UOS-003 | Map executable and ABI boundaries | READY | — | Loader/process/syscall inventory; independent of 001/002 |
| UOS-004 | Inventory architecture and hardware coupling | READY | — | CPU/driver/GPU portability inventory; independent |
| UOS-005 | Define compatibility targets and test fixtures | READY | — | App classes and concrete test candidates; independent research |
| UOS-009 | Define initial hardware and test tiers | READY | — | Target device profiles and coverage limits |
| UOS-010 | Map current build, CI, and evidence workflow | READY | — | Existing automation and local workflow only |
| UOS-011 | Define security goals and threat boundaries | READY | — | Threat model and security constraints |
| UOS-012 | Define data, update, and recovery requirements | READY | — | Requirements and failure cases only |
| UOS-013 | Measure boot-idle and process memory | QUEUED | UOS-001, UOS-002 | Runtime memory report; isolated build/run artifacts |
| UOS-006 | Score reuse, refactor, and replacement options | QUEUED | UOS-001–005, UOS-009–013 | One evidence-based comparison |
| UOS-007 | Record the first architecture decision | QUEUED | UOS-006 | Short decision record with rationale and reversal cost |
| UOS-008 | Specify one vertical-slice implementation | QUEUED | UOS-007 | A small buildable milestone and acceptance checks |

Tasks UOS-001 through UOS-005 and UOS-009 through UOS-012 are intentionally independent and can proceed in parallel. UOS-013 waits only for the baseline build and static accounting; it can run alongside the other research tasks. UOS-006 is the first task that needs the complete evidence set. If any evidence source is unavailable, record the gap and continue the other tasks.

## Task cards

### UOS-001 — Verify fork baseline and build reproducibility

**Goal:** Establish what this fork contains and whether a clean baseline build/test can be reproduced.

**Work:** Record the branch and commit; compare relevant history with upstream; inspect repository guidance and build scripts; run documented setup verification, build, and existing tests as supported on the development machine. Record missing tools separately from project failures.

**Acceptance:** Report exact commit and upstream comparison; exact commands and environment; actual build/test outcomes and logs; dirty files before and after; no source changes. Do not claim a command ran unless it did.

### UOS-002 — Inventory static memory costs

**Goal:** Inventory memory that can be calculated without relying on a concurrently produced boot image.

**Work:** Record static task/process storage and other fixed buffers from source and available build artifacts. Identify per-task/per-thread multipliers, compile-time limits, and likely lazy versus always-allocated state. Do not run a competing build or runtime measurement.

**Acceptance:** Source-linked table with exact sizes, formulas, units, build flavor if applicable, and known omissions. Keep runtime measurements in UOS-013. If a value depends on linker layout or unavailable artifacts, label it unknown.

### UOS-003 — Map executable and ABI boundaries

**Goal:** Document how executable format selection, process creation, address spaces, syscall dispatch, and dynamic linking work today.

**Work:** Trace those paths from source and tests. Distinguish native ELF from Linux ELF and PE format from Win32 behavior. Identify the minimum locations where ABI identity would need to enter.

**Acceptance:** A concise source-linked map with current behavior, gaps, and relevant tests. No proposed redesign or code changes in this task.

### UOS-004 — Inventory architecture and hardware coupling

**Goal:** Show what is x86-64-specific and what would constrain hardware and GPU support.

**Work:** Search architecture-specific code, boot interfaces, interrupt/timer paths, memory assumptions, drivers, and graphics paths. Group findings by subsystem and note existing abstraction boundaries.

**Acceptance:** Source-linked inventory with evidence and unknowns. Do not promise other architectures or hardware support.

### UOS-005 — Define compatibility targets and test fixtures

**Goal:** Turn “Windows, Linux, Android apps” into testable target classes without overstating support.

**Work:** List representative app types and candidate fixtures for Windows PE/Win32, Linux ELF/syscalls/dynamic linking, and Android APK/ART/Bionic/Binder/graphics/lifecycle. Check fixture licenses and provenance and prefer small redistributable test programs. Respect the no-required-guest product rule; VMs may be used as development tools only.

**Acceptance:** Each target identifies format/runtime/API expectations, a candidate app or fixture, fixture license/provenance, a testable first behavior, and unresolved prerequisites. Mark every target as proposed, not implemented.

### UOS-009 — Define initial hardware and test tiers

**Goal:** State which device classes the first architecture should account for, without promising support the project cannot prove.

**Work:** Propose a minimum development/emulator tier and a first real-hardware tier. Record CPU architecture/features, RAM range, firmware, storage, display/GPU expectations, networking, and available test equipment. Separate must-support from later targets and identify gaps in access.

**Acceptance:** A short profile table with rationale, evidence or explicit assumptions, and measurable boot/use criteria. Do not choose a final RAM floor without project-owner review of the proposed tradeoff.

### UOS-010 — Map current build, CI, and evidence workflow

**Goal:** Make the project’s existing development workflow clear to Hermes and prevent duplicate or conflicting task systems.

**Work:** Inspect repository instructions, build/test entrypoints, CI workflows, branch/commit conventions, generated-artifact rules, and existing roadmap/task tooling. Determine how Hermes can record logs and push commits from the designated computer.

**Acceptance:** Source-linked workflow notes naming verified commands and automation, known gaps, and the canonical task/evidence locations. No workflow changes in this task.

### UOS-011 — Define security goals and threat boundaries

**Goal:** Capture security constraints that the architecture and app compatibility layers must satisfy.

**Work:** Identify assets, trust boundaries, attacker capabilities, kernel/user boundary, app isolation, permissions/capabilities, filesystem/network access, update authenticity/integrity, secrets, and expected failure containment. Keep user-data retention and update interruption/recovery scenarios in UOS-012. Record relevant existing protections and open questions.

**Acceptance:** A concise threat model with scoped in/out-of-scope threats, required properties, evidence, and unresolved owner decisions. Do not design or implement a security subsystem in this task.

### UOS-012 — Define data, update, and recovery requirements

**Goal:** Clarify how the system should preserve user data and recover from failed updates or boot.

**Work:** Capture requirements for immutable/selectively immutable system areas, mutable user/app/config data, transactional updates, rollback, recovery media or environment, encryption considerations, and disk-space expectations. List failure scenarios. Leave cryptographic trust and threat controls to UOS-011.

**Acceptance:** A requirements table with data classes, update behavior, recovery behavior, assumptions, and measurable acceptance questions. Do not select a storage or update technology in this task.

### UOS-013 — Measure boot-idle and process memory

**Goal:** Measure the runtime memory baseline on top of the verified build, separately from source-level static accounting.

**Work:** Use a named emulator or machine and isolated build/run artifacts. Measure boot-idle memory and one minimal process if supported. State whether figures include framebuffer, caches, reserved pages, and emulator overhead.

**Acceptance:** Reproducible procedure, exact environment/build/commit, units, raw observations or log locations, and separate idle/per-process figures. If runtime measurement is unsupported, state the concrete limitation; do not substitute estimates.

### UOS-006 — Score reuse, refactor, and replacement options

**Goal:** Decide which current components are suitable foundations for Universal OS.

**Work:** Compare retaining the current core, refactoring selected layers, and replacing the core while reusing audited components. Use evidence from UOS-001–005 and UOS-009–013, including license/provenance, portability, compatibility, driver/GPU maturity, security, static and runtime memory cost, maintenance effort, and reversal cost.

**Acceptance:** A compact scorecard that cites task evidence, states unknowns, and identifies the smallest viable next build step.

### UOS-007 — Record the first architecture decision

**Goal:** Make one reviewable, evidence-backed direction decision.

**Work:** Record the selected path and alternatives, scope, assumptions, risks, rejected options, evidence, and what would cause reconsideration.

**Acceptance:** Decision record is linked here; no unsupported capability claim; implementation is still gated on a concrete vertical slice.

### UOS-008 — Specify one vertical-slice implementation

**Goal:** Define a first small implementation that validates the chosen architecture.

**Work:** Specify one narrow user-visible capability, affected components, required tools, test and emulator plan, memory budget measurement method, and rollback path.

**Acceptance:** One bounded implementation task with explicit inputs, outputs, tests, and pass/fail criteria. Split it into code tasks before implementation if it spans independent components.

## Evidence and parallel-work protocol

- Put each report at `universal-os/evidence/UOS-###/report.md`, with source links, commands, environment, commit SHA, findings, unknowns, and acceptance checklist. Link it from the task card when done. Store large logs as CI artifacts or attach a compact excerpt and location; do not commit generated disks, build trees, or unbounded logs.
- One task ID has one active owner. Parallel workers do not edit the same source files or task card. Use isolated worktrees/output directories for builds and emulator state. If isolation is unavailable, continue non-conflicting research and record the blocked runtime check; do not corrupt or clean another task's artifacts.
- Queue edits are serialized and rebased before push. A status change must include the commit/evidence link, and no task is DONE without its own acceptance evidence.
- Hermes must preserve failed/skipped test output and record cleanup size and paths. Cleanup is limited to known generated outputs and must never remove source, user data, or another worker's active artifacts.

## Long-range work map

This section describes the work Universal OS will need beyond the current discovery phase. These are **provisional workstreams**, not tickets for Hermes to start prematurely. After UOS-007, turn the selected path into small tasks with explicit dependencies, files, tests, and acceptance evidence. Unselected architecture paths should be marked SUPERSEDED with a reason.

### Phase A — Architecture and foundation

- Resolve boot/firmware boundary, kernel and user-space split, architecture portability boundary, memory map, process/thread model, IPC, filesystem/VFS, device model, and ABI dispatch.
- Decide what is native, shared, or compatibility-specific. Define how architecture and app ABI identity flow from loader through process creation and syscall/runtime dispatch.
- Prove one bootable vertical slice in an emulator, then on the first supported hardware tier.
- Acceptance gate: repeatable build and boot, documented architecture decision, security boundaries, measured idle and process memory, recovery path for the slice, and no compatibility claims beyond tested behavior.

### Phase B — Core OS services

- Build only the services required by the vertical slice: process isolation, virtual memory, scheduling, handles/IPC, filesystem, timers, logging, networking, device discovery, service lifecycle, and observability.
- Keep each subsystem separately testable; define ownership, error handling, resource limits, and failure behavior.
- Add driver interfaces and a CPU graphics fallback before depending on accelerated GPU paths.
- Acceptance gate: automated unit/integration tests, fault-injection cases for critical paths, boot and idle memory measurements, and a real-hardware support report.

### Phase C — Application ABI tracks

Keep each compatibility track independently testable and share common kernel services only when semantics match.

- **Windows:** PE loading, process/runtime expectations, Win32/NT API surface, libraries, graphics/input, filesystem/registry behavior, installation and application lifecycle.
- **Linux:** ELF ABI identification, syscall coverage, signal/thread behavior, virtual memory, filesystems, dynamic linking, libraries, graphics/audio/network integration, and packaging.
- **Android:** APK packaging, ART execution, Bionic, Binder, permissions, app lifecycle, graphics/input/audio, storage, and native libraries, with no required Android guest.
- For each track, maintain a versioned compatibility matrix with named apps/fixtures and exact exercised behaviors. Prioritize one narrow vertical slice per track before broadening.
- Acceptance gate: launch and behavior tests in a clean environment; ABI-specific conformance tests; isolation/security tests; memory and startup measurements; explicit known limits.

### Phase D — Hardware, drivers, and graphics

- Establish device support tiers; improve CPU, firmware, storage, networking, audio, input, display, GPU, and power-management support against actual hardware.
- Decide which upstream drivers or specifications are legally and technically reusable. Keep fallback paths and avoid tying the OS to one vendor.
- Acceptance gate: device matrix with exact models/firmware, automated emulator coverage where possible, real-hardware tests, recovery evidence, and measured performance.

### Phase E — User experience and developer workflow

- Build the shell, settings, file manager, terminal, app installation/discovery, permissions UI, diagnostics, and developer SDK/tooling only as the OS foundations and chosen app tracks permit.
- Keep user-facing behavior consistent across ABI tracks while exposing compatibility limits clearly.
- Acceptance gate: task-based usability checks, accessibility and input coverage, install/update/uninstall tests, reproducible SDK samples, and idle resource measurements.

### Phase F — Security, updates, and operations

- Implement the threat-model controls, least privilege, process isolation, secure boot/update decisions where supported, signed/verified updates, rollback, backup/recovery, diagnostics, and security response process.
- Define dependency inventory, vulnerability handling, source/provenance notices, software bill of materials, reproducible build strategy, and release artifact verification.
- Acceptance gate: security review, adversarial/fault-injection tests, update interruption and rollback tests, recovery drills, and no unresolved release-blocking findings.

### Phase G — Performance, compatibility, and release

- Set supported hardware and resource budgets from measured baselines. Track boot, idle RAM/CPU, process overhead, app startup, sustained workload, storage, and GPU behavior.
- Run regression and compatibility suites continuously; test upgrades from supported prior builds and clean installs.
- Prepare documentation, installer, release engineering, support policy, known-issues list, and rollback plan.
- Acceptance gate: all first-release app targets are precisely scoped and pass their published checks; supported device matrix is reproducible; security, recovery, and resource targets pass; release artifacts are signed/verified as designed.

## Required gates between phases

1. **Discovery gate:** UOS-001–005 and UOS-009–013 have evidence or explicit unknowns; UOS-006 compares options.
2. **Architecture gate:** UOS-007 records a chosen direction and owner decision. No major rewrite begins before this gate.
3. **Vertical-slice gate:** UOS-008 specifies a bounded slice; implementation tasks are split and testable.
4. **Expansion gate:** each new subsystem or ABI track has a named use case, dependency map, test fixture, memory impact measurement, and rollback/failure behavior.
5. **Release gate:** compatibility, hardware, security, updates/recovery, resource use, and documentation all meet published acceptance criteria.

## Execution and handoff rules

- Hermes runs all relevant tests, builds, emulator scenarios, benchmarks, and regression checks autonomously on the designated development computer. Derrick does not need to operate the keyboard, approve each command, or run tests manually.
- Hermes may install, update, and configure the development tools and packages required for authorized project work. Hermes has administrator access on that computer and should use it when required; do not stop to ask Derrick for routine installation or elevation.
- If an install needs a reboot, affects a shared/stable system, requires paid service or new credentials, or risks data loss, explain the concrete blocker and continue independent tasks. Never delete source, user data, or shared files as “cleanup.”
- Test reports must state exact commands, environment, commit, outcomes, and evidence. A failed, skipped, or unavailable check remains visible; no invented results.
- Keep the task queue updated as work changes. Do not mark tasks done without acceptance evidence. Commit each coherent task or evidence package separately, and push project commits to the fork when possible.
- At every stopping point, leave a handoff with active task, next READY task, completed IDs, evidence locations, blockers, branch/head, and disk cleanup performed.

## Decisions and risks

### Decisions recorded

- **D-UOS-001 — Existing fork is the project home.** Continue in DevTunaSoft/impossible-os. Reuse is conditional on evidence; do not create a second repository.
- **D-UOS-002 — No required guest for app execution.** VM/emulator use for development and testing is allowed; requiring a guest OS for a supported app is not.
- **D-UOS-003 — Lean and low memory are design constraints.** Measure before optimizing; avoid always-on services and per-process compatibility state unless needed.
- **D-UOS-004 — GPL-3.0-only currently applies.** Preserve attribution and review distribution implications before release.

### Risks to track

- **R-UOS-001:** Existing roadmap language may imply compatibility the code does not implement.
- **R-UOS-002:** Android support without a guest has substantial runtime and service requirements.
- **R-UOS-003:** Current address-space and process limits may not fit multi-ABI apps.
- **R-UOS-004:** Driver/GPU coverage may dominate compatibility timelines.
- **R-UOS-005:** Memory goals are not yet quantified; avoid arbitrary thresholds before baseline and hardware targets.

## Handoff log

### 2027-01-01 — Planning setup

- Existing code observations and project constraints are in [HANDOFF.md](HANDOFF.md).
- Current actionable work: UOS-001 through UOS-005 and UOS-009 through UOS-012 are independent and READY; UOS-013 follows the baseline build and static accounting.
- No Universal OS kernel implementation is claimed by this queue.
