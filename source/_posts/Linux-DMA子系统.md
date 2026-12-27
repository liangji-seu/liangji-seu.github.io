
**DMA（Direct Memory Access，直接内存访问）**


# DMA硬件原理

## 无DMA时

当没有DMA的时候，假设在裸机情况下，cpu想要通过uart控制器，发送1M的buffer的数据，肯定只能一个字节一个字节的发送。

所以CPU的行为如下

```
                 CPU
            ┌────────────┐
            │            │
            │  通用寄存器 │
            │            │
            └─────┬──────┘
                  │
══════════════════╪══════════════════ 系统总线
          │               │
          ▼               ▼
    ┌───────────┐   ┌──────────────┐
    │           │   │ UART控制器    │
    │   DDR     │   │              │
    │           │   │ TX_REG       │
    │ buffer[]  │   │ TX_FIFO      │
    │           │   │ 移位寄存器    │
    └───────────┘   └──────┬───────┘
                           │
                           ▼
                          TX引脚
```


以 RISC-V 汇编为例，简化为：

```
lbu  t0, 0(a0)       # 从内存读取一个字节

sw   t0, 0(a1)       # 写入UART发送寄存器

addi a0, a0, 1       # 源地址递增

addi a2, a2, -1      # 剩余长度递减

bnez a2, loop        # 继续循环
```


<mark style="background:#fff88f">整个数据搬运路径是</mark>：

```
DDR内存
   │
   │ CPU执行Load指令
   ▼
CPU通用寄存器
   │
   │ CPU执行Store指令
   ▼
UART发送寄存器
   │
   ▼
UART发送FIFO
   │
   ▼
UART移位寄存器
   │
   ▼
TX引脚
```

如果需要传输 1MB 数据，<mark style="background:#fff88f">CPU 就需要参与超过 100 万次这样的字节搬运</mark>。

这种方式通常称为：

**PIO（Programmed I/O，程序控制输入输出）。**

> <mark style="background:#d2cbff">此时CPU一直干这种简单的拷贝字节的杂活，其他的过程都被阻塞住了</mark>

```
void uart_send(unsigned char *buf, int len)
{
    for (int i = 0; i < len; i++) {

        /* 等待发送FIFO有空闲位置 */
        while (!uart_tx_ready());

        /* 将数据写入UART发送寄存器 */
        UART_TX_REG = buf[i];
    }
}
```

>此时还是最愚蠢的轮询方式，**CPU既要load总线，查询uart控制器的状态寄存器，也要干store总线，写入一个字节数据**

<mark style="background:#d2cbff">就算使用中断，也仅仅是省掉了load的查询行为，但是store还是要干</mark>

![[Pasted image 20261223151113.png|542]]


## DMA在soc中的位置
SoC 里面有：

```
IOMUXC控制器
GPIO控制器
UART控制器
I2C控制器
SPI控制器
GIC中断控制器
```

现在再增加一个：

```
DMA控制器
```

以 i.MX6ULL 为例，它具有一个叫作 **SDMA（Smart DMA）** 的控制器。


```
sdma: dma-controller@20ec000 {

    compatible = "fsl,imx6ul-sdma",
                 "fsl,imx6q-sdma",
                 "fsl,imx35-sdma";

    reg = <0x020ec000 0x4000>;

    interrupts = <GIC_SPI 2 IRQ_TYPE_LEVEL_HIGH>;

    clocks = <&clks IMX6UL_CLK_IPG>,
             <&clks IMX6UL_CLK_SDMA>;

    clock-names = "ipg", "ahb";

    #dma-cells = <3>;

    fsl,sdma-ram-script-name =
        "imx/sdma/sdma-imx6q.bin";
};
```

|属性|含义|
|---|---|
|`compatible`|匹配 SDMA 控制器驱动|
|`reg`|SDMA 控制器的寄存器地址空间|
|`interrupts`|SDMA 向 CPU 发出的中断|
|`clocks`|SDMA 使用的时钟资源|
|`#dma-cells`|其他设备引用该 DMA 控制器时的参数数量|
|`fsl,sdma-ram-script-name`|SDMA 使用的固件脚本文件|

对应的原厂控制器驱动：

```
drivers/dma/imx-sdma.c
```

其中甚至也有熟悉的：

```
static int sdma_probe(struct platform_device *pdev)
```

这些内容我们会在下一章 DMA Engine 中展开。

## DMA的能力

DMA 控制器与我们之前学习的普通外设相比，有一个非常重要的能力。

**它可以主动发起总线访问。**

先看一个简化的 SoC 硬件结构。

```
       CPU                    DMA Controller
  ┌─────────────┐           ┌──────────────────┐
  │             │           │                  │
  │ Bus Master  │           │    Bus Master    │
  │             │           │                  │
  └──────┬──────┘           └────────┬─────────┘
         │                           │
         ▼                           ▼
══════════════════════════════════════════════════
              AXI / AHB / SoC Interconnect
══════════════════════════════════════════════════
      │             │             │           │
      ▼             ▼             ▼           ▼
┌──────────┐  ┌──────────┐  ┌──────────┐ ┌──────────┐
│   DDR    │  │   UART   │  │   SPI    │ │   I2C    │
│Controller│  │Controller│  │Controller│ │Controller│
└────┬─────┘  └──────────┘  └──────────┘ └──────────┘
     │
     ▼
   DDR内存
```


DMA 控制器本身通常同时拥有两种接口。

```
                        CPU
                         │
                         │ 配置DMA寄存器
                         ▼
          ┌─────────────────────────────┐
          │       DMA Controller        │
          │                             │
          │   Slave Interface           │
          │   ┌─────────────────────┐   │
          │   │ 配置寄存器           │   │
          │   │ 状态寄存器           │   │
          │   └─────────────────────┘   │
          │              │              │
          │              ▼              │
          │        DMA执行逻辑          │
          │              │              │
          │   ┌──────────┴──────────┐   │
          │   │ Master Interface    │   │
          │   └──────────┬──────────┘   │
          └──────────────┼──────────────┘
                         │
                         │ 主动发起总线读写
                         ▼
                    DDR / 外设
```

**CPU 可以访问 DMA 控制器的配置寄存器**。

**DMA 控制器又可以自己去访问 DDR 和其他外设**。

<mark style="background:#fff88f">这是理解 DMA 最核心的硬件基础</mark>


## DMA如何搬运数据

我们自己要设计一个最简单的 DMA 控制器。CPU 至少需要告诉它哪些信息？

我认为至少需要以下几项。

| 配置项                   | 含义               |
| --------------------- | ---------------- |
| Source Address        | 从**哪里读取**数据      |
| Destination Address   | 将数据**写到哪里**      |
| Transfer Length       | 搬运**多少数据**       |
| Source Width          | 每次源端**读取的数据宽度**  |
| Destination Width     | 每次目标端**写入的数据宽度** |
| Source Increment      | **源地址是否递增**      |
| Destination Increment | **目标地址是否递增**     |
| Trigger               | **什么条件下开始**搬运    |
| Interrupt Enable      | 完成后**是否通知 CPU**  |
我们可以设想一个简单的 DMA 控制器包含这些寄存器。

```c
struct dma_registers {

    uint32_t SRC_ADDR;

    uint32_t DST_ADDR;

    uint32_t LENGTH;

    uint32_t CONTROL;

    uint32_t STATUS;

    uint32_t IRQ_ENABLE;

    uint32_t IRQ_STATUS;
};
```

这是用于理解原理的假想硬件模型。实际 i.MX SDMA 是**可编程的 DMA 引擎**，内部还涉及**脚本**、**通道上下文**和**缓冲区描述符**。

### 最简单的 DMA：内存到内存

假设 DDR 中有两块缓冲区。

```
源缓冲区 A

0x80000000    0x11
0x80000001    0x22
0x80000002    0x33
0x80000003    0x44


目标缓冲区 B

0x90000000    0x00
0x90000001    0x00
0x90000002    0x00
0x90000003    0x00
```

我们希望将 A 中的内容复制到 B 中。

CPU 可以执行：

```
memcpy(B, A, 4);
```

也可以使用支持内存拷贝的 DMA 控制器。

假设当前系统中这些地址就是 DMA 可见的总线地址。

```
DMA->SRC_ADDR = 0x80000000;

DMA->DST_ADDR = 0x90000000;

DMA->LENGTH = 4;

DMA->CONTROL = SRC_INCREMENT
             | DST_INCREMENT
             | WIDTH_8BIT;

DMA->IRQ_ENABLE = 1;

DMA->CONTROL |= DMA_START;
```

之后 CPU 就可以去执行其他任务了。

<mark style="background:#fff88f">DMA 控制器内部的硬件逻辑执行的操作</mark>可以理解为：

```
while (length > 0) {

    data = bus_read(src_addr);

    bus_write(dst_addr, data);

    src_addr++;

    dst_addr++;

    length--;
}

generate_interrupt();
```

注意，<mark style="background:#fff88f">以上是模拟硬件行为的伪代码，CPU 无需实际执行这个循环</mark>


<mark style="background:#d2cbff">传输过程：</mark>

|次数|读取地址|数据|写入地址|
|---|---|---|---|
|1|`0x80000000`|`0x11`|`0x90000000`|
|2|`0x80000001`|`0x22`|`0x90000001`|
|3|`0x80000002`|`0x33`|`0x90000002`|
|4|`0x80000003`|`0x44`|`0x90000003`|

硬件数据流：

```
 DDR缓冲区A
      │
      │ DMA发起读事务
      ▼
┌─────────────────┐
│ DMA Controller  │
│                 │
│ 内部数据缓冲    │
└────────┬────────┘
         │
         │ DMA发起写事务
         ▼
    DDR缓冲区B
```

这就是：

```
Memory To Memory

M2M

DMA_MEM_TO_MEM
```

## DMA 的四种传输方向

![[Pasted image 20261223152135.png|595]]

### 内存->外设 （uart举例）



因为是**写入uart的发送缓冲寄存器**，所以<mark style="background:#fff88f">目标地址肯定不是递增的</mark>

假设现在 UART1 控制器的寄存器基地址为：**0x02020000**

那么其发送寄存器地址为：**0x02020040**


假设现在 DDR 中有一段数据：

```
char buffer[] = "HELLO";
```

对应内存：

```
0x80000000    H
0x80000001    E
0x80000002    L
0x80000003    L
0x80000004    O
```

想通过 **DMA** 将这五个字节发送给 UART。


如何配置？

```
DMA->SRC_ADDR = 0x80000000;              //源地址：DDR缓冲区，递增

DMA->DST_ADDR = 0x02020040;              //目标地址：MMIO

DMA->LENGTH = 5;                         //数据长度

DMA->CONTROL = SRC_INCREMENT             //源地址递增
             | DST_FIXED                 //目标地址固定
             | WIDTH_8BIT                //位宽1字节
             | UART_TX_REQUEST;          //触发搬运信号
```

注意：

