
上一篇，我学习了linux的中断子系统，下面看一下提供的中断下半部的知识

简单说，就是我们在中断回调函数中，执行业务逻辑的时候，肯定是不能长时间处于中断过程的，如果不支持嵌套中断的话，就没办法响应另一个中断，从而造成卡顿的感觉

所以中断下半部，就是把中断回调中的业务任务，打包成任务/工作，然后直接退出中断，进入中断处理逻辑的下半段的时候，开始执行业务任务/提交给别的进程执行，此时中断又能继续响应了。这样响应迅速

# 中断上下文睡眠问题
## 进程上下文
假设现在 CPU 正在执行一个用户进程 A。

```
CPU
 │
 ▼
进程A
 │
 ├── 用户空间代码
 │
 ├── read() 系统调用
 │       │
 │       ▼
 │   驱动的 read()
 │
 └── 返回用户空间
```

此时即便进入了内核，执行的仍然是进程 A 的任务。

如果驱动需要等待硬件，可以执行：

```
wait_event_interruptible(...);
```

或者：

```
msleep(100);
```

调度器就可以让进程 A 进入睡眠，并调度其他进程。

```
进程A运行
    │
    ▼
进程A睡眠
    │
    ▼
调度进程B运行
    │
    ▼
硬件完成操作
    │
    ▼
唤醒进程A
    │
    ▼
进程A继续执行
```

进程 A 有自己的：

```
struct task_struct
```

有独立的调度状态，可以被挂起、唤醒和重新调度。

这叫做**进程上下文（Process Context）**。


## 中断上下文
假设 CPU 正在执行进程 A，此时一个外设产生中断。

```
进程A运行
    │
    │ 被硬件中断打断
    ▼
┌───────────────────────┐
│    硬中断处理过程      │
│                       │
│    保存现场            │
│    查找irq_desc        │
│    执行handler()       │
│    恢复现场            │
└───────────┬───────────┘
            │
            ▼
       进程A继续运行
```

这个中断处理过程没有为自己创建一个独立、可调度的 `task_struct`。

它借用了当前 CPU 的执行环境。

即便此时访问：

```
current
```

**得到的通常也是被中断的那个任务**。

<mark style="background:#fff88f">中断处理函数本身没有独立的调度身份</mark>，不能将自己挂起，等待以后再恢复。

因此，在普通硬中断上下文里面：

|操作|是否允许|
|---|---|
|`readl()` / `writel()`|可以|
|`spin_lock()`|可以，需正确设计锁|
|`kmalloc(..., GFP_ATOMIC)`|可以|
|`kmalloc(..., GFP_KERNEL)`|不可以|
|`msleep()`|不可以|
|`mutex_lock()`|不可以|
|普通 `i2c_transfer()`|不可以|
|`wait_event()` 等阻塞等待|不可以|
|`schedule_work()`|可以|

另外，普通硬中断处理期间，本地 CPU 的硬中断通常处于关闭状态。

如果一个中断处理函数执行过久，就会影响其他中断的响应延迟。

所以这里存在两个问题：

- **功能限制**：不能执行可能睡眠的操作。
- **性能限制**：不能长时间占用硬中断上下文。

这就是中断上下半部分设计的出发点。

> 简单说就是，<mark style="background:#fff88f">当hart的CSR被触发后，此时的hart执行的指令过程，不属于任何task_struct，所以无法调度，因此不能阻塞/睡眠</mark>（**因为这个是task_struct调度的概念**）


## 中断上半部/下半部

Linux 将中断处理工作按照紧急程度进行拆分。

```
                 硬件中断发生
                       │
                       ▼
              ┌─────────────────┐
              │    中断上半部    │
              │    Top Half     │
              │                 │
              │  确认中断来源   │
              │  必要的硬件操作 │
              │  保存必要数据   │
              │  安排后续工作   │
              └────────┬────────┘
                       │
                       ▼
                尽快退出硬中断， （所以此时，hart的CSR已经被清除了，中断下半部已经恢复到进程上下文了）
                       │
                       ▼
              ┌─────────────────┐
              │    中断下半部    │
              │  Bottom Half    │
              │                 │
              │  后续数据处理   │
              │  协议解析       │
              │  读取设备数据   │
              │  其他延后操作   │
              └─────────────────┘
```

例如：

```
static irqreturn_t button_irq_handler(int irq, void *dev_id)
{
    struct button_data *button = dev_id;

    /* 安排后续工作 */
    schedule_work(&button->work);

    return IRQ_HANDLED;
}
```

