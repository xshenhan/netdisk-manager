<!--
Sync Impact Report:
- Version change: N/A → 1.0.0
- Modified principles: [PRINCIPLE_1_NAME] → Performance Budgets First; [PRINCIPLE_2_NAME] →
  Parallel Execution by Design; [PRINCIPLE_3_NAME] → Concurrency Safety; [PRINCIPLE_4_NAME]
  → Minimal, Readable Code
- Added sections: Performance Standards; Development Workflow
- Removed sections: None
- Templates requiring updates:
  - ✅ no changes needed: .specify/templates/plan-template.md
  - ✅ no changes needed: .specify/templates/spec-template.md
  - ✅ no changes needed: .specify/templates/tasks-template.md
  - ✅ no changes needed: .specify/templates/checklist-template.md
  - ✅ no changes needed: .specify/templates/agent-file-template.md
  - ⚠ missing: .specify/templates/commands/*.md (directory not found)
- Follow-up TODOs: None
-->
# Netdisk Manager Constitution

## Core Principles

### I. Performance Budgets First
Every feature MUST define measurable performance budgets (latency, throughput, and/or
memory) and changes MUST not regress them without explicit approval. Profile before
optimizing and document the evidence used to make tradeoffs. Rationale: performance
is a primary requirement for this application.

### II. Parallel Execution by Design
Workloads that can be parallelized MUST use multiprocessing or multithreading. Choose
the model based on CPU-bound vs I/O-bound work, and document why a task is kept serial
when parallelism is not used. Rationale: parallel execution is required for scale.

### III. Concurrency Safety
Concurrency MUST be safe and predictable: minimize shared mutable state, use explicit
synchronization where required, and ensure clean startup/shutdown of threads or
processes. Rationale: correctness under concurrency prevents data loss and instability.

### IV. Minimal, Readable Code
Code MUST be minimal and easy to read: prefer small functions, clear naming, and
straightforward control flow. Remove dead code and avoid cleverness that obscures
intent. Rationale: clarity reduces defects and improves maintainability.

## Performance Standards

- Performance budgets are required in specs and plans for any performance-sensitive work.
- Benchmark and profile when changing concurrency or performance-critical paths.
- Avoid unbounded queues or resource growth; enforce backpressure or limits where needed.

## Development Workflow

- Every spec/plan MUST document the concurrency model and performance budgets.
- Code review MUST confirm compliance with the Core Principles, especially for
  concurrency safety and minimal readability.
- Deviations require a written justification in the spec or plan and explicit approval.

## Governance

The constitution supersedes all other guidance. Amendments require updating this file,
recording rationale, and propagating changes to dependent templates. Versioning follows
semantic versioning: MAJOR for removals/redefinitions, MINOR for additions/expansions,
PATCH for clarifications. All feature specs and plans MUST include a Constitution Check,
and all reviews MUST verify compliance or document approved exceptions.

**Version**: 1.0.0 | **Ratified**: 2025-12-30 | **Last Amended**: 2025-12-30
