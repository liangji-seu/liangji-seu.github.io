
你这里发现了两个非常关键的问题，而且**你对 `pinctrl` 自动配置的猜测基本正确，同时你也发现了这份教程中遗漏 `gpio_request()` 的问题。**

我对照了你提供的讲义、Linux 4.19 主线源码以及你服务器上的 Linux 6.6.164 源码，我们分开来分析。

先给出结论。

|操作|谁负责|执行时机|
|---|---|---|
|MUX 引脚复用配置|pinctrl 子系统|本例在 LED 驱动 `probe()` 之前|
|PAD 电气属性配置|pinctrl 子系统|本例在 LED 驱动 `probe()` 之前|
|获取 GPIO 编号|`of_get_named_gpio()`|LED 驱动 `probe()` 中|
|申请 GPIO 使用权|`gpio_request()`|讲义代码中遗漏了|
|设置输入输出方向|`gpio_direction_output()`|LED 驱动 `probe()` 中|
|设置输出电平|GPIO 子系统|LED 驱动主动调用 API|

# 一、为什么没有看到 pinctrl 子系统的调用？

我们先看你讲义中的两段设备树代码。

## 1.1 在 IOMUXC 中定义引脚配置方案

```
&iomuxc {
    pinctrl-names = "default";
    pinctrl-0 = <&pinctrl_hog_1>;

    pinctrl_rgb_led: rgb_led {
        fsl,pins = <
            MX6UL_PAD_GPIO1_IO04__GPIO1_IO04    0x000010B1
            MX6UL_PAD_CSI_HSYNC__GPIO4_IO20     0x000010B1
            MX6UL_PAD_CSI_VSYNC__GPIO4_IO19     0x000010B1
        >;
    };
};
```

这里的 `pinctrl_rgb_led` 定义了一组引脚配置方案。

包括：

- 将三个物理引脚复用为 GPIO 功能。
- 配置三个引脚的电气属性。
- 必要时配置输入选择寄存器。

**仅仅定义这个配置节点，还不会让内核立即应用这一组配置。**

你注意看，IOMUXC 自己的默认状态引用的是：

```
pinctrl-0 = <&pinctrl_hog_1>;
```

我们的 LED 引脚配置则由下面这个设备引用。

## 1.2 在 LED 设备中引用引脚配置方案

```
rgb_led {
    compatible = "fire,rgb-led";

    pinctrl-names = "default";
    pinctrl-0 = <&pinctrl_rgb_led>;

    rgb_led_red   = <&gpio1 4  GPIO_ACTIVE_LOW>;
    rgb_led_green = <&gpio4 20 GPIO_ACTIVE_LOW>;
    rgb_led_blue  = <&gpio4 19 GPIO_ACTIVE_LOW>;

    status = "okay";
};
```

重点就在这两行：

```
pinctrl-names = "default";
pinctrl-0 = <&pinctrl_rgb_led>;
```

这两行告诉 Linux 设备核心层，当前设备需要使用的默认引脚配置方案。

```
             /rgb_led
          ┌─────────────────────┐
          │ compatible          │
          │                     │
          │ pinctrl-names       │
          │     = "default"     │
          │                     │
          │ pinctrl-0 ──────────┼─────────┐
          │                     │         │
          │ rgb_led_red         │         │
          │ rgb_led_green       │         │
          │ rgb_led_blue        │         │
          └─────────────────────┘         │
                                          ▼
                                  pinctrl_rgb_led
                                  ┌──────────────────┐
                                  │ fsl,pins         │
                                  │                  │
                                  │ GPIO1_IO04       │
                                  │ GPIO4_IO20       │
                                  │ GPIO4_IO19       │
                                  └──────────────────┘
```

这里实际上已经建立了设备与引脚配置方案之间的关联。

# 二、那么内核究竟在哪里自动配置 pinctrl？

这就要回到我们之前学习的 Linux 设备驱动模型了。

还记得设备与驱动匹配成功之后，内核会主动调用驱动 `probe()` 吗？

实际上，在调用你的 `probe()` 之前，内核还会做很多准备工作。