后续工作：

```
static void button_work_func(struct work_struct *work)
{
    /* 在这里进行后续处理 */
}
```

这里你需要建立一个非常重要的认知：

**中断下半部是一种延后处理的设计思想，Linux 提供了多种实现机制。**

经典的三种实现是：

```
                   中断下半部
                       │
          ┌────────────┼────────────┐
          │            │            │
          ▼            ▼            ▼
       softirq      tasklet     workqueue
       软中断       小任务       工作队列
```

实际上还有一种现在设备驱动中非常常用的机制：

```
Threaded IRQ
中断线程化
```

我们逐个来看。


# 软中断 softirq

**Linux 的软中断究竟是什么？**
Linux softirq 完全可以通过软件数据结构和函数调用实现。

触发 softirq 本身不需要 CPU 再次进入异常向量，也不需要 GIC 或 PLIC 参与。

它的基本设计其实很简单。

**假设我们自己来设计一个软中断系统**，需要什么？

1. **一个数组**，保存各种<mark style="background:#fff88f">软中断处理函数</mark>。
	1. 注意，这里提供的是**方法**
2. 一个变量，记录哪些软中断需要执行。
	1. 每个hart一个pending的变量，用来启动对应的**软中断处理函数**
3. 一个合适的执行时机，检查这个变量并调用相应函数。

Linux 的基本思路就是这样。

在你的 Linux 6.6.164 中：

```
include/linux/interrupt.h:553
```

```
enum
{
    HI_SOFTIRQ = 0,
    TIMER_SOFTIRQ,
    NET_TX_SOFTIRQ,
    NET_RX_SOFTIRQ,
    BLOCK_SOFTIRQ,
    IRQ_POLL_SOFTIRQ,
    TASKLET_SOFTIRQ,
    SCHED_SOFTIRQ,
    HRTIMER_SOFTIRQ,
    RCU_SOFTIRQ,

    NR_SOFTIRQS
};
```

总共定义了 10 种。

|  编号 | 名称               | 用途           |
| --: | ---------------- | ------------ |
|   0 | HI_SOFTIRQ       | 高优先级 tasklet |
|   1 | TIMER_SOFTIRQ    | 普通定时器        |
|   2 | NET_TX_SOFTIRQ   | 网络发送相关处理     |
|   3 | NET_RX_SOFTIRQ   | 网络接收相关处理     |
|   4 | BLOCK_SOFTIRQ    | 块设备相关处理      |
|   5 | IRQ_POLL_SOFTIRQ | IRQ 轮询处理     |
|   6 | TASKLET_SOFTIRQ  | 普通 tasklet   |
|   7 | SCHED_SOFTIRQ    | 调度器相关处理      |
|   8 | HRTIMER_SOFTIRQ  | 高精度定时器相关软中断  |
|   9 | RCU_SOFTIRQ      | RCU 相关处理     |

> <mark style="background:#fff88f">注意，软中断仅仅只是一个注册函数，后面执行的机制，他并不是规定如何执行</mark>

## 软中断处理函数的管理

源码位置：

```
kernel/softirq.c:59
```

```
static struct softirq_action softirq_vec[NR_SOFTIRQS];
```

其中：

```
struct softirq_action
{
    void (*action)(struct softirq_action *);
};
```

看到这里，你应该已经明白了。

它就是一个保存函数指针的数组。

```
softirq_vec[10]

┌───────┬───────────────────────┐
│ index │ action                │
├───────┼───────────────────────┤
│   0   │ tasklet_hi_action()   │
│   1   │ run_timer_softirq()   │
│   2   │ net_tx_action()       │
│   3   │ net_rx_action()       │
│   4   │ ...                   │
│   5   │ ...                   │
│   6   │ tasklet_action()      │
│   7   │ ...                   │
│   8   │ ...                   │
│   9   │ ...                   │
└───────┴───────────────────────┘
```

内核提供一个函数来安装处理函数。

```
kernel/softirq.c:727
```

```
void open_softirq(
    int nr,
    void (*action)(struct softirq_action *))
{
    softirq_vec[nr].action = action;
}
```

例如：
```
open_softirq(TASKLET_SOFTIRQ, tasklet_action);
```

相当于：
```
softirq_vec[6].action = tasklet_action;
```

和我们之前学习的硬中断注册相比，简单了很多。


