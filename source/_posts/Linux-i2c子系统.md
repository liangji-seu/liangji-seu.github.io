
前面我们已经完整复习了裸机的i2c通信协议，硬件组成。
[[Linux-i2c复习]]

现在我们要开始学linux下面是如何来表示i2c总线控制器的。

# i2c总线控制器

前面我们学习了linux里面，用**platform_bus实例**，来作为一个soc总线类型对象，然后这个bus_type实例，负责管理注册到他里面的所有<mark style="background:#fff88f">platform_device</mark>和<mark style="background:#fff88f">platform_driver</mark>

> 原来的平台总线设备驱动的使用方法：
> <mark style="background:#fff88f">platform_device实例：</mark>
> 	硬件相关资源
> 	<mark style="background:#d3f8b6">struct device:</mark>
> 		platform_data 软件配置相关资源
> 		<mark style="background:#b1ffff">driver_data （该设备的运行时资源</mark>，由platform_driver的probe准备好）
> 			cdev( 运行时资源之一，作为pdev的子device，提供fops )
> 			...



所以，我们的i2c总线控制器，也算是一个平台总线设备，所以，它本身，也需要有设备树的节点（自动被加载成pdev）, 然后也会需要原厂提供一个i2c-imx.c的pdrv，也就是平台设备驱动，**来负责驱动这个i2c控制器**。


还记得我们在裸机开发中，将 I2C 驱动分为了两层吗？

```
       MPU6050 驱动
       mpu6050.c
            │
            ▼
       I2C控制器驱动
          i2c.c
            │
            ▼
       I2C控制器硬件
```

Linux 在这两个驱动之间引入了一个通用的 I2C Core 框架。

```
                    用户空间
                       │
                    read()
                       │
═══════════════════════╪══════════════════════
                       │
                 MPU6050 设备驱动
                 struct i2c_driver
                       │
                 i2c_transfer()
                       │
═══════════════════════╪══════════════════════
                       │
                    I2C Core
                       │
              struct i2c_adapter
                       │
              struct i2c_algorithm
                       │
                  master_xfer()
                       │
═══════════════════════╪══════════════════════
                       │
                I2C 控制器驱动
                   i2c-imx.c
                platform_driver
                       │
                  readl/writel等
                       │
═══════════════════════╪══════════════════════
                       │
                 I2C1 控制器硬件
                       │
                    SCL/SDA
                       │
                   MPU6050
```

<mark style="background:#fff88f">为什么又增加了一个I2C Core层？</mark>
这样的好处是：
- 分离从机和主机的驱动开发
	- 主机，也就是i2c总线平台设备驱动的开发，由**原厂负责**，主要是完善<mark style="background:#fff88f">platform_device</mark>, <mark style="background:#fff88f">platform_driver</mark>这两个实例的内容
	- 从机，只调用i2c core提供的固定接口ABI，来实现，实现二次开发的隔离。**无需关心i2c控制器的不同**
- 管理所有的i2c控制器
	- 因为i2c控制器，本身是一个平台设备，然后每个i2c控制器，都可以作为一个bus_type，来单独管理i2c_device, i2c_driver的挂载。

所以先把**i2c控制器**作为一个**平台总线设备**出发，然后抽象出一个**i2c_adapter实例**代表一个具体的**i2c控制器设备**

> 所以**i2c_adapter** 对应 **驱动运行时资源里面的申请的cdev**
> 只不过，cdev是给你字符设备驱动框架用的。
> 	<mark style="background:#fff88f">cdev后面会要加入cdev_map表进行管理，和设备号绑定</mark>
> i2c_adapter是给你的i2c core 子系统框架用的。
> 	<mark style="background:#fff88f">i2c_adapter后面也要加入一个IDR表进行管理，和i2c编号绑定</mark>


我们今天首先学习下面这一部分：

```
          platform_device
                  │
                  ▼
          platform_driver
                  │
                probe()
                  │
                  ▼
           i2c_adapter
                  │
                  ▼
              I2C Core
```

这里先纠正一个概念。

**`platform_device` 在 `probe()` 执行之后仍然存在。控制器驱动会额外创建并注册一个 `i2c_adapter` 实例，用来向 I2C 子系统提供这条总线的通信能力。**

这和你之前的 LED 平台驱动非常相似。

---

## i2c控制器，作为一个pdev

```
i2c1: i2c@21a0000 {
    #address-cells = <1>;
    #size-cells = <0>;

    compatible = "fsl,imx6ul-i2c", "fsl,imx21-i2c";

    reg = <0x021a0000 0x4000>;

    interrupts = <GIC_SPI 36 IRQ_TYPE_LEVEL_HIGH>;

    clocks = <&clks IMX6UL_CLK_I2C1>;

    status = "disabled";
};
```

你现在应该已经可以独立读懂这个节点的大部分属性了。

|属性|含义|
|---|---|
|`i2c1:`|设备树节点标签|
|`i2c@21a0000`|节点名称与单元地址|
|`compatible`|用于匹配 I2C 控制器驱动|
|`reg`|I2C1 控制器寄存器的物理地址及空间大小|
|`interrupts`|控制器使用的中断资源|
|`clocks`|控制器所依赖的时钟资源|
|`status`|当前默认禁用|
|`#address-cells`|子设备的地址占一个32位单元|
|`#size-cells`|子设备的 `reg` 无需描述地址空间长度|

特别注意最后两个属性，我们马上就会用到。

在你提供的野火讲义中，板级设备树又追加了以下内容：

```
&i2c1 {
    clock-frequency = <100000>;

    pinctrl-names = "default";
    pinctrl-0 = <&pinctrl_i2c1>;

    status = "okay";

    i2c_mpu6050@68 {
        compatible = "fire,i2c_mpu6050";
        reg = <0x68>;
        status = "okay";
    };
};
```

现在整个设备树关系如下：

```
设备树根节点 /
│
└── soc
    │
    └── ...总线节点
        │
        └── i2c@21a0000
            │
            ├── compatible = "fsl,imx6ul-i2c"
            ├── reg = <0x021A0000 0x4000>
            ├── interrupts
            ├── clocks
            ├── clock-frequency = <100000>
            ├── pinctrl-0
            ├── status = "okay"
            │
            └── i2c_mpu6050@68
                ├── compatible = "fire,i2c_mpu6050"
                ├── reg = <0x68>
                └── status = "okay"
```


<mark style="background:#fff88f">可以看到，设备树上，已经描写了i2c1 这个控制器节点，以及上面挂载了一个i2c_mpu6050的子节点。</mark>

我们先把注意力放在i2c1上。

---


内核启动时，设备树会被解析成内存中的 `struct device_node` 实例。

随后 OF Platform 框架会为符合条件的节点创建平台设备。

对于当前的 I2C 控制器，简化后的过程如下：

```
             DTB
              │
              ▼
    unflatten_device_tree()
              │
              ▼
       struct device_node
              │
              ▼
      of_platform_populate()
              │
              ▼
     of_platform_bus_create()                 //这里创建了全局唯一的platform_bus的实例，表示平台总线类型
              │
              ▼
 of_platform_device_create_pdata()
              │
              ▼
         of_device_alloc()
              │
              ▼
       platform_device
              │
              ▼
      注册到 platform 总线                     //把i2c1这个平台设备节点的pdev, 挂载到platform_bus上面了
```

对应内核源码：

```
drivers/of/platform.c
```

其中，第106行的 `of_device_alloc()` 就负责**分配和初始化平台设备实例**。

最终，I2C1 控制器在内存中可以抽象为：

```
struct platform_device
┌────────────────────────────────────┐
│                                    │
│ name                               │
│ id = -1                            │
│                                    │
│ resource ──────────────────────────┼──► MMIO资源
│                                    │    start = 0x021A0000
│                                    │    end   = 0x021A3FFF
│                                    │
│ dev                                │
│ ┌────────────────────────────────┐ │
│ │ struct device                  │ │
│ │                                │ │
│ │ bus ───────────────────────────┼─┼──► platform_bus_type
│ │                                │ │
│ │ of_node ───────────────────────┼─┼──► i2c@21a0000
│ │                                │ │
│ │ driver = NULL                  │ │
│ │                                │ │
│ │ driver_data = NULL             │ │
│ └────────────────────────────────┘ │
└────────────────────────────────────┘
```

