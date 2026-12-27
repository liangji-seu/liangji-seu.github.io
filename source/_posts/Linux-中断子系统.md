
# 1. arm和riscv硬件中断架构对比

![[Pasted image 20261222164313.png]]

我们首先来看一下riscv下的中断硬件的连接方式

## riscv-中断硬件架构

分成
- hart
	- intc (hart内部的硬件电路逻辑，连接plic/clint和CSR)
	- plic/clint
	- gpio/uart/i2c
	- 按键/外设

其中，
- clint是每个hart都有自己的寄存器，用来原理软件中断和定时器中断
- plic是所有hart共用的，用来管理外部中断

下面来看一下，当一个外设的控制器使能了中断，然后外设产生中断后，中断信号的传输路径

```
外设发生事件
      │
      ▼
外设控制器产生中断请求 (gpio5/i2c1控制器，输入是pin脚输入电平，中断输出是控制器的中断线信号)
      │
      ▼
中断控制器进行仲裁、分发（plic，输入是各种外设控制器的中断信号=source，输出是cause:外部中断）
      │
      ▼
CPU 感知到中断（intc接收到cause，然后设置CSR，造成hart指令流中断）
      │
      ▼
CPU 自动跳转到异常向量入口（硬件逻辑结束，下面是软件逻辑）
      │
      ▼
Linux 判断具体中断来源（查询CSR，发现是外部中断，MMIO访问plic，查询source，MMIO访问gpio5，查询哪个pin的中断）
      │
      ▼
Linux 查找对应的中断描述符（IRQ唯一确定一段中断信号，定位pin脚）
      │
      ▼
执行驱动注册的中断处理函数（依赖probe已经建立好的irq_domain,一路从上到下的中断处理函数调用下去，调用到最后的gpio5 pin脚的回调函数）
      │
      ▼
完成中断处理，恢复之前的执行现场
```

这里面涉及三个层次。

|层次|负责的工作|
|---|---|
|CPU 架构|感知中断、保存异常状态、跳转到异常入口|
|中断控制器|管理中断源、优先级、屏蔽和分发|
|Linux 中断子系统|管理中断编号、映射关系、处理函数和中断流程|

你现在产生疑惑的各种编号，就是因为这三个层次都有自己的**编号体系。**

> 所以这边需要搞懂三件事：<mark style="background:#fff88f">硬件连接</mark>，<mark style="background:#fff88f">IRQ编号定义</mark>，<mark style="background:#fff88f">中断子系统的数据结构管理</mark>


## 中断编号定义

下面来剖析一下各个编号的定义，之前经常搞不清：
- <mark style="background:#affad1">**中断source ID**</mark>
	- plic的输入端的编号，一般芯片设计的时候固定好了连接位置。
	- ![[Pasted image 20261222200054.png|174]]<mark style="background:#fff88f">这个编号通常在芯片设计阶段就已经确定了</mark>
	- ![[Pasted image 20261222200214.png|288]]
- <mark style="background:#affad1">**中断cause ID** </mark>
	- intc的输入端，区分：**外部中断**/**定时器中断**/**软件中断**
	- ![[Pasted image 20261222200335.png|308]]
- **INTID**
	- 上面source/cause都是riscv架构下这种intc和plic分离情况下的定义
	- 在arm架构下，GIC是吧intc，plic，clint整合到一起，共享一个全局的编号，就是INTID，下面细说
- **hwirq**
	- 这个是gpio5对各个pin视角下的domain的irq编号
- **IRQ/virq**
	- 这个是整个中断硬件体系下的任意硬件输出中断信号的全局唯一的定义


### arm-GIC工作方式

GICv2 中两个最重要的组成部分是：

- <mark style="background:#fff88f">Distributor，中断分发器。</mark>（这个可以理解为<mark style="background:#fff88f">各个hart的clint</mark>和<mark style="background:#fff88f">共享的plic</mark>）
- <mark style="background:#fff88f">CPU Interface，CPU 接口。</mark> （这个可以理解为<mark style="background:#fff88f">各个hart的intc</mark>）

```
 UART      I2C      GPIO      SPI
   │        │         │        │
   ▼        ▼         ▼        ▼
┌─────────────────────────────────────────┐
│                 GIC                     │
│                                         │
│  ┌───────────────────────────────────┐  │
│  │           Distributor             │  │
│  │                                   │  │
│  │  中断使能、Pending、优先级、路由    │  │
│  └──────────┬──────────────┬─────────┘  │
│             │              │            │
│             ▼              ▼            │
│      ┌────────────┐ ┌────────────┐      │
│      │CPU IF 0    │ │CPU IF 1    │      │
│      └──────┬─────┘ └──────┬─────┘      │
└─────────────┼──────────────┼────────────┘
              │ IRQ/FIQ      │ IRQ/FIQ
              ▼              ▼
           Cortex-A7      Cortex-A7
```

