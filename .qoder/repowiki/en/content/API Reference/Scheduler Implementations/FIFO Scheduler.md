# FIFO Scheduler

<cite>
**Referenced Files in This Document**   
- [fifo.rs](file://src/fifo.rs)
- [lib.rs](file://src/lib.rs)
- [Cargo.toml](file://Cargo.toml)
- [README.md](file://README.md)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Core Components](#core-components)
3. [Architecture Overview](#architecture-overview)
4. [Detailed Component Analysis](#detailed-component-analysis)
5. [Performance Characteristics](#performance-characteristics)
6. [Usage Example and Integration](#usage-example-and-integration)
7. [Comparison with Other Schedulers](#comparison-with-other-schedulers)
8. [Common Issues and Mitigations](#common-issues-and-mitigations)
9. [Conclusion](#conclusion)

## Introduction

The `FifoScheduler` is a cooperative, non-preemptive task scheduler that implements the First-In-First-Out (FIFO) principle for task execution ordering. It is designed to manage runnable tasks in a deterministic sequence where the first task added to the ready queue is the first one to be executed. Unlike preemptive schedulers, it does not interrupt running tasks based on time slices or priority changes, making it suitable for cooperative multitasking environments.

This scheduler leverages the `linked_list_r4l` crate to achieve O(1) time complexity for both enqueue and dequeue operations, ensuring efficient task management. The design emphasizes simplicity and predictability, making it ideal for systems where task cooperation is guaranteed and preemption is unnecessary.

**Section sources**
- [fifo.rs](file://src/fifo.rs#L1-L75)
- [README.md](file://README.md#L1-L10)

## Core Components

The `FifoScheduler` consists of two primary components: the scheduler itself and the `FifoTask` wrapper. The scheduler maintains a ready queue implemented as a linked list, while each task is wrapped in a `FifoTask` structure that enables integration with the linked list container.

The generic type parameter `T` allows the scheduler to manage any kind of data or task context, providing flexibility across different use cases. The `FifoTask` implements dereferencing traits to allow seamless access to the inner data without requiring explicit unwrapping in most contexts.

**Section sources**
- [fifo.rs](file://src/fifo.rs#L10-L75)
- [lib.rs](file://src/lib.rs#L20-L25)

## Architecture Overview

```mermaid
classDiagram
class FifoScheduler[T] {
+ready_queue : List<Arc<FifoTask<T>>>
+new() : Self
+scheduler_name() : &'static str
}
class FifoTask[T] {
-inner : T
}
class BaseScheduler[T] {
<<trait>>
+init()
+add_task(task : T)
+remove_task(task : &T) : Option<T>
+pick_next_task() : Option<T>
+put_prev_task(prev : T, preempt : bool)
+task_tick(current : &T) : bool
+set_priority(task : &T, prio : isize) : bool
}
class List[T] {
+push_back(item : T)
+pop_front() : Option<T>
+remove(item : &T) : Option<T>
}
FifoScheduler --> List : "uses"
FifoScheduler --> FifoTask : "manages"
FifoScheduler --|> BaseScheduler : "implements"
FifoTask ..> T : "wraps"
```

**Diagram sources**
- [fifo.rs](file://src/fifo.rs#L1-L75)
- [lib.rs](file://src/lib.rs#L20-L60)

## Detailed Component Analysis

### FifoScheduler Implementation

The `FifoScheduler` struct encapsulates a `List<Arc<FifoTask<T>>>` as its ready queue, utilizing the `linked_list_r4l` crate for high-performance linked list operations. This choice ensures that both adding tasks to the end (`push_back`) and selecting the next task from the front (`pop_front`) are performed in constant time, O(1), which is critical for maintaining scheduling efficiency.

The constructor `FifoScheduler::new()` initializes an empty ready queue using `List::new()`, establishing a clean state for task management. As a zero-cost abstraction, this initialization has no runtime overhead beyond memory allocation when tasks are actually added.

**Section sources**
- [fifo.rs](file://src/fifo.rs#L20-L30)

#### Task Management Methods

The implementation of the `BaseScheduler` trait defines the core behavior of the scheduler:

- `add_task`: Enqueues a new task at the tail of the ready queue via `push_back`
- `pick_next_task`: Dequeues and returns the next task from the head via `pop_front`
- `put_prev_task`: Returns the previously running task to the tail of the queue
- `task_tick`: Returns `false`, indicating no rescheduling occurs on timer ticks

The absence of preemption logic means that once a task begins execution, it will continue until it voluntarily yields control by being reinserted into the queue through `put_prev_task`.

```mermaid
sequenceDiagram
participant App as Application
participant Scheduler as FifoScheduler
participant Queue as Ready Queue (List)
App->>Scheduler : add_task(task)
Scheduler->>Queue : push_back(task)
App->>Scheduler : pick_next_task()
Scheduler->>Queue : pop_front()
Queue-->>Scheduler : task
Scheduler-->>App : task
App->>Scheduler : put_prev_task(task, false)
Scheduler->>Queue : push_back(task)
```

**Diagram sources**
- [fifo.rs](file://src/fifo.rs#L32-L75)

### FifoTask Wrapper

The `FifoTask<T>` struct serves as a wrapper around user-defined task data, enabling integration with the intrusive linked list provided by `linked_list_r4l`. The `def_node!` macro generates necessary boilerplate code to make `FifoTask` compatible with the list container, including internal pointers for list linkage.

By wrapping tasks in `Arc<FifoTask<T>>`, the scheduler supports shared ownership semantics, allowing multiple references to the same task instance across different parts of the system while maintaining thread-safe access patterns.

**Section sources**
- [fifo.rs](file://src/fifo.rs#L6-L18)

## Performance Characteristics

The `FifoScheduler` delivers optimal performance for basic scheduling operations:

- **O(1) enqueue**: Adding tasks via `add_task` uses `push_back` on the linked list
- **O(1) dequeue**: Selecting next task via `pick_next_task` uses `pop_front`
- **O(n) removal**: Removing arbitrary tasks requires traversal via `remove`
- **Zero-cost ticking**: `task_tick` returns immediately without computation

Memory overhead is minimal, consisting only of the linked list node metadata per task and the `Arc` reference counting infrastructure. There are no additional timers, priority queues, or complex data structures that would increase memory footprint or computational cost.

This makes the scheduler particularly well-suited for embedded systems, real-time applications with cooperative workloads, and scenarios where predictable scheduling behavior is more important than fairness or responsiveness.

**Section sources**
- [fifo.rs](file://src/fifo.rs#L32-L75)
- [Cargo.toml](file://Cargo.toml#L1-L18)

## Usage Example and Integration

A typical usage pattern involves creating a scheduler instance, adding tasks, and managing execution through an event loop:

```rust
let mut scheduler = FifoScheduler::new();
scheduler.init();

for i in 0..10 {
    let task = FifoTask::new(i);
    scheduler.add_task(Arc::new(task));
}

while let Some(next) = scheduler.pick_next_task() {
    // Execute task...
    println!("Running task {}", *next);
    scheduler.put_prev_task(next, false);
}
```

Integration with event loops requires explicit yield points where `put_prev_task` is called to return completed or yielded tasks back to the ready queue. Since there is no preemption, long-running tasks must periodically yield control to prevent starvation of other tasks.

**Section sources**
- [README.md](file://README.md#L20-L40)
- [fifo.rs](file://src/fifo.rs#L32-L75)

## Comparison with Other Schedulers

Unlike the `RRScheduler` (Round-Robin) and `CFScheduler` (Completely Fair Scheduler), the `FifoScheduler` does not implement preemption or time slicing. While these alternative schedulers force task switches at regular intervals or based on fairness calculations, the FIFO variant relies entirely on cooperative yielding.

This makes it simpler and faster but less responsive to interactive workloads. However, in domains where tasks naturally yield frequently (e.g., I/O-bound operations or coroutine-based systems), the FIFO scheduler can provide excellent throughput with minimal overhead.

Its adherence to strict FIFO ordering also provides stronger predictability guarantees compared to more dynamic scheduling algorithms.

**Section sources**
- [README.md](file://README.md#L12-L19)
- [lib.rs](file://src/lib.rs#L20-L60)

## Common Issues and Mitigations

The primary challenge with the `FifoScheduler` is potential **starvation** under long-running tasks. Because there is no preemption mechanism, a single compute-intensive task that never calls `put_prev_task` can block all other tasks indefinitely.

Mitigation strategies include:
- Designing tasks to yield regularly at logical breakpoints
- Implementing application-level watchdogs or timeouts
- Using hybrid approaches where external interrupts trigger `put_prev_task`
- Monitoring task