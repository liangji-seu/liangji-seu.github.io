> **从一次读寄存器理解整个 I2C 子系统。** MPU6050 驱动拿到 `client` 后，只需要给出从机地址、寄存器号和读写顺序。它能找到正确的控制器，靠的是注册时已经建立的 `client->adapter->algo` 这条指针链。

以 **Linux 6.6.164、i.MX6ULL 的 I2C1、MPU6050** 为例。假设板级设备树沿用 `i2c0 = &i2c1`，MPU6050 的 AD0 接地。下面的行号对应服务器 `~/LINUX/linux_kernel/linux-6.6.164`。除第五节的外设模块外，代码均为节选或简化流程。

相关笔记　[[Linux-i2c复习|裸机时序与仲裁]] · [[Linux-i2c子系统|控制器与 adapter 注册详解]] · [[Linux-设备模型-复习|设备模型与链表]]

# 一、先看两次 probe 和一次传输

```text
设备树中的 i2c@21a0000
  └─ platform_device                    SoC 内部的 I2C1 控制器
       └─ 匹配 platform_driver
            └─ i2c_imx_probe(pdev)      第一次 probe，配置控制器
                 └─ 注册 i2c_adapter    这条总线在 Linux 中叫 i2c-0
                      └─ 遍历子节点 i2c_mpu6050@68
                           └─ 创建 i2c_client，设备名 0-0068
                                └─ 匹配 i2c_driver
                                     └─ mpu_probe(client)  第二次 probe，验证芯片

mpu_probe() 读取 WHO_AM_I
  └─ i2c_transfer(client->adapter, msgs, 2)
       └─ I2C Core 加锁、检查、分发
            └─ adapter->algo->master_xfer()
                 └─ i2c_imx_xfer() → 控制器寄存器 → SCL / SDA → MPU6050
```

**注册时从控制器找到它下面的外设，通信时从外设沿指针找到控制器。** 两次 `probe()` 由不同总线负责。若外设驱动已经就绪，第二次 `probe()` 甚至可能在第一次 `probe()` 返回前发生。

| 对象 | 谁创建或提供 | 它回答的问题 |
|---|---|---|
| `platform_device` | OF Platform 根据控制器节点创建 | 控制器寄存器、中断、时钟在哪里？ |
| `platform_driver` | i.MX 控制器驱动 | 怎样初始化这一类控制器？ |
| `i2c_adapter` | 控制器驱动构造，I2C Core 注册 | 走哪条总线？ |
| `i2c_algorithm` | 控制器驱动提供的回调表 | 这条总线怎样完成传输？ |
| `i2c_client` | I2C Core 根据外设节点创建 | 这条总线上的哪个地址？ |
| `i2c_driver` | MPU6050 等外设驱动 | 芯片有哪些寄存器？数据怎么解释？ |

# 二、控制器如何从 platform 设备提供一条 I2C 总线

## 2.1 同一棵设备树，两层 reg

`arch/arm/boot/dts/nxp/imx/imx6ul.dtsi:942` 定义了控制器。下方分别节选 SoC 描述和板级配置，省略其他节点及引脚组定义。

```dts
/* SoC 级 */
i2c1: i2c@21a0000 {
    #address-cells = <1>;
    #size-cells = <0>;
    compatible = "fsl,imx6ul-i2c", "fsl,imx21-i2c";
    reg = <0x021a0000 0x4000>;
    interrupts = <GIC_SPI 36 IRQ_TYPE_LEVEL_HIGH>;
    clocks = <&clks IMX6UL_CLK_I2C1>;
    status = "disabled";
};

/* 板级 */
&i2c1 {
    pinctrl-names = "default";
    pinctrl-0 = <&pinctrl_i2c1>;
    clock-frequency = <100000>;
    status = "okay";

    i2c_mpu6050@68 {
        compatible = "fire,i2c_mpu6050";
        reg = <0x68>;
    };
};
```

| 数值 | 谁使用 | 含义 |
|---|---|---|
| `0x021a0000 0x4000` | platform 控制器驱动 | CPU 访问控制器的物理基址与长度 |
| `0x68` | I2C Core 和控制器驱动 | 总线上的 7 位从机地址 |
| `0x75` | MPU6050 驱动 | 芯片内部的 `WHO_AM_I` 寄存器号，来自芯片手册 |
| `0x68` | MPU6050 驱动 | 本例期望读到的身份值，恰好和从机地址相同 |

