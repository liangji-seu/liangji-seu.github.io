
前面学习了platform_device, cdev, i2c_adapter， 这些结构体定义，其实都是继承的dev，也就是struct device

我现在复习一下这个一个device实例，究竟表达什么信息，继承他又需要增加什么信息

device_initialize, device_add，都干了些什么吗

> 这个问题非常关键。你之前学习了 `platform`、`class`、`cdev`、`pinctrl`、`gpio`，现在又学习了 `i2c`，实际上它们都涉及 Linux 的设备模型（Device Model）。



# 一、先理解这两个函数的关系

首先来看一个非常简单的函数。

源码位置 `drivers/base/core.c:3858`

```
int device_register(struct device *dev)
{
    device_initialize(dev);
    return device_add(dev);
}
```

原来我们平时使用的 `device_register()` 就是这两个函数的组合。

|函数|作用|
|---|---|
|`device_initialize()`|初始化设备对象内部的数据结构|
|`device_add()`|将设备正式加入 Linux 设备模型|
|`device_register()`|完成上述两个操作|
|`device_del()`|将设备从设备模型中移除|
|`put_device()`|减少设备的引用计数|
|`device_unregister()`|调用 `device_del()` 和 `put_device()`|

整体生命周期如下。

```
申请设备结构体内存
        │
        ▼
device_initialize()
        │
        │  初始化引用计数、锁、链表等
        ▼
device_add()
        │
        │  加入设备模型
        │  创建 sysfs 目录
        │  加入总线设备链表
        │  尝试匹配驱动
        ▼
    设备正常工作
        │
        ▼
device_del()
        │
        │  解除驱动绑定
        │  移除各种管理关系
        ▼
put_device()
        │
        ▼
引用计数归零后执行 release()
```

那么问题来了，**所谓的加入设备模型，究竟是加入了什么数据结构？**

这才是我们今天需要重点理解的内容。

# 二、Linux 设备模型的核心数据结构

## 2.1 struct device

我们之前已经见过很多种设备结构体了。

```
struct platform_device {
    const char *name;
    int id;

    struct device dev;

    /* ... */
};
```

```
struct i2c_adapter {
    const struct i2c_algorithm *algo;

    struct device dev;

    int nr;
    /* ... */
};
```

```
struct i2c_client {
    unsigned short addr;

    struct i2c_adapter *adapter;

    struct device dev;

    /* ... */
};
```

你会发现，无论什么类型的设备，里面都内嵌了一个 `struct device`。

```
struct platform_device
├── name
├── id
└── struct device dev
              │
struct i2c_adapter
├── algo      │
├── nr        │
└── struct device dev
              │
struct i2c_client
├── addr      │
├── adapter   │
└── struct device dev
              │
              ▼
       Linux 统一设备模型
```

Linux 设备模型通过这个统一的 `struct device` 管理各种不同类型的设备。

我们来看它的核心成员。

源码位置 `include/linux/device.h`，下面只保留当前需要关注的成员。

```
struct device {
    struct kobject kobj;

    struct device *parent;

    struct device_private *p;

    const struct device_type *type;

    const struct bus_type *bus;

    struct device_driver *driver;

    void *driver_data;

    const struct class *class;

    dev_t devt;

    struct device_node *of_node;

    void (*release)(struct device *dev);

    /* ... */
};
```

|成员|作用|
|---|---|
|`kobj`|底层对象管理、引用计数、sysfs|
|`parent`|指向父设备|
|`p`|设备模型内部的管理数据|
|`type`|设备具体类型|
|`bus`|所属总线类型|
|`driver`|当前绑定的驱动|
|`driver_data`|驱动程序保存的私有数据|
|`class`|所属设备类别|
|`devt`|设备号|
|`of_node`|对应的设备树节点|
|`release`|设备最终释放时的回调之一|

这里尤其需要关注一个你以前可能一直忽略的成员。

```
struct device_private *p;
```

**设备模型管理设备的很多秘密，就藏在这个结构体中。**

## 2.2 struct device_private

源码位置 `drivers/base/base.h:109`

```
struct device_private {
    struct klist klist_children;

    struct klist_node knode_parent;

    struct klist_node knode_driver;

    struct klist_node knode_bus;

    struct klist_node knode_class;

    /* ... */

    struct device *device;
};
```

看到这些成员，你应该就有一点感觉了。

