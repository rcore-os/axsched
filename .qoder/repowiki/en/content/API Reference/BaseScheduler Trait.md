
# BaseScheduler Trait

<cite>
**Referenced Files in This Document**   
- [lib.rs](file://src/lib.rs)
- [cfs.rs](file://src/cfs.rs)
- [fifo.rs](file://src/fifo.rs)
- [round_robin.rs](file://src/round_robin.rs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Core Components](#core-components)
3. [Method Signatures and Semantics](#method-signatures-and-semantics)
4. [State Transitions and Scheduling Contracts](#state-transitions-and-scheduling-contracts)
5. [Thread-Safety Guarantees](#thread-safety-guarantees)
6. [Error Conditions and Edge Cases](#error-conditions-and-edge-cases)
7. [Code Examples and Usage Patterns](#code-examples-and-usage-patterns)
8. [Polymorphism and Algorithm Interchangeability](#polymorphism-and-algorithm-interchangeability)
9. [Integration with Task Wrapper Structs](#integration-with-task-wrapper-structs)

## Introduction
The `BaseScheduler` trait defines a unified interface for all scheduler implementations within the `axsched` crate. It enables consistent interaction across diverse scheduling algorithms such as FIFO, Round-Robin (RR), and Completely Fair Scheduler (CFS). This trait abstracts common operations including task addition, removal, selection, preemption handling, time-based updates, and priority management. By standardizing these behaviors, it facilitates algorithm interchangeability while ensuring predictable state transitions and thread-safe execution under appropriate conditions.

**Section sources**
- [lib.rs](file://src/lib.rs#L15-L60)

## Core Components
The core components include the `BaseScheduler` trait itself and its three primary implementations: `FifoScheduler`, `RRScheduler`, and `CFScheduler`. Each implementation wraps specific data structures—linked list, deque, or B-tree map—and associates them with corresponding task wrappers (`FifoTask`, `RRTask`, `CFSTask`) that encapsulate scheduling metadata. These schedulers share the same trait interface but differ in their internal logic for picking next tasks, managing time slices, and handling priorities.

```mermaid
classDiagram
class BaseScheduler {
<<trait>>
+type SchedItem
+init()
+add_task(task : SchedItem)
+remove_task(task : &SchedItem) -> Option<SchedItem>
+pick_next_task() -> Option<SchedItem>
+put_prev_task(prev : SchedItem, preempt : bool)
+task_tick(current : &SchedItem) -> bool
+set_priority(task : &SchedItem, prio : isize) -> bool
}
class FifoScheduler {
-ready_queue : List<Arc<FifoTask<T>>>
}
class RRScheduler {
-ready_queue : VecDeque<Arc<RRTask<T, S>>>
}
class CFScheduler {
-ready_queue : BTreeMap<(isize, isize), Arc<CFSTask<T>>>
-min_vruntime : Option<AtomicIsize>
}
BaseScheduler <|-- FifoScheduler
BaseScheduler <|-- RRScheduler
BaseScheduler <|-- CFScheduler
```

**Diagram sources**
- [lib.rs](file://src/lib.rs#L15-L60)
- [fifo.rs](file://src/fifo.rs#L20-L74)
- [round_robin.rs](file://src/round_robin.rs#L45-L119)
- [cfs.rs](file://src/cfs.rs#L85-L199)

**Section sources**
- [lib.rs](file://src/lib.rs#L15-L60)
- [fifo.rs](file://src/fifo.rs#L20-L74)
- [round_robin.rs](file://src/round_robin.rs#L45-L119)
- [cfs.rs](file://src/cfs.rs#L85-L199)

## Method Signatures and Semantics
Each method in the `BaseScheduler` trait serves a distinct role in managing task lifecycle and scheduling decisions.

### init()
Initializes internal scheduler state. Typically a no-op in current implementations, but reserved for future use where setup logic may be required.

[SPEC SYMBOL](file://src/lib.rs#L25-L27)

### add_task(task: Self::SchedItem)
Inserts a new task into the ready queue. The exact position depends on the scheduler type:
- FIFO: appended to back
- RR: appended to back
- CFS: inserted based on virtual runtime key

[SPEC SYMBOL](file://src/lib.rs#L29-L31)

### remove_task(task: &Self::SchedItem) -> Option<Self::SchedItem>
Removes a specified task from the ready queue and returns ownership if found. Caller must ensure the reference is valid; otherwise behavior is undefined due to unsafe assumptions in some implementations.

[SPEC SYMBOL](file://src/lib.rs#L33-L40)

### pick_next_task() -> Option<Self::SchedItem>
Selects and removes the next runnable task from the ready queue. Returns `None` when the queue is empty. Selection criteria vary by scheduler:
- FIFO: front element
- RR: front element
- CFS: minimum vruntime entry

[SPEC SYMBOL](file://src/lib.rs#L42-L46)

### put_prev_task(prev: Self::SchedItem, preempt: bool)
Returns a previously running task back to the ready queue. Behavior differs based on whether the task was preempted:
- FIFO: always appends to back
- RR: if preempted and time slice remains, pushes to front; otherwise resets and appends
- CFS: always appends with updated ID

[SPEC SYMBOL](file://src/lib.rs#L48-L55)

### task_tick(&current: Self::SchedItem) -> bool
Advances scheduler state at each timer tick. Returns `true` if rescheduling should occur. Implementation-specific:
- FIFO: always returns `false`
- RR: returns `true` when current task's time slice reaches zero
- CFS: returns `true` if current task’s vruntime exceeds minimum

[SPEC SYMBOL](file://src/lib.rs#L57-L60)

### set_priority(&task: Self::SchedItem, prio: isize) -> bool
Attempts to update the priority of a given task. Returns `true` on success, `false` otherwise. Only CFS supports dynamic priority changes (via nice values in [-20, 19]); FIFO and RR return `false`.

[SPEC SYMBOL](file://src/lib.rs#L62-L64)

**Section sources**
- [lib.rs](file://src/lib.rs#L25-L64)
- [cfs.rs](file://src/cfs.rs#L145-L197)
- [fifo.rs](file://src/fifo.rs#L55-L73)
- [round_robin.rs](file://src/round_robin.rs#L95-L118)

## State Transitions and Scheduling Contracts
Tasks transition between states via well-defined contracts enforced by the scheduler:

1. **Ready**: Task resides in the ready queue after being added or returned via `put_prev_task`.
2. **Running**: Task selected via `pick_next_task` becomes active.
3. **Back to Ready**: Running task returns via `put_prev_task`, re-entering the queue.
4. **Removed**: Task explicitly removed via `remove_task`, exiting the system.

Schedulers enforce ordering policies:
- FIFO ensures strict arrival order.
- RR enforces fairness through time slicing.
- CFS minimizes scheduling latency using red-black tree semantics (approximated via BTreeMap).

Rescheduling occurs only when `task_tick` returns `true`, indicating need for preemption or rebalancing.

**Section sources**
- [lib.rs](file://src/lib.rs#L15-L60)
- [cfs.rs](file://src/cfs.rs#L175-L185)
- [round_robin.rs](file://src/round_robin.rs#L108-L113)

## Thread-Safety Guarantees
All concrete scheduler types are designed to work with `Arc`-wrapped task structs, enabling safe sharing across threads. Internal synchronization relies on atomic operations:
- `CFSTask` uses `AtomicIsize` for vruntime, delta, nice, and ID fields.
- `RRTask` uses `AtomicIsize` for time slice counter.
- `FifoTask` lacks internal mutability, assuming external coordination.

While individual task updates are atomic, scheduler methods assume single-threaded invocation unless externally synchronized. No interior mutability guards exist in the schedulers themselves; thus, external locking (e.g., `Mutex`) is recommended in multi-threaded contexts.

**Section sources**
- [cfs.rs](file://src/cfs.rs#L10-L25)
- [round_robin.rs](file://src/round_robin.rs#L15-L30)
- [fifo.rs](file://src/fifo.rs#L10-L15)

## Error Conditions and Edge Cases
Several edge cases require careful handling:

- **Empty Ready Queue**: `pick_next_task()` returns `None`. Callers must handle absence gracefully.
- **Invalid Task Reference in remove_task**: Undefined behavior per safety contract; caller responsibility.
- **Priority Out of Range**: `set_priority()` returns `false` for invalid nice values outside [-20, 19] in CFS.
- **Timer Tick on Empty System**: `task_tick()` safely handles null current task references in tests, though not exposed directly.

No panic conditions are documented under normal usage patterns.

**Section sources**
- [lib.rs](file://src/lib.rs#L33-L40)
- [cfs.rs](file://src/cfs.rs#L190-L197)
- [round_robin.rs](file://src/round_robin.rs#L115-L118)

## Code Examples and Usage Patterns
A typical usage pattern involves initializing the scheduler, adding tasks, and cycling through execution:

```rust
use std::sync::Arc;
use axsched::{FifoScheduler, FifoTask, BaseScheduler};

let mut scheduler = FifoScheduler::new();
scheduler.init();

for i in 0..10 {
    let task = FifoTask::new(i);
    scheduler.add_task(Arc::new(task));
}

for i in 0..10 {
    let next = scheduler.pick_next_task().unwrap();
    let task_id = *next.inner();
    println!("Task {task_id} is running...");
    assert_eq!(task_id, i);
    scheduler.put_prev_task(next, false);
}
```

This sequence demonstrates correct invocation flow: init → add → pick → run → put_prev → repeat.

**Section sources**
- [README.md](file://README.md#L25-L40)
- [tests.rs](file://src/tests.rs#L5-L84)

## Polymorphism and Algorithm Interchangeability
The `BaseScheduler` trait enables polymorphic access to different scheduling algorithms. Users can write generic code