父节点的 `#address-cells = <1>`、`#size-cells = <0>` 规定子节点用一个 cell 表示地址，不附加长度。`@68` 是节点名的一部分，解析从机地址时内核读取 `reg`。

## 2.2 从 i2c-imx.ko 到 i2c_imx_probe()

这里按设备先注册、模块后加载的顺序追踪。OF Platform 先为启用的控制器创建 `pdev`。编译为模块时，`subsys_initcall(i2c_adap_imx_init)` 对应模块初始化入口，内建时则按启动阶段运行。

```text
i2c_adap_imx_init()                              i2c-imx.c:1695
  └─ platform_driver_register(&i2c_imx_driver)
       └─ driver_register() → bus_add_driver() → driver_attach()
            └─ 遍历 platform 总线上的设备
                 └─ platform_match() 匹配 "fsl,imx6ul-i2c"
                      └─ really_probe()
                           ├─ device_set_driver()  设置 dev.driver
                           ├─ pinctrl_bind_pins()  本例选定 default 引脚状态
                           └─ platform_probe() → i2c_imx_probe(pdev)
```

`dev.driver` 在探测期间指向正在尝试的驱动，探测成功后完成绑定。`dev.driver_data` 由驱动自己填写，保存该设备实例的运行时数据。同一个驱动能匹配多个控制器，每个控制器有自己的一份数据。

## 2.3 probe 申请什么，保存在哪里

`drivers/i2c/busses/i2c-imx.c:200,1498`。`struct imx_i2c_struct` **内嵌**一个 `struct i2c_adapter`。给上下文分配内存时，适配器的空间也已经分配好。下方用 `ctx` 代指源码中的 `i2c_imx`。

```c
irq = platform_get_irq(pdev, 0);
base = devm_platform_get_and_ioremap_resource(pdev, 0, &res);
ctx = devm_kzalloc(&pdev->dev, sizeof(*ctx), GFP_KERNEL);

ctx->hwdata = device_get_match_data(&pdev->dev);
ctx->base = base;
ctx->adapter.owner = THIS_MODULE;
ctx->adapter.algo = &i2c_imx_algo;
ctx->adapter.dev.parent = &pdev->dev;
ctx->adapter.dev.of_node = pdev->dev.of_node;
ctx->adapter.nr = pdev->id;

ctx->clk = devm_clk_get_enabled(&pdev->dev, NULL);
init_waitqueue_head(&ctx->queue);

i2c_set_adapdata(&ctx->adapter, ctx);
platform_set_drvdata(pdev, ctx);
```

随后驱动启用运行时电源管理，调用 `request_irq(..., ctx)`，读取 `clock-frequency`，计算分频值、复位寄存器、准备总线恢复，最后调用 `i2c_add_numbered_adapter(&ctx->adapter)`。

**为何同一个 ctx 要保存两次？** 不同回调拿到的参数不同。中断还有单独的入口。

| 回调拿到的参数 | 注册时保存的位置 | 回调中如何找回 `ctx` |
|---|---|---|
| 控制器卸载时的 `pdev` | `pdev->dev.driver_data` | `platform_get_drvdata(pdev)` |
| 传输时的 `adap` | `adap->dev.driver_data` | `i2c_get_adapdata(adap)` |
| 中断处理时的 `dev_id` | `request_irq()` 最后一个参数 | `ctx = dev_id` |

`devm_kzalloc()` 将内存纳入设备资源管理，`*_set_*data()` 只保存指针。`request_irq()` 在这个驱动中由 `free_irq()` 配对释放。

# 三、adapter 注册与通用设备模型

## 3.1 一种总线类型，多条总线实例

I2C Core 初始化时调用一次 `bus_register(&i2c_bus_type)`。每增加一条 I2C 总线，就注册一个 `i2c_adapter`。所有适配器和外设都可以挂在同一个 `i2c_bus_type` 下，靠 `dev.type` 区分。