这里面有大量的链表节点。

`klist` 是内核在普通链表基础上增加了引用管理和安全遍历机制的一种链表。

可以先这样理解。

|成员|作用|
|---|---|
|`klist_children`|管理自己的所有子设备|
|`knode_parent`|将自己挂入父设备的子设备链表|
|`knode_driver`|将自己挂入驱动管理的设备链表|
|`knode_bus`|将自己挂入总线的设备链表|
|`knode_class`|将自己挂入 class 的设备链表|
|`device`|反向指向自己的 `struct device`|

为什么一个设备需要这么多链表节点？

因为**同一个设备，可以同时存在于多个不同的管理关系中。**

```
                  struct device
                ┌────────────────┐
                │ parent         │
                │ bus            │
                │ driver         │
                │ class          │
                │ kobj           │
                │ p ─────────────┼───┐
                └────────────────┘   │
                                     ▼
                         struct device_private
                       ┌─────────────────────┐
父设备的子设备链表 ──────►│ knode_parent        │
                       │                     │
总线的设备链表 ─────────►│ knode_bus           │
                       │                     │
驱动的设备链表 ─────────►│ knode_driver        │
                       │                     │
class 的设备链表 ───────►│ knode_class         │
                       │                     │
                       │ klist_children ─────┼──► 自己的子设备
                       │                     │
                       │ device ─────────────┼──► 自己的 device
                       └─────────────────────┘
```

注意，这是同一个设备实例。具体挂入哪些链表，取决于它是否有父设备、总线、class，以及是否成功绑定驱动。

另外，你之前学习的：

```
platform_set_drvdata(pdev, led);
```

操作的是 `dev.driver_data`。

这里的 `dev.p` 则由 Linux 设备模型内部使用，两者用途不同。

# 三、device_initialize() 到底做了什么？

源码位置 `drivers/base/core.c:3230`

省略部分代码后如下。

```
void device_initialize(struct device *dev)
{
    dev->kobj.kset = devices_kset;

    kobject_init(&dev->kobj, &device_ktype);

    INIT_LIST_HEAD(&dev->dma_pools);

    mutex_init(&dev->mutex);

    spin_lock_init(&dev->devres_lock);

    INIT_LIST_HEAD(&dev->devres_head);

    device_pm_init(dev);

    set_dev_node(dev, NUMA_NO_NODE);

    INIT_LIST_HEAD(&dev->links.consumers);

    INIT_LIST_HEAD(&dev->links.suppliers);

    INIT_LIST_HEAD(&dev->links.defer_sync);

    dev->links.status = DL_DEV_NO_DRIVER;

    /* ... */
}
```

我们分别来看。

## 3.1 初始化 kobject

```
dev->kobj.kset = devices_kset;

kobject_init(&dev->kobj, &device_ktype);
```

这里又引出了两个 Linux 设备模型的底层结构。

- `kobject`
- `kset`

### kobject

源码位置 `include/linux/kobject.h`

简化之后如下。

```
struct kobject {
    const char *name;

    struct list_head entry;

    struct kobject *parent;

    struct kset *kset;

    const struct kobj_type *ktype;

    struct kernfs_node *sd;

    struct kref kref;

    /* ... */
};
```

它负责一些所有内核对象都可能需要的基础功能。

- 对象名称
- 父子层级
- 引用计数
- sysfs 目录
- 对象释放机制

实际上，你现在看到的是一层一层的封装。

```
struct i2c_adapter
│
├── algo
├── nr
│
└── struct device dev
    │
    ├── bus
    ├── driver
    ├── parent
    │
    └── struct kobject kobj
        │
        ├── name
        ├── parent
        ├── kset
        ├── entry
        ├── sd
        └── kref
```

`i2c_adapter` 负责 I2C 特有的功能。

`device` 负责通用设备管理。

`kobject` 负责更加底层的对象管理。

### kset

可以先把 `kset` 理解成一组 `kobject` 的集合。

```
struct kset {
    struct list_head list;

    spinlock_t list_lock;

    struct kobject kobj;

    const struct kset_uevent_ops *uevent_ops;
};
```

这里的：

```
dev->kobj.kset = devices_kset;
```

指定这个设备对象将属于全局的 `devices_kset`。

它对应的就是我们熟悉的：

```
/sys/devices/
```

