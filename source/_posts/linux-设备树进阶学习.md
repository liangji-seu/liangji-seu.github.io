
![[Pasted image 20261202144312.png|620]]

有很多和中断相关的啊，子系统相关的属性名称，以及这个bingding究竟是什么。

这里引入一个非常重要的概念：**Device Tree Binding（设备树绑定规范）**。

DTS 语法只是规定了如何描述节点和属性，<mark style="background:#fff88f">而 Binding 规定了某一类设备</mark>：

- **必须具有哪些属性**。
- 可以**具有哪些可选属性**。
- **每个属性的数据类型和取值范围。**
- **属性中的每一个数字究竟代表什么**。

因此，当你拿到一个陌生设备，不知道设备树该怎么写时，除了阅读驱动源码，还应该查看它对应的 Binding 文档。

> 先建立一个属性的概念，绝大多数
> **资源属性 = <&资源提供者 参数1 参数2 参数3 ...>**





你现在已经掌握了 DTS 的基本语法，以及 Linux 内核如何通过 OF API 获取设备树节点和属性。接下来需要学习的，其实是**设备树如何描述硬件之间的连接关系，以及 Linux 的各个 Framework 如何利用这些信息。**

设备树不仅仅是描述某个设备自身的信息，还需要描述：

- 这个设备的寄存器映射在哪里？
- 这个设备的中断线连接到哪个中断控制器？
- 这个设备的时钟由谁提供？
- 这个设备使用哪个 DMA 控制器？
- 这个设备使用哪些 GPIO 引脚？
- 这个设备由哪个电源控制器供电？

这些硬件之间的依赖关系，正是 Linux 各个驱动 Framework 建立联系的基础。

我们直接按照你提供的 Quard Star 设备树，结合之前学过的 PLIC、CLINT、Hart 本地中断逻辑来理解。

# **一、设备树的属性到底分为哪几类？**

这是你首先需要建立的认识。设备树中的属性并不是全部由设备树规范统一定义的。

|属性类别|典型属性|定义者|
|---|---|---|
|通用标准属性|`compatible`、`reg`、`status`、`phandle`|Devicetree Specification|
|地址空间相关属性|`#address-cells`、`#size-cells`、`ranges`|Devicetree Specification|
|中断相关属性|`interrupts`、`interrupt-parent`、`interrupts-extended`|Devicetree Specification|
|Framework 相关属性|`clocks`、`resets`、`dmas`、`pinctrl-0`|对应子系统的 Binding|
|设备特有属性|`riscv,ndev`、`riscv,isa`、`mmu-type`|对应设备的 Binding|
|自定义属性|自己定义的属性|自己编写的 Binding 和驱动|

这里引入一个非常重要的概念：**Device Tree Binding（设备树绑定规范）**。

DTS 语法只是规定了如何描述节点和属性，而 Binding 规定了某一类设备：

- 必须具有哪些属性。
- 可以具有哪些可选属性。
- 每个属性的数据类型和取值范围。
- 属性中的每一个数字究竟代表什么。
    

因此，当你拿到一个陌生设备，不知道设备树该怎么写时，除了阅读驱动源码，还应该查看它对应的 Binding 文档。

Linux 源码中的位置为：

```
linux/
├── Documentation/
│   └── devicetree/
│       └── bindings/
│           ├── interrupt-controller/
│           ├── serial/
│           ├── clock/
│           ├── reset/
│           ├── gpio/
│           ├── pinctrl/
│           ├── dma/
│           ├── regulator/
│           ├── i2c/
│           ├── spi/
│           ├── riscv/
│           └── ...
├── drivers/
└── arch/
```

你刚才学习的野火 RGB 灯实验，是直接在设备树中描述 LED 所需要的多个寄存器，再由驱动获取并操作这些寄存器。现在我们进一步学习如何通过标准属性描述不同硬件之间的依赖关系。

[野火]嵌入式Linux驱动开发实战指南——基于i.MX6ULL系列 文档

# **二、先还原 Quard Star 的硬件中断拓扑**

设备树中的中断相关属性，本质上就是在描述下面这些硬件连接关系。

外部中断

软件及定时器中断

依据你提供的 DTS 绘制的逻辑拓扑。三个 UART 是否在 QEMU 中实际共享 IRQ 10，还需要核对板卡装配源码。

注意，这里存在两套完全不同的关系。
![[Pasted image 20261202181851.png]]

**第一套：设备树节点的父子关系。**