```
源地址递增
目标地址固定
```
![[Pasted image 20261223152518.png]]

```
DDR
┌───────────┐
│     H     │──┐
│     E     │──┤
│     L     │──┤
│     L     │──┤
│     O     │──┘
└───────────┘
               │
               ▼
        DMA Controller
               │
               │ 始终写入0x02020040
               ▼
       UART发送寄存器
               │
               ▼
        ┌─────────────┐
        │   TX FIFO   │
        │             │
        │ H E L L O   │
        └──────┬──────┘
               │
               ▼
          移位寄存器
               │
               ▼
             TX引脚
```


在你内核的真实 UART 驱动中，可以看到：

```
drivers/tty/serial/imx.c:1416
```

```
slave_config.direction = DMA_MEM_TO_DEV;         //搬运方向

slave_config.dst_addr =
    sport->port.mapbase + URTX0;                 //目标地址

slave_config.dst_addr_width =
    DMA_SLAVE_BUSWIDTH_1_BYTE;                   //搬运位宽

slave_config.dst_maxburst = TXTL_DMA;
```

那<mark style="background:#fdbfff">DMA 怎么知道 UART 可以继续接收数据</mark>

UART理论上每秒只能发送：

```
115200 / 10 = 11520 字节
```

然而 DMA 控制器和系统总线的速度可能达到每秒数百 MB，甚至更高。

如果 DMA 一直向 UART 的发送寄存器写入数据，UART 的 FIFO 很快就会被写满

这就涉及 <mark style="background:#d3f8b6">DMA 非常重要的机制</mark>

#### DMA Request，DMA 请求信号

外设控制器与 DMA 控制器之间，通常存在硬件请求信号或者事件路由。
> 说明是**uart控制器本身硬件就要支持DMA**

```
       DMA控制器                       UART控制器
┌──────────────────┐             ┌──────────────────┐
│                  │             │                  │
│                  │◄────────────┤ TX DMA Request   │
│                  │             │                  │
│                  │◄────────────┤ RX DMA Request   │
│                  │             │                  │
└────────┬─────────┘             └─────────┬────────┘
         │                                 │
         ▼                                 ▼
════════════════ 系统总线 ════════════════════════
                       │
                       ▼
                      DDR
```

当 UART 的 TX FIFO 有足够的空闲空间时，<mark style="background:#fff88f">UART 控制器产生 DMA 请求</mark>。

```
UART TX FIFO 有足够空间
             │
             ▼
UART产生TX DMA Request
             │
             ▼
DMA控制器收到请求
             │
             ▼
从DDR读取一批数据
             │
             ▼
写入UART TX FIFO
             │
             ▼
等待下一次DMA请求
```

<mark style="background:#fff88f">这个过程按照硬件配置自动进行。</mark>CPU 不需要参与每一次 FIFO 填充。

#### DMA Request 和 IRQ 有什么区别？

这个不是中断信号，是UART控制器硬件支持DMA的硬件本身的通知机制，

这两个概念一定要区分开来。

```
                      UART控制器
                ┌───────────────────┐
                │                   │
                │  TX FIFO          │
                │  RX FIFO          │
                │                   │
                └─────┬───────┬─────┘
                      │       │
          IRQ信号      │       │ DMA Request信号
                      │       │
                      ▼       ▼
                   ┌─────┐ ┌─────────────┐
                   │ GIC │ │ DMA控制器    │
                   └──┬──┘ └──────┬──────┘
                      │           │
                      ▼           ▼
                     CPU         DDR
```


![[Pasted image 20261223152949.png]]


#### DMA Request Number 是什么

这个就类似PLIC受理的不同外部中断一样，是硬件线路布局

假设 SoC 内部有多个外设。

```
UART1_TX ───── Request 0 ───┐
UART1_RX ───── Request 1 ───┤
UART2_TX ───── Request 2 ───┤
UART2_RX ───── Request 3 ───┤
SPI1_TX  ───── Request 4 ───┤
SPI1_RX  ───── Request 5 ───┤
I2C1_TX  ───── Request 6 ───┤
I2C1_RX  ───── Request 7 ───┘
                            │
                            ▼
                     DMA Controller
```

这里的编号是教学假设值。

DMA 控制器需要知道，是哪个外设产生了数据搬运请求。

所以硬件会为不同的请求源提供相应的编号或者路由配置。

这个概念和你之前学过的 PLIC Source ID 有一定相似性。

```
中断系统

外设 → Interrupt Source ID → PLIC/GIC → CPU


DMA系统

外设 → DMA Request ID → DMA Controller → 数据搬运
```


### 外设->内存（uart举例）

UART 接收方向正好相反。

假设 DDR 中已经准备好一块接收缓冲区。

```
unsigned char rx_buffer[4096];
```

DMA 配置为：

```
源地址      UART RX寄存器地址
目标地址    DDR接收缓冲区
源地址模式  固定
目标地址模式 递增
传输长度    4096
触发源      UART_RX_REQUEST
```

整个过程：

```
外部串口数据
        │
        ▼
      RX引脚
        │
        ▼
  UART接收移位寄存器
        │
        ▼
     RX FIFO
        │
        ├──────► DMA Request
        │              │
        ▼              ▼
  UART接收寄存器 ◄── DMA控制器
                       │
                       │ 写入DDR
                       ▼
                 rx_buffer[0]
                 rx_buffer[1]
                 rx_buffer[2]
                 rx_buffer[3]
                     ...
```

假设接收到 `HELLO`。

|次数|源地址|数据|目标地址|
|---|---|---|---|
|1|UART_RX_REG|H|`0x80000000`|
|2|UART_RX_REG|E|`0x80000001`|
|3|UART_RX_REG|L|`0x80000002`|
|4|UART_RX_REG|L|`0x80000003`|
|5|UART_RX_REG|O|`0x80000004`|

这里反过来了：

```
外设寄存器地址固定
内存缓冲区地址递增
```

对于 UART 这种连续且长度不确定的数据流，实际驱动还可能使用循环 DMA、周期中断和空闲检测等机制，避免必须收满 4096 字节才能处理。


## DMA Channel

假设整个 SoC 只有一个 DMA 控制器。

但系统中可能<mark style="background:#fff88f">同时存在</mark>：

```
UART1 正在发送
UART2 正在接收
SPI1  正在发送
SPI1  正在接收
音频设备正在播放
```

那么一个 DMA 控制器如何<mark style="background:#fff88f">同时管理</mark>这些数据搬运任务？
> 多传输任务管理

这就引出了：

**DMA Channel，DMA 通道。**

### DMA 控制器内部结构

可以用下面这个简化模型理解。

```
┌──────────────────────────────────────────────────┐
│                 DMA Controller                   │
│                                                  │
│  ┌─────────────────┐   ┌─────────────────┐       │
│  │    Channel 0    │   │    Channel 1    │       │
│  │                 │   │                 │       │
│  │ SRC_ADDR        │   │ SRC_ADDR        │       │
│  │ DST_ADDR        │   │ DST_ADDR        │       │
│  │ LENGTH          │   │ LENGTH          │       │
│  │ REQUEST_ID      │   │ REQUEST_ID      │       │
│  │ CONTROL         │   │ CONTROL         │       │
│  └────────┬────────┘   └────────┬────────┘       │
│           │                     │                │
│  ┌────────┴────────┐   ┌────────┴────────┐       │
│  │    Channel 2    │   │    Channel 3    │       │
│  └────────┬────────┘   └────────┬────────┘       │
│           │                     │                │
│           └──────────┬──────────┘                │
│                      ▼                           │
│                 通道仲裁器                        │
│                      │                           │
│                      ▼                           │
│                  搬运引擎                         │
│                      │                           │
│                      ▼                           │
│               Bus Master Interface               │
└──────────────────────┬───────────────────────────┘
                       │
                       ▼
                    系统总线
```

每个通道可以维护一套独立的数据传输上下文。

例如：

|DMA Channel|使用者|传输方向|
|---|---|---|
|Channel 0|UART1 TX|MEM_TO_DEV|
|Channel 1|UART1 RX|DEV_TO_MEM|
|Channel 2|SPI1 TX|MEM_TO_DEV|
|Channel 3|SPI1 RX|DEV_TO_MEM|
|Channel 4|音频播放|MEM_TO_DEV|

一个 DMA 控制器可以提供多个通道。

<mark style="background:#fff88f">这些通道是否拥有完全独立的物理执行引擎，取决于硬件实现。它们也可能通过内部仲裁，共享一套搬运硬</mark>件。
但是这些对于我们驱动开发者来说，**默认都是硬件即可**


### DMA Channel 和 DMA Request ID 的区别


```
UART1_TX ─── Request ID 10 ───┐
                              │
                              ▼
                         DMA Channel 3
                              │
                              ▼
                          搬运数据
```


一个Request触发，需要占用一个channel

- <mark style="background:#fff88f">Request是用户任务</mark>
- <mark style="background:#fff88f">channel是进程</mark>
![[Pasted image 20261223153536.png]]


### DMA Descriptor

假设现在有三块物理地址不连续的缓冲区。

```
DDR

0x80000000 ──► Buffer A，4096字节

0x90000000 ──► Buffer B，4096字节

0xA0000000 ──► Buffer C，4096字节
```

我们希望依次通过 UART 将这三块数据全部发送出去。

最简单的方法：

```
CPU配置DMA发送A
        │
        ▼
DMA完成，通知CPU
        │
        ▼
CPU配置DMA发送B
        │
        ▼
DMA完成，通知CPU
        │
        ▼
CPU配置DMA发送C
```

这样 CPU 依然需要多次参与配置。

于是部分 DMA 控制器支持：

**DMA Descriptor，DMA 描述符。**

CPU 可以提前准备一段描述传输任务的数据结构。

假设硬件支持链式描述符：

```
struct dma_descriptor {

    uint32_t src_addr;

    uint32_t dst_addr;

    uint32_t length;

    uint32_t control;

    uint32_t next_desc;
};
```

在内存中构造：

```
Descriptor A
┌──────────────────────────┐
│ SRC  = 0x80000000        │
│ DST  = UART_TX_REG       │
│ LEN  = 4096              │
│ NEXT ────────────────────┼──┐
└──────────────────────────┘  │
                              ▼
Descriptor B
┌──────────────────────────┐
│ SRC  = 0x90000000        │
│ DST  = UART_TX_REG       │
│ LEN  = 4096              │
│ NEXT ────────────────────┼──┐
└──────────────────────────┘  │
                              ▼
Descriptor C
┌──────────────────────────┐
│ SRC  = 0xA0000000        │
│ DST  = UART_TX_REG       │
│ LEN  = 4096              │
│ NEXT = NULL              │
└──────────────────────────┘
```

CPU 只需要告诉 DMA 控制器第一个描述符在哪里。

```
DMA->DESC_ADDR = first_descriptor_dma_addr;

DMA->CONTROL |= DMA_START;
```