这里展示的是尚未绑定驱动时的状态。这就是我们设备树里面描述的**i2c1的这个设备节点**对应的**pdev实例**

> 那么，I2C1 下面的 MPU6050 子节点，此时也会被创建为一个 `platform_device` 吗？
>?**这个实验中，MPU6050 会在稍后由 I2C Core 创建为 `struct i2c_client` 实例。**
><mark style="background:#fff88f">因为mpu6050不是平台总线设备，所以不会有pdev实例，因为他是i2c1总线下的设备，所以会有对应的i2c_client实例。</mark>

先记住这个区别。

```
i2c@21a0000       → struct platform_device
i2c_mpu6050@68    → struct i2c_client
```


---

## 原厂驱动：pdrv

上面我们已经在设备树里面，写好了i2c1的平台设备节点，所以已经构造好了pdev的实例。

**所以我们下面还需要pdrv实例，也就是平台设备驱动。用来probe，准备好驱动运行时资源，然后绑定到pdev上去，完成启动准备。**

```c
static struct platform_driver i2c_imx_driver = {
    .probe = i2c_imx_probe,
    .remove_new = i2c_imx_remove,

    .driver = {
        .name = DRIVER_NAME,
        .pm = &i2c_imx_pm_ops,
        .of_match_table = i2c_imx_dt_ids,
        .acpi_match_table = i2c_imx_acpi_ids,
    },

    .id_table = imx_i2c_devtype,
};
```

可以看到，**和led的pdrv一个样子，核心就是prob**e 和 of_table匹配表

和你之前自己编写的 LED 平台驱动完全是同一个框架。

```
static struct platform_driver led_pdrv = {
    .driver = {
        .name = "led_pdev",
    },

    .id_table = led_pdev_ids,
    .probe = led_pdrv_probe,
    .remove_new = led_pdrv_remove,
};
```

我们来看一下of_table匹配表。继续看 `i2c-imx.c` 第288行附近。

```
static const struct of_device_id i2c_imx_dt_ids[] = {
    ...
    {
        .compatible = "fsl,imx21-i2c",
        .data = &imx21_i2c_hwdata,
    },
    ...
    {
        .compatible = "fsl,imx6ul-i2c",
        .data = &imx6_i2c_hwdata,
    },
    ...
};
```

对应设备树：

```
compatible = "fsl,imx6ul-i2c", "fsl,imx21-i2c";
```

![[Pasted image 20261219135006.png|578]]

**注册平台驱动**

```
static int __init i2c_adap_imx_init(void)
{
    return platform_driver_register(&i2c_imx_driver);
}

subsys_initcall(i2c_adap_imx_init);
```

之后就会被platform_bus的match调用，和pdev进行匹配了。

![[Pasted image 20261219135223.png|602]]

所以，最核心的还是i2c控制器驱动的probe过程了，要看看他是如何构造出驱动运行时资源的。


## 驱动运行时资源

probe的最核心的地方，就在于，构造一个完整的可以使用这个设备所需的运行时资源，

比如led_data中，我们把iomap的寄存器映射，和虚拟操作对象cdev绑定到一起，作为运行时资源。

我们i2c控制器驱动的运行时资源的结构体定义为 **struct imx_i2c_struct**
```c
struct imx_i2c_struct {

    struct i2c_adapter adapter;                //等同于cdev，一个控制器的操作实例

    struct clk *clk;

    void __iomem *base;                       //MMIO的ioremap资源

    wait_queue_head_t queue;                  //进程睡眠的等待队列，用来发送后休眠用的

    unsigned long i2csr;                      //状态寄存器的内存镜像

    unsigned int disable_delay;

    int stopped;

    unsigned int ifdr;

    unsigned int cur_clk;

    unsigned int bitrate;

    const struct imx_i2c_hwdata *hwdata;    //软件配置信息

    struct i2c_bus_recovery_info rinfo;

    struct pinctrl *pinctrl;               //IOMUXC的相关信息

    struct imx_i2c_dma *dma;

    struct i2c_client *slave;              //这个i2c控制器下面挂载了的i2c从机设备

    ...
};
```

你看到这个结构体，有没有联想到之前我们自己定义的 `struct led_data`？

```
struct led_data {
    unsigned int led_pin;
    unsigned int clk_regshift;

    void __iomem *va_dr;
    void __iomem *va_gdir;

    struct cdev led_cdev;
    struct device cdev_dev;

    ...
};
```

两者的设计思想完全相同。

**`struct imx_i2c_struct` 就是 NXP 为每个 I2C 控制器定义的运行时上下文结构体。**

| 成员        | 含义                          |
| --------- | --------------------------- |
| `adapter` | **向 Linux I2C 子系统提供的适配器实例** |
| `clk`     | 控制器时钟资源                     |
| `base`    | 控制器寄存器映射后的虚拟基地址             |
| `queue`   | 等待传输完成的等待队列                 |
| `i2csr`   | 保存控制器状态信息                   |
| `ifdr`    | 时钟分频寄存器配置值                  |
| `bitrate` | 目标 I2C 通信速率                 |
| `hwdata`  | 当前型号的硬件特性数据                 |
| `rinfo`   | 总线恢复相关信息                    |
| `dma`     | DMA 传输相关资源                  |


![[Pasted image 20261219135750.png|505]]


## pdrv的probe过程

上面我们介绍了一下驱动运行时资源的一个大致内容，下面我们来看看pdrv的probe的过程

### 获取平台设备的硬件资源（ioremap，中断）

```
static int i2c_imx_probe(struct platform_device *pdev)
{
    struct imx_i2c_struct *i2c_imx;

    struct resource *res;

    void __iomem *base;

    int irq, ret;

    ...
}
```

首先获取<mark style="background:#fff88f">中断号</mark>：

```
irq = platform_get_irq(pdev, 0);

if (irq < 0)
    return irq;
```

对应设备树：

```
interrupts = <GIC_SPI 36 IRQ_TYPE_LEVEL_HIGH>;
```

这里获取到的是经过<mark style="background:#fff88f"> IRQ 子系统映射的 Linux IRQ 编号</mark>。

然后获取<mark style="background:#fff88f">并映射寄存器资源</mark>：

```
base = devm_platform_get_and_ioremap_resource(
    pdev,
    0,
    &res
);

if (IS_ERR(base))
    return PTR_ERR(base);
```

对应设备树：

```
reg = <0x021a0000 0x4000>;
```

最终建立：

```
I2C1 寄存器物理地址
0x021A0000 ~ 0x021A3FFF
          │
          │ ioremap
          ▼
      内核虚拟地址
          │
          ▼
         base
```

之后，控制器驱动就可以通过 `base` 配合寄存器偏移访问 I2CR、I2SR、I2DR 等寄存器了。

### 申请控制器上下文实例

<mark style="background:#fff88f">开始kmalloc一个驱动运行时资源结构体实例</mark>
```
i2c_imx = devm_kzalloc(
    &pdev->dev,
    sizeof(*i2c_imx),
    GFP_KERNEL
);

if (!i2c_imx)
    return -ENOMEM;
```

这就是我们之前学习过的内存申请方法。

```
           probe()局部变量

      struct imx_i2c_struct *i2c_imx
                     │
                     ▼
          内核动态分配的内存
          ┌───────────────────┐
          │ adapter           │
          │ clk               │
          │ base              │
          │ queue             │
          │ bitrate           │
          │ ...               │
          └───────────────────┘
```

这里使用 `devm_kzalloc()`，申请的内存交由设备资源管理机制管理。

<mark style="background:#fff88f">如果系统启用了四个 I2C 控制器，那么同一个 `i2c_imx_probe()` 就可以分别为它们创建四份独立的控制器上下文</mark>。

