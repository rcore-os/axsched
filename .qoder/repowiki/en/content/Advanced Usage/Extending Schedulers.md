# Extending Schedulers

<cite>
**Referenced Files in This Document**   
- [lib.rs](file://src/lib.rs)
- [cfs.rs](file://src/cfs.rs)
- [fifo.rs](file://src/fifo.rs)
- [round_robin.rs](file://src/round_robin.rs)
- [tests.rs](file://src/tests.rs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Core Architecture and BaseScheduler Trait](#core-architecture-and-basescheduler-trait)
3. [Implementing a Custom Scheduler](#implementing-a-custom-scheduler)
4. [Task Type Design and Implementation](#task-type-design-and-implementation)
5. [Required Method Implementations](#required-method-implementations)
6. [Thread Safety and Atomic Updates](#thread-safety-and-atomic-updates)
7. [Testing Framework Integration](#testing-framework-integration)
8. [Advanced Scheduler Features](#advanced-scheduler-features)
9. [Performance Considerations](#performance-considerations)
10. [Publishing as Separate Crates](#publishing-as-separate-crates)

## Introduction

This document provides comprehensive guidance on extending the axsched library with new scheduler implementations. The axsched crate offers a unified interface for various scheduling algorithms, currently including FIFO, Round-Robin, and Completely Fair Scheduler (CFS). Developers can create custom schedulers by implementing the `BaseScheduler` trait, enabling integration of novel scheduling algorithms while maintaining compatibility with the existing ecosystem.

The extension process involves defining a new scheduler struct, creating an associated task wrapper type, and implementing the required methods from the `BaseScheduler` trait. This document walks through each step of the implementation process, using existing schedulers as reference examples, and provides best practices for ensuring thread safety, proper error handling, and performance optimization.

## Core Architecture and BaseScheduler Trait

The axsched library is built around the `BaseScheduler` trait, which defines a standardized interface for all scheduler implementations. This trait abstraction allows different scheduling algorithms to be used interchangeably while providing a consistent API for task management operations.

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
class CFScheduler {
-ready_queue : BTreeMap<(isize, isize), Arc<CFSTask<T>>>
-min_vruntime : Option<AtomicIsize>
-id_pool : AtomicIsize
}
class FifoScheduler {
-ready_queue : List<Arc<FifoTask<T>>>
}
class RRScheduler {
-ready_queue : VecDeque<Arc<RRTask<T, MAX_TIME_SLICE>>>
}
class CFSTask {
-inner : T
-init_vruntime : AtomicIsize
-delta : AtomicIsize
-nice : AtomicIsize
-id : AtomicIsize
}
class FifoTask {
-inner : T
}
class RRTask {
-inner : T
-time_slice : AtomicIsize
}
BaseScheduler <|-- CFScheduler
BaseScheduler <|-- FifoScheduler
BaseScheduler <|-- RRScheduler
CFSTask --> CFScheduler : "scheduled item"
FifoTask --> FifoScheduler : "scheduled item"
RRTask --> RRScheduler : "scheduled item"
```

**Diagram sources**
- [lib.rs](file://src/lib.rs#L15-L60)
- [cfs.rs](file://src/cfs.rs#L1-L200)
- [fifo.rs](file://src/fifo.rs#L1-L75)
- [round_robin.rs](file://src/round_robin.rs#L1-L120)

**Section sources**
- [lib.rs](file://src/lib.rs#L15-L60)

## Implementing a Custom Scheduler

To create a new scheduler implementation, define a struct that will manage the scheduling algorithm's state and implement the `BaseScheduler` trait. The struct should contain data structures appropriate for the specific scheduling algorithm, such as queues, priority heaps, or time-based counters.

For example, a multilevel feedback queue scheduler would require multiple ready queues organized by priority levels, while a priority-based scheduler might use a binary heap or B-tree to maintain task ordering. The choice of data structure directly impacts the scheduler's performance characteristics and complexity.

When designing a new scheduler, consider reusing components from existing implementations where appropriate. The CFS implementation demonstrates how to use `BTreeMap` for O(log n) insertion and removal operations, while the FIFO scheduler shows the use of a linked list for constant-time enqueue and dequeue operations.

**Section sources**
- [cfs.rs](file://src/cfs.rs#L1-L200)
- [fifo.rs](file://src/fifo.rs#L1-L75)
- [round_robin.rs](file://src/round_robin.rs#L1-L120)

## Task Type Design and Implementation

Each scheduler requires a corresponding task wrapper type that implements the necessary functionality for the scheduling algorithm. This wrapper typically contains the original task data plus additional fields needed for scheduling decisions, such as priority values, time slices, or virtual runtime counters.

The task wrapper should encapsulate all scheduler-specific state while providing access to the underlying task data through methods like `inner()` or via Deref implementation. It should also handle atomic updates to its internal state to ensure thread safety in concurrent environments.

For instance, the `CFSTask` struct wraps the inner task with atomic fields for virtual runtime calculation, while `RRTask` includes a time slice counter that is decremented on each timer tick. These wrappers enable the scheduler to make informed decisions without modifying the original task structure.

```mermaid
classDiagram
class TaskWrapper {
<<abstract>>
-inner : T
}
class CFSTask {
-init_vruntime : AtomicIsize
-delta : AtomicIsize
-nice : AtomicIsize
-id : AtomicIsize
+get_vruntime() isize
+set_vruntime(v : isize)
+set_priority(nice : isize)
+task_tick()
}
class FifoTask {
+no additional fields
}
class RRTask {
-time_slice : AtomicIsize
+time_slice() isize
+reset_time_slice()
}
TaskWrapper <|-- CFSTask
TaskWrapper <|-- FifoTask
TaskWrapper <|-- RRTask
CFSTask ..> "wraps" T
FifoTask ..> "wraps" T
RRTask ..> "wraps" T
```

**Diagram sources**
- [cfs.rs](file://src/cfs.rs#L10-L50)
- [fifo.rs](file://src/fifo.rs#L10-L20)
- [round_robin.rs](file://src/round_robin.rs#L10-L30)

**Section sources**
- [cfs.rs](file://src/cfs.rs#L10-L100)
- [fifo.rs](file://src/fifo.rs#L10-L25)
- [round_robin.rs](file://src/round_robin.rs#L10-L40)

## Required Method Implementations

### init()

The `init()` method initializes the scheduler's internal state. While some schedulers may not require explicit initialization (as seen in the provided implementations), this method provides a hook for setting up initial conditions, allocating resources, or configuring parameters.

### add_task()

The `add_task()` method inserts a new task into the scheduler's ready queue. The implementation must ensure proper ordering according to the scheduling algorithm's rules. For example, the CFS scheduler places tasks in a B-tree ordered by virtual runtime, while the FIFO scheduler appends tasks to the end of a linked list.

### remove_task()

The `remove_task()` method safely removes a specified task from the scheduler. This operation requires careful handling to maintain data structure integrity and return ownership of the removed task. The method uses unsafe code in the FIFO implementation due to direct manipulation of the linked list node pointers.

### pick_next_task()

The `pick_next_task()` method selects and removes the next task to execute from the ready queue. This is the core decision-making function of any scheduler, determining which task receives CPU time based on the algorithm's criteria.

### put_prev_task()

The `put_prev_task()` method returns a previously running task to the ready queue. The `preempt` parameter indicates whether the task was interrupted by a higher-priority task, allowing the scheduler to apply different placement strategies (e.g., front vs. back of queue).

### task_tick()

The `task_tick()` method advances the scheduler's state at each timer interrupt. It returns `true` if rescheduling is required, indicating that the current task should yield to another. This method enables time-based scheduling decisions and quantum management.

### set_priority()

The `set_priority()` method allows dynamic adjustment of a task's priority. The return value indicates success or failure, enabling callers to handle invalid priority values appropriately.

```mermaid
sequenceDiagram
    participant Application
    participant Scheduler
    participant Task
    
    Application->>Scheduler: add