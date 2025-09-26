
# Testing and Benchmarking

<cite>
**Referenced Files in This Document**
- [tests.rs](file://src/tests.rs)
- [Cargo.toml](file://Cargo.toml)
- [lib.rs](file://src/lib.rs)
- [fifo.rs](file://src/fifo.rs)
- [round_robin.rs](file://src/round_robin.rs)
- [cfs.rs](file://src/cfs.rs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Macro-Based Test Reuse Infrastructure](#macro-based-test-reuse-infrastructure)
3. [Functional Test Coverage](#functional-test-coverage)
4. [Benchmarking Methodology](#benchmarking-methodology)
5. [Running Benchmarks with Cargo](#running-benchmarks-with-cargo)
6. [Rationale for Macro-Based Testing](#rationale-for-macro-based-testing)
7. [Extending the Test Suite for New Schedulers](#extending-the-test-suite-for-new-schedulers)
8. [Conclusion](#conclusion)

## Introduction
The axsched library implements multiple scheduler algorithms under a unified interface, requiring consistent testing and performance evaluation across all implementations. This document details the testing and benchmarking infrastructure used to ensure correctness, reliability, and high performance of the schedulers. The core mechanism is a macro-driven test generation system that enables reusable, standardized tests across different scheduler types while maintaining clarity and reducing code duplication.

## Macro-Based Test Reuse Infrastructure

The `def_test_sched` macro defined in `tests.rs` serves as the foundation of the testing framework, enabling automatic generation of test modules for each scheduler type. It accepts three parameters: a module name identifier, a scheduler type, and a corresponding task type. For each invocation, it generates a dedicated test module containing functional tests and performance benchmarks.

This macro encapsulates common test logic such as task creation, scheduling loops, and assertion patterns, ensuring uniform behavior validation across all schedulers. By abstracting test structure into a reusable macro, the framework guarantees consistency in test execution and reduces maintenance overhead when modifying test conditions or adding new assertions.

```mermaid
flowchart TD
Start["Define def_test_sched! macro"] --> Invoke1["Invoke: def_test_sched!(fifo, ... )"]
Invoke1 --> ModuleA["Generate mod fifo {}"]
Invoke1 --> TestsA["Add test_sched(), bench_yield(), bench_remove()"]
Invoke1 --> Invoke2["Invoke: def_test_sched!(rr, ... )"]
Invoke2 --> ModuleB["Generate mod rr {}"]
Invoke2 --> TestsB["Add test_sched(), bench_yield(), bench_remove()"]
Invoke2 --> Invoke3["Invoke: def_test_sched!(cfs, ... )"]
Invoke3 --> ModuleC["Generate mod cfs {}"]
Invoke3 --> TestsC["Add test_sched(), bench_yield(), bench_remove()"]
```

**Diagram sources**
- [tests.rs](file://src/tests.rs#L0-L84)

**Section sources**
- [tests.rs](file://src/tests.rs#L0-L84)

## Functional Test Coverage

Each generated test module includes a `test_sched` function that validates core scheduler operations: task addition, selection, tick handling, and removal. The test uses 11 tasks and simulates a long sequence of scheduling cycles (110 iterations), verifying that tasks are selected in the expected order based on the scheduler's algorithm.

Task addition is tested by inserting tasks into the scheduler using `add_task`. Task selection is verified via `pick_next_task`, with assertions confirming correct ordering according to the scheduler semantics. Tick processing is exercised through `task_tick`, which advances internal state—particularly important for preemptive schedulers like Round-Robin and CFS. Finally, full task drain verification ensures all tasks can be properly removed from the ready queue.

The test also confirms proper integration between `put_prev_task` and subsequent picks, simulating real-world context switches. This comprehensive coverage ensures basic correctness across all supported schedulers.

**Section sources**
- [tests.rs](file://src/tests.rs#L6-L39)
- [lib.rs](file://src/lib.rs#L20-L61)

## Benchmarking Methodology

The benchmarking suite measures two critical performance aspects: task yield speed and task removal speed. These metrics reflect real-world scheduler throughput and responsiveness under load.

### Yield Speed Benchmark
The `bench_yield` test evaluates how quickly a scheduler can cycle through tasks using `pick_next_task` followed immediately by `put_prev_task`. It runs 3 million iterations with 1 million pre-loaded tasks, measuring wall-clock time to compute average microseconds per task yield. This metric reflects the efficiency of the scheduler’s core dispatch loop.

### Removal Speed Benchmark
The `bench_remove` test assesses the cost of removing tasks from the ready queue. It creates 10,000 tasks, stores references, then removes them in reverse order using `remove_task`. The measured time yields average microseconds per removal operation. This is particularly relevant for schedulers using data structures with non-constant removal complexity (e.g., `VecDeque` in RR).

Both benchmarks output timing results directly to stdout during test execution, allowing comparison across scheduler implementations.

```mermaid
flowchart LR
subgraph Benchmarks
Yield["bench_yield: pick + put loop<br/>1M tasks, 3M iterations"]
Remove["bench_remove: remove all tasks<br/>10K tasks, reverse order"]
end
Yield --> |Measures| Dispatch["Dispatch loop overhead"]
Remove --> |Measures| Removal["Task removal cost"]
Dispatch --> |Output| Report["Prints μs/task"]
Removal --> |Output| Report
```

**Diagram sources**
- [tests.rs](file://src/tests.rs#L30-L71)

**Section sources**
- [tests.rs](file://src/tests.rs#L30-L71)

## Running Benchmarks with Cargo

Although the benchmarks are implemented as unit tests annotated with `#[test]`, they can be executed using standard Cargo commands:

```bash
cargo test --release
```

The `--release` flag is essential to obtain meaningful performance measurements, as debug builds include instrumentation that skews timing results significantly. When run, these tests will print performance metrics to the console in the format:

```
  FifoScheduler<usize>: task yield speed: 2ns/task
  FifoScheduler<usize>: task remove speed: 5ns/task
```

These outputs allow direct comparison between scheduler implementations. To isolate specific benchmarks, use filtering:

```bash
cargo test --release bench_yield
cargo test --release bench_remove
```

Note that Rust does not natively support micro-benchmarking with statistical analysis (like `cargo bench`), but this test-based approach provides sufficient insight for relative performance comparisons.

**Section sources**
- [tests.rs](file://src/tests.rs#L30-L71)

## Rationale for Macro-Based Testing

Using a macro to generate tests offers several advantages over manual duplication:

- **Consistency**: All schedulers are tested under identical conditions, eliminating discrepancies due to copy-paste errors.
- **Maintainability**: Changes to test logic (e.g., increasing iteration count) apply uniformly across all schedulers.
- **Scalability**: Adding a new scheduler requires only one line to instantiate the macro.
- **Encapsulation**: Test setup and teardown logic is centralized, improving readability.

The macro leverages Rust’s type system to ensure type safety at compile time, accepting only valid scheduler-task pairs that implement the required traits. This design aligns with Rust’s philosophy of zero-cost abstractions, where compile-time code generation eliminates runtime overhead while enhancing developer productivity.

**Section sources**
- [tests.rs](file://src/tests.rs#L0-L8