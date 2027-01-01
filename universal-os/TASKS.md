# Universal OS Running Task List

**Canonical queue:** This file is the single source of truth for Universal OS work in this fork.
**Owner/operator:** Derrick (project owner); Hermes (authorized autonomous coding and test operator).
**Current branch:** `universal-os/project-handoff`
**Updated:** 2027-01-01

## How work is queued

Tasks are deliberately small and independently completable. A task may list dependencies only when its output is genuinely needed to begin. Do not batch unrelated tasks into one commit. When a task has a dependency, Hermes should work on any other READY task and must not idle waiting.

Each task must have one outcome, a bounded set of files or evidence, concrete acceptance checks, and a handoff note. If a task grows beyond one focused change or one reviewable evidence package, split it before implementation. Keep code and evidence commits small and coherent.

Status values: **READY** can start now; **IN PROGRESS** is active; **QUEUED** has unmet dependencies; **BLOCKED** needs a named external fact or owner decision; **DONE** meets acceptance criteria with evidence; **SUPERSEDED** was replaced by a recorded task.

## Active queue

| ID | Task | Status | Depends on | Scope |
| --- | --- | --- | --- | --- |
| UOS-001 | Verify fork baseline and build reproducibility | READY | — | Read-only baseline report; no product code changes |
| UOS-002 | Measure current memory footprint | READY | — | One reproducible baseline report; independent of 001 |
| UOS-003 | Map executable and ABI boundaries | READY | — | Loader/process/syscall inventory; independent of 001/002 |
| UOS-004 | Inventory architecture and hardware coupling | READY | — | CPU/driver/GPU portability inventory; independent |
| UOS-005 | Define compatibility targets and test fixtures | READY | — | App classes and concrete test candidates; independent research |
| UOS-006 | Score reuse, refactor, and replacement options | QUEUED | 001, 002, 003, 004, 005 | One evidence-based comparison |
| UOS-007 | Record the first architecture decision | QUEUED | 006 | Short decision record with rationale and reversal cost |
| UOS-008 | Specify one vertical-slice implementation | QUEUED | 007 | A small buildable milestone and acceptance checks |

Tasks UOS-001 through UOS-005 are intentionally independent and can proceed in parallel. UOS-006 is the first task that must wait for their evidence. If any evidence source is unavailable, record the gap and continue the other tasks.

## Task cards

### UOS-001 — Verify fork baseline and build reproducibility

**Goal:** Establish what this fork contains and whether a clean baseline build/test can be reproduced.

**Work:** Record the branch and commit; compare relevant history with upstream; inspect repository guidance and build scripts; run documented setup verification, build, and existing tests as supported on the development machine. Record missing tools separately from project failures.

**Acceptance:** Report exact commit and upstream comparison; exact commands and environment; actual build/test outcomes and logs; dirty files before and after; no source changes. Do not claim a command ran unless it did.

### UOS-002 — Measure current memory footprint

**Goal:** Produce a measured baseline that can guide low-memory decisions.

**Work:** Record static task/process storage from source and build artifacts; measure boot-idle memory in a named emulator or machine; measure one minimal process if supported. Identify measurement method and whether values include framebuffer, caches, or reserved pages.

**Acceptance:** Each figure includes environment, build flavor, method, units, and evidence. Separate static, boot-idle, and per-process figures. If a measure cannot be collected, explain the exact limitation and leave it unknown.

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

**Work:** List representative app types and candidate fixtures for Windows PE/Win32, Linux ELF/syscalls/dynamic linking, and Android APK/ART/Bionic/Binder/graphics/lifecycle. Respect the no-required-guest product rule; VMs may be used as development tools only.

**Acceptance:** Each target identifies format/runtime/API expectations, a candidate app or fixture, a testable first behavior, and unresolved prerequisites. Mark every target as proposed, not implemented.

### UOS-006 — Score reuse, refactor, and replacement options

**Goal:** Decide which current components are suitable foundations for Universal OS.

**Work:** Compare retaining the current core, refactoring selected layers, and replacing the core while reusing audited components. Use evidence from UOS-001–005, including license/provenance, portability, compatibility, driver/GPU maturity, security, memory cost, maintenance effort, and reversal cost.

**Acceptance:** A compact scorecard that cites task evidence, states unknowns, and identifies the smallest viable next build step.

### UOS-007 — Record the first architecture decision

**Goal:** Make one reviewable, evidence-backed direction decision.

**Work:** Record the selected path and alternatives, scope, assumptions, risks, rejected options, evidence, and what would cause reconsideration.

**Acceptance:** Decision record is linked here; no unsupported capability claim; implementation is still gated on a concrete vertical slice.

### UOS-008 — Specify one vertical-slice implementation

**Goal:** Define a first small implementation that validates the chosen architecture.

**Work:** Specify one narrow user-visible capability, affected components, required tools, test and emulator plan, memory budget measurement method, and rollback path.

**Acceptance:** One bounded implementation task with explicit inputs, outputs, tests, and pass/fail criteria. Split it into code tasks before implementation if it spans independent components.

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
- Current actionable work: UOS-001 through UOS-005, all independent and READY.
- No Universal OS kernel implementation is claimed by this queue.
