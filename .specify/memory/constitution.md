<!--
SYNC IMPACT REPORT
==================
Version change: [TEMPLATE] → 1.0.0 (initial ratification — all placeholders filled)

Modified principles:
  Template slot PRINCIPLE_1 → I. C++20 Standard Library Threading
  Template slot PRINCIPLE_2 → II. RAII and Memory Safety
  Template slot PRINCIPLE_3 → III. Thread-Safe Concurrent Data Structures (NON-NEGOTIABLE)
  Template slot PRINCIPLE_4 → IV. CMake Build System
  Template slot PRINCIPLE_5 → V. Dependency Management
  (new) → VI. Readability and Documentation
  (new) → VII. README-Driven Architecture

Added sections:
  - Section "Technology Stack" (formerly SECTION_2_NAME placeholder)
  - Section "Development Workflow" (formerly SECTION_3_NAME placeholder)
  - 2 principles beyond the 5-slot template (VII total)

Removed sections: none

Templates requiring updates:
  ✅ .specify/memory/constitution.md — updated (this file)
  ✅ .specify/templates/plan-template.md — Constitution Check section references
    generic gates; no project-specific names embedded; no update required
  ✅ .specify/templates/spec-template.md — no constitution-specific references; no update required
  ✅ .specify/templates/tasks-template.md — no constitution-specific references; no update required
  ⚠ No command files found under .specify/templates/commands/ — nothing to update

Deferred TODOs:
  None — all placeholders resolved.
-->

# C++ Concurrent Pipeline Constitution

## Core Principles

### I. C++20 Standard Library Threading

All concurrency MUST be implemented using the C++20 standard library primitives:
`std::thread`, `std::mutex`, `std::condition_variable`, `std::atomic`, and their
variants (e.g., `std::shared_mutex`, `std::counting_semaphore`).

- External threading libraries (Boost.Thread, TBB, folly, etc.) are PROHIBITED.
- Platform-specific threading APIs (pthreads directly, Win32 threads) are PROHIBITED.
- `std::async` and `std::future` are permitted for task-level parallelism when
  appropriate, but MUST NOT be used to circumvent the "no external library" rule.

**Rationale**: Portability, zero additional dependencies, and a clean portfolio
signal that the author understands the language's own concurrency model.

### II. RAII and Memory Safety

Raw owning pointers are PROHIBITED throughout the codebase.

- Heap-allocated objects MUST be managed via `std::unique_ptr` or `std::shared_ptr`.
- Every resource acquisition (mutex locks, file handles, sockets) MUST be scoped
  via RAII wrappers (`std::lock_guard`, `std::unique_lock`, or custom RAII types).
- `new`/`delete` expressions MUST NOT appear outside of custom allocator code or
  placement-new constructs with documented justification.
- `std::shared_ptr` is preferred over raw sharing; `std::weak_ptr` MUST be used to
  break cycles.

**Rationale**: Eliminates an entire class of memory-safety bugs and demonstrates
modern C++ idioms expected in production systems code.

### III. Thread-Safe Concurrent Data Structures (NON-NEGOTIABLE)

Every concurrent data structure provided by this project MUST guarantee thread safety
without requiring the caller to hold any external lock.

- Public APIs of concurrent types MUST be safe to call concurrently from any number
  of threads.
- Internal synchronization MUST be encapsulated; callers MUST NOT be required to
  coordinate locking, sequencing, or memory ordering externally.
- Data races as defined by the C++ memory model are PROHIBITED — all shared mutable
  state MUST be accessed under appropriate synchronization or via `std::atomic`
  operations with explicit memory-order arguments and a brief comment explaining the
  choice.
- Interfaces MUST document: (a) which operations are blocking, (b) which are
  lock-free, and (c) any ordering guarantees provided to the caller.

**Rationale**: The core value proposition of this project is demonstrating correct,
composable concurrency. Externalizing locking defeats that purpose and is a common
source of latent bugs in concurrent systems.

### IV. CMake Build System

CMake version 3.20 or newer is REQUIRED. All build configuration MUST follow
strictly target-based CMake idioms.

- `target_include_directories`, `target_compile_options`, `target_link_libraries`,
  and `target_compile_definitions` MUST always specify `PRIVATE`, `PUBLIC`, or
  `INTERFACE` scope explicitly.
- Bare `include_directories()`, `add_definitions()`, `link_libraries()`, or any
  other non-target-scoped commands are PROHIBITED.
- The C++ standard MUST be set via `target_compile_features(... cxx_std_20)` or
  `set_target_properties(... CXX_STANDARD 20 CXX_STANDARD_REQUIRED ON)`, never via
  a raw `-std=c++20` flag.
- Compiler warning flags MUST be applied per-target and MUST include at minimum
  `-Wall -Wextra -Wpedantic` (GCC/Clang) or `/W4` (MSVC).

**Rationale**: Target-based CMake prevents flag leakage between targets and is the
current industry-standard pattern; minimum 3.20 ensures access to modern FetchContent
and generator-expression features.

### V. Dependency Management

External dependencies MUST be fetched exclusively via CMake's `FetchContent` module.