```text
i2c_add_numbered_adapter(adap)
  ├─ nr 已指定 → 尝试保留该编号
  └─ nr == -1 → i2c_add_adapter()
                  ├─ 优先取 /aliases 中的 i2c 编号
                  └─ 没有别名时动态分配
                   ↓
i2c_register_adapter(adap)                       i2c-core-base.c:1509
  ├─ 检查 name、algo，设置总线锁和默认超时
  ├─ dev_set_name(..., "i2c-%d", nr)
  ├─ dev.bus = &i2c_bus_type，dev.type = &i2c_adapter_type
  ├─ device_initialize(&adap->dev)
  ├─ idr_replace(...)          建立编号 → adapter 的索引
  ├─ device_add(&adap->dev)    加入通用设备模型
  ├─ 运行时电源管理、总线恢复等
  └─ of_i2c_register_devices(adap)  处理设备树子节点
```

`imx6ul.dtsi:29` 中 `i2c0 = &i2c1` 解释了为什么硬件叫 **I2C1**，这里 Linux 设备却叫 **i2c-0**。其他内核代码可用 `i2c_get_adapter(0)` 按编号取得引用，用完后 `i2c_put_adapter()`。外设驱动已有 `client->adapter`，每次传输无需再按编号查找。

## 3.2 device_initialize 和 device_add 分别做了什么

`drivers/base/core.c:3858` 中的封装只有两步。

```c
int device_register(struct device *dev)
{
    device_initialize(dev);
    return device_add(dev);
}
```

| 阶段 | 内核具体做了什么 | 此时能看到什么 |
|---|---|---|
| `device_initialize()` | 初始化 `kobject`、初始引用计数 1、锁、`devres_head`、电源管理及设备依赖链表 | 对象可以管理引用，尚未发布到 sysfs |
| `device_add()` | 准备 `dev->p`，确定父对象，`kobject_add()` 创建目录，建立属性和总线链接，发出事件，尝试匹配驱动，加入父设备及可选 class 的链表 | 设备已注册，即使暂时没有驱动也可以存在 |

适配器分两步调用，便于中间安装编号索引。后面创建 `client` 时直接用 `device_register()`。同一个设备对象上只走一遍这个初始化过程。

```text
同一个 client->dev
  ├─ kobj                  → /sys/devices/.../21a0000.i2c/i2c-0/0-0068
  ├─ p->knode_bus          → I2C 总线的 klist_devices
  ├─ p->knode_parent       → i2c-0 的 dev.p->klist_children
  ├─ p->knode_driver       → 成功绑定后，驱动的 klist_devices
  └─ driver_data           → MPU6050 驱动保存的私有上下文
```

`dev->p` 指向设备模型内部的 `device_private`。`/sys/bus/i2c/devices/0-0068` 是指向上述设备目录的符号链接。可选的 `/dev/i2c-0` 由 `i2c-dev` 提供，创建 `client` 本身不会生成 `/dev/0-0068`。

# 四、子节点怎样成为 i2c_client

## 4.1 从设备树取出外设信息

控制器驱动设置的 `adap->dev.of_node = pdev->dev.of_node` 在这里派上用场。I2C Core 从控制器节点往下找，知道哪些外设属于这条总线。

```text
of_i2c_register_devices(adap)                     i2c-core-of.c:85
  ├─ 没有 of_node 就结束这条 OF 路径
  ├─ 优先找名为 i2c-bus 的子节点，否则使用控制器节点
  └─ for_each_available_child_of_node()
       ├─ 跳过已标记 OF_POPULATED 的节点，避免重复创建
       └─ of_i2c_register_device(adap, node)
            ├─ of_i2c_get_board_info()           解析成临时的 i2c_board_info
            └─ i2c_new_client_device()           分配并注册长期存在的 client
```

本例 `compatible = "fire,i2c_mpu6050"` 经 `of_alias_from_compatible()` 得到 `info.type = "i2c_mpu6050"`，`reg` 得到 `info.addr = 0x68`。完整的 `compatible` 仍保存在外设节点中供 OF 匹配。这里取名称与前面用 `/aliases` 分配总线编号是两件事。

## 4.2 两条指针为什么都指向适配器

`drivers/i2c/i2c-core-base.c:957–1015` 中，Core 分配 `client`，检查地址是否合法、是否已被占用，建立以下关系。