> 因为每个pdev被match到pdrv后，都会probe，然后kmalloc出一个运行时实例

### 获取当前 SoC 的硬件特性信息（软件信息）

```
match = device_get_match_data(&pdev->dev);

if (match)
    i2c_imx->hwdata = match;
```

还记得前面匹配表中的：

```
{
    .compatible = "fsl,imx6ul-i2c",
    .data = &imx6_i2c_hwdata,
},
```

这里就可以获取这个 `.data`。

最终形成：

```
i2c_imx->hwdata = &imx6_i2c_hwdata;
```

这样这一份驱动就能够根据当前匹配的芯片型号选择对应的硬件参数。


### 构造 i2c_adapter 实例（≈cdev, 操作实例）

```c

//name
strscpy(i2c_imx->adapter.name,
        pdev->name,
        sizeof(i2c_imx->adapter.name));

//owner
i2c_imx->adapter.owner = THIS_MODULE;

//algo, 也就是fops
i2c_imx->adapter.algo = &i2c_imx_algo;

//因为i2c_adapter，也是cdev，和led驱动一样，用一个cdev作为pdev的子对象。来实现操作和资源分离
i2c_imx->adapter.dev.parent = &pdev->dev;
//编号
i2c_imx->adapter.nr = pdev->id;
//设备树节点
i2c_imx->adapter.dev.of_node = pdev->dev.of_node;

i2c_imx->base = base;
```

```c
struct i2c_adapter {

    struct module *owner;

    const struct i2c_algorithm *algo;

    void *algo_data;

    struct rt_mutex bus_lock;

    int timeout;

    int retries;

    struct device dev;

    int nr;

    char name[48];

    ...
};
```

逐个分析这些成员。

| 成员         | 作用                       | cdev对应关系          |
| ---------- | ------------------------ | ----------------- |
| `owner`    | 控制器驱动所属模块                | 同                 |
| `algo`     | **提供 I2C 数据传输操作的方法集合**   | fops              |
| `bus_lock` | 总线访问互斥锁                  |                   |
| `timeout`  | 传输超时参数                   |                   |
| `retries`  | 重试次数参数                   |                   |
| `dev`      | 嵌入 Linux 设备模型的 device 实例 | 同，作为子类，实现操作和资源的分离 |
| `nr`       | I2C 总线编号                 |                   |
| `name`     | 适配器的描述名称                 |                   |

你可以将 `i2c_adapter` 理解为：

> **Linux 对一条可供其他设备驱动使用的 I2C 总线的抽象。**

对于我们当前没有 I2C 多路复用器的简单场景，一个硬件 I2C 控制器通常对应一个 `i2c_adapter`。


<mark style="background:#fff88f">所以，这个i2c_adapter实例，就和cdev一样，隔开了上下功能，</mark>
- cdev
	- 上层：用户只需要调用统一的open, read, write方法
	- 下层：驱动自己实现fops，然后绑定到cdev的fops上
- i2c_adapter
	- 上层（从设备驱动），只需要调用master_xfer()
	- 下层：原厂驱动帮你实现具体的master_xfer实现 = i2c_imx_xfer

```
i2c_imx->adapter.algo = &i2c_imx_algo;
```

这是 Linux I2C Core 将来能够调用到厂商底层硬件驱动的关键。


源码位置：

```
drivers/i2c/busses/i2c-imx.c:1490
```

```c
static const struct i2c_algorithm i2c_imx_algo = {
    .master_xfer = i2c_imx_xfer,
    .master_xfer_atomic = i2c_imx_xfer_atomic,
    .functionality = i2c_imx_func,
    .reg_slave = i2c_imx_reg_slave,
    .unreg_slave = i2c_imx_unreg_slave,
};
```

你看，这又是一个函数指针集合。

还记得字符设备里面的：

```
static const struct file_operations led_cdev_fops = {
    .open = led_cdev_open,
    .write = led_cdev_write,
    .release = led_cdev_release,
};
```

可以把两者放在一起比较。

```
字符设备框架                         I2C框架

struct cdev                       struct i2c_adapter
┌──────────────┐                  ┌─────────────────┐
│ ops ─────────┼──┐               │ algo ───────────┼──┐
└──────────────┘  │               └─────────────────┘  │
                  ▼                                    ▼
       struct file_operations              struct i2c_algorithm
       ┌───────────────────┐               ┌────────────────────┐
       │ open              │               │ master_xfer        │
       │ read              │               │ master_xfer_atomic │
       │ write             │               │ functionality      │
       │ release           │               │ ...                │
       └───────────────────┘               └────────────────────┘
```

它们都通过函数指针将通用框架和具体驱动实现联系起来。

其中最重要的方法是：

```
.master_xfer = i2c_imx_xfer,
```

以后我们在 MPU6050 驱动中调用：

```
i2c_transfer(adapter, msgs, num);
```

正常的通信路径最终就会进入：

```
adapter->algo->master_xfer(adapter, msgs, num);
```

也就是：

```
i2c_imx_xfer(adapter, msgs, num);
```

这个函数负责驱动真正的 I2C 硬件完成发送、接收、START、STOP 等操作。

后面我们会单独深入学习这个函数。


#### pdev和i2c_adapter关系

这个就是前面我们学习的pdev和cdev的关系

```
i2c_imx->adapter.dev.parent = &pdev->dev;
i2c_imx->adapter.dev.of_node = pdev->dev.of_node;
```
之前：
```
led->cdev_dev.parent = &pdev->dev;
```
现在：
```
i2c_imx->adapter.dev.parent = &pdev->dev;
```

```
struct platform_device
┌────────────────────────────┐
│                            │
│ dev                        │
│ ┌────────────────────────┐ │
│ │ struct device          │ │
│ │                        │ │
│ │ bus ───────────────────┼─┼──► platform_bus_type
│ │                        │ │
│ │ of_node ───────────────┼─┼──────────────┐
│ └────────────────────────┘ │              │
└────────────────────────────┘              │
             ▲                              │
             │                              │
             │ parent                       ▼
             │                        i2c@21a0000
             │                        device_node
             │                              ▲
struct i2c_adapter                          │
┌────────────────────────────┐              │
│ dev                        │              │
│ ┌────────────────────────┐ │              │
│ │ struct device          │ │              │
│ │                        │ │              │
│ │ parent ────────────────┼─┼──► &pdev->dev
│ │                        │ │              │
│ │ of_node ───────────────┼─┼──────────────┘
│ │                        │ │
│ │ bus ───────────────────┼─┼──► i2c_bus_type
│ └────────────────────────┘ │
└────────────────────────────┘
```

两个设备实例分别承担不同职责：

|对象|身份|所属总线|
|---|---|---|
|`pdev->dev`|SoC 上的 I2C 控制器硬件设备|platform 总线|
|`adapter.dev`|I2C 子系统中的总线适配器设备|I2C 总线类型|

它们共同引用同一个设备树节点。

为什么需要这一句？

```
i2c_imx->adapter.dev.of_node = pdev->dev.of_node;
```

因为稍后 I2C Core 需要通过 `adapter.dev.of_node` 找到这个 I2C 控制器下面挂载的 MPU6050 等子设备。

<mark style="background:#fff88f">所以此时，我们还是把i2c1控制器，作为一个平台设备来注册他的驱动，所以他现在还没有办法增加从机设备，只能我们自己操作着玩。</mark>


#### 设计小巧思，两个框架交汇处

这边的设计小巧思就是：**保存两次驱动运行时数据**

![[Pasted image 20261219142147.png|510]]

- <mark style="background:#fff88f">pdev->dev->driver_data</mark>
- <mark style="background:#fff88f">pdev->dev->driver_data->i2c_adapter->dev->driver_data</mark>

因此形成了这样的内存关系：