## 如何触发软中断的处理函数

假设执行：

```
raise_softirq(NET_RX_SOFTIRQ);
```

它会立即进入 `net_rx_action()` 吗？

通常不会直接执行。

**它的核心操作是将对应的 Pending 位设置为 1**。（<mark style="background:#fff88f">在中断回调函数里面，此时还处于中断上下文中</mark>）

源码位置：

```
kernel/softirq.c:724
```

```
or_softirq_pending(1UL << nr);
```

假设每个 CPU 都有一个自己的软中断挂起位图。

```
unsigned int pending;
```

初始情况：

```
bit     9 8 7 6 5 4 3 2 1 0

pending 0 0 0 0 0 0 0 0 0 0
```

此时产生网络接收软中断：

```
raise_softirq(NET_RX_SOFTIRQ);
```

等价于：

```
pending |= (1 << 3);
```

结果：

```
bit     9 8 7 6 5 4 3 2 1 0

pending 0 0 0 0 0 0 1 0 0 0
```

又产生一个普通 tasklet：

```
raise_softirq(TASKLET_SOFTIRQ);
```

结果：

```
bit     9 8 7 6 5 4 3 2 1 0

pending 0 0 0 1 0 0 1 0 0 0
              ▲     ▲
              │     │
           TASKLET  NET_RX
```

到这里，系统已经知道有两种软中断需要处理了。

## 软中断处理函数执行时机


这里有两种执行时机

### 硬件上下文推出后，执行

```
CPU正在运行进程A
       │
       ▼
硬件中断发生
       │
       ▼
执行硬中断handler()
       │
       ├── raise_softirq()
       │       └── 设置pending位
       │
       ▼
硬中断handler返回
       │
       ▼
irq_exit_rcu()             (退出硬件上下文)
       │
       ▼
检查是否存在待处理softirq
       │
       ▼
invoke_softirq()
       │
       ▼
__do_softirq()
       │
       ▼
执行对应软中断函数
       │
       ▼
恢复执行进程A
```

注意，此时虽然硬中断处理函数已经返回，**硬件上下文已经退出，处于进程上下文**，**但 CPU 可能还没有恢复到原来的进程**，

你的内核源码：

```
kernel/softirq.c:651
```

简化后：

```c
static inline void __irq_exit_rcu(void)
{
    /* 退出硬中断上下文 */

    if (!in_interrupt() && local_softirq_pending())
        invoke_softirq();
}
```

具体执行软中断的逻辑可以简化为：

```
pending = local_softirq_pending();

set_softirq_pending(0);

local_irq_enable();

for (int i = 0; i < NR_SOFTIRQS; i++) {

    if (pending & (1 << i))
        softirq_vec[i].action(&softirq_vec[i]);
}
```

这里有一个非常关键的操作：

```
local_irq_enable();
```

**软中断处理期间，通常允许本地硬中断再次发生**。
> 所以虽然还没有全部退出中断上下文，但是已经允许再次进入中断了

```
执行进程A
    │
    ▼
执行硬中断
    │
    ▼
执行软中断
    │
    ├────── 新的硬中断发生
    │              │
    │              ▼
    │         执行硬中断
    │              │
    ◄──────────────┘
    │
    ▼
继续执行软中断
    │
    ▼
恢复进程A
```

这就是为什么将部分工作移出硬中断处理函数，有助于改善硬中断响应延迟。

**但是软中断仍然不能睡眠。**

> <mark style="background:#fff88f">所以这个就相当于在原来的进程上下文中，多塞了一个任务</mark>


### 由 ksoftirqd 内核线程执行

假设现在网卡正在持续接收大量数据。

```
硬中断
   ↓
软中断
   ↓
新的硬中断
   ↓
新的软中断
   ↓
新的硬中断
   ↓
新的软中断
```

如果一直处理下去，普通进程就可能长时间得不到 CPU（因为一直在原来的进程过程之前，**疯狂插队**）

因此 Linux 对一次软中断处理中的**重复执行**进行了限制

你服务器中的源码：

```
kernel/softirq.c:499
```

```
#define MAX_SOFTIRQ_TIME     msecs_to_jiffies(2)
#define MAX_SOFTIRQ_RESTART  10
```

当处理完一轮后，如果仍有新的软中断挂起，内核会检查时间、重复次数以及是否需要重新调度。

必要时调用：

```
wakeup_softirqd();
```

将**剩余工作交给专门的内核线程**。