```c
client->adapter = adap;
client->addr = info->addr;
strscpy(client->name, info->type, sizeof(client->name));

client->dev.parent = &adap->dev;
client->dev.bus = &i2c_bus_type;
client->dev.type = &i2c_client_type;
client->dev.of_node = of_node_get(info->of_node);

i2c_dev_set_name(adap, client, info);
status = device_register(&client->dev);
```

- `client->adapter` 供 **I2C 传输** 使用，能找到总线锁和 `algo`。
- `client->dev.parent` 供 **通用设备模型** 使用，指向适配器内嵌的 `struct device`。
- `client->dev.of_node` 指向 MPU6050 子节点。控制器和适配器的 `of_node` 都指向上一级控制器节点。

本例 `client->name` 是 `i2c_mpu6050`，`dev_name(&client->dev)` 是 `0-0068`。后者由总线编号和十六进制地址组成，所以另一条总线上也能有 `1-0068`。

> **看到 0-0068，只能说明内核创建了设备对象。** 这个过程按设备树声明实例化设备，不会先给地址 `0x68` 发一次读请求。即使芯片没焊上，sysfs 里仍可能出现它。

## 4.3 谁把 client 交给外设驱动

```text
设备一侧  device_register(&client->dev) → device_add() → 遍历总线驱动
驱动一侧  module_i2c_driver() → i2c_add_driver() → i2c_register_driver()
           → driver_register() → 遍历总线设备
                                ↓
i2c_bus_type.match = i2c_device_match()
  └─ 本例通过 OF 匹配完整的 "fire,i2c_mpu6050"
       ↓
really_probe() → i2c_bus_type.probe = i2c_device_probe()
  ├─ i2c_verify_client(dev) 根据 dev.type 识别 client
  ├─ to_i2c_driver(dev->driver) 找到外设驱动
  ├─ 处理外设 IRQ、电源域等资源
  └─ driver->probe(client) → mpu_probe(client)
```

设备和驱动谁先注册都可以。I2C 匹配按 OF、ACPI、I2C ID 表依次尝试。`MODULE_DEVICE_TABLE(of, ...)` 用于生成模块别名，方便用户空间按需加载模块。实际 OF 匹配依赖驱动的 `.of_match_table`。匹配成功后还要看 `probe()` 是否成功，返回 `-EPROBE_DEFER` 时可延迟重试。

# 五、写一个能读 WHO_AM_I 的 i2c_driver

下面是一份独立的 Linux 6.6 教学模块。只演示匹配、申请上下文、验证芯片和解绑，不包含采样接口。沿用讲义的 `fire,i2c_mpu6050`，内核自带 IIO 驱动使用 `invensense,mpu6050`，可在 `drivers/iio/imu/inv_mpu6050/inv_mpu_i2c.c` 对照阅读。

```c
// SPDX-License-Identifier: GPL-2.0
#include <linux/i2c.h>
#include <linux/module.h>
#include <linux/of.h>
#include <linux/slab.h>

struct mpu_demo {
    struct i2c_client *client;
    u8 whoami;
};

static int mpu_read_reg(struct i2c_client *client, u8 reg, u8 *value)
{
    struct i2c_msg msgs[2] = {
        { .addr = client->addr, .flags = 0,
          .len = 1, .buf = &reg },
        { .addr = client->addr, .flags = I2C_M_RD,
          .len = 1, .buf = value },
    };
    int ret;

    ret = i2c_transfer(client->adapter, msgs, 2);
    if (ret < 0)
        return ret;
    return ret == 2 ? 0 : -EIO;
}

static int mpu_probe(struct i2c_client *client)
{
    struct mpu_demo *data;
    int ret;

    if (!i2c_check_functionality(client->adapter, I2C_FUNC_I2C))
        return -EOPNOTSUPP;

    data = devm_kzalloc(&client->dev, sizeof(*data), GFP_KERNEL);
    if (!data)
        return -ENOMEM;

    data->client = client;
    ret = mpu_read_reg(client, 0x75, &data->whoami);
    if (ret)
        return dev_err_probe(&client->dev, ret, "WHO_AM_I read failed\n");
    if (data->whoami != 0x68)
        return dev_err_probe(&client->dev, -ENODEV,
                             "unexpected WHO_AM_I: %#x\n", data->whoami);

    i2c_set_clientdata(client, data);
    dev_info(&client->dev, "WHO_AM_I = %#x\n", data->whoami);
    return 0;
}

static void mpu_remove(struct i2c_client *client)
{
    struct mpu_demo *data = i2c_get_clientdata(client);

    dev_info(&client->dev, "detaching sensor at %#x\n", data->client->addr);
}

static const struct of_device_id mpu_of_match[] = {
    { .compatible = "fire,i2c_mpu6050" },
    { }
};
MODULE_DEVICE_TABLE(of, mpu_of_match);

static struct i2c_driver mpu_driver = {
    .driver = {
        .name = "mpu6050-demo",
        .of_match_table = mpu_of_match,
    },
    .probe = mpu_probe,
    .remove = mpu_remove,
};
module_i2c_driver(mpu_driver);

MODULE_DESCRIPTION("MPU6050 I2C register read example");
MODULE_LICENSE("GPL");
```

