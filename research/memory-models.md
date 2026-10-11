# MIZAN — Memory Model Research

**Status:** Comparative research  
**Phase:** Pre-design  
**Decision status:** No memory model selected

---

## 1. Purpose

This document evaluates memory-management strategies for MIZAN.

The objective is to determine whether a new language design can provide strong memory safety, predictable resource management, practical developer ergonomics, and competitive runtime performance.

No strategy is considered superior without evidence from representative workloads and a working prototype.

## 2. Core Requirements

A candidate memory model should be evaluated against these requirements:

1. Prevent use-after-free errors in safe code.
2. Prevent double-free errors in safe code.
3. Prevent dangling references in safe code.
4. Prevent data races where the language claims compile-time concurrency safety.
5. Avoid unnecessary runtime overhead.
6. Support predictable resource cleanup.
7. Remain practical for ordinary application development.
8. Support low-level programming and foreign-function interfaces.
9. Provide clear diagnostics when code violates safety rules.
10. Support graph-shaped data and shared ownership without excessive complexity.
11. Define behavior for allocation failure.
12. Make resource usage measurable and debuggable.

These requirements are goals to investigate. Their precise semantics must be defined before they can be claimed as guarantees.

## 3. Candidate A — Ownership and Borrowing

### Representative

Rust.

### Mechanism

Values have ownership rules. References borrow values without taking ownership, subject to lifetime and aliasing restrictions enforced by the compiler.

### Potential Advantages

- Memory-safety guarantees without requiring a tracing garbage collector.
- Deterministic destruction of owned values.
- No mandatory runtime cost for ordinary ownership and borrowing checks.
- Strong foundations for safe concurrency.
- Explicit handling of ownership transfers.

### Potential Disadvantages

- Learning ownership and borrowing requires effort.
- Lifetime relationships can be difficult to express in complex programs.
- Shared and cyclic data structures can require additional abstractions.
- Compiler diagnostics and type-system behavior can be challenging for newcomers.

### Questions for MIZAN

- How much lifetime information can be inferred safely?
- Which cases genuinely require explicit annotations?
- Can common graph-shaped data structures be represented ergonomically?
- How should mutable references and shared access interact?
- How can concurrency safety be integrated with ownership?

### Evidence Required

- Compile-time rejection tests for invalid references.
- Benchmarks against equivalent Rust programs.
- Measurements of annotations and code complexity.
- Developer studies for representative tasks.

## 4. Candidate B — Automatic Garbage Collection

### Representative

Go.

### Mechanism

The language implementation manages storage and reclaims unreachable heap objects automatically. The standard Go toolchain uses a tracing garbage collector.

### Potential Advantages

- Relatively simple programming model for ordinary object lifetimes.
- Convenient shared object graphs.
- No routine manual deallocation.
- Productive development for many application workloads.

### Potential Disadvantages

- Garbage collection consumes runtime resources.
- Memory reclamation and memory footprint depend on runtime behavior.
- Latency-sensitive workloads may need additional investigation.
- A runtime is part of the deployment model for implementations that use this strategy.

### Questions for MIZAN

- Which workloads benefit most from automatic memory management?
- Could a managed mode coexist with a deterministic native mode?
- What would be the cost of supporting multiple memory-management models?
- Would the additional complexity be justified by real developer needs?

### Evidence Required

- Peak and steady-state memory measurements.
- Allocation-rate and garbage-collection measurements.
- Latency distributions under load.
- Deployment-size and runtime-dependency measurements.

## 5. Candidate C — Explicit Allocation

### Representative

Zig.

### Mechanism

The programmer chooses and passes allocators where allocation is required. Memory ownership and deallocation remain explicit responsibilities.

### Potential Advantages

- Direct control over allocation strategy.
- Predictable cleanup when resource lifetimes are designed correctly.
- Suitability for constrained and low-level environments.
- No mandatory garbage collector.

### Potential Disadvantages

- More responsibility for the programmer.
- Incorrect lifetime management can produce memory errors.
- Allocator choices may propagate through APIs.
- Large programs can become difficult to reason about if ownership conventions are inconsistent.

### Questions for MIZAN

- Should allocators be explicit in low-level APIs?
- Can common allocation patterns be inferred or simplified?
- How should allocation failure propagate?
- Can safe abstractions prevent invalid deallocation?
- Which operations should require an explicitly unsafe context?

### Evidence Required

- Memory-safety tests.
- Allocation-failure tests.
- Measurements of allocator overhead.
- API ergonomics comparisons.

## 6. Candidate D — RAII and Smart Pointers

### Representative

Modern C++.

### Mechanism

Resource Acquisition Is Initialization ties resource cleanup to object lifetime. Standard-library types such as unique_ptr and shared_ptr help express ownership and shared ownership.

### Potential Advantages

- Deterministic cleanup for scoped resources.
- Mature systems-programming capabilities.
- Flexible ownership abstractions.
- Extensive existing libraries and tooling.

### Potential Disadvantages

- Correctness depends on using language features and APIs appropriately.
- Raw pointers and references can still be misused.
- Shared ownership may introduce cycles or additional runtime costs.
- The overall language and library model is complex.

### Questions for MIZAN

- Which resource-management patterns should be built into the language?
- Can the compiler prevent dangling references by default?
- How should unique and shared ownership be represented?
- What should happen when ownership cannot be established statically?

