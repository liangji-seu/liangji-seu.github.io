你记得没错，Linux 内核中最基础、最常用的动态内存申请函数就是 `kmalloc()`。

而 `kzalloc()` 是在 `kmalloc()` 的基础上增加了**内存清零**功能。

Linux 内核提供了很多内存申请接口，主要区别在于以下几个方面。

- 申请的内存是否初始化为零。
- 申请的内存是否要求物理地址连续。
- 申请内存时是否允许当前线程睡眠。
- 申请的内存由谁负责释放。
- 申请的是单个对象、数组还是整页内存。

我们结合你现在学习的驱动开发来系统梳理一下。

# 一、内核常用内存申请函数总览

|申请函数|自动清零|物理连续|释放函数|主要用途|
|---|---|---|---|---|
|`kmalloc()`|否|是|`kfree()`|普通小块内存|
|`kzalloc()`|是|是|`kfree()`|结构体实例|
|`kcalloc()`|是|是|`kfree()`|数组|
|`kmalloc_array()`|否|是|`kfree()`|数组|
|`krealloc()`|默认否|是|`kfree()`|调整已分配内存大小|
|`vmalloc()`|否|不保证|`vfree()`|大块内存|
|`vzalloc()`|是|不保证|`vfree()`|大块清零内存|
|`kvmalloc()`|否|不保证|`kvfree()`|优先尝试 kmalloc|
|`kvzalloc()`|是|不保证|`kvfree()`|大块清零内存|
|`devm_kmalloc()`|否|是|自动释放|驱动设备资源|
|`devm_kzalloc()`|是|是|自动释放|驱动私有数据|
|`devm_kcalloc()`|是|是|自动释放|驱动中的数组|
|`alloc_pages()`|默认否|是|`__free_pages()`|按页申请内存|
|`kmem_cache_alloc()`|默认否|单个对象连续|`kmem_cache_free()`|大量重复的同类型对象|

对于你目前的学习阶段，优先掌握前面几种，尤其是 `kmalloc`、`kzalloc`、`vmalloc` 和 `devm_kzalloc`。

# 二、kmalloc() —— 最基础的内核内存申请

在用户空间中，我们一般这样申请内存。

```
#include <stdlib.h>

int *p = malloc(sizeof(int));

free(p);
```

在内核空间中，对应的写法为：

```
#include <linux/slab.h>

int *p = kmalloc(sizeof(int), GFP_KERNEL);

if (!p)
    return -ENOMEM;

kfree(p);
```

## 2.1 函数原型

```
void *kmalloc(size_t size, gfp_t flags);
```

|参数|含义|
|---|---|
|`size`|申请的内存大小，单位为字节|
|`flags`|内存申请行为标志|
|返回值|成功返回内核虚拟地址，普通非零大小申请失败返回 `NULL`|

例如：

```
struct led_data *led;

led = kmalloc(sizeof(struct led_data), GFP_KERNEL);
```

此时已经获得了一个 `struct led_data` 大小的内存空间。

但是里面的数据没有清零保证。

```
led
 │
 ▼
struct led_data
┌─────────────────────────┐
│ led_pin       = ???     │
│ clk_regshift  = ???     │
│ va_dr         = ???     │
│ va_gdir       = ???     │
│ va_iomuxc_mux = ???     │
│ led_cdev      = ???     │
│ cdev_dev      = ???     │
│ online        = ???     │
└─────────────────────────┘
```

如果需要清零，可以自己调用：

```
memset(led, 0, sizeof(*led));
```

当然，前提是已经检查申请成功。

# 三、kzalloc() —— 申请内存并清零

你现在的 `led_pdrv.c` 第181行中使用的就是：

```
led = kzalloc(sizeof(*led), GFP_KERNEL);

if (!led)
    return -ENOMEM;
```

其中字母 `z` 可以理解为 **zero**。

## 3.1 内核源码实现

我查看了你服务器上的 Linux 6.6.164 源码。

