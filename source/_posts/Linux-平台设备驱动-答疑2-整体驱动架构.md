
**对，你最后的结论是正确的。当前这份驱动，用户空间控制 LED 亮灭的方式只有一种，就是通过字符设备接口。**

你已经把这份驱动涉及的三个部分识别出来了。我们再把它们各自的职责梳理清楚。

## 一、整个驱动的架构

<mark style="background:#fff88f">这三个部分分别承担不同的工作。</mark>

|部分|用户空间路径|职责|能否直接控制 LED|
|---|---|---|---|
|字符设备|`/dev/led0`|提供用户空间操作接口|✅|
|设备类|`/sys/class/my_leds/led0`|设备分类、信息展示、属性管理|❌ 当前未实现控制属性|
|平台总线|`/sys/bus/platform/`|设备与驱动匹配、绑定、生命周期管理|❌|

它们之间的关系如下。

```
                  platform_bus_type
                         │
             ┌───────────┴───────────┐
             │                       │
       platform_device        platform_driver
          硬件资源                 驱动程序
             │                       │
             └───────────┬───────────┘
                         │
                   platform_match()
                         │
                       probe()
                         │
              获取资源、完成地址映射
                         │
                 struct led_data
                         │
            ┌────────────┴────────────┐
            │                         │
       struct cdev              struct device
            │                         │
      file_operations           Linux设备模型
            │                         │
       /dev/led0              /sys/class/my_leds/led0
            │                         │
       open/write                dev、uevent等
            │
         writel()
            │
          LED灯
```

## 二、第一部分：字符设备

你在 `led_pdrv.c` 中可以看到：

```
static const struct file_operations led_cdev_fops = {
    .owner = THIS_MODULE,
    .open = led_cdev_open,
    .write = led_cdev_write,
    .release = led_cdev_release,
};
```

这里实现了三个回调函数。

|函数|功能|
|---|---|
|`led_cdev_open()`|初始化时钟、引脚复用、GPIO方向，默认熄灭LED|
|`led_cdev_write()`|设置GPIO输出电平，控制LED亮灭|
|`led_cdev_release()`|关闭文件，保持当前LED状态|

注意，当前代码连 `.read` 都没有实现。

当用户执行：

```
echo 0 > /dev/led0
```

整个调用过程可以简化为：

```
用户空间
    │
    ├── open("/dev/led0")
    │       └── led_cdev_open()
    │               └── 初始化GPIO
    │
    ├── write(fd, "0\n", 2)
    │       └── led_cdev_write()
    │               └── led_set_level()
    │                       └── writel()
    │                               └── LED亮
    │
    └── close(fd)
            └── led_cdev_release()
```

这里还有一个概念需要精确一下。

**devtmpfs 负责管理 `/dev` 下的设备节点，VFS 和字符设备框架负责将用户的文件操作转发到驱动的 `file_operations`。**

## 三、第二部分：为什么有 `/sys/class`，却没有 show、store？

你观察得很仔细。

回忆一下之前我们做的 `class_device_myled` 实验。

当时我们有这样的代码：

```
static DEVICE_ATTR_RW(brightness);
```

还实现了：

```
static ssize_t brightness_show(...);

static ssize_t brightness_store(...);
```

最后调用：

```
device_create_file(
    led_device,
    &dev_attr_brightness
);
```

因此才有了：

```
/sys/class/myled/led0/
└── brightness
```

可以通过下列方式操作：

```
echo 1 | sudo tee /sys/class/myled/led0/brightness
```

但是现在这个平台驱动中，我们只做了这些事情。

### 1. 创建 class

```
my_led_class = class_create("my_leds");
```

### 2. 初始化 device

```
dev = &led->cdev_dev;

device_initialize(dev);

dev->release = led_device_release;
dev->parent = &pdev->dev;
dev->class = my_led_class;
dev->devt = MKDEV(MAJOR(led_base), pdev->id);

dev_set_name(dev, "led%d", pdev->id);
```

### 3. 注册 device 和 cdev

```
cdev_device_add(&led->led_cdev, dev);
```

其内部会调用：

```
cdev_add(...);

device_add(...);
```

至此就结束了。

我们没有额外定义任何 LED 控制属性。