外设驱动拿到的是 Core 已经创建好的 `client`。它自己申请的是 `struct mpu_demo`。把注册好的实例连起来看，三处 `driver_data` 的用途就清楚了。

```text
pdev->dev.driver_data ────────┐
                              ├──► ctx  (struct imx_i2c_struct)
adap->dev.driver_data ────────┘     ├─ base / clk / queue
                                    └─ adapter  ◄── client->adapter
                                          └─ algo ──► i2c_imx_algo

client->dev.driver_data ─────────► data (struct mpu_demo)
                                    ├─ client ──► 0-0068 的 i2c_client
                                    └─ whoami = 0x68
```

**驱动绑定决定谁来解释寄存器，传输路径决定谁来产生总线时序。** `client->dev.driver` 关联 MPU6050 驱动。`client->adapter->algo` 关联控制器操作表。一次读取无需重新进行设备匹配。

# 六、沿着一次读请求追到 SCL 和 SDA

## 6.1 为什么一次读寄存器要提交两条消息

`mpu_read_reg(client, 0x75, &data->whoami)` 中的 `struct i2c_msg` 只描述从机地址、方向、长度和缓冲区。I2C Core 不需要知道哪个字节是寄存器号。

| 消息 | addr | flags | len | buf 的含义 |
|---|---|---|---|---|
| `msgs[0]` | `0x68` | `0`，写 | 1 | 从 `reg` 取出 `0x75`，告诉芯片要读哪个寄存器 |
| `msgs[1]` | `0x68` | `I2C_M_RD`，读 | 1 | 将收到的字节写到 `data->whoami` |

```text
      第一条消息，写寄存器号      第二条消息，读返回值
      ────────────────────      ───────────────────────
线上   S   D0   A   75   A       Sr   D1   A   68   N   P
           │        │                 │        │
           │        └ 寄存器 0x75      │        └ 芯片返回的数据
           └ 0x68 左移一位，写         └ 0x68 左移一位后置读位
```

`S` 为起始，`Sr` 为重复起始，`A` 为 ACK，`N` 为主机对最后一个字节发出的 NACK，`P` 为停止。传给内核的 `addr` 仍填 7 位地址 `0x68`。

- **为什么一次传 2 条？** 本例要在写和读之间保持总线并产生 `Sr`。拆成两次独立调用通常会多出 STOP，总线锁也会在中间释放。
- **为什么判断 `ret == 2`？** `i2c_transfer()` 返回完成的消息数。读出的值从 `msgs[1].buf` 取。非负但少于 2 表示请求没有完整完成。
- **如果是写寄存器呢？** 例如将 `PWR_MGMT_1` 写为 `0x00`，只需一条写消息，缓冲区为 `{0x6b, 0x00}`。也可用 `i2c_master_send(client, buf, 2)`，成功时应返回 2 个字节。

## 6.2 I2C Core 怎样调用原厂的 algo

```text
i2c_transfer(adap, msgs, 2)                       i2c-core-base.c:2337
  ├─ __i2c_lock_bus_helper(adap)                  获取总线段锁
  ├─ __i2c_transfer(adap, msgs, 2)                :2265
  │    ├─ 检查参数、挂起状态和适配器限制
  │    ├─ adap->algo->master_xfer(adap, msgs, 2) :2305
  │    └─ 若返回 -EAGAIN，按 retries 和 timeout 决定是否重试
  └─ i2c_unlock_bus()                            释放锁，返回结果
```