```
/
├── cpus
│   ├── cpu@0
│   │   └── interrupt-controller
│   ├── cpu@1
│   │   └── interrupt-controller
│   └── ...
└── soc
    ├── uart0@10000000
    ├── uart1@10001000
    ├── uart2@10002000
    ├── plic@c000000
    └── clint@2000000
```

**第二套：硬件中断信号的连接关系。**

```
UART ──► PLIC ──► CPU INTC
                       ▲
CLINT ─────────────────┘
```

UART 和 PLIC 在设备树中是平级节点，但是 UART 的中断需要经过 PLIC。

所以，不能仅仅通过设备树节点的父子关系来描述中断连接，必须额外引入一些属性。

这就是 `interrupt-parent`、`interrupts` 和 `interrupts-extended` 存在的意义。

# **三、phandle：设备树节点之间的引用**

先看你的代码：

```
plic@c000000 {
    phandle = <0x11>;
    ...
};
```

然后 UART 节点中：

```
uart0: uart0@10000000 {
    interrupt-parent = <0x11>;
    ...
};
```

`phandle` <mark style="background:#fff88f">本质上就是设备树中一个节点的唯一数字标识符。</mark>

你完全可以将它理解成 C 语言中引用一个结构体实例的方式，但它并不是真正的内存指针。

例如，<mark style="background:#fff88f">假设 Linux 已经将 DTB 解析成了内存中的 `struct device_node` 实例</mark>：

```
DDR（内核动态分配区域，示意）

┌──────────────────────────────────┐
│ struct device_node 实例          │
│                                  │
│ name    = "plic"                 │
│ phandle = 0x11                   │
│ properties ──────────────────┐   │
└──────────────────────────────│───┘
                               ▼
                    PLIC 的属性链表


┌──────────────────────────────────┐
│ struct device_node 实例          │
│                                  │
│ name = "uart0"                   │
│ properties ──────────────────┐   │
└──────────────────────────────│───┘
                               ▼
                 ┌──────────────────┐
                 │ struct property  │
                 │                  │
                 │ name =           │
                 │ "interrupt-parent"│
                 │ value = 0x11     │
                 └──────────────────┘
```

当内核解析 UART 的中断资源时，就可以通过 `0x11` 找到 PLIC 对应的 `device_node` 实例。

例如，OF 库提供了：

```
struct device_node *of_find_node_by_phandle(phandle handle);
```

不过我们正常手写 DTS 时，一般不需要自己分配这些数字，而是使用 label。

```
plic: interrupt-controller@c000000 {
    ...
};

uart0: serial@10000000 {
    interrupt-parent = <&plic>;
    ...
};
```

在 DTS 编译成 DTB 时，DTC 会将 `&plic` 转换成对应的 phandle 数字。

|概念|示例|含义|
|---|---|---|
|label|`plic:`|源码中用于引用节点的标签|
|节点名|`interrupt-controller@c000000`|节点名称及单元地址|
|phandle|`0x11`|节点的唯一数字标识|
|节点引用|`&plic`|引用对应标签的节点|

你这份设备树采用的是直接填写 phandle 数字的形式，两种形式都可以表达相同的引用关系。

# **四、interrupt-controller 和 #interrupt-cells**

<mark style="background:#fff88f">我们先学习中断控制器作为**资源提供者（Provider）**，需要声明什么属性。</mark>

以 PLIC 为例：

```
plic@c000000 {
    phandle = <0x11>;
    riscv,ndev = <0x35>;
    reg = <0x0 0xc000000 0x0 0x210000>;

    interrupt-controller;
    compatible = "riscv,plic0";

    #interrupt-cells = <0x1>;
    #address-cells = <0x0>;
};
```

## **4.1 interrupt-controller**

```
interrupt-controller;
```

<mark style="background:#fff88f">这是一个布尔属性。</mark>

它没有具体的数值，<mark style="background:#fff88f">属性存在就表示这个节点是一个中断控制器节点</mark>。

它声明的是：**这个设备可以作为其他设备的中断父节点，提供一个中断域。**

但仅仅写上这个属性，并不会自动创建中断控制器硬件，也不会自动建立 Linux 的 `irq_domain` 实例。具体的初始化工作仍然要由对应的中断控制器驱动完成。

## **4.2 #interrupt-cells**

```
#interrupt-cells = <1>;
```

这个属性与之前学习的 `#address-cells` 有类似之处。

- `#address-cells`：描述一个地址需要多少个 32 bit cell。
- `#size-cells`：描述一个大小需要多少个 32 bit cell。
- `#interrupt-cells`：描述一个中断需要多少个 32 bit cell。

