# MIZAN — Research Sources Registry

**Status:** Initial source registry  
**Purpose:** Track primary sources for language design, compiler architecture, performance, safety, and ecosystem research.

A source listing does not imply that its claims have been independently verified.

---

## 1. Rust

### Official Language Documentation
URL: https://doc.rust-lang.org/book/

Research topics:
- Ownership and borrowing
- Type system
- Error handling
- Concurrency
- Developer experience

### Compiler Performance Working Group
URL: https://rust-lang.github.io/compiler-team/working-groups/compiler-performance/

Research topics:
- Compiler benchmarks
- Incremental compilation
- Compilation performance
- Measurement methodology

### Official Survey
URL: https://blog.rust-lang.org/

Research topics:
- Developer experience
- Adoption
- Compiler performance concerns
- Community feedback

---

## 2. Go

### Official Language Specification
URL: https://go.dev/ref/spec

Research topics:
- Type system
- Interfaces
- Concurrency
- Language semantics

### Official Toolchain Documentation
URL: https://go.dev/doc/

Research topics:
- Build system
- Testing
- Dependency management
- Cross-compilation

---

## 3. Zig

### Official Documentation
URL: https://ziglang.org/documentation/

Research topics:
- Memory management
- Error handling
- Compile-time evaluation
- C interoperability
- Build system

### Official Project Repository
URL: https://github.com/ziglang/zig

Research topics:
- Implementation status
- Release history
- Compiler architecture
- Known limitations

---

## 4. C++

### Official C++ Reference
URL: https://en.cppreference.com/w/

Research topics:
- Language semantics
- Templates
- Memory management
- Standard library

### Clang Documentation
URL: https://clang.llvm.org/docs/

Research topics:
- Compiler architecture
- Diagnostics
- Static analysis
- Tooling

---

## 5. Python

### Official Language Documentation
URL: https://docs.python.org/3/

Research topics:
- Language semantics
- Runtime behavior
- Standard library
- Extension modules

### Python C API
URL: https://docs.python.org/3/c-api/

Research topics:
- Native extensions
- Foreign-function interfaces
- Runtime integration

---

## 6. Mojo

### Official Documentation
URL: https://docs.modular.com/mojo/

Research topics:
- Python interoperability
- Native compilation
- Type system
- Ownership and memory model
- GPU and accelerator programming

---

## 7. Carbon

### Official Documentation
URL: https://docs.carbon-lang.dev/

### Official Project Repository
URL: https://github.com/carbon-language/carbon-lang

Research topics:
- C++ interoperability
- Migration strategy
- Language design
- Project maturity

---

## 8. TypeScript

### Official Handbook
URL: https://www.typescriptlang.org/docs/handbook/intro.html

Research topics:
- Static analysis
- Gradual adoption
- JavaScript interoperability
- Developer tooling

---

## 9. LLVM

### Official Documentation
URL: https://llvm.org/docs/

Research topics:
- Intermediate representation
- Code generation
- Optimization
- Target architectures
- Compiler implementation

---

## 10. WebAssembly

### Official Documentation
URL: https://webassembly.org/

Research topics:
- Portable execution
- Binary format
- Runtime model
- Interoperability

---

## 11. Emerging Language Projects

### Ingle
URL: https://github.com/ingle-lang/ingle

### Valen
URL: https://github.com/valen-lang/valen

Research topics:
- Memory safety
- Compilation speed
- Type systems
- Implementation maturity
- Evidence supporting design claims

The current status and technical claims of emerging projects must be verified directly from their latest documentation and repositories.

---

## 12. Evidence Recording Rules

For each significant claim, record:

- Claim
- Source URL
- Date accessed
- Publication or update date, if available
- Evidence classification
- Experimental methodology, if applicable
- Known limitations
- Implications for MIZAN

Do not treat a project's marketing material as independent proof of its performance or safety.

Do not compare benchmark numbers unless the workloads, hardware, compiler versions, and measurement methods are sufficiently comparable.

---

## 13. Next Research Tasks

1. Verify the current implementation status of emerging language projects.
2. Identify documented developer pain points.
3. Compare memory-management models.
4. Compare compiler architectures and build performance.
5. Investigate interoperability and migration mechanisms.
6. Define reproducible prototype experiments.
7. Record unresolved questions before selecting MIZAN's architecture.