文件位置为 `include/linux/slab.h:719`。

```
static inline void *kzalloc(size_t size, gfp_t flags)
{
    return kmalloc(size, flags | __GFP_ZERO);
}
```

你可以看到，它的实现非常简单。

在 `kmalloc()` 的申请标志中额外增加一个：

```
__GFP_ZERO
```

因此下面两段代码在申请成功后的初始化效果相同。

```
led = kmalloc(sizeof(*led), GFP_KERNEL);

if (!led)
    return -ENOMEM;

memset(led, 0, sizeof(*led));
```

```
led = kzalloc(sizeof(*led), GFP_KERNEL);

if (!led)
    return -ENOMEM;
```

此时的内存状态如下。

```
led
 │
 ▼
struct led_data
┌─────────────────────────┐
│ led_pin       = 0       │
│ clk_regshift  = 0       │
│ va_dr         = NULL    │
│ va_gdir       = NULL    │
│ va_iomuxc_mux = NULL    │
│ led_cdev      = 全零    │
│ cdev_dev      = 全零    │
│ online        = false   │
└─────────────────────────┘
```

需要注意，**内存清零和结构体的功能初始化是两件事情。**

即使使用了 `kzalloc()`，后续仍然需要调用：

```
cdev_init(&led->led_cdev, &led_cdev_fops);

device_initialize(&led->cdev_dev);
```

因为这些函数还负责初始化链表、引用计数、操作函数表等内容。

---

# 四、kcalloc() —— 申请数组内存

对应用户空间的 `calloc()`。

## 4.1 函数原型

```
void *kcalloc(size_t n, size_t size, gfp_t flags);
```

假设你想一次性申请三个 LED 实例，可以这样写：

```
struct led_data *leds;

leds = kcalloc(3, sizeof(*leds), GFP_KERNEL);

if (!leds)
    return -ENOMEM;
```

内存布局如下。

```
leds
 │
 ▼
┌──────────────────────┐
│ leds[0]              │
│ struct led_data      │
├──────────────────────┤
│ leds[1]              │
│ struct led_data      │
├──────────────────────┤
│ leds[2]              │
│ struct led_data      │
└──────────────────────┘
```

访问方法和普通 C 语言数组一样。

```
leds[0].led_pin = 4;
leds[1].led_pin = 20;
leds[2].led_pin = 19;
```

释放时：

```
kfree(leds);
```

## 4.2 为什么不直接使用 kzalloc？

你可能会想到：

```
leds = kzalloc(3 * sizeof(*leds), GFP_KERNEL);
```

这样也可以。

但是 `kcalloc()` 还提供了乘法溢出检查。

你服务器上的内核源码 `include/linux/slab.h:666`：

```
static inline void *kcalloc(size_t n,
                            size_t size,
                            gfp_t flags)
{
    return kmalloc_array(n, size, flags | __GFP_ZERO);
}
```

继续看 `kmalloc_array()` 的核心逻辑：

```
size_t bytes;

if (unlikely(check_mul_overflow(n, size, &bytes)))
    return NULL;
```

所以，当你需要申请数组，尤其是数组元素数量由外部传入时，优先使用：

```
kcalloc(n, sizeof(*p), GFP_KERNEL);
```

---

# 五、kmalloc 和 vmalloc 的区别

这是 Linux 内存管理中非常经典的一个知识点。

我们知道 CPU 通过 MMU 将虚拟地址转换为物理地址。

在 Linux 中，虚拟地址连续，并不意味着物理地址一定连续。

## 5.1 kmalloc()

`kmalloc()` 申请的内存在内核虚拟地址和物理地址上都连续。

