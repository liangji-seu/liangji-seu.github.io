
你的推测已经非常接近了。实际上，这个过程分为两个阶段。

- **`cdev_add()` 阶段**：建立设备号 `dev_t` 与 `struct cdev` 实例之间的映射关系。
- **第一次 `open()` 阶段**：根据 `inode->i_rdev` 中保存的设备号查找对应的 `cdev`，然后赋值给 `inode->i_cdev`。

我刚刚查看了你服务器上的 Linux 6.6.164 内核源码，我们直接沿着源码来看。

# 一、第一阶段：cdev_add() 注册字符设备

回到你的 `led_pdrv.c` 中。

```
dev->devt = MKDEV(MAJOR(led_base), pdev->id);

cdev_init(&led->led_cdev, &led_cdev_fops);

cdev_device_add(&led->led_cdev, dev);
```

其中 `cdev_device_add()` 的内部实现位于：

```
fs/char_dev.c:544
```

```
int cdev_device_add(struct cdev *cdev, struct device *dev)
{
    int rc = 0;

    if (dev->devt) {
        cdev_set_parent(cdev, &dev->kobj);

        rc = cdev_add(cdev, dev->devt, 1);
        if (rc)
            return rc;
    }

    rc = device_add(dev);

    if (rc && dev->devt)
        cdev_del(cdev);

    return rc;
}
```

可以看到，它先执行：

```
cdev_add(cdev, dev->devt, 1);
```

再执行：

```
device_add(dev);
```

这个顺序很重要。执行 `cdev_add()` 的时候，当前实验对应的 `/dev/led0` 设备节点甚至还没有创建。

我们继续进入 `cdev_add()`。

## 1.1 cdev_add() 的内部实现

源码位置：

```
fs/char_dev.c:479
```

简化后如下。

```
int cdev_add(struct cdev *p, dev_t dev, unsigned count)
{
    int error;

    p->dev = dev;
    p->count = count;

    error = kobj_map(cdev_map, dev, count, NULL,
                     exact_match, exact_lock, p);

    if (error)
        goto err;

    kobject_get(p->kobj.parent);

    return 0;

    /* 省略错误处理 */
}
```

重点关注这一句：

```
kobj_map(cdev_map, dev, count, NULL,
         exact_match, exact_lock, p);
```

其中 `cdev_map` 是内核维护的一个全局字符设备映射表。

你可以暂时把它理解为一个根据设备号查找 `cdev` 的散列表。

假设我们动态申请到的主设备号为 `240`，三个 LED 注册完成之后，逻辑上的映射关系如下。

```
                  cdev_map
           ┌───────────────────┐
           │                   │
           │  (240, 0) ────────┼────► 红灯 led_data.led_cdev
           │                   │
           │  (240, 1) ────────┼────► 绿灯 led_data.led_cdev
           │                   │
           │  (240, 2) ────────┼────► 蓝灯 led_data.led_cdev
           │                   │
           └───────────────────┘
```

到这里，内核已经知道了每个设备号对应哪个 `cdev` 实例。

# 二、第二阶段：devtmpfs 创建设备文件

接下来执行：

```
device_add(dev);
```

在 `drivers/base/core.c` 中，设备核心层会调用：

```
devtmpfs_create_node(dev);
```

进一步进入：

```
drivers/base/devtmpfs.c:219
```

可以看到：

```
vfs_mknod(&nop_mnt_idmap,
          d_inode(path.dentry),
          dentry,
          mode,
          dev->devt);
```

这里将设备号传给了 VFS。

创建字符设备文件的 inode 时，会调用 `init_special_inode()`。

源码位置：

```
fs/inode.c:2389
```

```
void init_special_inode(struct inode *inode,
                        umode_t mode,
                        dev_t rdev)
{
    inode->i_mode = mode;

    if (S_ISCHR(mode)) {
        inode->i_fop = &def_chr_fops;
        inode->i_rdev = rdev;
    }

    /* 省略其他类型文件的处理 */
}
```

注意这里的两个赋值。

```
inode->i_fop = &def_chr_fops;
inode->i_rdev = rdev;
```

而 `inode->i_cdev` 在 inode 初始化时已经被设置为 `NULL`。

所以此时的内存关系如下。

```
/dev/led0
struct inode
┌────────────────────────────┐
│ i_rdev = (240, 0)          │
│ i_cdev = NULL              │
│ i_fop ─────────────────────┼────┐
└────────────────────────────┘    │
                                  │
/dev/led1                         │
struct inode                      │
┌────────────────────────────┐    │
│ i_rdev = (240, 1)          │    │
│ i_cdev = NULL              │    │
│ i_fop ─────────────────────┼────┤
└────────────────────────────┘    │
                                  │
/dev/led2                         │
struct inode                      │
┌────────────────────────────┐    │
│ i_rdev = (240, 2)          │    │
│ i_cdev = NULL              │    │
│ i_fop ─────────────────────┼────┤
└────────────────────────────┘    │
                                  ▼
                           def_chr_fops
                           ┌──────────────────────┐
                           │ .open = chrdev_open  │
                           └──────────────────────┘
```

