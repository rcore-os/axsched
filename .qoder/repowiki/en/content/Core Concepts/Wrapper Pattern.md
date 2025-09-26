
# Wrapper Pattern

<cite>
**Referenced Files in This Document**   
- [lib.rs](file://src/lib.rs)
- [fifo.rs](file://src/fifo.rs)
- [round_robin.rs](file://src/round_robin.rs)
- [cfs.rs](file://src/cfs.rs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Core Components](#core-components)
3. [Architecture Overview](#architecture-overview)
4. [Detailed Component Analysis](#detailed-component-analysis)
5. [Composition vs Inheritance](#composition-vs-inheritance)
6. [Performance Implications](#performance-implications)
7. [Best Practices and Extensions](#best-practices-and-extensions)
8. [Troubleshooting Guide](#troubleshooting-guide)
9. [Conclusion](#conclusion)

## Introduction
The axsched library implements a flexible task scheduling framework using wrapper structs to encapsulate user-defined task data with scheduling metadata. This document analyzes the wrapper pattern used in `FifoTask`, `RRTask`, and `CFSTask` to provide transparent access to inner task data while maintaining scheduler-specific state. The design leverages Rust's `Deref` and `DerefMut` traits to improve ergonomics, allowing seamless interaction with wrapped task data.

**Section sources**
- [lib.rs](file://src/lib.rs#L0-L61)

## Core Components
The core components of the wrapper pattern include three specialized task wrappers: `FifoTask` for first-in-first-out scheduling, `RRTask` for round-robin scheduling with time slices, and `CFSTask` for completely fair scheduling with virtual runtime tracking. Each wrapper encapsulates user task data with scheduler-specific metadata while providing transparent access through dereferencing.

**Section sources**
- [lib.rs](file://src/lib.rs#L0-L61)
- [fifo.rs](file://src/fifo.rs#L0-L74)
- [round_robin.rs](file://src/round_robin.rs#L0-L119)
- [cfs.rs](file://src/cfs.rs#L0-L199)

## Architecture Overview
The architecture follows a consistent pattern across all schedulers: each scheduler uses a wrapper struct that contains the user's task data and scheduler-specific metadata. The wrappers are designed to work with the `BaseScheduler` trait, which defines common operations like adding, removing, and selecting tasks. The use of `Arc` ensures thread-safe shared ownership of task wrappers.

```mermaid
graph TB
subgraph "Scheduler Types"
FIFO[FifoScheduler]
RR[RRScheduler]
CFS[CFScheduler]
end
subgraph "Task Wrappers"
FT[FifoTask<T>]
RT[RRTask<T, MAX_TIME_SLICE>]
CT[CFSTask<T>]
end
FIFO --> FT
RR --> RT
CFS --> CT
FT -- "inner: T" --> UserData
RT -- "inner: T" --> UserData
CT -- "inner: T" --> UserData
FT -- "linked list node" --> FIFO
RT -- "time_slice: AtomicIsize" --> RR
CT -- "vruntime, nice, id" --> CFS
style FT fill:#f9f,stroke:#333
style RT fill:#f9f,stroke:#333
style CT fill:#f9f,stroke:#333
```

**Diagram sources**
- [lib.rs](file://src/lib.rs#L0-L61)
- [fifo.rs](file://src/fifo.rs#L0-L74)
- [round_robin.rs](file://src/round_robin.rs#L0-L119)
- [cfs.rs](file://src/cfs.rs#L0-L199)

## Detailed Component Analysis

### FifoTask Analysis
The `FifoTask` wrapper uses a macro-based approach (`def_node!`) to integrate with a linked list implementation. It stores the user's task data as a tuple field and adds no additional metadata beyond what's required for list node functionality. This minimal overhead makes it efficient for simple FIFO scheduling scenarios.

```mermaid
classDiagram
class FifoTask {
+inner : T
}
note right of FifoTask
Uses def_node! macro for
linked list integration
end note
```

**Diagram sources**
- [fifo.rs](file://src/fifo.rs#L6-L15)

**Section sources**
- [fifo.rs](file://src/fifo.rs#L0-L74)

### RRTask Analysis
The `RRTask` wrapper implements round-robin scheduling by adding a time slice counter to track execution quantum. It uses a const generic parameter `MAX_TIME_SLICE` to configure the initial time slice value. The wrapper provides methods to access and reset the time slice while implementing `Deref` to allow transparent access to the inner task data.

```mermaid
classDiagram
class RRTask {
+inner : T
+time_slice : AtomicIsize
+new(inner : T) : Self
+time_slice() : isize
+reset_time_slice() : void
+inner() : &T
}
RRTask ..> "implements" Deref
```

**Diagram sources**
- [round_robin.rs](file://src/round_robin.rs#L10-L45)

**Section sources**
- [round_robin.rs](file://src/round_robin.rs#L0-L119)

### CFSTask Analysis
The `CFSTask` wrapper implements the Completely Fair Scheduler algorithm with comprehensive metadata including virtual runtime, priority (nice value), and unique identifiers. It maintains fairness by adjusting vruntime based on task priority and provides atomic operations for thread-safe updates in concurrent environments.

```mermaid
classDiagram
class CFSTask {
+inner : T
+init_vruntime : AtomicIsize
+delta : AtomicIsize
+nice : AtomicIsize
+id : AtomicIsize
+new(inner : T) : Self
+get_weight() : isize
+get_vruntime() : isize
+set_priority(nice : isize) : void
+task_tick() : void
+inner() : &T
}
CFSTask ..> "implements" Deref
```

**Diagram sources**
- [cfs.rs](file://src/cfs.rs#L7-L42)

**Section sources**
- [cfs.rs](file://src/cfs.rs#L0-L199)

## Composition vs Inheritance
The wrapper pattern in axsched demonstrates the advantages of composition over inheritance. By wrapping user task data rather than inheriting from a base task class, the design achieves several benefits:

- **Flexibility**: Any type can be scheduled without requiring inheritance from a specific base class
- **Zero-cost abstraction**: The wrappers add minimal overhead while providing rich functionality
- **Separation of concerns**: Scheduling metadata is cleanly separated from user task logic
- **Generic compatibility**: Works seamlessly with Rust's type system and generics

This compositional approach allows users to schedule any data type without modifying their existing code structure, promoting better code reuse and maintainability.

**Section sources**
- [cfs.rs](file://src/cfs.rs#L7-L42)
- [round_robin.rs](file://src/round_robin.rs#L10-L45)
- [fifo.rs](file://src/fifo.rs#L6-L15)

## Performance Implications
The wrapper pattern introduces some performance considerations related to indirection and cache locality:

- **Memory overhead**: Each wrapper adds metadata fields (8-32 bytes depending on the scheduler)
- **Cache efficiency**: Metadata and inner data are stored together, improving cache locality
- **Indirection cost**: Dereferencing adds minimal overhead due to compiler optimization
- **Atomic operations**: CFSTask uses atomic fields for thread safety, which may impact performance

The use of `#[inline]` on dereference methods and direct field access helps minimize performance costs. For most use cases, the benefits of the wrapper pattern outweigh the minor performance overhead.

**Section sources**
- [cfs.rs](file://src/cfs.rs#L7-L42)
- [round_robin.rs](file://src/