```
struct platform_device
┌──────────────────────┐
│ dev                  │
│ └── driver_data ─────┼──────────┐
└──────────────────────┘          │
                                  │
                                  ▼
                    struct imx_i2c_struct
                 ┌──────────────────────────┐◄───┐
                 │ base                     │    │
                 │ clk                      │    │
                 │ bitrate                  │    │
                 │ queue                    │    │
                 │ hwdata                   │    │
                 │                          │    │
                 │ struct i2c_adapter       │    │
                 │ ┌──────────────────────┐ │    │
                 │ │ algo                 │ │    │
                 │ │ nr                   │ │    │
                 │ │ dev                  │ │    │
                 │ │ └── driver_data ─────┼─┼────┘
                 │ └──────────────────────┘ │
                 └──────────────────────────┘
```

两个 `driver_data` 指向同一份控制器上下文。

这样的好处是：两个框架都能使用同一份驱动运行时资源
- platform_device，平台设备框架部分，用来管理i2c1这个控制器设备的时候
- 交给i2c core，用来使用这个i2c控制器，当作总线来使用的时候

![[Pasted image 20261219142508.png|591]]

无论从哪个框架进入，都能够得到自己的 `imx_i2c_struct` 实例，进而访问寄存器、时钟等硬件资源。




### 初始化 I2C 硬件控制器
上面，我们已经构造好了驱动运行时环境，然后绑定到了pdev上了

下面我们继续初始化i2c1控制器的所需的工作

#### 获取并使能时钟
```
i2c_imx->clk = devm_clk_get_enabled(
    &pdev->dev,
    NULL
);
```

对应设备树：
```
clocks = <&clks IMX6UL_CLK_I2C1>;
```

这里利用了 Linux Clock 子系统。


#### 初始化等待队列

```
init_waitqueue_head(&i2c_imx->queue);
```

为什么需要等待队列？因为 I2C 硬件传输数据需要时间。这个**就涉及如何使用I2C控制器完成一次msg传输的过程了**

```
CPU 启动一次I2C传输
          │
          ▼
     进程进入等待
          │
          │      I2C硬件执行传输
          │              │
          │              ▼
          │         产生传输中断
          │              │
          │              ▼
          │         i2c_imx_isr()
          │              │
          ◄──────────────┘ 唤醒等待进程
          │
          ▼
      继续处理数据
```

<mark style="background:#fff88f">这和裸机开发中一直轮询状态寄存器的方式有所区别</mark>。

这里先放一张图，后面再详细学习
![[Pasted image 20261219142845.png]]

> 所以这边可以先预告一下：真正使用i2c控制器发送一个msg任务，主要是靠的中断来完成的，所以完全不需要主进程的cpu参与。所以才需要**等待队列**的


#### 中断资源申请
```
ret = request_irq(
    irq,
    i2c_imx_isr,
    IRQF_SHARED,
    pdev->name,
    i2c_imx
);
```

其中：

```
i2c_imx_isr
```

就是 I2C 控制器的中断服务函数。

最后一个参数 `i2c_imx` 也是我们的控制器上下文指针，方便中断发生后找到对应的硬件实例。


#### 设置时钟分频
```
i2c_imx->bitrate = I2C_MAX_STANDARD_MODE_FREQ;

ret = of_property_read_u32(
    pdev->dev.of_node,
    "clock-frequency",
    &i2c_imx->bitrate
);
```

对应设备树：

```
clock-frequency = <100000>;
```

然后：

```
i2c_imx_set_clk(
    i2c_imx,
    clk_get_rate(i2c_imx->clk)
);
```

这里根据输入时钟频率和目标通信速率计算 I2C 分频参数。

之后执行：

```
i2c_imx_reset_regs(i2c_imx);
```

初始化控制器寄存器状态。

### 总结
![[Pasted image 20261219143251.png]]

---














### i2c_adapter 注册到 i2c_core


到这里，我们把i2c1这个控制器作为一个平台设备的初始化过程，就算结束了，下面的i2c_adapter注册到I2c_core里面，主要就是用来后续的交接工作

**就像cdev，都有唯一的设备号，然后都被纳入cdev_map进行管理了一样。**

**i2c_adapter，也应该有唯一的nr编号，然后被纳入IDR进行统一管理。**

> 因为假设我soc上有i2c1, i2c2,....多个总线控制器，**我肯定需要统一管理他们**


```
ret = i2c_add_numbered_adapter(
    &i2c_imx->adapter
);
```

这是**平台控制器驱动**和 **I2C Core** 的<mark style="background:#fff88f">重要衔接点</mark>。

```
drivers/i2c/i2c-core-base.c
```

```c
int i2c_add_numbered_adapter(
    struct i2c_adapter *adap)
{
    if (adap->nr == -1)
        return i2c_add_adapter(adap);

    return __i2c_add_numbered_adapter(adap);
}
```

这一段主要**决定如何给 I2C 总线分配编号**。

#### 给i2c_adapter分配编号

`/aliases` 节点

```
aliases {
    ...
    i2c0 = &i2c1;
    ...
};
```

当设备树创建的 `pdev->id` 为 `-1` 时：

```
i2c_imx->adapter.nr = pdev->id;
```

此时 `adapter.nr` 也是 `-1`。

接下来进入 `i2c_add_adapter()`：

```c
if (dev->of_node) {

    id = of_alias_get_id(
        dev->of_node,
        "i2c"
    );

    if (id >= 0) {
        adapter->nr = id;

        return __i2c_add_numbered_adapter(adapter);
    }
}
```

假设板级设备树没有覆盖前面的别名，就会得到：

```
硬件手册名称          I2C1
设备树节点标签        i2c1
设备树别名            i2c0
Linux adapter.nr      0
Linux设备名称         i2c-0
```
所以，硬件中的 I2C1 完全可以对应 Linux 中的 `i2c-0`。

#### 真正注册 i2c_adapter

```
drivers/i2c/i2c-core-base.c:1509
```

```c
static int i2c_register_adapter(
    struct i2c_adapter *adap)
```

其中几个关键操作如下，省略其他初始化及错误处理。

```c
/* 设置适配器设备名称 */
dev_set_name(&adap->dev, "i2c-%d", adap->nr);

/* 指定所属总线类型 */
adap->dev.bus = &i2c_bus_type;

/* 指定设备类型 */
adap->dev.type = &i2c_adapter_type;

/* 初始化设备 */
device_initialize(&adap->dev);

/* 注册设备 */
device_add(&adap->dev);

/* 根据设备树注册下属I2C设备 */
of_i2c_register_devices(adap);
```

你看，最终又回到了 **Linux 设备模型**<mark style="background:#fff88f">最熟悉的两个函数</mark>：

```
device_initialize();
device_add();
```

**I2C Core 还会初始化总线锁**、传输参数、**维护适配器编号**和**注册记录**等。

至此，一个可用的 `i2c_adapter` 就正式进入了 I2C 子系统。

> <mark style="background:#fff88f">约等于 cdev被注册到cdev_map中去</mark>


```
                       platform_bus_type
                               ▲
                               │
                    ┌──────────┴──────────┐
                    │                     │
          platform_device          platform_driver
          I2C1控制器设备            i2c_imx_driver
          ┌────────────────┐       ┌─────────────────────┐
          │ resource       │       │ probe               │
          │                │       │   = i2c_imx_probe   │
          │ dev            │       │                     │
          │ ├── bus        │       │ driver              │
          │ ├── driver ────┼──────►│ ├── bus             │
          │ ├── of_node    │       │ └── of_match_table  │
          │ └── driver_data│       └─────────────────────┘
          └────────┬───────┘
                   │
                   ▼
       struct imx_i2c_struct
       ┌───────────────────────────────┐◄───────────┐
       │                               │            │
       │ base ─────► I2C1寄存器映射地址  │            │
       │ clk                           │            │
       │ queue                         │            │
       │ bitrate = 100000              │            │
       │ hwdata                        │            │
       │                               │            │
       │ struct i2c_adapter adapter    │            │
       │ ┌───────────────────────────┐ │            │
       │ │ nr = 0                    │ │            │
       │ │                           │ │            │
       │ │ algo ─────────────────────┼─┼────┐       │
       │ │                           │ │    │       │
       │ │ dev                       │ │    │       │
       │ │ ├── parent ──► &pdev->dev │ │    │       │
       │ │ ├── bus ──► i2c_bus_type  │ │    │       │
       │ │ ├── of_node               │ │    │       │
       │ │ └── driver_data ──────────┼─┼────┼───────┘
       │ └───────────────────────────┘ │    │
       └───────────────────────────────┘    │
                                            ▼
                                struct i2c_algorithm
                                ┌────────────────────────┐
                                │ master_xfer            │
                                │   = i2c_imx_xfer       │
                                │                        │
                                │ functionality          │
                                │   = i2c_imx_func       │
                                └────────────────────────┘
```