此时还有一个独立存在的映射表。

```
cdev_map
├── (240, 0) ──► 红灯 cdev
├── (240, 1) ──► 绿灯 cdev
└── (240, 2) ──► 蓝灯 cdev
```

**此时 inode 和 cdev 之间已经拥有共同的设备号，但还没有建立直接的指针连接。**

# 三、第三阶段：第一次 open()，真正建立指针关系

假设用户程序执行：

```
int fd = open("/dev/led0", O_WRONLY);
```

刚才我们看到了：

```
inode->i_fop = &def_chr_fops;
```

那么 `def_chr_fops` 是什么？

它是内核给字符设备文件提供的默认文件操作方法。

```
const struct file_operations def_chr_fops = {
    .open = chrdev_open,
    .llseek = noop_llseek,
};
```

所以第一次进入的 `open()` 回调，是内核提供的 `chrdev_open()`。

随后才会进入我们自己编写的 `led_cdev_open()`。

## 3.1 chrdev_open() 源码分析

这就是你这个问题最核心的函数。

源码位置：

```
fs/char_dev.c:373
```

我将锁、并发检查、引用计数和错误处理暂时省略，保留核心逻辑。

```
static int chrdev_open(struct inode *inode,
                       struct file *filp)
{
    struct cdev *p;
    struct kobject *kobj;
    const struct file_operations *fops;
    int idx;

    /* 第一步：检查是否已经关联cdev */
    p = inode->i_cdev;

    if (!p) {
        /* 第二步：根据设备号查找cdev */
        kobj = kobj_lookup(cdev_map,
                           inode->i_rdev,
                           &idx);

        /* 第三步：得到cdev结构体地址 */
        p = container_of(kobj, struct cdev, kobj);

        /* 第四步：建立inode与cdev的指针关系 */
        inode->i_cdev = p;

        /* 第五步：将inode加入cdev维护的链表 */
        list_add(&inode->i_devices, &p->list);
    }

    /* 第六步：获取驱动提供的文件操作方法 */
    fops = fops_get(p->ops);

    /* 第七步：替换当前file的操作方法 */
    replace_fops(filp, fops);

    /* 第八步：调用驱动自己的open */
    if (filp->f_op->open)
        return filp->f_op->open(inode, filp);

    return 0;
}
```