```
CPU0 → ksoftirqd/0
CPU1 → ksoftirqd/1
CPU2 → ksoftirqd/2
CPU3 → ksoftirqd/3
```

这里的 2ms 是重复处理时的预算判断，不会强行打断一个已经执行过久的软中断回调。

注意一个容易误解的问题：

> 既然 ksoftirqd 是内核线程，那么它执行的软中断可以睡眠吗？

<mark style="background:#ff4d4f">仍然不可以。</mark>

即便由 `ksoftirqd` 执行，软中断回调也必须遵守软中断上下文的约束


## softirq 在多核系统中如何管理

我们要记住，软中断处理函数表，仅仅只是函数指针，所以是可以并发调用的，多个hart在返回各自的进程指令之前，**独立插入跳转软中断方法**

```
            全局 softirq_vec[]
          ┌─────────────────────┐
          │ NET_RX → 函数地址   │
          │ TIMER  → 函数地址   │
          │ TASKLET→ 函数地址   │
          └─────────────────────┘
              ▲             ▲
              │             │
       ┌──────┴──────┐ ┌────┴────────┐
       │    CPU0     │ │    CPU1     │
       │             │ │             │
       │ pending位图 │ │ pending位图 │
       │ ksoftirqd/0 │ │ ksoftirqd/1 │
       └─────────────┘ └─────────────┘
```

- 软中断处理函数表是全局的。
- 软中断 Pending 位图是每 CPU 独立的。
- <mark style="background:#fff88f">同一种软中断可以在多个 CPU 上同时执行</mark>。

因此，**softirq 的实现者**需要自己考虑**共享数据的并发访问**问题。

这也是为什么 Linux 又在 softirq 基础上封装了 tasklet。

> 所以，tasklet的考虑，仅仅是因为对**共享数据**的**并发访问**








# tasklet
tasket就是软中断机制里面注册的某个软中断处理函数

## 原因
假设现在有一个问题。

Linux 只定义了 10 种软中断，而系统中可能存在几百个设备驱动。

如果每个驱动都需要自己的中断下半部，难道要不断修改：

```
enum {
    HI_SOFTIRQ,
    TIMER_SOFTIRQ,

    BUTTON_SOFTIRQ,
    LED_SOFTIRQ,
    UART_SOFTIRQ,
    SENSOR_SOFTIRQ,

    ...
};
```

显然不合适。

因此，Linux 提供了一个专门的软中断类型：

```
TASKLET_SOFTIRQ
```

所有普通 tasklet 都可以通过这个软中断统一调度。

```
softirq_vec[TASKLET_SOFTIRQ]
              │
              ▼
       tasklet_action()
              │
              ▼
       遍历tasklet链表
              │
       ┌──────┼──────┐
       ▼      ▼      ▼
    按键任务 UART任务 其他任务
```

**Tasklet 就是基于 softirq 实现的一套可动态创建、调度的回调机制。**

> 所以tasklet就是一个**通用的任务回调操作方法**，他不是处理数据，而是处理（调用某个任务）这样的数据。所以<mark style="background:#fff88f">tasklet项的软中断处理函数，就是负责调用某个变量指定的方法</mark>

## tasklet 的数据结构

这个就是我上面说的，**tasklet项的软中断处理函数，输入的变量的定义**，也就是<mark style="background:#fff88f">tasklet软中断的任务</mark>

Linux 6.6 中简化如下：

```c
struct tasklet_struct
{
    struct tasklet_struct *next;

    unsigned long state;

    atomic_t count;

    bool use_callback;

    union {
        void (*func)(unsigned long data);

        void (*callback)(struct tasklet_struct *t);   //新版，我们目前用这个
    };

    unsigned long data;
};
```

| 成员         | 作用            |
| ---------- | ------------- |
| `next`     | 连接下一个 tasklet |
| `state`    | 保存调度、运行等状态位   |
| `count`    | 禁用计数          |
| `func`     | 旧式回调函数        |
| `callback` | **新式回调函数**    |
| `data`     | 旧式回调参数        |
<mark style="background:#fff88f">Linux 为每个 CPU 维护 tasklet 链表</mark>

```
kernel/softirq.c:740
```

```
static DEFINE_PER_CPU(
    struct tasklet_head,
    tasklet_vec
);
```

整体结构如下：