如果从 `/sys` 文件系统的角度观察，在上述别名条件下，逻辑设备层次类似：

```
/sys/devices/
└── platform/
    └── soc/
        └── ...
            └── 21a0000.i2c/
                └── i2c-0/
                    └── 0-0068/
```

其中：

|设备名称|对应结构体|
|---|---|
|`21a0000.i2c`|`struct platform_device`|
|`i2c-0`|`struct i2c_adapter`|
|`0-0068`|`struct i2c_client`，对应 MPU6050|

实际路径还会受到板级设备树和内核版本的影响。

另外，`/dev/i2c-0` 则由 `i2c-dev` 字符设备接口提供，需要相应的内核配置和驱动支持。



我们可以将控制器的整个初始化过程浓缩为下面这段伪代码：

```
static int i2c_imx_probe(struct platform_device *pdev)
{
    /* 1. 获取平台设备资源 */
    irq = platform_get_irq(...);
    base = devm_platform_get_and_ioremap_resource(...);

    /* 2. 创建控制器上下文 */
    i2c_imx = devm_kzalloc(...);

    /* 3. 初始化adapter */
    i2c_imx->adapter.algo = &i2c_imx_algo;
    i2c_imx->adapter.dev.parent = &pdev->dev;
    i2c_imx->adapter.dev.of_node = pdev->dev.of_node;
    i2c_imx->adapter.nr = pdev->id;

    /* 4. 保存运行时上下文 */
    platform_set_drvdata(pdev, i2c_imx);
    i2c_set_adapdata(&i2c_imx->adapter, i2c_imx);

    /* 5. 初始化硬件 */
    devm_clk_get_enabled(...);
    request_irq(...);
    i2c_imx_set_clk(...);
    i2c_imx_reset_regs(...);

    /* 6. 注册到I2C子系统 */
    return i2c_add_numbered_adapter(&i2c_imx->adapter);
}
```

今天最需要理解的四个结构体：

|结构体|本质作用|谁来创建或定义|
|---|---|---|
|`platform_device`|描述 I2C 控制器这个硬件设备|OF Platform 框架|
|`platform_driver`|驱动 I2C 控制器硬件|SoC 厂商驱动|
|`imx_i2c_struct`|保存某个 I2C 控制器的完整运行时上下文|控制器驱动的 `probe()`|
|`i2c_adapter`|向 I2C Core 提供一条可用的 I2C 总线|内嵌于控制器上下文|

**现在，I2C1 控制器已经通过 platform 驱动完成了初始化，并且以 `i2c_adapter` 的身份向 Linux I2C 子系统提供了通信能力。**


注意，自始至终，我们的pdrv都只是把i2c1控制器当成了一个平台设备。


## 附：i2c_adapter注册到i2c core子系统详解

下面我觉得有必要仔细了解一下i2c core子系统，看看内部到底是如何管理cdev, i2c_adapter这些资源的，是如何向上提供ABI接口的。

><mark style="background:#fff88f"> i2c core这只是一个中间管理转发层，不涉及任何的硬件操作逻辑，只负责管理设备拓扑，任务转发这些</mark>


### i2c core源码目录
```
cd ~/LINUX/linux_kernel/linux-6.6.164/drivers/i2c
```

其中有几个重要的文件。

```
drivers/i2c/
│
├── i2c-core-base.c       # I2C核心框架
├── i2c-core-of.c         # 设备树相关操作
├── i2c-core-acpi.c       # ACPI相关操作
├── i2c-core-smbus.c      # SMBus协议支持
├── i2c-dev.c             # 用户空间字符设备接口
├── i2c-mux.c             # I2C多路复用
│
├── busses/
│   ├── i2c-imx.c         # NXP控制器驱动
│   ├── i2c-rk3x.c        # Rockchip控制器驱动
│   └── ...
│
└── ...
```

I2C Core 是 Linux 内核提供的一套通用 I2C **管理框架**，由多个源文件、全局数据结构和操作函数组成。

它主要负责以下工作：

- **管理**已经注册的 I2C **适配器**。
- **管理**挂载在各条 I2C 总线上的设备。
- **管理** I2C 设备驱动。
- 完成设备与驱动之间的匹配。
- 提供**统一的数据传输接口**。
- **管理**总线访问互斥、部分重试和超时机制。

我们可以将其抽象为：

```
                 Linux I2C Core
┌──────────────────────────────────────────────┐
│                                              │
│   i2c_bus_type          I2C总线类型           │
│                                              │
│   i2c_adapter_idr       适配器编号管理        │
│                                              │
│   i2c_register_adapter  适配器注册            │
│                                              │
│   i2c_new_client_device 从设备创建            │
│                                              │
│   i2c_register_driver   设备驱动注册          │
│                                              │
│   i2c_transfer          数据传输接口          │
│                                              │
└──────────────────────────────────────────────┘
            ▲               ▲             ▲
            │               │             │
       adapter0        adapter1      adapter2
            │               │             │
       I2C1硬件         I2C2硬件       I2C3硬件
```


其中，今天我们重点关注**两个全局数据结构**：

```
i2c_bus_type

i2c_adapter_idr
```


### 注册总线类型bus_type 
I2C Core 首先要向 Linux 注册**一种总线**

还记得我们之前自己编写的 `xbus_lab` 实验吗？

当时我们自己定义了：

```
struct bus_type xbus = {
    .name = "xbus",
    .match = xbus_match,
};
```

然后调用：

```
bus_register(&xbus);
```

Linux 的 I2C 子系统也要完成完全相同的工作。

> platform_bus也算是一个总线类型，只不过他是全局唯一，就一个，i2c也算是一个**总线类型**，所以也是唯一的，但是他会有多个总线适配器实例，也就是adapter


##### 定义 i2c_bus_type

```
struct bus_type i2c_bus_type = {
    .name       = "i2c",
    .match      = i2c_device_match,
    .probe      = i2c_device_probe,
    .remove     = i2c_device_remove,
    .shutdown   = i2c_device_shutdown,
};

EXPORT_SYMBOL_GPL(i2c_bus_type);
```

**这就是 Linux 设备模型中的 I2C 总线类型**。

| 成员          | 功能               |
| ----------- | ---------------- |
| `.name`     | 总线名称             |
| `.match`    | 判断 I2C 设备与驱动是否匹配 |
| `.probe`    | 匹配成功后执行设备探测      |
| `.remove`   | 设备解绑时执行清理        |
| `.shutdown` | 系统关闭时执行相关操作      |
##### 注册 i2c_bus_type类型实例对象
源码位置：

```
drivers/i2c/i2c-core-base.c:2116
```

简化后：

```c
static int __init i2c_init(void)
{
    int retval;

    ...

    retval = bus_register(&i2c_bus_type);

    if (retval)
        return retval;

    is_registered = true;

    ...

    return 0;
}
```

注册完成之后，内核就建立了 I2C 对应的总线管理结构，并且在 sysfs 中创建相应目录。

```
/sys/bus/i2c/
├── devices/
├── drivers/
├── drivers_autoprobe
├── drivers_probe
└── uevent
```

这里和你之前的 `xbus` 实验是一样的。



##### 区分总线类型实例，和适配器实例

```
struct bus_type i2c_bus_type;
```

与：

```
struct i2c_adapter;
```

假设 i.MX6ULL 启用了四个 I2C 控制器。

那么内核中的关系是：

