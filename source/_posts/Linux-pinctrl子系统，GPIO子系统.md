
# 原因

原来我们虽然通过设备树来设置好一个外设的地址资源这些，但是实际驱动中，仍然在操作寄存器。

这就很容易导致一个问题

![[Pasted image 20261217142648.png]]

所以，<mark style="background:#fff88f">我们可以使用pinctrl子系统，用来管理IOMUX，引脚复用功能的</mark>。

所以，pinctrl子系统，已经在设备树中，有相应的binding规则了。**所以我们需要做的就是按照规定去填写设备树即可**

> **所以pinctrl子系统，就相当于做了一个中间层，他专门负责提供IOMUX的服务，不允许各个驱动自行修改引脚复用了**


# iomux节点
![[Pasted image 20261217143612.png]]


所以，pinctrl子系统，其实就是iomuxc设备的平台驱动

```c
&iomuxc {
    pinctrl-names = "default";
    pinctrl-0 = <&pinctrl_hog_1>;

    pinctrl_hog_1: hoggrp-1 {
        fsl,pins = <
            MX6UL_PAD_UART1_RTS_B__GPIO1_IO19   0x17059 /* SD1 CD */
            MX6UL_PAD_GPIO1_IO05__USDHC1_VSELECT    0x17059 /* SD1 VSELECT */
            MX6UL_PAD_GPIO1_IO09__GPIO1_IO09        0x17059 /* SD1 RESET */
        >;
    };

    pinctrl_enet1: enet1grp {
        fsl,pins = <
            MX6UL_PAD_ENET1_RX_EN__ENET1_RX_EN  0x1b0b0
            MX6UL_PAD_ENET1_RX_ER__ENET1_RX_ER  0x1b0b0
            /*------------以下省略-----------------*/
        >;
    };

    pinctrl_enet2: enet2grp {
        fsl,pins = <
            MX6UL_PAD_GPIO1_IO07__ENET2_MDC     0x1b0b0
            MX6UL_PAD_GPIO1_IO06__ENET2_MDIO    0x1b0b0
            /*------------以下省略-----------------*/
        >;
    };

    pinctrl_uart1: uart1grp {
        fsl,pins = <
            MX6UL_PAD_UART1_TX_DATA__UART1_DCE_TX 0x1b0b1
            MX6UL_PAD_UART1_RX_DATA__UART1_DCE_RX 0x1b0b1
        >;
    };
```

在这里通过“&iomuxc”在“iomuxc”节点下**追加内容**。结合设备树源码介绍如下：

- “pinctrl-names”标识，指定**PIN的状态列表**，默认设置为“default”。 
- “pinctrl-0 = <&pinctrl_hog_1>”的意思的<mark style="background:#fff88f">在默认设置下，将使用pinctrl_hog_1这个设备节点来设置我们的GPIO端口状态</mark>， pinctrl_hog_1内容是支持热插拔相关的我们暂时不用理会。一个引脚可能有多种状态，以上面串口举例， 在正常使用的时候我们将引脚设置为发送引脚、接收引脚，**而在系统进入休眠模式时， 为了节省功耗**，我们可以将这两个引脚设置为其他模式，**如设置为GPIO功能并设置为高电平等**。如下代码所示。
    
- 其余源码都是pinctrl子节点，它们都是按照一定的格式规范来编写。

![[Pasted image 20261217143907.png]]

## pinctrl子节点编写格式
![[Pasted image 20261217144014.png]]

**引脚的配置信息**一眼看去由两部分组成<mark style="background:#fff88f">，一个宏定义</mark>和<mark style="background:#fff88f">一个16进制数</mark>组成。

这实际上定义已经配置 控制引脚所需要用到的各个**寄存器的地址**及应**写入寄存器值的信息**，以上图的第一条配置信息为例说明。

```c
MX6UL_PAD_UART1_TX_DATA__UART1_DCE_TX 0x1b0b1
```


## pinctrl的使用者和开发者

这边就要分清楚，pinctrl的不同位置了。

我们编写的这些

![[Pasted image 20261217151410.png]]


