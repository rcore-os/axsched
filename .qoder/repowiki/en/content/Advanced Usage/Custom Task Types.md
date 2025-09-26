
# Custom Task Types

<cite>
**Referenced Files in This Document**   
- [lib.rs](file://src/lib.rs)
- [fifo.rs](file://src/fifo.rs)
- [round_robin.rs](file://src/round_robin.rs)
- [cfs.rs](file://src/cfs.rs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Core Components](#core-components)
3. [Architecture Overview](#architecture-overview)
4. [Detailed Component Analysis](#detailed-component-analysis)
5. [Dependency Analysis](#dependency-analysis)
6. [Performance Considerations](#performance-considerations)
7. [Troubleshooting Guide](#troubleshooting-guide)
8. [Conclusion](#conclusion)

## Introduction
The `axsched` library provides a flexible and extensible framework for implementing custom task types across different scheduling algorithms. By leveraging generic wrappers such as `FifoTask`, `RRTask`, and `CFSTask`, users can embed any user-defined type `T` while preserving essential scheduling metadata. This document details how to define rich task structures, implement necessary traits, integrate with schedulers via `add_task()`, and utilize deref coercion for seamless access to inner data. It also covers advanced patterns including zero-cost abstractions, alignment considerations, and concurrency safety.

## Core Components

The core abstraction in `axsched` is the `BaseScheduler` trait, which defines a uniform interface for all scheduler implementations. Each scheduler wraps tasks using a dedicated task wrapper—`FifoTask<T>`, `RRTask<T, const MAX_TIME_SLICE: usize>`, or `CFSTask<T>`—that encapsulates both the user-defined task data and scheduler-specific metadata. These wrappers enable transparent integration of arbitrary types into the scheduling system while maintaining performance and type safety.

Key features include:
- Generic embedding of user-defined types
- Deref coercion for direct field/method access
- Const generics for compile-time configuration (e.g., time slice size)
- Atomic metadata for thread-safe operation
- Scheduler-specific behavior through trait implementation

**Section sources**
- [lib.rs](file://src/lib.rs#L1-L61)
- [fifo.rs](file://src/fifo.rs#L6-L10)
- [round_robin.rs](file://src/round_robin.rs#L9-L15)
- [cfs.rs](file://src/cfs.rs#L7-L15)

## Architecture Overview

```mermaid
graph TD
subgraph "User Code"
UserStruct["User-defined struct T"]
end
subgraph "Task Wrappers"
FifoWrapper["FifoTask<T>"]
RRWrapper["RRTask<T, MAX_TIME_SLICE>"]
CFSWrapper["CFSTask<T>"]
end
subgraph "Schedulers"
FifoScheduler["FifoScheduler<T>"]
RRScheduler["RRScheduler<T, MAX_TIME_SLICE>"]
CFScheduler["CFScheduler<T>"]
end
UserStruct --> FifoWrapper
UserStruct --> RRWrapper
UserStruct --> CFSWrapper
FifoWrapper --> FifoScheduler
RRWrapper --> RRScheduler
CFSWrapper --> CFScheduler
BaseScheduler["BaseScheduler Trait"] --> FifoScheduler
BaseScheduler --> RRScheduler
BaseScheduler --> CFScheduler
style UserStruct fill:#f9f,stroke:#333
style FifoWrapper fill:#bbf,stroke:#333
style RRWrapper fill:#bbf,stroke:#333
style CFSWrapper fill:#bbf,stroke:#333
style FifoScheduler fill:#dfd,stroke:#333
style RRScheduler fill:#dfd,stroke:#333
style CFScheduler fill:#dfd,stroke:#333
style BaseScheduler fill:#ffd,stroke:#333
```

**Diagram sources**
- [lib.rs](file://src/lib.rs#L1-L61)
- [fifo.rs](file://src/fifo.rs#L10)
- [round_robin.rs](file://src/round_robin.rs#L9)
- [cfs.rs](file://src/cfs.rs#L7)

## Detailed Component Analysis

### Defining Custom Task Structures

To create a custom task type, define a struct containing application-specific fields such as timestamps, resource handles, or execution counters. The struct must implement essential traits like `Clone` and `Debug` to support ownership transfer and introspection.

For example:

```rust
#[derive(Debug, Clone)]
struct MyTask {
    id: u64,
    created_at: std::time::Instant,
    resources: Vec<ResourceHandle>,
}
```

This struct can then be wrapped within any of the provided task containers without modification.

**Section sources**
- [fifo.rs](file://src/fifo.rs#L10)
- [round_robin.rs](file://src/round_robin.rs#L9)
- [cfs.rs](file://src/cfs.rs#L7)

### Implementing Deref Coercion

All task wrappers implement `Deref<Target = T>`, enabling transparent access to the inner user-defined type. This allows calling methods and accessing fields directly on the wrapped task instance.

For instance, if `task: Arc<RRTask<MyTask>>`, then `task.id` resolves to `task.inner.id` automatically due to deref coercion.

This pattern eliminates boilerplate while ensuring zero-cost abstraction.

```mermaid
classDiagram
class RRTask {
-inner : T
-time_slice : AtomicIsize
+deref() -> &T
}
class CFSTask {
-inner : T
-init_vruntime : AtomicIsize
-delta : AtomicIsize
-nice : AtomicIsize
-id : AtomicIsize
+deref() -> &T
}
class FifoTask {
-data : T
}
RRTask --> "wraps" MyTask : contains
CFSTask --> "wraps" MyTask : contains
FifoTask --> "wraps" MyTask : contains
click RRTask href "file : //src/round_robin.rs#L9-L45" "RRTask definition"
click CFSTask href "file : //src/cfs.rs#L7-L94" "CFSTask definition"
click FifoTask href "file : //src/fifo.rs#L10" "FifoTask definition"
```

**Diagram sources**
- [round_robin.rs](file://src/round_robin.rs#L9-L45)
- [cfs.rs](file://src/cfs.rs#L7-L94)
- [fifo.rs](file://src/fifo.rs#L10)

### Integration with Schedulers

Tasks are integrated into the scheduler via the `add_task()` method, which accepts an `Arc`-wrapped task instance. This ensures shared ownership and safe concurrent access.

Example usage:

```rust
let mut scheduler = RRScheduler::<MyTask, 10>::new();
let task = Arc::new(RRTask::new(MyTask::new()));
scheduler.add_task(task);
```

Each scheduler manages its ready queue according to its algorithm: FIFO uses a linked list, RR uses a `VecDeque`, and CFS uses a `BTreeMap` keyed by virtual runtime.

**Section sources**
- [fifo.rs](file://src/fifo.rs#L35-L45)
- [round_robin.rs](file://src/round_robin.rs#L70-L80)
- [cfs.rs](file://src/cfs.rs#L125-L140)

### Extending Task Wrappers with Monitoring Methods

While the base wrappers do not expose extension points directly, users can build higher-level abstractions that wrap the task types and provide monitoring capabilities.

For example:

```rust
struct MonitoredTask<T> {
    task: Arc<CFSTask<T>>,
    last_scheduled: Cell<Option<std::time::Instant>>,
}

impl<T> MonitoredTask<T> {
    fn record_schedule(&self) {
        self.last_scheduled.set(Some(std::time::Instant::now()));
    }
}
```

Such wrappers can be used in conjunction with custom scheduler logic or external observability systems.

**Section sources**
- [cfs.rs](file://src/cfs.rs#L7-L94)
- [lib.rs](file://src/lib.rs#L1-L61)

### Zero-Cost Abstractions Using Const Generics and Inline Functions

The `RRTask` type leverages const generics to specify the maximum time slice at compile time, eliminating runtime overhead. Additionally, critical methods like `deref()` and `reset_time_slice()` are marked `#[inline]`, allowing the compiler to optimize calls away when possible.

This design enables high-performance scheduling logic without sacrificing configurability.

```mermaid
flowchart TD
    Start["Const Generic Parameter MAX_TIME_SLICE"] --> CompileTime["Used at Compile Time"]
    CompileTime --> MemoryLayout["Determines Task Size & Alignment"]
    MemoryLayout --> Optimization["Enables Stack Allocation & Inlining"]
    Optimization --> Performance["Zero-Cost Abstraction"]

    style Start fill:#f96,stroke:#333
    style CompileTime fill:#6f9,stroke:#333
    style MemoryLayout fill:#6f9,stroke:#333
    style Optimization fill:#6f9,stroke:#333
    style Performance fill