后续执行 `kobject_add()` 时，才会真正加入这个集合，并创建对应的 sysfs 目录。

## 3.2 初始化引用计数

在 `kobject_init()` 内部，会执行：

```
kref_init(&kobj->kref);
```

将引用计数初始化为 1。

以后如果其他模块需要持有这个设备，可以使用：

```
get_device(dev);
```

引用计数增加。

使用完之后：

```
put_device(dev);
```

引用计数减少。

```
device_initialize()
        │
        ▼
    引用计数 = 1
        │
    get_device()
        │
        ▼
    引用计数 = 2
        │
    put_device()
        │
        ▼
    引用计数 = 1
        │
    put_device()
        │
        ▼
    引用计数 = 0
        │
        ▼
     release()
```

这样就可以避免某个设备还有其他模块在使用时，其内存已经被提前释放。

## 3.3 初始化设备资源管理

```
spin_lock_init(&dev->devres_lock);

INIT_LIST_HEAD(&dev->devres_head);
```

你还记得之前学习的这些函数吗？

```
devm_kzalloc();

devm_ioremap_resource();

devm_request_irq();

devm_gpiod_get();
```

为什么这些函数申请的资源，可以在驱动解绑时自动释放？

其中一个关键原因就是这里的：

```
dev->devres_head
```

设备有一条专门管理资源的链表。

```
struct device
│
└── devres_head
       │
       ├── 内存申请记录
       ├── GPIO 申请记录
       ├── IRQ 申请记录
       └── 寄存器映射记录
```

驱动解绑或者 `probe()` 失败时，设备资源管理机制可以按照相应规则释放这些资源。

## 3.4 总结

执行完 `device_initialize()` 后：

- 引用计数已经初始化。
- 各种锁已经初始化。
- 设备资源管理链表已经初始化。
- 电源管理相关数据已经初始化。
- 设备依赖关系的链表已经初始化。

但是此时：

- 还没有创建对应的 sysfs 设备目录。
- 还没有加入总线设备链表。
- 还没有加入父设备的子设备链表。
- 还没有开始驱动匹配。

这些工作主要由接下来的 `device_add()` 完成。

# 四、device_add() 到底做了什么？

这是整个设备注册过程中最核心的函数之一。

源码位置 `drivers/base/core.c:3646`

我把里面的错误处理以及部分细节去掉，保留主要执行流程。

```
int device_add(struct device *dev)
{
    /* 1. 初始化内部管理结构 */
    device_private_init(dev);

    /* 2. 获取父设备 */
    parent = get_device(dev->parent);

    /* 3. 确定 kobject 层级 */
    kobj = get_device_parent(dev, parent);

    if (kobj)
        dev->kobj.parent = kobj;

    /* 4. 注册 kobject */
    kobject_add(&dev->kobj,
                dev->kobj.parent, NULL);

    /* 5. 创建 sysfs 属性 */
    device_create_file(dev, &dev_attr_uevent);

    device_add_class_symlinks(dev);

    device_add_attrs(dev);

    /* 6. 加入总线 */
    bus_add_device(dev);

    /* 7. 加入电源管理 */
    device_pm_add(dev);

    /* 8. 有设备号时创建 devtmpfs 节点 */
    if (MAJOR(dev->devt))
        devtmpfs_create_node(dev);

    /* 9. 通知其他模块和用户空间 */
    bus_notify(dev, BUS_NOTIFY_ADD_DEVICE);

    kobject_uevent(&dev->kobj, KOBJ_ADD);

    /* 10. 尝试匹配驱动 */
    bus_probe_device(dev);

    /* 11. 加入父设备的子设备链表 */
    if (parent)
        klist_add_tail(
            &dev->p->knode_parent,
            &parent->p->klist_children);

    /* 12. 加入 class 的设备链表 */
    /* ... */
}
```

下面逐个拆解。

# 五、第一步，申请设备内部管理结构

```
device_private_init(dev);
```

源码位置 `drivers/base/core.c:3607`

```
static int device_private_init(struct device *dev)
{
    dev->p = kzalloc(sizeof(*dev->p), GFP_KERNEL);

    if (!dev->p)
        return -ENOMEM;

    dev->p->device = dev;

    klist_init(&dev->p->klist_children,
               klist_children_get,
               klist_children_put);

    INIT_LIST_HEAD(&dev->p->deferred_probe);

    return 0;
}
```