讲义中的设备树：

```
intc: interrupt-controller@a01000 {
    compatible = "arm,gic-400", "arm,cortex-a7-gic";

    interrupt-controller;
    #interrupt-cells = <3>;

    reg = <0x00a01000 0x1000>,              //Distributor 中断分发器
          <0x00a02000 0x2000>,              //intc
          <0x00a04000 0x2000>,              //下面两个是虚拟化用的，不用关心
          <0x00a06000 0x2000>;
};
```

> 所以GIC也可以看成是**总线从设备**，可以MMIO访问

<mark style="background:#fff88f">GIC 中的 SGI、PPI、SPI 分别是什么</mark>

- **SGI**
	- 软件中断，每个hart都有各自独立的寄存器
	- INTID：0-15
- **PPI**
	- 私有外设中断（比如定时器中断），每个hart都有各自独立的寄存器
	- INTID：16-31
- **SPI**
	- 共享外设中断（plic受理的外部中断），所有hart共用这些寄存器
	- INTID：32-1019

**下面看一下GIC的内部硬件布局**
```
                        GIC
┌───────────────────────────────────────────────┐
│                                               │
│              公共 SPI (32~1019)                │
│                                               │
│         UART、I2C、GPIO、DMA、USB              │
│                                               │
├───────────┬───────────┬───────────┬───────────┤
│ CPU0 私有 │ CPU1 私有 │ CPU2 私有 │ CPU3 私有 │
├───────────┼───────────┼───────────┼───────────┤
│ SGI 0     │ SGI 0     │ SGI 0     │ SGI 0     │
│ SGI 1     │ SGI 1     │ SGI 1     │ SGI 1     │
│ ...       │ ...       │ ...       │ ...       │
│ SGI 15    │ SGI 15    │ SGI 15    │ SGI 15    │
├───────────┼───────────┼───────────┼───────────┤
│ PPI 16    │ PPI 16    │ PPI 16    │ PPI 16    │
│ PPI 17    │ PPI 17    │ PPI 17    │ PPI 17    │
│ ...       │ ...       │ ...       │ ...       │
│ PPI 31    │ PPI 31    │ PPI 31    │ PPI 31    │
├───────────┼───────────┼───────────┼───────────┤
│ CPU IF 0  │ CPU IF 1  │ CPU IF 2  │ CPU IF 3  │
└─────┬─────┴─────┬─────┴─────┬─────┴─────┬─────┘
      ▼           ▼           ▼           ▼
    CPU0        CPU1        CPU2        CPU3
```


因此对于四核 CPU：

- SGI 有 4 × 16 个私有中断实例。
- PPI 有 4 × 16 个私有中断编号位置。
- SPI 最多有 988 个公共中断编号。

#### GIC的SGI工作
假设 CPU0 想让 CPU2 执行某项工作。

CPU0 通过软件写入 GIC Distributor 中的寄存器：（**通过MMIO写寄存器**）

```
GICD_SGIR  // Software Generated Interrupt Register
```
寄存器的主要字段如下。

```
31    26 25     24 23             16       3       0
┌───────┬─────────┬─────────────────┬─────┬─────────┐
│       │ Filter  │ CPU Target List │ ... │ SGI ID  │
└───────┴─────────┴─────────────────┴─────┴─────────┘
```

假设 CPU 接口编号与 CPU 编号一致，忽略安全分组配置。

```
writel((1 << 18) | 3, GICD_SGIR);
```

表示指定 CPU2，发送 SGI 3。

```
CPU0
  │
  │ 写 GICD_SGIR
  │ Target = CPU2
  │ SGI ID = 3
  ▼
GIC Distributor
  │
  ├── CPU0.SGI[3].Pending = 0
  ├── CPU1.SGI[3].Pending = 0
  ├── CPU2.SGI[3].Pending = 1
  └── CPU3.SGI[3].Pending = 0
             │
             ▼
       CPU Interface 2
             │
             ▼
           CPU2
             │
             ▼
         进入中断
```

SGI 支持三种目标选择方式：

|TargetListFilter|含义|
|---|---|
|`00`|发送给指定的 CPU 集合|
|`01`|发送给除自己之外的所有 CPU|
|`10`|发送给自己|
|`11`|保留|

#### GIC的PPI
假设每个 CPU 都有自己的本地定时器。

```
CPU0 Timer ─────► CPU0

CPU1 Timer ─────► CPU1

CPU2 Timer ─────► CPU2

CPU3 Timer ─────► CPU3
```

每个 CPU 都可以使用相同的 PPI 编号（**INTID=30**），但对应各自独立的中断状态。

例如：

```
CPU0 的 PPI 30 → CPU0 的定时器
CPU1 的 PPI 30 → CPU1 的定时器
```

这就是 Private 的含义。

可以类比 RISC-V 中每个 Hart 自己的定时器中断。

