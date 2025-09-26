<cite>
**Referenced Files in This Document **   
- [fifo.rs](file://src/fifo.rs)
- [round_robin.rs](file://src/round_robin.rs)
- [cfs.rs](file://src/cfs.rs)
- [lib.rs](file://src/lib.rs)
- [README.md](file://README.md)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Core Scheduler Architecture](#core-scheduler-architecture)
3. [FifoScheduler Implementation](#fifoscheduler-implementation)
4. [RRScheduler Implementation](#rrscheduler-implementation)
5. [CFScheduler Implementation](#cfscheduler-implementation)
6. [Comparative Analysis](#comparative-analysis)
7. [Usage Examples and Integration](#usage-examples-and-integration)
8. [Conclusion](#conclusion)

## Introduction

This document provides comprehensive API documentation for the three concrete scheduler implementations in the axsched library: `FifoScheduler`, `RRScheduler`, and `CFScheduler`. Each scheduler implements the `BaseScheduler` trait, providing a unified interface for task scheduling while employing distinct algorithms and data structures optimized for different workload characteristics. The documentation covers constructor patterns, generic type parameters, internal data structures, performance characteristics, initialization requirements, configuration options, and usage patterns. Special attention is given to preemption behavior, priority handling, time complexity of key operations, memory footprint, and suitability for various application scenarios.

## Core Scheduler Architecture

The axsched library employs a trait-based architecture centered around the `BaseScheduler` trait, which defines a consistent interface for all scheduler implementations. This design enables polymorphic usage of different scheduling algorithms while maintaining a uniform API surface.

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

**Diagram sources **
- [lib.rs](file://src/lib.rs#L15-L60)
- [fifo.rs](file://src/fifo.rs#L15-L74)
- [round_robin.rs](file://src/round_robin.rs#L45-L119)
- [cfs.rs](file://src/cfs.rs#L80-L199)

**Section sources**
- [lib.rs](file://src/lib.rs#L15-L60)

## FifoScheduler Implementation

The `FifoScheduler` implements a simple First-In-First-Out (FIFO) cooperative scheduling algorithm. It uses a linked list (`linked_list_r4l::List`) as its ready queue data structure, providing O(1) time complexity for both enqueue and dequeue operations. The scheduler is designed to be minimal and efficient for cooperative multitasking scenarios where tasks voluntarily yield control.

The `FifoScheduler` is parameterized by a generic type `T` representing the task data structure. It provides a `const fn new()` constructor that creates an empty scheduler instance with zero initialization overhead. As a cooperative scheduler, it does not perform any preemption during timer ticks, making it suitable for real-time systems or embedded environments where predictable execution timing is critical.

The `FifoTask<T>` wrapper adds necessary state for integration with the linked list implementation while preserving access to the underlying task data through dereferencing. The scheduler maintains strict FIFO ordering, ensuring that tasks are executed in the exact order they were added to the ready queue.

**Section sources**
- [fifo.rs](file://src/fifo.rs#L15-L74)

## RRScheduler Implementation

The `RRScheduler` implements a preemptive Round-Robin scheduling algorithm with configurable time slices. It is parameterized by both a generic task type `T` and a const generic parameter `MAX_TIME_SLICE` that determines the quantum duration for each task's execution time slice.

```mermaid
sequenceDiagram
participant Timer as Timer Interrupt
participant Scheduler as RRScheduler
participant TaskA as Current Task
participant TaskB as Next Task
Timer->>Scheduler : task_tick()
Scheduler->>TaskA : decrement time_slice
alt Time slice expired
Scheduler->>Scheduler : mark for preemption
Scheduler->>Scheduler : pick_next_task()
Scheduler->>Scheduler : put_prev_task() to back
Scheduler-->>Timer : reschedule = true
else Time slice remaining
Scheduler-->>Timer : reschedule = false
end
```

**Diagram sources **
- [round_robin.rs](file://src/round_robin.rs#L45-L119)

The scheduler uses a `VecDeque` as its ready queue, which provides O(1) amortized time complexity for adding tasks to the back and removing tasks from the front. However, task removal at arbitrary positions requires O(n) linear search, making it less efficient for workloads with frequent task cancellation or migration.

Each `RRTask<T, MAX_TIME_SLICE>` maintains an atomic time slice counter that is decremented on each timer tick. When the counter reaches zero, the task is preempted and placed back into the ready queue, allowing other tasks to execute. Tasks that are preempted are placed at the front of the queue to maintain fairness, while voluntarily yielding tasks are placed at the back.

**Section sources**
- [round_robin.rs](file://src/round_robin.rs#L15-L119)

## CFScheduler Implementation

The `CFScheduler` implements a Completely Fair Scheduler algorithm inspired by the Linux kernel's CFS. It uses a red-black tree (implemented as `BTreeMap`) as its ready queue, ordered by virtual runtime (vruntime) values, which ensures O(log n) time complexity for all key operations including insertion, removal, and selection of the next task.

```mermaid
flowchart TD
Start([Scheduler Entry]) --> SelectMin["Select task with minimum vruntime"]
SelectMin --> CalcWeight["Calculate weight based on nice value"]
CalcWeight --> UpdateRuntime["Update vruntime based on execution time"]
UpdateRuntime --> CheckPreempt["Check if current task should be preempted"]
CheckPreempt --> |Higher vruntime| Preempt["Trigger preemption"]
CheckPreempt --> |Lower vruntime| Continue["Continue current task"]
Preempt --> Reschedule["Reschedule needed"]
Continue --> NoReschedule["No reschedule"]
Reschedule --> End([Return true])
NoReschedule --> End
```

**Diagram sources **
- [cfs.rs](file://src/cfs.rs#L80-L199)

The `CFSTask<T>` maintains several atomic fields including `init_vruntime`, `delta`, `nice`, and `id`. The scheduler calculates each task's effective vruntime based on its nice value (priority), with higher-priority tasks receiving smaller time increments to their vruntime, making them more likely to be selected for execution.

The `CFScheduler` dynamically tracks the minimum vruntime across all tasks to prevent overflow issues and ensure fair distribution of CPU time. Each task is assigned a unique ID to break ties when multiple tasks have identical vruntime values. The scheduler supports dynamic priority adjustment through the `set_priority` method, allowing nice values between -20 and 19 to be set for running tasks.

**Section sources**
- [cfs.rs](file://src/cfs.rs#L15-L199)

## Comparative Analysis

The three scheduler implementations exhibit distinct performance characteristics and suitability for different workload types:

### Data Structures and Time Complexity

| Scheduler | Ready Queue Structure | add_task | remove_task | pick_next_task | put_prev_task | task_tick |
|---------|---------------------|----------|-------------|----------------|---------------|-----------|
| FifoScheduler | Linked List | O(1) | O(1) | O(1) | O(1) | O(1) |
| RRScheduler | VecDeque | O(1)* | O(n) | O(1) | O(1)* | O(1) |
| CFScheduler | BTreeMap | O(log n) | O(log n) | O(log n) | O(log n) | O(1) |

*Amortized time complexity; VecDeque may require reallocation

### Memory Footprint and Configuration

The `FifoScheduler` has the smallest memory footprint, requiring only pointer overhead for the linked list nodes. It has no configuration parameters beyond the generic task type.

The `RRScheduler` has moderate memory overhead due to the `VecDeque`'s potential capacity allocation beyond current size. Its primary configuration is the