这里终于申请了我们刚才介绍的 `device_private`。

```
struct device
┌─────────────────┐
│                 │
│ p ──────────────┼──────┐
│                 │      │
└─────────────────┘      ▼
       ▲          struct device_private
       │          ┌──────────────────┐
       └──────────┤ device           │
                  │ klist_children   │
                  │ knode_parent     │
                  │ knode_driver     │
                  │ knode_bus        │
                  │ knode_class      │
                  └──────────────────┘
```

两个结构体通过指针建立了双向联系。

这里也说明了为什么我们自己定义一个 `struct device` 时，不需要手动申请这些设备管理结构。

内核会在 `device_add()` 中完成。

# 六、第二步，建立设备层级，创建 sysfs 目录

```
parent = get_device(dev->parent);

kobj = get_device_parent(dev, parent);

dev->kobj.parent = kobj;

kobject_add(&dev->kobj, dev->kobj.parent, NULL);
```

还记得我们前面分析 i.MX6ULL 的 I2C 控制器驱动时，有这样一句代码吗？

```
i2c_imx->adapter.dev.parent = &pdev->dev;
```

这句话现在就发挥作用了。

假设我们有以下三个设备。

```
platform_device
    21a0000.i2c

i2c_adapter
    i2c-0

i2c_client
    0-0068（MPU6050）
```

它们之间的父子关系为：

```
adapter->dev.parent = &pdev->dev;

client->dev.parent = &adapter->dev;
```

于是内存中形成了：

```
platform_device
┌──────────────────────┐
│ struct device dev    │◄──────────┐
└──────────────────────┘           │
                                   │
i2c_adapter                        │
┌──────────────────────┐           │
│ struct device dev    │           │
│     parent ──────────┼───────────┘
└──────────────────────┘
           ▲
           │
           │
i2c_client │
┌──────────┼───────────┐
│ struct device dev    │
│     parent ──────────┘
└──────────────────────┘
```

执行 `kobject_add()` 后，在启用 sysfs 的系统上，会建立相应的目录层级。

```
/sys/devices/
└── platform/
    └── .../
        └── 21a0000.i2c/
            └── i2c-0/
                └── 0-0068/
```

这里是 i.MX6ULL 的示意路径，省略了中间的 SoC 总线层级。

**所以 `/sys/devices` 是 Linux 设备模型中设备层级关系在用户空间的表现。**

对于普通父子设备关系，设备的父子指针与 sysfs 目录层级通常是一致的。涉及 class 等情况时，内核还可能插入额外的目录。

# 七、第三步，将设备加入总线

```
bus_add_device(dev);
```

这个函数非常重要。

源码位置 `drivers/base/bus.c`

在分析之前，我们先看总线本身是如何管理设备的。

## 7.1 总线也有自己的私有管理结构

我们之前学习过：

```
struct bus_type i2c_bus_type = {
    .name   = "i2c",
    .match  = i2c_device_match,
    .probe  = i2c_device_probe,
    .remove = i2c_device_remove,

    /* ... */
};
```

这里你可能一直有一个疑惑。

这个 `bus_type` 里面怎么没有看到管理设备和驱动的链表？

实际上 Linux 6.6 中，总线内部使用了一个额外的结构体。

```
struct subsys_private {
    struct kset subsys;

    struct kset *devices_kset;
    struct kset *drivers_kset;

    struct klist klist_devices;

    struct klist klist_drivers;

    const struct bus_type *bus;

    /* ... */
};
```

源码位置 `drivers/base/base.h:42`

其中最重要的就是：

```
struct klist klist_devices;
struct klist klist_drivers;
```

一个管理总线下的所有设备。

一个管理总线下的所有驱动。

```
                i2c_bus_type
              ┌────────────────┐
              │ name = "i2c"   │
              │ match          │
              │ probe          │
              │ remove         │
              └────────────────┘
                      ▲
                      │ bus
              ┌───────┴──────────┐
              │ subsys_private   │
              │                  │
              │ klist_devices ───┼──► i2c-0
              │                  │    i2c-1
              │                  │    0-0068
              │                  │    0-0050
              │                  │
              │ klist_drivers ───┼──► MPU6050 驱动
              │                  │    EEPROM 驱动
              │                  │    其他 I2C 驱动
              └──────────────────┘
```

在 Linux 6.6.164 中，可以通过内部函数：

