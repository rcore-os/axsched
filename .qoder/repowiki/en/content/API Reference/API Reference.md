<cite>
**Referenced Files in This Document**
- [lib.rs](file://src/lib.rs)
- [fifo.rs](file://src/fifo.rs)
- [round_robin.rs](file://src/round_robin.rs)
- [cfs.rs](file://src/cfs.rs)
- [Cargo.toml](file://Cargo.toml)
- [README.md](file://README.md)
</cite>

# API Reference

## Table of Contents
1. [Introduction](#introduction)
2. [BaseScheduler Trait](#basescheduler-trait)
3. [FifoScheduler Implementation](#fifoscheduler-implementation)
4. [RRScheduler Implementation](#rrscheduler-implementation)
5. [CFScheduler Implementation](#cfscheduler-implementation)
6. [Task Wrapper Structs](#task-wrapper-structs)
7. [Examples and Usage Patterns](#examples-and-usage-patterns)
8. [Error Handling and Safety](#error-handling-and-safety)
9. [Thread Safety Considerations](#thread-safety-considerations)

## Introduction

The `axsched` library provides a unified interface for various scheduling algorithms, enabling developers to implement task scheduling with different policies while maintaining consistent API usage. The core design revolves around the `BaseScheduler` trait, which defines a common contract for all scheduler implementations. Three primary schedulers are provided: `FifoScheduler` (First-In-First-Out), `RRScheduler` (Round-Robin), and `CFScheduler` (Completely Fair Scheduler). Each scheduler wraps tasks in specialized wrapper types that provide algorithm-specific metadata while allowing access to the underlying task data through dereferencing.

This documentation serves as a complete technical reference for integrating and using the `axsched` library, detailing method signatures, behavioral contracts, construction patterns, and usage examples.

## BaseScheduler Trait

The `BaseScheduler` trait defines the fundamental interface that all scheduler implementations must adhere to. It establishes a uniform API for task management across different scheduling algorithms, enabling polymorphic usage of schedulers.

```mermaid
classDiagram
class BaseScheduler {
<<trait>>
+type SchedItem
+init()
+add_task(task : Self : : SchedItem)
+remove_task(task : &Self : : SchedItem) Option<Self : : SchedItem>
+pick_next_task() Option<Self : : SchedItem>
+put_prev_task(prev : Self : : SchedItem, preempt : bool)
+task_tick(current : &Self : : SchedItem) bool
+set_priority(task : &Self : : SchedItem, prio : isize) bool
}
```

**Diagram sources**
- [lib.rs](file://src/lib.rs#L10-L80)

**Section sources**
- [lib.rs](file://src/lib.rs#L10-L80)

### Associated Type

- **`SchedItem`**: The type of scheduled entities, typically a wrapped task structure specific to each scheduler implementation.

### Method Signatures and Behavioral Contracts

- **`init(&mut self)`**: Initializes the scheduler state. Implementations should prepare internal data structures for operation.
  
- **`add_task(&mut self, task: Self::SchedItem)`**: Adds a task to the ready queue. The task becomes eligible for scheduling immediately upon addition.

- **`remove_task(&mut self, task: &Self::SchedItem) -> Option<Self::SchedItem>`**: Removes a specified task from the scheduler. Returns `Some(task)` if the task was found and removed, `None` otherwise. The caller must ensure the task reference is valid, as undefined behavior may occur with invalid references.

- **`pick_next_task(&mut self) -> Option<Self::SchedItem>`**: Selects and removes the next task to execute according to the scheduling policy. Returns `None` when no runnable tasks exist in the ready queue.

- **`put_prev_task(&mut self, prev: Self::SchedItem, preempt: bool)`**: Returns a previously running task to the ready queue. The `preempt` parameter indicates whether the task was forcibly interrupted, potentially affecting its placement in the queue.

- **`task_tick(&mut self, current: &Self::SchedItem) -> bool`**: Advances scheduler state on timer ticks. Returns `true` if rescheduling is required based on the current task's state and scheduling policy.

- **`set_priority(&mut self, task: &Self::SchedItem, prio: isize) -> bool`**: Modifies the priority of a task. Returns `true` on success, `false` if the priority value is invalid or the operation is unsupported.

## FifoScheduler Implementation

The `FifoScheduler` implements a simple First-In-First-Out cooperative scheduling algorithm. Tasks are processed in the order they are added, with no preemption based on time slices.

```mermaid
classDiagram
class FifoScheduler {
-ready_queue : List<Arc<FifoTask<T>>>
+new() FifoScheduler
+scheduler_name() &'static str
}
class FifoTask {
+inner : T
}
FifoScheduler --> FifoTask : "manages"
FifoTask ..> Deref : "implements"
```

**Diagram sources**
- [fifo.rs](file://src/fifo.rs#L1-L75)

**Section sources**
- [fifo.rs](file://src/fifo.rs#L1-L75)

### Constructor and Configuration

- **`const fn new() -> Self`**: Creates an empty `FifoScheduler` with an initialized ready queue. This constructor can be used in constant contexts.

- **`fn default() -> Self`**: Provides a default instance through the `Default` trait implementation, internally calling `new()`.

### Generic Parameters

- **`T`**: The type of the inner task data that will be wrapped by `FifoTask`.

### Methods

- **`scheduler_name() -> &'static str`**: Returns the string identifier "FIFO" for this scheduler type.

### Internal Structure

The scheduler uses `linked_list_r4l::List` as the underlying ready queue implementation, providing O(1) operations for task addition and removal at the ends of the queue.

## RRScheduler Implementation

The `RRScheduler` implements a preemptive Round-Robin scheduling algorithm where tasks are given fixed time slices before being preempted.

```mermaid
classDiagram
class RRScheduler {
-ready_queue : VecDeque<Arc<RRTask<T, MAX_TIME_SLICE>>>
+new() RRScheduler
+scheduler_name() &'static str
}
class RRTask {
-inner : T
-time_slice : AtomicIsize
+new(inner : T) RRTask
+inner() &T
}
RRScheduler --> RRTask : "manages"
RRTask ..> Deref : "implements"
```

**Diagram sources**
- [round_robin.rs](file://src/round_robin.rs#L1-L120)

**Section sources**
- [round_robin.rs](file://src/round_robin.rs#L1-L120)

### Constructor and Configuration

- **`const fn new() -> Self`**: Creates an empty `RRScheduler` with an initialized deque-based ready queue.

### Generic Parameters

- **`T`**: The type of the inner task data.
- **`const MAX_TIME_SLICE: usize`**: A const generic parameter defining the maximum time slice allocated to each task before preemption occurs.

### Methods

- **`scheduler_name() -> &'static str`**: Returns the string identifier "Round-robin" for this scheduler type.

### Time Slice Management

Each `RRTask` maintains an atomic time slice counter that decrements on each timer tick. When the counter reaches zero, the task is preempted and requires rescheduling. The time slice is reset when a task is re-enqueued after completion of its quantum.

### Internal Structure

The scheduler uses `VecDeque` as the ready queue implementation, which allows efficient insertion and removal at both ends but results in O(n) complexity for arbitrary task removal.

## CFScheduler Implementation

The `CFScheduler` implements a Completely Fair Scheduler algorithm that aims to distribute CPU time fairly among tasks based on their priority (nice value).

```mermaid
classDiagram
class CFScheduler {
-ready_queue : BTreeMap<(isize, isize), Arc<CFSTask<T>>>
-min_vruntime : Option<AtomicIsize>
-id_pool : AtomicIsize
+new() CFScheduler
+scheduler_name() &'static str
}
class CFSTask {
-inner : T
-init_vruntime : AtomicIsize
-delta : AtomicIsize
-nice : AtomicIsize
-id : AtomicIsize
+new(inner : T) CFSTask
+inner() &T
}
CFScheduler --> CFSTask : "manages"
CFSTask ..> Deref : "implements"
```

**Diagram sources**
- [cfs.rs](file://src/cfs.rs#L1-L200)

**Section sources**
- [cfs.rs](file://src/cfs.rs#L1-L200)

### Constructor and Configuration

- **`const fn new() -> Self`**: Creates an empty `CFScheduler` with initialized data structures for virtual runtime tracking.

### Generic Parameters

- **`T`**: The type of the inner task data.

### Methods

- **`scheduler_name() -> &'static str`**: Returns the string identifier "Completely Fair" for this scheduler type.

### Virtual Runtime System

The scheduler tracks virtual runtime (`vruntime`) for each task, which represents the weighted