在你这个 PLIC 的 Binding 中，一个中断只需要一个整数，也就是 PLIC 的中断源 ID。

```
interrupts = <10>;
```

如果某个设备有三个中断输出，并且都连接到这个 PLIC：

```
interrupts = <10 11 12>;
```

就表示三个中断，而不是一个具有三个参数的中断。

为了让你理解它为什么需要存在，我们做一个对比。

**情况 A：#interrupt-cells =** **<1>**

10

中断 1

11

中断 2

12

中断 3

<mark style="background:#fff88f">每个中断描述占用一个 cell</mark>，共三个中断。

**情况 B：#interrupt-cells =** **<2>**

10

4

中断 1

11

4

中断 2

<mark style="background:#fff88f">假设该控制器规定第一个 cell 表示中断 ID，第二个表示触发方式。</mark>

<mark style="background:#fff88f">具体每个 cell 的含义，由对应的中断控制器 Binding 决定，而不是由 `#interrupt-cells` 决定</mark>。

![[Pasted image 20261202181911.png]]

# **五、interrupt-parent 和 interrupts**

现在来看 UART 这个**资源消费者（Consumer）**。

```
uart0: uart0@10000000 {
    interrupts = <0xa>;
    interrupt-parent = <0x11>;

    clock-frequency = <0x384000>;
    reg = <0x0 0x10000000 0x0 0x100>;
    compatible = "ns16550a";
};
```

两个属性配合起来表达完整的中断连接关系。

| 属性                 | 数值     | 含义                 |
| ------------------ | ------ | ------------------ |
| `interrupt-parent` | `0x11` | 中断连接到哪个控制器         |
| `interrupts`       | `0xa`  | 在该控制器中对应哪个中断源      |
| `#interrupt-cells` | `1`    | 由 PLIC 声明，规定中断描述格式 |

对应的硬件结构就是：
![[Pasted image 20261202181925.png]]

<mark style="background:#fff88f">interrupt-parent 选择 PLIC 实例</mark>，<mark style="background:#d3f8b6">interrupts 选择该实例的中断源。</mark>

这里的 `interrupts = <10>` **不是 Linux 内核分配的 IRQ 编号，也不是 RISC-V 的中断 cause。**

<mark style="background:#fff88f">它是 PLIC 内部的硬件中断源编号（hwirq）</mark>。

<mark style="background:#b1ffff">Linux IRQ Framework 后续会通过 `irq_domain`，将这个硬件中断编号映射成 Linux 内部使用的虚拟 IRQ 编号（virq）。</mark>

<mark style="background:#fff88f">还有一点：`interrupt-parent` 可以从上级节点继承，因此不一定每个设备节点都需要显式声明。</mark>

例如也可以写成：

```
soc {
    interrupt-parent = <&plic>;

    uart0: serial@10000000 {
        interrupts = <10>;
    };

    uart1: serial@10001000 {
        interrupts = <11>;
    };
};
```

<mark style="background:#fff88f">这样 UART0 和 UART1 就可以使用上级节点指定的中断父节点</mark>。

这里的 10、11 只是为了演示语法，并不是对你原始设备树中断分配的修改建议。

# **六、interrupts-extended：一个设备连接多个中断控制器**

这是你这份设备树里面最容易看不懂的属性。

先看 PLIC：

```
plic@c000000 {
    interrupts-extended = <
        0x10 0xb  0x10 0x9
        0xe  0xb  0xe  0x9
        0xc  0xb  0xc  0x9
        0xa  0xb  0xa  0x9
        0x8  0xb  0x8  0x9
        0x6  0xb  0x6  0x9
        0x4  0xb  0x4  0x9
        0x2  0xb  0x2  0x9
    >;

    interrupt-controller;
    #interrupt-cells = <1>;
    ...
};
```

<mark style="background:#d2cbff">为什么 PLIC 自己也是一个中断控制器，却还需要描述自己的中断</mark>？

因为 **PLIC 相对于 UART 是中断资源的提供者，相对于 CPU INTC 又是中断信号的产生者。**

<mark style="background:#40a9ff">一个设备可以同时具有 Provider 和 Consumer 两种身份</mark>。

## **6.1 interrupts-extended 的数据格式**

前面我们学习的：

```
interrupt-parent = <&plic>;
interrupts = <10>;
```

只能统一指定一个中断父节点。

<mark style="background:#fff88f">但 PLIC 需要连接 8 个 Hart，每个 Hart 又有自己的本地中断逻辑，显然不能通过一个 `interrupt-parent` 来描述所有连接</mark>。