```
sp = bus_to_subsys(dev->bus);
```

找到总线对应的私有管理结构。

## 7.2 bus_add_device 的实现

源码位置 `drivers/base/bus.c:518~550`

简化如下。

```
sp = bus_to_subsys(dev->bus);

device_add_groups(dev, sp->bus->dev_groups);

sysfs_create_link(
    &sp->devices_kset->kobj,
    &dev->kobj,
    dev_name(dev));

sysfs_create_link(
    &dev->kobj,
    &sp->subsys.kobj,
    "subsystem");

klist_add_tail(
    &dev->p->knode_bus,
    &sp->klist_devices);
```

最关键的就是最后一句。

```
klist_add_tail(
    &dev->p->knode_bus,
    &sp->klist_devices);
```

这就是**真正把一个设备挂入总线的设备链表**。

假设当前有两个 I2C 控制器，两个适配器，一个 MPU6050，一个 EEPROM。

```
I2C 总线的 subsys_private
│
└── klist_devices
        │
        ▼
    i2c-0 的 knode_bus
        │
        ▼
    i2c-1 的 knode_bus
        │
        ▼
    0-0068 的 knode_bus
        │
        ▼
    0-0050 的 knode_bus
```

以后总线需要遍历所有设备时，就可以调用：

```
bus_for_each_dev();
```

通过链表节点找到 `device_private`，再通过：

```
dev_prv->device;
```

得到原来的 `struct device`。

这和你之前学习 `container_of()` 的思路完全可以联系起来。

## 7.3 为什么 /sys/bus 中也能看到设备？

注意刚才还有一个函数：

```
sysfs_create_link();
```

它会创建符号链接。

```
/sys/bus/i2c/
├── devices/
│   ├── i2c-0  ──────► /sys/devices/.../i2c-0
│   ├── i2c-1  ──────► /sys/devices/.../i2c-1
│   ├── 0-0068 ──────► /sys/devices/.../i2c-0/0-0068
│   └── 0-0050 ──────► /sys/devices/.../i2c-0/0-0050
│
└── drivers/
    ├── mpu6050/
    └── ...
```

我刚才也在你的 Ubuntu 服务器上实际查看了一下。

```
ls -l /sys/bus/i2c/devices/i2c-0
```

得到的结果是：

```
i2c-0 -> ../../../devices/pci0000:00/0000:00:1f.4/i2c-0
```

执行：

```
cat /sys/bus/i2c/devices/i2c-0/name
```

结果为：

```
SMBus I801 adapter at efa0
```

你的服务器使用的是 x86 平台的 PCI SMBus 控制器，因此它的父设备是 PCI 设备。

虽然硬件和 i.MX6ULL 不同，设备模型的管理方式完全一致。

# 八、第四步，尝试进行设备和驱动的匹配

```
bus_probe_device(dev);
```

设备已经加入总线了，接下来就可以尝试寻找对应的驱动。

典型调用关系如下。

```
device_add()
    │
    └── bus_probe_device()
            │
            └── device_initial_probe()
                    │
                    └── __device_attach()
                            │
                            └── bus_for_each_drv()
                                    │
                                    └── __device_attach_driver()
                                            │
                                            ├── driver_match_device()
                                            │       │
                                            │       └── bus->match()
                                            │
                                            └── driver_probe_device()
                                                    │
                                                    └── ...
                                                        really_probe()
                                                            │
                                                            └── call_driver_probe()
```

你现在应该能够理解，为什么总线需要维护一个驱动链表了。

```
新设备注册
    │
    ▼
遍历总线的 klist_drivers
    │
    ├── 驱动 A ─── match() ─── 不匹配
    │
    ├── 驱动 B ─── match() ─── 不匹配
    │
    └── 驱动 C ─── match() ─── 匹配成功
                                    │
                                    ▼
                                 probe()
```

反过来也是一样的。

```
新驱动注册
    │
    ▼
遍历总线的 klist_devices
    │
    ▼
寻找能够匹配的设备
```

这就是为什么我们之前说，设备和驱动谁先注册都可以。

## 8.1 匹配成功之后如何保存绑定关系？

首先设备内部有一个成员：

```
struct device_driver *driver;
```

在探测过程中，内核会建立：

```
dev->driver = drv;
```

而驱动自身也有一个私有结构体。

