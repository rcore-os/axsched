
# Trait-Based Design

<cite>
**Referenced Files in This Document **   
- [lib.rs](file://src/lib.rs)
- [fifo.rs](file://src/fifo.rs)
- [round_robin.rs](file://src/round_robin.rs)
- [cfs.rs](file://src/cfs.rs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [BaseScheduler Trait Overview](#basescheduler-trait-overview)
3. [Associated Type SchedItem](#associated-type-scheditem)
4. [Scheduler Implementations](#scheduler-implementations)
5. [Method Signatures and Safety Requirements](#method-signatures-and-safety-requirements)
6. [Benefits of Trait-Based Design](#benefits-of-trait-based-design)
7. [Generic vs Dynamic Dispatch](#generic-vs-dynamic-dispatch)
8. [Testing and Extensibility](#testing-and-extensibility)
9. [Conclusion](#conclusion)

## Introduction
The axsched library demonstrates a robust trait-based design pattern in Rust, enabling multiple scheduling algorithms to coexist under a unified interface. This document explores the `BaseScheduler` trait as the foundational abstraction that facilitates polymorphic behavior across different scheduler implementations such as `FifoScheduler`, `RRScheduler`, and `CFScheduler`. The design emphasizes extensibility, type safety, and performance through Rust's powerful trait system.

**Section sources**
- [lib.rs](file://src/lib.rs#L0-L61)

## BaseScheduler Trait Overview
The `BaseScheduler` trait serves as the core abstraction for all scheduler implementations in axsched. It defines a common interface that every concrete scheduler must implement, ensuring consistency in how tasks are managed across different algorithms. This trait-based approach enables algorithm interchangeability while maintaining a uniform API surface.

The trait encapsulates essential scheduling operations including task addition, removal, selection of the next task to run, handling of previously running tasks, timer tick processing, and priority management. By abstracting these operations behind a trait, axsched provides a flexible framework where new scheduling algorithms can be added without modifying existing code.

```mermaid
classDiagram
class BaseScheduler {
<<trait>>
+type SchedItem
+init()
+add_task(task : SchedItem)
+remove_task(task : &SchedItem) Option<SchedItem>
+pick_next_task() Option<SchedItem>
+put_prev_task(prev : SchedItem, preempt : bool)
+task_tick(current : &SchedItem) bool
+set_priority(task : &SchedItem, prio : isize) bool
}
BaseScheduler <|-- FifoScheduler
BaseScheduler <|-- RRScheduler
BaseScheduler <|-- CFScheduler
```

**Diagram sources **
- [lib.rs](file://src/lib.rs#L0-L61)

**Section sources**
- [lib.rs](file://src/lib.rs#L0-L61)

## Associated Type SchedItem
The `SchedItem` associated type plays a crucial role in the trait-based design by allowing each scheduler implementation to define its own task representation. This flexibility enables different schedulers to maintain scheduler-specific metadata while adhering to the same interface.

For example:
- `FifoScheduler` uses `Arc<FifoTask<T>>` as its `SchedItem`
- `RRScheduler` uses `Arc<RRTask<T, MAX_TIME_SLICE>>` 
- `CFScheduler` uses `Arc<CFSTask<T>>`

This design pattern allows the trait methods to operate generically on the scheduler's specific task type, providing type safety at compile time while avoiding the overhead of dynamic dispatch when using generics. The associated type mechanism ensures that each scheduler maintains its own task structure with appropriate metadata for its scheduling algorithm.

**Section sources**
- [lib.rs](file://src/lib.rs#L0-L61)
- [fifo.rs](file://src/fifo.rs#L0-L74)
- [round_robin.rs](file://src/round_robin.rs#L0-L119)
- [cfs.rs](file://src/cfs.rs#L0-L199)

## Scheduler Implementations
The axsched library provides three distinct scheduler implementations that conform to the `BaseScheduler` trait, demonstrating how trait-based design enables algorithm interchangeability.

### FIFO Scheduler
The `FifoScheduler` implements a first-in-first-out scheduling algorithm using a linked list as its ready queue. Tasks are added to the end and selected from the front, following strict arrival order. As a cooperative scheduler, it does not preempt tasks on timer ticks.

### Round-Robin Scheduler
The `RRScheduler` implements preemptive round-robin scheduling with configurable time slices. Each task has a time slice counter that decrements on each timer tick. When the counter reaches zero, the task is preempted and must be rescheduled. This scheduler uses a `VecDeque` as its ready queue.

### Completely Fair Scheduler
The `CFScheduler` implements a more sophisticated fair scheduling algorithm inspired by Linux's CFS. It uses a red-black tree (via `BTreeMap`) to maintain tasks ordered by virtual runtime, ensuring fair CPU time distribution. Tasks with higher priority (lower nice values) receive proportionally more CPU time based on weight calculations.

```mermaid
graph TD
A[BaseScheduler] --> B[FifoScheduler]
A --> C[RRScheduler]
A --> D[CFScheduler]
B --> E[Linked List Ready Queue]
C --> F[Time Slice Counter]
D --> G[BTreeMap by vruntime]
D --> H[Nice-based Weighting]
style A fill:#f9f,stroke:#333
style B fill:#bbf,stroke:#333
style C fill:#bbf,stroke:#333
style D fill:#bbf,stroke:#333
```

**Diagram sources **
- [fifo.rs](file://src/fifo.rs#L0-L74)
- [round_robin.rs](file://src/round_robin.rs#L0-L119)
- [cfs.rs](file://src/cfs.rs#L0-L199)

**Section sources**
- [fifo.rs](file://src/fifo.rs#L0-L74)
- [round_robin.rs](file://src/round_robin.rs#L0-L119)
- [cfs.rs](file://src/cfs.rs#L0-L199)

## Method Signatures and Safety Requirements
The `BaseScheduler` trait defines several key methods with specific contracts and safety requirements. One notable aspect is the `remove_task` method, which carries a safety requirement due to potential undefined behavior if called with a task not present in the scheduler.

The method signature `fn remove_task(&mut self, task: &Self::SchedItem) -> Option<Self::SchedItem>` requires the caller to ensure the task exists in the scheduler, otherwise the behavior is undefined. This safety contract is implemented differently across schedulers:

- `FifoScheduler` uses `unsafe` operations on its linked list
- `RRScheduler` performs linear search in its `VecDeque`
- `CFScheduler` removes entries from its `BTreeMap` using vruntime and task ID

Other methods like `task_tick` return boolean values indicating whether rescheduling is required, allowing the scheduler to communicate state changes to the calling context. The `set_priority` method returns a boolean indicating success or failure, with different schedulers having varying support for priority adjustments.

**Section sources**
- [lib.rs](file://src/lib.rs#L0-L61)
- [fifo.rs](file://src/fifo.rs#L0-L74)
- [round_robin.rs](file://src/round_robin.rs#L0-L119)
- [cfs.rs](file://src/cfs.rs#L0-L199)

## Benefits of Trait-Based Design
The trait-based architecture in axsched provides several significant benefits:

### Extensibility
New scheduling algorithms can be added by simply implementing the `BaseScheduler` trait without modifying existing code. This open-closed principle enables library growth while maintaining backward compatibility.

### Testing
The trait interface facilitates unit testing through