```
CPU0
 │
 └── tasklet_vec
          │
          ▼
      tasklet A
          │
          ▼
      tasklet B
          │
          ▼
         NULL


CPU1
 │
 └── tasklet_vec
          │
          ▼
      tasklet C
          │
          ▼
         NULL
```


## 使用tasklet

当我们处于中断上下文时

### 第一步：驱动运行时资源

```c
struct button_data {

    int irq;

    struct gpio_desc *gpio;

    struct tasklet_struct tasklet;
};
```

你会发现，我们又使用了之前学习的内嵌结构体的设计方式。

### 第二步：实现 tasklet 任务的回调函数

```
static void button_tasklet_func(struct tasklet_struct *t)
{
    struct button_data *button;

    button = container_of(
        t,
        struct button_data,
        tasklet
    );

    pr_info("button tasklet, irq=%d\n", button->irq);
}
```


### 第三步：在 probe 中初始化

在probe中，**就要把定义好的回调函数，写入到tasklet struct的实例中去**

这样，<mark style="background:#fff88f">我们就创建了一个可以交付的任务了</mark>
```
tasklet_setup(
    &button->tasklet,
    button_tasklet_func
);
```

### 第四步：在中断上下文中，提交tasklet任务

```
static irqreturn_t button_irq_handler(
    int irq,
    void *dev_id)
{
    struct button_data *button = dev_id;

    tasklet_schedule(&button->tasklet);         //提交一次任务

    return IRQ_HANDLED;
}
```

### 第五步：卸载时清理

先停止可能继续提交 tasklet 的中断源，再执行：

```
tasklet_kill(&button->tasklet);               //从当前hart的tasklet任务队列里面，删除这个tasklet任务
```

避免设备上下文已经被释放，tasklet 仍在访问它。




## 中断上下文中，提交tasklet任务，如何实现
tasklet_schedule() 内部做了什么？

你服务器上的源码：

```
include/linux/interrupt.h:712
```

```
static inline void tasklet_schedule(
    struct tasklet_struct *t)
{
    if (!test_and_set_bit(TASKLET_STATE_SCHED,
                          &t->state))
        __tasklet_schedule(t);
}
```

首先检查这个 tasklet 是否已经被调度。

如果还没有，就进入：

```
kernel/softirq.c:759
```

```
void __tasklet_schedule(struct tasklet_struct *t)
{
    __tasklet_schedule_common(
        t,
        &tasklet_vec,
        TASKLET_SOFTIRQ
    );
}
```

核心代码如下：

```
head = this_cpu_ptr(headp);

t->next = NULL;

*head->tail = t;

head->tail = &t->next;

raise_softirq_irqoff(softirq_nr);
```

它做了两件事。

1. 将当前 tasklet 加入本 CPU 的 tasklet 链表。
2. 触发 `TASKLET_SOFTIRQ`。

整个流程就串起来了。

```
button_irq_handler()
         │
         ▼
tasklet_schedule()
         │
         ├── 加入当前CPU的tasklet链表
         │
         └── 触发TASKLET_SOFTIRQ
                       │
                       ▼
                pending第6位置1
                       │
                       ▼
                硬中断处理结束
                       │
                       ▼
                 __do_softirq()
                       │
                       ▼
              softirq_vec[6].action()
                       │
                       ▼
                 tasklet_action()
                       │
                       ▼
                遍历tasklet链表
                       │
                       ▼
              button_tasklet_func()
```

而这个对应关系是在内核启动时建立的。

```
kernel/softirq.c:933
```

```
open_softirq(TASKLET_SOFTIRQ, tasklet_action);

open_softirq(HI_SOFTIRQ, tasklet_hi_action);
```

现在你应该明白，为什么说 **tasklet 是基于软中断实现的了**。



**Tasklet 已被标记为不推荐用于新开发。学习它有助于理解内核和阅读旧驱动，新驱动优先考虑工作队列或线程化中断。**





# 工作队列

前面两种方式都存在一个共同限制。

```
softirq  → 不能睡眠
tasklet  → 不能睡眠
```

那么如果中断下半部需要：

```
msleep(20);

mutex_lock(...);

i2c_transfer(...);

kmalloc(..., GFP_KERNEL);
```

怎么办？

Linux 提供了工作队列机制。


## 工作队列的设计思路

既然中断上下文不能睡眠，那么可以将需要处理的工作交给一个能够被调度的内核线程。

