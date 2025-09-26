# Advanced Usage

<cite>
**Referenced Files in This Document**   
- [lib.rs](file://src/lib.rs)
- [cfs.rs](file://src/cfs.rs)
- [fifo.rs](file://src/fifo.rs)
- [round_robin.rs](file://src/round_robin.rs)
- [tests.rs](file://src/tests.rs)
</cite>

## Table of Contents
1. [Performance Optimization Techniques](#performance-optimization-techniques)
2. [Custom Task Types Implementation](#custom-task-types-implementation)
3. [Extending with New Schedulers](#extending-with-new-schedulers)
4. [Benchmarking Methodology](#benchmarking-methodology)
5. [Memory Layout and Cache Efficiency](#memory-layout-and-cache-efficiency)
6. [Integration with Async Runtimes and OS Kernels](#integration-with-async-runtimes-and-os-kernels)
7. [Current Limitations and Constraints](#current-limitations-and-constraints)

## Performance Optimization Techniques

Selecting the appropriate scheduler based on workload characteristics is crucial for optimal system performance. The axsched library provides three distinct scheduling algorithms, each suited to different types of workloads.

For **I/O-bound workloads**, where tasks frequently block waiting for external operations, the `FifoScheduler` offers minimal overhead with its cooperative design. Since I/O-bound tasks naturally yield control during blocking operations, the simplicity of FIFO scheduling avoids unnecessary preemption costs while maintaining predictable execution order.

For **CPU-bound workloads** requiring fair distribution of processing time, the `RRScheduler` (Round-Robin) provides preemptive scheduling with configurable time slices. This ensures that no single CPU-intensive task can monopolize resources, providing better responsiveness in multi-task environments. The time slice parameter allows fine-tuning based on latency requirements and context switch overhead considerations.

For workloads requiring sophisticated fairness guarantees across varying priorities, the `CFScheduler` (Completely Fair Scheduler) implements a red-black tree-based ready queue that approximates perfect multitasking. This scheduler dynamically adjusts virtual runtime values based on task priority (nice values), making it ideal for mixed workloads with varying importance levels.

The choice between these schedulers involves trade-offs between algorithmic complexity, cache efficiency, and scheduling precision. Simple queues like FIFO have lower constant factors and better cache locality, while more complex schedulers like CFS provide superior fairness at the cost of higher computational overhead per scheduling operation.

**Section sources**
- [lib.rs](file://src/lib.rs#L10-L60)
- [cfs.rs](file://src/cfs.rs#L1-L200)
- [fifo.rs](file://src/fifo.rs#L1-L75)
- [round_robin.rs](file://src/round_robin.rs#L1-L120)

## Custom Task Types Implementation

The axsched framework supports custom task types through its generic design, allowing users to integrate domain-specific data structures with the scheduling system. All schedulers operate on the `BaseScheduler` trait, which defines `SchedItem` as an associated type, enabling type-safe integration of custom task wrappers.

To implement custom task types, users should create wrapper structs around their domain objects that implement necessary synchronization primitives and metadata tracking. The existing implementations demonstrate this pattern: `CFSTask`, `FifoTask`, and `RRTask` all wrap inner task data while adding scheduler-specific metadata such as virtual runtime, time slices, or linked list pointers.

When designing custom task types, consider the following guidelines:
- Use `Arc` (atomic reference counting) for shared ownership across scheduler operations
- Employ atomic types (`AtomicIsize`, `AtomicBool`) for frequently updated fields to minimize locking
- Implement `Deref` trait to provide seamless access to inner task data
- Ensure all methods are thread-safe when used in concurrent environments

Custom task types can extend functionality by incorporating additional metadata such as deadline information, resource requirements, or affinity masks, enabling advanced scheduling policies beyond the provided implementations.

**Section sources**
- [cfs.rs](file://src/cfs.rs#L10-L50)
- [fifo.rs](file://src/fifo.rs#L10-L25)
- [round_robin.rs](file://src/round_robin.rs#L10-L40)

## Extending with New Schedulers

The `BaseScheduler` trait serves as the extension point for implementing new scheduling algorithms within the axsched framework. Any struct implementing this trait can participate in the unified scheduling interface, enabling pluggable scheduler architectures.

To create a new scheduler, implement the six core methods defined in `BaseScheduler`:
- `init`: Initialize internal data structures
- `add_task`: Insert tasks into the ready queue
- `remove_task`: Safely remove tasks with ownership transfer
- `pick_next_task`: Select the next runnable task
- `put_prev_task`: Return completed/preempted tasks to the queue
- `task_tick`: Handle periodic timer interrupts
- `set_priority`: Modify task priority dynamically

The trait's design emphasizes flexibility in ready queue implementation. While the provided schedulers use `BTreeMap`, `VecDeque`, and linked lists, alternative data structures like skip lists, heaps, or lock-free queues could be employed for specialized use cases. Priority queues might benefit real-time systems, while circular buffers could optimize embedded scenarios with strict memory constraints.

When implementing new schedulers, pay particular attention to the safety contract of `remove_task`, which requires callers to ensure task presence. This design choice trades compile-time safety for runtime efficiency, assuming that higher-level systems maintain proper task state tracking.

```mermaid
classDiagram
class BaseScheduler {
<<trait>>
+type SchedItem
+init()
+add_task(task : SchedItem)
+remove_task(task : &SchedItem) Option<SchedItem>
+pick_next_task() Option<SchedItem>
+put_prev_task(prev : SchedItem, preempt : bool)
+task_tick(current : &SchedItem) bool
+set_priority(task : &SchedItem, prio : isize) bool
}
class CFScheduler {
-ready_queue : BTreeMap<(isize, isize), Arc<CFSTask<T>>>
-min_vruntime : Option<AtomicIsize>
-id_pool : AtomicIsize
}
class FifoScheduler {
-ready_queue : List<Arc<FifoTask<T>>>
}
class RRScheduler {
-ready_queue : VecDeque<Arc<RRTask<T, S>>>
}
BaseScheduler <|-- CFScheduler
BaseScheduler <|-- FifoScheduler
BaseScheduler <|-- RRScheduler
```

**Diagram sources**
- [lib.rs](file://src/lib.rs#L10-L60)
- [cfs.rs](file://src/cfs.rs#L80-L199)
- [fifo.rs](file://src/fifo.rs#L40-L74)
- [round_robin.rs](file://src/round_robin.rs#L60-L119)

**Section sources**
- [lib.rs](file://src/lib.rs#L10-L60)
- [cfs.rs](file://src/cfs.rs#L80-L199)
- [fifo.rs](file://src/fifo.rs#L40-L74)
- [round_robin.rs](file://src/round_robin.rs#L60-L119)

## Benchmarking Methodology

The test suite in `tests.rs` provides a comprehensive benchmarking framework that can be adapted for evaluating custom scheduler implementations or comparing performance characteristics across different configurations.

Three primary benchmark patterns are demonstrated:
- **Task yield speed**: Measures the overhead of context switching by repeatedly picking and returning tasks without removal. This isolates the cost of `pick_next_task` and `put_prev_task` operations.
- **Task removal speed**: Evaluates the efficiency of removing tasks from arbitrary positions in the ready queue, testing the scalability of search and deletion algorithms.
- **Sustained scheduling throughput**: Assesses long-term performance under continuous operation, revealing potential memory allocation patterns or cache effects.

These benchmarks use wall-clock timing with Rust's `Instant` facility, providing realistic measurements of actual execution time rather than abstract cycle counts. The methodology accounts for setup overhead by separating initialization from measurement phases and uses large iteration counts to minimize timing noise.

To extend this benchmarking approach for custom schedulers, replicate the `def_test_sched` macro pattern with appropriate type parameters. For more sophisticated analysis, consider adding microbenchmarks for individual operations like priority changes or timer ticks, and incorporate statistical analysis to quantify variance across runs.

**Section sources**
- [tests.rs](file://src/tests.rs#