[Linux 6.6 字符设备内核源码](https://github.com/torvalds/linux/blob/v6.6/fs/char_dev.c#L373)

我们逐步来看。

### 第一步，检查 i_cdev

```
p = inode->i_cdev;
```

第一次打开，`i_cdev` 为 `NULL`。

因此进入查找流程。

### 第二步，根据设备号查询 cdev_map

```
kobj = kobj_lookup(cdev_map, inode->i_rdev, &idx);
```

此时：

```
inode->i_rdev = MKDEV(240, 0);
```

查找过程如下。

```
inode->i_rdev
     │
     │ (240, 0)
     ▼
  cdev_map
┌────────────────────┐
│ (240, 0) ──────────┼────► 红灯 led_cdev.kobj
│ (240, 1)           │
│ (240, 2)           │
└────────────────────┘
```

### 第三步，通过 container_of 找到 cdev

```
p = container_of(kobj, struct cdev, kobj);
```

因为 `struct cdev` 内部又嵌入了一个 `struct kobject`。

```
struct cdev {
    struct kobject kobj;
    struct module *owner;
    const struct file_operations *ops;
    struct list_head list;
    dev_t dev;
    unsigned int count;
};
```

所以可以通过 `kobj` 成员地址反推出整个 `cdev` 实例的地址。

### 第四步，赋值给 inode->i_cdev

终于来到了你要找的那一行。

你服务器上 Linux 6.6.164 的原始源码位于：

**`fs/char_dev.c:395`**

```
inode->i_cdev = p = new;
```

到这里，inode 和对应的 cdev 正式建立了直接的指针关系。

```
/dev/led0
struct inode
┌───────────────────┐
│ i_rdev = (240, 0) │
│                   │
│ i_cdev ───────────┼─────────┐
└───────────────────┘         │
                              │
                              ▼
                   struct led_data（红灯）
                   ┌────────────────────────┐
                   │ led_pin = 4            │
                   │ clk_regshift = 26      │
                   │ va_dr                  │
                   │ va_gdir                │
                   │                        │
                   │ led_cdev               │
                   │ ┌────────────────────┐ │
                   │ │ struct cdev        │◄┼── inode->i_cdev
                   │ │ .dev = (240, 0)    │ │
                   │ │ .ops               │ │
                   │ └────────────────────┘ │
                   │                        │
                   │ cdev_dev               │
                   └────────────────────────┘
```

### 第五步，建立反向关联

代码中还有这样一句：

```
list_add(&inode->i_devices, &p->list);
```

这是因为一个 `cdev` 可以对应多个 inode。

例如，你可以使用 `mknod` 创建多个拥有相同设备号的字符设备节点。

```
/dev/led0        (240, 0) ─────┐
                               │
/dev/red_led     (240, 0) ─────┼────► 同一个 cdev
                               │
/dev/my_led      (240, 0) ─────┘
```

它们各自拥有独立的 inode，但是最终都可以关联到同一个 `cdev`。

因此内核通过链表维护反向关系，方便后续清理。

```
inode → cdev：i_cdev 指针

cdev → inode：list 链表
```

是不是和前面讲的平台设备与平台驱动的关系很像？

# 四、驱动自己的 led_cdev_open() 是如何被调用的？

接下来 `chrdev_open()` 执行：

```
fops = fops_get(p->ops);

replace_fops(filp, fops);
```

还记得我们之前初始化 `cdev` 的时候吗？

```
cdev_init(&led->led_cdev, &led_cdev_fops);
```

它已经建立了：

```
led->led_cdev.ops = &led_cdev_fops;
```

所以执行 `replace_fops()` 之后，当前打开文件的操作函数表发生了变化。

```
替换之前

filp->f_op
     │
     ▼
def_chr_fops
├── open = chrdev_open
└── llseek = noop_llseek


替换之后

filp->f_op
     │
     ▼
led_cdev_fops
├── open    = led_cdev_open
├── write   = led_cdev_write
└── release = led_cdev_release
```

注意，改变的是 `filp->f_op`，`inode->i_fop` 仍然指向 `def_chr_fops`。

随后：

```
filp->f_op->open(inode, filp);
```

就进入了我们自己编写的函数。

```
static int led_cdev_open(struct inode *inode,
                         struct file *filp)
{
    struct led_data *led;

    led = container_of(
        inode->i_cdev,
        struct led_data,
        led_cdev
    );

    filp->private_data = led;

    /* 省略硬件初始化 */

    return 0;
}
```

你会发现，在整个打开过程中，实际上连续使用了两次 `container_of()`。

```
第一层：内核字符设备框架

struct kobject *
        │
        │ container_of(kobj, struct cdev, kobj)
        ▼
struct cdev *
        │
        │ 保存到 inode->i_cdev
        ▼
────────────────────────────────────────────
第二层：我们自己的LED驱动

struct cdev *
        │
        │ container_of(inode->i_cdev,
        │              struct led_data,
        │              led_cdev)
        ▼
struct led_data *
        │
        ▼
filp->private_data
```

# 五、第二次 open() 还需要重新查找吗？

这也是内核为什么要把 `cdev` 保存到 `inode->i_cdev` 中的原因之一。

```
p = inode->i_cdev;

if (!p) {
    /* 查找cdev_map */
}
```

只要这个 inode 仍然存在，并且关联关系仍然有效，后续打开就可以直接复用缓存的指针。

```
第一次 open()

chrdev_open()
    │
    ├── i_cdev == NULL
    ├── 查询 cdev_map
    ├── 赋值 inode->i_cdev
    ├── 替换 filp->f_op
    └── led_cdev_open()


第二次 open()

chrdev_open()
    │
    ├── i_cdev != NULL
    ├── 直接获取已有的 cdev
    ├── 替换 filp->f_op
    └── led_cdev_open()
```

每次独立 `open()` 仍然会创建新的 `struct file`，并调用驱动自己的 `open()` 方法。

# 六、最后总结整个生命周期

|阶段|执行函数|建立的关系|
|---|---|---|
|申请设备号|`alloc_chrdev_region()`|预留设备号范围|
|初始化字符设备|`cdev_init()`|`cdev->ops → led_cdev_fops`|
|注册字符设备|`cdev_add()`|`设备号 → cdev`|
|创建设备节点|`device_add()`、devtmpfs|`inode->i_rdev = 设备号`|
|第一次打开设备|`chrdev_open()`|`inode->i_cdev → cdev`|
|替换操作函数表|`replace_fops()`|`filp->f_op → led_cdev_fops`|
|进入驱动的打开函数|`led_cdev_open()`|`filp->private_data → led_data`|
|写入设备|`led_cdev_write()`|获取 `led_data` 并操作寄存器|

所以，回到你最开始的问题：

**`cdev_add()` 建立了设备号与 cdev 的映射，`chrdev_open()` 利用这个映射建立了 inode 与 cdev 的直接指针关系，最后 `led_cdev_open()` 通过 `container_of()` 找到了完整的 LED 设备实例。**