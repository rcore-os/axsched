# Introduction

<cite>
**Referenced Files in This Document**   
- [Cargo.toml](file://Cargo.toml)
- [README.md](file://README.md)
- [src/lib.rs](file://src/lib.rs)
- [src/fifo.rs](file://src/fifo.rs)
- [src/round_robin.rs](file://src/round_robin.rs)
- [src/cfs.rs](file://src/cfs.rs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Core Architecture and Design Principles](#core-architecture-and-design-principles)
3. [Scheduler Algorithms Overview](#scheduler-algorithms-overview)
4. [Usage Examples and Patterns](#usage-examples-and-patterns)
5. [Project Metadata and Dependencies](#project-metadata-and-dependencies)

## Core Architecture and Design Principles

The axsched library is designed as a modular task scheduling framework for Rust-based operating systems and concurrent applications. At its architectural core lies the `BaseScheduler` trait, which provides a unified interface for multiple scheduling algorithms. This design enables developers to interchange different schedulers while maintaining consistent API usage patterns.

Key design principles implemented in axsched include:
- **Zero-cost abstractions**: The trait-based architecture ensures that scheduler implementations incur no runtime overhead beyond what is necessary for their specific algorithm.
- **Genericity over task types**: All schedulers are generic over the task type (`T`), allowing integration with various task structures without requiring modifications to the scheduler itself.
- **Algorithm interchangeability**: By conforming to the same trait interface, different scheduling algorithms can be swapped with minimal code changes, facilitating experimentation and optimization.

The `BaseScheduler` trait defines essential operations including task management (`add_task`, `remove_task`), scheduling decisions (`pick_next_task`, `put_prev_task`), time-based processing (`task_tick`), and priority manipulation (`set_priority`). This comprehensive interface supports both cooperative and preemptive scheduling models.

**Section sources**
- [src/lib.rs](file://src/lib.rs#L20-L60)

## Scheduler Algorithms Overview

axsched currently implements three distinct scheduling algorithms, each suited to different use cases in operating systems and concurrent applications:

### FIFO Scheduler
The `FifoScheduler` implements a First-In-First-Out cooperative scheduling model. Tasks are added to the end of a linked list-based ready queue and executed in arrival order. As a cooperative scheduler, it does not perform preemption on timer ticks. This simple algorithm is ideal for real-time systems with predictable workloads or embedded environments where determinism is prioritized over fairness.

### Round-Robin Scheduler
The `RRScheduler` provides preemptive round-robin scheduling with configurable time slices. Each task is assigned a time quantum that decrements on each timer tick. When the quantum reaches zero, the task is preempted and rescheduled at the back of the queue (or front if partially executed). Implemented using `VecDeque`, this scheduler balances fairness and responsiveness, making it suitable for general-purpose operating system kernels and interactive applications.

### Completely Fair Scheduler
The `CFScheduler` implements a sophisticated fair scheduling algorithm inspired by Linux's CFS. It uses a red-black tree (via `BTreeMap`) to track tasks based on virtual runtime (vruntime), ensuring that CPU time is distributed fairly among tasks. The scheduler accounts for task priorities through "nice" values and adjusts vruntime accordingly. This advanced algorithm is appropriate for complex runtime environments requiring sophisticated fairness guarantees and dynamic priority adjustment.

```mermaid
classDiagram
class BaseScheduler {
<<trait>>
+init()
+add_task(task)
+remove_task(task)
+pick_next_task()
+put_prev_task(prev, preempt)
+task_tick(current)
+set_priority(task, prio)
}
class FifoScheduler {
-ready_queue : List<Arc<FifoTask<T>>>
+new()
+scheduler_name()
}
class RRScheduler {
-ready_queue : VecDeque<Arc<RRTask<T, MAX_TIME_SLICE>>>
+new()
+scheduler_name()
}
class CFScheduler {
-ready_queue : BTreeMap<(isize, isize), Arc<CFSTask<T>>>
-min_vruntime : Option<AtomicIsize>
-id_pool : AtomicIsize
+new()
+scheduler_name()
}
BaseScheduler <|-- FifoScheduler
BaseScheduler <|-- RRScheduler
BaseScheduler <|-- CFScheduler
```

**Diagram sources**
- [src/lib.rs](file://src/lib.rs#L20-L60)
- [src/fifo.rs](file://src/fifo.rs#L22-L74)
- [src/round_robin.rs](file://src/round_robin.rs#L57-L119)
- [src/cfs.rs](file://src/cfs.rs#L102-L199)

**Section sources**
- [src/fifo.rs](file://src/fifo.rs#L1-L74)
- [src/round_robin.rs](file://src/round_robin.rs#L1-L119)
- [src/cfs.rs](file://src/cfs.rs#L1-L199)

## Usage Examples and Patterns

The axsched library follows a consistent usage pattern across all scheduler implementations. Developers typically follow these steps:

1. Create a scheduler instance using the `new()` constructor
2. Initialize the scheduler with `init()`
3. Wrap application tasks in scheduler-specific task wrappers (`FifoTask`, `RRTask`, `CFSTask`)
4. Add tasks to the scheduler using `add_task()`
5. Use `pick_next_task()` to select the next runnable task
6. Return completed or preempted tasks via `put_prev_task()`

The example from README.md demonstrates basic FIFO scheduling with integer tasks. All schedulers require tasks to be wrapped in `Arc` for shared ownership, enabling safe concurrent access. The `task_tick()` method should be called periodically (typically from a timer interrupt handler) to advance scheduler state, particularly important for preemptive schedulers like Round-Robin and CFS.

```mermaid
sequenceDiagram
participant Application
participant Scheduler
participant Task
Application->>Scheduler : new()
Application->>Scheduler : init()
loop For each task
Application->>Task : new(data)
Application->>Scheduler : add_task(Arc : : new(task))
end
loop Scheduling loop
Scheduler->>Scheduler : pick_next_task()
Scheduler-->>Application : Next task
Application->>Scheduler : task_tick(current)
Application->>Scheduler : put_prev_task(prev, preempt)
end
```

**Diagram sources**
- [README.md](file://README.md#L40-L80)
- [src/lib.rs](file://src/lib.rs#L20-L60)

**Section sources**
- [README.md](file://README.md#L40-L80)
- [src/lib.rs](file://src/lib.rs#L20-L60)

## Project Metadata and Dependencies

The axsched crate is published under version 0.3.1 with Rust edition 2021 compatibility. It carries a permissive multi-license offering (GPL-3.0-or-later OR Apache-2.0 OR MulanPSL-2.0), making it suitable for both open-source and proprietary projects. The library is specifically designed for `no_std` environments, making it ideal for operating system kernels and embedded systems.

The only external dependency is `linked_list_r4l` version 0.2, which provides the intrusive linked list implementation used by the FIFO scheduler. Other schedulers rely solely on standard Rust collections (`VecDeque` for Round-Robin, `BTreeMap` for CFS). The crate exposes three public modules through re-exports in lib.rs: `FifoScheduler`/`FifoTask`, `RRScheduler`/`RRTask`, and `CFScheduler`/`CFSTask`, providing a clean API surface for consumers.

The project maintains comprehensive documentation hosted on docs.rs and includes benchmarking tests that measure task yield and removal performance across all scheduler types, ensuring predictable performance characteristics for systems programming use cases.

**Section sources**
- [Cargo.toml](file://Cargo.toml#L1-L17)
- [src/lib.rs](file://src/lib.rs#L1-L10)
- [src/tests.rs](file://src/tests.rs#L1-L83)