#### GIC的SPI

SPI是所有hart共享的，那么当外部中断来临时，具体通知哪一个hart响应呢？

**每一个 SPI 中断源，都有对应的目标 CPU 配置寄存器，由操作系统提前配置。**

![[Pasted image 20261222201846.png|472]]


<mark style="background:#fff88f">中断路由是如何配置的？</mark>

GICv3 的 Distributor 中存在一组 MMIO 寄存器。

```
GICD_IROUTER<n>
```

其中 `n` 是中断 ID。

假设 Linux 初始化时进行了如下配置（伪代码，假设单集群）。

```
GICD_IROUTER40 = 0x00;  // UART0 -> CPU0
GICD_IROUTER41 = 0x01;  // I2C0  -> CPU1
GICD_IROUTER42 = 0x02;  // USB   -> CPU2
GICD_IROUTER43 = 0x03;  // DMA   -> CPU3
```

每个寄存器为 64 位，主要字段如下。

|位域|名称|含义|
|---|---|---|
|[39:32]|Aff3|第三级亲和性|
|[31]|IRM|中断路由模式|
|[23:16]|Aff2|第二级亲和性|
|[15:8]|Aff1|第一级亲和性|
|[7:0]|Aff0|第零级亲和性|

这些 Aff 字段与 CPU 的 `MPIDR_EL1` 中的亲和性字段对应。

其中 IRM 非常重要。

- `IRM = 0`：指定一个具体的 CPU。
- `IRM = 1`：由 GIC 从符合条件的 CPU 中选择一个，前提是硬件支持该模式。

**所以，共享中断意味着可以路由给不同核心处理，并不意味着所有核心同时响应**




## riscv-实际中断触发后-处理流程
```
Hart 接受中断
       │
       ▼
handle_exception
       │
       ├── 保存通用寄存器
       ├── 保存 CSR 状态
       ├── 判断 interrupt / exception
       │
       ▼
do_irq()
       │
       ▼
riscv_intc_irq()
       │
       ├── 获取 Cause Code = 9
       │
       ▼
generic_handle_domain_irq(intc_domain, 9)
       │
       ▼
plic_handle_irq()
       │
       ├── 读取 PLIC Claim 寄存器
       ├── 得到 Source ID = 10
       │
       ▼
generic_handle_domain_irq(plic_domain, 10)
       │
       ▼
找到 Linux 对应的中断描述符
       │
       ▼
UART 驱动注册的中断处理函数
       │
       ▼
PLIC Complete
       │
       ▼
恢复现场，sret
```

### arm架构下的IVT

IVT，中断向量表，也就是进入Trap过程，保存好寄存器状态后，跳转的地方

**下面看一下ARMv7-A 的异常向量表**
![[Pasted image 20261222202042.png|381]]

> 可以看到这个IVT，**用来处理各种异常情况的，不单单只针对各种中断情况。**

可以看到，<mark style="background:#fff88f">我们trap过程中，通过CSR（mcause, scause）判断陷入异常的原因，发现时IRQ，则跳转到IVT的IRQ字段处理方法</mark>


### GIC如何通知hart响应

```
UART0产生中断 （硬件过程）
       │
       ▼
GIC Distributor （硬件过程，配置启动的时候配置好的）
       │
       ├── 中断是否使能 
       ├── 优先级是否满足
       ├── 目标CPU是谁
       │
       ▼
GIC CPU Interface （硬件逻辑）
       │
       ▼
向 CPU 发出 IRQ 信号（硬件过程，修改CSR，打断hart的指令流）
       │
       ▼
CPU 判断 CPSR.I 等中断屏蔽条件 （软件过程，trap处理）
       │
       ▼
CPU 接受 IRQ
```

在正常 ARMv7-A IRQ 异常处理模型下，CPU 硬件会执行：

- 将原来的 CPSR 保存到 `SPSR_irq`。
- 将异常返回所需的地址保存到 `LR_irq`。
- 切换到 IRQ 模式。
- 屏蔽普通 IRQ。
- 跳转到 IRQ 异常向量入口。

```
PC = Vector Base + 0x18
```

然后由 Linux 的异常入口汇编进一步保存现场。

同样，GIC 通过硬件信号通知 CPU，CPU 自己完成异常状态切换。

### hart如何得知哪个具体的外设产生的中断

GIC 的 CPU Interface 中存在一个寄存器：

```
GICC_IAR
Interrupt Acknowledge Register
```

CPU 进入中断之后，软件读取这个寄存器来获取中断 ID。

> **所以是一级一级的往下MMIO查寄存器得到的**

![[Pasted image 20261222202507.png|560]]

#### 设备树的中断编号和芯片手册不一致

原因是设备树的中断编号写的是**偏移**，而不是编号

现在来看讲义中的 GPIO5。

