<cite>
**Referenced Files in This Document**
- [lib.rs](file://src/lib.rs)
- [fifo.rs](file://src/fifo.rs)
- [round_robin.rs](file://src/round_robin.rs)
- [cfs.rs](file://src/cfs.rs)
</cite>

# Generic Programming Model

This document provides a comprehensive analysis of the generic programming model implemented in axsched, a modular scheduler framework for embedded and systems programming contexts. The design centers around type parameterization that enables flexible task scheduling across diverse application domains while maintaining performance and memory efficiency.

## Architecture Overview

The axsched library implements a trait-based architecture where all schedulers conform to a common interface through the `BaseScheduler` trait. This architectural pattern enables polymorphic behavior while preserving compile-time dispatch efficiency. The core innovation lies in the generic wrapping of arbitrary task types with scheduling metadata, allowing users to integrate custom data structures seamlessly into the scheduling system.

```mermaid
graph TB
subgraph "Core Interface"
BaseScheduler["BaseScheduler Trait"]
end
subgraph "Generic Task Wrappers"
FifoTask["FifoTask<T>"]
RRTask["RRTask<T, const MAX_TIME_SLICE: usize>"]
CFSTask["CFSTask<T>"]
end
subgraph "Scheduler Implementations"
FifoScheduler["FifoScheduler<T>"]
RRScheduler["RRScheduler<T, const S: usize>"]
CFScheduler["CFScheduler<T>"]
end
BaseScheduler --> FifoScheduler
BaseScheduler --> RRScheduler
BaseScheduler --> CFScheduler
FifoScheduler --> FifoTask
RRScheduler --> RRTask
CFScheduler --> CFSTask
```

**Diagram sources**
- [lib.rs](file://src/lib.rs#L15-L60)
- [fifo.rs](file://src/fifo.rs#L8-L74)
- [round_robin.rs](file://src/round_robin.rs#L8-L119)
- [cfs.rs](file://src/cfs.rs#L8-L199)

**Section sources**
- [lib.rs](file://src/lib.rs#L1-L60)

## Core Components

### BaseScheduler Trait

The `BaseScheduler` trait defines the fundamental operations required for any scheduling algorithm. It employs an associated type `SchedItem` to specify the type of entities being scheduled, enabling each implementation to determine its own wrapped task representation. Key methods include task addition/removal, selection of the next runnable task, handling of previously running tasks, timer tick processing, and priority modification.

The trait's design emphasizes zero-cost abstractions by relying on static dispatch through generics rather than dynamic dispatch via trait objects. This approach eliminates virtual function call overhead while maintaining interface consistency across different scheduler types.

**Section sources**
- [lib.rs](file://src/lib.rs#L15-L60)

## Detailed Component Analysis

### FIFO Scheduler Implementation

The `FifoScheduler<T>` implements a first-in-first-out scheduling policy using a linked list as the underlying ready queue structure. It wraps user-defined task types with `FifoTask<T>`, which serves primarily as a marker struct for integration with the `linked_list_r4l` crate's node management system.

Tasks are encapsulated within `Arc<FifoTask<T>>` to enable shared ownership and thread-safe reference counting, crucial for scenarios where tasks may be accessed from multiple execution contexts. The scheduler maintains O(1) complexity for enqueue and dequeue operations, making it highly efficient for cooperative scheduling workloads.

```mermaid
classDiagram
class FifoScheduler[T] {
+ready_queue : List<Arc<FifoTask[T]>>
+new() : Self
+scheduler_name() : &'static str
}
class FifoTask[T] {
-inner : T
}
class BaseScheduler {
<<trait>>
+init()
+add_task(task : SchedItem)
+remove_task(task : &SchedItem) : Option<SchedItem>
+pick_next_task() : Option<SchedItem>
+put_prev_task(prev : SchedItem, preempt : bool)
+task_tick(current : &SchedItem) : bool
+set_priority(task : &SchedItem, prio : isize) : bool
}
FifoScheduler --> BaseScheduler : "implements"
FifoScheduler --> FifoTask : "contains"
BaseScheduler <|.. FifoScheduler : "generic"
```

**Diagram sources**
- [fifo.rs](file://src/fifo.rs#L8-L74)

**Section sources**
- [fifo.rs](file://src/fifo.rs#L8-L74)

### Round-Robin Scheduler Implementation

The `RRScheduler<T, const MAX_TIME_SLICE: usize>` extends the basic FIFO concept with preemption capabilities through time slicing. Its generic parameter includes a compile-time constant `MAX_TIME_SLICE` that determines the quantum duration for each task.

The `RRTask<T, S>` wrapper enhances the inner task with an atomic time slice counter, enabling safe concurrent access from interrupt handlers or multi-core environments. Each timer tick decrements this counter, triggering preemption when it reaches zero. The use of `VecDeque` as the ready queue allows efficient front/back operations but results in O(n) complexity for arbitrary task removal.

A notable design feature is the conditional reinsertion strategy in `put_prev_task`: preempted tasks with remaining time slices are placed at the front of the queue, while exhausted tasks receive a fresh quantum and join at the back. This balances fairness with responsiveness.

```mermaid
sequenceDiagram
participant Timer as Timer Interrupt
participant Scheduler as RRScheduler
participant Current as Current Task
participant ReadyQueue as Ready Queue
Timer->>Scheduler : timer_tick()
Scheduler->>Current : decrement_time_slice()
alt Time slice expired
Scheduler->>ReadyQueue : remove(Current)
Scheduler->>ReadyQueue : add_to_back(Current with reset slice)
Scheduler->>Scheduler : require_reschedule()
else Still has time
Scheduler->>Scheduler : continue_execution()
end
```

**Diagram sources**
- [round_robin.rs](file://src/round_robin.rs#L8-L119)

**Section sources**
- [round_robin.rs](file://src/round_robin.rs#L8-L119)

### Completely Fair Scheduler Implementation

The `CFScheduler<T>` implements a sophisticated fair scheduling algorithm inspired by Linux's CFS. It uses a `BTreeMap` keyed by virtual runtime values to maintain temporal fairness among tasks. The `CFSTask<T>` wrapper incorporates comprehensive scheduling metadata including virtual runtime, nice value (priority), and unique identifiers.

Key features include:
- Dynamic weight calculation based on nice values using precomputed lookup tables
- Virtual runtime adjustment proportional to task priority
- Automatic ID allocation through an atomic pool
- Minimum virtual runtime tracking for efficient rebalancing

The scheduler achieves near-O(log n) insertion and extraction times due to the balanced tree structure, making it suitable for workloads with moderate numbers of tasks. Priority changes are supported through the `set_priority` method, which adjusts the task's weight and resets its delta runtime accordingly.

```mermaid
flowchart TD
    Start([Add Task]) --> CheckMinVRuntime{"min_vruntime exists?"}
    CheckMinVRuntime -->|No| InitializeMin["Initialize min_vruntime = 0"]
    CheckMinVRuntime -->|Yes| UseExisting["Use existing min_vruntime"]
    InitializeMin --> SetVRuntime
    UseExisting --> SetVRuntime["Set task vruntime = min_vruntime"]
    SetVRuntime --> AssignID["Assign unique task ID"]
    Assign