我查看了你服务器上的源码：

```
linux-6.6.164/drivers/base/dd.c
```

在 `really_probe()` 函数中，有这样一段逻辑。

```
static int really_probe(struct device *dev,
                        struct device_driver *drv)
{
    ...

    /* 配置设备的引脚 */
    ret = pinctrl_bind_pins(dev);

    ...

    /* 调用对应驱动的probe */
    ret = call_driver_probe(dev, drv);

    ...
}
```

其中：

- 第695行执行 `pinctrl_bind_pins(dev)`。
- 第718行执行 `call_driver_probe(dev, drv)`。

也就是说，在你编写的 `led_probe()` 函数得到执行之前，内核就已经尝试配置好了该设备的引脚。

## 2.1 继续深入 pinctrl_bind_pins()

源码位置：

```
drivers/base/pinctrl.c
```

省略错误处理及其他状态，核心过程如下。

```
int pinctrl_bind_pins(struct device *dev)
{
    /* 获取该设备的pinctrl句柄 */
    dev->pins->p = devm_pinctrl_get(dev);

    /* 查找default状态 */
    dev->pins->default_state =
        pinctrl_lookup_state(
            dev->pins->p,
            PINCTRL_STATE_DEFAULT
        );

    /* 查找init状态 */
    dev->pins->init_state =
        pinctrl_lookup_state(
            dev->pins->p,
            PINCTRL_STATE_INIT
        );

    if (IS_ERR(dev->pins->init_state)) {
        /* 没有定义init，直接应用default */
        ret = pinctrl_select_state(
            dev->pins->p,
            dev->pins->default_state
        );
    } else {
        ret = pinctrl_select_state(
            dev->pins->p,
            dev->pins->init_state
        );
    }

    ...
}
```

看到这里应该就非常清楚了。

你之前以为需要自己在 LED 驱动中编写的：

```
devm_pinctrl_get();

pinctrl_lookup_state();

pinctrl_select_state();
```

Linux 设备核心层已经帮你执行了。

你的讲义只定义了 `default` 状态，因此会在驱动 `probe()` 之前直接选中它。如果另外定义了 `init` 状态，则通常会先使用 `init`，等 `probe()` 成功后再切换到 `default`。