```
                   i2c_bus_type
                 struct bus_type
                         │
        ┌──────────┬─────┴─────┬──────────┐
        │          │           │          │
        ▼          ▼           ▼          ▼
    adapter0   adapter1    adapter2   adapter3
        │          │           │          │
      I2C1       I2C2        I2C3       I2C4
```

|数据结构|含义|本例数量|
|---|---|--:|
|`i2c_bus_type`|Linux 设备模型中的 I2C 总线类型|1|
|`i2c_adapter`|一条可独立使用的逻辑 I2C 总线|4|
|`imx_i2c_struct`|一个 i.MX 控制器的运行时上下文|4|

所有 I2C 控制器共享同一个 `i2c_bus_type`。

每个控制器则拥有自己的 `i2c_adapter` 实例。

**这是理解整个 I2C 子系统的第一个关键点。**



### 管理adapter
这里引入一个之前我们没有详细学习过的内核数据结构：

**IDR（ID Radix Tree）整数 ID 映射机制。**

源码位置：

```
drivers/i2c/i2c-core-base.c:64
```

```
static DEFINE_IDR(i2c_adapter_idr);
```

这是一个**全局的 IDR 实例**。

<mark style="background:#fff88f">你暂时可以将它理解为一个由内核维护的整数到指针的映射表，同时具备分配整数 ID 的能力</mark>。

```
int ID  ─────────►  void *对象地址
```

例如：

```
                i2c_adapter_idr
             ┌───────────────────┐
             │                   │
             │ ID 0 ─────────────┼───► adapter0
             │                   │
             │ ID 1 ─────────────┼───► adapter1
             │                   │
             │ ID 2 ─────────────┼───► adapter2
             │                   │
             │ ID 3 ─────────────┼───► adapter3
             │                   │
             └───────────────────┘
```

以后内核只需要知道 I2C 总线编号，就可以通过这个映射表找到对应的 `i2c_adapter` 实例。

**约等于cdev_map及其分配方法**

```
字符设备                              I2C适配器

cdev_map                            i2c_adapter_idr
┌──────────────────┐                ┌──────────────────┐
│ (240,0) ─► cdev0 │                │ 0 ─► adapter0   │
│ (240,1) ─► cdev1 │                │ 1 ─► adapter1   │
│ (240,2) ─► cdev2 │                │ 2 ─► adapter2   │
└──────────────────┘                └──────────────────┘
```

虽然底层使用的数据结构不同，但是这里的设计思想很相似。

<mark style="background:#fff88f">都是通过一个唯一的编号找到对应的内核对象。</mark>


### adapter注册到i2c core子系统的注册流程`i2c_register_adapter`

回到我们的原厂驱动i2c-imx.c，probe最后，会把adapter注册到i2c core中去

```
drivers/i2c/busses/i2c-imx.c:1592
```

```
ret = i2c_add_numbered_adapter(&i2c_imx->adapter);
```

进入 I2C Core。

源码位置：

```
drivers/i2c/i2c-core-base.c:1710
```

```
int i2c_add_numbered_adapter(
    struct i2c_adapter *adap)
{
    if (adap->nr == -1)
        return i2c_add_adapter(adap);

    return __i2c_add_numbered_adapter(adap);
}
```

这里有两种情况。

```
          i2c_add_numbered_adapter()
                       │
                adap->nr == -1 ?
                       │
              ┌────────┴────────┐
              │                 │
             YES                NO
              │                 │
              ▼                 │
       i2c_add_adapter()         │
              │                 │
       查询设备树aliases         │
              │                 │
       ┌──────┴──────┐          │
       │             │          │
    找到编号       未找到编号      │
       │             │          │
       │          动态分配ID     │
       └─────────────┼──────────┘
                     │
                     ▼
             注册 i2c_adapter
```


#### 根据设备树 aliases 获取编号

```
aliases {
    i2c0 = &i2c1;
    i2c1 = &i2c2;
    i2c2 = &i2c3;
    i2c3 = &i2c4;
};
```

在 `i2c_add_adapter()` 内部：

```
if (dev->of_node) {

    id = of_alias_get_id(dev->of_node, "i2c");

    if (id >= 0) {
        adapter->nr = id;

        return __i2c_add_numbered_adapter(adapter);
    }
}
```

对于 I2C1，假设最终设备树保留了以上别名：

```
adapter->nr = 0;
```

#### 将总线编号注册到 IDR

```
drivers/i2c/i2c-core-base.c:1634
```

```c
static int __i2c_add_numbered_adapter(
    struct i2c_adapter *adap)
{
    int id;

    mutex_lock(&core_lock);

    id = idr_alloc(
        &i2c_adapter_idr,
        NULL,
        adap->nr,
        adap->nr + 1,
        GFP_KERNEL
    );

    mutex_unlock(&core_lock);

    if (WARN(id < 0, "couldn't get idr"))
        return id == -ENOSPC ? -EBUSY : id;

    return i2c_register_adapter(adap);
}
```

注意这一句：

```
idr_alloc(&i2c_adapter_idr,
          NULL,
          adap->nr,
          adap->nr + 1,
          GFP_KERNEL);
```

它的参数含义为：

| 参数                 | 含义              |
| ------------------ | --------------- |
| `&i2c_adapter_idr` | 使用哪个 IDR        |
| `NULL`             | 当前预留位置中保存的指针    |
| `adap->nr`         | 允许分配的起始编号       |
| `adap->nr + 1`     | 允许分配的结束编号，不包含该值 |
| `GFP_KERNEL`       | 内存分配标志          |

假设：

```
adap->nr = 0;
```

那么实际执行的就是：

```
idr_alloc(&i2c_adapter_idr, NULL, 0, 1, GFP_KERNEL);
```

允许分配的编号范围为 `[0,1)`，也就是只能分配编号0。

执行成功之后：

```
            i2c_adapter_idr
          ┌───────────────────┐
          │ ID 0 ───► NULL    │  已预留
          └───────────────────┘
```

注意，**这时候只是把编号0预留了，还没有将真正的 adapter 指针放进去。**

如果此时另一个控制器也想注册编号0，就会发生编号冲突。

这里与我们之前的：

```
alloc_chrdev_region();
```

在设计思路上也非常相似，都是先申请编号资源。


#### 真正进入 i2c_register_adapter

##### 检查adapter

<mark style="background:#fff88f">这边就是对adapter实例，进行一系列的检查，看看你有么有完成</mark>
- i2c类型实例的构建
- adapter名字有没有
- algo的操作方法原厂有没有指定好
- ...
![[Pasted image 20261219151411.png]]


![[Pasted image 20261219151432.png]]


##### 初始化总线锁

每个adapter持有一把锁，这就体现了这种管理子系统的设计理念了，因为他是给上层各个进程服务的。

```c
if (!adap->lock_ops)
    adap->lock_ops = &i2c_adapter_lock_ops;

adap->locked_flags = 0;

rt_mutex_init(&adap->bus_lock);
rt_mutex_init(&adap->mux_lock);

mutex_init(&adap->userspace_clients_lock);

INIT_LIST_HEAD(&adap->userspace_clients);
```
![[Pasted image 20261219151655.png]]![[Pasted image 20261219151703.png]]

##### 设置默认超时时间

```
if (adap->timeout == 0)
    adap->timeout = HZ;
```

如果控制器驱动没有指定超时时间，核心层将这个参数设为 `HZ`，即一秒对应的 jiffies 数量。

这个参数会参与核心层的重试期限控制，具体硬件传输的等待和超时还需要控制器驱动负责。


#### 初始化 adapter 内嵌的 device

```c
res = dev_set_name(
    &adap->dev,
    "i2c-%d",
    adap->nr
);

adap->dev.bus = &i2c_bus_type;
adap->dev.type = &i2c_adapter_type;
device_initialize(&adap->dev);
```

可以看到，dev里面主要是一些总线-设备-驱动这些关系性质的信息

指定了：
- device节点名字
- 总线类型实例
- 适配器类型实例

因此就形成了：