```
struct driver_private {
    struct kobject kobj;

    struct klist klist_devices;

    struct klist_node knode_bus;

    struct device_driver *driver;

    /* ... */
};
```

当 `probe()` 成功之后，内核会在 `driver_bound()` 中执行：

源码位置 `drivers/base/dd.c:468`

```
klist_add_tail(
    &dev->p->knode_driver,
    &dev->driver->p->klist_devices);
```

于是形成了双向管理关系。

```
                 struct device_driver
                ┌────────────────────┐
          ┌────►│                    │
          │     │ p                  │
          │     └─┼──────────────────┘
          │       │
          │       ▼
          │     driver_private
          │     ┌────────────────────┐
          │     │ klist_devices      │
          │     └────────┬───────────┘
          │              │
          │              ▼
          │      ┌───────────────┐
          │      │ 设备 A         │
          ├──────┤ driver        │
          │      └───────────────┘
          │              │
          │              ▼
          │      ┌───────────────┐
          │      │ 设备 B         │
          └──────┤ driver        │
                 └───────────────┘
```

因此：

- 一个设备通常只能绑定一个驱动。
- 一个驱动可以同时管理多个设备。
- 设备可以通过 `dev->driver` 找到驱动。
- 驱动可以通过自己的设备链表找到所有已绑定设备。

# 九、第五步，建立父设备与子设备之间的联系

还记得 `device_add()` 最后阶段的这一句吗？

```
klist_add_tail(
    &dev->p->knode_parent,
    &parent->p->klist_children);
```

源码位置 `drivers/base/core.c:3790`

之前我们设置的：

```
dev->parent = parent;
```

只能让子设备找到父设备。

那么父设备如何知道自己有哪些子设备呢？

靠的就是 `klist_children`。

```
              i2c_adapter (i2c-0)
             ┌────────────────────┐
             │ dev                │
             │  └── p             │
             │      └── klist_children
             └────────────┬───────┘
                          │
             ┌────────────┴────────────┐
             ▼                         ▼
       i2c_client                i2c_client
       MPU6050                   EEPROM
      ┌──────────────┐          ┌──────────────┐
      │ knode_parent │          │ knode_parent │
      │              │          │              │
      │ parent ──────┼──┐    ┌──┼────── parent │
      └──────────────┘  │    │  └──────────────┘
                        │    │
                        ▼    ▼
                    i2c-0 的 dev
```

所以父子设备也是双向可查找的。

内核提供了相应的 API：

```
device_for_each_child();

device_find_child();
```

它们就可以通过这个关系遍历子设备。

# 十、那么 class 又是如何管理设备的？

同样的道理。

`device_add()` 中还存在下面这段逻辑。

```
sp = class_to_subsys(dev->class);

if (sp) {
    klist_add_tail(
        &dev->p->knode_class,
        &sp->klist_devices);
}
```

class 也使用 `subsys_private` 来管理自己的设备。

例如你以前做过的 LED 实验：

```
led_class = class_create("myled");

led_device = device_create(
    led_class,
    NULL,
    0,
    NULL,
    "led0"
);
```

最终会形成类似这样的关系。

```
myled class
│
└── klist_devices
        │
        ├── led0 的 knode_class
        ├── led1 的 knode_class
        └── led2 的 knode_class
```

用户空间中则可以通过：

```
/sys/class/myled/
├── led0
├── led1
└── led2
```

访问这些设备。

所以 `class` 提供的是另一个设备分类和访问的维度。

# 十一、把整个 Linux 设备模型串起来

现在把前面的内容全部整合到一张图中。

```
                         Linux 设备模型

       总线管理                                 驱动管理
 ┌────────────────────┐                ┌────────────────────┐
 │ struct bus_type    │                │ device_driver      │
 │                    │                │                    │
 │ match              │                │ probe              │
 │ probe              │                │ remove             │
 │ remove             │                │ p                  │
 └─────────┬──────────┘                └──────────┬─────────┘
           │                                      │
           ▼                                      ▼
 ┌────────────────────┐                ┌────────────────────┐
 │ subsys_private     │                │ driver_private     │
 │                    │                │                    │
 │ klist_devices      │                │ klist_devices      │
 │ klist_drivers      │                │ knode_bus          │
 └─────────┬──────────┘                └──────────┬─────────┘
           │                                      │
           │                                      │
           │          同一个设备实例               │
           │        ┌────────────────────┐        │
           │        │ struct device      │        │
           │        │                    │        │
           │        │ bus                │        │
           │        │ driver             │        │
           │        │ class              │        │
           │        │ parent             │        │
           │        │ driver_data        │        │
           │        │                    │        │
           │        │ p                  │        │
           │        └─────────┬──────────┘        │
           │                  ▼                   │
           │        ┌────────────────────┐        │
           │        │ device_private     │        │
           │        │                    │        │
           └───────►│ knode_bus          │        │
                    │ knode_driver       │◄───────┘
                    │ knode_class        │◄────── class 设备链表
                    │ knode_parent       │◄────── 父设备子链表
                    │                    │
                    │ klist_children     │──────► 子设备
                    └────────────────────┘
```