```
gpio5: gpio@20ac000 {
    compatible = "fsl,imx6ul-gpio", "fsl,imx35-gpio";

    reg = <0x20ac000 0x4000>;

    interrupts = <GIC_SPI 74 IRQ_TYPE_LEVEL_HIGH>,         //SPI 共享外部中断里面的第74个
                 <GIC_SPI 75 IRQ_TYPE_LEVEL_HIGH>;

    gpio-controller;
    #gpio-cells = <2>;

    interrupt-controller;
    #interrupt-cells = <2>;
};
```

为什么这里写的是 74、75？

而芯片手册中的中断 ID 却是 106、107？

回忆刚才 GIC 的编号分配。

```
  0 ──────────────┐
                  │ SGI
 15 ──────────────┘

 16 ──────────────┐
                  │ PPI
 31 ──────────────┘

 32 ──────────────┐  SPI 0
                  │
                  │  SPI 1
                  │  SPI 2
                  │
106 ──────────────┤  SPI 74
107 ──────────────┤  SPI 75
                  │
                  │
1019 ─────────────┘
```

ARM GIC 的设备树 Binding 规定，SPI 的第二个参数采用相对于 SPI 起始编号的偏移。

因此：

```
GIC INTID = SPI编号 + 32
```

PPI 则是：

```
GIC INTID = PPI编号 + 16
```

我在你的内核源码中也找到了对应的转换实现。

> 为什么gpio5有32个pin，但是却分配了**两个中断编号**106， 107？
> 原因是一个中断编号仅负责16个pin，所以需要两个中断编号才能刚好覆盖32个pin

所以
**<GIC_SPI 74 IRQ_TYPE_LEVEL_HIGH>,** 
**<GIC的分组 编号偏移 触发方式>**

### IRQ是什么

这个是linux系统软件层面上，对所有的一段中断信号的全局唯一映射

我们假设现在系统中存在多个中断控制器。

```
                      GIC
                       │
          ┌────────────┼────────────┐
          │            │            │
        GPIO1        GPIO2        GPIO5
          │            │            │
       Pin 0          Pin 0        Pin 0
       Pin 1          Pin 1        Pin 1
       Pin 2          Pin 2        Pin 2
```

注意看：

```
GPIO1 的 Pin 1
GPIO2 的 Pin 1
GPIO5 的 Pin 1
```

它们在各自的 GPIO 控制器里面，硬件中断编号都是 1。


#### hwirq 硬件中断号

<mark style="background:#fff88f">gpio5下面管理的32个pin</mark>：0-31 就是hwirq.

<mark style="background:#fff88f">GIC视角下的INTID</mark> : 31-1019 也是hwirq

#### virq，Linux 逻辑中断号 = IRQ

Linux 为系统内管理的 IRQ 分配一套统一的编号。

假设映射关系如下，数字仅用于演示。

|中断控制器|hwirq|Linux IRQ|
|---|--:|--:|
|GIC|106|45|
|GIC|107|46|
|GPIO1|1|129|
|GPIO2|1|161|
|GPIO5|1|257|

这样一来，Linux 就可以在整个系统范围内区分这些中断。这个 Linux IRQ，就是你驱动中经常看到的：
```
request_irq(irq, handler, flags, name, dev_id);
```

第一个参数 `irq`。**它是 Linux 软件管理的逻辑中断号，也经常被称为虚拟中断号 virq。**

#### irq_domain

那后面在驱动中，为每个中断控制器创建实例管理的时候，都会持有一个**irq_domain**，他是一个表，**用来保存hwirq->IRQ的映射关系**



## Linux 使用什么数据结构管理中断

这里就是上面谈到的，设备模型里面，为每个中断你控制器，创建一个实例管理，类似i2c_adapt这种，**到底涉及哪些结构体呢**？

|数据结构|作用|
|---|---|
|`struct irq_domain`|管理硬件中断号和 Linux IRQ 之间的映射|
|`struct irq_desc`|描述一个 Linux IRQ 的完整运行时状态|
|`struct irq_data`|保存 IRQ 对应的硬件信息|
|`struct irq_chip`|中断控制器提供的底层操作方法|
|`struct irqaction`|保存驱动注册的中断处理函数及上下文|

- **irq_desc**
	- **这个就表示一个设备的中断控制器功能的中断输入的一段**
	- 每个中断输入，都对应一个irq_desc实例，表示关于本中断的信息
- **irq_domain**
	- 这个描述这个设备的中断控制器的**中断输入**的hwirq->IRQ的映射关系表
- irq_data
- **irq_chip**
	- 这个就是类似i2c_adapter的algo，用来给上层控制器的驱动调用的接口
	- **比如gpio5的这个接口就是给GIC的中断控制器驱动代码调用的。**
- **irqaction**
	- 这个就是当前这个设备的中断控制器的**中断处理函数**
	- **比如gpio5的这个irqaction就是负责关闭gpio5的中断使能，然后检查状态，然后跳转到按键设备的中断处理函数**




