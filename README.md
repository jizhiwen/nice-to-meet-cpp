# Nice to Meet C++

A personal C++ learning repository. Study the concepts, write the code, and document what you learn.

**How to use this repo**

1. Follow the phases below in order (or skip ahead only when you can explain the prerequisites).
2. For each topic: read → code a small exercise → write a note (like [`singleton.md`](singleton.md)).
3. Put exercises under `exercises/phase-XX-topic/` and notes at the repo root or under `notes/`.
4. Mark topics complete in the checklist as you go.

---

## Roadmap Overview

| Phase | Focus | Est. Duration |
|-------|-------|---------------|
| 0 | Environment & workflow | 1 week |
| 1 | Language foundations | 3–4 weeks |
| 2 | Modern C++ (11 → 23) | 6–8 weeks |
| 3 | Memory, ownership & safety | 3–4 weeks |
| 4 | OOP, design & architecture | 4–5 weeks |
| 5 | STL & generic programming | 4–5 weeks |
| 6 | Concurrency & parallelism | 4–5 weeks |
| 7 | Systems & low-level C++ | 4–6 weeks |
| 8 | Tooling, build & quality | 2–3 weeks |
| 9 | Expert topics | ongoing |

**Total to strong intermediate:** ~6–9 months at 10–15 hours/week  
**Total to expert-level fluency:** 1.5–3+ years of deliberate practice

---

## Phase 0 — Environment & Workflow

**Goal:** Compile, debug, and measure code confidently on your machine.

- [ ] Install a modern toolchain: GCC 13+ or Clang 17+, CMake 3.20+
- [ ] Pick an editor/IDE (VS Code + clangd, CLion, or Vim/Neovim + clangd)
- [ ] Learn the compilation model: preprocessing → compilation → linking
- [ ] Understand translation units, headers vs `.cpp`, include guards / `#pragma once`
- [ ] Use `g++` / `clang++` with `-std=c++20 -Wall -Wextra -Wpedantic`
- [ ] Debug with GDB or LLDB (breakpoints, backtrace, watch variables)
- [ ] Run Valgrind or AddressSanitizer once on a small program

**Exercise:** Write `hello.cpp`, a `CMakeLists.txt`, build in `build/`, debug a deliberate crash.

