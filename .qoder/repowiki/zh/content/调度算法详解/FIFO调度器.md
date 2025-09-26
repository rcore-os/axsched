
# FIFO调度器

<cite>
**本文档引用的文件**
- [fifo.rs](file://src/fifo.rs)
- [lib.rs](file://src/lib.rs)
- [README.md](file://README.md)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构概述](#架构概述)
5. [详细组件分析](#详细组件分析)
6. [依赖分析](#依赖分析)
7. [性能考量](#性能考量)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)

## 简介
FIFO调度器是一种简单的协作式任务调度实现，遵循先进先出（First-In-First-Out）原则。它适用于无需抢占和优先级控制的场景，特别适合低延迟任务处理需求。该调度器通过`linked_list_r4l`库提供的双向链表管理就绪队列，并使用`Arc`智能指针包装任务以实现安全的共享所有权。

## 项目结构
本项目采用模块化设计，主要包含以下核心文件：
- `src/fifo.rs`：FIFO调度器的具体实现
- `src/round_robin.rs`：时间片轮转调度器
- `src/cfs.rs`：完全公平调度器
- `src/lib.rs`：公共接口与基础特征定义
- `Cargo.toml`：构建配置
- `README.md`：使用示例与文档说明

```mermaid
graph TB
subgraph "源码目录"
fifo[fifo.rs]
round_robin[round_robin.rs]
cfs[cfs.rs]
lib[lib.rs]
end
lib --> |导出| fifo
lib --> |导出| round_robin
lib --> |导出| cfs
```

**Diagram sources**
- [fifo.rs](file://src/fifo.rs#L1-L74)
- [lib.rs](file://src/lib.rs#L1-L61)

**Section sources**
- [fifo.rs](file://src/fifo.rs#L1-L74)
- [lib.rs](file://src/lib.rs#L1-L61)

## 核心组件
FIFO调度器的核心由两个关键结构组成：`FifoScheduler`作为调度主体，`FifoTask<T>`作为任务包装器。其基于`BaseScheduler`特征实现标准化接口，确保与其他调度算法的一致性。任务通过`Arc<FifoTask<T>>`形式加入就绪队列，在多线程环境中提供安全的引用计数共享机制。

**Section sources**
- [fifo.rs](file://src/fifo.rs#L10-L22)
- [lib.rs](file://src/lib.rs#L43-L61)

## 架构概述
FIFO调度器采用链表驱动的就绪队列管理模式，所有可运行任务按到达顺序排列。新任务通过`add_task`添加至队尾，调度时从队头取出下一个任务执行。当任务主动让出CPU时，通过`put_prev_task`重新插入队列末尾，维持FIFO语义。

```mermaid
classDiagram
class BaseScheduler {
<<trait>>
+init()
+add_task(task)
+remove_task(task)
+pick_next_task()
+put_prev_task(prev, preempt)
+task_tick(current)
+set_priority(task, prio)
}
class FifoScheduler {
-ready_queue : List<Arc<FifoTask<T>>>
+new()
+scheduler_name()
}
class FifoTask {
inner : T
}
FifoScheduler ..|> BaseScheduler : 实现
FifoScheduler --> List : 使用
List --> Arc : 包含
Arc --> FifoTask : 指向
```

**Diagram sources**
- [fifo.rs](file://src/fifo.rs#L22-L73)
- [lib.rs](file://src/lib.rs#L43-L61)

## 详细组件分析

### 调度器与任务结构分析
`FifoTask<T>`是一个泛型结构体，用于封装任意类型的任务数据。通过`def_node!`宏扩展为链表节点，使其能够被`linked_list_r4l::List`管理。每个任务被`Arc`包裹，允许多个所有者安全访问同一实例。

`FifoScheduler<T>`内部维护一个`List<Arc<FifoTask<T>>>`类型的就绪队列，所有操作均在此链表上进行。初始化为空队列，支持动态增删任务。

#### 类图表示
```mermaid
classDiagram
class FifoTask[T] {
+inner : T
}
class FifoScheduler[T] {
-ready_queue : List<Arc<FifoTask[T]>>
+new() : Self
+scheduler_name() : &'static str
}
class List[T] {
+push_back(item)
+pop_front()
+remove(item)
}
FifoScheduler --> List : 拥有
List --> Arc : 元素类型
Arc --> FifoTask : 指向
```

**Diagram sources**
- [fifo.rs](file://src/fifo.rs#L6-L22)

### 核心方法调用流程分析
FIFO调度器的关键方法遵循严格的操作序列：

```mermaid
sequenceDiagram
participant 用户代码
participant 调度器 as FifoScheduler
participant 队列 as List
participant 任务 as Arc<FifoTask<T>>
用户代码->>调度器 : add_task(task)
调度器->>队列 : push_back(task)
队列-->>调度器 : 完成
调度器-->>用户代码 : 返回
用户代码->>调度器 : pick_next_task()
调度器->>队列 : pop_front()
队列-->>调度器 : 返回任务
调度器-->>用户代码 : Option<Task>
用户代码->>调度器 : put_prev_task(prev, false)
调度器->>队列 : push_back(prev)
队列-->>调度器 : 完成
调度器-->>用户代码 : 返回
```

**Diagram sources**
- [fifo.rs](file://src/fifo.rs#L40-L67)

### 就绪队列管理机制分析
FIFO调度器利用`linked_list_r4l`库实现高效的双向链表操作。`add_task`将任务插入链表尾部，时间复杂度为O(1)；`pick_next_task`从头部弹出任务，同样为O(1)；而`remove_task`需遍历查找目标节点，最坏情况下为O(n)。

内存访问模式呈现良好的局部性：连续的`add_task`和`pick_next_task`操作形成典型的队列行为，缓存命中率高。但由于链表指针间接访问，相比数组结构存在额外开销。

```mermaid
flowchart TD
Start([开始]) --> Add["add_task(task)"]
Add --> PushBack["ready_queue.push_back(task)"]
PushBack --> End1([结束])
Start2([开始]) --> Pick["pick_next_task()"]
Pick --> PopFront["ready_queue.pop_front()"]
PopFront --> Check{"是否为空?"}
Check --> |否| ReturnTask["返回Some(task)"]
Check --> |是| ReturnNone["返回None"]
ReturnTask --> End2([结束])
ReturnNone --> End2
```

**Diagram sources**
- [fifo.rs](file://src/fifo.rs#L50-L58)

## 依赖分析
FIFO调度器依赖于多个外部组件协同工作：

```mermaid
graph LR
A[FifoScheduler] --> B[linked_list_r4l]
A --> C[alloc::sync::Arc]
A --> D[BaseScheduler Trait]
D --> E[axsched Core]
B --> F[内存安全链表]
C --> G[引用计数共享]
E --> H[统一调度接口]
```

**Diagram sources**
- [fifo.rs](file://src/fifo.rs#L1-L3)
- [lib.rs](file://src/lib.rs#L43-L61)

**Section sources**
- [fifo.rs](file://src/fifo.rs#L1-L74)
- [lib.rs](file://src/lib.rs#L1-L61)

## 性能考量
FIFO调度器在特定场景下表现出优越性能：
- **优势**：`add_task`和`pick_next_task`均为常数时间操作，适合高频任务提交与快速切换的低延迟环境。
- **局限性**：缺乏优先级机制可能导致重要任务阻塞；无时间片控制