宏定义，说是原厂定义的，我们开发者只要学会用就行了

这就要分清楚，<mark style="background:#fff88f">原厂做的驱动</mark>，和<mark style="background:#fff88f">开发者的驱动</mark>的区别了

![[Pasted image 20261217151514.png]]

> 所以，**原厂需要提供对应板卡平台的pinctrl驱动，用来做bsp的板级资源的解析配置**
> 
> **二次开发者，只需要在pinctrl的基础上，自己自行配置即可**



---

<mark style="background:#fff88f">GPT讲解</mark>

**这种宏定义的格式，是由芯片厂商（Freescale，也就是现在的 NXP）在开发 i.MX 系列 Linux pinctrl 驱动时制定的，并通过 Device Tree Binding 进行规范。**

还记得我们之前学习设备树时，讲过的 **Binding（设备树绑定规范）** 吗？现在你就遇到了一个非常典型的案例。

这里涉及三个层面的约定。

|内容|谁来规定|
|---|---|
|寄存器的地址、偏移量、各个 bit 的功能|芯片硬件设计者|
|宏的命名方式、宏展开后的五个参数|厂商的 Linux BSP 开发者|
|`fsl,pins` 属性的六个参数及排列顺序|i.MX pinctrl 的设备树 Binding|
|第六个参数的具体配置值|板级设备树开发者，根据硬件需求填写|
|这些参数如何解析、写入寄存器|Linux i.MX pinctrl 驱动|

我们直接结合你服务器上的 Linux 6.6.164 源码来看。

### 一、谁规定了必须有六个参数？

在你的内核源码目录下，有这样一个文件：

```
Documentation/devicetree/bindings/pinctrl/fsl,imx6ul-pinctrl.txt
```

我刚刚查看了这个文件，其中明确规定了 `fsl,pins` 属性的格式。

每一个引脚需要使用六个整数来描述。

```
<mux_reg conf_reg input_reg mux_val input_val CONFIG>
```

前五个整数由 `PIN_FUNC_ID` 宏提供，最后一个整数由设备树开发者配置。

所以最终就形成了：

```
fsl,pins = <
    PIN_FUNC_ID    CONFIG
>;
```