```
内核虚拟地址空间                   物理内存空间
┌──────────────┐                 ┌──────────────┐
│ 0xC0000000   │────────────────►│ 0x80000000   │
├──────────────┤                 ├──────────────┤
│ 0xC0001000   │────────────────►│ 0x80001000   │
├──────────────┤                 ├──────────────┤
│ 0xC0002000   │────────────────►│ 0x80002000   │
├──────────────┤                 ├──────────────┤
│ 0xC0003000   │────────────────►│ 0x80003000   │
└──────────────┘                 └──────────────┘

     连续                              连续
```

## 5.2 vmalloc()

`vmalloc()` 申请的内核虚拟地址连续，底层物理页可以分散。

```
内核虚拟地址空间                   物理内存空间
┌──────────────┐
│ 0xD0000000   │────────────────► 0x80005000
├──────────────┤
│ 0xD0001000   │────────────────► 0x90003000
├──────────────┤
│ 0xD0002000   │────────────────► 0x81007000
├──────────────┤
│ 0xD0003000   │────────────────► 0x82001000
└──────────────┘

     连续                            可以分散
```

以上地址仅用于示意。

使用方法：

```
#include <linux/vmalloc.h>

void *buf;

buf = vmalloc(1024 * 1024);

if (!buf)
    return -ENOMEM;

/* 使用内存 */

vfree(buf);
```

如果需要清零：

```
buf = vzalloc(1024 * 1024);
```

## 5.3 两者的对比

|特性|kmalloc|vmalloc|
|---|---|---|
|虚拟地址连续|是|是|
|物理地址连续|是|不保证|
|分配开销|通常较小|通常较大|
|大块内存申请|容易受物理内存碎片影响|更有优势|
|释放方法|`kfree()`|`vfree()`|
|中断上下文|可配合合适的 GFP 标志|普通 `vmalloc()` 不适用|
|典型用途|驱动结构体、小缓冲区|大型软件缓冲区|

如果只是申请一个 `struct led_data`，直接使用 `kzalloc()` 就非常合适。

## 5.4 kvmalloc()

Linux 还提供了一种结合两者特点的方法。

```
buf = kvmalloc(size, GFP_KERNEL);
```

可以简化理解为：

```
              kvmalloc()
                  │
                  ▼
             尝试 kmalloc
                  │
            ┌─────┴─────┐
            │           │
           成功        失败
            │           │
            │           ▼
            │     条件允许时尝试 vmalloc
            │           │
            └─────┬─────┘
                  ▼
               返回地址
```

对应的清零版本：

```
buf = kvzalloc(size, GFP_KERNEL);
```

释放：

```
kvfree(buf);
```

因此，使用 `kvmalloc()` 得到的内存，也不能假设其物理地址一定连续。

---

# 六、devm_kzalloc() —— 驱动开发中非常常用

这应该是你接下来学习各种 Linux 驱动时，最经常看到的内存申请函数之一。

```
struct led_data *led;

led = devm_kzalloc(&pdev->dev,
                   sizeof(*led),
                   GFP_KERNEL);

if (!led)
    return -ENOMEM;
```

相比普通的 `kzalloc()`，它多传入了一个参数：

```
&pdev->dev
```

这个参数的作用就是指定这块资源由哪个设备管理。

`devm` 表示 **device-managed，设备管理的资源**。

Linux 中有一套专门的资源管理机制，叫做 **devres（Device Resource Management）**。

## 6.1 普通 kzalloc 的资源管理

```
static int led_probe(struct platform_device *pdev)
{
    struct led_data *led;

    led = kzalloc(sizeof(*led), GFP_KERNEL);

    if (!led)
        return -ENOMEM;

    platform_set_drvdata(pdev, led);

    return 0;
}
```

假设该结构体的生命周期完全跟随驱动绑定，没有其他外部引用，那么可以在解绑时手动释放。

```
static void led_remove(struct platform_device *pdev)
{
    struct led_data *led;

    led = platform_get_drvdata(pdev);

    kfree(led);
}
```

对应关系：

```
probe()
   │
   ├── kzalloc()
   │       │
   │       ▼
   │    led_data
   │       │
   │       │ 驱动负责管理
   │       │
remove()   │
   │       │
   └── kfree()
```

