# Getting Started

<cite>
**Referenced Files in This Document**   
- [Cargo.toml](file://Cargo.toml)
- [README.md](file://README.md)
- [src/lib.rs](file://src/lib.rs)
- [src/fifo.rs](file://src/fifo.rs)
- [src/round_robin.rs](file://src/round_robin.rs)
- [src/cfs.rs](file://src/cfs.rs)
</cite>

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Adding axsched to Your Project](#adding-axsched-to-your-project)
3. [Understanding the Module Structure](#understanding-the-module-structure)
4. [Initializing Schedulers](#initializing-schedulers)
5. [Working with Tasks](#working-with-tasks)
6. [Scheduler Operations](#scheduler-operations)
7. [Complete Working Example](#complete-working-example)
8. [Common Setup Issues](#common-setup-issues)

## Prerequisites

Before using axsched, ensure your Rust environment meets the following requirements:
- Rust 2021 edition or later (specified in Cargo.toml)
- Rust version 1.76 or higher
- Standard library features including `alloc` and synchronization primitives
- Cargo as the package manager

The crate is designed to work in both standard and no_std environments, making it suitable for embedded systems and operating system development. The `no_std` compatibility is enabled through conditional compilation attributes in lib.rs.

**Section sources**
- [Cargo.toml](file://Cargo.toml#L3-L4)
- [src/lib.rs](file://src/lib.rs#L1-L2)

## Adding axsched to Your Project

To integrate axsched into your Rust project, add it as a dependency in your `Cargo.toml` file:

```toml
[dependencies]
axsched = "0.3.1"
```

You can specify a particular version based on your stability requirements:
- For latest stable: `axsched = "0.3"`
- For exact version: `axsched = "0.3.1"`
- For bleeding edge: `axsched = { git = "https://github.com/arceos-org/axsched" }`

The crate has a single external dependency on `linked_list_r4l`, which provides the underlying data structure for the FIFO scheduler. No additional feature flags are required for basic functionality.

**Section sources**
- [Cargo.toml](file://Cargo.toml#L15-L16)
- [README.md](file://README.md#L1-L5)

## Understanding the Module Structure

The axsched crate follows a modular architecture with `lib.rs` serving as the main entry point and re-export mechanism. The crate exposes three scheduler implementations through public re-exports:

- `FifoScheduler` and `FifoTask` from `fifo.rs`
- `RRScheduler` and `RRTask` from `round_robin.rs` 
- `CFScheduler` and `CFSTask` from `cfs.rs`

All schedulers implement the common `BaseScheduler` trait defined in `lib.rs`, ensuring a unified interface across different scheduling algorithms. This design allows for easy swapping between scheduler types while maintaining consistent API usage patterns.

The module structure enables selective imports, so you can choose to import only the scheduler types you need for your application.

```mermaid
graph TB
lib["lib.rs"] --> fifo["fifo.rs"]
lib --> rr["round_robin.rs"]
lib --> cfs["cfs.rs"]
lib --> base["BaseScheduler Trait"]
subgraph "Public Exports"
lib --> |pub use| FS["FifoScheduler"]
lib --> |pub use| FT["FifoTask"]
lib --> |pub use| RRS["RRScheduler"]
lib --> |pub use| RRT["RRTask"]
lib --> |pub use| CFS["CFScheduler"]
lib --> |pub use| CFST["CFSTask"]
end
style lib fill:#4CAF50,stroke:#388E3C
style fifo fill:#2196F3,stroke:#1976D2
style rr fill:#2196F3,stroke:#1976D2
style cfs fill:#2196F3,stroke:#1976D2
```

**Diagram sources**
- [src/lib.rs](file://src/lib.rs#L1-L61)
- [src/fifo.rs](file://src/fifo.rs#L1-L75)
- [src/round_robin.rs](file://src/round_robin.rs#L1-L120)
- [src/cfs.rs](file://src/cfs.rs#L1-L200)

**Section sources**
- [src/lib.rs](file://src/lib.rs#L1-L61)

## Initializing Schedulers

Each scheduler type can be initialized using its `new()` constructor method. All schedulers require calling `init()` after creation, though currently this is a no-op implementation that may be used for future initialization logic.

### FIFO Scheduler
The `FifoScheduler` implements a first-in-first-out cooperative scheduling algorithm:

[SPEC SYMBOL](file://src/fifo.rs#L45-L50)

### Round-Robin Scheduler
The `RRScheduler` implements preemptive round-robin scheduling with configurable time slices:

[SPEC SYMBOL](file://src/round_robin.rs#L80-L85)

### Completely Fair Scheduler
The `CFScheduler` implements a fair scheduling algorithm inspired by Linux's CFS:

[SPEC SYMBOL](file://src/cfs.rs#L155-L160)

All schedulers are generic over the task type `T`, allowing you to wrap any data structure as a schedulable entity.

**Section sources**
- [src/fifo.rs](file://src/fifo.rs#L45-L50)
- [src/round_robin.rs](file://src/round_robin.rs#L80-L85)
- [src/cfs.rs](file://src/cfs.rs#L155-L160)

## Working with Tasks

Each scheduler type provides a corresponding task wrapper that adds scheduler-specific metadata while preserving access to the inner task data.

### FIFO Task
The `FifoTask` wraps any type `T` and integrates with a linked list for O(1) queue operations:

[SPEC SYMBOL](file://src/fifo.rs#L10-L20)

### Round-Robin Task
The `RRTask` includes a time slice counter that decrements on each tick:

[SPEC SYMBOL](file://src/round_robin.rs#L10-L35)

### CFS Task
The `CFSTask` maintains virtual runtime, priority (nice value), and identification:

[SPEC SYMBOL](file://src/cfs.rs#L10-L100)

Tasks are typically wrapped in `Arc` (Atomically Reference Counted) to enable shared ownership across the scheduler and other system components.

**Section sources**
- [src/fifo.rs](file://src/fifo.rs#L10-L20)
- [src/round_robin.rs](file://src/round_robin.rs#L10-L35)
- [src/cfs.rs](file://src/cfs.rs#L10-L100)

## Scheduler Operations

All schedulers implement the same core operations through the `BaseScheduler` trait, enabling consistent usage patterns across different algorithms.

### Adding Tasks
Tasks are added to the ready queue using `add_task()`:

[SPEC SYMBOL](file://src/lib.rs#L25-L28)

### Picking Next Task
The `pick_next_task()` method removes and returns the next runnable task:

[SPEC SYMBOL](file://src/lib.rs#L40-L44)

### Returning Previous Task
After executing a task, return it to the scheduler with `put_prev_task()`:

[SPEC SYMBOL](file://src/lib.rs#L46-L53)

### Handling Time Ticks
For preemptive schedulers, call `task_tick()` at each timer interrupt:

[SPEC SYMBOL](file://src/lib.rs#L55-L60)

### Setting Priority
Only CFS supports dynamic priority adjustment via nice values:

[SPEC SYMBOL](file://src/lib.rs#L62-L64)

The operational flow follows a simple loop: pick next task → execute → return previous task → handle ticks → repeat.

```mermaid
flowchart TD
Start([Start]) --> Pick["pick_next_task()"]
Pick --> HasTask{Task Found?}
HasTask --> |No| Sleep["No tasks available"]
HasTask --> |Yes| Execute["Execute Task"]
Execute --> Return["put_prev_task()"]
Return --> Tick["task_tick()?"]
Tick --> |Yes| Reschedule["Reschedule Required"]
Tick --> |No| Continue["Continue Current"]
Reschedule --> Pick
Continue --> Pick
Sleep --> End([End])
style Start fill:#4CAF50,stroke:#388E3C
style End fill:#F44336,stroke:#D32F2F
```

**Diagram sources**
- [src/lib.rs](file://src/lib.rs#L25-L64)

**Section sources**
- [src/lib.rs](file://src/lib.rs#L25-L64)
- [src/fifo.rs](file://src/fifo.rs#L55-L70)
- [src/round_robin.rs](file://src/round_robin.rs#L95-L115)
- [src/cfs.rs](file://src/cfs.rs#L170-L190