真正把两层接起来的是同一个函数指针。

```c
/* 控制器驱动定义操作表，节选 */
static const struct i2c_algorithm i2c_imx_algo = {
    .master_xfer        = i2c_imx_xfer,
    .master_xfer_atomic = i2c_imx_xfer_atomic,
    .functionality      = i2c_imx_func,
};

/* 注册阶段，在 i2c_imx_probe() 中保存 */
ctx->adapter.algo = &i2c_imx_algo;

/* 传输阶段，在 __i2c_transfer() 的普通路径中调用 */
ret = adap->algo->master_xfer(adap, msgs, num);
```

多个实例可以共用同一份 `i2c_imx_algo`。回调收到的 `adap` 决定本次通过 `i2c_get_adapdata(adap)` 取回哪组寄存器、时钟和等待队列。

> **“一次组合传输”与“原子上下文”要分开理解。** 总线锁保护整组消息，防止本机其他普通传输在中间插入。常用的 `master_xfer()` 允许睡眠。`master_xfer_atomic()` 是特殊不可睡眠路径的可选回调，i.MX 在这条路径上轮询状态。多主机之间的电气仲裁由硬件完成。

## 6.3 控制器怎样把消息变成波形

在 `drivers/i2c/busses/i2c-imx.c` 中追踪这次普通、短消息、非 DMA 传输。

1. `i2c_imx_xfer()` 取回 `ctx`，通过 `adapter.dev.parent` 恢复控制器的运行时电源状态，进入 `i2c_imx_xfer_common()`。
2. `i2c_imx_start()` 启动总线。第 0 条为写，`i2c_imx_write()` 经 `I2DR` 发送地址字节 `0xD0` 和寄存器号 `0x75`，检查应答。
3. 第 1 条开始前，驱动设置 `I2CR_RSTA` 产生重复起始。`i2c_imx_read()` 发送 `0xD1`，切换为接收模式，安排末字节 NACK。该控制器在读取最后一个数据寄存器前先发出 STOP 请求，避免多产生一个时钟周期。
4. 收到的字节写入 `msgs[1].buf`。控制器完成收尾，释放运行时电源管理引用，正常返回 2。调用者此时可从 `data->whoami` 读到结果。

普通路径中，等待队列承担了裸机上轮询完成标志的工作。

```text
发起传输的线程                         I2C 控制器和中断处理
写 I2DR，或启动接收 ──────────────────► 硬件产生时序
i2c_imx_trx_complete()                  传输阶段完成，产生 IRQ
  └─ wait_event_timeout(ctx->queue, …)  i2c_imx_isr(irq, dev_id)
             │                            └─ i2c_imx_master_isr()
             │                                 ├─ 保存状态到 ctx->i2csr
             └──────────── 唤醒 ◄───────────────└─ wake_up(&ctx->queue)
检查状态，继续执行或返回错误
```

主机丢失仲裁可返回 `-EAGAIN`，等待超时可返回 `-ETIMEDOUT`。这解释了为什么 `probe()` 既要初始化等待队列，又要把同一个 `ctx` 传给中断处理函数。

# 七、换成 SMBus 接口，最后还会走 master_xfer 吗？

以同一次 `WHO_AM_I` 读取为例，也可以写成下面这样。返回值用有符号类型接收，先判断错误，再当作字节使用。

```c
int id;

if (!i2c_check_functionality(client->adapter,
                             I2C_FUNC_SMBUS_READ_BYTE_DATA))
    return -EOPNOTSUPP;

id = i2c_smbus_read_byte_data(client, 0x75);
if (id < 0)
    return id;
```

`0x75` 在 SMBus Read Byte Data 中是命令字节，在这颗芯片上恰好用来选择寄存器。先看芯片时序是否符合该操作，再检查适配器支持的功能。

```text
i2c_smbus_read_byte_data()
  └─ i2c_smbus_xfer()  获取总线锁
       └─ __i2c_smbus_xfer()
            ├─ 有原生支持 → algo->smbus_xfer()
            └─ 本例 i.MX → i2c_smbus_xfer_emulated()
                             └─ 构造一写一读两条 i2c_msg
                                  └─ __i2c_transfer()  已持锁
                                       └─ algo->master_xfer()
```