### Evidence Required

- Static-analysis and compile-time safety tests.
- Equivalent implementation comparisons.
- Measurements of reference-counting overhead where applicable.
- Evaluation of FFI and resource-lifetime correctness.

## 7. Candidate E — Hybrid or Inferred Ownership

### Motivation

Investigate whether ownership-based safety can be combined with stronger inference and a small set of well-defined abstractions for shared and graph-shaped data.

This is a research hypothesis, not a proven novel design.

### Possible Components

- Ownership as the default.
- Inferred lifetimes where sound and practical.
- Explicit ownership annotations when inference is insufficient.
- Safe shared ownership for appropriate data structures.
- Arena or region-based allocation where useful.
- Explicit unsafe boundaries for low-level operations.
- Clear rules for destruction and resource cleanup.

### Potential Advantages

- A possible balance between safety and developer ergonomics.
- Reduced annotation burden in common cases.
- More direct representation of selected graph-shaped data.
- A path toward predictable native execution.

### Potential Disadvantages

- Inference may become difficult to understand or implement.
- Complex rules can make diagnostics worse.
- Multiple memory-management mechanisms increase language complexity.
- Similar ideas are already being explored by other projects.
- Safety and performance claims require formal rules and extensive testing.

### Questions for MIZAN

1. Can a sound ownership model be designed with fewer explicit lifetime annotations?
2. Which cases can be inferred reliably?
3. Which cases require explicit ownership or region declarations?
4. Can graph-shaped data be handled without introducing uncontrolled reference cycles?
5. What is the simplest safe behavior when inference fails?
6. Can the design remain understandable to compiler implementers and users?

## 8. Comparative Evaluation Matrix

Evaluate each candidate using the following scale:

- 1: Poor fit for the requirement.
- 2: Significant limitations.
- 3: Adequate with trade-offs.
- 4: Strong fit.
- 5: Excellent fit.
- N/A: Insufficient evidence.

Do not assign final numerical scores before defining workloads and collecting evidence.

| Criterion | Rust | Go | Zig | C++ | Hybrid Hypothesis |
|---|---|---|---|---|---|
| Memory safety by default | Research | Research | Research | Research | Unproven |
| Deterministic cleanup | Research | Research | Research | Research | Unproven |
| Runtime overhead | Measure | Measure | Measure | Measure | Measure |
| Learning curve | Study | Study | Study | Study | Unproven |
| Graph-shaped data ergonomics | Study | Study | Study | Study | Unproven |
| Low-level control | Study | Study | Study | Study | Unproven |
| Allocation predictability | Study | Study | Study | Study | Unproven |
| Compiler complexity | Study | Study | Study | Study | Unproven |
| Interoperability | Study | Study | Study | Study | Unproven |

## 9. Required Experiments

### Experiment A — Ownership and Lifetime

Implement equivalent examples involving:

- Returning references from functions.
- Nested object ownership.
- Mutable and immutable access.
- Resource cleanup.
- Invalid reference scenarios.

Measure compiler behavior, diagnostics, and implementation complexity.

### Experiment B — Graph-Shaped Data

Implement:

- A tree.
- A directed graph.
- A cyclic object graph.
- A graph with removable nodes.
- A shared object structure.

Measure safety, API complexity, runtime overhead, and memory reclamation behavior.

### Experiment C — Allocation and Cleanup

Implement:

- A request-scoped allocation pattern.
- A repeated allocation-and-release loop.
- An allocation-failure scenario.
- A bounded-memory data structure.

Measure peak memory usage, allocation cost, and cleanup behavior.

### Experiment D — Concurrency

Implement:

- Shared immutable data.
- Shared mutable data.
- Message passing.
- Task cancellation.
- Resource cleanup after failure.

Test for data races and verify the guarantees actually provided by each language.

### Experiment E — Developer Ergonomics

Ask developers to implement equivalent tasks using competing languages and a prototype of MIZAN when available.

Record:

- Completion time.
- Number of compiler errors.
- Number of annotations.
- Debugging time.
- Code size.
- Developer-reported difficulty.

Do not treat subjective preference as proof of memory safety.

## 10. Safety Requirements

The language specification must define exactly what safe code guarantees.

The research must distinguish:

- Compile-time guarantees.
- Runtime checks.
- Library-level conventions.
- Unsafe operations.
- Foreign-function interface boundaries.
- Bugs that remain possible despite memory safety.

A language must not claim complete safety merely because it uses ownership, reference counting, or garbage collection.

## 11. Initial Research Position

No memory model has been selected.

Ownership-based management with improved inference is a candidate worth investigating because it may combine native execution with strong compile-time guarantees.

However, the design must be compared with existing projects, including Rust and emerging languages exploring inferred lifetimes and alternative ownership abstractions.

The hybrid hypothesis should be rejected if its complexity, compiler cost, or runtime overhead outweighs its practical benefits.

## 12. Decision Gate

Before selecting a memory model, the project must produce:

1. A precise set of safety requirements.
2. A comparison of relevant existing designs.
3. A minimal prototype or executable model.
4. Tests for representative safe and unsafe cases.
5. Reproducible performance measurements.
6. A documented assessment of implementation complexity.
7. A written decision explaining why alternatives were rejected.

Until these requirements are satisfied, the memory model remains an open research question.