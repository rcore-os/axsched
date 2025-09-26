# Algorithm Selection Guide

<cite>
**Referenced Files in This Document**  
- [src/lib.rs](file://src/lib.rs)
- [src/fifo.rs](file://src/fifo.rs)
- [src/round_robin.rs](file://src/round_robin.rs)
- [src/cfs.rs](file://src/cfs.rs)
- [src/tests.rs](file://src/tests.rs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Core Scheduling Algorithms](#core-scheduling-algorithms)
3. [Comparative Analysis Matrix](#comparative-analysis-matrix)
4. [Decision Trees for Workload Types](#decision-trees-for-workload-types)
5. [Implementation and Integration](#implementation-and-integration)
6. [Benchmarking and Performance Evaluation](#benchmarking-and-performance-evaluation)
7. [Anti-Patterns and Best Practices](#anti-patterns-and-best-practices)
8. [Conclusion](#conclusion)

## Introduction

The axsched library provides a modular framework for task scheduling with three distinct algorithms: FIFO, Round-Robin (RR), and Completely Fair Scheduler (CFS). Each algorithm implements the `BaseScheduler` trait, enabling consistent interface usage while supporting different scheduling philosophies. This guide analyzes these schedulers across key dimensions including preemption capability, fairness guarantees, implementation complexity, and workload suitability. The analysis is grounded in the actual implementation details from the source code, providing practical guidance for selecting the appropriate scheduler based on application requirements such as IO-bound vs CPU-bound workloads, soft real-time constraints, and embedded system limitations.

## Core Scheduling Algorithms

### FIFO Scheduler
The FIFO (First-In-First-Out) scheduler implements a cooperative scheduling model where tasks are processed in arrival order. As shown in the implementation, it uses a linked list as the ready queue and does not perform any rescheduling on timer ticks. Tasks must voluntarily yield control, making it suitable for event loops and cooperative multitasking scenarios.

```mermaid
flowchart TD
Start([Task Added]) --> Enqueue["Add to end of ready queue"]
Enqueue --> Pick["Pick next task from front"]
Pick --> Execute["Execute task until completion/yield"]
Execute --> CheckTick["Timer tick?"]
CheckTick --> |No| ContinueExecution
CheckTick --> |Yes| NoReschedule["No rescheduling (cooperative)"]
ContinueExecution --> Execute
NoReschedule --> End([Task continues])
```

**Diagram sources**
- [src/fifo.rs](file://src/fifo.rs#L40-L74)

**Section sources**
- [src/fifo.rs](file://src/fifo.rs#L1-L74)

### Round-Robin Scheduler
The Round-Robin scheduler introduces time slicing to provide preemptive multitasking. Each task has a configurable time slice counter that decrements on each timer tick. When the counter reaches zero, the task is preempted and rescheduled, ensuring fair distribution of CPU time among all runnable tasks regardless of their behavior.

```mermaid
sequenceDiagram
participant Timer as "Timer Interrupt"
participant Scheduler as "RRScheduler"
participant TaskA as "Task A"
participant TaskB as "Task B"
Timer->>Scheduler : Tick occurred
Scheduler->>TaskA : Decrement time slice
alt Time slice expired
Scheduler->>TaskA : Preempt task
Scheduler->>Scheduler : Move to back of queue
Scheduler->>Scheduler : Reset time slice
Scheduler->>TaskB : Schedule next task
else Still time remaining
Scheduler->>TaskA : Continue execution
end
```

**Diagram sources**
- [src/round_robin.rs](file://src/round_robin.rs#L80-L119)

**Section sources**
- [src/round_robin.rs](file://src/round_robin.rs#L1-L119)

### CFScheduler
The Completely Fair Scheduler (CFS) implements a sophisticated fairness algorithm using virtual runtime (vruntime) calculations. It maintains tasks in a balanced tree ordered by vruntime, which accounts for both execution time and task priority (nice values). This ensures long-term fairness and responsive behavior even under varying workloads.

```mermaid
classDiagram
class CFSTask {
+inner : T
+init_vruntime : AtomicIsize
+delta : AtomicIsize
+nice : AtomicIsize
+id : AtomicIsize
+get_weight() : isize
+get_vruntime() : isize
+set_priority(nice : isize) : void
+task_tick() : void
}
class CFScheduler {
+ready_queue : BTreeMap<(isize, isize), Arc<CFSTask<T>>>
+min_vruntime : Option<AtomicIsize>
+id_pool : AtomicIsize
}
CFScheduler --> CFSTask : contains
CFSTask ..> "calculates" vruntime : based on nice value
```

**Diagram sources**
- [src/cfs.rs](file://src/cfs.rs#L1-L200)

**Section sources**
- [src/cfs.rs](file://src/cfs.rs#L1-L200)

## Comparative Analysis Matrix

| Dimension | FIFO | Round-Robin | CFScheduler |
|---------|------|-------------|-------------|
| **Preemption Capability** | None (cooperative) | Full (time-slice based) | Full (vruntime based) |
| **Fairness Guarantee** | Weak (depends on task yielding) | Strong (equal time slices) | Very Strong (weighted fair share) |
| **Implementation Complexity** | Low (linked list operations) | Medium (time slice management) | High (vruntime calculation, BTreeMap) |
| **Use Case Fit** | Single-threaded event loops | General-purpose concurrent runtimes | Multi-user systems requiring fair allocation |
| **Priority Support** | None | None | Yes (via nice values -20 to 19) |
| **Time Complexity (add_task)** | O(1) | O(1) | O(log n) |
| **Time Complexity (remove_task)** | O(1) average | O(n) | O(log n) |
| **Memory Overhead** | Minimal | Moderate (time slice counter) | Highest (vruntime, nice, id tracking) |

**Section sources**
- [src/fifo.rs](file://src/fifo.rs#L40-L74)
- [src/round_robin.rs](file://src/round_robin.rs#L80-L119)
- [src/cfs.rs](file://src/cfs.rs#L1-L200)

## Decision Trees for Workload Types

### IO-Bound vs CPU-Bound Workloads
```mermaid
flowchart TD
    Start["Application Type"] --> BoundType{"CPU or IO bound?"}
    
    BoundType -->|IO-bound| IOBound["High frequency of blocking operations<br/>e.g., network requests, file I/O"]
    IOBound --> PreferFIFO["FIFO often sufficient<br/>Tasks naturally yield on IO"]
    IOBound --> ConsiderRR["Round-Robin if predictable<br/>