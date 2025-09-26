
# Task Wrapper Structs

<cite>
**Referenced Files in This Document**
- [cfs.rs](file://src/cfs.rs)
- [fifo.rs](file://src/fifo.rs)
- [round_robin.rs](file://src/round_robin.rs)
- [lib.rs](file://src/lib.rs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Core Task Wrappers Overview](#core-task-wrappers-overview)
3. [FifoTask: FIFO Scheduling Wrapper](#fifotask-fifo-scheduling-wrapper)
4. [RRTask: Round-Robin Scheduling Wrapper](#rrtask-round-robin-scheduling-wrapper)
5. [CFSTask: Completely Fair Scheduling Wrapper](#cfstask-completely-fair-scheduling-wrapper)
6. [Deref and DerefMut Implementation Strategy](#deref-and-derefmute-implementation-strategy)
7. [Construction and Initialization Patterns](#construction-and-initialization-patterns)
8. [Lifetime, Send/Sync Bounds, and Concurrency Safety](#lifetime-send-sync-bounds-and-concurrency-safety)
9. [Usage Examples with Different Scheduler Types](#usage-examples-with-different-scheduler-types)
10. [Zero-Cost Abstraction and Performance Implications](#zero-cost-abstraction-and-performance-implications)

## Introduction
This document provides comprehensive API documentation for the three primary task wrapper structs in the `axsched` scheduling framework: `FifoTask`, `RRTask`, and `CFSTask`. These wrappers enable scheduler-specific metadata to be attached to generic task types while preserving transparent access to the inner task data through smart pointer traits. The design emphasizes zero-cost abstractions, safe concurrency, and composability across different scheduling algorithms.

**Section sources**
- [lib.rs](file://src/lib.rs#L0-L61)

## Core Task Wrappers Overview
The `axsched` library defines three distinct task wrapper structs, each tailored to a specific scheduling algorithm:
- `FifoTask<T>`: Minimal wrapper for cooperative FIFO scheduling
- `RRTask<T, S>`: Adds time-slice tracking for preemptive round-robin scheduling
- `CFSTask<T>`: Implements virtual runtime and priority-based scheduling for CFS

All wrappers implement `Deref<Target = T>`, enabling transparent field/method access to the wrapped task. They are designed to work within an `Arc` context, ensuring thread-safe shared ownership across scheduler operations.

```mermaid
classDiagram
class FifoTask {
+inner : T
}
class RRTask {
+inner : T
+time_slice : AtomicIsize
+new(inner : T) : Self
+time_slice() : isize
+reset_time_slice()
+inner() : &T
}
class CFSTask {
+inner : T
+init_vruntime : AtomicIsize
+delta : AtomicIsize
+nice : AtomicIsize
+id : AtomicIsize
+new(inner : T) : Self
+get_vruntime() : isize
+set_vruntime(v : isize)
+set_priority(nice : isize)
+inner() : &T
}
FifoTask --> BaseScheduler : "used by"
RRTask --> BaseScheduler : "used by"
CFSTask --> BaseScheduler : "used by"
```

**Diagram sources**
- [fifo.rs](file://src/fifo.rs#L0-L74)
- [round_robin.rs](file://src/round_robin.rs#L0-L119)
- [cfs.rs](file://src/cfs.rs#L0-L199)

**Section sources**
- [fifo.rs](file://src/fifo.rs#L0-L74)
- [round_robin.rs](file://src/round_robin.rs#L0-L119)
- [cfs.rs](file://src/cfs.rs#L0-L199)

## FifoTask: FIFO Scheduling Wrapper

`FifoTask<T>` is a minimal task wrapper used by the `FifoScheduler`. It wraps any type `T` and adds no additional scheduling metadata beyond what is required by the linked list container (`linked_list_r4l::List`). The struct is defined using the `def_node!` macro, which automatically implements necessary traits for list integration.

Despite its simplicity, `FifoTask` enables full access to the inner task via `Deref`, allowing users to interact with the wrapped task as if it were unwrapped. It does not track time slices or priorities, reflecting the cooperative nature of FIFO scheduling where tasks yield voluntarily.

**Section sources**
- [fifo.rs](file://src/fifo.rs#L0-L74)

## RRTask: Round-Robin Scheduling Wrapper

`RRTask<T, const MAX_TIME_SLICE: usize>` extends the base task with preemption control through a time slice counter. Each instance contains:
- `inner`: The wrapped task data of type `T`
- `time_slice`: An `AtomicIsize` counter decremented on each timer tick

The `MAX_TIME_SLICE` const generic parameter defines the initial and reset value of the time slice. The `task_tick` method in `RRScheduler` decrements this counter, triggering rescheduling when it reaches zero. The `put_prev_task` logic places preempted tasks at the front of the queue if they still have remaining time slice.

Key methods include:
- `new(inner: T)`: Initializes the task with `MAX_TIME_SLICE` as the starting time slice
- `time_slice()`: Reads the current time slice value atomically
- `reset_time_slice()`: Restores the time slice to its maximum value
- `inner()`: Provides direct reference to the wrapped task

This design enables deterministic preemption while maintaining compatibility with arbitrary task types.

```mermaid
sequenceDiagram
participant Timer as Timer Interrupt
participant Scheduler as RRScheduler
participant Current as RRTask (current)
participant ReadyQueue as VecDeque<RRTask>
Timer->>Scheduler : task_tick(current)
Scheduler->>Current : time_slice.fetch_sub(1)
Current-->>Scheduler : old_slice
alt old_slice <= 1
Scheduler->>ReadyQueue : pick_next_task()
Scheduler->>Current : reset_time_slice()
Scheduler->>ReadyQueue : push_back(current)
else old_slice > 1
Note over Scheduler : Continue execution
end
```

**Diagram sources**
- [round_robin.rs](file://src/round_robin.rs#L0-L119)

**Section sources**
- [round_robin.rs](file://src/round_robin.rs#L0-L119)

## CFSTask: Completely Fair Scheduling Wrapper

`CFSTask<T>` implements the core mechanics of a Completely Fair Scheduler (CFS), inspired by Linux's CFS design. It tracks:
- `init_vruntime`: Base virtual runtime of the task
- `delta`: Execution time delta since last update
- `nice`: Priority level (-20 to +19), affecting weight and vruntime calculation
- `id`: Unique identifier assigned by the scheduler

Virtual runtime (`vruntime`) is calculated as:
- For nice=0: `init_vruntime + delta`
- For non-zero nice: `init_vruntime + delta * 1024 / weight`, where weight is derived from the `NICE2WEIGHT` tables

The `set_priority` method adjusts the `nice` value and resets `delta` to prevent accumulated execution time from unfairly influencing future scheduling decisions. Tasks are ordered in the `BTreeMap` by `(vruntime, taskid)` to ensure fairness and avoid starvation.

This wrapper enables fine-grained control over task prioritization while maintaining long-term fairness across all scheduled entities.

```mermaid
flowchart TD
A["New CFSTask::new(inner)"] --> B["init_vruntime=0, delta=0, nice=0"]
B --> C["add_task(task)"]
C --> D["set_vruntime(min_vruntime)"]
D --> E["Scheduler Loop"]
E --> F["task_tick(current)"]
F --> G["delta.fetch_add(1)"]
G --> H{"Should Reschedule?"}
H --> |Yes| I["pick_next_task()"]
H --> |No| J["Continue Execution"]
I --> K["put_prev_task(prev)"]
K --> L["insert (get_vruntime(), id) into ready_queue"]
L --> E
```

**Diagram sources**
- [cfs.rs](file://src/cfs.rs#L0-L199)

**Section sources**
- [cfs.rs](file://src/cfs.rs#L0-L199)

## Deref and DerefMut Implementation Strategy

Both `RRTask` and `CFSTask` implement `Deref<Target = T>`, providing transparent access to the inner task fields and methods. This enables idiomatic usage patterns such as:

```rust
let task = Arc::new(RRTask::new(MyTask { id: 42 }));
// Direct access to inner fields via Deref coercion
println!("Task ID: {}", task.id);
```

While `DerefMut` is not explicitly implemented, mutation of the inner task is possible through interior mutability patterns (e.g., `RefCell`, `Mutex`) within `T`. The atomic fields in the wrappers themselves (`time_slice`, `vruntime`, etc.) use `AtomicIsize` for lock-free updates, ensuring thread safety without requiring `DerefMut`.

This design adheres to Rust's principle of zero-cost abstractions—users write code as if working directly with `T`, while the scheduler maintains necessary metadata separately.

**Section sources**
- [round_robin.rs](file://src/round_robin.rs#L37-L42)
- [cfs.rs](file://src/cfs.rs#L92-L97)

## Construction and Initialization Patterns

All task wrappers provide `const fn new(inner: T) -> Self` constructors, enabling compile-time initialization where applicable. The construction process follows these principles:

- `FifoTask::new()` is implicit via the `def_node!` macro and requires no explicit implementation
- `RRTask::new(inner)` initializes `time_slice` to `S` (the `MAX_TIME_SLICE` const generic)
- `CFSTask::new(inner)` initializes all atomic fields to zero, including default `nice=0`

These constructors are marked `const` to allow use in static contexts, enhancing flexibility for embedded and kernel environments. After construction, tasks are typically wrapped in `Arc` before being added to a scheduler, enabling shared ownership across scheduler operations.

**Section sources**
- [round_robin.rs](file://src/round_robin.rs#L16-L22)
- [cfs.rs](file://src/cfs.rs#L32-L42)

## Lifetime, Send/Sync Bounds, and Concurrency Safety

The task wrapper structs are designed for safe concurrent access in multi-threaded or interrupt-driven environments:

- All metadata fields use atomic types (`AtomicIsize`) with appropriate memory ordering (`Release` for stores, `Acquire` for loads)
- The wrappers themselves do not impose additional lifetime constraints beyond those of `T`
- When `T: Send + Sync`, the wrapped task can be safely shared across threads via `Arc<RRTask<T, S>>` or `Arc<CFSTask<T>>`
- `FifoTask<T>` inherits safety from the `linked_list_r4l` crate, which ensures safe list manipulation under `Arc`

The use of `Arc` in the `BaseScheduler::SchedItem` associated type guarantees that task references remain valid even after removal from the scheduler, preventing dangling pointer issues.

**Section sources**
- [cfs.rs](file://src/cfs.rs#L0-L199)
- [round_robin.rs](file://src/round_robin.rs#L0-L119)
- [fifo.rs](file://src/fifo.rs#L0-L74)

## Usage Examples with Different Scheduler Types

The following example demonstrates creating and using wrapped tasks with each scheduler type:

```rust
// Using FifoTask with FifoScheduler
let mut fifo_sched = FifoScheduler::new();
let fifo_task = Arc::new(FifoTask::new(usize::new(1)));
fifo_sched.add_task(fifo_task);

// Using RRTask with