```
struct platform_device
┌───────────────────────────┐
│ dev                       │
│ ├── bus ──────────────────┼──► platform_bus_type
│ ├── driver ───────────────┼──► i2c_imx_driver.driver
│ └── driver_data           │
└───────────────────────────┘
             ▲
             │
             │ parent
             │
struct i2c_adapter
┌───────────────────────────┐
│ nr = 0                    │
│ algo                      │
│                           │
│ dev                       │
│ ├── parent ───────────────┼──► &pdev->dev
│ ├── bus ──────────────────┼──► i2c_bus_type
│ ├── type                  │
│ └── driver_data           │
└───────────────────────────┘
```

这里非常有意思。

I2C 控制器作为硬件设备，挂载在 platform 总线上。

它<mark style="background:#fff88f">向 Linux 提供的 I2C 适配器</mark>，则作为**一个设备挂载在 I2C 总线类型下**。

这两个设备通过 `parent` 建立父子关系。

![[Pasted image 20261219152211.png|605]]

![[Pasted image 20261219152301.png|631]]

> 设备类型实例，是一个实例


<mark style="background:#fff88f">最后就是device_initialize(), 这个就主要负责/sys/device下面的各个节点的拓扑关系的建立</mark>

```
device_initialize(&adap->dev);
```

这个函数负责初始化设备模型所需要的基础设施，包括：

- 初始化内嵌的 `kobject`。
- 初始化设备引用计数。
- 初始化相关锁。
- 初始化设备资源管理结构。
- 初始化设备电源管理相关状态。

到这里，`adapter` 已经具备了作为一个 Linux 设备进行注册的基础条件。

#### adapter 指针写入 IDR

源码位置：

```
drivers/i2c/i2c-core-base.c:1559
```

```
mutex_lock(&core_lock);

idr_replace(
    &i2c_adapter_idr,
    adap,
    adap->nr
);

mutex_unlock(&core_lock);
```

还记得刚刚预留的编号吗？

注册之前：

```
       i2c_adapter_idr
     ┌─────────────────┐
     │ 0 ───► NULL     │
     └─────────────────┘
```

现在执行：

```
idr_replace(&i2c_adapter_idr, adap, 0);
```

执行之后：

```
      i2c_adapter_idr
    ┌─────────────────┐
    │ 0 ──────────────┼─────────┐
    └─────────────────┘         │
                                │
                                ▼
                    struct imx_i2c_struct
                    ┌────────────────────────┐
                    │                        │
                    │ struct i2c_adapter     │
                    │ ┌────────────────────┐ │
                    │ │ nr = 0             │ │
                    │ │ algo               │ │
                    │ │ dev                │ │
                    │ └────────────────────┘ │
                    │                        │
                    │ base                   │
                    │ clk                    │
                    │ queue                  │
                    │ ...                    │
                    └────────────────────────┘
```

IDR 保存的是内嵌的 `adapter` 成员地址：

```
&i2c_imx->adapter
```

I2C Core 从此就能够根据总线编号找到这个适配器了。


<mark style="background:#40a9ff">以后如何利用 IDR 找到 adapter？</mark>

Linux 专门提供了一个 API。

```
struct i2c_adapter *i2c_get_adapter(int nr);
```

源码位置：

```
drivers/i2c/i2c-core-base.c:2644
```

```
struct i2c_adapter *i2c_get_adapter(int nr)
{
    struct i2c_adapter *adapter;

    mutex_lock(&core_lock);

    adapter = idr_find(&i2c_adapter_idr, nr);

    if (!adapter)
        goto exit;

    if (try_module_get(adapter->owner))
        get_device(&adapter->dev);
    else
        adapter = NULL;

exit:
    mutex_unlock(&core_lock);

    return adapter;
}
```

你看，最终就是通过：

```
idr_find(&i2c_adapter_idr, nr);
```

从 IDR 当中找回对应的适配器实例。

例如我们可以在内核代码中这样使用：

```
struct i2c_adapter *adap;

adap = i2c_get_adapter(0);

if (!adap)
    return -ENODEV;

pr_info("adapter name: %s\n", adap->name);

/* 使用adapter */

/* 释放本次获取的引用 */
i2c_put_adapter(adap);
```

<mark style="background:#40a9ff">这就类似于之前字符设备框架中的</mark>：（cdev是在cdev_map中管理的）

```
kobj_lookup(cdev_map, inode->i_rdev, &idx);
```

你现在应该已经能发现 Linux 内核中很多框架都有相似的管理方式。

#### 最后一步 device_add

现在进入：

```
res = device_add(&adap->dev);
```

前面的 `idr_replace()` 是将 adapter 加入 I2C Core 的编号管理体系。

这里的 `device_add()` 则是**将 adapter 加入 Linux 的通用设备模型**。

`device_add()` 内部有几个关键操作。

```
int device_add(struct device *dev)
{
    ...

    kobject_add(&dev->kobj, ...);

    ...

    bus_add_device(dev);

    ...

    bus_probe_device(dev);

    ...

    klist_add_tail(
        &dev->p->knode_parent,
        &parent->p->klist_children
    );

    ...
}
```

##### 第一个作用：建立 sysfs 设备目录

`kobject_add()` 会将设备加入 kobject 层次结构。

按照前面设置的：

```
adap->dev.parent = &pdev->dev;
```

在 i.MX6ULL 上，预期会形成类似：

```
/sys/devices/
└── platform/
    └── soc/
        └── ...
            └── 21a0000.i2c/
                └── i2c-0/
```

其中：

```
21a0000.i2c    platform_device
i2c-0          i2c_adapter
```

这里体现的是设备之间的父子关系。





##### 第二个作用：将设备加入 I2C 总线的设备链表
进一步进入：

```
drivers/base/bus.c:504
```

```
int bus_add_device(struct device *dev)
```

其中有这样一条非常关键的语句。

第550行：

```
klist_add_tail(
    &dev->p->knode_bus,
    &sp->klist_devices
);
```

这里的 `sp` 是与当前 `bus_type` 关联的 `struct subsys_private` 实例。

因此 Linux 的通用设备模型内部又建立了下面的关系：

```
             i2c_bus_type
             struct bus_type
                    │
                    │ 关联
                    ▼
          struct subsys_private
          ┌──────────────────────────┐
          │                          │
          │ klist_devices            │
          │       │                  │
          │       ├── adapter0.dev   │
          │       ├── adapter1.dev   │
          │       ├── adapter2.dev   │
          │       └── adapter3.dev   │
          │                          │
          │ klist_drivers            │
          │       ├── ...            │
          │       └── ...            │
          └──────────────────────────┘
```

准确地说，链表中挂入的是每个设备私有结构体中的 `knode_bus` 节点。

这时候你可能又要问：

> 前面已经有了 `i2c_adapter_idr`，为什么这里还要维护一个设备链表？

因为它们服务于不同的管理需求。

|数据结构|所属框架|作用|
|---|---|---|
|`i2c_adapter_idr`|I2C Core|根据编号快速查找 adapter|
|`klist_devices`|Linux 设备模型|管理和遍历总线上的所有设备|
|`klist_children`|Linux 设备模型|管理某个父设备拥有的子设备|
|`klist_drivers`|Linux 设备模型|管理注册到总线上的驱动|

**同一个 adapter 实例，可以同时被多个数据结构管理。**




##### 第三个作用：在 `/sys/bus/i2c/devices/` 下建立链接

同样在 `bus_add_device()` 中：

```
sysfs_create_link(
    &sp->devices_kset->kobj,
    &dev->kobj,
    dev_name(dev)
);
```

于是又形成：

```
/sys/bus/i2c/devices/
├── i2c-0 ──► /sys/devices/.../21a0000.i2c/i2c-0
├── i2c-1 ──► ...
├── i2c-2 ──► ...
└── i2c-3 ──► ...
```

我刚刚在你的服务器上实际检查了一下。

```
cd /sys/bus/i2c/devices/i2c-0

pwd -P
```

实际输出：

```
/sys/devices/pci0000:00/0000:00:1f.4/i2c-0
```

你甚至可以直接在自己的服务器上观察到这个关系。

```
Intel PCI 控制器设备
        │
        └── i2c-0
               │
               └── subsystem ──► /sys/bus/i2c
```