#### irq_desc

这是 Linux 用来管理一个逻辑 IRQ 的核心结构体。

简化如下：

```c
struct irq_desc {

    struct irq_data irq_data;

    irq_flow_handler_t handle_irq;     //中断处理函数，负责处理中断环境本身

    struct irqaction *action;

    unsigned int depth;

    raw_spinlock_t lock;

    /* 其他成员省略 */
};
```

你可以类比之前学习的 `struct device`。

<mark style="background:#fff88f">每个已经分配的 Linux IRQ 都有一个对应的描述符</mark>

```
Linux IRQ 45  ─────► struct irq_desc

Linux IRQ 46  ─────► struct irq_desc

Linux IRQ 257 ─────► struct irq_desc
```

内核可以通过以下 API 获取：

```
struct irq_desc *desc;

desc = irq_to_desc(257);
```

这个描述符记录了：

- 中断对应哪个硬件控制器。
- 硬件中断编号是多少。
- 中断是否处于屏蔽状态。
- 使用什么中断处理流程。
- 哪些驱动注册了中断处理函数。



##### irq_data

```c
struct irq_data {

    unsigned int irq;

    irq_hw_number_t hwirq;

    struct irq_chip *chip;

    struct irq_domain *domain;

    void *chip_data;

    struct irq_data *parent_data;
};
```
假设 GPIO5_PIN1 对应 Linux IRQ 257。

```
irq_data
├── irq       = 257
├── hwirq     = 1
├── domain    = GPIO5 irq_domain
├── chip      = GPIO中断操作方法
└── chip_data = 控制器私有数据
```

这里就把软件 IRQ 和硬件控制器联系起来了


###### irq_domain

每个中断控制器可以建立自己的中断映射域。

```
GIC irq_domain
┌──────────┬───────────┐
│ hwirq    │ Linux IRQ │
├──────────┼───────────┤
│ 106      │ 45        │
│ 107      │ 46        │
└──────────┴───────────┘

GPIO5 irq_domain
┌──────────┬───────────┐
│ hwirq    │ Linux IRQ │
├──────────┼───────────┤
│ 0        │ 256       │
│ 1        │ 257       │
│ 2        │ 258       │
└──────────┴───────────┘
```

###### irq_chip

中断子系统也采用了类似的设计。

```
struct irq_chip {

    const char *name;

    void (*irq_enable)(struct irq_data *data);

    void (*irq_disable)(struct irq_data *data);

    void (*irq_mask)(struct irq_data *data);

    void (*irq_unmask)(struct irq_data *data);

    void (*irq_ack)(struct irq_data *data);

    void (*irq_eoi)(struct irq_data *data);

    int (*irq_set_type)(struct irq_data *data,
                        unsigned int type);
};
```

这些方法由具体的中断控制器驱动提供，具体实现可以只提供所需的回调。

例如：

```
              Linux IRQ Core
                     │
                     ▼
              struct irq_chip
                     │
        ┌────────────┼────────────┐
        │            │            │
        ▼            ▼            ▼
     GIC驱动       PLIC驱动      GPIO驱动
        │            │            │
        ▼            ▼            ▼
     GIC寄存器     PLIC寄存器    GPIO寄存器
```

|方法|作用|
|---|---|
|`irq_mask`|屏蔽中断|
|`irq_unmask`|解除屏蔽|
|`irq_ack`|确认中断|
|`irq_eoi`|通知控制器本次中断处理结束|
|`irq_set_type`|设置边沿、电平等触发方式|

这就是 Linux 对不同中断控制器的统一抽象。

<mark style="background:#fff88f">因为都是统一的行为，所以都指向相同的一个操作fops的结构体实例的映射即可</mark>

##### irqaction
这个结构体才真正和你编写的设备驱动联系起来。

```c
struct irqaction {

    irq_handler_t handler;          //注册的中断回调函数，负责具体业务

    void *dev_id;

    struct irqaction *next;

    unsigned int irq;

    unsigned long flags;

    const char *name;

    irq_handler_t thread_fn;       //线程化中断方法

    /* 其他成员省略 */
};
```

当驱动执行：

```
request_irq(257,
            button_irq_handler,
            IRQF_TRIGGER_RISING,
            "button",
            button);
```

内核就会构造一个对应的 `irqaction`。

```
struct irqaction
├── handler = button_irq_handler
├── dev_id  = button
├── irq     = 257
├── flags   = IRQF_TRIGGER_RISING
├── name    = "button"
└── next    = NULL
```

然后挂载到 IRQ 257 对应的 `irq_desc` 上。


#### 中断处理函数和中断回调函数的区别

|函数指针|谁提供|负责什么|
|---|---|---|
|`desc->handle_irq`|IRQ Core 或中断控制器驱动|管理整个 IRQ 的处理流程|
|`action->handler`|外设驱动开发者|处理具体的外设事件|

