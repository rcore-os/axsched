# Core Concepts

<cite>
**Referenced Files in This Document**   
- [lib.rs](file://src/lib.rs)
- [fifo.rs](file://src/fifo.rs)
- [round_robin.rs](file://src/round_robin.rs)
- [cfs.rs](file://src/cfs.rs)
</cite>

## Table of Contents
1. [BaseScheduler Trait: The Central Abstraction](#basescheduler-trait-the-central-abstraction)
2. [Generic Programming Model](#generic-programming-model)
3. [Task Wrapper Pattern and Deref Delegation](#task-wrapper-pattern-and-deref-delegation)
4. [Core Scheduler Methods](#core-scheduler-methods)
5. [Cooperative vs Preemptive Scheduling](#cooperative-vs-preemptive-scheduling)
6. [Atomic Operations and Thread Safety](#atomic-operations-and-thread-safety)

## BaseScheduler Trait: The Central Abstraction

The `BaseScheduler` trait serves as the foundational interface that unifies all scheduling algorithms within axsched. By defining a common set of methods, it enables polymorphic access to different scheduler implementations while maintaining consistent behavior across the system.

This trait abstracts the essential operations required for task management, allowing users to interact with various schedulers through a uniform API regardless of their underlying algorithmic differences. The type parameter `SchedItem` represents the scheduled entities—typically wrapped task structures—that the scheduler manages.

**Section sources**
- [lib.rs](file://src/lib.rs#L15-L60)

## Generic Programming Model

axsched employs a generic programming model where schedulers are parameterized over arbitrary task types `T`. This design allows the scheduling framework to be completely agnostic to the actual task data structure, making it highly reusable across different contexts and applications.

Each scheduler implementation wraps the generic type `T` within a specialized task wrapper (e.g., `FifoTask<T>`, `RRTask<T, S>`, `CFSTask<T>`), adding scheduling-specific metadata while preserving the original task data. This approach decouples scheduling logic from application-specific task details, promoting separation of concerns and code reuse.

The generic model is evident in the struct definitions of all schedulers, which maintain collections of wrapped tasks containing references to the original task data. This enables the framework to handle any task type that satisfies the basic requirements of being shareable between threads (via `Arc`) and dereferenceable to access inner data.

**Section sources**
- [fifo.rs](file://src/fifo.rs#L28-L34)
- [round_robin.rs](file://src/round_robin.rs#L57-L63)
- [cfs.rs](file://src/cfs.rs#L139-L145)

## Task Wrapper Pattern and Deref Delegation

axsched implements a wrapper pattern where each scheduling algorithm defines its own task wrapper struct that encapsulates both the original task data and scheduling metadata. These wrappers—`FifoTask`, `RRTask`, and `CFSTask`—follow a consistent design principle: they contain the inner task data and additional fields required for the specific scheduling algorithm.

A key aspect of this pattern is the implementation of the `Deref` trait, which allows transparent access to the inner task data. When code interacts with a wrapped task, the `Deref` implementation automatically delegates method calls and field accesses to the contained `inner` field, creating the illusion that operations are being performed directly on the original task.

This delegation mechanism simplifies client code by eliminating the need for explicit unwrapping or accessor methods when working with task data, while still providing the scheduler with access to its internal metadata through dedicated methods on the wrapper itself.

```mermaid
classDiagram
class FifoTask {
+inner T
}
class RRTask {
+inner T
-time_slice AtomicIsize
+new(inner : T) RRTask
+time_slice() isize
+reset_time_slice() void
+inner() &T
}
class CFSTask {
+inner T
-init_vruntime AtomicIsize
-delta AtomicIsize
-nice AtomicIsize
-id AtomicIsize
+new(inner : T) CFSTask
+get_weight() isize
+get_vruntime() isize
+set_vruntime(v : isize) void
+set_priority(nice : isize) void
+task_tick() void
+inner() &T
}
FifoTask --> T : contains
RRTask --> T : contains
CFSTask --> T : contains
RRTask ..> Deref : implements
CFSTask ..> Deref : implements
```

**Diagram sources**
- [fifo.rs](file://src/fifo.rs#L10-L18)
- [round_robin.rs](file://src/round_robin.rs#L10-L55)
- [cfs.rs](file://src/cfs.rs#L10-L75)

**Section sources**
- [fifo.rs](file://src/fifo.rs#L10-L18)
- [round_robin.rs](file://src/round_robin.rs#L10-L55)
- [cfs.rs](file://src/cfs.rs#L10-L75)

## Core Scheduler Methods

The `BaseScheduler` trait defines several fundamental methods that govern task lifecycle management and scheduling decisions:

### init()
Initializes the scheduler state. While currently a no-op in all implementations, this method provides a hook for future initialization logic that might be required before the scheduler becomes operational.

### add_task()
Inserts a new task into the ready queue. The placement strategy varies by scheduler: FIFO places tasks at the end of a linked list, Round-Robin appends to a deque, and CFS inserts according to virtual runtime ordering.

### pick_next_task()
Selects and removes the next task to execute from the ready queue. Returns `None` when no runnable tasks exist. This method represents the core scheduling decision point.

### put_prev_task()
Returns a previously running task back to the ready queue. The `preempt` parameter indicates whether the task was interrupted by another task, influencing its reinsertion position—particularly relevant in preemptive schedulers like Round-Robin.

### task_tick()
Advances scheduler state during periodic timer interrupts. Returns `true` if rescheduling should occur. This method implements time-based scheduling policies, such as time slice expiration in Round-Robin.

### set_priority()
Modifies a task's priority level. Currently only supported in the CFS scheduler, which uses Linux-style nice values ranging from -20 to 19. Returns `false` for invalid priority values.

```mermaid
sequenceDiagram
participant App as Application
participant Scheduler as BaseScheduler
participant Task as SchedItem
App->>Scheduler : add_task(task)
App->>Scheduler : pick_next_task()
Scheduler-->>App : Some(task)
App->>Scheduler : task_tick(current)
alt Reschedule needed
Scheduler-->>App : true
App->>Scheduler : pick_next_task()
else No reschedule
Scheduler-->>App : false
end
App->>Scheduler : put_prev_task(prev, preempt)
```

**Diagram sources**
- [lib.rs](file://src/lib.rs#L25-L60)

**Section sources**
- [lib.rs](file://src/lib.rs#L25-L60)
- [fifo.rs](file://src/fifo.rs#L55-L85)
- [round_robin.rs](file://src/round_robin.rs#L85-L115)
- [cfs.rs](file://src/cfs.rs#L125-L165)

## Cooperative vs Preemptive Scheduling

axsched demonstrates both cooperative and preemptive scheduling paradigms through its different implementations:

The `FifoScheduler` represents a purely cooperative model where tasks voluntarily yield control. Its `task_tick` method always returns `false`, indicating that timer ticks do not trigger automatic rescheduling. Tasks remain in execution until they explicitly relinquish control via `put_prev_task`.

In contrast, the `RRScheduler` implements preemptive scheduling using time slices. Each task has an associated counter initialized to `MAX_TIME_SLICE` that decrements on every timer tick. When the counter reaches zero, `task_tick` returns `true`, forcing a context switch regardless of the task's willingness to yield. The `put_prev_task` method handles preemption by potentially placing interrupted tasks at the front of the queue to preserve some execution time.

The `CFScheduler` combines elements of both approaches, using virtual runtime calculations to determine fairness while still respecting timer-driven preemption based on vruntime comparisons against the minimum in the system.

```mermaid
flowchart TD
Start([Scheduler Type]) --> TypeDecision{"Cooperative or\nPreemptive?"}
TypeDecision --> |Cooperative| FIFO[FifoScheduler]
TypeDecision --> |Preemptive| RR[RRScheduler]
TypeDecision --> |Hybrid| CFS[CFScheduler]
FIFO --> TickBehavior1["task_tick(): returns false"]
FIFO --> Yield["Tasks yield voluntarily"]
RR --> TimeSlice["Maintains time_slice counter"]
RR --> Decrement["Decrements on each tick"]
RR --> ZeroCheck{"Counter == 0?"}
ZeroCheck --> |Yes| Preempt["Forces reschedule"]
ZeroCheck --> |No| Continue["Continues execution"]
CFS --> VRuntime["Tracks virtual runtime"]
CFS --> Comparison["Compares with min_vruntime"]
CFS --> Preemption{"vruntime > min?"}
Preemption --> |Yes| Reschedule["Triggers reschedule"]
Preemption --> |No| ContinueExecution["Continues execution"]
style FIFO fill:#f9f,stroke:#333
style RR fill:#bbf,stroke:#333
style CFS fill:#f96,stroke:#333
```

**Diagram sources**
- [fifo.rs](file://src/fifo.rs#L50-L60)
- [round_robin.rs](file://src/round_robin.rs#L65-L115)
- [cfs.rs](file://src/cfs.rs#L150-L165)

**Section sources**
- [fifo.rs](file://src/fifo.rs#L50-L60)
- [round_robin.rs](file://src/round_robin.rs#L65-L115)
- [cfs.rs](file://src/cfs.rs#L150-L165)

## Atomic Operations and Thread Safety

To ensure thread safety in concurrent environments, axsched leverages Rust's atomic types from `core::sync::atomic`. All task wrapper structs use `AtomicIsize` for their internal counters and metadata fields, enabling safe shared access across threads without requiring mutexes or other locking mechanisms.

The `CFSTask` struct exemplifies this approach with multiple atomic fields: `init_vruntime`, `delta`, `nice`, and `id`. These are manipulated using appropriate memory ordering constraints (`Acquire` for loads, `Release` for stores) to prevent data races while maintaining performance.

All scheduler implementations wrap task instances in `Arc` (Atomically Reference Counted), allowing multiple owners across threads while ensuring proper cleanup when the last reference is dropped. Combined with atomic operations on task metadata, this creates a fully thread-safe scheduling framework suitable for multi-core systems.

The use of lock-free data structures further enhances concurrency: `FifoScheduler` uses a lock-free linked list, `RRScheduler` employs a `VecDeque` wrapped in `Arc`, and `CFScheduler` utilizes a `BTreeMap` with atomic coordination for minimum vruntime tracking.

**Section sources**
- [cfs.rs](file://src/cfs.rs#L10-L85)
- [round_robin.rs](file://src/round_robin