## 6.2 devm_kzalloc 的资源管理

```
static int led_probe(struct platform_device *pdev)
{
    struct led_data *led;

    led = devm_kzalloc(&pdev->dev,
                       sizeof(*led),
                       GFP_KERNEL);

    if (!led)
        return -ENOMEM;

    platform_set_drvdata(pdev, led);

    return 0;
}
```

这块内存会被纳入设备的资源管理机制。

```
pdev->dev
struct device
┌──────────────────────────┐
│ driver_data ─────────────┼────► led_data
│                          │         ▲
│ devres_head ─────────────┼──┐      │
└──────────────────────────┘  │      │
                              ▼      │
                        devres资源链表
                        ┌─────────────┐
                        │ 内存资源 ───┼──┘
                        ├─────────────┤
                        │ 释放回调    │
                        └─────────────┘
```

当驱动解绑或者 `probe()` 失败时，内核会清理相应的托管资源。

所以对这块内存通常不需要再手动调用 `kfree()`。

## 6.3 常见的 devm 系列函数

这种机制不仅可以管理内存，还可以管理很多其他资源。

|普通申请接口|设备托管接口|普通释放接口|
|---|---|---|
|`kmalloc()`|`devm_kmalloc()`|`kfree()`|
|`kzalloc()`|`devm_kzalloc()`|`kfree()`|
|`kcalloc()`|`devm_kcalloc()`|`kfree()`|
|`ioremap()`|`devm_ioremap()`|`iounmap()`|
|`request_irq()`|`devm_request_irq()`|`free_irq()`|
|`gpiod_get()`|`devm_gpiod_get()`|`gpiod_put()`|
|`clk_get()`|`devm_clk_get()`|`clk_put()`|

你后面学习 GPIO 子系统、I2C 驱动、中断驱动时，会大量遇到这些函数。

---

# 七、为什么我们现在的 LED 驱动使用 kzalloc，而教材使用 devm_kzalloc？

这个问题非常值得你理解，因为涉及到了**对象的生命周期**。

教材的代码是：

```
cur_led = devm_kzalloc(&pdev->dev,
                       sizeof(struct led_data),
                       GFP_KERNEL);
```

我之前给你写的实验代码是：

```
led = kzalloc(sizeof(*led), GFP_KERNEL);
```

这是有意选择的。

还记得我们的结构体吗？

```
struct led_data {
    unsigned int led_pin;
    unsigned int clk_regshift;

    void __iomem *va_dr;
    void __iomem *va_gdir;
    void __iomem *va_iomuxc_mux;
    void __iomem *va_ccm_ccgrx;
    void __iomem *va_iomux_pad;

    struct cdev led_cdev;
    struct device cdev_dev;

    bool online;
};
```

其中包含了字符设备和对应的设备对象。

考虑下面这种情况。

```
用户进程                       平台驱动
    │                              │
    │ open("/dev/led0")            │
    │                              │
    │ filp->private_data ───────► led_data
    │                              │
    │                         平台设备解绑
    │                              │
    │                          remove()
    │                              │
    │                       devres释放资源
    │                              │
    │ write(fd, ...)               │
    │                              │
    └── 再次访问 led_data ────────► ???
```

如果 `led_data` 已经被提前释放，仍然打开的文件描述符就可能访问已经释放的内存，产生 **Use After Free（UAF）**。

所以你现在的代码使用了：

```
led = kzalloc(sizeof(*led), GFP_KERNEL);
```

并设置：

```
dev->release = led_device_release;
```

最终在设备引用释放完毕后，由下面这个函数负责释放内存。

```
static void led_device_release(struct device *dev)
{
    struct led_data *led;

    led = container_of(dev,
                       struct led_data,
                       cdev_dev);

    kfree(led);
}
```

而寄存器映射仍然可以使用：

```
devm_ioremap(&pdev->dev, ...);
```

