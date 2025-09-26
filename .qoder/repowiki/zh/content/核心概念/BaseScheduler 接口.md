# BaseScheduler 接口

<cite>
**本文档中引用的文件**
- [lib.rs](file://src/lib.rs)
- [cfs.rs](file://src/cfs.rs)
- [fifo.rs](file://src/fifo.rs)
- [round_robin.rs](file://src/round_robin.rs)
- [Cargo.toml](file://Cargo.toml)
- [README.md](file://README.md)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构概述](#架构概述)
5. [详细组件分析](#详细组件分析)
6. [依赖分析](#依赖分析)
7. [性能考虑](#性能考虑)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)

## 简介
`BaseScheduler` 是一个为多种调度算法提供统一接口的核心 trait。它定义了所有调度器必须实现的基本操作，包括任务的添加、移除、选择下一个运行任务、放回前一个任务以及时间片滴答处理等。该 trait 通过泛型参数 `Task` 和关联类型 `SchedItem` 实现了类型安全和可扩展性，并支持运行时多态，使得上层框架可以一致地调用不同调度策略。

## 项目结构
本项目采用模块化设计，包含多个调度算法的实现，每个算法都实现了 `BaseScheduler` trait。主要文件组织如下：

```mermaid
graph TD
A[src] --> B[lib.rs]
A --> C[cfs.rs]
A --> D[fifo.rs]
A --> E[round_robin.rs]
A --> F[tests.rs]
G[Cargo.toml]
H[README.md]
```

**Diagram sources**
- [lib.rs](file://src/lib.rs#L1-L61)
- [cfs.rs](file://src/cfs.rs#L1-L200)
- [fifo.rs](file://src/fifo.rs#L1-L75)
- [round_robin.rs](file://src/round_robin.rs#L1-L120)

**Section sources**
- [lib.rs](file://src/lib.rs#L1-L61)
- [cfs.rs](file://src/cfs.rs#L1-L200)
- [fifo.rs](file://src/fifo.rs#L1-L75)
- [round_robin.rs](file://src/round_robin.rs#L1-L120)

## 核心组件
`BaseScheduler` trait 定义了五个关键方法：`init`、`add_task`、`pick_next_task`、`put_prev_task` 和 `remove_task`，它们共同构成了调度器的核心行为契约。此外，还提供了 `task_tick` 和 `set_priority` 方法用于时间片管理和优先级调整。

**Section sources**
- [lib.rs](file://src/lib.rs#L15-L60)

## 架构概述
整个调度系统基于 trait 的多态机制构建，允许不同的调度算法（如 FIFO、RR、CFS）共享同一套接口。这种设计提高了代码的复用性和灵活性，同时保证了上层应用对调度器调用的一致性。

```mermaid
classDiagram
class BaseScheduler {
<<trait>>
+type SchedItem
+init()
+add_task(task : SchedItem)
+remove_task(task : &SchedItem) Option~SchedItem~
+pick_next_task() Option~SchedItem~
+put_prev_task(prev : SchedItem, preempt : bool)
+task_tick(current : &SchedItem) bool
+set_priority(task : &SchedItem, prio : isize) bool
}
class FifoScheduler {
-ready_queue : Arc[]FifoTask~T~~~
}
class RRScheduler {
-ready_queue : VecDeque~Arc~RRTask~T, S~~~
}
class CFScheduler {
-ready_queue : BTreeMap~(isize, isize), Arc~CFSTask~T~~~
-min_vruntime : Option~AtomicIsize~
-id_pool : AtomicIsize
}
BaseScheduler <|-- FifoScheduler
BaseScheduler <|-- RRScheduler
BaseScheduler <|-- CFScheduler
```

**Diagram sources**
- [lib.rs](file://src/lib.rs#L15-L60)
- [fifo.rs](file://src/fifo.rs#L45-L74)
- [round_robin.rs](file://src/round_robin.rs#L65-L119)
- [cfs.rs](file://src/cfs.rs#L105-L199)

## 详细组件分析

### BaseScheduler Trait 分析
`BaseScheduler` 是所有调度器的公共接口，其设计目标是提供一个灵活且类型安全的调度框架。

#### 方法语义与调用时序
- **init**: 初始化调度器状态，在首次使用前调用。
- **add_task**: 将新任务加入就绪队列。
- **pick_next_task**: 从就绪队列中选取下一个要执行的任务并将其移出队列。
- **put_prev_task**: 将当前任务放回就绪队列，`preempt` 参数指示是否被抢占。
- **remove_task**: 根据引用删除指定任务，返回所有权。
- **task_tick**: 每个时间片触发一次，决定是否需要重新调度。
- **set_priority**: 设置任务优先级，返回是否成功。

这些方法的典型调用顺序为：`init → add_task × N → pick_next_task → task_tick → put_prev_task → pick_next_task → ...`

#### 泛型与关联类型
`BaseScheduler` 使用泛型参数 `T` 和常量参数 `S` 来支持不同类型的任务结构和配置（如时间片大小）。关联类型 `SchedItem` 允许每个实现自定义任务包装类型（如 `Arc<FifoTask<T>>`），从而实现类型安全和内存管理优化。

**Section sources**
- [lib.rs](file://src/lib.rs#L15-L60)
- [cfs.rs](file://src/cfs.rs#L125-L198)
- [fifo.rs](file://src/fifo.rs#L55-L74)
- [round_robin.rs](file://src/round_robin.rs#L86-L118)

### 调度算法实现差异
不同调度策略在 `put_prev_task` 和 `task_tick` 行为上有显著差异：
- **FIFO**: 非抢占式，`put_prev_task` 总是将任务放到队尾，`task_tick` 不引发重调度。
- **RR**: 抢占式，`put_prev_task` 根据 `preempt` 决定位置，`task_tick` 在时间片耗尽时返回 true。
- **CFS**: 基于虚拟运行时间，`put_prev_task` 更新 vruntime 并插入有序队列，`task_tick` 检查是否超出公平阈值。

```mermaid
sequenceDiagram
participant App as 应用程序
participant Scheduler as BaseScheduler
participant Task as SchedItem
App->>Scheduler : init()
loop 添加任务
App->>Scheduler : add_task(task)
end
loop 调度循环
Scheduler->>Scheduler : pick_next_task()
alt 存在任务
Scheduler-->>App : 返回任务
App->>Scheduler : task_tick(current)
App->>Scheduler : put_prev_task(prev, preempt)
else 无任务
Scheduler-->>App : None
break
end
end
```

**Diagram sources**
- [lib.rs](file://src/lib.rs#L15-L60)
- [cfs.rs](file://src/cfs.rs#L125-L198)

## 依赖分析
该项目依赖于 `linked_list_r4l` 库来实现链表结构，主要用于 `FifoScheduler` 的就绪队列。其他部分使用标准库中的 `BTreeMap` 和 `VecDeque`。

```mermaid
graph LR
A[axsched] --> B[linked_list_r4l]
A --> C[alloc]
A --> D[core]
```

**Diagram sources**
- [Cargo.toml](file://Cargo.toml#L1-L18)

**Section sources**
- [Cargo.toml](file://Cargo.toml#L1-L18)
- [fifo.rs](file://src/fifo.rs#L3-L4)

## 性能考虑
- **FIFO**: 使用链表，`add_task` 和 `pick_next_task` 为 O(1)，但 `remove_task` 为 O(n)。
- **RR**: 使用双端队列，`add_task` 和 `pick_next_task` 为 O(1)，`remove_task` 为 O(n)。
- **CFS**: 使用平衡二叉树，所有操作平均为 O(log n)，适合大规模任务调度。

建议根据实际场景选择合适的调度器：轻量级协作场景用 FIFO，固定时间片轮转用 RR，追求公平性用 CFS。

## 故障排除指南
常见实现错误包括：
- 忘记在 `add_task` 中初始化任务 ID 或 vruntime（CFS）。
- `put_prev_task` 未正确处理 `preempt` 标志。
- `task_tick` 返回值逻辑错误导致无法及时重调度。
- `remove_task` 未正确同步内部状态（如最小 vruntime）。

调试建议：
- 使用 `#[cfg(test)]` 编写单元测试验证基本功能。
- 利用 `Arc::ptr_eq` 进行指针比较而非值比较。
- 在 `task_tick` 中添加日志输出观察时间片消耗。

**Section sources**
- [tests.rs](file://src/tests.rs#L0-L83)
- [cfs.rs](file://src/cfs.rs#L125-L198)
- [round_robin.rs](file://src/round_robin.rs#L86-L118)

## 结论
`BaseScheduler` trait 成功抽象了多种调度算法的共性，提供了清晰的接口契约和良好的扩展性。通过泛型和关联类型的设计，既保证了类型安全，又允许各实现灵活定制数据结构。开发者可通过实现此 trait 集成自定义调度策略，只需关注核心调度逻辑即可。