接下来 DMA 控制器可以：

```
读取Descriptor A
       │
       ▼
搬运Buffer A
       │
       ▼
读取Descriptor B
       │
       ▼
搬运Buffer B
       │
       ▼
读取Descriptor C
       │
       ▼
搬运Buffer C
       │
       ▼
产生完成中断
```

这样 <mark style="background:#fff88f">DMA 甚至可以自己从 DDR 中读取接下来的任务描述</mark>。

具体硬件可能使用链表、描述符数组或者环形队列。

这也是后面我们要学习的 **Scatter-Gather DMA** 的重要硬件基础。

><mark style="background:#fff88f"> DMA这么智能，感觉有点像简易cpu的感觉，能读懂任务描述，自行加载</mark>




### DMA 搬运完成之后，如何通知 CPU

和之前学习的**中断子系统**联系起来

回忆刚才 SDMA 的设备树节点：

```
interrupts = <GIC_SPI 2 IRQ_TYPE_LEVEL_HIGH>;
```

对应的 GIC INTID 为：

```
2 + 32 = 34
```

**SDMA 自己也可以产生中断**。

在你 Linux 6.6.164 的源码中：

```
drivers/dma/imx-sdma.c:2235
```

可以看到 **SDMA 控制器驱动**申请了中断。

```
ret = devm_request_irq(
    &pdev->dev,
    irq,
    sdma_int_handler,
    0,
    /* 省略其他参数 */
);
```

当 DMA 完成传输时，可以通过中断通知 CPU。

```
DMA完成数据搬运
       │
       ▼
设置DMA完成状态
       │
       ▼
产生IRQ
       │
       ▼
GIC
       │
       ▼
CPU进入中断
       │
       ▼
Linux IRQ Core
       │
       ▼
sdma_int_handler()
       │
       ▼
判断哪个DMA Channel完成了传输
       │
       ▼
通知DMA Engine相应任务完成                 （所以Engine软件部分，是用来管理提交的任务状态的）
       │
       ▼
执行相应客户端完成回调
```

另外需要注意一个细节：

**UART TX DMA 搬运完成，不一定意味着最后一个字节已经从 UART 的 TX 引脚发送完毕。**

<mark style="background:#fff88f">此时数据可能仍然位于 UART FIFO 或移位寄存器中。若要确认物理线路发送完成，还需要检查 UART 自身的发送完成状态。</mark>

## 总结 uart DMA发送

UART DMA 发送的整个过程串起来

```
                   CPU
                    │
                    │ ① 准备发送缓冲区
                    ▼
            ┌─────────────────┐
            │       DDR       │
            │                 │
            │ H E L L O ...   │
            └─────────────────┘
                    │
                    │
CPU                 │
 │                  │
 ├── ② 配置UART    │
 │                  │
 ├── ③ 配置DMA     │
 │      源地址      │
 │      目标地址    │
 │      长度        │
 │      请求源      │
 │                  │
 └── ④ 启动DMA     │
                    │
                    ▼
           ┌─────────────────────┐
           │   DMA Controller    │
           │                     │
           │      Channel X      │◄───────────┐
           │                     │            │
           └──────────┬──────────┘            │
                      │                       │
                      │ ⑤ 从DDR读取数据       │
                      │ ⑥ 写入UART寄存器      │
                      ▼                       │
             ┌─────────────────┐              │
             │ UART Controller │              │
             │                 │              │
             │ TX FIFO         ├──────────────┘
             │                 │  DMA Request
             │ Shift Register  │
             └────────┬────────┘
                      │
                      ▼
                   TX引脚


             DMA指定的数据搬运完成
                      │
                      ▼
                ⑦ DMA IRQ
                      │
                      ▼
                     GIC
                      │
                      ▼
                     CPU
                      │
                      ▼
                ⑧ 完成处理
```


## GPU、NPU 和 DMA 是什么关系

前面学习的 UART、SPI 等传统外设，通常可以借助 **SoC 中独立的 DMA 控制器**搬运数据

```
UART ←── DMA Controller ──→ DDR
```

但是 GPU、NPU、网卡、摄像头控制器等复杂硬件，往往**自身就具备主动访问内存的能力**，内部还可能包含专门的数据搬运引擎

```
             CPU
              │
              │ 配置任务
              ▼
      ┌───────────────────────┐
      │          NPU          │
      │                       │
      │  ┌─────────────────┐  │
      │  │   DMA Engine    │  │
      │  └────────┬────────┘  │
      │           │           │
      │  ┌────────▼────────┐  │
      │  │   Local SRAM    │  │
      │  └────────┬────────┘  │
      │           │           │
      │  ┌────────▼────────┐  │
      │  │  计算阵列        │  │
      │  └─────────────────┘  │
      └───────────┬───────────┘
                  │
                  ▼
══════════════ 系统总线 ══════════════
                  │
                  ▼
                 DDR
```


例如 NPU 执行一次计算任务时，可能需要：

```
DDR中的模型权重
       │
       ▼
DMA读取权重到片上SRAM
       │
       ▼
DMA读取输入Tensor
       │
       ▼
计算阵列执行运算
       │
       ▼
DMA将结果写回DDR
       │
       ▼
产生任务完成中断
```

这就是为什么我建议你在深入 GPU、NPU 驱动之前，先深入学习 DMA。

尤其要注意：

**具有 DMA 能力的设备，不一定需要使用 Linux DMA Engine 框架。**

> <mark style="background:#fff88f">因为NPU，GPU内部已经有DMA了，所以根本用不上你host的DMA，自己就能作为主设备，利用自己的DMA来拷贝数据</mark>

**GPU 和 NPU 驱动可以通过自己的硬件机制发起 DMA 访问，同时使用 Linux 的 DMA Mapping、IOMMU、DMA-BUF 等内存管理机制。**

## DMA controller， Engine, Mapping

![[Pasted image 20261223154557.png]]
- DMA Controller
	- 硬件DMA本体
- DMA Engine
	- linux的内核框架，就是一堆数据结构和管理方法
- DMA Mapping
	- **基于DMA硬件建立起来的两个存储空间的映射关系**，类似跨设备页表

> **所以Engine, Mapping是两套linux根据不同需求提供的独立的API**
```
          UART设备驱动
               │
       ┌───────┴─────────┐
       │                 │
       ▼                 ▼
 DMA Engine         DMA Mapping
       │                 │
 申请DMA通道          获取DMA地址
 配置传输任务          处理缓存同步
 提交传输描述符        可能涉及IOMMU
       │                 │
       └────────┬────────┘
                ▼
          DMA Controller
                │
                ▼
           实际搬运数据
```














































































































#



# DMA Engine


上一章我们已经从硬件层面理解了：

- DMA Controller 是一个能够主动发起总线访问的硬件设备。
- DMA Channel 负责管理独立的传输任务。
- DMA Request 由外设产生，通知 DMA 搬运数据。
- DMA Descriptor 描述具体的数据搬运任务。
- DMA 搬运完成后，可以通过中断通知 CPU。

那么现在进入 Linux 内核，我们需要解决的问题就是：

**Linux 如何将这些 DMA 硬件能力抽象出来，提供给 UART、SPI、I2C、音频等外设驱动统一使用？**



## 如果没有 DMA Engine

按照裸机开发的思路，UART 驱动可能需要完成以下工作。

```
static int uart_probe(struct platform_device *pdev)
{
    /* 初始化UART控制器 */
    uart_init();

    /* 初始化DMA控制器 */
    dma_init();

    /* 选择DMA通道 */
    dma_select_channel(3);

    /* 配置DMA请求源 */
    dma_set_request(UART_TX_REQUEST);

    /* 操作DMA寄存器 */
    dma_set_src_addr(...);
    dma_set_dst_addr(...);

    /* 配置DMA完成中断 */
    dma_irq_init();

    return 0;
}
```

那么问题来了。

假设 SPI、I2C、UART、音频控制器都需要 DMA。

```
 UART驱动       SPI驱动       I2C驱动       音频驱动
    │             │             │             │
    │             │             │             │
    └─────────────┴──────┬──────┴─────────────┘
                         │
                         ▼
                  DMA Controller
```

谁来负责：

- DMA 通道的分配与释放？
- 防止两个外设占用同一个 DMA 通道？
- DMA 控制器的初始化？
- DMA 硬件寄存器的访问？
- DMA 完成中断的处理？
- DMA 描述符的构造和管理？
- 不同厂商 DMA 控制器之间的差异？

这就是 DMA Engine 要解决的问题。

> 所以DMA Engine是一个软件逻辑+数据结构，用来统一管理DMA的硬件资源

## Linux DMA Engine 的整体架构

```
┌───────────────────────────────────────────────────┐
│                DMA Clients                        │
│                DMA使用者                           │
│                                                   │
│     UART驱动    SPI驱动    I2C驱动    音频驱动     │
└─────────────────────────┬─────────────────────────┘
                          │
                  DMA Engine API
                          │
        dma_request_chan()
        dmaengine_slave_config()
        dmaengine_prep_slave_sg()
        dmaengine_submit()
        dma_async_issue_pending()
                          │
                          ▼
┌───────────────────────────────────────────────────┐
│                   DMA Engine Core                 │
│                                                   │
│     DMA控制器管理       DMA通道管理                │
│     DMA能力匹配         传输任务接口               │
│                                                   │
│              drivers/dma/dmaengine.c              │
└─────────────────────────┬─────────────────────────┘
                          │
                   struct dma_device
                   各种函数指针
                          │
                          ▼
┌───────────────────────────────────────────────────┐
│                 DMA Providers                     │
│                 DMA控制器驱动                      │
│                                                   │
│   imx-sdma.c    pl330.c    dw/dw.c    其他驱动     │
└─────────────────────────┬─────────────────────────┘
                          │
                          ▼
┌───────────────────────────────────────────────────┐
│                   DMA硬件控制器                    │
│                                                   │
│       NXP SDMA      ARM PL330      DW DMA         │
└───────────────────────────────────────────────────┘
```

这里有三个角色。

|角色|名称|职责|
|---|---|---|
|DMA Provider|DMA 提供者|实现具体 DMA 控制器的驱动|
|DMA Engine Core|DMA 核心层|统一管理控制器、通道及公共接口|
|DMA Client|DMA 使用者|申请 DMA 通道，提交搬运任务|

<mark style="background:#fff88f">这和你之前学习的 I2C 子系统非常相似</mark>。

> **这个和i2c子系统也太像了吧我去**

![[Pasted image 20261224101208.png|548]]

当然，两者也存在一个重要区别。

I2C 控制器通常管理一条总线，总线上挂载多个外设。

```
i2c_adapter
    │
    ├── i2c_client A
    ├── i2c_client B
    └── i2c_client C
```

DMA 控制器则提供多个可以分配的传输通道Channel(<mark style="background:#fff88f">你就可以理解为并行工作的硬件槽位</mark>)。