因为驱动在解绑过程中已经通过 `online` 标志和互斥锁阻止后续文件操作继续访问这些映射。

```
struct led_data
│
├── 自身内存
│   ├── kzalloc()
│   └── led_device_release() 中 kfree()
│
└── 寄存器映射
    ├── devm_ioremap()
    └── 平台驱动解绑后自动解除映射
```

**选择普通申请接口还是 devm 接口，要看这块资源的生命周期由谁决定。**

---

# 八、GFP_KERNEL 又是什么意思？

几乎所有前面介绍的内存申请函数，都涉及到了这个参数。

```
kmalloc(size, GFP_KERNEL);
```

GFP 的全称是 `Get Free Pages`。

它用于告诉内核内存分配器，在申请内存时可以采取哪些行为。

例如，当前系统的空闲内存不足，内核是否可以让当前任务睡眠，尝试回收内存后再进行分配？

## 8.1 常见的 GFP 标志

|标志|是否允许睡眠|典型使用场景|
|---|---|---|
|`GFP_KERNEL`|允许|普通内核代码、驱动 probe|
|`GFP_ATOMIC`|不允许|需要使用部分应急储备的原子上下文|
|`GFP_NOWAIT`|不允许|无法等待，分配失败可以接受|
|`GFP_USER`|允许|为用户空间用途申请页面|
|`__GFP_ZERO`|由其他标志决定|要求返回的内存清零|
|`GFP_DMA`|由组合标志决定|限制从特定 DMA 内存区域分配|

例如：

```
/* 普通进程上下文 */
p = kmalloc(1024, GFP_KERNEL);
```

```
/* 不能睡眠，且需要较高分配成功机会的场景 */
p = kmalloc(1024, GFP_ATOMIC);
```

```
/* 普通申请，同时要求清零 */
p = kmalloc(1024, GFP_KERNEL | __GFP_ZERO);
```

最后这个就是：

```
p = kzalloc(1024, GFP_KERNEL);
```

你目前在 `probe()`、模块初始化函数等普通可睡眠上下文中，通常使用 `GFP_KERNEL` 就可以了。[Linux 6.6 内存分配指南](https://docs.kernel.org/6.6/core-api/memory-allocation.html)

---

# 九、这些内存申请函数在内核中的层次关系

如果再往下面深入一层，就会涉及 Linux 的内存管理子系统。

```
                    驱动程序
                       │
        ┌──────────────┼──────────────────┐
        │              │                  │
  devm_kzalloc      kzalloc            vzalloc
        │              │                  │
  devm_kmalloc      kmalloc            vmalloc
        │              │                  │
        └──────────────┤                  │
                       │                  │
               ┌───────┴────────┐         │
               │                │         │
            小块内存         较大内存    申请多个物理页
               │                │         │
               ▼                │         ├── 建立连续虚拟地址映射
         SLAB / SLUB            │         │
          对象分配器            │         │
               │                │         │
               └────────────────┼─────────┘
                                │
                                ▼
                          Page Allocator
                            页分配器
                                │
                                ▼
                           Buddy System
                             伙伴系统
                                │
                                ▼
                            物理内存
```

这是简化后的层次关系。

其中：

- **Buddy System**：负责以页为单位管理物理内存。
- **SLUB**：将物理页进一步划分成小块对象，提高小块内存的分配效率。
- **kmalloc**：提供通用的内核动态内存申请接口。
- **vmalloc**：通过页表映射提供连续的内核虚拟地址空间。
- **devm**：在资源申请接口外增加设备生命周期管理机制。

# 十、现阶段怎么选择？

对于你当前学习 Linux 驱动开发的场景，可以先按照下面的思路选择。

```
需要动态申请内存
       │
       ├── 普通结构体
       │       └── kzalloc()
       │
       ├── 普通缓冲区
       │       └── kmalloc()
       │
       ├── 结构体数组
       │       └── kcalloc()
       │
```