# MIZAN — Problem Statement

**Status:** Draft — research hypothesis, not a validated conclusion  
**Version:** 0.1

## 1. The Problem

Developers building general-purpose software must navigate trade-offs among memory safety, runtime performance, implementation complexity, developer productivity, and compatibility with existing ecosystems.

Different languages make different trade-offs:

- C and C++ provide low-level control but require careful management of memory and undefined behavior.
- Rust offers strong compile-time safety guarantees but introduces ownership and lifetime concepts that developers must learn.
- Go emphasizes simplicity and garbage-collected memory management, with different performance and control trade-offs.
- Python supports rapid development and a broad ecosystem, but many CPU-intensive workloads require optimized native extensions or other execution strategies.

These are broad observations, not proof that one language is universally superior or that every developer experiences the same problems.

## 2. Target Users — Initial Hypothesis

MIZAN will initially investigate the needs of:

1. Developers building performance-sensitive applications.
2. Developers who want stronger safety guarantees without excessive conceptual complexity.
3. Teams integrating new components into existing C, C++, and Python systems.
4. Developers who need predictable tooling, clear diagnostics, and reproducible builds.

The first target group must be narrowed through research and prototype testing.

## 3. The Core Hypothesis

**MIZAN may be able to improve the practical trade-off between memory safety, native performance, and developer experience for a well-defined class of software projects.**

This hypothesis is unproven.

MIZAN must not assume that it can outperform established languages in all workloads, eliminate all memory-related bugs, or provide simpler programming without measurable evidence.

## 4. Proposed Research Questions

### RQ1 — Safety

Can a feasible language design prevent important classes of memory errors while preserving useful low-level control?

### RQ2 — Performance

Can generated native code achieve competitive performance on selected representative workloads?

### RQ3 — Developer Experience

Can developers complete equivalent tasks with fewer errors or less time than with relevant baseline languages?

### RQ4 — Interoperability

Can MIZAN integrate with existing C libraries and selected Python workflows without disproportionate complexity or runtime overhead?

### RQ5 — Implementation Feasibility

Can a small team or individual developer build, test, document, and maintain the proposed compiler architecture incrementally?

## 5. Scope Boundaries

MIZAN is intended to be a general-purpose language, not exclusively an AI scripting language, a domain-specific language, or a wrapper around another language.

However, the first prototype will deliberately support a small language subset. General-purpose ambitions do not require implementing every language feature in the first release.

The initial prototype should prioritize a coherent language definition, correctness, diagnostics, and testability over a large feature list.

## 6. Existing Alternatives

Research must compare MIZAN with relevant alternatives, including:

- C and C++.
- Rust.
- Go.
- Python.
- Zig.
- Mojo.
- Carbon.
- Ingle, where its current design and implementation are relevant.

The comparison must distinguish stable production capabilities from experimental, proposed, or incomplete features.

## 7. What Would Falsify the Hypothesis?

The core hypothesis should be reconsidered if evidence shows that:

- The proposed safety model cannot be implemented reliably within the project's resources.
- Competitive performance requires unacceptable complexity or unsafe escape hatches.
- Developer-experience improvements cannot be demonstrated on representative tasks.
- Interoperability costs outweigh practical benefits.
- Existing languages already solve the selected problem sufficiently well for the target users.

A negative result is useful research and should lead to revising the target problem, not disguising the result.

## 8. Initial Success Definition

The initial research phase succeeds when MIZAN has:

1. A clearly defined target workload and user group.
2. A documented comparison against appropriate alternatives.
3. Explicit, testable hypotheses.
4. A reproducible evaluation plan.
5. A prototype capable of testing at least one central hypothesis.
6. A written record of the evidence and remaining uncertainties.

## 9. Current Decision

No final decision has been made about the syntax, type system, memory model, compiler architecture, runtime, or code-generation backend.

Those decisions must follow from the research questions, implementation constraints, and experimental evidence.