```
dma_device
    │
    ├── dma_chan 0 ──► UART TX
    ├── dma_chan 1 ──► UART RX
    ├── dma_chan 2 ──► SPI TX
    ├── dma_chan 3 ──► SPI RX
    └── dma_chan 4 ──► 空闲
```

DMA Client 通常本身已经是一个其他子系统中的设备驱动。

比如 UART 驱动，同时又是 DMA 子系统的使用者。

## 核心数据结构

先认识五个重要的数据结构。

它们主要定义在：

```
include/linux/dmaengine.h
```

| 数据结构                             | 描述的对象           | 类比i2c子系统              |
| -------------------------------- | --------------- | --------------------- |
| `struct dma_device`              | 一个 DMA 控制器的通用抽象 | i2c_adapter           |
| `struct dma_chan`                | 一条 DMA 传输通道     | 这个i2c没有，因为i2c不能并行占用总线 |
| `struct dma_slave_config`        | 外设 DMA 传输配置     |                       |
| `struct dma_async_tx_descriptor` | 一次异步 DMA 传输任务   | i2c_msg               |
| `dma_cookie_t`                   | 已提交传输任务的标识      |                       |


先看它们的整体关系。

```
                 struct dma_device
          ┌─────────────────────────────┐
          │                             │
          │ channels                    │
          │ cap_mask                    │
          │ device_config               │
          │ device_prep_slave_sg        │
          │ device_issue_pending        │
          │ device_tx_status            │
          │ ...                         │
          └──────────────┬──────────────┘
                         │
           ┌─────────────┼─────────────┐
           ▼             ▼             ▼
       dma_chan       dma_chan      dma_chan
       Channel 0      Channel 1     Channel 2
           │
           │
           ▼
    dma_slave_config                  （看样子，每个硬件channel有独立的config配置）
           │
           ▼
    DMA传输任务队列
           │
           ├── descriptor A
           ├── descriptor B
           └── descriptor C
```

下面逐个展开。

### dma_device

类比i2c_adapter

源码位置：

```
include/linux/dmaengine.h:854
```

简化后的结构体如下：

```c
struct dma_device {

    /* 控制器拥有的DMA通道链表 */
    struct list_head channels;

    /* 加入DMA Core全局链表 */
    struct list_head global_node;

    /* 对应的Linux设备 */
    struct device *dev;                                 //（所以dma_device也是dma的pdev的子设备）

    /* 支持的DMA能力 */
    dma_cap_mask_t cap_mask;
    
													   // 下面应该就类似i2c_adapter的algo了

    /* 通道资源管理 */
    int (*device_alloc_chan_resources)(
        struct dma_chan *chan);

    void (*device_free_chan_resources)(
        struct dma_chan *chan);

    /* 配置DMA通道 */
    int (*device_config)(
        struct dma_chan *chan,
        struct dma_slave_config *config);

    /* 准备内存到内存的传输 */
    struct dma_async_tx_descriptor *
    (*device_prep_dma_memcpy)(...);

    /* 准备外设DMA传输 */
    struct dma_async_tx_descriptor *
    (*device_prep_slave_sg)(...);

    /* 准备循环DMA传输 */
    struct dma_async_tx_descriptor *
    (*device_prep_dma_cyclic)(...);

    /* 启动待执行任务 */
    void (*device_issue_pending)(
        struct dma_chan *chan);

    /* 查询传输状态 */
    enum dma_status (*device_tx_status)(...);

    /* 终止传输 */
    int (*device_terminate_all)(
        struct dma_chan *chan);
};
```

你可以发现，它既描述了 DMA 控制器，又包含了**控制器提供的操作方法**。


之前 I2C 子系统使用：

```c
adapter->algo->master_xfer();
```

DMA 子系统使用：

```c
chan->device->device_config();

chan->device->device_prep_slave_sg();

chan->device->device_issue_pending();
```

这就是通用框架调用原厂 DMA 控制器驱动的关键。

> **这些是要在dma的pdev的原厂驱动中提供实现的**





### dma_chan

这个就是针对具体的一个channel的硬件功能的抽象实例

> 我觉得就可以把dma想象成内部的**子dma = channel**

源码位置：

```
include/linux/dmaengine.h:328
```

简化后的结构：

```c
struct dma_chan {

    struct dma_device *device;

    dma_cookie_t cookie;

    dma_cookie_t completed_cookie;

    int chan_id;

    struct list_head device_node;

    int client_count;

    void *private;

    /* 其他成员 */
};
```

| 成员                 | 含义                     |
| ------------------ | ---------------------- |
| `device`           | **所属 DMA 控制器**         |
| `chan_id`          | DMA Engine 管理的**通道编号** |
| `cookie`           | 最近分配的任务标识              |
| `completed_cookie` | 已完成任务的标识               |
| `device_node`      | 挂入控制器通道链表              |
| `client_count`     | 通道使用计数                 |
| `private`          | 控制器相关私有信息              |

例如 UART 驱动中：

```c
struct imx_port {

    struct uart_port port;

    struct dma_chan *dma_chan_rx;      //uart的驱动上下文资源里面，指定好使用的dma通道，后面有任务就往这个通道的队列添加
    struct dma_chan *dma_chan_tx;

    /* ... */
};
```

它直接保存了两条 DMA 通道。

```
struct imx_port
┌─────────────────────────┐
│                         │
│ dma_chan_rx ────────────┼──► DMA Channel A
│                         │
│ dma_chan_tx ────────────┼──► DMA Channel B
│                         │
└─────────────────────────┘
```

分别用于接收和发送。


### dma_slave_config 硬件描述符（外设硬件描述符）

源码位置：

```
include/linux/dmaengine.h:437
```

```c
struct dma_slave_config {

    enum dma_transfer_direction direction;

    dma_addr_t src_addr;

    dma_addr_t dst_addr;

    enum dma_slave_buswidth src_addr_width;

    enum dma_slave_buswidth dst_addr_width;

    u32 src_maxburst;

    u32 dst_maxburst;

    bool device_fc;

    void *peripheral_config;

    size_t peripheral_size;
};
```

这里的 `slave` 指的是 **DMA 传输所服务的外设端**。


![[Pasted image 20261224102534.png|194]]可以看到，是一个硬件channel通道实例，一个config实例

联系上一章的 DMA 硬件原理。

<mark style="background:#d2cbff">假设现在进行 UART 发送</mark>。

```
DDR ──────► DMA ──────► UART TX FIFO
```

那么配置如下：

```c
struct dma_slave_config config = {};

config.direction = DMA_MEM_TO_DEV;             //方向：内存->外设

config.dst_addr = UART_TX_REG_ADDR;            //目标地址

config.dst_addr_width = DMA_SLAVE_BUSWIDTH_1_BYTE;   //目标写入位宽

config.dst_maxburst = 8;                         
```

这些字段已经非常直观了。

| 配置项              | 含义                    |
| ---------------- | --------------------- |
| `direction`      | 内存向外设传输               |
| `dst_addr`       | UART 发送寄存器的总线地址       |
| `dst_addr_width` | 外设端传输宽度为 1 字节         |
| `dst_maxburst`   | 最大突发传输长度为 8 个该宽度的数据单元 |
**既然是内存到外设的传输，为什么没有配置源内存地址和传输长度？**


因为 Linux 将两部分信息拆开管理了。（<mark style="background:#fff88f">就是用两个结构体定义，分开来单独描述固定和不固定的地址信息</mark>）

```
相对固定的外设配置
        │
        ▼
struct dma_slave_config
    ├── UART寄存器地址
    ├── 寄存器访问宽度
    └── burst参数


每一次变化的传输任务
        │
        ▼
struct dma_async_tx_descriptor
    ├── 对应的内存缓冲区
    ├── 对应的传输长度
    └── 完成回调
```

外设寄存器地址通常不会变化，而每次发送的数据缓冲区和长度都可能不同。

另外，在 Linux 6.6 的接口中，`dma_slave_config.direction` 已标记为弃用，准备具体传输描述符时也会传入方向。实际 i.MX UART 驱动仍保留了这个字段的赋值。

> 就是**固定部分，和硬件绑定，用config实例描述，**
> **不固定部分，是和软件业务相关的，应该属于异步任务，由另一个desc来描述**

### dma_async_tx_descriptor 软件描述符

源码位置：

```
include/linux/dmaengine.h:602
```

简化如下：

```c
struct dma_async_tx_descriptor {

    dma_cookie_t cookie;

    enum dma_ctrl_flags flags;

    dma_addr_t phys;

    struct dma_chan *chan;

    dma_cookie_t (*tx_submit)(
        struct dma_async_tx_descriptor *tx);

    dma_async_tx_callback callback;

    void *callback_param;

    /* 其他成员 */
};
```

这个结构体代表一次**异步 DMA 传输任务的通用接口**

> 注意，这里是**软件描述符**，所以里面描述的是这次**传输完了之后，他的回调处理**和状态等信息
> ![[Pasted image 20261224104434.png]]

> <mark style="background:#40a9ff">所以我的理解是，DMA Engine Core只负责构建config这个目标地址信息，以及一个`dma_async_tx_descriptor` 的软件描述符，描述这次异步任务的状态，回调等，然后跳转到DMA的原厂驱动，这个里面构建具体的硬件描述符，来具体描述这次的源地址</mark>
> ![[Pasted image 20261224200751.png|430]]


![[Pasted image 20261224201100.png|417]]





## 数据结构关系详解




![[Pasted image 20261224205051.png]]



<mark style="background:#fff88f">硬件关系</mark>其实就是：
- 一个DMA控制器
	- channel
	- channel
	- channel
	- ....

所以<mark style="background:#fff88f">对应的关系</mark>原本应该是：
- dma_device
	- dma_chan
	- dma_chan
	- dma_chan

可是呢，我们驱动系统，肯定不能光光描述硬件资源，对不对，**dma_device, dma_chan其实都表征着硬件资源**，还有对应的软件资源，比如：

**channel**
除了硬件资源：
	一般是链表节点，用来管理
还有软件资源：
	通道编号
	dma_slave_config的外设硬件描述符
	sdma_desc 的任务描述符


所以，dma Engine Core子系统，在外面设计包装了一层

