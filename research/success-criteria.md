# MIZAN — Technical Success Criteria

**Status:** Initial proposal — not yet validated  
**Purpose:** Define measurable criteria before selecting the language architecture.

## 1. Guiding Principle

MIZAN must not claim to be faster, safer, simpler, or more productive than another language without reproducible evidence.

Every performance or usability claim must identify its workload, baseline, measurement method, environment, and limitations.

## 2. Initial Product Direction

The current hypothesis is that MIZAN should be a general-purpose programming language with:

- Native compilation and predictable performance.
- Strong compile-time checks and memory-safety guarantees.
- Clear, readable syntax and useful compiler diagnostics.
- Practical interoperability with existing languages and libraries.
- Support for systems programming and general application development.

These are goals to investigate, not completed capabilities.

## 3. Required Evaluation Categories

### A. Correctness

- The compiler must reject programs that violate defined language rules.
- Accepted programs must follow a documented language specification.
- Automated tests must cover parsing, type checking, code generation, and runtime behavior.
- Every fixed compiler bug should have a regression test when practical.

**Measurements:** Test pass rate, reproducible failures, and conformance to the language specification.

### B. Memory Safety

Investigate how the language can prevent or control:

- Use-after-free.
- Double-free.
- Dangling references.
- Out-of-bounds memory access.
- Data races in concurrent programs.

**Measurements:** Compile-time rejection tests, runtime tests where applicable, and documented unsafe-operation boundaries.

**Requirement:** Do not claim complete memory safety until the language design and implementation justify that claim.

### C. Performance

Compare equivalent implementations in MIZAN and appropriate established languages.

Initial comparison candidates:

- C or C++ for native systems performance.
- Rust for compiled performance and memory safety.
- Go for garbage-collected application development.
- Python for developer productivity and scripting.

**Measurements:**

- Execution time.
- Peak memory usage.
- Compilation time.
- Binary size.
- Startup time where relevant.

Use multiple representative workloads. Separate compiler overhead from program execution time and document the machine, compiler versions, flags, and methodology.

### D. Developer Productivity

Investigate how quickly developers can understand, write, debug, and maintain MIZAN programs.

**Measurements:**

- Source lines and conceptual complexity for equivalent tasks.
- Time required to complete predefined programming exercises.
- Error-message usefulness.
- Time required to diagnose and fix seeded bugs.
- Learning effort for developers with different levels of experience.

Do not treat fewer lines of code as automatic proof of better productivity.

### E. Interoperability

Investigate practical integration with existing ecosystems.

Potential targets include C libraries, command-line tools, and Python integration.

**Measurements:**

- Number of integration steps.
- Required glue code.
- Build complexity.
- Runtime overhead.
- Debugging difficulty.
- Portability across supported platforms.

### F. Tooling and Reliability

Evaluate the complete development experience, not just the language syntax.

**Measurements:**

- Quality of compiler diagnostics.
- Test and debugging workflow.
- Build reproducibility.
- Documentation completeness.
- Editor integration.
- Cross-platform build success.

## 4. Benchmark Rules

Every benchmark must:

1. Use equivalent algorithms and input sizes.
2. Include correctness checks.
3. Run multiple times.
4. Report median and variability, not just the best result.
5. Record hardware, operating system, compiler versions, and build flags.
6. Distinguish debug and optimized builds.
7. Include complete source code and reproducible instructions.
8. Report unfavorable results as well as favorable results.

Microbenchmarks must not be presented as proof of general superiority.

## 5. Initial Prototype Gates

### Gate 1 — Language Definition

Define a small, internally consistent language specification covering values, variables, functions, types, errors, and program execution.

### Gate 2 — Minimal Implementation

Build a prototype that can compile or interpret a small set of documented programs and report useful errors.

### Gate 3 — Safety Experiments

Implement focused experiments for the leading memory-management candidates before committing to a final model.

### Gate 4 — Performance Baseline

Measure the prototype against suitable existing implementations. Establish a baseline before attempting optimization.

### Gate 5 — Architecture Decision

Choose the architecture only after documenting the evidence, trade-offs, implementation cost, and unresolved risks.

Passing one gate does not imply that MIZAN is production-ready.

## 6. Non-Goals for the Initial Prototype

The first prototype does not need:

- A complete standard library.
- A production-grade optimizing compiler.
- A custom operating system or runtime platform.
- Compatibility with every existing language.
- Claims of outperforming established languages.
- A promise of immediate commercial adoption.

## 7. Decision Log

No final decision has been made about:

- Compiler architecture.
- Static versus dynamic typing.
- Memory-management model.
- Garbage collection.
- Ownership and borrowing.
- Runtime design.
- Primary target platforms.
- Native code generation backend.

Each decision must be recorded with its rationale and alternatives.

## 8. Current Conclusion

MIZAN's success will be determined by a coherent design, a working implementation, reproducible evidence, developer experience, and a credible ecosystem strategy—not by ambition or marketing claims alone.