
# Round-Robin Scheduler

<cite>
**Referenced Files in This Document**
- [round_robin.rs](file://src/round_robin.rs)
- [lib.rs](file://src/lib.rs)
- [tests.rs](file://src/tests.rs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Core Components](#core-components)
3. [RRScheduler Implementation Details](#rrscheduler-implementation-details)
4. [Task Management and Scheduling Flow](#task-management-and-scheduling-flow)
5. [Performance Characteristics](#performance-characteristics)
6. [Example Usage and Configuration](#example-usage-and-configuration)
7. [Tuning and Best Practices](#tuning-and-best-practices)

## Introduction
The `RRScheduler` is a preemptive round-robin scheduler implementation designed for fair task scheduling through time slicing. It ensures that all tasks receive equal CPU time by assigning fixed-length time slices, which are decremented on each timer tick. When a task's time slice expires, it is preempted and rescheduled, allowing other ready tasks to execute in turn.

This scheduler leverages const generics to enable compile-time configuration of the time slice duration, enhancing predictability and eliminating runtime overhead associated with dynamic configuration. The design emphasizes simplicity, fairness, and real-time behavior, making it suitable for systems where deterministic scheduling patterns are critical.

**Section sources**
- [round_robin.rs](file://src/round_robin.rs#L48-L55)

## Core Components

### RRTask: Time-Slice Aware Task Wrapper
The `RRTask<T, MAX_TIME_SLICE>` struct wraps any task type `T` with an atomic time slice counter, enabling per-task tracking of remaining execution time. This wrapper implements `Deref` to allow seamless access to the inner task data while maintaining encapsulation of scheduling metadata.

Time slice operations are thread-safe using `AtomicIsize` with appropriate memory ordering (`Acquire`/`Release`), ensuring correctness in concurrent environments without requiring locks. The `reset_time_slice()` method restores the full time quantum when a task is requeued after voluntary yield or completion of its current slice.

[SPEC SYMBOL](file://src/round_robin.rs#L9-L47)

### RRScheduler: Ready Queue and Scheduling Logic
The `RRScheduler<T, MAX_TIME_SLICE>` uses a `VecDeque<Arc<RRTask<T, MAX_TIME_SLICE>>>` as its ready queue, providing efficient O(1) front and back operations essential for high-performance scheduling. Tasks are added to the back via `add_task()` and selected from the front via `pick_next_task()`.

Unlike simpler FIFO schedulers, this implementation supports preemption based on time slice expiration, making it fully preemptive. The use of `Arc` enables shared ownership across scheduler operations while maintaining memory safety.

[SPEC SYMBOL](file://src/round_robin.rs#L57-L64)

**Section sources**
- [round_robin.rs](file://src/round_robin.rs#L9-L64)

## RRScheduler Implementation Details

### Constructor and Initialization
The `new()` constructor initializes an empty `VecDeque`, ready to accept tasks. Being marked `const fn`, it can be evaluated at compile time, supporting static initialization scenarios common in embedded and kernel contexts.

```rust
pub const fn new() -> Self {
    Self {
        ready_queue: VecDeque::new(),
    }
}
```

[SPEC SYMBOL](file://src/round_robin.rs#L65-L69)

### Time Slice Management via task_tick()
The `task_tick()` method decrements the current task’s time slice counter atomically and returns `true` if rescheduling should occur—i.e., when the old value was ≤ 1 before decrementing. This logic ensures that once a task consumes its entire time slice, the next tick triggers preemption.

```rust
fn task_tick(&mut self, current: &Self::SchedItem) -> bool {
    let old_slice = current.time_slice.fetch_sub(1, Ordering::Release);
    old_slice <= 1
}
```

This operation executes in O(1) time and avoids conditional branching within the hot path, contributing to predictable performance.

[SPEC SYMBOL](file://src/round_robin.rs#L104-L108)

### Task Selection and Requeuing
The interaction between `pick_next_task()` and `put_prev_task()` governs scheduling fairness:

- `pick_next_task()` removes and returns the next runnable task from the front of the queue (O(1)).
- `put_prev_task()` determines how the previously running task is returned to the queue:
  - If preempted *and* still has time left (`time_slice > 0`), it goes to the **front**, giving it immediate eligibility.
  - Otherwise, the time slice is reset and the task is placed at the **back**, enforcing round-robin order.

This mechanism balances responsiveness (for interactive tasks) with fairness (for batch processing).

[SPEC SYMBOL](file://src/round_robin.rs#L91-L99)

**Section sources**
- [round_robin.rs](file://src/round_robin.rs#L65-L108)

## Task Management and Scheduling Flow

```mermaid
sequenceDiagram
participant Timer as Timer Interrupt
participant Scheduler as RRScheduler
participant Current as Current Task
participant Next as Next Task
Timer->>Scheduler : task_tick(current)
Scheduler->>Current : Decrement time_slice
alt Time slice expired
Scheduler->>Scheduler : Return true (reschedule needed)
Scheduler->>Scheduler : pick_next_task()
Scheduler->>Next : Remove from front
Scheduler->>Scheduler : put_prev_task(current, preempt=true)
Scheduler->>Current : Reset time_slice, enqueue at back
Scheduler-->>Next : Schedule next task
else Still has time
Scheduler->>Scheduler : Continue current task
end
```

**Diagram sources**
- [round_robin.rs](file://src/round_robin.rs#L91-L108)

## Performance Characteristics

### Operational Complexity
| Operation | Time Complexity | Notes |
|---------|------------------|-------|
| `add_task` | O(1) amortized | Push to back of `VecDeque` |
| `pick_next_task` | O(1) | Pop from front |
| `task_tick` | O(1) | Atomic fetch-and-subtract |
| `put_prev_task` | O(1) | Push to front or back |
| `remove_task` | O(n) | Linear scan required |

While most operations are O(1), `remove_task` currently performs a linear search due to pointer comparison using `Arc::ptr_eq`. This could be optimized with auxiliary indexing structures in future versions.

### Cache Locality Benefits
Using `VecDeque` provides better cache locality compared to linked-list-based queues, especially under high-frequency scheduling workloads. Contiguous storage reduces memory access latency and improves prefetching efficiency, directly benefiting real-time performance.

### Compile-Time Configurability
The `const MAX_TIME_SLICE: usize` generic parameter allows time slice values to be baked into the scheduler type at compile time. This eliminates runtime configuration overhead and enables compiler optimizations based on known constants, improving both speed and predictability.

**Section sources**
- [round_robin.rs](file://src/round_robin.rs#L57-L108)

## Example Usage and Configuration

The following example demonstrates creating a round-robin scheduler with a time slice of 5 ticks:

```rust
use alloc::sync::Arc;
use axsched::{RRScheduler, RRTask, BaseScheduler};

let mut scheduler = RRScheduler::<usize, 5>::new();

// Add 10 tasks with IDs 0..9
for i in 0..10 {
    let task = RRTask::<usize, 5>::new(i);
    scheduler.add_task(Arc::new(task));
}

// Simulate execution over multiple rounds
for _ in 0..3 {
    for expected_id in 0..10 {
        let next = scheduler.pick_next_task().unwrap();
        assert_eq!(*next.inner(), expected_id);
        
        // Simulate one timer tick
        let need_resched = scheduler.task_tick(&next);
        assert_eq!(need_resched, false); // Not expired yet
        
        scheduler.put_prev_task(next, false);
    }
}
```

In actual usage, `task_tick()` would be called periodically by a timer interrupt handler. Once `task_tick()` returns `true`, the system must invoke `pick_next_task()` to switch to another task.

**Section sources**
- [tests.rs](file://src/tests.rs#L10-L30)
- [round_robin.rs](file://src/round_robin.rs#L65-L108)

## Tuning and Best Practices

### Choosing Time Slice Size
- **Small slices (e.g., 1–3 ticks)**: Increase responsiveness and fairness but raise context-switch frequency and associated overhead.
- **Large slices (e.g., 10+ ticks)**: Reduce switching overhead and improve throughput but risk longer latencies for lower-priority tasks.

Optimal values depend on workload characteristics:
- Interactive systems benefit from smaller slices.
- Batch-processing systems may prefer larger slices.

### Overhead Considerations
Frequent context switches due to short time slices can degrade performance due to:
- Cache pollution
- TLB flushes
- Increased instruction pipeline stalls

Monitor scheduling overhead using benchmarking tools like those provided in `bench_yield()` and adjust `MAX_TIME_SLICE` accordingly.

### Guidance for Real-Time Predictability
Because `MAX_TIME_SLICE` is a compile-time constant, the worst-case response time for any task is bounded by `(N - 1) × MAX_TIME_SLICE`, where N is the number of runnable tasks. This makes the scheduler suitable for soft real-time applications where bounded latency is required.

Avoid dynamically varying workloads with extreme disparities in compute needs unless combined with adaptive mechanisms outside the core scheduler.

**Section sources**
- [round_robin.rs](file://src/round_robin.rs#L48-L118)
- [tests.rs](file://src/tests.rs#L10-L84