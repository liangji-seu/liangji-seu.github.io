
**`MODULE_DEVICE_TABLE` 的主要作用是让系统知道某个内核模块支持哪些设备，从而实现驱动模块的自动加载。**

你现在的 `led_pdrv.c` 中有这样两段代码。

```
static const struct platform_device_id led_pdev_ids[] = {
    { .name = "led_pdev" },
    { }
};

MODULE_DEVICE_TABLE(platform, led_pdev_ids);
```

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

你可能会疑惑，既然已经有了 `.id_table` 来进行设备匹配，为什么还需要 `MODULE_DEVICE_TABLE`？

这两个东西分别解决两个阶段的问题。

|代码|作用|生效阶段|
|---|---|---|
|`MODULE_DEVICE_TABLE()`|生成模块支持的设备别名，供系统自动加载驱动|模块编译阶段|
|`.id_table`|供平台总线判断设备与驱动是否匹配|驱动注册后的运行阶段|

## 一、为什么需要自动加载驱动？

回忆一下我们之前的实验，需要手动执行两条命令。

```
sudo insmod led_pdev.ko
sudo insmod led_pdrv.ko
```

但是你平时使用 Linux 的时候，插入一个 USB 鼠标，系统就可以直接使用它。

你并没有手动执行：

```
sudo insmod xxx_mouse.ko
```

那么系统是怎么知道应该加载哪个驱动的呢？

`MODULE_DEVICE_TABLE` 就参与了这个过程。

## 二、MODULE_DEVICE_TABLE 做了什么？

我们直接看你服务器上的 Linux 6.6.164 内核源码。

文件位置为 `include/linux/module.h`。

```
#ifdef MODULE

#define MODULE_DEVICE_TABLE(type, name)                  \
extern typeof(name) __mod_##type##__##name##_device_table \
  __attribute__ ((unused, alias(__stringify(name))))

#else

#define MODULE_DEVICE_TABLE(type, name)

#endif
```

将你的代码代入：

```
MODULE_DEVICE_TABLE(platform, led_pdev_ids);
```

宏展开之后相当于：

```
extern typeof(led_pdev_ids)
    __mod_platform__led_pdev_ids_device_table
    __attribute__((unused, alias("led_pdev_ids")));
```

这里的 `alias` 是 GCC 提供的属性，可以给已有的符号起一个别名。

于是，这两个符号指向同一份数组数据。

```
led_pdev_ids
        │
        ├───────► { .name = "led_pdev" }
        │         { }
        │
__mod_platform__led_pdev_ids_device_table
```

为什么要起这么长的名字？

因为内核在编译模块时，有一个专门的工具会识别这种命名格式。

对应源码为：

```
scripts/mod/file2alias.c
```

其中处理 platform 设备的函数如下。

```
static int do_platform_entry(const char *filename,
                             void *symval, char *alias)
{
    DEF_FIELD_ADDR(symval, platform_device_id, name);

    sprintf(alias, PLATFORM_MODULE_PREFIX "%s", *name);

    return 1;
}
```

而 `PLATFORM_MODULE_PREFIX` 定义为：

```
#define PLATFORM_MODULE_PREFIX "platform:"
```

因此，最终会为你的驱动模块生成一条别名信息。

```
platform:led_pdev
```

这条信息会写入 `.ko` 文件的 `.modinfo` 段中。

假设将来编译了这个模块，执行：

```
modinfo led_pdrv.ko
```

预期可以看到类似的信息。

```
filename:   led_pdrv.ko
license:    GPL
alias:      platform:led_pdev
name:       led_pdrv
```

注意这里的 `alias`。

## 三、系统如何根据这个信息自动加载驱动？

假设你的驱动模块已经安装到系统模块目录中，并且执行了 `depmod` 来建立模块索引。

系统会在下面的文件中记录模块别名和模块名称之间的关系。

```
/lib/modules/$(uname -r)/modules.alias
```

其中会存在类似这样的一行。

```
alias platform:led_pdev led_pdrv
```

接下来，当你注册平台设备时：

```
platform_device_register(&led_devices[0]);
```

内核会产生一个设备事件 `uevent`。

我们可以在内核源码 `drivers/base/platform.c` 中找到对应的实现。

```
static int platform_uevent(const struct device *dev,
                           struct kobj_uevent_env *env)
{
    const struct platform_device *pdev =
        to_platform_device(dev);

    /* 省略设备树、ACPI相关处理 */

    add_uevent_var(env,
                   "MODALIAS=%s%s",
                   PLATFORM_MODULE_PREFIX,
                   pdev->name);

    return 0;
}
```

对于你的 LED 设备，就会产生这样一条信息。

```
MODALIAS=platform:led_pdev
```

用户空间的 `udev` 收到事件后，可以通过模块索引找到对应的驱动并加载。

整个过程如下。

```
    platform_device_register()
                │
                ▼
          注册 LED 设备
                │
                ▼
          platform_uevent()
                │
                ▼
    MODALIAS=platform:led_pdev
                │
                ▼
          用户空间 udev
                │
                ▼
        查询模块别名索引
                │
                ▼
  alias platform:led_pdev led_pdrv
                │
                ▼
          加载 led_pdrv.ko
                │
                ▼
     platform_driver_register()
                │
                ▼
          platform_match()
                │
                ▼
         比较 .id_table
                │
                ▼
          led_pdrv_probe()
```

这里你就可以看到，`MODULE_DEVICE_TABLE` 和 `.id_table` 各自在什么地方发挥作用了。

## 四、如果我删除 MODULE_DEVICE_TABLE 会怎样？

假设你将下面这行注释掉。

```
// MODULE_DEVICE_TABLE(platform, led_pdev_ids);
```

但是仍然保留：

```
.id_table = led_pdev_ids,
```

那么结果如下。

|功能|是否正常|
|---|---|
|编译驱动模块|✅|
|手动 `insmod` 加载|✅|
|注册平台驱动|✅|
|`platform_match()` 匹配|✅|
|`probe()` 执行|✅|
|通过该设备表生成别名并自动加载驱动|❌|

所以，对于你目前这种手动加载两个 `.ko` 文件的学习实验，即使去掉这个宏，依然可以正常完成设备和驱动的匹配。

## 五、其他总线也有这个宏吗？

有，而且非常普遍。

```
MODULE_DEVICE_TABLE(platform, led_pdev_ids);
```

```
MODULE_DEVICE_TABLE(usb, usb_ids);
```

```
MODULE_DEVICE_TABLE(pci, pci_ids);
```

```
MODULE_DEVICE_TABLE(i2c, i2c_ids);
```

等你下一章学习设备树时，还会看到：

```
MODULE_DEVICE_TABLE(of, led_of_match);
```

它们背后的机制都是类似的。

你现在可以先记住下面两个问题分别由谁解决。

- **`MODULE_DEVICE_TABLE`**：设备出现了，系统应该加载哪个 `.ko` 文件？
- **`.id_table`**：驱动已经加载了，这个设备是否属于该驱动支持的设备？

这也解释了为什么同一份 `led_pdev_ids` 数组需要在两个地方使用。