i.MX6ULL 上的控制器通过 platform 总线管理，而你<mark style="background:#fff88f">服务器上的这个控制器通过 PCI 总线管理</mark>。

两种硬件最终都注册为相同的 `i2c_adapter` 类型。

这也体现了 Linux I2C Core 对不同硬件架构的统一抽象

> 总线挂总线











#### 自动创建挂载在 adapter 下面的 I2C 设备


```
of_i2c_register_devices(adap);
```

到这里，I2C 控制器的 adapter 已经注册好了。

<mark style="background:#fff88f">接下来，I2C Core 开始查看这条总线上挂载了哪些外部设备</mark>。

还记得之前**原厂控制器驱动执行过的这条语句吗**？

> 原来驱动运行时资源里面带上了设备树节点信息，就是给这里用的，用来直接创建从机设备的



```
i2c_imx->adapter.dev.of_node = pdev->dev.of_node;
```

现在就派上用场了。

```
adapter
  │
  └── dev.of_node
          │
          ▼
     i2c@21a0000
          │
          ├── clock-frequency
          ├── pinctrl-0
          ├── status
          │
          └── i2c_mpu6050@68
                  │
                  ├── compatible = "fire,i2c_mpu6050"
                  └── reg = <0x68>
```


进入：

```
drivers/i2c/i2c-core-of.c:85
```

简化后如下：

```
void of_i2c_register_devices(
    struct i2c_adapter *adap)
{
    struct device_node *bus, *node;
    struct i2c_client *client;

    if (!adap->dev.of_node)
        return;

    bus = of_get_child_by_name(
        adap->dev.of_node,
        "i2c-bus"
    );

    if (!bus)
        bus = of_node_get(adap->dev.of_node);

    for_each_available_child_of_node(bus, node) {

        ...

        client = of_i2c_register_device(
            adap,
            node
        );

        ...
    }

    of_node_put(bus);
}
```

核心就是这一个循环：

```
for_each_available_child_of_node(bus, node)
```

遍历设备树中当前总线下所有可用的子节点。

假设你的设备树是这样写的：

```
&i2c1 {
    status = "okay";

    mpu6050@68 {
        compatible = "fire,i2c_mpu6050";
        reg = <0x68>;
    };

    oled@3c {
        compatible = "example,oled";
        reg = <0x3c>;
    };

    eeprom@50 {
        compatible = "example,eeprom";
        reg = <0x50>;
    };
};
```

那么 Linux 就会依次尝试创建三个 `i2c_client`。

```
                 struct i2c_adapter
                       i2c-0
                         │
          ┌──────────────┼──────────────┐
          │              │              │
          ▼              ▼              ▼
     i2c_client     i2c_client     i2c_client
     ┌─────────┐    ┌─────────┐    ┌─────────┐
     │ MPU6050 │    │ OLED    │    │ EEPROM  │
     │ 0x68    │    │ 0x3C    │    │ 0x50    │
     └─────────┘    └─────────┘    └─────────┘
```

> 所以开始**创建了3个从机设备**

在创建 `i2c_client` 的过程中，**内核又会建立以下关系**：
```
	client->adapter = adap;
	client->dev.parent = &adap->dev;
	client->dev.bus = &i2c_bus_type;
	client->dev.type = &i2c_client_type;
```

这些关系你下一节会详细学习。

这里要注意一个细节：**根据设备树创建 `i2c_client`，属于软件实例化过程**，<mark style="background:#fff88f">并不意味着内核已经通过硬件通信确认了 MPU6050 真实存在</mark>。后续**设备驱动**可以在 `probe()` 中**读取芯片 ID 进行验证**


### 总结

我们来画一张完整的关系图。

假设有两条 I2C 总线，每条总线上分别挂载了两个设备。

```
                   Linux I2C Core
┌─────────────────────────────────────────────────────────┐
│                                                         │
│   i2c_adapter_idr                  i2c_bus_type           │
│   ┌──────────────┐                 ┌──────────────────┐   │
│   │ 0 ─► adap0   │                 │ name = "i2c"     │   │
│   │ 1 ─► adap1   │                 │ match            │   │
│   └──────────────┘                 │ probe            │   │
│                                    │ remove           │   │
│                                    └────────┬─────────┘   │
│                                             │            │
│                                    subsys_private        │
│                                    ├── klist_devices     │
│                                    │   ├── i2c-0         │
│                                    │   ├── i2c-1         │
│                                    │   ├── 0-0068        │
│                                    │   ├── 0-003c        │
│                                    │   ├── 1-0050        │
│                                    │   └── 1-0068        │
│                                    │                     │
│                                    └── klist_drivers     │
│                                        ├── mpu6050_drv   │
│                                        ├── oled_drv      │
│                                        └── eeprom_drv    │
└─────────────────────────────────────────────────────────┘
```

如果从设备之间的父子关系来看：

```
                        platform_bus_type
                         │             │
                         ▼             ▼
                    I2C1控制器      I2C2控制器
                   platform_dev    platform_dev
                         │             │
                         ▼             ▼
                     adapter0       adapter1
                      i2c-0          i2c-1
                     /     \         /     \
                    /       \       /       \
                   ▼         ▼     ▼         ▼
                MPU6050    OLED  EEPROM    MPU6050
                0-0068   0-003c  1-0050    1-0068
```

这里你又可以发现一个重要的事情。

为什么两个 MPU6050 都可以使用 `0x68` 这个从机地址？

因为它们分别挂载在不同的 I2C 总线上。

```
adapter0 + 0x68  → 第一个MPU6050

adapter1 + 0x68  → 第二个MPU6050
```

Linux 使用适配器和从机地址共同确定这里的目标设备。


### 注册完成后，从上到下，数据是如何发送的

当 MPU6050 驱动需要访问硬件时，它已经可以从自己的 `i2c_client` 中获得 adapter。

```
struct i2c_adapter *adap = client->adapter;
```

然后构造传输信息：

```
struct i2c_msg msg;

msg.addr = client->addr;

msg.flags = 0;

msg.buf = buf;

msg.len = 2;
```

调用：

```
i2c_transfer(adap, &msg, 1);
```

此时就可以通过我们注册好的 adapter 找到底层控制器驱动。

```
            MPU6050驱动
                 │
           client->adapter
                 │
                 ▼
            i2c_transfer()
                 │
                 ├── 获取总线锁
                 │
                 ▼
           __i2c_transfer()
                 │
                 ▼
       adap->algo->master_xfer()
                 │
                 ▼
           i2c_imx_xfer()
                 │
                 ▼
       i2c_get_adapdata(adap)
                 │
                 ▼
       struct imx_i2c_struct
                 │
                 ├── base
                 ├── clk
                 ├── queue
                 └── ...
                 │
                 ▼
         访问I2C控制器寄存器
                 │
                 ▼
             SCL / SDA
                 │
                 ▼
              MPU6050
```

正常情况下，已经持有 `i2c_client` 的设备驱动`i2c_driver`可以直接使用 `client->adapter`，每次通信都无需重新通过 IDR 查找一次。

<mark style="background:#40a9ff">最后总结：注册 adapter 本质上完成了什么？</mark>

回到你的问题，可以将整个过程总结成以下几个步骤。

```
i2c_add_numbered_adapter()
        │
        ├── 1. 获取或分配总线编号
        │
        ├── 2. 在IDR中预留编号
        │
        ▼
i2c_register_adapter()
        │
        ├── 3. 检查adapter是否合法
        │
        ├── 4. 初始化总线锁、超时等
        │
        ├── 5. 初始化adapter内嵌的device
        │
        ├── 6. 在IDR中保存adapter地址
        │
        ├── 7. device_add()
        │       ├── 创建sysfs目录
        │       ├── 加入总线设备链表
        │       └── 建立父子设备关系
        │
        ├── 8. 初始化总线恢复等机制
        │
        ├── 9. 遍历设备树创建i2c_client
        │
        └── 10. 通知已有驱动进行必要的设备检测
```









# 









---



