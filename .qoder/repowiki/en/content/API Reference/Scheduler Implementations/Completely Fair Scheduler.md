
# Completely Fair Scheduler

<cite>
**Referenced Files in This Document **   
- [cfs.rs](file://src/cfs.rs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Core Components](#core-components)
3. [Virtual Runtime Model](#virtual-runtime-model)
4. [Task Management Operations](#task-management-operations)
5. [Performance Characteristics](#performance-characteristics)
6. [Comparison with Other Schedulers](#comparison-with-other-schedulers)
7. [Configuration and Limitations](#configuration-and-limitations)

## Introduction
The Completely Fair Scheduler (CFS) implementation provides a preemptive scheduling algorithm inspired by the Linux CFS design. It aims to achieve fair CPU time distribution among tasks through a virtual runtime (vruntime) accounting system. The scheduler uses a BTreeMap-based ready queue sorted by vruntime values, ensuring that tasks with the minimum accumulated virtual runtime are selected next, thus providing fairness in CPU allocation.

**Section sources**
- [cfs.rs](file://src/cfs.rs#L0-L42)
- [cfs.rs](file://src/cfs.rs#L76-L129)

## Core Components

### CFSTask Structure
The `CFSTask<T>` struct serves as the task wrapper for the CFS scheduler, containing essential fields for scheduling decisions:
- `inner`: Wrapped task data of generic type T
- `init_vruntime`: Atomic counter for initial virtual runtime base
- `delta`: Atomic counter tracking current execution time delta
- `nice`: Atomic counter representing task priority (niceness value)
- `id`: Atomic identifier for task uniqueness

The task implements Deref pattern for seamless access to inner data while maintaining scheduling metadata separately.

### CFScheduler Implementation
The `CFScheduler<T>` struct manages the scheduling logic with three primary components:
- `ready_queue`: BTreeMap keyed by (vruntime, taskid) tuples, enabling O(log n) insertion and selection
- `min_vruntime`: Optional atomic tracker for global minimum virtual runtime
- `id_pool`: Atomic counter generating unique task identifiers

The scheduler implements the BaseScheduler trait, providing standard scheduling operations while maintaining fairness through vruntime accounting.

**Section sources**
- [cfs.rs](file://src/cfs.rs#L0-L42)
- [cfs.rs](file://src/cfs.rs#L76-L129)

## Virtual Runtime Model

### vruntime Calculation
The scheduler employs a Linux-inspired vruntime model where each task's virtual runtime is calculated based on its nice value and execution time. The calculation differs based on priority:

For normal priority tasks (nice = 0):
```
vruntime = init_vruntime + delta
```

For non-normal priority tasks:
```
vruntime = init_vruntime + (delta * 1024) / weight
```

Where weight is determined by the nice value using precomputed arrays `NICE2WEIGHT_POS` and `NICE2WEIGHT_NEG`, mirroring Linux kernel's scheduling weights. The nice value range spans from -20 to +19, with lower values indicating higher priority.

```mermaid
flowchart TD
Start["get_vruntime()"] --> CheckNice{"nice == 0?"}
CheckNice --> |Yes| NormalCalc["vruntime = init_vruntime + delta"]
CheckNice --> |No| WeightLookup["weight = NICE2WEIGHT[nice]"]
WeightLookup --> PriorityCalc["vruntime = init_vruntime + (delta * 1024) / weight"]
NormalCalc --> Return
PriorityCalc --> Return
Return["Return vruntime"]
```

**Diagram sources **
- [cfs.rs](file://src/cfs.rs#L38-L81)

### Priority and Weight Mapping
The scheduler uses two constant arrays to map nice values to scheduling weights, directly inspired by Linux kernel implementation:
- `NICE2WEIGHT_POS`: Maps nice values 0-19 to decreasing weights (1024 to 15)
- `NICE2WEIGHT_NEG`: Maps nice values -20 to -1 to increasing weights (1024 to 88761)

This creates a non-linear relationship between nice values and scheduling weights, where small changes in nice value at extreme ends have larger impacts on scheduling behavior.

**Section sources**
- [cfs.rs](file://src/cfs.rs#L22-L25)
- [cfs.rs](file://src/cfs.rs#L45-L47)

## Task Management Operations

### Constructor and Initialization
The `CFScheduler::new()` constructor initializes an empty scheduler with:
- Empty BTreeMap ready queue
- None for min_vruntime (lazy initialization)
- id_pool starting at 0

The constructor is marked as const, allowing compile-time initialization when possible.

```mermaid
sequenceDiagram
participant User
participant Scheduler
User->>Scheduler : new()
Scheduler->>Scheduler : Initialize ready_queue (empty)
Scheduler->>Scheduler : Set min_vruntime to None
Scheduler->>Scheduler : Initialize id_pool to 0
Scheduler-->>User : Return CFScheduler instance
```

**Diagram sources **
- [cfs.rs](file://src/cfs.rs#L76-L129)

### set_priority Operation
The `set_priority()` method adjusts a task's scheduling priority by modifying its nice value. When priority is changed:
1. Current effective vruntime is captured
2. init_vruntime is updated to current vruntime
3. delta is reset to 0
4. nice value is updated

This approach maintains scheduling fairness by preserving the task's accumulated scheduling debt while resetting its future execution accounting under the new priority.

```mermaid
flowchart TD
Start["set_priority(nice)"] --> Validate{"Valid nice range?<br/>(-20 to 19)"}
Validate --> |No| ReturnFalse["Return false"]
Validate --> |Yes| GetCurrentVR["Get current vruntime"]
GetCurrentVR --> UpdateInit["Set init_vruntime = current vruntime"]
UpdateInit --> ResetDelta["Reset delta to 0"]
ResetDelta --> SetNice["Set nice value"]
SetNice --> ReturnTrue["Return true"]
```

**Diagram sources **
- [cfs.rs](file://src/cfs.rs#L38-L81)
- [cfs.rs](file://src/cfs.rs#L158-L198)

### task_tick and Rebalancing
The `task_tick()` operation advances the scheduler state on each timer tick:
1. Increments the current task's delta by 1
2. Checks if rebalancing is needed by comparing current vruntime with min_vruntime
3. Returns true if current task should be preempted

Rebalancing occurs when the current task's vruntime exceeds the minimum vruntime in the ready queue, ensuring no task monopolizes CPU time.

```mermaid
sequenceDiagram
participant Timer
participant CurrentTask
participant Scheduler
Timer->>Scheduler : task_tick(current)
Scheduler->>CurrentTask : task_tick()
CurrentTask->>CurrentTask : delta.fetch_add(1)
CurrentTask-->>Scheduler :
Scheduler->>Scheduler : Compare current.get_vruntime()<br/>with min_vruntime
alt current > min
Scheduler-->>Timer : Return true (rebalance)
else
Scheduler-->>Timer : Return false (continue)
end
```

**Diagram sources **
- [cfs.rs](file://src/cfs.rs#L76-L129)
- [cfs.rs](file://src/cfs.rs#L158-L198)

### pick_next_task Selection
The `pick_next_task()` method selects the task with minimum vruntime in O(log n) time using BTreeMap's ordered nature:
1. Uses `pop_first()` to extract the lowest vruntime task
2. Returns the task or None if queue is empty

The BTreeMap key combines (vruntime, taskid) to ensure uniqueness even when multiple tasks have identical vruntime values.

```mermaid
flowchart TD
    Start["pick_next_task()"] --> CheckEmpty{"Ready queue empty?"}
    CheckEmpty -->|Yes| ReturnNone["Return None"]
    CheckEmpty -->|No| PopFirst["Pop first entry from ready_queue"]
    PopFirst --> ExtractTask["Extract