于是引入了：

```
interrupts-extended = <
    phandle1 interrupt_specifier1
    phandle2 interrupt_specifier2
    phandle3 interrupt_specifier3
>;
```

其中每一个 `interrupt_specifier` 占用几个 cell，由它所引用的中断控制器的 `#interrupt-cells` 决定。


在你的设备树中，每个 CPU INTC 都是：

```
interrupt-controller {
    #interrupt-cells = <1>;
    interrupt-controller;
    compatible = "riscv,cpu-intc";
    phandle = <0x10>;
};
```

因此，每两个 cell 就能构成一条完整的连接描述。

interrupts-extended 属性内部的数据组织

0x10

0xb

Hart 0 CPU INTC

M 态外部中断

0x10

0x9

Hart 0 CPU INTC

S 态外部中断

0xe

0xb

Hart 1 CPU INTC

M 态外部中断

0xe

0x9

Hart 1 CPU INTC

S 态外部中断

■ phandle

■ 中断描述符

![[Pasted image 20261202181940.png]]
## **6.2 为什么是 0xb 和 0x9？**

这个就需要结合之前学习的 RISC-V 中断机制了。

这里引用的不是 PLIC，而是 `riscv,cpu-intc`，所以中断编号的含义也发生了变化。也就是<mark style="background:#fff88f">中断Cause</mark>

| 十六进制  | 十进制 | RISC-V 本地中断类型                 | 对应 pending 位 |
| ----- | --- | ----------------------------- | ------------ |
| `0x1` | 1   | Supervisor Software Interrupt | SSIP         |
| `0x3` | 3   | Machine Software Interrupt    | MSIP         |
| `0x5` | 5   | Supervisor Timer Interrupt    | STIP         |
| `0x7` | 7   | Machine Timer Interrupt       | MTIP         |
| `0x9` | 9   | Supervisor External Interrupt | SEIP         |
| `0xb` | 11  | Machine External Interrupt    | MEIP         |

也就是说：

```
interrupts-extended = <
    0x10 0xb
    0x10 0x9
>;
```

描述的是：

```
                         Hart 0
                    ┌──────────────────────┐
                    │ CPU INTC             │
                    │ phandle = 0x10       │
┌───────────┐       │                      │
│           │       │ mip CSR              │
│ PLIC      │ M_EXT │                      │
│           ├──────►│ MEIP (bit 11)        │
│           │       │                      │
│           │ S_EXT │                      │
│           ├──────►│ SEIP (bit 9)         │
│           │       │                      │
└───────────┘       └──────────────────────┘
```

这里画的是逻辑信号连接，不代表外部设备能够通过总线直接写入 Hart 的 CSR。

## **6.3 完整解析 PLIC 的 interrupts-extended**

|Hart|CPU INTC phandle|M 态外部中断|S 态外部中断|
|---|---|---|---|
|Hart 0|`0x10`|11|9|
|Hart 1|`0x0e`|11|9|
|Hart 2|`0x0c`|11|9|
|Hart 3|`0x0a`|11|9|
|Hart 4|`0x08`|11|9|
|Hart 5|`0x06`|11|9|
|Hart 6|`0x04`|11|9|
|Hart 7|`0x02`|11|9|

如果将你这段代码改成 label 引用的形式，就非常容易理解了：

```
interrupts-extended = <
    &cpu0_intc 11  &cpu0_intc 9
    &cpu1_intc 11  &cpu1_intc 9
    &cpu2_intc 11  &cpu2_intc 9
    &cpu3_intc 11  &cpu3_intc 9
    &cpu4_intc 11  &cpu4_intc 9
    &cpu5_intc 11  &cpu5_intc 9
    &cpu6_intc 11  &cpu6_intc 9
    &cpu7_intc 11  &cpu7_intc 9
>;
```

当然，前提是你给每个 CPU INTC 节点定义了对应的 label。

这样，整个 PLIC 与 Hart 的硬件连接关系就被描述清楚了。

# **七、CLINT 的 interrupts-extended**

理解了 PLIC，CLINT 就非常简单了。

```
clint@2000000 {
    interrupts-extended = <
        0x10 0x3  0x10 0x7
        0xe  0x3  0xe  0x7
        0xc  0x3  0xc  0x7
        0xa  0x3  0xa  0x7
        0x8  0x3  0x8  0x7
        0x6  0x3  0x6  0x7
        0x4  0x3  0x4  0x7
        0x2  0x3  0x2  0x7
    >;

    reg = <0x0 0x2000000 0x0 0x10000>;
    compatible = "riscv,clint0";
};
```

