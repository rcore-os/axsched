
# Scheduler Algorithms

<cite>
**Referenced Files in This Document**   
- [fifo.rs](file://src/fifo.rs)
- [round_robin.rs](file://src/round_robin.rs)
- [cfs.rs](file://src/cfs.rs)
- [lib.rs](file://src/lib.rs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [FIFO Scheduler](#fifo-scheduler)
3. [Round-Robin Scheduler](#round-robin-scheduler)
4. [Completely Fair Scheduler (CFS)](#completely-fair-scheduler-cfs)
5. [Algorithm Comparison](#algorithm-comparison)

## Introduction
The axsched library implements three distinct scheduling algorithms: FIFO, Round-Robin, and Completely Fair Scheduler (CFS). Each algorithm follows a different scheduling philosophy and is designed for specific use cases. These schedulers share a common interface through the `BaseScheduler` trait, enabling consistent interaction patterns while maintaining algorithm-specific behaviors. The following sections detail each scheduler's implementation, performance characteristics, and ideal application scenarios.

## FIFO Scheduler

The FIFO (First-In-First-Out) scheduler implements a cooperative scheduling model where tasks are processed strictly in the order they arrive. As described in the documentation, when a task is added to the scheduler, it's placed at the end of the ready queue, and the next task to run is always taken from the head of the queue.

This scheduler uses a linked list (`linked_list_r4l::List`) as its underlying data structure for the ready queue, providing O(1) complexity for both enqueueing and dequeueing operations. Being cooperative, the FIFO scheduler does not perform any actions during timer ticks, meaning tasks must voluntarily yield control back to the scheduler.

The ready queue management follows a simple pattern: new tasks are appended to the tail via `add_task`, the next task is selected from the front via `pick_next_task`, and completed tasks are returned to the back of the queue via `put_prev_task`. Since this is a cooperative model, preemption is not supported, and priority adjustments have no effect on scheduling behavior.

```mermaid
flowchart TD
A["add_task(task)"] --> B["ready_queue.push_back(task)"]
C["pick_next_task()"] --> D["ready_queue.pop_front()"]
E["put_prev_task(prev)"] --> F["ready_queue.push_back(prev)"]
G["task_tick()"] --> H["return false (no reschedule)"]
```

**Diagram sources**
- [fifo.rs](file://src/fifo.rs#L40-L73)

**Section sources**
- [fifo.rs](file://src/fifo.rs#L1-L74)
- [lib.rs](file://src/lib.rs#L40-L60)

## Round-Robin Scheduler

The Round-Robin scheduler implements a preemptive scheduling algorithm with compile-time configurable time slices. Each task is assigned a time slice counter that decrements with every timer tick. When the counter reaches zero, the task is preempted and must be rescheduled.

Unlike the FIFO scheduler, this implementation uses `VecDeque` as the ready queue data structure. While this provides efficient O(1) operations for adding and removing tasks from the ends of the queue, task removal from arbitrary positions requires O(n) linear search, as evidenced by the implementation that iterates through the queue to find the matching task reference.

Each task is wrapped in an `RRTask` struct that contains both the inner task data and a thread-safe `time_slice` counter. The time slice value is set at compile time via the const generic parameter `MAX_TIME_SLICE`. During each timer tick, the `task_tick` method decrements the current task's time slice counter, returning true when preemption should occur (when the old value was ≤ 1).

The `put_prev_task` logic demonstrates sophisticated behavior: if a task is preempted but still has remaining time slice, it's placed at the front of the queue to continue execution; otherwise, its time slice is reset and it's placed at the back, ensuring fair rotation among tasks.

```mermaid
flowchart TD
A["add_task(task)"] --> B["ready_queue.push_back(task)"]
C["task_tick(current)"] --> D["decrement time_slice"]
D --> E{"time_slice ≤ 1?"}
E --> |Yes| F["return true (reschedule)"]
E --> |No| G["return false"]
H["put_prev_task(prev, preempt)"] --> I{"preempt && time_slice > 0?"}
I --> |Yes| J["push_front(prev)"]
I --> |No| K["reset_time_slice(); push_back(prev)"]
```

**Diagram sources**
- [round_robin.rs](file://src/round_robin.rs#L80-L118)

**Section sources**
- [round_robin.rs](file://src/round_robin.rs#L1-L119)
- [lib.rs](file://src/lib.rs#L40-L60)

## Completely Fair Scheduler (CFS)

The Completely Fair Scheduler (CFS) implements a virtual-runtime based fair scheduling algorithm inspired by the Linux kernel's CFS. It uses a `BTreeMap` to store tasks ordered by their virtual runtime (vruntime) and task ID, ensuring O(log n) complexity for insertion, removal, and selection operations.

Each task is represented by a `CFSTask` that maintains several atomic values: `init_vruntime` (initial virtual runtime), `delta` (execution time increment), `nice` (priority level), and `id` (unique identifier). The virtual runtime calculation accounts for task priority through a weighting system derived from Linux's scheduler, where lower nice values (higher priority) result in slower vruntime accumulation.

When a task is added via `add_task`, it inherits the current minimum vruntime from the scheduler's `min_vruntime` field, ensuring newly created tasks don't have an unfair advantage. The `pick_next_task` method always selects the task with the smallest vruntime (using `pop_first` on the BTreeMap), promoting fairness across all runnable tasks.

The `task_tick` implementation increments the current task's delta time and checks whether its vruntime exceeds the minimum vruntime of other tasks. If so, it triggers a rescheduling decision, allowing higher-priority or longer-waiting tasks to execute. Priority adjustments via `set_priority` modify the task's nice value within the valid range [-20, 19], immediately affecting its future vruntime accumulation rate.

```mermaid
flowchart TD
A["add_task(task)"] --> B["inherit min_vruntime"]
B --> C["assign unique task ID"]
C --> D["insert into BTreeMap (vruntime, id)"]
D --> E["update min_vruntime if needed"]
F["pick_next_task()"] --> G["pop_first() from BTreeMap"]
H["task_tick(current)"] --> I["increment delta"]
I --> J["check vruntime > min_vruntime?"]
J --> K["return reschedule decision"]
L["set_priority(task, prio)"] --> M{"valid range [-20,19]?"}
M --> |Yes| N["update nice value"]
M --> |No| O["return false"]
```

**Diagram sources**
- [cfs.rs](file://src/cfs.rs#L125-L198)

**Section sources**
- [cfs.rs](file://src/cfs.rs#L1-L200)
- [lib.rs](file://src/lib.rs#L40-L60)

## Algorithm Comparison

The three scheduler algorithms present distinct trade-offs in terms of complexity, memory usage, and scheduling fairness:

| **Characteristic** | **FIFO** | **Round-Robin** | **CFS** |
|-------------------|---------|----------------|--------|
| **Scheduling Philosophy** | Strict arrival order | Time-sliced rotation | Virtual runtime fairness |
| **Preemption Support** | No (cooperative) | Yes (timer-based) | Yes (vruntime-based) |
| **Ready Queue Structure** | Linked List | VecDeque | BTreeMap |
| **Add Task Complexity** | O(1) | O(1) | O(log n) |
| **Remove Task Complexity** | O(1) | O(n) | O(log n) |
| **Pick Next Task Complexity** | O(1) | O(1) | O(log n) |
| **Memory Overhead per Task** | Minimal | Time slice counter | vruntime, delta, nice, id |
| **Priority Support** | No | No |