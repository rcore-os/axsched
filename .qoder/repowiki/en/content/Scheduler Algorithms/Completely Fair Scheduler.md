
# Completely Fair Scheduler

<cite>
**Referenced Files in This Document**   
- [cfs.rs](file://src/cfs.rs)
- [lib.rs](file://src/lib.rs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Core Components](#core-components)
3. [Virtual Runtime and Fair Scheduling Algorithm](#virtual-runtime-and-fair-scheduling-algorithm)
4. [CFScheduler Data Structure](#cfscheduler-data-structure)
5. [CFSTask Wrapper Implementation](#cfstask-wrapper-implementation)
6. [BaseScheduler Trait Implementation](#basescheduler-trait-implementation)
7. [Priority Adjustment via Nice Values](#priority-adjustment-via-nice-values)
8. [Task Preemption and Rescheduling Logic](#task-preemption-and-rescheduling-logic)
9. [Use Cases and Performance Characteristics](#use-cases-and-performance-characteristics)

## Introduction
The Completely Fair Scheduler (CFS) implemented in `axsched` is a preemptive scheduling algorithm designed to provide fair CPU time allocation among tasks while minimizing latency. Inspired by the Linux CFS, this implementation uses virtual runtime (vruntime) as the primary metric for task selection, ensuring that each task receives a proportional share of CPU time based on its priority. The scheduler leverages a `BTreeMap` ordered by vruntime to achieve O(log n) insertion and extraction performance, making it suitable for systems with moderate to high numbers of runnable tasks.

```mermaid
graph TD
A[CFS Overview] --> B[Virtual Runtime]
A --> C[BTreeMap Ready Queue]
A --> D[Nice-Based Priority]
A --> E[Preemptive Scheduling]
B --> F[vruntime Calculation]
C --> G[O(log n) Operations]
D --> H[Scheduling Weight]
E --> I[task_tick Rescheduling]
```

**Diagram sources**
- [cfs.rs](file://src/cfs.rs#L0-L200)

## Core Components

The CFS implementation consists of two main components: the `CFScheduler` struct, which manages the ready queue and scheduling decisions, and the `CFSTask` wrapper, which encapsulates task-specific data including virtual runtime and priority information. These components work together to implement a fair, responsive scheduling policy that dynamically adjusts based on task behavior and administrator-defined priorities.

**Section sources**
- [cfs.rs](file://src/cfs.rs#L0-L200)

## Virtual Runtime and Fair Scheduling Algorithm

The core fairness mechanism in CFS is the virtual runtime (vruntime), which represents the weighted amount of CPU time a task has consumed. Tasks with lower vruntime values are considered "less executed" and are prioritized for scheduling. The vruntime calculation accounts for task priority through nice values, where higher-priority tasks (lower nice values) accumulate vruntime more slowly, thus remaining eligible for scheduling longer.

The vruntime formula applied in this implementation:
- For default priority (nice = 0): `vruntime = init_vruntime + delta`
- For non-default priorities: `vruntime = init_vruntime + (delta * 1024) / weight`

Where `weight` is derived from predefined arrays `NICE2WEIGHT_POS` and `NICE2WEIGHT_NEG`, mapping nice values to scheduling weights following Linux conventions.

```mermaid
flowchart TD
Start([Start]) --> CalculateWeight["Calculate Scheduling Weight"]
CalculateWeight --> LoadNice["Load nice value"]
LoadNice --> CheckSign{"Nice >= 0?"}
CheckSign --> |Yes| UsePosTable["Use NICE2WEIGHT_POS"]
CheckSign --> |No| UseNegTable["Use NICE2WEIGHT_NEG"]
UsePosTable --> ComputeVruntime
UseNegTable --> ComputeVruntime
ComputeVruntime["Compute vruntime = init_vruntime + delta * 1024 / weight"] --> End([Return vruntime])
```

**Diagram sources**
- [cfs.rs](file://src/cfs.rs#L55-L63)

## CFScheduler Data Structure

The `CFScheduler<T>` struct serves as the central coordinator of the scheduling system, maintaining a `BTreeMap`-based ready queue that stores tasks ordered by their virtual runtime and unique identifier. This design choice provides efficient O(log n) insertion and removal operations while preserving ordering guarantees essential for fair scheduling.

Key fields of `CFScheduler`:
- `ready_queue`: `BTreeMap<(isize, isize), Arc<CFSTask<T>>>` storing entries keyed by (vruntime, taskid)
- `min_vruntime`: Optional atomic tracking the current minimum vruntime across all tasks
- `id_pool`: Atomic counter for generating unique task identifiers

The use of a tuple key `(vruntime, taskid)` ensures stable ordering even when multiple tasks have identical vruntime values, preventing arbitrary task selection and improving predictability.

```mermaid
classDiagram
class CFScheduler {
+ready_queue : BTreeMap<(isize, isize), Arc<CFSTask<T>>>
+min_vruntime : Option<AtomicIsize>
+id_pool : AtomicIsize
+new() : Self
+scheduler_name() : &'static str
}
class CFSTask {
+inner : T
+init_vruntime : AtomicIsize
+delta : AtomicIsize
+nice : AtomicIsize
+id : AtomicIsize
+get_weight() : isize
+get_vruntime() : isize
+set_vruntime(v : isize) : void
+set_priority(nice : isize) : void
+task_tick() : void
}
CFScheduler --> CFSTask : contains
```

**Diagram sources**
- [cfs.rs](file://src/cfs.rs#L103-L113)

## CFSTask Wrapper Implementation

The `CFSTask<T>` struct wraps the inner task data with metadata required for CFS operation. It maintains several atomic fields to support concurrent access patterns typical in scheduler implementations:

- `inner`: The wrapped task data of generic type T
- `init_vruntime`: Base virtual runtime value
- `delta`: Execution time counter incremented on each tick
- `nice`: Priority adjustment value in range [-20, 19]
- `id`: Unique identifier for stable sorting

The `get_vruntime()` method computes the effective virtual runtime by combining `init_vruntime` and `delta`, scaled by the task's scheduling weight. The `task_tick()` method increments the delta counter, advancing the task's accumulated execution time.

**Section sources**
- [cfs.rs](file://src/cfs.rs#L8-L81)

## BaseScheduler Trait Implementation

The `CFScheduler` implements the `BaseScheduler` trait, defining the fundamental scheduling operations:

### add_task()
Inserts a new task into the ready queue with initial vruntime set to the current minimum. The task receives a unique ID from the id pool and is inserted into the BTreeMap, after which the global min_vruntime is updated.

### pick_next_task()
Select