- struct **sdma_engine** :   <mark style="background:#d4b106">DMA驱动运行时资源</mark>
	- struct device * dev                            (<mark style="background:#fff88f">指向DMA的pdev</mark>)
	- <mark style="background:#b1ffff">**struct sdma_channel** channel[32]</mark> （<mark style="background:#fff88f">通道节点的完整描述</mark>）
		- **struct virt_dma_chan** vc                          (<mark style="background:#d3f8b6">硬件信息：通道节点的硬件资源)</mark>
			- struct **dma_chan** chan                             （<mark style="background:#d2cbff">通道的设备抽象实例 = i2c_adapter = 通道适配器</mark>）
				- struct **dma_device** * device                               (<mark style="background:#fdbfff">重新指向这个完整的DMA控制器的适配器</mark>) <mark style="background:#ff4d4f">chan->dma</mark>
				- int chan_id
				- dma_cookie_t cookie (标志位)
				- 通道使用计数
				- void* private                                                       (<mark style="background:#fdbfff">私有数据</mark>)
			- struct **tasklet_struct** task                        （<mark style="background:#d2cbff">中断的tasklet</mark>）
			- spinlock_t
			- (各种链表的链表节点)
		- struct **sdma_desc** * desc                        （<mark style="background:#d3f8b6">通道的软件任务链表</mark>）
		- struct **sdma_engine** * sdma                   （<mark style="background:#d3f8b6">闭环父指针->sdma_engine</mark>）
		- int channel                                              （<mark style="background:#d3f8b6">软件信息：软件通道编号</mark>）
		- struct **dma_slave_config** slave_config   （<mark style="background:#d3f8b6">软件信息：外设地址硬件描述符，指定方向</mark>）
		- ......
	- <mark style="background:#b1ffff">**struct dma_device** dma_device</mark>       (<mark style="background:#fff88f">DMA的适配器实例 = i2c_adapter</mark>)
		- struct list_head channels  (<mark style="background:#ff4d4f">dma_device ->所有channel的链表索引)</mark>
		- struct list_head global_node
		- struct device * dev
		- algo各种方法
	- iomem （MMIO资源）
	- ......
- 

> 所以，<mark style="background:#fff88f">struct dma_device</mark>, <mark style="background:#fff88f">struct dma_chan</mark>, 就是**硬件最本质的节点，只记录一些硬件本身的状态，以及他们的关系网络**，所以我们后面注册到Engine Core，以及绑定到使用DMA的外设驱动的运行时资源的时候，都是使用的这两个节点信息


**这个时候，再回过头去理解一下GPT的这几句话**

![[Pasted image 20261224212044.png|464]]

![[Pasted image 20261224212228.png|405]]
> 可以看到，**sdma就是struct sdma_engine，他是驱动运行时资源，所以是绑定到pdev上面**
> **sdma->dma_device是DMA适配器实例，所以被注册到DMA Engine Core**



## 注册到DMA Engine Core

搞懂了上面的数据结构的组成关系后，我们就可以理解，如何在DMA控制器的原厂驱动的probe里面，去构建驱动运行时资源，如何初始化这些节点了

**然后我们就是要把这个DMA适配器实例：dma_device，给注册到Engine Core里面去**

> 内部很简单，肯定就是用一个全局的链表去管理这些实例





最后执行：

```c
platform_set_drvdata(pdev, sdma);

ret = dma_async_device_register(&sdma->dma_device);
```

源码位置：

```
drivers/dma/dmaengine.c:1174
```

DMA Engine Core 内部有一个全局链表：

```
static LIST_HEAD(dma_device_list);
```

注册过程中检查控制器能力、注册通道设备等，最终执行：

```c
list_add_tail_rcu(
    &device->global_node,
    &dma_device_list
);
```

形成：

```
            DMA Engine Core
                   │
            dma_device_list
                   │
                   ▼
          SDMA dma_device
             ├── chan0
             ├── chan1
             └── chan2 ...
                   │
                   ▼
          其他DMA dma_device
             ├── chan0
             └── chan1 ...
```


## 注册OF框架

![[Pasted image 20261225134128.png|477]]

上面我们构建了这么复杂的DMA适配器节点-DMA channel节点的网络关系（初始化行为），然后我们把他注册到Core层里面，用来对上提供统一的接口的底层实现实例。

但是同时呢，我们还需要注册一个OF框架层面的东西，来把DMA的设备树节点，和这个适配器实例挂上钩，这样Core层也能直接直到是哪个设备树节点了，**后面其他外设节点里面引用这个sdma的节点并提供参数的时候，就知道对应的Core层里面的适配器节点是哪个了**

![[Pasted image 20261225133941.png]]

### 1. Core 层注册：提供资源与操作能力

将原厂驱动构造好的通用资源实例注册到对应子系统。

```
原厂驱动运行时上下文
        │
        ├── dma_device
        ├── gpio_chip
        └── irq_domain
               │
               ▼
          对应的Core层
```

负责资源管理、统一操作接口和具体硬件回调。

### 2. OF 层关联：提供资源查找与参数解析能力

建立以下三者之间的联系：

```
设备树节点 np
       │
       ├── 资源参数解析函数 xlate
       │
       └── 控制器运行时上下文
```

使其他设备可以通过设备树中的 `phandle + 参数` 找到资源提供者，并申请具体资源。

> <mark style="background:#fff88f">我们的设备树里面，经常看见其他节点里面，引用控制器节点，然后提供参数，这就是这边的这个引用机制的实现</mark>

![[Pasted image 20261225133959.png]]

所以，你可以将这两种职责总结为：

- **Core 层解决资源如何管理、如何使用的问题。**
- **OF 层解决资源在哪里、如何找到、参数如何解释的问题。**

这就是 Linux 中非常典型的 **Provider（资源提供者）与 Consumer（资源消费者）模型**。


---




## DMA Client 如何申请 DMA 通道、

### uart1设备树节点

我们下面拿uart1外设举例，先看他的设备树

```
uart1: serial@2020000 {

    compatible = "fsl,imx6q-uart",
                 "fsl,imx21-uart";

    reg = <0x02020000 0x4000>;

    interrupts = <0 26 IRQ_TYPE_LEVEL_HIGH>;

    dmas = <&sdma 25 4 0>,
           <&sdma 26 4 0>;

    dma-names = "rx", "tx";

    status = "disabled";
};
```

重点关注：

```
dmas = <&sdma 25 4 0>,
       <&sdma 26 4 0>;

dma-names = "rx", "tx";
```

可以看到，使用我们的sdma设备节点，
- 25/26
	- **Request ID （这个是dma硬件定义好的，类似GIC的INTID）**
- 4
	- **外设类型，MCU domain UART**
	- 这个是在DMA的驱动里面被解析的，**用来定义dma访问uart的硬件总线路径类型**
	- [[Linux-分层总线架构]]
- 0
	- **优先级**，0max

所以整个配置表示：

```
UART1
  │
  ├── rx
  │    ├── DMA控制器：SDMA
  │    ├── Request ID：25
  │    ├── 外设类型：UART
  │    └── 优先级：High
  │
  └── tx
       ├── DMA控制器：SDMA
       ├── Request ID：26
       ├── 外设类型：UART
       └── 优先级：High
```

**这里的 25 和 26 都是 DMA 请求源编号(硬件接线引脚)，实际使用哪个空闲 DMA Channel，要等驱动申请时再确定。**
![[Pasted image 20261225140708.png|344]]





### uart1驱动
#### 申请channel资源

接下来肯定需要通过DMA Engine Core来申请channel的硬件资源，这边肯定就需要通过OF框架，确定使用的DMA适配器实例节点，然后申请占用他的channel


实际的 i.MX UART 驱动中：

```
drivers/tty/serial/imx.c:1375
```

```
static int imx_uart_dma_init(struct imx_port *sport)
```

内部调用：

```c
sport->dma_chan_rx =
    dma_request_slave_channel(dev, "rx");   //这个就是DMA Engine Core提供的通用申请资源的接口

sport->dma_chan_tx =
    dma_request_slave_channel(dev, "tx");
```

这里的 `"rx"`、`"tx"` 就对应设备树中的：

```
dma-names = "rx", "tx";
```

注意，实际 i.MX UART 驱动在 `imx_uart_startup()` 中尝试初始化 DMA，并且会跳过作为串口控制台使用的端口。

<mark style="background:#fff88f">在我们自己编写新驱动时，可以直接使用目前推荐的接口</mark>：

```c
struct dma_chan *chan;

chan = dma_request_chan(dev, "tx");

if (IS_ERR(chan))
    return PTR_ERR(chan);
```

旧接口 `dma_request_slave_channel()` 内部也调用了 `dma_request_chan()`，只是将错误指针转换成了 `NULL`。


##### dma_request_chan() 找到对应控制器

源码：

```
drivers/dma/dmaengine.c:819
```

设备树路径大致如下：

```
dma_request_chan(dev, "tx")
          │
          ▼
of_dma_request_slave_channel()                         (通过OF查找节点，找到DMA Engine Core里面注册的适配器实例)
          │
          ├── 查询dma-names
          │
          │   "rx", "tx"
          │          ↑
          │       index = 1
          │
          ├── 解析dmas[1]
          │
          │   <&sdma 26 4 0>
          │
          ├── 找到&sdma对应的控制器
          │
          ▼
ofdma->of_dma_xlate()                                  （调用原厂驱动注册的解析引用申请资源回调方法）
          │
          ▼
sdma_xlate()
          │
          ▼
__dma_request_channel()                                 （执行具体的申请channel资源行为）
          │
          ├── 查找匹配的DMA控制器
          ├── 查找可用DMA通道
          ├── 执行控制器过滤函数
          ├── 分配通道相关资源
          │
          ▼
返回 struct dma_chan *
```

其中，**原厂驱动提供的解析函数**：

```
drivers/dma/imx-sdma.c:2160
```

```c
static struct dma_chan *sdma_xlate(
    struct of_phandle_args *dma_spec,
    struct of_dma *ofdma)
{
    struct sdma_engine *sdma = ofdma->of_dma_data;

    dma_cap_mask_t mask =
        sdma->dma_device.cap_mask;

    struct imx_dma_data data;

    if (dma_spec->args_count != 3)
        return NULL;

    data.dma_request = dma_spec->args[0];

    data.peripheral_type = dma_spec->args[1];

    data.priority = dma_spec->args[2];

    data.dma_request2 = 0;

    return __dma_request_channel(
        &mask,
        sdma_filter_fn,
        &data,
        ofdma->of_node
    );
}
```

你看，设备树中的三个参数最终就是在这里被解析的。

<mark style="background:#fff88f">假设 DMA Engine 最终分配到了 SDMA 硬件通道 3。</mark>

那么此时形成的关系是：

```
struct imx_port
┌─────────────────────────────┐
│                             │
│ dma_chan_tx ────────────────┼─────┐
│                             │     │
└─────────────────────────────┘     │
                                    ▼
                      struct sdma_channel
                    ┌───────────────────────┐
                    │                       │
                    │ vc.chan               │
                    │    └── device ────────┼──► SDMA dma_device
                    │                       │
                    │ channel = 3           │ （分配的channel硬件资源ID）
                    │ event_id0 = 26        │  (Request ID, 硬件定义)
                    │ peripheral_type = 4   │ （走的总线通路编号）
                    │                       │
                    └───────────────────────┘
```

#### 配置channel的config外设信息

申请到通道之后，就需要告诉 DMA 控制器如何与 UART 进行数据交互。

实际内核源码：

```
drivers/tty/serial/imx.c:1416
```