这里的 `0x3` 和 `0x7` 分别表示：

- Machine Software Interrupt：MSIP。
    
- Machine Timer Interrupt：MTIP。
    

对应 Hart 0 的完整中断硬件拓扑如下：
![[Pasted image 20261202181954.png]]
其余 7 个 Hart 同样具有这四种来自 PLIC、CLINT 的中断连接。

需要注意，虽然设备树描述了 M 态和 S 态的中断连接，但并不意味着 Linux 可以直接操作所有这些中断。

例如通常运行在 S 态的 Linux，需要通过 OpenSBI 提供的服务间接使用 M 态定时器等资源。这就和你前面学习的 OpenSBI 联系起来了。

# **八、其他属性逐个解释**

你提供的设备树中，除了中断相关属性，还有下面这些值得掌握。

## **8.1 riscv,ndev**

```
riscv,ndev = <0x35>;
```

<mark style="background:#fff88f">PLIC 支持的外部中断源数量</mark>为：

0x35=53

也就是有效中断源 ID 为 1～53，ID 0 保留。

这个属性属于<mark style="background:#fff88f"> PLIC 的设备绑定属性</mark>，不是所有设备都有的通用属性。

<mark style="background:#fff88f">驱动可以根据这个值建立对应的中断域，管理 PLIC 的硬件中断源</mark>。

## **8.2 timebase-frequency**

```
cpus {
    timebase-frequency = <0x989680>;
};
```

表示 <mark style="background:#fff88f">RISC-V 系统时间计数器的频率</mark>：

\[ \text{0x989680}=10\,000\,000\ \text{Hz} \]

即 10 MHz。

时间计数器每增加 1，代表经过 100 ns。

注意，这不是 CPU 主频，也不是 Linux 的 `HZ` 或 jiffies 更新频率，更不是一个随意定义的自定义属性，而是 RISC-V CPU 相关 Binding 规定的属性。

## **8.3 clock-frequency**

```
uart0@10000000 {
    clock-frequency = <0x384000>;
};
```

表示 UART 的输入参考时钟频率：

\[ \text{0x384000}=3\,686\,400\ \text{Hz} \]

<mark style="background:#fff88f">UART 驱动需要知道输入时钟频率</mark>，<mark style="background:#fff88f">才能计算波特率对应的分频参数。</mark>

例如，对于典型的 16550 UART：

\[ BaudRate=\frac{ClockFrequency}{16\times Divisor} \]

如果配置波特率为 115200：

\[ Divisor=\frac{3686400}{16\times115200}=2 \]

这里直接提供时钟频率，并没有通过 Clock Framework 引用一个独立的时钟控制器。

## **8.4 ranges**

```
soc {
    #address-cells = <2>;
    #size-cells = <2>;
    compatible = "simple-bus";
    ranges;
};
```

`ranges` 描述<mark style="background:#fff88f">子总线地址空间与父总线地址空间之间的地址转换关系</mark>。

你的 `ranges` 是<mark style="background:#d3f8b6">空属性，表示恒等地址映射</mark>。

```
soc 子总线地址          CPU 物理地址空间

0x10000000  ─────────►  0x10000000
0x10001000  ─────────►  0x10001000
0x0c000000  ─────────►  0x0c000000
0x02000000  ─────────►  0x02000000
```

假设我们另外设计一条总线，地址映射规则如下：

```
bus {
    #address-cells = <1>;
    #size-cells = <1>;

    ranges = <0x00000000
              0x00000000 0x10000000
              0x01000000>;

    uart@1000 {
        reg = <0x1000 0x100>;
    };
};
```

假设其父节点使用两个 address cell，那么地址转换就是：
![[Pasted image 20261202182011.png]]

示意图不按实际地址比例绘制。子总线地址经过 ranges 转换，得到父总线地址。

因此，你以后看到设备的 `reg`，不能总是直接将其理解成 CPU 物理地址，还需要检查上级总线的地址转换规则。

另外，`ranges` 为空和完全没有 `ranges` 属性，在规范中的含义并不相同。

## **8.5 CPU 节点相关属性**

```
cpu0: cpu@0 {
    phandle = <0xf>;
    device_type = "cpu";
    reg = <0x0>;
    status = "okay";
    compatible = "riscv";
    riscv,isa = "rv64imafdcsu";
    mmu-type = "riscv,sv48";
};
```