```
硬中断处理函数
       │
       ▼
创建或提交一个工作
       │
       ▼
┌─────────────────────────┐
│       工作队列           │
│                         │
│  workA → workB → workC  │
└────────────┬────────────┘
             │
             ▼
      kworker 内核线程
             │
             ▼
      执行工作的回调函数
             │
             ├── 可以睡眠
             ├── 可以申请互斥锁
             ├── 可以进行I2C通信
             └── 可以被调度
```

工作队列的回调运行在进程上下文中。

这是它和 tasklet 最重要的区别。


## 相关数据结构

| 结构体                       | 作用                                 |
| ------------------------- | ---------------------------------- |
| `struct work_struct`      | 描述一个**具体的工作**， = tasklet_struct    |
| `struct workqueue_struct` | 描述一个逻辑工作队列 = tasklet_struct**的队列** |
| `struct worker_pool`      | 管理工作线程池和待执行工作                      |
| `struct worker`           | 描述一个工作线程                           |
简化后的关系：

```
           struct workqueue_struct
                     │
                     ▼
           struct pool_workqueue
                     │
                     ▼
             struct worker_pool
           ┌────────────────────┐
           │                    │
           │ 待执行工作链表      │
           │                    │
           │ workA              │
           │   ↓                │
           │ workB              │
           │   ↓                │
           │ workC              │
           │                    │
           │ 工作线程池          │
           │                    │
           │ worker0            │
           │ worker1            │
           │ worker2            │
           └────────────────────┘
```

Linux 可以让**多个逻辑工作队列共享底层线程池**。

每创建一个工作队列，并不意味着就要单独创建一个新的内核线程。这两个是解耦的

### work_struct

```c
struct work_struct {

    atomic_long_t data;           //任务参数

    struct list_head entry;

    work_func_t func;             //任务函数
};
```

```
typedef void (*work_func_t)(struct work_struct *work);
```

它和前面的 tasklet 非常相似。

```
work_struct
├── data     工作状态及相关信息
├── entry    用于挂入工作链表
└── func     工作回调函数
```



## 如何使用

继续使用按键驱动。

### 第一步：定义驱动运行时资源

```
struct button_data {

    int irq;

    struct gpio_desc *gpio;

    struct work_struct work;        //定义一个任务
};
```

### 第二步：定义这个任务的任务函数

```
static void button_work_func(struct work_struct *work)
{
    struct button_data *button;
    int value;

    button = container_of(
        work,
        struct button_data,
        work
    );

    msleep(20);

    value = gpiod_get_value_cansleep(button->gpio);

    if (value < 0)
        return;

    pr_info("button value = %d\n", value);
}
```

现在可以使用：

```
msleep(20);
```

因为这个函数将由 `kworker` 内核线程执行。

这里先用睡眠演示执行上下文，真正的按键消抖还有更合适的写法。

### 第三步：把任务函数写入任务实例

```
INIT_WORK(&button->work, button_work_func);
```

### 第四步：在硬件上下文中提交任务

```
static irqreturn_t button_irq_handler(
    int irq,
    void *dev_id)
{
    struct button_data *button = dev_id;

    schedule_work(&button->work);               //提交任务到任务列表中

    return IRQ_HANDLED;
}
```

### 第五步：卸载时取消工作

先确保不会再有新的中断提交工作，然后执行：

```
cancel_work_sync(&button->work);              //从任务列表中删除任务
```

确保工作已经取消或者执行完毕，再释放设备上下文。

## schedule_work() 内部做了什么

在你的 Linux 6.6.164 中：

```
include/linux/workqueue.h:626
```

```
static inline bool schedule_work(struct work_struct *work)
{
    return queue_work(system_percpu_wq, work);
}
```

内核已经提供了默认的系统工作队列。

对于简单驱动，我们直接使用即可。

整体流程如下：

```
button_irq_handler()
         │
         ▼
schedule_work(&button->work)
         │
         ▼
queue_work()
         │
         ▼
queue_work_on()
         │
         ▼
__queue_work()
         │
         ├── 找到相应的worker_pool
         ├── 将work加入待执行链表
         ├── 必要时唤醒worker
         │
         ▼
硬中断处理函数返回
```

另外一边，工作线程会执行：

```
worker_thread()
       │
       ▼
process_one_work()
       │
       ▼
worker->current_func(work)
       │
       ▼
button_work_func(work)
       │
       ▼
container_of()
       │
       ▼
取得button_data
       │
       ▼
执行具体设备操作
```

这里可以直接对照你服务器上的源码。