所以预期的目录结构是：

```
/sys/class/my_leds/led0/
├── dev
├── device -> ...
├── power/
├── subsystem -> ...
└── uevent
```

你可能又要问了，既然没有实现 `show()` 和 `store()`，为什么还有 `dev`、`uevent` 这些属性文件？

因为这些是 **Linux 设备核心层自动提供的通用属性**。

我刚刚查看了你服务器上的 Linux 6.6.164 源码，在 `drivers/base/core.c` 的 `device_add()` 中就有：

```
device_create_file(dev, &dev_attr_uevent);
```

以及设备号有效时执行的：

```
device_create_file(dev, &dev_attr_dev);

devtmpfs_create_node(dev);
```

这些通用属性对应的回调函数由内核实现。

例如：

```
cat /sys/class/my_leds/led0/dev
```

可能输出：

```
240:0
```

即该设备的主设备号和次设备号。

**创建 class 和 device 就可以在 sysfs 中展示设备。是否额外提供控制属性，由驱动开发者决定。** [Linux 6.6 sysfs 文档](https://docs.kernel.org/6.6/filesystems/sysfs.html)

## 四、第三部分：platform 平台总线

你对这一部分的理解基本正确。

在这个实验中，platform 框架承担了整个驱动的组织和生命周期管理工作。

```
led_pdev.c
    │
    ├── 寄存器物理地址        （硬件资源）
    ├── GPIO引脚编号         （软件资源）
    ├── 时钟寄存器偏移        （软件资源）
    └── 设备ID              （pdev的属性，表示同类设备编号）
              │
              ▼
       platform_device
              │
        platform总线匹配
              │
              ▼
       led_pdrv_probe()
              │
              ├── 获取platform_data        （获取软件资源信息）
              ├── 获取resource             （获取硬件资源信息）
              ├── ioremap地址映射          （处理设备资源->上下文驱动资源，绑定到pdev中）
              ├── 初始化字符设备            （cdev的fops分支）
              └── 注册设备模型中的device    （class, device的属性管理分支）
```

当 `probe()` 成功执行完毕，字符设备也就准备好了。

之后用户每次执行：

```
echo 0 > /dev/led0
echo 1 > /dev/led0
```

都不需要重新经过 `platform_match()` 和 `probe()`。

直接通过字符设备接口操作硬件即可。

## 五、那能不能同时提供两种控制方式？

**当然可以。**

假设我们在当前驱动中再增加一个属性：

```
static DEVICE_ATTR_RW(brightness);
```

实现相应的 `brightness_show()`、`brightness_store()`，并注册到 `led->cdev_dev` 上。同时将 GPIO 初始化移到 `probe()`，使 sysfs 也能独立操作硬件。

那么整个架构就会变成：

```
                 用户空间
                     │
        ┌────────────┴─────────────┐
        │                          │
    /dev/led0         /sys/class/my_leds/led0/brightness
        │                          │
     write()                    store()
        │                          │
        └────────────┬─────────────┘
                     │
              led_set_level()
                     │
                  writel()
                     │
                   GPIO
                     │
                    LED
```

这样我们就可以设计两种操作接口，共用底层硬件控制函数。

## 六、还有一个值得你现在理解的细节

我看到你在源码中添加了这样的注释：

```
dev->parent = &pdev->dev;  //作为子设备？
```

**是的，你的理解完全正确。**

这里实际上存在两个不同的 `struct device` 实例。

```
struct platform_device {
    struct device dev;
    ...
};
```

以及我们自己定义的：

```
struct led_data {
    ...
    struct cdev led_cdev;
    struct device cdev_dev;
};
```

它们通过 `parent` 建立了父子关系。

```
platform_device
    │
    └── struct device dev          父设备
                │
                └── struct device cdev_dev   子设备
```

一个描述平台硬件设备，一个描述驱动创建的字符设备。

而 `/sys/bus/platform` 和 `/sys/class/my_leds` 分别从总线和设备类别的角度组织这些设备。

你可以将当前整个实验归纳为：

**platform 框架负责让驱动找到并管理硬件，设备模型负责组织和展示设备，字符设备框架负责向用户空间提供 LED 控制接口。**