| 属性            | 含义                                                                   |
| ------------- | -------------------------------------------------------------------- |
| `device_type` | 节点描述的是 CPU                                                           |
| `reg`         | <mark style="background:#d3f8b6">RISC-V Hart ID</mark>，而不是 MMIO 地址   |
| `compatible`  | CPU 的兼容类型                                                            |
| `riscv,isa`   | C<mark style="background:#fff88f">PU 支持的 RISC-V ISA 扩展</mark>，旧式描述格式 |
| `mmu-type`    | <mark style="background:#fff88f">Hart 支持的最高 MMU 地址转换模式</mark>        |
| `status`      | CPU 是否可用                                                             |
| `phandle`     | CPU 节点的唯一引用编号                                                        |

这里你应该特别注意 `reg`。

<mark style="background:#fff88f">`reg` 并不一定表示设备寄存器的物理地址，其具体含义与所在总线及节点的 Binding 有关</mark>。

<mark style="background:#fff88f">CPU 节点中的 `reg` 表示 Hart ID</mark>。


## **8.6 cpu-map**

```
cpu-map {
    cluster0 {
        core0 {
            cpu = <0xf>;
        };
        core1 {
            cpu = <0xd>;
        };
        ...
    };
};
```

用于描述 CPU 拓扑结构。

```
Cluster 0
│
├── Core 0 ──► CPU@0 (phandle = 0xf)
├── Core 1 ──► CPU@1 (phandle = 0xd)
├── Core 2 ──► CPU@2 (phandle = 0xb)
├── Core 3 ──► CPU@3 (phandle = 0x9)
├── Core 4 ──► CPU@4 (phandle = 0x7)
├── Core 5 ──► CPU@5 (phandle = 0x5)
├── Core 6 ──► CPU@6 (phandle = 0x3)
└── Core 7 ──► CPU@7 (phandle = 0x1)
```

CPU 节点描述每个 Hart 自身具备什么能力，而 `cpu-map` 描述这些 CPU 是如何组织起来的。

Linux 可以利用这些拓扑信息辅助建立调度拓扑。

## **8.7 /aliases 和 /chosen 怎么配合使用？**

假设串口节点的标签是 `uart0:`，完整路径是 `/soc/serial@10000000`。在根节点下可以这样写：

```dts
/ {
    aliases {
        serial0 = &uart0;
    };

    chosen {
        stdout-path = "serial0:115200n8";
        bootargs = "root=/dev/mmcblk0p2 rootwait";
    };
};
```

- **`/aliases`** 给节点路径起别名。这里 `uart0` 是 DTS 源码中的标签，`serial0` 是别名。编译后，`/aliases/serial0` 的值是路径字符串 `"/soc/serial@10000000"`。对比前面的 `<&uart0>`，尖括号里的引用会编码成数值 phandle。
- **`/chosen`** 用于向内核传递本次启动的配置。上例中，`stdout-path` 通过 `serial0` 选中串口，`115200n8` 表示波特率 115200、无校验、8 位数据。`bootargs` 指定根文件系统所在分区，并让内核等待设备就绪。U-Boot 可以在启动前更新这些属性。

在开发板上可以直接查看这两个字符串属性：

```sh
tr '\0' '\n' < /proc/device-tree/aliases/serial0
tr '\0' '\n' < /proc/device-tree/chosen/stdout-path
```

# **九、其他 Framework 的设备树属性，其实也是相同的设计模式**

你不需要将每一种 Framework 的设备树属性当成全新的知识来学习。

<mark style="background:#fff88f">它们基本都采用了 **Provider + Consumer** 的设计模式</mark>。

我们虚构一个比 Quard Star 更复杂的 SoC，其中 UART 需要使用<mark style="background:#fff88f">时钟</mark>、<mark style="background:#fff88f">复位</mark>、<mark style="background:#fff88f">DMA</mark>、<mark style="background:#fff88f">引脚复用</mark>等资源。

```
uart0: serial@10000000 {
    compatible = "ns16550a";
    reg = <0x0 0x10000000 0x0 0x100>;

    interrupt-parent = <&plic>;
    interrupts = <10>;

    clocks = <&cru 20>, <&cru 21>;
    clock-names = "baudclk", "apb_pclk";

    resets = <&cru 5>;

    dmas = <&dma0 3>, <&dma0 4>;
    dma-names = "tx", "rx";

    pinctrl-names = "default";
    pinctrl-0 = <&uart0_pins>;

    status = "okay";
};
```