下面就要开始构建**外设地址的硬件描述符 config**
```c
slave_config.direction = DMA_MEM_TO_DEV;

slave_config.dst_addr =
    sport->port.mapbase + URTX0;

slave_config.dst_addr_width =
    DMA_SLAVE_BUSWIDTH_1_BYTE;

slave_config.dst_maxburst = TXTL_DMA;

ret = dmaengine_slave_config(
    sport->dma_chan_tx,
    &slave_config
);
```

继续追踪：

```
include/linux/dmaengine.h:947
```

```
static inline int dmaengine_slave_config(
    struct dma_chan *chan,
    struct dma_slave_config *config)
{
    if (chan->device->device_config)
        return chan->device->device_config(
            chan, config
        );

    return -ENOSYS;
}
```

非常熟悉的函数指针调用。

```
dmaengine_slave_config()
         │
         ▼
chan->device->device_config()
         │
         ▼
sdma_config()
```

原厂驱动中的实现：

```
drivers/dma/imx-sdma.c:1797
```

核心代码：

```
struct sdma_channel *sdmac = to_sdma_chan(chan);

memcpy(&sdmac->slave_config,
       dmaengine_cfg,
       sizeof(*dmaengine_cfg));

sdma_event_enable(sdmac, sdmac->event_id0);
```

此时，SDMA 驱动保存了 UART 外设的配置，并使能对应请求源与硬件通道的关联。

> **这边就相当于，把uart驱动里面构造的config实例，给绑定到DMA Engine Core里面维护的channel实例上去了**

现在硬件关系变成：

```
UART TX DMA Request 26
           │
           ▼
    SDMA Hardware Channel 3
           │
           ├── 目标地址：UART TX寄存器
           ├── 传输宽度：1 Byte
           └── burst参数：8
```

但是还没有指定这一次需要发送的数据。

所以此时还没有真正开始搬运。


#### 构建一次 DMA 传输任务

假设现在 UART 需要发送 1024 字节。

```
char *buffer;

buffer = kmalloc(1024, GFP_KERNEL);
```

我们需要将这块内存交给 DMA 控制器。

**这一过程主要分为三个步骤**。

```
内存缓冲区             （uart驱动kmalloc一块ddr内存，）
     │
     ▼
DMA Mapping           （构建一个dma的地址空间和ddr的内存空间的映射，因为dma的地址访问范围有限）
     │
     ▼
获取DMA可访问的地址     
     │
     ▼
构造DMA传输描述符
```

##### 将内存映射给 DMA

简单的单缓冲区示例：此时还是在uart的驱动里面

```c
struct device *dma_dev;
dma_addr_t dma_addr;

dma_dev = dmaengine_get_dma_device(chan);

//返回的是DMA访问的地址空间的地址，比如是0x0100
dma_addr = dma_map_single(
    dma_dev,                    //DMA适配器实例
    buffer,                     //uart驱动kmalloc的一段内核空间，VA是内核虚拟地址
    1024,                       //空间大小
    DMA_TO_DEVICE               //指明方向:内存->外设
);

if (dma_mapping_error(dma_dev, dma_addr))
    return -EIO;
```

暂时记住：

```
buffer      → CPU使用的虚拟地址

dma_addr    → DMA设备使用的地址
```

这里已经涉及下一章的 DMA Mapping，我们先不展开地址转换细节。

![[Pasted image 20261225142531.png|423]]


##### 创建 DMA 传输描述符

此时仍然是在uart驱动里面
```c
struct dma_async_tx_descriptor *desc;

//返回一个任务描述符
desc = dmaengine_prep_slave_single(
    chan,                              //指定dma的一个channel实例
    dma_addr,                          //dma的地址空间地址，其实也是ddr的一个dma缓冲区域
    1024,                              //空间大小
    DMA_MEM_TO_DEV,                    //指明这次任务的方向（内存->外设）
    DMA_PREP_INTERRUPT
);

if (!desc) {
    dma_unmap_single(dma_dev,
                     dma_addr,
                     1024,
                     DMA_TO_DEVICE);

    return -ENOMEM;
}
```

参数分别表示：

| 参数                   | 作用               |
| -------------------- | ---------------- |
| `chan`               | 使用哪条 DMA 通道      |
| `dma_addr`           | 本次的内存 **DMA 地址** |
| `1024`               | 传输长度             |
| `DMA_MEM_TO_DEV`     | 从内存向外设搬运         |
| `DMA_PREP_INTERRUPT` | 请求完成通知           |
Linux 还提供了其他**准备任务描述符的接口**。

| API                             | 用途              |                    |
| ------------------------------- | --------------- | ------------------ |
| `dmaengine_prep_dma_memcpy()`   | 内存->内存复制        |                    |
| `dmaengine_prep_slave_single()` | **单块外设 DMA 传输** | 这就是上面的例子，负责构建任务描述符 |
| `dmaengine_prep_slave_sg()`     | 多段缓冲区传输         |                    |
| `dmaengine_prep_dma_cyclic()`   | 循环 DMA 传输       |                    |

<mark style="background:#fff88f">当然我们实际 i.MX UART 发送驱动使用</mark>的是：

```c
dmaengine_prep_slave_sg();
```

因为 **UART 的发送缓冲区**是**环形缓冲区**，待发送的数据有可能跨越环形缓冲区末尾，需要用两段内存描述。

```
UART环形缓冲区

┌───────────────────────────────┐
│ B B B │               │ A A A │
└───────────────────────────────┘
        ↑               ↑
       head            tail

实际发送顺序：

先发送 A A A
再发送 B B B
```

这就是 Scatter-Gather 在真实驱动里的一个应用


##### 软件描述符如何变成硬件描述符

我们上面构建好了dma_async_tx_descriptor类型的任务描述符

这是 DMA Engine 中非常重要的一层抽象。我们来看看具体是如何实现的

当 UART 驱动调用：

```c
dmaengine_prep_slave_sg(...);
```

其内部实际上**执行DMA适配器实例的algo提供的方法**：

```
chan->device->device_prep_slave_sg(...);
```

然后进入原厂驱动：

```
drivers/dma/imx-sdma.c:1603
```

```
sdma_prep_slave_sg();
```


下面我们来看看DMA的原厂驱动，是如何来让DMA直到执行什么样的任务的

- sdma_desc  （封装一次抽象的完整任务）
	- virt_dma_desc
	- num_bd                           <mark style="background:#fff88f">（任务描述符的个数，因为可能有多段间断内存）</mark>
	- bd_phys                           <mark style="background:#fff88f">(bd指向的任务描述符的DDR的物理地址，因为DMA没有MMU)</mark>
	- 任务相关配置
	- sdma_channel                 （<mark style="background:#fff88f">指向channel的Engine层封装实例</mark>）
	- sdma_buffer_descriptor* bd<mark style="background:#fff88f"> 指向DDR的具体的任务描述符（这块任务描述符内存，会被DDR解析）</mark>

```c
//表示驱动层面的一次完整的任务，里面可能会从多个零散的缓冲区传输，每个零散的缓冲区，对应一条传输任务=任务描述符
struct sdma_desc {

    struct virt_dma_desc vd;                  //任务描述符的软件信息，类似一个句柄

    unsigned int num_bd;

    dma_addr_t bd_phys;                      //给DMA寻址用的物理地址,让DMA找得到任务描述符

    unsigned int buf_tail;
    unsigned int buf_ptail;

    unsigned int period_len;

    unsigned int chn_real_count;
    unsigned int chn_count;

    struct sdma_channel *sdmac;             //channel的Engine层封装实例

    struct sdma_buffer_descriptor *bd;     // CPU的任务描述符的内核虚拟地址，用来修改任务
};





//这个就是我们的MEM的源地址信息，用来填写任务信息
struct sdma_buffer_descriptor {

    struct sdma_mode_count mode;

    u32 buffer_addr;        //MEM的数据区域，

    u32 ext_buffer_addr;              

} __attribute__((packed));

struct sdma_mode_count {
    u32 count   : 16;          //字节数
    u32 status  : 8;
    u32 command : 8;
};
```
> **所谓的抽象的完整的硬件描述符 = sdma_desc = DMA 读取的任务描述符地址 + 各种配置信息 + CPU写入的地址 **
> 
> 所以，sdma_desc，是用来描述一次传输任务的完整任务描述符，**里面可能要支持多种传输任务，比如单词传输，循环传输等** 

| 成员               | 含义                                                 |           |
| ---------------- | -------------------------------------------------- | --------- |
| `vd`             | Linux 虚拟 DMA 框架的任务描述符的软件信息                         | 可以理解成一个句柄 |
| `num_bd`         | 本次任务包含**多少个**硬件缓冲区描述符                              |           |
| `bd_phys`        | **硬件描述符数组的 DMA 地址**                                |           |
| `buf_tail`       | **循环传输中**当前处理的**缓冲区索引**                            |           |
| `buf_ptail`      | **上一次处理**的缓冲区索引                                    |           |
| `period_len`     | 循环 DMA 的每个**周期长度**                                 |           |
| `chn_real_count` | <mark style="background:#fff88f">实际完成的传输字节数</mark> |           |
| `chn_count`      | <mark style="background:#fff88f">计划传输的总字节数</mark>  |           |
| `sdmac`          | 指向本次任务所属的 SDMA 通道                                  |           |
| `bd`             | CPU 用来访问硬件描述符数组的虚拟地址                               |           |
sdma_buffer_descriptor成员如下

| 成员                | 含义                |
| ----------------- | ----------------- |
| `mode.count`      | **本段数据的传输长度**     |
| `mode.status`     | 描述符状态及控制标志        |
| `mode.command`    | 硬件命令或传输相关参数       |
| `buffer_addr`     | **数据缓冲区的 DMA 地址** |
| `ext_buffer_addr` | 扩展地址，例如内存复制时的目标地址 |

**<mark style="background:#fff88f">看一下内存的实际布局，以及DMA硬件是如何读取任务描述符的</mark>**
![[Pasted image 20261225151637.png|265]]![[Pasted image 20261225151736.png|222]]

> <mark style="background:#fff88f">这边就有一个很神奇的地方是</mark>：
> **对，DMA 硬件能够解析这个描述符sdma_buffer_descriptor，而且它的内存布局是预先约定好的，驱动开发者不能随意修改。**
>
   由芯片厂商的 SDMA 硬件及其配套固件脚本规范定义。
> 实际上 i.MX SDMA 内部拥有自己的可编程处理核心，可以执行专门的 DMA 脚本


><mark style="background:#fff88f"> 为什么要加 `__attribute__((packed))`？</mark>
> 它用于避免编译器在结构体成员之间插入额外的对齐填充，使内存布局符合硬件约定。位域顺序和字节序也必须符合目标平台要求。


---


