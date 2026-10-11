# MIZAN: Vision and Research Thesis

## 1. Long-Term Vision

Investigate and develop a general-purpose, compiled native programming language that can compete internationally by delivering a demonstrable improvement in developer productivity, software reliability, or integration with existing ecosystems.

## 2. Initial Hypothesis

A promising direction is a language that combines:

- Memory safety by default.
- Fast and predictable developer feedback.
- Static typing with useful type inference.
- Clear error reporting and practical debugging tools.
- Gradual interoperability with existing programming languages.
- A cohesive toolchain and high-quality official documentation.

These points are research hypotheses, not finalized language requirements.

## 3. Research Principles

- Identify real developer problems before proposing language features.
- Compare competing designs instead of accepting the first plausible architecture.
- Measure performance using reproducible workloads.
- Separate language guarantees from runtime checks and external tooling.
- Consider migration cost and ecosystem maturity as engineering constraints.
- Record decisions, rejected alternatives, and unresolved questions.

## 4. What the First Prototype Must Prove

The prototype should test a small number of high-value hypotheses.

It must establish a measurable baseline for:

- Build and incremental-build time.
- Runtime performance and memory consumption.
- Developer effort on equivalent programming tasks.
- Error diagnostics and debugging experience.
- Interoperability with at least one established ecosystem.

## 5. Initial Non-Goals

The first prototype does not need to:

- Replace every existing programming language.
- Implement a complete standard library.
- Support every operating system and processor architecture.
- Promise universal superiority in speed or safety.
- Commit to a programming paradigm before the research is complete.

## 6. Open Research Questions

1. Which initial use case offers the strongest opportunity?
2. What memory model offers the best balance of safety and usability?
3. Which compiler architecture is practical for the project's constraints?
4. What should the first interoperability target be?
5. Which benchmarks and developer studies are needed to evaluate success?
6. What release and licensing model best supports adoption?

## 7. Decision Policy

Major design decisions must be documented in `docs/decisions/`.

A decision can be provisional and must be revisited when new evidence contradicts its assumptions.