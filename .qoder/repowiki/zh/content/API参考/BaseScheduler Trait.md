# BaseScheduler Trait

<cite>
**Referenced Files in This Document **   
- [lib.rs](file://src/lib.rs)
- [fifo.rs](file://src/fifo.rs)
- [round_robin.rs](file://src/round_robin.rs)
- [cfs.rs](file://src/cfs.rs)
- [README.md](file://README.md)
</cite>

## 目录
1. [简介](#简介)
2. [核心方法详解](#核心方法详解)
3. [多态性与可扩展性设计](#多态性与可扩展性设计)
4. [具体实现分析](#具体实现分析)
5. [自定义调度器开发示例](#自定义调度器开发示例)
6. [生命周期与线程安全考量](#生命周期与线程安全考量)
7. [常见编译错误及解决方案](#常见编译错误及解决方案)

## 简介

`BaseScheduler` 是 axsched 库中的核心调度接口，为各种调度算法提供统一的抽象层。该 trait 定义了一组标准方法，允许不同类型的调度器（如先进先出、时间片轮转和完全公平调度）以一致的方式管理任务。所有在调度器中的任务都被视为可运行状态；当任务需要休眠时，应将其从调度器中移除。

此接口的设计目标是实现调度逻辑的多态性和可扩展性，使得用户可以轻松地在不同的调度策略之间切换，或根据特定需求实现自定义的调度算法。库中提供了三种具体的调度器实现：`FifoScheduler`（合作式）、`RRScheduler`（抢占式）和 `CFScheduler`（抢占式），它们都遵循 `BaseScheduler` 接口规范。

**Section sources**
- [lib.rs](file://src/lib.rs#L0-L61)
- [README.md](file://README.md#L8-L40)

## 核心方法详解

### add_task 方法
将一个任务添加到调度器中。参数 `task` 是实现了 `SchedItem` 关联类型的智能指针包装的任务实体。此方法不返回值，表示任务成功加入就绪队列。

**Section sources**
- [lib.rs](file://src/lib.rs#L15-L17)

### remove_task 方法
根据引用从调度器中移除指定任务，并返回被移除任务的所有权（如果存在）。该操作具有未定义行为的安全前提：调用者必须确保任务确实存在于调度器中。

**Section sources**
- [lib.rs](file://src/lib.rs#L19-L26)

### pick_next_task 方法
选取下一个要运行的任务并将其从调度器中移除。若无可运行任务，则返回 `None`。这是调度决策的核心方法，决定了任务执行的顺序。

**Section sources**
- [lib.rs](file://src/lib.rs#L28-L31)

### put_prev_task 方法
将前一个任务重新放回调度器。通常情况下，该任务会被放置在就绪队列末尾，降低其再次被调度的概率。参数 `preempt` 指示前一个任务是否被下一个任务抢占；若是，则可能将其置于队列前端。

**Section sources**
- [lib.rs](file://src/lib.rs#L33-L40)

### task_tick 方法
在每次定时器滴答时推进调度器状态。参数 `current` 表示当前正在运行的任务。该方法返回布尔值，指示是否需要重新调度。

**Section sources**
- [lib.rs](file://src/lib.rs#L42-L47)

### set_priority 方法
设置任务的优先级。接受任务引用和优先级值作为参数，返回布尔值表示操作是否成功。

**Section sources**
- [lib.rs](file://src/lib.rs#L49-L51)

## 多态性与可扩展性设计

`BaseScheduler` trait 通过关联类型 `SchedItem` 和一组标准化的方法签名实现了高度的多态性。这种设计允许不同的调度器使用不同类型的任务包装器（如 `FifoTask`、`RRTask`、`CFSTask`），同时保持接口的一致性。用户可以通过泛型编程轻松替换底层调度策略，而无需修改高层应用逻辑。

该 trait 的可扩展性体现在它仅规定了基本的调度操作，而不限制具体的实现细节。开发者可以根据性能需求选择合适的数据结构（如链表、双端队列或平衡树）来实现就绪队列，并自由定义调度策略（如 FIFO、RR 或 CFS）。此外，trait 中的方法默认为空实现或简单逻辑，便于子类进行重写和定制。

**Section sources**
- [lib.rs](file://src/lib.rs#L8-L51)

## 具体实现分析

### FifoScheduler 实现
`FifoScheduler` 使用 `linked_list_r4l::List` 作为内部就绪队列，遵循先进先出原则。新任务通过 `add_task` 添加至队尾，`pick_next_task` 从队首取出任务。由于是合作式调度器，`task_tick` 不触发重新调度。`remove_task` 利用 unsafe 代码直接从链表中移除任务。

**Section sources**
- [fifo.rs](file://src/fifo.rs#L0-L74)

### RRScheduler 实现
`RRScheduler` 基于 `VecDeque` 实现时间片轮转调度。每个任务（`RRTask`）包含一个原子整型的时间片计数器。`task_tick` 会递减当前任务的时间片，归零后返回 true 触发重新调度。`put_prev_task` 根据抢占标志决定将任务放回队首或队尾，并在非抢占情况下重置时间片。

**Section sources**
- [round_robin.rs](file://src/round_robin.rs#L0-L119)

### CFScheduler 实现
`CFScheduler` 采用 `BTreeMap` 存储任务，键为虚拟运行时间（vruntime）和任务 ID 的元组，保证最小 vruntime 的任务始终位于最前。`add_task` 和 `put_prev_task` 都会更新任务的 vruntime 和全局最小 vruntime。`task_tick` 计算当前任务的 vruntime 是否超过最小值，决定是否需要重新调度。支持 [-20,19] 范围内的 nice 值调整优先级。

**Section sources**
- [cfs.rs](file://src/cfs.rs#L0-L199)

## 自定义调度器开发示例

```rust
use alloc::sync::Arc;
use axsched::{BaseScheduler, CFSTask, CFScheduler};

// 创建一个新的调度器类型
struct MyCustomScheduler<T> {
    inner: CFScheduler<T>,
}

impl<T> MyCustomScheduler<T> {
    pub const fn new() -> Self {
        Self {
            inner: CFScheduler::new(),
        }
    }
}

impl<T> BaseScheduler for MyCustomScheduler<T> {
    type SchedItem = Arc<CFSTask<T>>;

    fn init(&mut self) {
        self.inner.init();
    }

    fn add_task(&mut self, task: Self::SchedItem) {
        // 自定义添加逻辑
        println!("Adding task with ID: {}", task.get_id());
        self.inner.add_task(task);
    }

    fn remove_task(&mut self, task: &Self::SchedItem) -> Option<Self::SchedItem> {
        self.inner.remove_task(task)
    }

    fn pick_next_task(&mut self) -> Option<Self::SchedItem> {
        self.inner.pick_next_task()
    }

    fn put_prev_task(&mut self, prev: Self::SchedItem, preempt: bool) {
        self.inner.put_prev_task(prev, preempt);
    }

    fn task_tick(&mut self, current: &Self::SchedItem) -> bool {
        self.inner.task_tick(current)
    }

    fn set_priority(&mut self, task: &Self::SchedItem, prio: isize) -> bool {
        self.inner.set_priority(task, prio)
    }
}
```

此示例展示了如何基于现有的 `CFScheduler` 构建自定义调度器，在 `add_task` 方法中添加日志功能，同时复用其他所有调度逻辑。开发者可根据需要覆盖任意方法以实现特定行为。

**Section sources**
- [cfs.rs](file://src/cfs.rs#L0-L199)
- [lib.rs](file://src/lib.rs#L0-L61)

## 生命周期与线程安全考量

`BaseScheduler` 及其所有实现均设计为线程安全（Send/Sync），这得益于广泛使用 `Arc` 和原子类型（AtomicIsize）。任务通过 `Arc` 共享所有权，允许多个线程安全访问。内部状态（如 vruntime、time_slice、id）均用原子变量保护，避免数据竞争。

生命周期标注 `'static` 并未显式出现在 trait 中，但实际使用中任务数据通常要求满足 `'static` 生命周期，因为调度器可能长期持有任务引用。`Arc` 的使用自然延长了任务的生存期，直到最后一个引用被释放。开发者在实现自定义调度器时应注意确保所有内部数据也满足 Send/Sync 约束，以维持整体的线程安全性。

**Section sources**
- [cfs.rs](file://src/cfs.rs#L0-L199)
- [round_robin.rs](file://src/round_robin.rs#L0-L119)
- [fifo.rs](file://src/fifo.rs#L0-L74)

## 常见编译错误及解决方案

### Trait Bound 不满足
**问题**：尝试将非 Arc 包装的任务传递给 `add_task`。
**原因**：`SchedItem` 关联类型要求为 `Arc<T>` 形式。
**解决方案**：使用 `Arc::new(task)` 包装任务后再传入。

### 借用检查失败
**问题**：在迭代就绪队列时尝试移除任务导致借用冲突。
**原因**：`remove_task` 需要可变借用，而迭代器持有不可变借用。
**解决方案**：收集待移除任务的标识符，结束后再批量移除；或使用 `RefCell`/`Mutex` 实现内部可变性。

### 泛型参数缺失
**问题**：创建 `RRScheduler` 时未指定时间片常量参数。
**原因**：`RRScheduler<T, const S: usize>` 是泛型且含常量参数。
**解决方案**：明确指定参数，如 `RRScheduler::<usize, 5>::new()`。

### 安全性违规
**问题**：直接调用 `unsafe` 的 `remove` 方法。
**原因**：某些实现（如 `FifoScheduler`）的 `remove_task` 内部使用 unsafe 代码。
**解决方案**：确保