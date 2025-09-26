# API参考

<cite>
**本文档中引用的文件**
- [lib.rs](file://src/lib.rs)
- [cfs.rs](file://src/cfs.rs)
- [fifo.rs](file://src/fifo.rs)
- [round_robin.rs](file://src/round_robin.rs)
</cite>

## 目录
1. [BaseScheduler Trait](#basescheduler-trait)
2. [FifoScheduler 结构体](#fifoscheduler-结构体)
3. [RRScheduler 结构体](#rrscheduler-结构体)
4. [CFScheduler 结构体](#cfscheduler-结构体)
5. [任务包装类型](#任务包装类型)
6. [使用示例](#使用示例)

## BaseScheduler Trait

`BaseScheduler` 是所有调度器必须实现的基础 trait，定义了调度系统的核心操作接口。该 trait 采用泛型设计，允许调度任意类型的实体。

### 方法签名与说明

#### `init(&mut self)`
初始化调度器内部状态。

**Section sources**
- [lib.rs](file://src/lib.rs#L18-L20)

#### `add_task(&mut self, task: Self::SchedItem)`
将任务添加到就绪队列中。

- **参数**: `task` - 要添加的任务实例
- **返回值**: 无
- **线程安全性**: 实现必须保证线程安全（Send/Sync）

**Section sources**
- [lib.rs](file://src/lib.rs#L22-L24)

#### `remove_task(&mut self, task: &Self::SchedItem) -> Option<Self::SchedItem>`
从调度器中移除指定任务。

- **参数**: `task` - 指向要移除任务的引用
- **返回值**: 如果任务存在则返回被移除任务的所有权，否则返回 `None`
- **安全性**: 调用者必须确保任务确实存在于调度器中，否则行为未定义

**Section sources**
- [lib.rs](file://src/lib.rs#L26-L34)

#### `pick_next_task(&mut self) -> Option<Self::SchedItem>`
选择下一个要运行的任务并将其从就绪队列中移除。

- **返回值**: 如果有可运行任务则返回 `Some(task)`，否则返回 `None`
- **生命周期**: 返回的任务拥有完整的所有权

**Section sources**
- [lib.rs](file://src/lib.rs#L36-L40)

#### `put_prev_task(&mut self, prev: Self::SchedItem, preempt: bool)`
将前一个任务放回就绪队列。

- **参数**: 
  - `prev` - 前一个任务的所有权
  - `preempt` - 是否被抢占的标志
- **行为**: 若被抢占，任务可能被放置在队列前端；否则通常放在队列末尾

**Section sources**
- [lib.rs](file://src/lib.rs#L42-L49)

#### `task_tick(&mut self, current: &Self::SchedItem) -> bool`
在每个定时器滴答时推进调度器状态。

- **参数**: `current` - 当前正在运行的任务
- **返回值**: 如果需要重新调度则返回 `true`
- **生命周期约束**: 接受对当前任务的不可变引用

**Section sources**
- [lib.rs](file://src/lib.rs#L51-L57)

#### `set_priority(&mut self, task: &Self::SchedItem, prio: isize) -> bool`
设置任务优先级。

- **参数**: 
  - `task` - 指向目标任务的引用
  - `prio` - 新的优先级值
- **返回值**: 设置成功返回 `true`，失败返回 `false`
- **通用性**: 不同调度器对此方法的支持程度不同

**Section sources**
- [lib.rs](file://src/lib.rs#L59-L61)

## FifoScheduler 结构体

`FifoScheduler` 实现了一个简单的先进先出（FIFO）协作式调度器，使用链表作为就绪队列的底层数据结构。

### 构造函数

#### `new() -> Self`
创建一个新的空 `FifoScheduler` 实例。

- **返回值**: 初始化后的调度器实例
- **复杂度**: O(1)
- **线程安全性**: 类型实现了 `Send` 和 `Sync`，可在多线程环境中安全使用

**Section sources**
- [fifo.rs](file://src/fifo.rs#L31-L35)

### 特有方法

#### `scheduler_name() -> &'static str`
获取调度器名称。

- **返回值**: 静态字符串 `"FIFO"`
- **生命周期**: 返回值具有 `'static` 生命周期

**Section sources**
- [fifo.rs](file://src/fifo.rs#L37-L40)

## RRScheduler 结构体

`RRScheduler` 实现了一个简单的轮转（Round-Robin）抢占式调度器，为每个任务分配固定的时间片。

### 泛型参数

- `T`: 用户任务数据类型
- `MAX_TIME_SLICE`: 编译时常量，表示最大时间片长度

### 构造函数

#### `new() -> Self`
创建一个新的空 `RRScheduler` 实例。

- **返回值**: 初始化后的调度器实例
- **复杂度**: O(1)

**Section sources**
- [round_robin.rs](file://src/round_robin.rs#L75-L79)

### 特有方法

#### `scheduler_name() -> &'static str`
获取调度器名称。

- **返回值**: 静态字符串 `"Round-robin"`

**Section sources**
- [round_robin.rs](file://src/round_robin.rs#L81-L84)

## CFScheduler 结构体

`CFScheduler` 实现了一个简单的完全公平调度器（Completely Fair Scheduler），基于虚拟运行时间进行调度决策。

### 构造函数

#### `new() -> Self`
创建一个新的空 `CFScheduler` 实例。

- **返回值**: 初始化后的调度器实例
- **默认值**: 使用 `Default` trait 时也会调用此构造函数
- **内部状态**: 包含红黑树就绪队列和最小虚拟运行时间跟踪器

**Section sources**
- [cfs.rs](file://src/cfs.rs#L131-L137)

### 特有方法

#### `scheduler_name() -> &'static str`
获取调度器名称。

- **返回值**: 静态字符串 `"Completely Fair"`

**Section sources**
- [cfs.rs](file://src/cfs.rs#L139-L142)

#### `set_nice(&self, nice: isize)`
设置任务的 nice 值以调整其优先级。

- **参数**: `nice` - nice 值范围为 [-20, 19]
- **权重映射**: 根据 Linux 内核的 NICE_TO_WEIGHT 表进行权重转换
- **虚拟运行时间**: 修改优先级时会重置时间增量并更新初始虚拟运行时间

**Section sources**
- [cfs.rs](file://src/cfs.rs#L75-L87)

## 任务包装类型

所有调度器都通过包装类型来扩展用户任务的功能，这些类型提供了统一的访问接口。

### 共同特征

所有任务包装类型都实现了 `Deref` trait，可以直接访问内部数据，并提供 `inner()` 方法获取内部引用。

### CFSTask<T>

为 CFS 调度器设计的任务包装器，包含虚拟运行时间、nice 值等调度相关状态。

#### `inner(&self) -> &T`
返回对内部任务数据的引用。

- **生命周期**: 返回引用的生命周期与 `self` 相同
- **线程安全性**: 内部状态通过原子操作管理，支持并发访问

**Section sources**
- [cfs.rs](file://src/cfs.rs#L108-L111)

### FifoTask<T>

为 FIFO 调度器设计的任务包装器，主要添加了用于链表管理的状态。

#### `inner(&self) -> &T`
宏生成的方法，返回对内部任务数据的引用。

**Section sources**
- [fifo.rs](file://src/fifo.rs#L10-L14)

### RRTask<T, const MAX_TIME_SLICE: usize>

为 RR 调度器设计的任务包装器，包含时间片计数器。

#### `inner(&self) -> &T`
返回对内部任务数据的引用。

- **泛型约束**: `MAX_TIME_SLICE` 必须是编译期常量
- **时间片管理**: 提供自动重置机制，在每次被调度时恢复完整时间片

**Section sources**
- [round_robin.rs](file://src/round_robin.rs#L39-L42)

## 使用示例

以下示例展示了如何使用 axsched 的公共 API 构建一个完整的调度循环。

```rust
// 创建不同类型的任务
let task1 = Arc::new(CFSTask::new("task1"));
let task2 = Arc::new(CFSTask::new("task2"));

// 创建 CFS 调度器
let mut scheduler = CFScheduler::new();

// 初始化调度器
scheduler.init();

// 添加任务
scheduler.add_task(task1);
scheduler.add_task(task2);

// 调度循环
while let Some(mut current) = scheduler.pick_next_task() {
    // 执行任务...
    
    // 将任务放回调度器（如果需要继续调度）
    if task_needs_reschedule {
        scheduler.put_prev_task(current, false);
    }
    
    // 处理定时器滴答
    if scheduler.task_tick(&current) {
        // 可能需要重新调度
    }
}
```

**Section sources**
- [cfs.rs](file://src/cfs.rs#L131-L142)
- [lib.rs](file://src/lib.rs#L18-L61)