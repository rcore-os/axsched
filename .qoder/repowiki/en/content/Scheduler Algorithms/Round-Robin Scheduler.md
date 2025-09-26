# Round-Robin Scheduler

<cite>
**Referenced Files in This Document**   
- [round_robin.rs](file://src/round_robin.rs)
- [lib.rs](file://src/lib.rs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Core Components](#core-components)
3. [Architecture Overview](#architecture-overview)
4. [Detailed Component Analysis](#detailed-component-analysis)
5. [Performance Considerations](#performance-considerations)

## Introduction
The Round-Robin Scheduler (RRScheduler) in axsched implements a preemptive scheduling algorithm designed for fair task execution in time-sharing systems. This scheduler ensures that all tasks of equal priority receive an equal share of CPU time by using a compile-time configurable time slice mechanism through Rust's const generics. The implementation leverages a VecDeque-based ready queue to manage runnable tasks and employs atomic operations to track time slice expiration. Each task is wrapped in an RRTask structure that maintains a countdown timer, which decrements on each timer tick until the task must yield to others. This approach provides predictable scheduling behavior while maintaining simplicity in implementation.

## Core Components
The core components of the Round-Robin Scheduler include the RRScheduler struct that manages the ready queue of tasks and the RRTask wrapper that tracks individual task state. The scheduler uses a first-in-first-out discipline with preemption based on time slice expiration. Tasks are added to the back of the queue and selected from the front for execution. When a task's time slice expires, it is either placed at the front or back of the queue depending on whether it was preempted. The const generic parameter N defines the time quantum in ticks, allowing compile-time configuration of scheduling behavior without runtime overhead.

**Section sources**
- [round_robin.rs](file://src/round_robin.rs#L9-L118)

## Architecture Overview
```mermaid
graph TB
subgraph "Round-Robin Scheduler"
direction LR
Scheduler[RRScheduler] --> Queue[VecDeque<Arc<RRTask>>]
Scheduler --> Timer[Tick Handler]
Task[RRTask] --> Counter[AtomicIsize Time Slice]
Task --> Inner[Inner Task Data]
end
Client[Task Manager] --> Add[add_task()]
Client --> Pick[pick_next_task()]
Client --> Put[put_prev_task()]
Client --> Tick[task_tick()]
Add --> Scheduler
Pick --> Scheduler
Put --> Scheduler
Tick --> Scheduler
Scheduler --> Task
```

**Diagram sources**
- [round_robin.rs](file://src/round_robin.rs#L57-L65)
- [round_robin.rs](file://src/round_robin.rs#L9-L11)

## Detailed Component Analysis

### RRTask Wrapper Analysis
The RRTask struct wraps any task type T with a time slice counter implemented using AtomicIsize for thread-safe access. The const generic parameter MAX_TIME_SLICE determines the initial value of this counter, establishing the time quantum for task execution. When a new RRTask is created, its time slice is initialized to the compile-time constant value. The wrapper provides methods to check the current time slice value and reset it to its maximum value when needed. Through Deref implementation, the wrapper allows transparent access to the inner task data, maintaining ergonomics while adding scheduling metadata.

```mermaid
classDiagram
class RRTask {
+inner : T
-time_slice : AtomicIsize
+new(inner : T) : Self
+inner() : &T
-time_slice() : isize
-reset_time_slice()
}
RRTask --> "wraps" T : contains
RRTask ..> AtomicIsize : uses
```

**Diagram sources**
- [round_robin.rs](file://src/round_robin.rs#L9-L30)

### BaseScheduler Trait Implementation
#### add_task() Method
The add_task method enqueues incoming tasks at the back of the VecDeque ready queue, following FIFO ordering principles. This operation has O(1) amortized complexity due to VecDeque's efficient push_back implementation. New tasks receive a full time slice automatically through their RRTask wrapper initialization.

[SPEC SYMBOL](file://src/round_robin.rs#L90-L92)

#### pick_next_task() Method
The pick_next_task method removes and returns the task at the front of the ready queue, giving it CPU access. This operation also has O(1) complexity via VecDeque's pop_front method. If no tasks are available, it returns None, indicating system idleness.

[SPEC SYMBOL](file://src/round_robin.rs#L94-L96)

#### put_prev_task() Method
The put_prev_task method handles task reinsertion after execution. If a task still has remaining time slice and was preempted, it goes to the front of the queue for immediate continuation. Otherwise, its time slice is reset and it's placed at the back, ensuring fairness across all tasks.

```mermaid
flowchart TD
Start([put_prev_task]) --> CheckTimeSlice{time_slice > 0?}
CheckTimeSlice --> |Yes| CheckPreempt{preempt?}
CheckTimeSlice --> |No| ResetAndBack[reset_time_slice; push_back]
CheckPreempt --> |Yes| Front[push_front]
CheckPreempt --> |No| ResetAndBack
Front --> End
ResetAndBack --> End
```

**Diagram sources**
- [round_robin.rs](file://src/round_robin.rs#L97-L104)

#### task_tick() Method
The task_tick method implements the core preemption logic by decrementing the current task's time slice counter atomically. It returns true when the time slice expires (counter reaches zero), signaling the need for rescheduling. The use of fetch_sub with Release ordering ensures memory consistency across threads.

```mermaid
sequenceDiagram
participant Timer as Timer Interrupt
participant Scheduler as RRScheduler
participant Current as Current Task
Timer->>Scheduler : task_tick(current)
Scheduler->>Current : fetch_sub(1)
Current-->>Scheduler : old_slice value
Scheduler-->>Timer : return old_slice <= 1
```

**Diagram sources**
- [round_robin.rs](file://src/round_robin.rs#L105-L108)

## Performance Considerations
The Round-Robin Scheduler achieves O(1) average-case performance for most operations through VecDeque's efficient implementation. The ready queue benefits from cache locality due to contiguous memory storage, enhancing performance in high-frequency scheduling scenarios. However, the remove_task operation has O(n) complexity due to linear search requirements, representing a potential bottleneck in workloads requiring frequent task removal. The const generic time slice parameter eliminates runtime configuration overhead while enabling compile-time optimization. The atomic operations used for time slice management ensure thread safety without locks, minimizing contention in multi-core environments. Ideal use cases include general-purpose time-sharing systems where fairness among equal-priority tasks is paramount, though the fixed time slice may not suit latency-sensitive applications requiring dynamic adjustment.

**Section sources**
- [round_robin.rs](file://src/round_robin.rs#L52-L55)
- [round_robin.rs](file://src/round_robin.rs#L105-L108)