这就是该属性的 Binding 规范。[Linux 6.6 官方 Binding 文档](https://github.com/torvalds/linux/blob/v6.6/Documentation/devicetree/bindings/pinctrl/fsl%2Cimx6ul-pinctrl.txt)

### 二、谁定义了这个宏？

你截图中的宏：

```
MX6UL_PAD_UART1_TX_DATA__UART1_DCE_TX
```

在你的 Linux 6.6.164 源码中的位置为：

```
arch/arm/boot/dts/nxp/imx/imx6ul-pinfunc.h
```

打开这个文件，最前面就有这样一段注释：

```
/*
 * The pin function ID is a tuple of
 * <mux_reg conf_reg input_reg mux_mode input_val>
 */
```

第164行定义了：

```
#define MX6UL_PAD_UART1_TX_DATA__UART1_DCE_TX  0x0084 0x0310 0x0000 0 0
```

这个宏的命名也有规律。

```
MX6UL_PAD_UART1_TX_DATA__UART1_DCE_TX
│         │              │
│         │              └── 要复用成的功能
│         │
│         └── 芯片物理引脚的名称
│
└── 芯片型号及PAD标识
```

同一个物理引脚可以有不同的复用方式。

例如你服务器上这个头文件中定义了：

```
#define MX6UL_PAD_UART1_TX_DATA__UART1_DCE_TX  0x0084 0x0310 0x0000 0 0
#define MX6UL_PAD_UART1_TX_DATA__UART1_DTE_RX  0x0084 0x0310 0x0624 0 2
#define MX6UL_PAD_UART1_TX_DATA__ENET1_RDATA02  0x0084 0x0310 0x0000 1 0
#define MX6UL_PAD_UART1_TX_DATA__I2C3_SCL       0x0084 0x0310 0x05b4 2 0
#define MX6UL_PAD_UART1_TX_DATA__CSI_DATA02     0x0084 0x0310 0x04c4 3 1
#define MX6UL_PAD_UART1_TX_DATA__GPT1_COMPARE1  0x0084 0x0310 0x0000 4 0
#define MX6UL_PAD_UART1_TX_DATA__GPIO1_IO16     0x0084 0x0310 0x0000 5 0
#define MX6UL_PAD_UART1_TX_DATA__SPDIF_OUT      0x0084 0x0310 0x0000 8 0
```

你会发现，前两个参数始终相同。

因为它们操作的是同一个物理引脚的复用选择寄存器和电气属性寄存器。

后面的参数则随着复用功能的不同而变化。

[imx6ul-pinfunc.h 源码](https://github.com/torvalds/linux/blob/v6.6/arch/arm/boot/dts/nxp/imx/imx6ul-pinfunc.h#L164)

### 三、为什么恰好是这五个参数？

因为 i.MX6ULL 的 IOMUXC 硬件设计中，配置一个引脚主要涉及三类寄存器。

```
                        一个物理引脚
                              │
             ┌────────────────┼────────────────┐
             │                │                │
             ▼                ▼                ▼
        MUX_CTL_PAD       PAD_CTL_PAD       SELECT_INPUT
        复用控制寄存器     电气属性寄存器     输入选择寄存器
             │                │                │
        ┌────┴────┐      ┌────┴────┐      ┌────┴────┐
        │         │      │         │      │         │
      地址       数值    地址       数值    地址       数值
        │         │      │         │      │         │
     mux_reg  mux_mode conf_reg  CONFIG input_reg input_val
```

刚好是三个寄存器的地址和对应的配置值，共六个参数。其中输入选择寄存器仅在需要选择输入路径时使用。

以你的截图为例：

```
fsl,pins = <
    MX6UL_PAD_UART1_TX_DATA__UART1_DCE_TX 0x1b0b1
>;
```

经过 C 预处理器展开后：

```
fsl,pins = <
    0x0084 0x0310 0x0000 0 0 0x1b0b1
>;
```

具体含义如下。

|序号|参数|值|含义|
|---|---|---|---|
|1|`mux_reg`|`0x0084`|复用选择寄存器偏移地址|
|2|`conf_reg`|`0x0310`|电气属性寄存器偏移地址|
|3|`input_reg`|`0x0000`|输入选择寄存器偏移地址，本例无需配置|
|4|`mux_mode`|`0`|选择 ALT0 复用功能|
|5|`input_val`|`0`|输入选择值，本例无需配置|
|6|`CONFIG`|`0x1b0b1`|上下拉、驱动能力等电气属性|

### 四、谁来解析这六个参数？

这才是整个问题的关键。

设备树里面按照什么格式写，背后就一定要有相应的代码负责解析。

在你的内核源码中：

```
drivers/pinctrl/freescale/pinctrl-imx.c
```

第456行：

```
#define FSL_PIN_SIZE 24
```

为什么是24？

```
6个参数 × 4字节 = 24字节
```

继续看第460行的函数：

```
imx_pinctrl_parse_pin_mmio()
```

将与当前芯片无关的分支省略，核心解析代码如下。

```
mux_reg = be32_to_cpu(*list++);

conf_reg = be32_to_cpu(*list++);

pin_mmio->input_reg = be32_to_cpu(*list++);

pin_mmio->mux_mode = be32_to_cpu(*list++);

pin_mmio->input_val = be32_to_cpu(*list++);

config = be32_to_cpu(*list++);
```

看到了吧？正好按照 Binding 规定的顺序，依次读取六个参数。

```
设备树中的数据：

  0x0084    0x0310    0x0000      0          0       0x1b0b1
     │         │         │        │          │          │
     ▼         ▼         ▼        ▼          ▼          ▼
  mux_reg  conf_reg  input_reg  mux_mode  input_val   config
     │         │         │        │          │          │
     └─────────┼─────────┼────────┘          │          │
               │         └───────────────────┘          │
               └────────────────────────────────────────┘
```

随后 pinctrl 驱动在应用引脚配置时，根据这些信息操作硬件寄存器。

在这个例子中，可以简化理解为：

```
/* 选择UART1发送功能 */
writel(0, iomuxc_base + 0x0084);

/* 配置引脚电气属性 */
writel(0x1b0b1, iomuxc_base + 0x0310);
```

这实际上和我们之前写 LED 驱动时手动操作寄存器的原理是一样的。

### 五、我能不能自己规定一种格式？

当然可以，前提是你在开发自己的引脚控制器 Binding 和对应的驱动。

假设你设计了一款自己的 SoC，叫 `liangji-soc`。

你的引脚控制器只需要三个参数：

```
<寄存器偏移地址 复用功能 电气属性>
```

那么你完全可以设计：

```
#define LJ_PAD_GPIO1__UART1_TX  0x100 2
```

设备树中：

```
pinctrl_uart1: uart1grp {
    liangji,pins = <
        LJ_PAD_GPIO1__UART1_TX 0x1234
    >;
};
```

然后自己的 pinctrl 驱动按照三个参数进行解析：

```
reg    = be32_to_cpu(*list++);
mode   = be32_to_cpu(*list++);
config = be32_to_cpu(*list++);
```

最后再编写对应的 Binding 文档，告诉其他开发者这个属性应该怎么填写。

当然，如果你使用现有的 i.MX6ULL pinctrl 驱动，就必须遵循它已经定义好的六参数格式。

---

### 六、回到我们之前学习的设备树知识

现在你可以将前面学习的知识串联起来了。

```
           芯片厂商设计硬件
                  │
                  ▼
          芯片寄存器参考手册
                  │
                  ▼
        厂商开发 Linux pinctrl 驱动
                  │
          ┌───────┼────────┐
          │       │        │
          ▼       ▼        ▼
       Binding   头文件   pinctrl驱动
       规定格式   提供宏    解析数据
          │       │        ▲
          ▼       ▼        │
          板级设备树 DTS    │
                  │        │
                  ▼        │
                 DTB ──────┘
                           │
                           ▼
                     配置硬件寄存器
```

所以以后你再遇到类似的设备树属性时，首先要区分它属于哪一层规范。

|属性|由谁规定|
|---|---|
|`compatible`|Devicetree Specification|
|`reg`|Devicetree Specification|
|`#address-cells`|Devicetree Specification|
|`pinctrl-0`|pinctrl 通用 Binding|
|`pinctrl-names`|pinctrl 通用 Binding|
|`fsl,pins`|Freescale i.MX pinctrl Binding|
|`MX6UL_PAD_XXX__XXX`|i.MX6UL 配套头文件|
|`0x1b0b1`|板级开发者根据芯片手册及电路需求选择|

**DTS 语法规定数据怎么写，Binding 规定数据代表什么，驱动程序负责解析数据并操作硬件。** 这就是你现在这个案例中三者的关系。


## 设置好pinctrl的设备树节点配置
![[Pasted image 20261217153116.png]]

可以看到，配置了3个引脚为GPIO，用来点亮3个LED

---


# GPIO子系统

## GPIO子系统介绍（GPIO控制器的通用驱动lib）

在**没有使用GPIO子系统之前**，如果我们想点亮一个LED，首先要得到led相关的配置寄存器，再手动地读、改、写这些配置寄存器实现 控制LED的目的。

有了GPIO子系统之后这部分工作由GPIO子系统帮我们完成，我们**只需要调用GPIO子系统提供的API函数**即可完成GPIO的 控制动作

> <mark style="background:#fff88f">所以GPIO控制器外设驱动 = GPIO子系统</mark>
![[Pasted image 20261217153254.png|603]]

> <mark style="background:#fff88f">上面的GPIO4控制器的设备的驱动，由GPIO子系统来实现，下面的LED设备，属于接在GPIO控制器上的设备，由我们自己的驱动来实现，所以我们自己的驱动里面，需要用到GPIO子系统，以及pinctrl子系统（iomuxc控制器驱动）</mark>


![[Pasted image 20261217154301.png]]
![[Pasted image 20261217154456.png|596]]



## GPIO子系统提供API

之前两小节我们修改设备树并编译、下载到开发板。设备树部分已经完成了，这里介绍GPIO子系统常用的几个API函数， 然后就可以使用GPIO子系统编写RGB驱动了。

![[Pasted image 20261217154703.png|544]]

![[Pasted image 20261217154717.png|574]]


![[Pasted image 20261217154727.png|621]]

![[Pasted image 20261217154737.png|578]]

![[Pasted image 20261217154746.png|581]]

![[Pasted image 20261217154754.png|602]]

![[Pasted image 20261217154808.png|590]]

> <mark style="background:#fff88f">可以看到，GPIO子系统，他帮你管理GPIO资源，所以就不会出现混乱的情况了，所以GPIO子系统内部，肯定是有静态的资源，用来管理的数据结构的。</mark>


---

## LED驱动编写

驱动程序大致分为三个部分，
- 第一部分，编写平台设备驱动的**入口和出口函数**。
- 第二部分，编写平台设备的.**probe函数**, 在probe函数中实现字符设备的注册和RGB灯的初始化。（**设备运行时资源准备**）
- 第三部分，编写字符设备函数集，实现open和write函数。

1. 平台驱动框架
```c
/*------------------第一部分----------------*/
static const struct of_device_id rgb_led[] = {
{ .compatible = "fire,rgb-led"},
  { /* sentinel */ }
};

/*定义平台驱动结构体*/
struct platform_driver led_platform_driver = {
    .probe = led_probe,
    .driver = {
            .name = "rgb-leds-platform",
            .owner = THIS_MODULE,
            .of_match_table = rgb_led,
    }
};

/*------------------第二部分----------------*/
/*驱动初始化函数*/
static int __init led_platform_driver_init(void)
{
    int error;

    error = platform_driver_register(&led_platform_driver);

    printk(KERN_EMERG "\tDriverState = %d\n",error);
    return 0;
}

/*------------------第三部分----------------*/
/*驱动注销函数*/
static void __exit led_platform_driver_exit(void)
{
    printk(KERN_EMERG "platform_driver_exit!\n");

    platform_driver_unregister(&led_platform_driver);
}

module_init(led_platform_driver_init);
module_exit(led_platform_driver_exit);

MODULE_LICENSE("GPL");
```


2. probe实现
```c
static int led_probe(struct platform_device *pdv)
{
  unsigned int  register_data = 0;  //用于保存读取得到的寄存器值
  int ret = 0;  //用于保存申请设备号的结果

    printk(KERN_EMERG "\t  match successed  \n");

    /*------------------第一部分---------------*/
    /*获取RGB的设备树节点*/
    rgb_led_device_node = of_find_node_by_path("/rgb_led");
    if(rgb_led_device_node == NULL)
    {
        printk(KERN_EMERG "\t  get rgb_led failed!  \n");
    }

    /*------------------第二部分---------------*/
    rgb_led_red = of_get_named_gpio(rgb_led_device_node, "rgb_led_red", 0);
    rgb_led_green = of_get_named_gpio(rgb_led_device_node, "rgb_led_green", 0);
    rgb_led_blue = of_get_named_gpio(rgb_led_device_node, "rgb_led_blue", 0);

    printk("rgb_led_red = %d,\n rgb_led_green = %d,\n rgb_led_blue = %d,\n", rgb_led_red,\
    rgb_led_green,rgb_led_blue);

    /*------------------第三部分---------------*/
    gpio_direction_output(rgb_led_red, 1);
    gpio_direction_output(rgb_led_green, 1);
    gpio_direction_output(rgb_led_blue, 1);

    /*------------------第四部分---------------*/
    /*---------------------注册 字符设备部分-----------------*/
    //第一步
    //采用动态分配的方式，获取设备编号，次设备号为0，
    //设备名称为rgb-leds，可通过命令cat  /proc/devices查看
    //DEV_CNT为1，当前只申请一个设备编号
    ret = alloc_chrdev_region(&led_devno, 0, DEV_CNT, DEV_NAME);
    if(ret < 0){
        printk("fail to alloc led_devno\n");
        goto alloc_err;
    }
    //第二步
    //关联字符设备结构体cdev与文件操作结构体file_operations
    led_chr_dev.owner = THIS_MODULE;
    cdev_init(&led_chr_dev, &led_chr_dev_fops);
    //第三步
    //添加设备至cdev_map散列表中
    ret = cdev_add(&led_chr_dev, led_devno, DEV_CNT);
    if(ret < 0)
    {
        printk("fail to add cdev\n");
        goto add_err;
    }

    //第四步
    /*创建类 */
    class_led = class_create(THIS_MODULE, DEV_NAME);

    /*创建设备*/
    device = device_create(class_led, NULL, led_devno, NULL, DEV_NAME);

    return 0;

add_err:
    //添加设备失败时，需要注销设备号
    unregister_chrdev_region(led_devno, DEV_CNT);
    printk("\n error! \n");
alloc_err:

    return -1;
}
```


3. cdev操作方法部分
```c
/*------------------第一部分---------------*/
/*字符设备操作函数集*/
static struct file_operations  led_chr_dev_fops =
{
    .owner = THIS_MODULE,
   .open = led_chr_dev_open,
    .write = led_chr_dev_write,
};

/*------------------第二部分---------------*/
/*字符设备操作函数集，open函数*/
static int led_chr_dev_open(struct inode *inode, struct file *filp)
{
    printk("\n open form driver \n");
    return 0;
}

/*------------------第三部分---------------*/
/*字符设备操作函数集，write函数*/
static ssize_t led_chr_dev_write(struct file *filp, const char __user *buf, size_t cnt, loff_t *offt)
{
    unsigned char write_data; //用于保存接收到的数据

    int error = copy_from_user(&write_data, buf, cnt);
    if(error < 0) {
            return -1;
    }

    /*设置 GPIO1_04 输出电平*/
    if(write_data & 0x04)
    {
            gpio_direction_output(rgb_led_red, 0);  // GPIO1_04引脚输出低电平，红灯亮
    }
    else
    {
            gpio_direction_output(rgb_led_red, 1);    // GPIO1_04引脚输出高电平，红灯灭
    }

    /*设置 GPIO4_20 输出电平*/
    if(write_data & 0x02)
    {
            gpio_direction_output(rgb_led_green, 0);  // GPIO4_20引脚输出低电平，绿灯亮
    }
    else
    {
            gpio_direction_output(rgb_led_green, 1);    // GPIO4_20引脚输出高电平，绿灯灭
    }

    /*设置 GPIO4_19 输出电平*/
    if(write_data & 0x01)
    {
            gpio_direction_output(rgb_led_blue, 0);  // GPIO4_19引脚输出低电平，蓝灯亮
    }
    else
    {
            gpio_direction_output(rgb_led_blue, 1);    // GPIO4_19引脚输出高电平，蓝灯灭
    }

    return 0;
}
```


---


**对，你的整体理解已经非常接近 Linux 驱动开发的本质了。** 从我们作为嵌入式 Linux 二次开发者的角度来看，确实是这样。

不过需要再精确一点，区分**子系统（Subsystem）**和**控制器驱动（Controller Driver）**这两个层次。

## 一、整个软件架构

```
                 我们编写的 LED 驱动
                  （设备消费者）
                          │
             ┌────────────┴────────────┐
             │                         │
             ▼                         ▼
      Linux pinctrl API          Linux GPIO API
             │                         │
═════════════╪═════════════════════════╪══════════
             │       Linux 通用框架      │
             ▼                         ▼
       pinctrl 子系统              GPIO 子系统
       pinctrl core               gpiolib
             │                         │
═════════════╪═════════════════════════╪══════════
             │       SoC 控制器驱动      │
             ▼                         ▼
      i.MX6UL pinctrl驱动          i.MX GPIO驱动
      pinctrl-imx6ul.c            gpio-mxc.c
             │                         │
═════════════╪═════════════════════════╪══════════
             │         硬件层           │
             ▼                         ▼
        IOMUXC控制器               GPIO控制器
             │                         │
       引脚复用、电气属性           输入输出、读写电平
             │                         │
             └────────────┬────────────┘
                          ▼
                       物理引脚
```

其中：

- Linux 内核社区提供通用的子系统框架和 API。
- 芯片厂商及内核开发者负责实现各个 SoC 的控制器驱动。
- 我们负责设备树配置以及具体外设的驱动开发。

## 二、IOMUXC 和 GPIO 本身就是平台设备

你前面学习的平台设备驱动模型，在这里完全适用。

我刚刚查看了你服务器上的 Linux 6.6.164 内核源码。

### 2.1 IOMUXC 平台设备

设备树文件：

```
arch/arm/boot/dts/nxp/imx/imx6ul.dtsi
```

第736行：

```
iomuxc: pinctrl@20e0000 {
    compatible = "fsl,imx6ul-iomuxc";
    reg = <0x020e0000 0x4000>;
};
```

这就是一个硬件设备的描述，包含了控制器的寄存器基地址和地址空间大小。

它对应的驱动位于：

```
drivers/pinctrl/freescale/pinctrl-imx6ul.c
```

里面同样具有我们之前学习过的结构。

```
static struct platform_driver imx6ul_pinctrl_driver = {
    ...
};
```

匹配表中包含：

```
{
    .compatible = "fsl,imx6ul-iomuxc",
    .data = &imx6ul_pinctrl_info,
},
```

匹配成功之后执行 `probe()`，完成控制器初始化，并向 pinctrl 子系统注册自己的能力。

### 2.2 GPIO 平台设备

同样在 `imx6ul.dtsi` 的第459行：

```
gpio1: gpio@209c000 {
    compatible = "fsl,imx6ul-gpio", "fsl,imx35-gpio";
    reg = <0x0209c000 0x4000>;

    interrupts = <GIC_SPI 66 IRQ_TYPE_LEVEL_HIGH>,
                 <GIC_SPI 67 IRQ_TYPE_LEVEL_HIGH>;

    clocks = <&clks IMX6UL_CLK_GPIO1>;

    gpio-controller;
    #gpio-cells = <2>;

    ...
};
```

它对应的驱动位于：

```
drivers/gpio/gpio-mxc.c
```

里面也有：

```
static struct platform_driver mxc_gpio_driver = {
    ...
};
```

并且在初始化过程中调用：

```
devm_gpiochip_add_data(&pdev->dev, &port->gc, port);
```

将这个 GPIO 控制器注册到 Linux GPIO 子系统中。

所以你现在可以发现，IOMUXC、GPIO 控制器和我们之前编写的 LED 驱动，底层都遵循平台设备驱动模型。

## 三、为什么还需要一个子系统？

假设现在有三个不同厂商的 SoC。

```
                   我们编写的LED驱动
                          │
                 gpiod_set_value()
                          │
                          ▼
                   Linux GPIO子系统
                          │
           ┌──────────────┼──────────────┐
           │              │              │
           ▼              ▼              ▼
      NXP GPIO驱动    STM32 GPIO驱动   Rockchip GPIO驱动
           │              │              │
           ▼              ▼              ▼
       i.MX6ULL        STM32MP1          RK3588
```

这三个芯片的 GPIO 寄存器地址、寄存器布局、操作方式都可能不同。

但是对于我们编写 LED 驱动的人来说，都可以使用统一的接口：

```
gpiod_set_value(led_gpio, 1);
```

GPIO 子系统会根据 GPIO 描述符找到对应的 GPIO 控制器，调用其底层驱动提供的操作方法。

**子系统实现了不同厂商硬件之间的抽象和统一。**

## 四、对比我们之前编写的 LED 驱动

你之前写的 `platform_led` 实验中，需要自己操作五个寄存器。

```
struct led_data {
    void __iomem *va_dr;
    void __iomem *va_gdir;
    void __iomem *va_iomuxc_mux;
    void __iomem *va_ccm_ccgrx;
    void __iomem *va_iomux_pad;
};
```

当我们使用 Linux 提供的各个子系统之后，这些工作就可以分别交给对应的框架与控制器驱动。

|之前自己操作的寄存器|功能|现在由谁负责|
|---|---|---|
|`CCM_CCGR`|GPIO 时钟使能|GPIO控制器驱动与Clock子系统|
|`IOMUXC_MUX`|引脚复用|pinctrl子系统|
|`IOMUXC_PAD`|引脚电气属性|pinctrl子系统|
|`GPIO_GDIR`|输入输出方向|GPIO子系统|
|`GPIO_DR`|输出电平|GPIO子系统|

于是，我们自己的设备上下文甚至可以简化成：

```
struct led_data {
    struct gpio_desc *led_gpio;
};
```

设备树中配置：

```
led {
    compatible = "fire,my-led";

    pinctrl-names = "default";
    pinctrl-0 = <&pinctrl_led>;

    led-gpios = <&gpio1 4 GPIO_ACTIVE_LOW>;
};
```

驱动的 `probe()` 中：

```
led->led_gpio = devm_gpiod_get(
    &pdev->dev,
    "led",
    GPIOD_OUT_LOW
);

if (IS_ERR(led->led_gpio))
    return PTR_ERR(led->led_gpio);
```

控制 LED 亮灭：

```
/* 点亮LED */
gpiod_set_value(led->led_gpio, 1);

/* 熄灭LED */
gpiod_set_value(led->led_gpio, 0);
```

由于设备树中指定了 `GPIO_ACTIVE_LOW`，GPIO 子系统会自动处理逻辑值与实际电平之间的反转。

甚至对于 `pinctrl-0` 指定的默认引脚配置，设备核心层通常会在调用我们自己的 `probe()` 之前自动完成配置。

我在你服务器的 `drivers/base/dd.c` 中也确认了这个调用顺序：

```
/* 第695行 */
ret = pinctrl_bind_pins(dev);
```

```
/* 第718行 */
ret = call_driver_probe(dev, drv);
```

参考 [Linux pinctrl 子系统文档](https://docs.kernel.org/6.6/driver-api/pin-control.html) 和 [GPIO 消费者接口文档](https://docs.kernel.org/6.6/driver-api/gpio/consumer.html)。

## 五、这个思想还可以推广到其他子系统

实际上，你后面要学习的大部分 Linux 外设驱动都遵循类似的设计。

|Linux 子系统|底层硬件|二次开发常用 API|
|---|---|---|
|pinctrl|IOMUXC 控制器|`pinctrl_select_state()`|
|GPIO|GPIO 控制器|`gpiod_set_value()`|
|Clock|CCM 时钟控制器|`clk_prepare_enable()`|
|I2C|I2C 控制器|`i2c_transfer()`|
|SPI|SPI 控制器|`spi_sync()`|
|PWM|PWM 控制器|`pwm_apply_state()`|
|DMA|DMA 控制器|`dma_request_chan()`|
|IRQ|中断控制器|`request_irq()`|
|Regulator|电源管理硬件|`regulator_enable()`|

所以，嵌入式 Linux 驱动开发可以分为三个层次。

```
第一层：Linux 内核框架开发者
        设计通用子系统、数据结构、API
                  │
                  ▼
第二层：SoC / BSP 驱动开发者
        适配芯片硬件，实现控制器驱动
                  │
                  ▼
第三层：板级及外设驱动开发者
        编写设备树，调用子系统API
        实现LED、传感器、屏幕等具体功能
```

你现在学习的阶段，正是从直接操作寄存器，逐渐过渡到第三层的开发方式。

**我们常说的芯片原厂提供 Linux BSP，其中非常重要的一部分工作，就是将自己设计的 SoC 内部各个硬件控制器接入 Linux 已有的各个子系统，让下游开发者能够通过统一的 API 使用这些硬件。**


那么下来看一下完整的gpio子系统，和pinctrl子系统的详解
[[Linux-gpio子系统，pinctrl子系统详解]]

[[Linux-gpio子系统申请资源使用pinctrl子系统干什么？|为什么 GPIO 申请资源时还要经过 pinctrl？申请成功后，引脚一定切到了 GPIO 功能吗？]]
