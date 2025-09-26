# FIFO Scheduler

<cite>
**Referenced Files in This Document**   
- [fifo.rs](file://src/fifo.rs)
- [lib.rs](file://src/lib.rs)
- [README.md](file://README.md)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Core Components](#core-components)
3. [Architecture Overview](#architecture-overview)
4. [Detailed Component Analysis](#detailed-component-analysis)
5. [Performance Considerations](#performance-considerations)
6. [Usage Examples](#usage-examples)
7. [Ideal Use Cases](#ideal-use-cases)
8. [Conclusion](#conclusion)

## Introduction
The FIFO Scheduler in axsched implements a simple, cooperative, first-in-first-out scheduling algorithm designed for predictable task execution order. It follows a non-preemptive model where tasks voluntarily yield control, and the scheduler ensures that tasks are executed strictly in the order they were added to the ready queue. The implementation leverages the `linked_list_r4l` crate for efficient O(1) enqueue and dequeue operations using a doubly linked list structure with intrusive nodes defined via the `def_node!` macro. This scheduler is particularly suitable for embedded systems or cooperative multitasking environments where simplicity and determinism are prioritized over complex priority management.

**Section sources**
- [fifo.rs](file://src/fifo.rs#L1-L10)
- [README.md](file://README.md#L8-L10)

## Core Components

The core components of the FIFO Scheduler include the `FifoScheduler<T>` struct, which manages a ready queue of tasks using `List<Arc<FifoTask<T>>>`, and the `FifoTask<T>` wrapper type that enables integration with the intrusive linked list. The scheduler adheres to the `BaseScheduler` trait, providing implementations for task lifecycle management such as addition, selection, reinsertion, and removal. Atomic reference counting via `Arc` ensures safe shared ownership of tasks across scheduler operations without requiring cloning of the underlying data.

**Section sources**
- [fifo.rs](file://src/fifo.rs#L23-L23)
- [fifo.rs](file://src/fifo.rs#L40-L40)

## Architecture Overview

```mermaid
classDiagram
class BaseScheduler {
<<trait>>
+init()
+add_task(task : SchedItem)
+remove_task(task : &SchedItem) Option<SchedItem>
+pick_next_task() Option<SchedItem>
+put_prev_task(prev : SchedItem, preempt : bool)
+task_tick(current : &SchedItem) bool
+set_priority(task : &SchedItem, prio : isize) bool
}
class FifoScheduler {
-ready_queue : List<Arc<FifoTask<T>>>
+new() Self
+scheduler_name() &'static str
}
class FifoTask {
inner : T
}
class List {
+push_back(item)
+pop_front() Option<Item>
+remove(item) Option<Item>
}
BaseScheduler <|-- FifoScheduler
FifoScheduler --> List : "uses"
List --> FifoTask : "contains Arc"
FifoTask : def_node!
```

**Diagram sources**
- [fifo.rs](file://src/fifo.rs#L1-L74)
- [lib.rs](file://src/lib.rs#L30-L61)

## Detailed Component Analysis

### FifoScheduler Struct Analysis
The `FifoScheduler<T>` struct serves as the main container for managing the ready queue of tasks. It encapsulates a `List<Arc<FifoTask<T>>>` field named `ready_queue`, which stores all runnable tasks in insertion order. The use of `Arc<FifoTask<T>>` allows multiple references to the same task instance while ensuring memory safety through atomic reference counting. The scheduler's design emphasizes minimal overhead and deterministic behavior, making it ideal for real-time or resource-constrained environments.

#### Internal Ready Queue Implementation
```mermaid
flowchart TD
A["add_task(task)"] --> B["ready_queue.push_back(task)"]
C["pick_next_task()"] --> D["ready_queue.pop_front()"]
E["put_prev_task(prev, _)"] --> F["ready_queue.push_back(prev)"]
G["task_tick(_)"] --> H["return false"]
I["remove_task(task)"] --> J["unsafe { ready_queue.remove(task) }"]
style B fill:#f9f,stroke:#333
style D fill:#f9f,stroke:#333
style F fill:#f9f,stroke:#333
style H fill:#f9f,stroke:#333
style J fill:#f9f,stroke:#333
```

**Diagram sources**
- [fifo.rs](file://src/fifo.rs#L50-L73)

**Section sources**
- [fifo.rs](file://src/fifo.rs#L20-L25)

### BaseScheduler Trait Method Implementations

#### init()
The `init()` method is implemented as a no-op since the `FifoScheduler` requires no additional setup beyond its default construction. This aligns with the zero-cost abstraction principle, avoiding unnecessary initialization overhead.

[SPEC SYMBOL](file://src/fifo.rs#L48-L48)

#### add_task()
This method appends a new task to the back of the ready queue using `push_back()`, maintaining FIFO ordering. The operation runs in O(1) time due to the underlying linked list implementation.

[SPEC SYMBOL](file://src/fifo.rs#L49-L51)

#### pick_next_task()
Removes and returns the task at the front of the queue using `pop_front()`. If the queue is empty, it returns `None`. This operation also executes in O(1) time, ensuring fast task dispatching.

[SPEC SYMBOL](file://src/fifo.rs#L55-L57)

#### put_prev_task()
Re-inserts the previously running task back into the scheduler by appending it to the end of the ready queue. This guarantees fairness in subsequent scheduling rounds and prevents starvation. The `_preempt` parameter is ignored since preemption is not supported.

[SPEC SYMBOL](file://src/fifo.rs#L59-L61)

#### task_tick()
Returns `false` unconditionally, indicating that no rescheduling should occur on timer ticks. This reflects the cooperative nature of the scheduler—tasks must explicitly yield control rather than being interrupted by the system.

[SPEC SYMBOL](file://src/fifo.rs#L63-L65)

#### set_priority()
Always returns `false`, signaling that priority adjustments are not supported. The FIFO Scheduler does not provide any mechanism for prioritizing tasks, maintaining strict adherence to arrival order regardless of external priority settings.

[SPEC SYMBOL](file://src/fifo.rs#L67-L69)

**Section sources**
- [fifo.rs](file://src/fifo.rs#L47-L73)

### Task Wrapper and Memory Management
The `FifoTask<T>` struct is defined using the `def_node!` macro from `linked_list_r4l`, which automatically generates the necessary metadata fields (such as pointers to next and previous nodes) required for intrusive linked list operations. This eliminates the need for separate allocation of list node wrappers, reducing memory overhead and improving cache locality. The use of `Arc<T>` ensures thread-safe sharing of task instances between different parts of the system while preventing premature deallocation.

```mermaid
classDiagram
class FifoTask[T] {
+inner : T
}
class Arc[FifoTask[T]] {
+ptr : *const FifoTask[T]
+strong_count : usize
+weak_count : usize
}
class List[Arc[FifoTask[T]]] {
+head : Option<*mut ListNode>
+tail : Option<*mut ListNode>
}
Arc --> FifoTask : "points to"
List --> Arc : "stores"
```

**Diagram sources**
- [fifo.rs](file://src/fifo.rs#L6-L12)
- [fifo.rs](file://src/fifo.rs#L2-L2)

**Section sources**
- [fifo.rs](file://src/fifo.rs#L6-L12)

## Performance Considerations
The FIFO Scheduler achieves optimal performance for enqueue and dequeue operations with O(1) time complexity thanks to the doubly linked list backend provided by `linked_list_r4l`. The use of intrusive nodes minimizes memory allocations and improves data locality. However, the `remove_task` operation involves an unsafe traversal of the list to locate and unlink the target node, resulting in O(n) worst-case time complexity. Despite this, the overall design favors predictability and low-latency scheduling decisions, making it well-suited for applications where task ordering consistency outweighs dynamic removal efficiency.

The absence of preemption and priority mechanisms simplifies the logic and reduces runtime overhead, contributing to highly deterministic behavior. Since `task_tick()` always returns `false`, there is no periodic rescheduling check, further minimizing interrupt handling costs.

**Section sources**
- [fifo.rs](file://src/fifo.rs#L63-L65)
- [fifo.rs](file://src/fifo.rs#L55-L57)

## Usage Examples
The following example demonstrates typical usage patterns of the FIFO Scheduler:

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

This code creates a scheduler instance, adds ten tasks with sequential IDs, and processes them in exact insertion order. After each task runs, it is returned to the back of the queue via `put_prev_task`, allowing round-robin-like behavior within the cooperative model.

**Section sources**
- [README.md](file://README.md#L25-L40)

## Ideal Use Cases
The FIFO Scheduler is best suited for:
- Simple cooperative multitasking systems
- Embedded applications with predictable workloads
- Real-time systems requiring deterministic scheduling behavior
- Educational purposes to demonstrate basic scheduling principles
- Microcontroller environments with limited resources

Its lack of priority support and preemption makes it unsuitable for general-purpose operating systems but ideal for specialized domains where task ordering must be strictly preserved and system complexity must be minimized.

## Conclusion
The FIFO Scheduler in axsched provides a lightweight, efficient, and predictable scheduling solution based on first-in-first-out semantics. By leveraging intrusive linked lists and atomic reference counting, it achieves high performance with minimal overhead. While lacking advanced features like priorities or preemption, its simplicity and determinism make it an excellent choice for constrained or real-time environments where task ordering consistency is paramount.