i.MX 的 `i2c_imx_func()` 声明 `I2C_FUNC_I2C | I2C_FUNC_SMBUS_EMUL | I2C_FUNC_SMBUS_READ_BLOCK_DATA`。它没有提供原生 `smbus_xfer`，本例由 Core 把 SMBus 操作转换成普通 I2C 消息。其他适配器可以直接执行原生 SMBus 回调。

| 需要完成的操作 | 优先考虑的接口 | 成功时拿到什么 |
|---|---|---|
| 一次提交多个消息、控制重复起始 | `i2c_transfer()` | 完成的消息数，数据写入缓冲区 |
| 独立发送或接收一段数据 | `i2c_master_send()` / `i2c_master_recv()` | 传输的字节数 |
| 8 位命令后读 1 字节 | `i2c_smbus_read_byte_data()` | 读到的字节值 |
| 8 位命令后写 1 字节 | `i2c_smbus_write_byte_data()` | 0 |

# 八、怎样验证每一步，解绑时又发生什么

在运行了上述设备树的开发板上，可以先用只读命令检查。实际编号以板上的 `/aliases` 和注册结果为准。

```sh
cd /sys/bus/i2c/devices
readlink -f i2c-0
cat i2c-0/name
readlink -f 0-0068
cat 0-0068/name
readlink 0-0068/driver
```

| 观察结果 | 下一步看哪里 |
|---|---|
| 找不到预期的 `i2c-0` | 先核对编号，再查控制器节点、platform 匹配、时钟、引脚和 `i2c_imx_probe()` |
| 有适配器，没有 `0-0068` | 查运行中的设备树、子节点状态、`reg` 和地址冲突 |
| 有 `0-0068`，没有 `driver` 链接 | 查模块是否已加载、`compatible` 是否匹配、`probe()` 是否失败或延迟 |
| 驱动已绑定，读写仍失败 | 查芯片供电、AD0、上拉、波形、寄存器访问时序及传输返回值 |

**只卸载外设驱动**时，解绑会调用 `mpu_remove()` 并清理该驱动的托管资源。由设备树创建的 `client` 通常仍在，可供下一次绑定。

**卸载控制器驱动**时，`i2c_imx_remove()` 通过 `platform_get_drvdata()` 找回控制器上下文，调用 `i2c_del_adapter()` 注销下属 client 和适配器，再释放中断等资源。通用层的 `device_unregister()` 组合了 `device_del()` 与 `put_device()`，最后一个引用释放后才执行相应的 release 回调。

# 九、回看源码时的断点

以下路径相对 Linux 6.6.164 源码根目录。按表从上到下，可以复现从加载驱动到读出一个字节的调用顺序。

| 想追踪的动作 | 源码位置 |
|---|---|
| 控制器入口、上下文和两次保存指针 | `drivers/i2c/busses/i2c-imx.c:1695,1498,1552,1555,1592` |
| adapter 编号、注册和遍历入口 | `drivers/i2c/i2c-core-base.c:1710,1661,1509,1593` |
| 通用设备模型初始化与发布 | `drivers/base/core.c:3230,3646,3858`，`drivers/base/bus.c:550` |
| 遍历节点、解析属性、创建 client | `drivers/i2c/i2c-core-of.c:85,65,22`，`drivers/i2c/i2c-core-base.c:957,1015` |
| 外设驱动注册、匹配和回调 | `drivers/i2c/i2c-core-base.c:2033,140,588` |
| 普通传输加锁和分发 | `drivers/i2c/i2c-core-base.c:2337,2265,2305` |
| SMBus 原生回调与消息转换 | `drivers/i2c/i2c-core-smbus.c:137,590,322,469` |
| i.MX 传输、等待和中断唤醒 | `drivers/i2c/busses/i2c-imx.c:1380,1282,520,918` |

延伸阅读　[设备实例化](https://docs.kernel.org/6.6/i2c/instantiating-devices.html) · [I2C 传输时序](https://docs.kernel.org/6.6/i2c/i2c-protocol.html) · [SMBus 操作](https://docs.kernel.org/6.6/i2c/smbus-protocol.html) · [适配器能力](https://docs.kernel.org/6.6/i2c/functionality.html)