这是用于理解资源引用机制的示意节点，并不是经过具体 UART Binding 校验、可以直接加入 Quard Star 的配置。

UART 节点通过 phandle 引用其他硬件资源提供者。<mark style="background:#fff88f">各参数的具体含义由对应 Provider 的 Binding 规定</mark>。
![[Pasted image 20261202182035.png]]
这些属性存在很明显的对应关系：

|Framework|Provider 属性|Consumer 属性|
|---|---|---|
|IRQ|`#interrupt-cells`|`interrupts-extended`|
|Clock|`#clock-cells`|`clocks`|
|Reset|`#reset-cells`|`resets`|
|DMA|`#dma-cells`|`dmas`|
|GPIO|`#gpio-cells`|`gpios` 或 `xxx-gpios`|
|PWM|`#pwm-cells`|`pwms`|
|PHY|`#phy-cells`|`phys`|
|IOMMU|`#iommu-cells`|`iommus`|
|Power Domain|`#power-domain-cells`|`power-domains`|
|Pinctrl|引脚配置子节点|`pinctrl-0` 等|
|Regulator|电源提供者节点|`xxx-supply`|

<mark style="background:#fff88f">可以看到，绝大多数资源引用都可以抽象为</mark>：

```
资源属性 = <&资源提供者 参数1 参数2 ...>;
```

资源提供者规定参数的数量和含义，资源消费者通过这些参数指定自己需要使用的具体资源。

**这就是设备树描述复杂 SoC 硬件拓扑的核心机制。**

# **十、Linux 驱动如何使用这些属性？**

## **10.1 常用 OF 接口速查**

Linux 用 `struct device_node` 表示一个设备树节点。对于由设备树创建的 platform 设备，进入 `probe()` 后，直接从 `pdev->dev.of_node` 取当前节点即可。

例如，读取前面 UART 节点的第一个时钟名称：

```c
struct device_node *np = pdev->dev.of_node;
const char *name;

if (np && !of_property_read_string_index(np, "clock-names", 0, &name))
    dev_info(&pdev->dev, "clock: %s\n", name);  // baudclk
```

| 想做什么 | 常用 OF 接口 |
| --- | --- |
| 按路径或别名查节点 | `of_find_node_by_path("/chosen")`、`of_find_node_by_path("serial0")` |
| 按 compatible 查节点 | `of_find_compatible_node(NULL, NULL, "ns16550a")` |
| 找父节点、按名字找子节点 | `of_get_parent()`、`of_get_child_by_name()` |
| 读整数、整数数组 | `of_property_read_u32()`、`of_property_read_u32_array()` |
| 读字符串、判断布尔属性是否存在 | `of_property_read_string()`、`of_property_read_bool()` |
| 按 phandle 找节点、解析带参数的引用 | `of_find_node_by_phandle()`、`of_parse_phandle_with_args()` |
| 将 reg 转为资源、直接映射寄存器 | `of_address_to_resource()`、`of_iomap()` |

**节点引用**：直接借用 `pdev->dev.of_node` 时无需额外释放。用 `of_find_node_by_path()` 等函数查到的节点，使用完要调用 `of_node_put(np)`。用 `of_iomap()` 建立的映射则用 `iounmap()` 解除。

## **10.2 通过子系统接口获取资源**

<mark style="background:#fff88f">在实际的 Linux 驱动开发中，通常不需要自己手动解析所有属性</mark>。

因为<mark style="background:#fff88f">各个 Framework 已经封装好了对应的资源获取方法</mark>。

例如一个 UART Platform Driver 的 `probe()`：

```
static int uart_probe(struct platform_device *pdev)
{
    struct device *dev = &pdev->dev;

    void __iomem *base;
    struct clk *clk;
    struct reset_control *rst;
    struct dma_chan *tx_chan;
    int irq;

    // 获取 reg 描述的 MMIO 资源并建立映射
    base = devm_platform_ioremap_resource(pdev, 0);

    // 获取 interrupts 描述的中断资源
    irq = platform_get_irq(pdev, 0);

    // 获取 clocks 描述的时钟资源
    clk = devm_clk_get(dev, "baudclk");

    // 获取 resets 描述的复位资源
    rst = devm_reset_control_get_exclusive(dev, NULL);

    // 获取 dmas 描述的 DMA 通道
    tx_chan = dma_request_chan(dev, "tx");

    // 后续初始化硬件
    // ...

    return 0;
}
```

这只是展示资源获取接口的示意代码，省略了错误检查、资源释放和实际硬件初始化，不能作为完整驱动直接使用。