而其中的：
```c
//可以理解成是sdma_desc的一个句柄，用来给其他的上层驱动使用的

//封装了任务描述符 + 任务结果，并让他能够加入链表
struct virt_dma_desc {

    struct dma_async_tx_descriptor tx;     //任务描述符软件句柄，可以被uart驱动持有，用来找到原厂的sdma_desc

    struct dmaengine_result tx_result;

    struct list_head node;
};


//任务描述符，负责管理任务的状态，提交，回调行为
struct dma_async_tx_descriptor {

    dma_cookie_t cookie;
    enum dma_ctrl_flags flags;
    dma_addr_t phys;
    struct dma_chan *chan;                          //channel适配器实例
    dma_cookie_t (*tx_submit)(
        struct dma_async_tx_descriptor *tx);
        
    dma_async_tx_callback callback;

    void *callback_param;

    /* 其他成员 */
};
```

整体关系如下。

```
struct sdma_desc
┌────────────────────────────────────────────┐
│                                            │
│ struct virt_dma_desc vd                    │
│ ┌────────────────────────────────────────┐ │
│ │                                        │ │
│ │ struct dma_async_tx_descriptor tx      │ │
│ │ ┌────────────────────────────────────┐ │ │
│ │ │ cookie                             │ │ │
│ │ │ chan                               │ │ │
│ │ │ tx_submit                          │ │ │
│ │ │ callback                           │ │ │
│ │ │ callback_param                     │ │ │
│ │ └────────────────────────────────────┘ │ │
│ │                                        │ │
│ │ node                                   │ │
│ └────────────────────────────────────────┘ │
│                                            │
│ num_bd                                     │
│ bd_phys ───────────────────────────────────┼──► 描述符的DMA地址
│                                            │
│ bd ────────────────────────────────────────┼──┐
└────────────────────────────────────────────┘  │
                                                ▼
                              SDMA硬件Buffer Descriptor
                              ┌────────────────────────┐
                              │ buffer_addr            │
                              │ mode.count             │
                              │ mode.command           │
                              │ mode.status            │
                              └────────────────────────┘
```

![[Pasted image 20261225150110.png|466]]


实际源码中可以看到：(这里应该是DMA的原厂驱动)

```c

//开始对一个任务的所有用到的缓冲区构建多个任务描述符
for_each_sg(sgl, sg, sg_len, i) {

    struct sdma_buffer_descriptor *bd =
        &desc->bd[i];

    bd->buffer_addr = sg->dma_address;

    count = sg_dma_len(sg);

    bd->mode.count = count;

    /* 设置访问宽度和控制标志 */
    ...
}
```

也就是说，SDMA 驱动根据上层提供的内存信息，**构造出 SDMA 硬件能够理解的 Buffer Descriptor**。

外设寄存器、传输方向等其他信息还会通过 SDMA 通道上下文和相应的脚本配置。

<mark style="background:#fff88f">最后返回出原厂驱动构造的sdma_desc里面的，任务描述符软件部分的dma_async_tx_descriptor，也就是软件句柄，返回给上层</mark>

> **因为上层uart驱动，只需要关注这次传输的状态，结果，回调方法，不需要关心DMA解析的具体的desc的信息和地址**

```c
return vchan_tx_prep(
    &sdmac->vc,
    &desc->vd,
    flags
);
```

返回给 UART 驱动的是最内层的：

```
struct dma_async_tx_descriptor *
```

<mark style="background:#fff88f">UART 驱动根本不需要知道 NXP SDMA 硬件描述符长什么样子</mark>。这就是 DMA Engine 的抽象价值。


##### 设置完成回调

<mark style="background:#affad1">此时我们的uart驱动，通过跳转到DMA Engine Core，然后跳转到DMA原厂驱动，在里面构建了sdma_desc的完整任务描述，构建了对应的DMA的desc内存，然后返回给uart层一个dma_async_tx_descriptor句柄之后，uart驱动层，肯定只需要关注这个任务的状态，回调等信息。</mark>

所以描述符构造完成之后，**uart驱动层，就可以绑定一些任务完成回调**

```
desc->callback = uart_dma_complete;

desc->callback_param = uart_data;
```

例如，这就是**DMA异步传输后**的**回调工作**

```c
static void uart_dma_complete(void *param)
{
    struct uart_data *uart = param;

    dma_unmap_single(
        uart->dma_dev,
        uart->dma_addr,
        uart->length,
        DMA_TO_DEVICE
    );

    complete(&uart->tx_done);
}
```

这里又是一个非常熟悉的模式。

```
request_irq()
    ├── handler
    └── dev_id


DMA Descriptor
    ├── callback
    └── callback_param
```

都是通过函数指针和上下文指针，实现异步事件完成后的处理。

> 这里在回调中有一个：<mark style="background:#affad1">dma_unmap_single,</mark> 

这里的 `dma_unmap_single()` 就涉及我们下一章要学习的 **DMA Mapping（DMA 内存映射）** 了。

先记住一句话：

**DMA 异步任务完成后，UART 驱动需要回收本次传输使用的 DMA 映射资源，更新发送状态，并决定是否继续发送下一批数据。**


---


#### 提交任务，执行任务

> 上面讲的是uart驱动层，调用DMA Engine Core，创建了一个传输任务，然后返回了一个软件描述符句柄，所以下面肯定是要提交和执行

实际的 UART 驱动：

```
drivers/tty/serial/imx.c:675
```

```c
dmaengine_submit(desc);

dma_async_issue_pending(chan);
```

为什么需要两次调用？

##### dmaengine_submit（）   提交任务

```
include/linux/dmaengine.h:1213
```

调用DMA Engine Core提供的api
```c
static inline dma_cookie_t dmaengine_submit(
    struct dma_async_tx_descriptor *desc)
{
    return desc->tx_submit(desc);
}
```

实际是这里调用了描述符自身的：
```
desc->tx_submit
```

这个函数指针在之前的 `vchan_tx_prep()` 中设置：（**这个方法是在DMA原厂驱动中实现的**）
```
vd->tx.tx_submit = vchan_tx_submit;
```

因此进入：
```
drivers/dma/virt-dma.c:19
```

```c
dma_cookie_t vchan_tx_submit(
    struct dma_async_tx_descriptor *tx)
{
    struct virt_dma_chan *vc =
        to_virt_chan(tx->chan);

    struct virt_dma_desc *vd =
        to_virt_desc(tx);

    dma_cookie_t cookie;

    /* 省略加锁 */

    cookie = dma_cookie_assign(tx);

    list_move_tail(
        &vd->node,
        &vc->desc_submitted
    );

    return cookie;
}
```

它主要做两件事：

1. <mark style="background:#d2cbff">给任务分配一个 cookie</mark>。
	1. dma_cookie_t = 这条 DMA 通道上某次传输的**任务编号**
	2. ![[Pasted image 20261225155109.png|219]]
2. <mark style="background:#d2cbff">将任务移动到已提交链表</mark>。

```
desc_allocated
      │
      │ dmaengine_submit()
      ▼
desc_submitted
```

**此时任务已经交给 DMA 控制器驱动管理**。（我估计是在DMA的驱动运行时资源里面）

在这个 SDMA 实现中，硬件还没有因为 `submit()` 而开始执行该任务。

**提交成功后，调用者也不应再访问该描述符**（<mark style="background:#fff88f">相当于不能再修改了</mark>），后续由 DMA Engine 控制器驱动管理其生命周期。



##### dma_async_issue_pending()：发出执行请求

这边就是启动，也就是把这个任务标记为可执行，其实也就是驱动这个channel进行执行任务

```
include/linux/dmaengine.h:1419
```

```c
static inline void dma_async_issue_pending(
    struct dma_chan *chan)
{
    chan->device->device_issue_pending(chan);   //相当于就是启动这个channel的执行
}
```

进入 SDMA 原厂驱动：

```
drivers/dma/imx-sdma.c:1876
```

```c
static void sdma_issue_pending(struct dma_chan *chan)
{
    struct sdma_channel *sdmac =
        to_sdma_chan(chan);

    /* 省略加锁 */

    if (vchan_issue_pending(&sdmac->vc)   //把这个任务移动到执行链表中
        && !sdmac->desc)

        sdma_start_desc(sdmac);   //具体驱动DMA的寄存器，让dma的这个channel开始执行任务
}
```

其中：

```
vchan_issue_pending();
```

会将已经提交的任务从：

```
desc_submitted
```

移动到：

```
desc_issued
```

然后判断通道当前是否空闲。

如果空闲：

```
sdma_start_desc(sdmac);
```

如果当前正在传输，则由当前任务完成后的处理逻辑继续**启动后续任务**。


##### 真正开始操作 DMA 硬件

源码：

```
drivers/dma/imx-sdma.c:831
```

```c
static void sdma_start_desc(
    struct sdma_channel *sdmac)
{
    struct virt_dma_desc *vd =
        vchan_next_desc(&sdmac->vc);

    struct sdma_desc *desc;

    struct sdma_engine *sdma = sdmac->sdma;

    int channel = sdmac->channel;

    if (!vd) {
        sdmac->desc = NULL;
        return;
    }

	//开始配置sdmac的内存抽象实例
	
    sdmac->desc = desc =
        to_sdma_desc(&vd->tx);

    list_del(&vd->node);

    sdma->channel_control[channel].base_bd_ptr =
        desc->bd_phys;

    sdma->channel_control[channel].current_bd_ptr =
        desc->bd_phys;

    sdma_enable_channel(sdma, channel);  //使能channel开始工作
}
```

最后进入：

```c
static void sdma_enable_channel(
    struct sdma_engine *sdma,
    int channel)
{
    writel(
        BIT(channel),
        sdma->regs + SDMA_H_START
    );
}
```

终于看到操作硬件寄存器的代码了。

结合上一章学习的 DMA 原理：

```
准备硬件描述符
       │
       ▼
将描述符DMA地址写入通道控制结构
       │
       ▼
写入SDMA启动寄存器
       │
       ▼
DMA硬件通道开始执行
       │
       ▼
配合UART DMA Request搬运数据
```

这才是整条调用链最终与硬件接触的位置。



### DMA 任务在内部是如何管理的

这边拆解的，就是前面uart驱动，构建好他的任务后，提交任务给channel的行为，这边来解析一下，channel是如何具体管理这些任务的呢

现在可以把 `virt_dma_chan` 里面的几条链表全部解释清楚了。

```c
struct virt_dma_chan {

    struct list_head desc_allocated;

    struct list_head desc_submitted;

    struct list_head desc_issued;

    struct list_head desc_completed;

    struct list_head desc_terminated;
};
```

> 这些链表节点，就是这个channel的完整软件抽象中，管理的各个队列

一个普通**非循环 SDMA 任务**的生命周期如下：

```
dmaengine_prep_slave_sg()
            │
            ▼
     desc_allocated
       已构造任务
            │
            │ dmaengine_submit()
            ▼
     desc_submitted
       已提交任务
            │
            │ dma_async_issue_pending()
            ▼
       desc_issued
       等待硬件执行
            │
            │ sdma_start_desc()
            ▼
       sdmac->desc
       当前正在执行
            │
            │ DMA完成中断
            ▼
      desc_completed
       已完成任务
            │
            │ Tasklet
            ▼
       调用callback
            │
            ▼
       回收描述符
```