例如 Linux 提供了：

```
handle_level_irq();
handle_edge_irq();
handle_fasteoi_irq();
handle_percpu_irq();
```

这些属于中断流程处理函数，会根据控制器的特性完成屏蔽、确认、调用驱动函数、结束中断等工作。

而你自己写的：

```
static irqreturn_t button_irq_handler(int irq, void *dev_id)
{
    /* 按键事件处理 */

    return IRQ_HANDLED;
}
```

属于具体设备的中断处理函数。


## linux中断子系统的启动过程

### 设备树描述中断资源

```
button_interrupt {
    compatible = "button_interrupt";

    pinctrl-names = "default";
    pinctrl-0 = <&pinctrl_button>;

    button_gpio = <&gpio5 1 GPIO_ACTIVE_LOW>;

    interrupt-parent = <&gpio5>;

    interrupts = <1 IRQ_TYPE_EDGE_RISING>;

    status = "okay";
};
```

重点观察：

```
interrupt-parent = <&gpio5>;

interrupts = <1 IRQ_TYPE_EDGE_RISING>;
```

它描述了以下信息：

```
中断控制器    GPIO5
硬件中断号    1
中断触发方式  上升沿
```

为什么这里使用两个参数？

因为 GPIO5 声明了：

```
#interrupt-cells = <2>;
```

具体参数含义由 GPIO5 的中断控制器 Binding 规定。


### GPIO 控制器驱动提前建立 irq_domain（原厂中断控制器驱动probe）

当内核启动后，设备树被识别，然后中断子系统启动后，**原厂的中断控制器驱动开始probe启动**，**先建立好各个设备中断控制器的irq_domain的映射关系**

```
drivers/gpio/gpio-mxc.c:497
```

核心代码如下：

```
irq_base = devm_irq_alloc_descs(
    &pdev->dev,
    -1,
    0,
    32,
    numa_node_id()
);
```

这里申请了 32 个连续的 Linux IRQ 描述符。

然后：

```
port->domain = irq_domain_add_legacy(
    np,
    32,
    irq_base,
    0,
    &irq_domain_simple_ops,
    NULL
);
```

建立 GPIO 控制器的 IRQ Domain。

假设：

```
irq_base = 256;
```

那么在这个具体实现中：

```
GPIO5 hwirq 0  → Linux IRQ 256
GPIO5 hwirq 1  → Linux IRQ 257
GPIO5 hwirq 2  → Linux IRQ 258
...
GPIO5 hwirq 31 → Linux IRQ 287
```

然后调用：

```
mxc_gpio_init_gc(port, irq_base);
```

初始化 GPIO 对应的 `irq_chip` 和中断处理流程。

所以你之前理解的 GPIO 控制器驱动，在这里还多了一项职责。

```
GPIO控制器驱动
    │
    ├── 注册 gpio_chip
    │       └── 提供GPIO输入输出控制
    │
    └── 建立 irq_domain、irq_chip
            └── 提供GPIO中断管理
```

一个硬件控制器可以同时接入多个 Linux 子系统。


### gpio5驱动中如何获取IRQ
讲义中的代码：

```
interrupt_number =
    irq_of_parse_and_map(button_device_node, 0);
```

这里的 `0` 表示获取设备树中第一个中断资源。

内部大致经历：

```
irq_of_parse_and_map()
       │
       ▼
of_irq_parse_one()
       │
       ├── 找到 interrupt-parent = GPIO5
       ├── 获取 hwirq = 1
       ├── 获取上升沿触发方式
       │
       ▼
irq_create_of_mapping()
       │
       ▼
找到 GPIO5 对应的 irq_domain
       │
       ▼
查询或建立 IRQ 映射
       │
       ▼
返回 Linux IRQ 257
```

对应源码：

```
drivers/of/irq.c:39
```

如果你使用之前学过的 platform 驱动框架，一般可以在 `probe()` 中直接使用：

```
int irq;

irq = platform_get_irq(pdev, 0);

if (irq < 0)
    return irq;
```

对于 GPIO 描述符，也可以使用：

```
irq = gpiod_to_irq(gpio_desc);
```

这些方式最终都可以获得供设备驱动使用的 Linux IRQ。

注意 `irq_of_parse_and_map()` 失败返回 0，和 `platform_get_irq()` 的错误处理有所区别。


> 直白的说，就是查irq_domain

### gpio5驱动注册回调函数

```
ret = request_irq(
    irq,
    button_irq_handler,
    IRQF_TRIGGER_RISING,
    "button",
    button
);
```

你 Linux 6.6.164 的实际入口位于：

```
include/linux/interrupt.h:167
```