Linux 4.19 主线内核中也有这一机制。[Linux 4.19 pinctrl.c 源码](https://github.com/torvalds/linux/blob/v4.19/drivers/base/pinctrl.c) · [Linux pinctrl 官方文档](https://docs.kernel.org/6.6/driver-api/pin-control.html)

## 2.2 完整的调用流程

```
           Linux启动
               │
               ▼
          解析设备树
               │
               ▼
       注册IOMUXC控制器驱动
               │
               ▼
        注册GPIO控制器驱动
               │
               ▼
       LED设备与驱动进行匹配
               │
               ▼
         platform_match()
               │
               ▼
          really_probe()
               │
               ├── pinctrl_bind_pins()
               │       │
               │       ├── devm_pinctrl_get()
               │       │
               │       ├── pinctrl_lookup_state("default")
               │       │
               │       └── pinctrl_select_state()
               │                 │
               │                 ├── 配置MUX复用功能
               │                 ├── 配置PAD电气属性
               │                 └── 配置必要的输入选择
               │
               ▼
        call_driver_probe()
               │
               ▼
         platform_probe()
               │
               ▼
           led_probe()
               │
               ├── 获取GPIO
               ├── 申请GPIO
               ├── 设置GPIO输出方向
               └── 注册字符设备
```

上图表示正常情况下的逻辑依赖关系，实际控制器和设备的注册顺序可以有所不同，资源尚未就绪时内核可以延迟探测。

所以你刚才的理解需要稍微修正一下：

**内核会在具体外设与驱动绑定的过程中，自动应用该外设声明的默认引脚配置。**

假设你的 LED 驱动是一个 `.ko` 模块，系统启动很久以后你才执行：

```
sudo insmod rgb_led.ko
```

那么这组由 LED 设备引用的默认 pinctrl 配置，也可以在此时才被应用。

# 三、MUX、CONFIG、输入输出模式，分别由谁负责？

这里非常容易混淆。

你之前写过直接操作寄存器的 LED 驱动，我们完全可以把两者对应起来。

```
                    物理引脚
                       │
                       ▼
              ┌──────────────────┐
              │ IOMUXC 控制器     │
              │                  │
              │ MUX_CTL_PAD      │  复用功能
              │ PAD_CTL_PAD      │  电气属性
              │ SELECT_INPUT     │  输入信号路径
              └────────┬─────────┘
                       │
                       │ 复用为GPIO功能
                       ▼
              ┌──────────────────┐
              │ GPIO 控制器       │
              │                  │
              │ GPIO_GDIR        │  输入输出方向
              │ GPIO_DR          │  输出电平
              │ GPIO_PSR         │  读取引脚状态
              └──────────────────┘
```

|寄存器|功能|负责的子系统|
|---|---|---|
|`IOMUXC_SW_MUX_CTL_PAD`|选择引脚复用功能|pinctrl|
|`IOMUXC_SW_PAD_CTL_PAD`|上下拉、驱动能力等|pinctrl|
|`IOMUXC_SELECT_INPUT`|选择外设输入信号路径|pinctrl|
|`GPIO_GDIR`|设置 GPIO 输入输出方向|GPIO|
|`GPIO_DR`|设置 GPIO 输出电平|GPIO|
|`GPIO_PSR`|获取引脚实际状态|GPIO|

特别注意：

**`SELECT_INPUT` 的输入路径选择与 `GPIO_GDIR` 的输入输出方向是两个不同的概念。**

当 pinctrl 将引脚复用成 GPIO 功能之后，仍然需要 GPIO 子系统决定它作为输入还是输出。

这就是为什么你在讲义的 `probe()` 中仍然能够看到：

```
gpio_direction_output(rgb_led_red, 1);
```

# 四、为什么没有 gpio_request() 就能直接操作 GPIO？

你讲义里面的代码确实是这样的：

```
rgb_led_red = of_get_named_gpio(
    rgb_led_device_node,
    "rgb_led_red",
    0
);

gpio_direction_output(rgb_led_red, 1);
```

中间没有调用：

```
gpio_request(rgb_led_red, "red_led");
```

**这里确实是讲义代码存在的一个不规范之处。**

我们直接看源码验证。

## 4.1 of_get_named_gpio() 会不会自动申请 GPIO？

你服务器上的内核源码：

```
drivers/gpio/gpiolib-of.c:437
```

```
int of_get_named_gpio(const struct device_node *np,
                      const char *propname,
                      int index)
{
    struct gpio_desc *desc;

    desc = of_get_named_gpiod_flags(
        np, propname, index, NULL
    );

    if (IS_ERR(desc))
        return PTR_ERR(desc);
    else
        return desc_to_gpio(desc);
}
```

这个函数的主要工作就是：

```
rgb_led_red = <&gpio1 4 GPIO_ACTIVE_LOW>
                   │
                   ▼
             解析设备树属性
                   │
                   ▼
             找到GPIO控制器
                   │
                   ▼
             找到对应gpio_desc
                   │
                   ▼
              返回GPIO编号
```

整个过程没有申请 GPIO 使用权。

## 4.2 gpio_direction_output() 会不会自动申请 GPIO？

在你服务器上的 Linux 6.6.164 内核中：

```
include/linux/gpio.h:88
```

```
static inline int gpio_direction_output(
    unsigned gpio,
    int value)
{
    return gpiod_direction_output_raw(
        gpio_to_desc(gpio),
        value
    );
}
```

继续往下看：

```
drivers/gpio/gpiolib.c:2567
```

```
int gpiod_direction_output_raw(
    struct gpio_desc *desc,
    int value)
{
    VALIDATE_DESC(desc);

    return gpiod_direction_output_raw_commit(
        desc, value
    );
}
```

最后进入底层控制器的回调。

```
ret = gc->direction_output(
    gc,
    gpio_chip_hwgpio(desc),
    val
);
```

这里同样没有调用 GPIO 申请函数。

讲义使用的 Linux 4.19 系列，其主线内核中也是这样的调用逻辑。[Linux 4.19 GPIO 源码](https://github.com/torvalds/linux/blob/v4.19/drivers/gpio/gpiolib.c#L2388)

## 4.3 那为什么还可以正常使用？

因为在这条调用路径中，方向设置函数没有强制验证调用者是否已经申请了该 GPIO。

只要控制器已经处于可访问状态，底层驱动就可能直接完成硬件操作。

这意味着讲义中的代码可能正常点亮 LED，但是存在以下问题：

- GPIO 使用权没有登记。
- 其他驱动可能同时申请并操作这个 GPIO。
- 跳过了控制器驱动在申请阶段执行的部分初始化工作。
- 某些平台上可能因为控制器时钟或电源管理状态而无法正常工作。

所以，**能够获取 GPIO 编号、拥有 GPIO 使用权、能够操作 GPIO 硬件，是三个不同的概念。**

# 五、gpio_request() 到底做了什么？

这里还有一个非常有意思的地方，正好回答你最开始的问题。

> GPIO 子系统提供的 API 里面，会自动使用 pinctrl 子系统的方法吗？

**会，部分 GPIO API 确实可以与 pinctrl 子系统联动。**

我查看了你服务器上的 i.MX GPIO 控制器驱动。

```
drivers/gpio/gpio-mxc.c:383
```

```
static int mxc_gpio_request(
    struct gpio_chip *chip,
    unsigned int offset)
{
    int ret;

    ret = gpiochip_generic_request(chip, offset);

    if (ret)
        return ret;

    return pm_runtime_resume_and_get(chip->parent);
}
```

而 `gpiochip_generic_request()` 的实现为：

```
int gpiochip_generic_request(
    struct gpio_chip *gc,
    unsigned int offset)
{
#ifdef CONFIG_PINCTRL
    if (list_empty(&gc->gpiodev->pin_ranges))
        return 0;
#endif

    return pinctrl_gpio_request(
        gc->gpiodev->base + offset
    );
}
```

你看，GPIO 子系统确实调用到了 pinctrl 子系统。

在你这份 Linux 6.6 内核中，整体调用关系如下。

```
gpio_request()
    │
    ▼
gpiod_request()
    │
    ├── 检查GPIO是否已被申请
    │
    ├── 登记GPIO使用者
    │
    ▼
gpio_chip->request()
    │
    ▼
mxc_gpio_request()
    │
    ├── gpiochip_generic_request()
    │       │
    │       ▼
    │   pinctrl_gpio_request()
    │       │
    │       └── 协调引脚占用及可能的GPIO复用配置
    │
    └── pm_runtime_resume_and_get()
            │
            └── GPIO控制器运行时电源管理
```

这里需要区分两种机制。

|机制|作用|
|---|---|
|`pinctrl_bind_pins()`|应用设备树中声明的默认引脚配置方案|
|`pinctrl_gpio_request()`|GPIO 申请时协调引脚资源管理，具体复用行为取决于控制器实现|

后者能否自动切换 GPIO 复用功能，取决于底层 pinctrl 驱动支持情况以及 GPIO 与 pinctrl 的映射关系。它也没有代替 LED 节点声明的整套默认电气配置。

# 六、按照讲义的旧版 API，应该怎么写？

如果继续使用讲义中的整数 GPIO 编号接口，以红灯为例，可以这样完善：

```
static int led_probe(struct platform_device *pdev)
{
    struct device_node *np = pdev->dev.of_node;
    int ret;

    /* 第一步：获取GPIO编号 */
    rgb_led_red = of_get_named_gpio(
        np, "rgb_led_red", 0
    );

    if (rgb_led_red < 0)
        return rgb_led_red;

    /* 第二步：申请GPIO使用权 */
    ret = devm_gpio_request(
        &pdev->dev,
        rgb_led_red,
        "red_led"
    );

    if (ret)
        return ret;

    /* 第三步：设置输出方向，默认高电平熄灭 */
    ret = gpio_direction_output(rgb_led_red, 1);

    if (ret)
        return ret;

    return 0;
}
```

后续控制亮灭时，只需要：

```
/* 点亮 */
gpio_set_value(rgb_led_red, 0);

/* 熄灭 */
gpio_set_value(rgb_led_red, 1);
```

讲义在 `write()` 中反复调用 `gpio_direction_output()`，其实也可以优化为直接调用 `gpio_set_value()`。

因为输出方向在初始化的时候已经设置过了。

# 七、现在更加推荐的 GPIO 使用方式

Linux 现在推荐使用基于 `struct gpio_desc` 的描述符接口。

设备树相应调整为：

```
rgb_led {
    compatible = "fire,rgb-led";

    pinctrl-names = "default";
    pinctrl-0 = <&pinctrl_rgb_led>;

    red-gpios = <&gpio1 4 GPIO_ACTIVE_LOW>;
    green-gpios = <&gpio4 20 GPIO_ACTIVE_LOW>;
    blue-gpios = <&gpio4 19 GPIO_ACTIVE_LOW>;
};
```

驱动中：

```
static struct gpio_desc *red_gpio;

static int led_probe(struct platform_device *pdev)
{
    red_gpio = devm_gpiod_get(
        &pdev->dev,
        "red",
        GPIOD_OUT_LOW
    );

    if (IS_ERR(red_gpio))
        return PTR_ERR(red_gpio);

    return 0;
}
```

一个 `devm_gpiod_get()` 就完成了原来多个步骤的工作。

```
devm_gpiod_get()
    │
    ├── 查找 red-gpios 属性
    ├── 获取 GPIO 描述符
    ├── 申请 GPIO 使用权
    ├── 处理 GPIO_ACTIVE_LOW
    ├── 设置 GPIO 输出方向
    ├── 设置初始逻辑电平
    └── 注册自动释放机制
```

之后控制 LED：

```
/* 点亮 */
gpiod_set_value(red_gpio, 1);

/* 熄灭 */
gpiod_set_value(red_gpio, 0);
```

这里 `GPIO_ACTIVE_LOW` 会自动参与逻辑值与物理电平的转换，所以 `GPIOD_OUT_LOW` 表示初始逻辑值为 0，对应本例的物理高电平、LED 熄灭。

讲义的旧版整数接口则直接操作物理电平。[Linux GPIO 描述符接口文档](https://docs.kernel.org/6.6/driver-api/gpio/consumer.html)

---

# 八、最终将整个过程串联起来

```
                   设备树 rgb_led 节点
                           │
          ┌────────────────┴────────────────┐
          │                                 │
          ▼                                 ▼
     pinctrl-0                         red-gpios
          │                                 │
          ▼                                 │
   Linux Driver Core                        │
          │                                 │
    pinctrl_bind_pins()                     │
          │                                 │
          ▼                                 │
    pinctrl 子系统                           │
          │                                 │
          ├── MUX 复用配置                   │
          ├── PAD 电气配置                   │
          └── 输入路径配置                   │
          │                                 │
          ▼                                 │
      led_probe() ◄─────────────────────────┘
          │
          ▼
    devm_gpiod_get()
          │
          ▼
      GPIO 子系统
          │
          ├── 获取 GPIO 描述符
          ├── 申请 GPIO 使用权
          ├── 设置 GPIO_GDIR
          └── 设置 GPIO_DR
          │
          ▼
      初始化完成
          │
          ▼
      用户调用 write()
          │
          ▼
    gpiod_set_value()
          │
          ▼
       修改 GPIO_DR
          │
          ▼
        LED 亮灭
```

你现在可以记住这三个相对独立的动作：

- **pinctrl**：这个物理引脚要复用成什么功能，具备什么电气属性？
- **GPIO request**：这个 GPIO 的使用权属于哪个驱动？
- **GPIO direction/value**：这个 GPIO 是输入还是输出，输出什么电平？

这三个问题分别解决引脚配置、资源管理和硬件操作。你的讲义通过设备模型自动完成了第一部分，手动执行了第三部分，却遗漏了第二部分。