- No git submodules, vendored copies, system-installed-only packages, or Conan/vcpkg
  manifests may be used as the primary dependency mechanism.
- The total number of runtime dependencies MUST be kept minimal — each dependency
  requires a written justification comment in `CMakeLists.txt`.
- Test-only or build-only dependencies (e.g., a testing framework) are acceptable
  but MUST be guarded by a CMake option (e.g., `PIPELINE_BUILD_TESTS`) so the
  project is buildable without them.

**Rationale**: FetchContent gives reviewers a single place to audit external code;
minimal dependencies keeps the build reproducible and the portfolio easy to clone
and build without pre-installed packages.

### VI. Readability and Documentation

This is a portfolio project. Code MUST be written to be read by an informed
stranger unfamiliar with the specific design decisions made here.

- Every non-trivial function, class, and template MUST have a documentation comment
  (Doxygen-style `///` or block `/** */`) stating purpose, preconditions, and any
  concurrency requirements imposed on the caller.
- Non-obvious logic — especially any lock ordering protocol, memory-order choice, or
  algorithm variant — MUST include an inline comment explaining the "why".
- Magic numbers, non-obvious constants, and capacity limits MUST be named
  (`constexpr`) with a comment.
- Code style MUST be consistent and enforced by a `.clang-format` file committed to
  the repository.

**Rationale**: A portfolio piece that requires reverse-engineering to understand
does not demonstrate communication skills. Comments are part of the deliverable.

### VII. README-Driven Architecture

The repository's `README.md` is a first-class deliverable and MUST be kept current.

The README MUST contain:

1. **Architecture overview** — a description (and optionally a diagram) of the
   pipeline stages, data-flow, and concurrency model.
2. **Build instructions** — exact commands to configure and build with CMake,
   including prerequisite versions (compiler, CMake).
3. **Run instructions** — how to execute the program or examples, including
   meaningful sample output.
4. **Design decisions** — a brief rationale for key choices (e.g., queue
   implementation, back-pressure strategy, thread count).

Any feature that changes the architecture, build process, or observable behavior
MUST update the README as part of the same commit or PR.

**Rationale**: Reviewers read the README first. An outdated README signals
unmaintained code regardless of implementation quality.

## Technology Stack

The following technology choices are fixed for the lifetime of this project.
Deviations require a constitution amendment.

| Concern | Choice | Constraint |
|---|---|---|
| Language | C++20 | ISO/IEC 14882:2020; `__cplusplus >= 202002L` MUST be enforced |
| Build system | CMake ≥ 3.20 | Target-based only (Principle IV) |
| Dependency fetch | FetchContent | No submodules or package managers (Principle V) |
| Threading | `<thread>`, `<mutex>`, `<atomic>` | No external threading libs (Principle I) |
| Memory management | Smart pointers + RAII | No raw owning pointers (Principle II) |
| Formatting | clang-format | `.clang-format` committed to repo |

Compilers MUST support C++20 features used in the project. The minimum tested
compilers are GCC 11, Clang 13, and MSVC 19.29 (VS 2019 16.10).

## Development Workflow

### Adding a Concurrent Data Structure

1. Define the public thread-safe interface with full documentation comments.
2. Write a concurrency stress-test (or unit test with concurrent actors) that would
   fail if the implementation were not thread-safe.
3. Implement, ensuring all shared state is protected internally.
4. Add a entry in the README architecture section if the structure affects the
   pipeline topology.

### Code Review Gates

Every pull request MUST verify:

- [ ] No raw owning pointers introduced (Principle II).
- [ ] No bare CMake commands introduced (Principle IV).
- [ ] No new external dependency added without justification comment (Principle V).
- [ ] All public APIs of concurrent types documented with thread-safety contract (Principle III).
- [ ] README updated if architecture, build, or run behavior changed (Principle VII).
- [ ] `.clang-format` style applied (Principle VI).

### Testing Expectations

- Unit tests MUST cover happy-path and error-path for each component.
- Concurrent components MUST have at least one multi-threaded stress test or
  scenario test demonstrating concurrent access.
- Tests are compiled and run via `ctest` as part of the standard CMake build when
  `PIPELINE_BUILD_TESTS=ON`.

## Governance

This constitution supersedes all other coding conventions, style guides, or informal
agreements for this project. When a conflict arises between this document and any
other source of guidance, this constitution governs.

**Amendment procedure**:
1. Open a PR with the proposed change to `.specify/memory/constitution.md`.
2. Increment the version according to semantic versioning (see below).
3. Update `LAST_AMENDED_DATE` to the merge date.
4. Describe the change in the Sync Impact Report comment at the top of the file.
5. Propagate any template or documentation changes identified in the impact report.

**Versioning policy**:
- MAJOR: Removal or backward-incompatible redefinition of an existing principle.
- MINOR: Addition of a new principle, section, or materially expanded guidance.
- PATCH: Clarifications, wording improvements, typo fixes, non-semantic refinements.

**Compliance review**: The Code Review Gates checklist (Development Workflow section)
constitutes the standing compliance review. Any reviewer may block a PR citing a
specific principle violation by number.

**Version**: 1.0.0 | **Ratified**: 2026-04-02 | **Last Amended**: 2026-04-02