这就是 Linux 设备模型最核心的管理方式之一。

**通过统一的设备结构体、指针、多个链表节点以及引用计数，将同一个设备组织到多个管理维度中。**

而 sysfs 则把这些管理关系展示给用户空间。

|用户空间路径|主要展示的管理关系|
|---|---|
|`/sys/devices/`|设备对象层级|
|`/sys/bus/xxx/devices/`|总线下的设备|
|`/sys/bus/xxx/drivers/`|总线下的驱动|
|`/sys/bus/xxx/drivers/某驱动/`|驱动已绑定的设备及相关属性|
|`/sys/class/xxx/`|同一类别的设备|
|`/dev/`|字符设备、块设备等访问节点|

# 十二、最后回到我们的 i2c_adapter

现在再来看你截图中的代码。

```
dev_set_name(&adap->dev, "i2c-%d", adap->nr);

adap->dev.bus = &i2c_bus_type;

adap->dev.type = &i2c_adapter_type;

device_initialize(&adap->dev);

device_add(&adap->dev);
```

你现在应该能够逐行理解它了。

|操作|实际意义|
|---|---|
|`dev_set_name()`|设置设备对象名称，例如 `i2c-0`|
|`dev.bus`|指定设备所属的 I2C 总线类型|
|`dev.type`|标识这是一个 I2C 适配器|
|`device_initialize()`|初始化设备对象的通用管理数据|
|`device_add()`|建立 sysfs、总线、父子关系，并触发驱动匹配流程|

这里还有一个特别容易产生疑惑的问题。

**既然 `device_add()` 会尝试匹配驱动，那么 `i2c_adapter` 会不会又去匹配一个 I2C 驱动？**

正常情况下不会绑定普通的 I2C 外设驱动。

因为 I2C 子系统能够区分：

```
&i2c_adapter_type
```

和：

```
&i2c_client_type
```

普通的 I2C 外设驱动面向的是 `i2c_client`。

控制器对应的底层硬件驱动，早就在 platform 总线上完成了匹配。

```
platform 总线
    │
    ├── platform_device
    │       21a0000.i2c
    │
    └── platform_driver
            i2c_imx_driver
                  │
                  │ probe()
                  ▼
           注册 i2c_adapter
                  │
                  ▼
══════════════════════════════════
I2C 总线类型
    │
    ├── i2c_adapter
    │       i2c-0
    │         │
    │         ├── i2c_client (MPU6050)
    │         │
    │         └── i2c_client (EEPROM)
    │
    ├── i2c_driver (MPU6050)
    │
    └── i2c_driver (EEPROM)
```

还要注意，`device_add()` 负责通用设备注册。I2C Core 自己维护的适配器编号表 `i2c_adapter_idr`，以及后续的设备树子节点解析 `of_i2c_register_devices()`，都属于 I2C 子系统自己的额外工作。

---

我建议你把下面这句话作为这一节的核心笔记。

> **Linux 设备模型通过 `struct device` 统一描述设备，通过 `kobject` 实现对象生命周期和 sysfs 管理，通过 `device_private` 中的多个链表节点实现设备与总线、驱动、class、父设备之间的关联。各个具体子系统在此基础上实现自身的业务逻辑。**

后面再学习 SPI、UART、USB、PCI 等子系统时，你都会反复遇到这一套机制。

参考 [Linux 6.6 官方设备驱动基础设施文档](https://docs.kernel.org/6.6/driver-api/infrastructure.html) 以及你服务器上的 `drivers/base/core.c`、`drivers/base/base.h`、`drivers/base/bus.c`、`drivers/base/dd.c`。






