```
static inline int request_irq(
    unsigned int irq,
    irq_handler_t handler,
    unsigned long flags,
    const char *name,
    void *dev)
{
    return request_threaded_irq(
        irq,
        handler,
        NULL,
        flags,
        name,
        dev
    );
}
```

进一步进入：

```
kernel/irq/manage.c:2158
```

内部主要完成以下操作，下面是简化后的逻辑。

```
struct irq_desc *desc;
struct irqaction *action;

/* 1. 获取中断描述符 */
desc = irq_to_desc(irq);

/* 2. 分配中断处理动作 */
action = kzalloc(sizeof(*action), GFP_KERNEL);

/* 3. 保存驱动提供的信息 */
action->handler = handler;
action->flags = flags;
action->name = name;
action->dev_id = dev_id;

/* 4. 安装中断处理动作 */
retval = __setup_irq(irq, desc, action);
```

在 `__setup_irq()` 中，还会进行：

- 检查中断是否允许申请。
- 检查共享中断是否兼容。
- 设置必要的中断触发方式。
- 将 `irqaction` 加入 `irq_desc`。
- 首次注册时，按配置启动并使能中断。

最终形成：

```
IRQ 257
   │
   ▼
irq_desc
   │
   └── action
         │
         ▼
      irqaction
         ├── handler → button_irq_handler()
         └── dev_id  → button
```

至此，你的中断处理函数就已经注册到 Linux 中断子系统了。

**`request_irq()` 的核心工作，就是把设备驱动提供的处理函数和私有上下文安装到 Linux IRQ 对应的中断描述符中。**

它不会去修改 CPU 的异常向量表。

> **所以，可以看到，所谓的中断子系统，其实就是定义了irq_desc, irqaction这些数据结构，然后让你建立起中断资源的管理系统**

## 按键触发中断的全流程

假设下面的逻辑 IRQ 编号：

```
GIC INTID 106 → Linux IRQ 45

GPIO5_PIN1    → Linux IRQ 257
```
流程如下：

```
               按键产生目标边沿
                       │
                       ▼
                 GPIO5_PIN1
                       │
                       ▼
                GPIO5 硬件控制器
                       │
                       ├── ISR[1] = 1
                       ├── IMR[1] = 1
                       │
                       ▼
                GPIO5 汇总中断
                       │
                       ▼
              GPC / GIC INTID 106
                       │
                       ▼
                GIC CPU Interface
                       │
                       ▼
                 Cortex-A7
                       │
                       ├── 保存异常状态
                       ├── 切换处理器模式
                       │
                       ▼
            PC = Vector Base + 0x18
                       │
═══════════════════════╪═══════════════════════
                       │ Linux 软件开始执行
                       ▼
                  vector_irq
                       │
                       ▼
               __irq_svc / __irq_usr
                       │
                       ▼
              generic_handle_arch_irq()
                       │
                       ▼
                  gic_handle_irq()
                       │
                       ├── 读取 GICC_IAR
                       ├── 获取 INTID = 106
                       │
                       ▼
         generic_handle_domain_irq(GIC, 106) （访问GIC的irq_desc的irq_domain查询source）
                       │
                       ▼
                找到 IRQ 45 的 irq_desc
                       │
                       ▼
               mx3_gpio_irq_handler()
                       │
                       ├── 读取 GPIO_ISR
                       ├── 读取 GPIO_IMR
                       ├── 找到第1位中断
                       │
                       ▼
               mxc_gpio_irq_handler()
                       │
                       ▼
         generic_handle_domain_irq(GPIO5, 1)  （访问GPIO5的irq_desc的irq_domain查询source）
                       │
                       ▼
               找到 IRQ 257 的 irq_desc
                       │
                       ▼
                  handle_level_irq()  （中断处理函数）
                       │
                       ▼
                  handle_irq_event()            
                       │
                       ▼
                action->handler()      
                       │
                       ▼
         button_irq_handler(257, button)   （中断回调函数）
                       │
                       ▼
             完成各级中断确认与结束处理
                       │
                       ▼
                恢复CPU执行现场
```

上图省略了部分中断确认、屏蔽和 EOI 的具体时序，这些操作会分布在各层处理函数的前后。

你会发现，真正进入按键驱动之前，Linux 已经进行了两次关键的中断分发。

```
第一次

GIC INTID 106
      ↓
找到 GPIO5 汇总中断处理函数


第二次

GPIO5 hwirq 1
      ↓
找到按键驱动的中断处理函数
```

这种机制就叫做**级联中断（Cascaded Interrupt）**。

## 对照真实 Linux 源码

### 第一步，GIC 获取硬件中断 ID

```
drivers/irqchip/irq-gic.c:334
```

```
static void gic_handle_irq(struct pt_regs *regs)
{
    /* 省略部分代码 */

    irqstat = readl_relaxed(
        cpu_base + GIC_CPU_INTACK
    );

    irqnr = irqstat & GICC_IAR_INT_ID_MASK;

    generic_handle_domain_irq(
        gic->domain,
        irqnr
    );
}
```