**Resources:** [cppreference — compiler support](https://en.cppreference.com/w/cpp/compiler_support), [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/index.html)

---

## Phase 1 — Language Foundations

**Goal:** Read and write correct C++ without relying on C habits alone.

### 1.1 Types & expressions
- [ ] Fundamental types, `auto`, `decltype`
- [ ] References vs pointers (when and why)
- [ ] `const` correctness (`const`, `constexpr`, `consteval`)
- [ ] Scope, linkage, storage duration
- [ ] Operators, precedence, implicit conversions

### 1.2 Control flow & functions
- [ ] `if` / `switch` / loops; range-based `for`
- [ ] Functions: overloading, default arguments, `inline`
- [ ] `enum` / `enum class`
- [ ] Error handling basics: exceptions vs error codes (know both exist)

### 1.3 Classes & structs
- [ ] Constructors, destructors, copy/move (high-level first)
- [ ] `public` / `protected` / `private`
- [ ] `static` members, `this`, member initialization lists
- [ ] Rule of Zero / Three / Five (intro)

### 1.4 I/O & strings
- [ ] `std::string`, `std::string_view`
- [ ] Streams (`iostream`), formatting basics
- [ ] File I/O

**Exercise:** Implement a small `BankAccount` class with deposit/withdraw and unit-test-style `main` checks.

**Resources:** *A Tour of C++* (Stroustrup) — Part I; [LearnCpp.com](https://www.learncpp.com/)

---

## Phase 2 — Modern C++ (C++11 → C++23)

**Goal:** Write idiomatic C++ using features added after C++03.

### 2.1 C++11/14 core
- [ ] Uniform initialization `{}`, `nullptr`
- [ ] Range-based for, `auto` deduction rules
- [ ] Lambda expressions (capture, `mutable`, generic lambdas)
- [ ] `std::unique_ptr`, `std::shared_ptr`, `std::weak_ptr`
- [ ] Move semantics: `std::move`, rvalue references
- [ ] `override`, `final`, `= default`, `= delete`

### 2.2 C++17
- [ ] `std::optional`, `std::variant`, `std::any`
- [ ] Structured bindings, `if`/`switch` with initializer
- [ ] `std::string_view` in APIs
- [ ] `std::filesystem`
- [ ] Fold expressions (intro)

### 2.3 C++20
- [ ] Concepts & `requires`
- [ ] Ranges (`std::ranges`)
- [ ] Coroutines (overview; deep dive later)
- [ ] `constexpr` / `consteval` algorithms
- [ ] Modules (overview; know they exist)

### 2.4 C++23 (awareness)
- [ ] `std::expected`, `std::print`
- [ ] Deducing `this`, `if consteval`
- [ ] `std::generator`, `std::mdspan` (as needed)

**Exercise:** Refactor Phase 1 code to C++20: smart pointers, `string_view` parameters, `optional` for failed lookups.

**Resources:** [cppreference](https://en.cppreference.com/), *Effective Modern C++* (Meyers)

---

## Phase 3 — Memory, Ownership & Safety

**Goal:** Reason about lifetimes, leaks, and UB without guessing.

- [ ] Stack vs heap; when allocation happens
- [ ] RAII — the central idea of C++ resource management
- [ ] Copy vs move semantics in depth
- [ ] Perfect forwarding, `std::forward`, universal references
- [ ] Rule of Zero / Three / Five (full understanding)
- [ ] Allocator awareness (`std::allocator`, PMR overview)
- [ ] Undefined behavior: dangling refs, use-after-free, data races
- [ ] Sanitizers: ASan, UBSan, TSan — run them regularly

**Exercise:** Implement a `unique_ptr`-like template and a move-only `Buffer` class.

**Resources:** *C++ Move Semantics* (Klaus Iglberger); [CppCon talks on value categories](https://www.youtube.com/user/CppCon)

---

## Phase 4 — OOP, Design & Architecture

**Goal:** Choose patterns deliberately, not by habit.

### 4.1 OOP in C++
- [ ] Composition vs inheritance
- [ ] Virtual functions, vtables, performance cost
- [ ] Abstract interfaces, non-virtual interface idiom
- [ ] CRTP (Curiously Recurring Template Pattern)

### 4.2 Design patterns (C++-specific angle)
- [x] Singleton — see [`singleton.md`](singleton.md)
- [ ] Factory / Abstract Factory
- [ ] Strategy, Observer, Command
- [ ] RAII wrappers (Scope Guard, unique resource handles)
- [ ] Pimpl idiom
- [ ] When **not** to use Singleton (Dependency Injection)

### 4.3 Architecture
- [ ] SOLID principles in C++ terms
- [ ] Header-only vs compiled libraries
- [ ] API design: value types at boundaries, minimize headers
- [ ] Testing seams: interfaces, dependency injection, fakes

**Exercise:** Build a tiny plugin-style system using an abstract `Logger` interface with console and file implementations.

**Resources:** *Design Patterns* (GoF) — selective chapters; *Embracing Modern C++ Safely* (Lakos et al.)

---

## Phase 5 — STL & Generic Programming

**Goal:** Use the standard library fluently and write reusable generic code.

### 5.1 Containers & algorithms
- [ ] `vector`, `deque`, `list`, `map`/`unordered_map`, `set`/`unordered_set`
- [ ] Iterator categories, `begin`/`end`, reverse iterators
- [ ] `<algorithm>`: `sort`, `find`, `transform`, `accumulate`, `ranges::`
- [ ] Complexity guarantees (know Big-O of common operations)

### 5.2 Templates
- [ ] Function & class templates
- [ ] Template argument deduction, CTAD
- [ ] Non-type template parameters
- [ ] Variadic templates, `sizeof...`, fold expressions
- [ ] SFINAE vs Concepts (prefer Concepts in new code)
- [ ] Template specialization (full & partial)

### 5.3 Advanced STL
- [ ] Custom allocators / `std::pmr`
- [ ] `std::span`, `std::array`
- [ ] Chrono (`std::chrono`)
- [ ] Random (`<random>`)

**Exercise:** Implement a generic `cache` with LRU eviction using `unordered_map` + `list`, constrained with C++20 concepts.

**Resources:** *The C++ Standard Library* (Josuttis); *C++ Templates: The Complete Guide* (Vandevoorde et al.)

---

## Phase 6 — Concurrency & Parallelism

**Goal:** Write correct multi-threaded code; know what makes it wrong.

- [ ] `std::thread`, `join` vs `detach`
- [ ] `std::mutex`, `lock_guard`, `unique_lock`, `scoped_lock`
- [ ] `std::condition_variable`
- [ ] `std::atomic`, memory orders (start with `seq_cst`, then learn relaxed/acquire/release)
- [ ] `std::async`, `std::future`, `std::promise`
- [ ] Thread-safe queues and the producer–consumer pattern
- [ ] Data races, deadlocks, lock ordering
- [ ] `std::jthread`, `std::stop_token` (C++20)
- [ ] Parallel algorithms (`std::execution::par`)
- [ ] Coroutines for async I/O (optional deep dive)

**Exercise:** Thread-safe bounded queue + 2 producers / 2 consumers with clean shutdown.

**Resources:** *C++ Concurrency in Action* (Williams); CppCon concurrency talks

---

## Phase 7 — Systems & Low-Level C++

**Goal:** Understand what the machine and OS actually do with your code.

- [ ] Object representation: layout, padding, alignment (`alignas`)
- [ ] ABI basics: name mangling, calling conventions (overview)
- [ ] `volatile` vs `atomic` (know `volatile` is not for threading)
- [ ] Bit manipulation, `std::bit_cast`
- [ ] Placement new, custom memory pools
- [ ] Signals, `errno`, POSIX basics (as needed)
- [ ] Networking with Boost.Asio or POSIX sockets
- [ ] Embedded constraints: no heap, deterministic destructors

**Exercise:** Serialize a struct to bytes with explicit endianness and alignment checks using `static_assert`.

**Resources:** *Computer Systems: A Programmer's Perspective* (Bryant & O'Hallaron); [Compiler Explorer](https://godbolt.org/)

---

## Phase 8 — Tooling, Build & Quality

**Goal:** Work like a professional on real codebases.

- [ ] CMake: targets, `INTERFACE` libraries, `FetchContent`, install/export
- [ ] Package managers: vcpkg or Conan
- [ ] Static analysis: `clang-tidy`, `cppcheck`
- [ ] Formatting: `clang-format`
- [ ] Testing: Google Test / Catch2
- [ ] Benchmarking: Google Benchmark
- [ ] CI: GitHub Actions (build + test matrix)
- [ ] Code coverage (gcov/lcov)
- [ ] Documentation: Doxygen

**Exercise:** Add CMake + Catch2 tests + clang-tidy to one of your earlier exercises; run in CI.

**Resources:** [LLVM coding standards](https://llvm.org/docs/CodingStandards.html); [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html)

---

## Phase 9 — Expert Topics (Ongoing)

**Goal:** Depth that separates experts from advanced users.

### 9.1 Language depth
- [ ] Read the standard for topics you use often (start with `[class]`, `[except]`, `[thread]`)
- [ ] Exception safety guarantees: basic, strong, noexcept
- [ ] Expression templates, CRTP libraries (Eigen-style)
- [ ] Type erasure (`std::function`, custom small-buffer type erasure)
- [ ] Metaprogramming: `constexpr` computation, `std::tuple` algorithms

### 9.2 Performance engineering
- [ ] CPU caches, false sharing, branch prediction
- [ ] Profile before optimizing (perf, VTune, Instruments)
- [ ] SIMD intrinsics (AVX2/NEON) when justified
- [ ] Zero-copy designs, memory pools, arena allocators
- [ ] Link-time optimization (LTO), PGO

### 9.3 Domain expertise (pick 1–2)
- [ ] Game engines / real-time graphics (OpenGL/Vulkan, ECS)
- [ ] High-frequency / low-latency systems
- [ ] Compilers & language tooling (Clang, LLVM)
- [ ] Distributed systems (gRPC, serialization)
- [ ] Scientific / numerical computing

### 9.4 Community & craft
- [ ] Read high-quality open source: LLVM, Abseil, fmt, eastl
- [ ] Contribute a small PR to an OSS C++ project
- [ ] Watch 2–3 CppCon talks per month
- [ ] Write technical posts explaining one topic deeply

**Capstone project ideas (pick one, build over 4–8 weeks):**
1. Memory-safe string builder with small-string optimization
2. Thread pool with work stealing
3. Header-only JSON or INI parser with tests and benchmarks
4. Mini interpreter or bytecode VM
5. HTTP server using C++20 coroutines + Asio

---

## Weekly Study Template

Use this rhythm for each topic:

| Day | Activity | Time |
|-----|----------|------|
| Mon | Read one section of a book / cppreference | 1–2 h |
| Tue | Small isolated exercise | 1–2 h |
| Wed | Read + notes (add a `.md` to this repo) | 1–2 h |
| Thu | Extend exercise or refactor with modern C++ | 1–2 h |
| Fri | Review: explain the topic out loud or in writing | 30 min |
| Sat | Optional: CppCon talk or open-source reading | 1–2 h |
| Sun | Rest or catch-up | — |

---

## Recommended Reading (in order)

1. *A Tour of C++* — Bjarne Stroustrup (orientation)
2. *Effective Modern C++* — Scott Meyers (C++11/14 idioms)
3. *A Tour of C++*, 3rd ed. / *C++20* coverage — or *C++20 - The Complete Guide* (Kremlin)
4. *C++ Concurrency in Action*, 2nd ed. — Anthony Williams
5. *Embracing Modern C++ Safely* — Lakos, Romeo, Khlebnikov, Meredith
6. *C++ Templates: The Complete Guide*, 2nd ed. — Vandevoorde, Josuttis, et al.
7. *The C++ Programming Language* — Stroustrup (reference, not cover-to-cover)

---

## Progress Tracker

Copy this to a personal branch or `PROGRESS.md` and update weekly.

```
Started: ____-__-__
Current phase: __
Hours this week: __
Topics completed this month: __
Capstone: __ (not started / in progress / done)
```

---

## Repo Structure (suggested)

```
nice-to-meet-cpp/
├── README.md              ← this plan
├── singleton.md             ← example note (Phase 4)
├── notes/                   ← your topic write-ups
├── exercises/
│   ├── phase-01-foundations/
│   ├── phase-02-modern-cpp/
│   └── ...
├── capstone/                ← final project
└── CMakeLists.txt           ← add when you start Phase 0
```

---

## What "Expert" Means

You are approaching **expert** when you can:

- Choose between two correct designs and justify the trade-off (performance, safety, API stability)
- Debug UB and concurrency bugs using sanitizer output and assembly intuition
- Read unfamiliar template code without paralysis
- Review others' C++ and give actionable, standards-grounded feedback
- Contribute meaningfully to a production C++ codebase within days

Expertise is not memorizing every standard paragraph — it is **deep judgment** built from years of reading, writing, breaking, and fixing C++.

Good luck. Start with Phase 0 this week.
