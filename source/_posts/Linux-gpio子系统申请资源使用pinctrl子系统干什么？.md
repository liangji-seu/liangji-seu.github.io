> [!question] 为什么 GPIO 子系统申请资源时，还需要 pinctrl 子系统协调？
> 在 i.MX6ULL 上，`gpio_direction_output()` 可以直接操作 GPIO 控制器。那为什么 `gpio_request()` 还会调用 `pinctrl_gpio_request()`？它会顺便把引脚切到 GPIO 功能吗？

**GPIO 控制器管理的是一条 GPIO 线路，pinctrl 管理的是这条线路对应的物理引脚。** 同一个引脚还可能接到 UART、I²C 等外设。仅检查 GPIO 线路有没有被申请，无法判断哪个外设正在使用这个引脚。

# 一、GPIO 线路空闲，物理引脚就空闲吗？

以 i.MX6ULL 的 `UART1_TX_DATA` 为例。在 `imx6ul-pinfunc.h` 中，同一个 PAD 有多种复用选择。下面列出其中三种。

```text
UART1_DCE_TX  ── ALT0 ──┐
I2C3_SCL      ── ALT2 ──┼── IOMUXC ── UART1_TX_DATA（同一个物理引脚）
GPIO1_IO16    ── ALT5 ──┘
```

假设串口驱动通过默认 pinctrl 状态把这个引脚选成了 UART1 TX。它可以直接使用 UART 控制器发数据，整个过程无需调用 `gpio_request()`。

这时 LED 驱动又想申请 `GPIO1_IO16`。从 gpiolib 看，这条 GPIO 线路可能还空着。从 pinctrl 看，对应的 PAD 已经有了复用使用者。两边看到的信息不同。

| 谁在管理 | 内核对象 | 记录了什么 |
| --- | --- | --- |
| gpiolib | `struct gpio_desc` | `FLAG_REQUESTED` 标记线路是否已被申请，`label` 标识使用者 |
| pinctrl | `struct pin_desc` | `mux_owner`、`mux_usecount` 记录复用占用和计数，`gpio_owner` 记录 GPIO 侧的占用 |

如果两个驱动都以独占方式申请同一条 GPIO，gpiolib 就能发现冲突，后一次通常返回 `-EBUSY`。如果一边使用 UART 复用，另一边申请 GPIO，就需要 pinctrl 把两种使用情况放到同一个引脚上判断。

# 二、gpio-ranges 怎么把两个编号对应起来？

在 Linux 6.6.164 的 `arch/arm/boot/dts/nxp/imx/imx6ul.dtsi` 中，GPIO1 控制器有这样一条属性：

```dts
gpio-ranges = <&iomuxc  0 23 10>,
              <&iomuxc 10 17  6>,
              <&iomuxc 16 33 16>;
```

每一组依次表示 `<引脚控制器 GPIO组内起始偏移 pinctrl起始编号 连续数量>`。先找出 GPIO 属于哪一段，再计算它在这一段里的偏移。

```text
pinctrl 编号 = pinctrl 起始编号 + (GPIO 组内偏移 - GPIO 起始偏移)

GPIO1_IO04 ── 第一段 ──► 23 + ( 4 -  0) = 27 ──► GPIO1_IO04
GPIO1_IO16 ── 第三段 ──► 33 + (16 - 16) = 33 ──► UART1_TX_DATA
```

第一行就是前面红灯实验用的引脚。第二行说明为什么申请 `GPIO1_IO16` 时，pinctrl 查的是 33 号引脚。可以在 `drivers/pinctrl/freescale/pinctrl-imx6ul.c` 中对照这两个编号。

```c
MX6UL_PAD_GPIO1_IO04 = 27,
MX6UL_PAD_UART1_TX_DATA = 33,
```

# 三、gpio_request() 进入 pinctrl 后做了什么？

下面以 Linux 6.6.164 中配置了 `gpio-ranges` 的 i.MX6ULL 为例，省略中间包装函数。

```text
gpio_request()
└── gpiod_request_commit()             检查并设置 FLAG_REQUESTED
    └── gpio_chip->request()
        └── mxc_gpio_request()
            ├── gpiochip_generic_request()
            │   └── pinctrl_gpio_request()
            │       ├── gpio_to_pin()       找到对应的 pin 编号
            │       └── pinmux_request_gpio()
            │           └── pin_request()   检查占用，登记 gpio_owner
            └── pm_runtime_resume_and_get() 保持 GPIO 控制器可用
```

在 `drivers/pinctrl/pinmux.c` 的 `pin_request()` 中，有两个值得区分的问题。

| 问题 | 看哪个成员 | 控制的行为 |
| --- | --- | --- |
| 已有外设在使用该引脚，能否再申请 GPIO？ | `pinmux_ops.strict` | 开启严格互斥时，已有的外设复用占用会阻止 GPIO 申请 |
| 申请 GPIO 时，谁把引脚切到 GPIO 功能？ | `pinmux_ops.gpio_request_enable` | 提供了这个回调的控制器，可以在申请阶段执行 GPIO 复用配置 |

部分硬件支持外设使用引脚的同时，GPIO 输入通路也能采样引脚电平。Linux 因此允许控制器驱动按硬件能力选择互斥策略。[内核 pinctrl 文档](https://docs.kernel.org/6.6/driver-api/pin-control.html)

# 四、回到 i.MX6ULL，申请成功后一定能控制 LED 吗？

**还要看物理引脚当前的复用功能。** 在这份内核的 `drivers/pinctrl/freescale/pinctrl-imx.c` 中，`imx_pmx_ops` 提供了 `.set_mux = imx_pmx_set`，`.strict` 默认为 `false`，也没有提供 `.gpio_request_enable`。

所以，单凭 UART 已有的复用占用，GPIO 申请仍可能成功。如果 PAD 仍选中 ALT0，程序即使改了 GPIO 的方向和数据寄存器，物理引脚上仍可能输出 UART 信号。**申请成功只能说明 GPIO 申请流程通过了。** 要判断 GPIO 信号能否到达引脚，还要检查 MUX。

回看 LED 实验，可以把三个步骤分别对应到源码中：

| 时机 | 调用 | 对红灯引脚的作用 |
| --- | --- | --- |
| 进入 LED 驱动的 `probe()` 前 | `pinctrl_bind_pins()` | 本例只定义了 `default` 状态，设备核心按 `pinctrl-0` 配置 MUX 和 PAD |
| 驱动申请 GPIO 时 | `gpio_request()` | 占用 GPIO1 的第 4 条线路，通过 `gpio-ranges` 在 pinctrl 的 27 号引脚上登记 |
| 驱动设置输出时 | `gpio_direction_output()` | i.MX GPIO 驱动先写 `GPIO_DR` 预置电平，再写 `GPIO_GDIR` 切为输出 |

这也解释了为什么设备树里要同时写 `pinctrl-0` 和 GPIO 属性。前者指定要应用的引脚配置，后者告诉 LED 驱动去哪个 GPIO 控制器申请哪条线路。