这里获得的就是 GIC INTID。

### 第二步，GPIO 控制器查找具体引脚

```
drivers/gpio/gpio-mxc.c:272
```

核心逻辑：

```
irq_stat = readl(port->base + GPIO_ISR)
         & readl(port->base + GPIO_IMR);

mxc_gpio_irq_handler(port, irq_stat);
```

其中：

```
GPIO_ISR → 中断状态寄存器
GPIO_IMR → 中断屏蔽寄存器
```

假设：

```
GPIO_ISR = 0000 0010
GPIO_IMR = 1111 1111
           ─────────
结果      = 0000 0010
```

就知道引脚 1 产生了有效中断。

继续进入：

```
drivers/gpio/gpio-mxc.c:257
```

```
while (irq_stat != 0) {

    int irqoffset = fls(irq_stat) - 1;

    generic_handle_domain_irq(
        port->domain,
        irqoffset
    );

    irq_stat &= ~(1 << irqoffset);
}
```

这里会遍历当前挂起的多个 GPIO 中断。

### 第三步，Linux 根据 domain 和 hwirq 查找描述符

```
kernel/irq/irqdesc.c:730
```

实际实现非常简洁：

```
int generic_handle_domain_irq(
    struct irq_domain *domain,
    unsigned int hwirq)
{
    return handle_irq_desc(
        irq_resolve_mapping(domain, hwirq)
    );
}
```

核心就是：

```
(domain, hwirq)
       │
       ▼
    irq_desc
       │
       ▼
desc->handle_irq(desc)
```

### 第四步，执行设备驱动提供的中断处理函数

```
kernel/irq/handle.c:158
```

最终可以看到：

```
res = action->handler(
    irq,
    action->dev_id
);
```

对于我们的按键驱动，就相当于：

```
button_irq_handler(257, button);
```

这也解释了为什么 `request_irq()` 最后一个参数要传入设备私有数据。

它和之前学习的：

```
platform_set_drvdata(pdev, data);
```

以及：

```
filp->private_data = data;
```

具有类似的设计思想。

都是为了让后续回调能够找到对应的设备运行时上下文。

## i2c的中断过程举例

你应该还记得之前学习的：

```
drivers/i2c/busses/i2c-imx.c
```

其中的 `i2c_imx_probe()`。

我重新检查了你服务器上的源码。

设备树中：

```
i2c1: i2c@21a0000 {
    compatible = "fsl,imx6ul-i2c",
                 "fsl,imx21-i2c";

    reg = <0x021a0000 0x4000>;

    interrupts = <GIC_SPI 36 IRQ_TYPE_LEVEL_HIGH>;
};
```

这里的 GIC INTID 为：

```
36 + 32 = 68
```

驱动中：

```
drivers/i2c/busses/i2c-imx.c:1508
```

```
irq = platform_get_irq(pdev, 0);
```

接着：

```
drivers/i2c/busses/i2c-imx.c:1567
```

```
ret = request_irq(
    irq,
    i2c_imx_isr,
    IRQF_SHARED,
    pdev->name,
    i2c_imx
);
```

现在你应该完全可以理解这段代码了。

```
struct imx_i2c_struct
┌──────────────────────────────┐
│ base                         │
│ clk                          │
│ queue                        │
│                              │
│ struct i2c_adapter adapter    │
│       │                      │
│       └── algo               │
└──────────────▲───────────────┘
               │
               │ dev_id
               │
         struct irqaction
         ┌──────────────────────┐
         │ handler = i2c_imx_isr│
         │ dev_id               │
         │ flags = IRQF_SHARED  │
         └──────────▲───────────┘
                    │
                  action
                    │
              struct irq_desc
                    ▲
                    │
              Linux IRQ
                    ▲
                    │
             GIC INTID 68
```

那么之前 I2C 通信过程中的等待和唤醒，也就全部联系起来了。

```
I2C外设驱动调用 i2c_transfer()
              │
              ▼
        I2C Core
              │
              ▼
    adapter->algo->master_xfer()
              │
              ▼
        i2c_imx_xfer()
              │
              ▼
      操作I2C控制器寄存器
              │
              ▼
       等待传输事件完成
       wait_event_timeout()
              │
              │          I2C硬件产生中断
              │                 │
              │                 ▼
              │             GIC INTID 68
              │                 │
              │                 ▼
              │            Linux IRQ Core
              │                 │
              │                 ▼
              │            i2c_imx_isr()
              │                 │
              │                 ▼
              │          wake_up(&queue)
              │                 │
              ◄─────────────────┘
              │
              ▼
         继续执行传输
```

这是 i.MX I2C 驱动正常中断等待路径的简化过程。

所以，你之前学到的各个子系统，其实已经开始互相联系起来了。

