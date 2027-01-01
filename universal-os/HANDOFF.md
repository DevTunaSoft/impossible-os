# Universal OS Project and Engineering Handoff

**Status:** Active project charter
**Home:** This DevTunaSoft fork of Impossible OS
**Last reviewed:** 2027-01-01
**Current project queue:** [TASKS.md](TASKS.md)

## Purpose

Universal OS is the DevTunaSoft fork's long-term operating system project. The goal is one lean, secure OS that can run Windows, Linux, and Android applications through native compatibility support, without requiring a guest OS, virtual machine, or container for an application to run.

The existing Impossible OS code is the starting codebase and an engineering reference. Its current x86-64, Win32-first design is not automatically the Universal OS architecture. Audit each foundation and compatibility boundary before adopting it. The fork must preserve upstream attribution and the repository's GPL-3.0-only license.

## Product requirements

1. **Application compatibility:** Windows, Linux, and Android applications are first-release goals. macOS compatibility is deferred beyond 1.0. Keep a matrix of specific application types and tested examples; never turn a planned interface into a compatibility claim.
2. **No required guests:** Application execution must not depend on a full guest OS, VM, or container. QEMU and other emulators remain valid development and test tools. Android research must account for ART, Bionic, Binder, app lifecycle, permissions, graphics, and native libraries without assuming an Android guest.
3. **Low resource use:** Keep idle memory and background work low. Measure kernel static memory, boot-idle memory, per-process overhead, and representative application peak memory. Do not set an arbitrary RAM target before defining supported hardware and measuring the current baseline.
4. **Clean architecture:** Share process, memory, file, security, and scheduling services where their semantics match. Give each application ABI an explicit, small identity at the process boundary. Avoid parallel subsystems and per-process compatibility storage that is allocated when unused.
5. **Portability:** Design architecture boundaries so future CPU families are possible. Do not claim ARM64 or other architecture support until a real build and boot test passes. Keep x86-specific code behind owned architecture interfaces.
6. **Rust where prudent:** Prefer Rust for code where its safety and maintenance benefits justify the toolchain and runtime cost. Keep C and assembly where they are the smaller, better-supported choice. Do not rewrite code for language uniformity alone.
7. **Hardware first:** Prioritize stable CPU, storage, networking, display, GPU, and input paths. Preserve a measured CPU fallback where it helps the system work on more hardware.
8. **No lock-in:** Keep app formats, runtimes, drivers, package sources, and build tools behind documented interfaces. Avoid making one vendor or library a hard requirement without a documented reason.
9. **Updates and recovery:** The future system should have a selectively immutable foundation, transactional updates, recovery, and mutable user data, applications, settings, development tools, and approved extensions.
10. **Open source:** Keep source and third-party notices accurate. Reuse of code from this repository carries its GPL-3.0-only terms. Do not change the repository license or copy code with incompatible terms without a documented review.
11. **Operational independence:** Core boot, local login, files, recovery, and built-in tools must not require a cloud account, one vendor service, an AI service, or network access. Optional online features must fail safely and leave local system use available.

## Existing code facts that shape the first review

These are verified starting observations, not judgments that the code is defective:

- The current user ELF image window is 1 MiB at 8 MiB, and other user ranges are fixed below 1 GiB in [user_range.h](../include/kernel/mm/user_range.h). The first architecture study must decide how to expand address spaces while mapping physical pages sparsely.
- The executable dispatcher registers ELF, EIF, and PE by file magic in [exec.c](../src/kernel/exec.c). The current callback contract does not carry an application ABI identity. ELF format alone cannot distinguish the OS's own ELF ABI from Linux's ABI.
- [task.h](../include/kernel/sched/task.h) fixes 32 task slots and 16 thread slots per task. [task.c](../src/kernel/sched/task.c) stores the task table statically. Measure its actual release and test build costs before adding compatibility state to every slot.
- The [Linux compatibility plan](../docs/services/linux-compat.md) describes Linux system calls and dynamic linking as planned; generic ELF loading does not mean Linux programs already work.
- The [Android compatibility research](../docs/research/android-app-compatibility.md) recommends a guest VM. That recommendation conflicts with Universal OS requirements and must be re-evaluated.
- The existing [Win32 compatibility matrix](../docs/sdk/win32-compat-matrix.md) is planning and measurement work, not proof of broad Windows application support.

## Engineering handoff to Hermes

Hermes is the authorized autonomous coding and test operator for this project on its designated development computer. All relevant testing, builds, emulator runs, benchmarks, and regression checks must be performed autonomously by Hermes; Derrick is not expected to operate the computer or approve routine commands. Routine project work does not need an approval pause: inspect and edit code, install, update, and configure required tools and packages, use administrator access when needed, build, test, benchmark, and create or push project commits. Do not ask Derrick to install tools, grant routine elevation, or run tests manually.

Hermes must follow these working rules:

- Keep moving through the queue. If one item needs an owner-only choice, continue every independent task and record the exact decision needed, its options, and its effect.
- Make small commits with one coherent purpose. Each commit must state what changed and why.
- Read the current source and nearby tests before changing a subsystem. Search the existing implementation and roadmap before adding a second mechanism.
- Do not invent code, findings, test runs, benchmarks, or compatibility. Record exact commands, machine or emulator, build flavor, output, and commit SHA for every verification claim.
- Run the relevant existing tests and regression checks for code changes. Add tests when behavior changes and the test framework can prove the behavior. A failed or skipped check stays visible in the report.
- Measure before optimizing. For memory or speed claims, record baseline, workload, environment, result, and change. Keep separate idle and application peak measurements.
- Avoid unnecessary dependencies, always-on workers, duplicate buffers, fixed per-process arrays, and unbounded logs or build outputs. Report disk use. Remove only known generated artifacts, never source or user data.
- Update [TASKS.md](TASKS.md) in the same commit whenever task status, evidence, dependencies, a decision, or a risk changes.
- At each handoff, report current branch and head, completed task IDs, evidence, active task, blockers, next task, and any resource cleanup performed.

This authorizes normal development work, including routine administrator-level setup on the designated development computer. If a task needs a reboot, affects a shared or stable system, requires a paid service or new credentials, or risks data loss, record the specific blocker and continue independent work. Do not delete source, user data, or shared files as cleanup. Stable release publication remains outside this authorization.

## Definition of done

A task is done only when its acceptance criteria are met and evidence is linked from [TASKS.md](TASKS.md). Code work also needs applicable test results and a regression statement. Architecture decisions need alternatives considered, evidence, chosen direction, and reversal cost. Performance claims need reproducible measurements. Compatibility claims need a named application or test fixture, exact version, launch path, exercised behavior, and known limits.

A section called planned, stubbed, or researched must not be described as implemented. A task may be blocked only by a named dependency or owner decision; independent work remains active.

## First engineering phase

The first phase is evidence gathering, not a broad rewrite. Establish the repository/build baseline, inventory static memory costs, then measure runtime memory from the verified build, map the current loader and syscall boundaries, inventory architecture and driver coupling, define initial hardware and future portability targets, map the current build and evidence workflow, and record security plus update/recovery requirements. The source/research tasks are independent and can run concurrently; runtime measurement depends only on the baseline build and static accounting. Then compare continuing with the existing kernel, refactoring selected foundations, or replacing the core while reusing audited components. The project queue defines the exact deliverables and acceptance checks.

The target first-release date is January 2028. Treat it as a planning target, not a reason to weaken security, compatibility evidence, or memory requirements. Re-estimate it after the architecture decision and first measured vertical slice.