整个调用关系如下：

**UART Platform Driver**

probe()

IRQ Framework

platform_get_irq()

Clock Framework

devm_clk_get()

DMA Framework

dma_request_chan()

**OF / Firmware Node 解析接口**

解析 phandle、属性值、资源参数

**设备树节点实例**

struct device_node / struct property

![[Pasted image 20261202182051.png]]

各 Framework 解析设备树后，还会查找已经注册的资源提供者实例，并返回对应的内核资源对象或句柄。

例如：

| 获取接口                                 | 返回结果                     |
| ------------------------------------ | ------------------------ |
| `devm_clk_get()`                     | `struct clk *`           |
| `devm_reset_control_get_exclusive()` | `struct reset_control *` |
| `dma_request_chan()`                 | `struct dma_chan *`      |
| `devm_gpiod_get()`                   | `struct gpio_desc *`     |
| `devm_regulator_get()`               | `struct regulator *`     |
| `platform_get_irq()`                 | Linux IRQ 编号             |
| `devm_platform_ioremap_resource()`   | MMIO 虚拟地址                |

所以，<mark style="background:#fff88f">OF 子系统提供的是底层设备树数据解析能力</mark>，而<mark style="background:#fff88f">各个 Framework 在此基础上进一步封装了资源管理能力</mark>。

# **十一、以后拿到陌生设备树，怎么知道属性的含义？**

这是你需要掌握的实际工作方法。

假设你现在看到：

```
compatible = "riscv,plic0";
riscv,ndev = <53>;
```

第一步，在 Linux 源码的 Binding 文档中搜索：

```
grep -R -n '"riscv,plic0"' Documentation/devicetree/bindings/
```

第二步，查找对应驱动：

```
grep -R -n '"riscv,plic0"' drivers/
```

第三步，阅读 Binding 以及驱动的初始化函数，确定属性的格式和实际用途。

第四步，如果有完整的内核设备树构建环境，可以使用：

```
make dt_binding_check

make ARCH=riscv dtbs_check
```

进行 Binding 和设备树的规范校验。

官方参考资料：

- [Devicetree Specification](https://devicetree-specification.readthedocs.io/en/stable/?utm_source=chatgpt.com)
    
- [Linux Device Tree Binding 源码目录](https://github.com/torvalds/linux/tree/master/Documentation/devicetree/bindings?utm_source=chatgpt.com)
    
- [Linux Device Tree 使用模型](https://docs.kernel.org/devicetree/usage-model.html?utm_source=chatgpt.com)
    

不过，设备树规范校验通过，也不代表它一定符合实际硬件连接关系。例如你这份设备树中三个 UART 都使用 PLIC IRQ 10，是否真的如此，必须结合 QEMU 的 `quard_star.c` 装配源码确认。这里我没有对实际 QEMU 装配代码进行核验。

# **十二、你目前设备树的学习进度**

结合你已经完成的学习内容：

DTS 基本语法、节点和属性

reg、compatible、status 等标准属性

OF API 读取节点与属性

phandle 与节点之间的引用

中断拓扑描述机制

Provider / Consumer 资源描述模型

Binding 规范与校验

DTB 如何转换成内核设备节点实例

设备节点如何转化为 platform_device

platform_device 与 platform_driver 如何匹配

根据你自述的学习进度及本次讲解整理，勾选表示已经学习或讲解过，并非经过测试确认掌握。

我建议你不需要继续花大量时间记忆设备树的各种属性了。

接下来最值得深入学习的是下面这条链路：

```
Bootloader 传递 DTB
        │
        ▼
Linux 解析 FDT
        │
        ▼
建立 struct device_node 实例
        │
        ▼
OF Platform Populate
        │
        ▼
建立 struct platform_device 实例
        │
        ▼
注册到 platform_bus_type
        │
        ▼
匹配 struct platform_driver 实例
        │
        ▼
执行 probe()
        │
        ▼
调用各个 Framework 获取硬件资源
        │
        ▼
初始化实际硬件
```

当然，并不是所有设备树节点都会转换成 `platform_device`，例如 CPU 节点、部分早期中断控制器节点，以及 I²C、SPI 总线下的设备，都可能采用其他初始化和设备实例化方式。

**学完这条链路，你就真正把设备树、Linux Driver Model、Platform Bus 和各种驱动 Framework 串联起来了。** 之后再学习 Clock、GPIO、DMA 等子系统，你会发现它们的资源描述与驱动注册机制具有大量共性。