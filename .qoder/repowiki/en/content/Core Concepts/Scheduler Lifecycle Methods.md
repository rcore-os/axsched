
# Scheduler Lifecycle Methods

<cite>
**Referenced Files in This Document**   
- [lib.rs](file://src/lib.rs)
- [fifo.rs](file://src/fifo.rs)
- [round_robin.rs](file://src/round_robin.rs)
- [cfs.rs](file://src/cfs.rs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Core Lifecycle Methods Overview](#core-lifecycle-methods-overview)
3. [Method: init()](#method-init)
4. [Method: add_task()](#method-add_task)
5. [Method: pick_next_task()](#method-pick_next_task)
6. [Method: put_prev_task()](#method-put_prev_task)
7. [Method: task_tick()](#method-task_tick)
8. [Method: set_priority()](#method-set_priority)
9. [Scheduling Loop Sequence](#scheduling-loop-sequence)
10. [Thread Safety and Atomic Operations](#thread-safety-and-atomic-operations)
11. [Debugging Strategies](#debugging-strategies)

## Introduction
This document provides a comprehensive analysis of the core lifecycle methods defined in the `BaseScheduler` trait across different scheduler implementations in the axsched library. The analysis covers FIFO, Round-Robin, and Completely Fair Scheduler (CFS) implementations, detailing their semantic differences, behavioral expectations, and implementation specifics.

**Section sources**
- [lib.rs](file://src/lib.rs#L25-L59)

## Core Lifecycle Methods Overview
The `BaseScheduler` trait defines six essential lifecycle methods that govern task scheduling behavior:
- `init()`: Initializes scheduler state
- `add_task()`: Adds a new runnable task to the ready queue
- `pick_next_task()`: Selects and removes the next task to execute
- `put_prev_task()`: Returns a previously running task to the ready queue
- `task_tick()`: Advances scheduler state on timer interrupts
- `set_priority()`: Modifies task priority with scheduler-specific semantics

These methods form the foundation of the scheduling loop and exhibit different behaviors across scheduler types based on their scheduling policies.

```mermaid
flowchart TD
A["Scheduler Initialization"] --> B["Add Tasks"]
B --> C["Pick Next Task"]
C --> D{"Task Running?"}
D --> |Yes| E["Process Timer Tick"]
E --> F["Check Reschedule"]
F --> |Required| G["Put Previous Task"]
G --> C
F --> |Not Required| D
D --> |Completed| H["Remove Task"]
H --> I["Continue Scheduling"]
I --> C
```

**Diagram sources**
- [lib.rs](file://src/lib.rs#L25-L59)

## Method: init()
The `init()` method initializes the internal state of the scheduler. In all current implementations, this method is a no-op as schedulers are initialized through their constructors.

For all scheduler types:
- **FIFO**: No initialization needed beyond constructor
- **Round-Robin**: Time slice counters are initialized in task creation
- **CFS**: Minimum virtual runtime tracking begins when first task is added

The method signature requires mutable access to allow future extensions without breaking compatibility.

**Section sources**
- [fifo.rs](file://src/fifo.rs#L42)
- [round_robin.rs](file://src/round_robin.rs#L77)
- [cfs.rs](file://src/cfs.rs#L126)

## Method: add_task()
The `add_task()` method inserts a new task into the ready queue according to the scheduler's policy:

### FIFO Scheduler
Tasks are appended to the end of a linked list ready queue, maintaining arrival order:
```mermaid
flowchart LR
A["New Task"] --> B["Append to Ready Queue Tail"]
```

### Round-Robin Scheduler
Tasks are added to the back of a VecDeque, preserving FIFO ordering while enabling time-slice management:
```mermaid
flowchart LR
A["New Task"] --> B["Push to VecDeque Back"]
```

### CFS Scheduler
Tasks are inserted into a BTreeMap ordered by virtual runtime (vruntime) and task ID, ensuring fair scheduling:
```mermaid
flowchart LR
A["Calculate Initial vruntime"] --> B["Insert into BTreeMap"]
B --> C["Update min_vruntime if needed"]
```

All implementations return immediately after insertion with no error conditions.

**Section sources**
- [fifo.rs](file://src/fifo.rs#L44)
- [round_robin.rs](file://src/round_robin.rs#L79)
- [cfs.rs](file://src/cfs.rs#L128)

## Method: pick_next_task()
The `pick_next_task()` method selects and removes the highest priority task from the ready queue:

### FIFO Scheduler
Removes and returns the task at the front of the linked list (oldest task):
```mermaid
flowchart LR
A["Pop Front from List"] --> B["Return Task or None"]
```

### Round-Robin Scheduler
Dequeues the task from the front of the VecDeque:
```mermaid
flowchart LR
A["Pop Front from VecDeque"] --> B["Return Task or None"]
```

### CFS Scheduler
Extracts the task with minimum vruntime from the BTreeMap:
```mermaid
flowchart LR
A["Find First Entry in BTreeMap"] --> B["Remove and Return Task"]
B --> C["Update min_vruntime"]
```

All implementations return `None` when the ready queue is empty, indicating no runnable tasks.

**Section sources**
- [fifo.rs](file://src/fifo.rs#L52)
- [round_robin.rs](file://src/round_robin.rs#L91)
- [cfs.rs](file://src/cfs.rs#L160)

## Method: put_prev_task()
The `put_prev_task()` method returns a previously running task to the ready queue, with behavior varying significantly by scheduler type and preemption status:

### FIFO Scheduler
Always appends the task to the end of the ready queue regardless of preemption:
```mermaid
flowchart LR
A["Previous Task"] --> B["Append to Queue End"]
```

### Round-Robin Scheduler
Conditional placement based on preemption and remaining time slice:
```mermaid
flowchart TD
A["put_prev_task(prev, preempt)"] --> B{"preempt && time_slice > 0?"}
B --> |Yes| C["Push Front"]
B --> |No| D["Reset Time Slice"]
D --> E["Push Back"]
```

This allows recently preempted tasks with remaining quantum to retain priority.

### CFS Scheduler
Reinserts the task with updated vruntime and new task ID:
```mermaid
flowchart LR
A["Generate New Task ID"] --> B["Update vruntime"]
B --> C["Insert into BTreeMap"]
```

The task competes fairly based on its accumulated execution time.

**Section sources**
- [fifo.rs](file://src/fifo.rs#L56)
- [round_robin.rs](file://src/round_robin.rs#L95)
- [cfs.rs](file://src/cfs.rs#L168)

## Method: task_tick()
The `task_tick()` method advances scheduler state on each timer interrupt and determines if rescheduling is required:

### FIFO Scheduler
Returns `false` unconditionally as it's a cooperative scheduler with no preemption:
```mermaid
flowchart LR
A["task_tick()"] --> B["Return false"]
```

### Round-Robin Scheduler
Decrements the current task's time slice counter and triggers rescheduling when exhausted:
```mermaid
flowchart TD
A["Decrement time_slice"] --> B{"Time slice <= 1?"}
B --> |Yes| C["Return true"]
B --> |No| D["Return false"]
```

Uses atomic operations for thread safety in preemptive contexts.

### CFS Scheduler
Increments the task's delta runtime and checks if it exceeds the minimum vruntime:
```mermaid
flowchart TD
A["Increment delta"] --> B{"Ready queue empty?"}
B --> |Yes| C["Return false"]
B --> |No| D{"current.vruntime > min_vruntime?"}
D --> |Yes| E["Return true"]
D --> |No| F["Return false"]
```

Implements fair scheduling by comparing virtual runtimes.

**Section sources**
- [fifo.rs](file://src/fifo.rs#L60)
- [round_robin.rs](file://src/round_robin.rs#L104)
- [cfs.rs](file://src/cfs.rs#L175)

## Method: set_priority()
The `set_priority()` method modifies task priority with scheduler-specific semantics:

### FIFO Scheduler
Always returns