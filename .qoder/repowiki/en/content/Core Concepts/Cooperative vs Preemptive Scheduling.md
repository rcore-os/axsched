
# Cooperative vs Preemptive Scheduling

<cite>
**Referenced Files in This Document**
- [lib.rs](file://src/lib.rs)
- [fifo.rs](file://src/fifo.rs)
- [round_robin.rs](file://src/round_robin.rs)
- [cfs.rs](file://src/cfs.rs)
- [README.md](file://README.md)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Core Scheduler Architecture](#core-scheduler-architecture)
3. [Cooperative Scheduling with FifoScheduler](#cooperative-scheduling-with-fifoscheduler)
4. [Preemptive Scheduling Models](#preemptive-scheduling-models)
   - [Round-Robin (RR) Scheduling](#round-robin-rr-scheduling)
   - [Completely Fair Scheduler (CFS)](#completely-fair-scheduler-cfs)
5. [Comparison of Scheduling Models](#comparison-of-scheduling-models)
6. [Choosing the Right Scheduler](#choosing-the-right-scheduler)
7. [Hybrid Approaches and System Integration](#hybrid-approaches-and-system-integration)
8. [Conclusion](#conclusion)

## Introduction
This document provides a comprehensive analysis of cooperative and preemptive scheduling models as implemented in the axsched library. The comparison focuses on three primary schedulers: `FifoScheduler` for cooperative scheduling, and `RRScheduler` and `CFScheduler` for preemptive scheduling. We examine how task yielding, timer interrupts, and fairness mechanisms shape system behavior, responsiveness, and determinism. Real-world analogies and code-based insights are provided to aid understanding across skill levels.

## Core Scheduler Architecture

The axsched framework implements a unified interface through the `BaseScheduler` trait, enabling consistent interaction across different scheduling algorithms. All schedulers must implement core operations such as task addition, removal, selection, and time-based rescheduling logic.

```mermaid
classDiagram
class BaseScheduler {
<<trait>>
+init()
+add_task(task)
+remove_task(task)
+pick_next_task() Task?
+put_prev_task(prev, preempt)
+task_tick(current) bool
+set_priority(task, prio) bool
}
class FifoScheduler {
+ready_queue : List<Task>
+task_tick() → false
}
class RRScheduler {
+ready_queue : VecDeque<Task>
+task_tick() → slice ≤ 1
}
class CFScheduler {
+ready_queue : BTreeMap<(vruntime, id), Task>
+task_tick() → vruntime > min_vruntime
}
BaseScheduler <|-- FifoScheduler
BaseScheduler <|-- RRScheduler
BaseScheduler <|-- CFScheduler
```

**Diagram sources**
- [lib.rs](file://src/lib.rs#L40-L60)
- [fifo.rs](file://src/fifo.rs#L30-L74)
- [round_robin.rs](file://src/round_robin.rs#L48-L88)
- [cfs.rs](file://src/cfs.rs#L125-L198)

**Section sources**
- [lib.rs](file://src/lib.rs#L40-L60)

## Cooperative Scheduling with FifoScheduler

The `FifoScheduler` embodies cooperative multitasking by relying entirely on voluntary task yielding. It uses a linked list as its ready queue, ensuring first-in-first-out execution order. Crucially, the `task_tick` method returns `false`, indicating that no forced preemption occurs regardless of timer events.

Tasks remain in control until they explicitly call `put_prev_task`, which places them at the end of the queue. This model guarantees predictability and eliminates context-switch overhead during normal operation but risks system unresponsiveness if any task fails to yield.

A real-world analogy is a group discussion where participants speak only when handed a talking stick—progress depends entirely on each speaker voluntarily passing it along.

```mermaid
sequenceDiagram
participant App as Application
participant Scheduler as FifoScheduler
participant TaskA as Task A
participant TaskB as Task B
App->>Scheduler : add_task(A)
App->>Scheduler : add_task(B)
Scheduler->>TaskA : pick_next_task()
TaskA->>TaskA : runs indefinitely...
TaskA->>Scheduler : put_prev_task(A)
Scheduler->>TaskB : pick_next_task()
TaskB->>TaskB : begins execution
```

**Diagram sources**
- [fifo.rs](file://src/fifo.rs#L50-L73)

**Section sources**
- [fifo.rs](file://src/fifo.rs#L30-L73)

## Preemptive Scheduling Models

### Round-Robin (RR) Scheduling

The `RRScheduler` introduces time-based preemption using fixed time slices defined via the `MAX_TIME_SLICE` constant. Each task wraps an inner structure with a `time_slice` counter that decrements on every `task_tick` invocation. When this counter reaches zero, rescheduling is triggered.

Unlike FIFO, tasks are not required to yield control—they are forcibly removed after exhausting their quantum. The use of `VecDeque` enables efficient front/back operations, though task removal is O(n). The `put_prev_task` logic resets the time slice unless the task was preempted mid-quantum.

This approach ensures fairness among equal-priority tasks and improves system responsiveness, akin to a classroom setting where each student gets exactly one minute to speak before being interrupted.

```mermaid
flowchart TD
Start([Timer Tick]) --> Decrement["current.time_slice.fetch_sub(1)"]
Decrement --> Check{"Old Slice ≤ 1?"}
Check --> |Yes| Reschedule["Return true: Need Reschedule"]
Check --> |No| Continue["Return false: Continue Execution"]
```

**Diagram sources**
- [round_robin.rs](file://src/round_robin.rs#L86-L118)

**Section sources**
- [round_robin.rs](file://src/round_robin.rs#L48-L118)

### Completely Fair Scheduler (CFS)

The `CFScheduler` implements a dynamic fairness model inspired by Linux's CFS. Instead of fixed time quanta, it tracks virtual runtime (`vruntime`) based on task weight derived from priority ("nice" value). Higher-priority tasks accumulate vruntime more slowly, allowing them to run longer.

The ready queue is a `BTreeMap` ordered by `(vruntime, task_id)`, ensuring the task with minimum vruntime is always selected next. On each tick, the current task’s `delta` increases, affecting its vruntime. If this exceeds the minimum vruntime in the queue, rescheduling is requested.

Priority adjustment via `set_priority` modifies the task's "nice" value within [-20, +19], recalculating future vruntime accumulation without altering existing values—a design choice favoring stability over immediate effect.

This model resembles a bank offering faster service to premium customers while still guaranteeing basic access to all.

```mermaid
classDiagram
class CFSTask {
+inner : T
+init_vruntime : AtomicIsize
+delta : AtomicIsize
+nice : AtomicIsize
+id : AtomicIsize
+get_weight() isize
+get_vruntime() isize
+task_tick()
}
class CFScheduler {
+ready_queue : BTreeMap<(vruntime, id), Task>
+min_vruntime : Option<AtomicIsize>
+id_pool : AtomicIsize
}
CFScheduler --> CFSTask : manages
```

**Diagram sources**
- [cfs.rs](file://src/cfs.rs#L38-L81)
- [cfs.rs](file://src/cfs.rs#L125-L161)

**Section sources**
- [cfs.rs](file://src/cfs.rs#L0-L200)

## Comparison of Scheduling Models

| Feature | FifoScheduler | RRScheduler | CFScheduler |
|-------|---------------|-------------|-------------|
| **Scheduling Type** | Cooperative | Preemptive | Preemptive |
| **Rescheduling Trigger** | Explicit `put_prev_task` | Time slice expiration | vruntime imbalance |
| **Fairness Guarantee** | None (depends on yield) | Equal time per task | Weighted fairness |
| **Responsiveness** | Low (blocking possible) | High (bounded wait) | High (dynamic adaptation) |
| **Determinism** | High | Medium | Medium-Low |
| **Complexity** | O(1) enqueue/dequeue | O(n) remove, O(1) others | O(log n) insert/remove |
| **Use Case Fit** | Real-time, single-threaded apps | General-purpose systems | Mixed workload environments |

Key implications:
- **System Responsiveness**: Preemptive models ensure no single task monopolizes CPU.
- **Fairness**: RR provides temporal fairness; CFS offers weighted fairness based on priority.
- **Determinism**: Cooperative scheduling allows precise control flow prediction, beneficial in embedded or safety-critical contexts.

## Choosing the Right Scheduler

Selecting between cooperative and preemptive models depends on application requirements:

- Use **FifoScheduler** when:
  - Tasks are trusted to yield regularly.
  - Predictable execution order is critical.
  - Minimal overhead is desired.
  - Example: Embedded firmware with cooperative event loops.

- Use **RRScheduler** when:
  - Equal CPU sharing among tasks is needed.
  - Timer-driven preemption suffices.
  - Simplicity outweighs performance concerns.
  - Example: Educational OS kernels or lightweight RTOS.

- Use **CFScheduler** when:
  - Dynamic priority adjustments are required.
  - Workloads vary significantly in importance.
  - Long-term fairness matters more than strict timing.
  - Example: General-purpose operating systems or container runtimes.

## Hybrid Approaches and System Integration

While axsched keeps models separate, hybrid strategies can be built externally:
- Wrap cooperative tasks in preemptive containers using time-slice monitoring.
- Integrate external interrupt handlers to simulate preemption in cooperative mode.
- Combine CFS for background tasks with RR for real-time threads.

Integration with hardware timers requires