# Performance Considerations

<cite>
**Referenced Files in This Document**  
- [fifo.rs](file://src/fifo.rs)
- [cfs.rs](file://src/cfs.rs)
- [round_robin.rs](file://src/round_robin.rs)
- [tests.rs](file://src/tests.rs)
</cite>

## Time and Space Complexity Analysis

The `axsched` library implements three distinct scheduling algorithms, each with unique performance characteristics in terms of time complexity, space efficiency, and cache behavior.

### FIFO Scheduler: O(1) Enqueue/Dequeue with Linked List

The `FifoScheduler` leverages a lock-free linked list (`linked_list_r4l`) to achieve optimal enqueue and dequeue operations with **O(1)** time complexity. As a cooperative scheduler, it does not preempt tasks on timer ticks, making it ideal for workloads where task cooperation is guaranteed.

Key operations:
- `add_task`: O(1) — appends to the tail of the linked list
- `pick_next_task`: O(1) — removes from the head of the list
- `remove_task`: O(1) — uses pointer-based removal via unsafe access
- `put_prev_task`: O(1) — reinserts at the end of the queue

This design ensures constant-time scheduling decisions, making it highly efficient for simple cooperative multitasking scenarios.

**Section sources**
- [fifo.rs](file://src/fifo.rs#L0-L74)

### CFScheduler: O(log n) Operations via BTreeMap

The `CFScheduler` implements a Completely Fair Scheduler inspired by Linux's CFS, using a `BTreeMap` to maintain tasks sorted by virtual runtime (vruntime). This enables fairness-aware scheduling but introduces logarithmic complexity for core operations.

Key operations:
- `add_task`: O(log n) — insertion into ordered map based on (vruntime, taskid)
- `pick_next_task`: O(log n) — extraction of minimum vruntime task
- `remove_task`: O(log n) — lookup and removal by vruntime and task ID
- `put_prev_task`: O(log n) — reinsertion after updating vruntime

The use of atomic operations for vruntime tracking ensures thread safety but adds overhead per tick. The scheduler dynamically adjusts the global `min_vruntime` to prevent overflow and maintain precision.

**Section sources**
- [cfs.rs](file://src/cfs.rs#L0-L199)

### RRScheduler: O(1) Amortized Operations with VecDeque

The `RRScheduler` employs a `VecDeque` as its ready queue, enabling **O(1)** amortized time complexity for most operations due to contiguous memory layout and efficient push/pop operations at both ends.

Key operations:
- `add_task`: O(1) amortized — push to back
- `pick_next_task`: O(1) — pop from front
- `put_prev_task`: O(1) — push to front (if preempted) or back (after reset)
- `task_tick`: O(1) — atomic decrement of time slice counter

However, `remove_task` has **O(n)** complexity due to linear search required to locate the task by pointer equality before removal. This represents a trade-off between fast scheduling cycles and slower dynamic task management.

**Section sources**
- [round_robin.rs](file://src/round_robin.rs#L0-L119)

## Cache Efficiency Implications

The choice of data structure significantly impacts cache performance:

- **FIFO**: Uses a pointer-based linked list (`linked_list_r4l`). While individual operations are O(1), memory accesses are non-contiguous, leading to potential cache misses during traversal. However, node allocation is localized, which can benefit from allocator caching.

- **RR**: Employs `VecDeque`, which provides **excellent cache locality** due to contiguous memory storage. Sequential task processing benefits from CPU prefetching, reducing memory latency. This makes RR particularly efficient in high-throughput scenarios despite the O(n) removal cost.

- **CFS**: The `BTreeMap` offers moderate cache efficiency. While nodes may be allocated nearby, tree traversal involves unpredictable pointer chasing. However, the sorted nature means frequently scheduled (low-vruntime) tasks tend to reside in cached tree segments.

```mermaid
flowchart TD
A["Scheduler Type"] --> B["Data Structure"]
A --> C["Time Complexity"]
A --> D["Cache Behavior"]
B --> E["FIFO: linked_list_r4l"]
B --> F["RR: VecDeque"]
B --> G["CFS: BTreeMap"]
C --> H["FIFO: O(1) all ops"]
C --> I["RR: O(1) enqueue/dequeue, O(n) remove"]
C --> J["CFS: O(log n) all ops"]
D --> K["FIFO: Low locality"]
D --> L["RR: High locality"]
D --> M["CFS: Moderate locality"]
```

**Diagram sources**
- [fifo.rs](file://src/fifo.rs#L0-L74)
- [round_robin.rs](file://src/round_robin.rs#L0-L119)
- [cfs.rs](file://src/cfs.rs#L0-L199)

## Benchmark Analysis from tests.rs

The `tests.rs` file includes microbenchmarks that measure real-world performance across schedulers:

### Yield Speed (Task Switching Overhead)

The `bench_yield` test measures how quickly a scheduler can cycle through tasks using `pick_next_task` and `put_prev_task`. Given the O(1) nature of these operations in all schedulers:
- **FIFO** and **RR** exhibit near-identical performance due to similar deque semantics
- **CFS** shows higher overhead due to BTreeMap rebalancing and vruntime calculations
- RR’s contiguous memory layout likely gives it a slight edge in cache performance

### Removal Speed Under High Churn

The `bench_remove` test evaluates `remove_task` performance with 10,000 tasks:
- **FIFO** maintains O(1) removal via direct pointer access
- **CFS** performs O(log n) lookups but benefits from ordered structure
- **RR** suffers from O(n) linear search, making it significantly slower under high churn

This highlights a critical trade-off: RR excels in steady-state throughput but degrades during frequent task lifecycle changes.

### Scalability Characteristics

As task count increases:
- **FIFO** scales linearly with minimal overhead
- **RR** maintains consistent enqueue/dequeue but removal time grows linearly
- **CFS** scales logarithmically, making it suitable for large systems where fairness outweighs raw speed

**Section sources**
- [tests.rs](file://src/tests.rs#L0-L84)

## Scheduler Selection Guidance

### FIFO: Simple Cooperative Tasks

Choose `FifoScheduler` when:
- Tasks voluntarily yield control
- Minimal scheduling overhead is critical
- Fairness is not a requirement
- Task removal frequency is low

Ideal for embedded systems or cooperative coroutines where predictability trumps fairness.

### RR: Time-Sharing Systems

Choose `RRScheduler` when:
- Preemptive multitasking is needed
- Tasks should receive equal CPU time slices
- High task-switching throughput is required
- Memory locality improves performance

Best suited for general-purpose time-sharing systems with moderate task churn.

### CFS: Fairness-Sensitive Applications

Choose `CFScheduler` when:
- Long-term fairness is essential
- Tasks have varying priorities (nice values)
- System must handle diverse workloads equitably
- Logarithmic overhead