```
kernel/workqueue.c:1849   queue_work_on()
kernel/workqueue.c:2560   process_one_work()
kernel/workqueue.c:2657   worker->current_func(work)
kernel/workqueue.c:2760   worker_thread()
```

工作提交后，具体执行时机由内核调度决定。在多核环境下，也要考虑工作回调和其他执行路径之间的并发


## 延迟工作队列 delayed_work

这个其实就是增加了定时器中断。<mark style="background:#fff88f">其实就是在硬件上下文中，原来提交任务的行为，变成了启动一个定时器任务，然后定时器中断的回调中，帮你提交任务</mark>


### struct delayed_work
```
struct delayed_work {

    struct work_struct work;

    struct timer_list timer;         //其实就是封装了一个定时器

    /* 其他成员 */
};
```

可以理解为定时器与普通工作的组合。

```
delayed_work
    │
    ├── timer
    │      └── 到期后提交工作
    │
    └── work
           └── 由kworker执行
```

### 定义设备上下文

```
struct button_data {

    int irq;

    struct gpio_desc *gpio;

    struct delayed_work work;
};
```

### 初始化

```
INIT_DELAYED_WORK(
    &button->work,
    button_work_func
);
```

### 中断处理函数

```
static irqreturn_t button_irq_handler(
    int irq,
    void *dev_id)
{
    struct button_data *button = dev_id;

    mod_delayed_work(
        system_wq,
        &button->work,
        msecs_to_jiffies(20)
    );

    return IRQ_HANDLED;
}
```

### 工作回调函数

```
static void button_work_func(struct work_struct *work)
{
    struct button_data *button;
    int value;

    button = container_of(
        to_delayed_work(work),
        struct button_data,
        work
    );

    value = gpiod_get_value_cansleep(button->gpio);

    if (value < 0)
        return;

    pr_info("button value = %d\n", value);
}
```

### 释放

```
cancel_delayed_work_sync(&button->work);
```

这里使用 `mod_delayed_work()`，可以在工作仍处于等待期间时，重新调整它的执行时间。

相比直接在工作函数中 `msleep(20)`，等待阶段无需占用一个正在执行该工作的 worker。



# 线程化中断

> 这个一句话说就是，帮你提前构造好了work_struct实例，你只需要提供好任务回调函数，他就自动进行工作队列调用，**省去了之前注册的繁琐行为**

回忆之前我们学习的：

```
request_irq();
```

它的底层实现实际上是：

```
request_threaded_irq(
    irq,
    handler,
    NULL,
    flags,
    name,
    dev
);
```

你有没有注意到这个 `NULL`？

它就是为中断线程处理函数预留的。

## request_threaded_irq()

```
int request_threaded_irq(
    unsigned int irq,
    irq_handler_t handler,
    irq_handler_t thread_fn,
    unsigned long flags,
    const char *name,
    void *dev
);
```

这个接口允许同时提供两个函数。

| 参数          | 含义                    |
| ----------- | --------------------- |
| `handler`   | 硬中断上下文执行的上半部          |
| `thread_fn` | IRQ **内核线程执行的后续处理函数** |

```
硬件中断
    │
    ▼
handler()
    │
    ├── 判断是否是本设备产生的中断
    ├── 必要的紧急处理
    │
    ▼
return IRQ_WAKE_THREAD
    │
    ▼
唤醒IRQ内核线程
    │
    ▼
thread_fn()
    │
    ├── 可以睡眠
    ├── 可以申请mutex
    ├── 可以执行I2C通信
    │
    ▼
return IRQ_HANDLED
```

这也是之前 `struct irqaction` 中为什么同时存在两个函数指针。

```
struct irqaction {

    irq_handler_t handler;

    irq_handler_t thread_fn;

    struct task_struct *thread;

    void *dev_id;

    /* ... */
};
```

现在这部分知识就连贯起来了


# 总结
![[Pasted image 20261222220134.png]]

<mark style="background:#ff4d4f">另外要注意：</mark>

**调度次数不一定等于回调执行次数。**

例如连续执行：

```
schedule_work(&button->work);
schedule_work(&button->work);
schedule_work(&button->work);
```

**如果第一次提交的工作还在等待执行，后面两次可能不会再次入队**。

Tasklet 也存在类似的合并行为，softirq 的 Pending 位图同样**不会记录重复触发次数**。

如果每个硬件事件都必须被处理，驱动还需要自己维护计数器、FIFO 或事件队列