**例如同一条通道连续提交了三个任务**：

```
当前情况：

sdmac->desc       → 任务A（正在运行）

desc_issued       → 任务B → 任务C

desc_completed    → 空
```

当 A 完成之后：

```
sdmac->desc       → 任务B（正在运行）

desc_issued       → 任务C

desc_completed    → 任务A（等待完成回调）
```

这意味着 **DMA 控制器驱动可以在上一笔任务的客户端回调执行之前，就开始执行下一笔已经准备好的任务**。
> 这也是当然的，DMA驱动执行完当前任务后，上报一个中断，然后从中断上下文返回后，就可以直接开始下一个任务



### DMA 完成之后如何回调 UART 驱动

上一章讲过，DMA 控制器也会产生硬件中断。

在 SDMA 驱动初始化时，同样申请了中断子系统的资源：

```
devm_request_irq(
    &pdev->dev,
    irq,
    sdma_int_handler,
    0,
    /* ... */
);
```

当某个通道传输完成，**CPU 进入 SDMA 的中断处理函数**。
> 还记得吗，级联中断，cpu逐渐排查到是DMA的中断

#### DMA 中断上半部 （DMA的中断上下文）

源码：

```
drivers/dma/imx-sdma.c:937
```

核心逻辑：

```c
static irqreturn_t sdma_int_handler(
    int irq,
    void *dev_id)
{
    struct sdma_engine *sdma = dev_id;

    unsigned long stat;

    /* 读取中断状态 */
    stat = readl_relaxed(
        sdma->regs + SDMA_H_INTR
    );

    /* 清除中断状态 */
    writel_relaxed(
        stat,
        sdma->regs + SDMA_H_INTR
    );

    /* 省略通道0、循环DMA等特殊处理 */

    while (stat) {

        int channel = fls(stat) - 1;

        struct sdma_channel *sdmac =
            &sdma->channel[channel];

        struct sdma_desc *desc = sdmac->desc;

        /* 普通传输完成 */
        mxc_sdma_handle_channel_normal(sdmac);

        vchan_cookie_complete(&desc->vd);   //下面讲讲这个函数

        /* 尝试启动下一笔任务 */
        sdma_start_desc(sdmac);

        __clear_bit(channel, &stat);
    }

    return IRQ_HANDLED;
}
```

上面省略了锁、空指针判断等细节。

你可以发现，SDMA 控制器的多个通道可以**通过同一个汇总中断通知 CPU。**

**通过中断状态寄存器判断具体完成的是哪个通道**。

这和我们之前学习的 GPIO 汇总中断非常相似


##### vchan_cookie_complete()

源码：

```
drivers/dma/virt-dma.h:94
```

```c
static inline void vchan_cookie_complete(
    struct virt_dma_desc *vd)
{
    struct virt_dma_chan *vc =
        to_virt_chan(vd->tx.chan);

    dma_cookie_complete(&vd->tx);           //更新cookie的状态

    list_add_tail(
        &vd->node,
        &vc->desc_completed
    );

    tasklet_schedule(&vc->task);              //挂了一个tasklet的中断下半部的任务
}
```

看到最后一行了吗？

```
tasklet_schedule(&vc->task);
```

这正是我们前面学习的中断下半部！

在之前初始化 DMA Channel 时：

```
tasklet_setup(&vc->task, vchan_complete);
```

**所以软中断执行阶段就会进入：**

```
vchan_complete();
```

#### 中断下半部执行 DMA Client 回调

源码：

```
drivers/dma/virt-dma.c:83
```

核心逻辑：

```c
dmaengine_desc_get_callback(&vd->tx, &cb);

dmaengine_desc_callback_invoke(
    &cb,
    &vd->tx_result
);
```

**最终调用之前 UART 驱动所注册的**：

```c
desc->callback = imx_uart_dma_tx_callback;

desc->callback_param = sport;
```

也就是：

```
imx_uart_dma_tx_callback(sport);
```

实际源码位于：

```
drivers/tty/serial/imx.c:583
```

在这里 UART 驱动会完成：

- 解除本次 DMA Mapping。
- 关闭相应的 TX DMA 请求使能。
- 更新 UART 发送缓冲区的读取位置。
- 更新 DMA 发送状态。
- 必要时唤醒等待发送空间的任务。
- 如果还有数据，继续提交下一次 DMA 传输。


整个流程：

```
SDMA硬件完成传输
        │
        ▼
产生SDMA IRQ
        │
        ▼
GIC
        │
        ▼
Linux IRQ Core
        │
        ▼
sdma_int_handler()
        │
        ▼
vchan_cookie_complete()
        │
        ├── 更新cookie
        ├── 加入desc_completed
        └── tasklet_schedule()
                    │
                    ▼
              TASKLET_SOFTIRQ
                    │
                    ▼
              vchan_complete()
                    │
                    ▼
       imx_uart_dma_tx_callback()
                    │
                    ▼
           UART完成后续处理
```

因此，在这里 DMA 完成回调运行于 tasklet 上下文中。

**回调里面不能直接执行 `msleep()`、阻塞式等待或者普通 mutex 加锁等可能睡眠的操作。**



#
# 总结DMA Client使用DMA资源的流程
## 申请通道

申请占用一个channel
```c
chan = dma_request_chan(dev, "tx");

if (IS_ERR(chan))
    return PTR_ERR(chan);
```

## 配置外设参数 config
```c
struct dma_slave_config config = {};

config.dst_addr = uart_tx_addr;

config.dst_addr_width =
    DMA_SLAVE_BUSWIDTH_1_BYTE;

config.dst_maxburst = 8;

ret = dmaengine_slave_config(chan, &config);
```

## 映射内存

弄一个mapping，这个下面讲
```c
dma_dev = dmaengine_get_dma_device(chan);

dma_addr = dma_map_single(
    dma_dev,
    buffer,
    length,
    DMA_TO_DEVICE
);
```

## 准备传输任务

构建任务描述符
```c
desc = dmaengine_prep_slave_single(
    chan,
    dma_addr,
    length,
    DMA_MEM_TO_DEV,
    DMA_PREP_INTERRUPT
);
```


## 设置回调

```c
desc->callback = tx_complete;

desc->callback_param = data;
```

## 提交任务

```c
cookie = dmaengine_submit(desc);
```

## 启动任务

```c
dma_async_issue_pending(chan);
```

外设侧也需要按照控制器要求开启对应的 DMA 请求。

## 完成后解除映射

```c
dma_unmap_single(
    dma_dev,
    dma_addr,
    length,
    DMA_TO_DEVICE
);
```

## 不再使用时释放通道

```c
dmaengine_terminate_sync(chan);

dma_release_channel(chan);
```

以上是 API 顺序示意，实际驱动还需要完整检查映射错误、描述符申请失败、提交失败及超时等情况，确保 DMA 停止访问后才能解除映射和释放缓冲区。

<mark style="background:#fff88f">其中申请和配置通道一般在设备初始化阶段完成，后面的传输流程可以重复执行很多次</mark>

```
设备初始化
    │
    ├── dma_request_chan
    └── dmaengine_slave_config


每次数据传输
    │
    ├── dma_map_single
    ├── dmaengine_prep_slave_single
    ├── 设置callback
    ├── dmaengine_submit
    ├── dma_async_issue_pending
    └── 完成后dma_unmap_single


设备关闭
    │
    ├── dmaengine_terminate_sync
    └── dma_release_channel
```


# DMA Engine 全流程总结

最后，我们将之前学过的各个知识点全部联系起来。

```
                 SDMA设备树节点
                       │
                       ▼
                platform_device
                       │
                       ▼
               SDMA platform_driver
                       │
                       ▼
                   sdma_probe()
                       │
                       ▼
               struct sdma_engine
             ┌─────────────────────┐
             │ regs                │
             │ irq                 │
             │ clk                 │
             │ dma_device          │
             │ channel[32]         │
             └──────────┬──────────┘
                        │
              dma_async_device_register()
              of_dma_controller_register()
                        │
                        ▼
                 DMA Engine Core
                        ▲
                        │
────────────────────────┼─────────────────────────
                        │
                 dma_request_chan()
                        │
                   UART Client
                        │
                        ▼
                struct dma_chan *
                        │
                        ▼
             dmaengine_slave_config()
                        │
                        ▼
                 dma_map_single()
                        │
                        ▼
                  DMA可访问地址
                        │
                        ▼
             dmaengine_prep_slave_xxx()
                        │
                        ▼
           struct dma_async_tx_descriptor
                        │
                        ▼
               dmaengine_submit()
                        │
                        ▼
             dma_async_issue_pending()
                        │
                        ▼
                sdma_start_desc()
                        │
                        ▼
                 操作SDMA寄存器
                        │
════════════════════════╪═════════════════════════
                        ▼
                  DMA硬件执行
                        │
             DDR ───────┴──────► UART
                        │
                        ▼
                    DMA完成中断
════════════════════════╪═════════════════════════
                        │
                        ▼
                 sdma_int_handler()
                        │
                        ▼
                tasklet_schedule()
                        │
                        ▼
                  vchan_complete()
                        │
                        ▼
               UART DMA完成回调
```


但是还有一个非常核心的问题没有解决。也就是DMA Mapping

```
char *buffer = kmalloc(4096, GFP_KERNEL);

dma_addr_t dma_addr = dma_map_single(
    dma_dev,
    buffer,
    4096,
    DMA_TO_DEVICE
);
```

为什么一定要经过 `dma_map_single()`？

```
buffer
   │
   │ CPU虚拟地址
   ▼
dma_map_single()
   │
   │ 到底发生了什么？
   ▼
dma_addr_t
```

这块就涉及到我们之前学过的 Linux 内存管理，以及后面的 Cache 一致性、IOMMU 和设备地址空间了。

它将是下一章 **DMA Mapping** 的核心。

#













---










# DMA Mapping


从这一章开始，我们就真正进入了设备驱动与 Linux 内存管理系统的交叉领域。你之前学习的物理内存、虚拟内存、页表、MMU、伙伴系统、`kmalloc` 等知识都会用到


这一章非常重要，后面学习 GPU、NPU 驱动的内存管理机制，都需要以此为基础。

我们按照以下顺序来学习。

```
第三章 DMA Mapping
    │
    ├── 1. 为什么需要DMA Mapping？
    ├── 2. CPU虚拟地址、物理地址、DMA地址
    ├── 3. DMA地址空间与DMA Mask
    ├── 4. Streaming DMA Mapping
    ├── 5. dma_map_single()源码追踪
    
    ├── 6. Coherent DMA Mapping
    ├── 7. CPU与设备之间的内存所有权
    └── 8. DMA Engine与DMA Mapping的整体联系
```































# 

# Cache 一致性

# Scatter-Gather 归约

# CMA

# IOMMU

# DMA-BUF

