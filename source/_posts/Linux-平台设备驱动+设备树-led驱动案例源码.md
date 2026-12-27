野火 EBF6ULL-PRO（i.MX6ULL）· 第 9 章《使用设备树实现 RGB 灯驱动》  
配套目录 `linux_driver/device_tree_rgb_led/`，主要看 `imx6ull-mmc-npi.dts` 和 `rgb_led.c`。

# 一、用了设备树以后，谁来创建 pdev？

上次在 [[Linux-平台设备驱动-led驱动案例源码]] 中，我们自己写了 `led_pdev.c`，逐个调用 `platform_device_register()`。这次把板上的寄存器地址写进 DTS，Linux 启动时解析 DTB，为根节点下可用的 `/rgb_led` 创建一个 `platform_device`。驱动仍然通过 `probe(struct platform_device *pdev)` 拿到它。

| 对照项 | 上次的 LED 实验 | 这次的 RGB 实验 |
| --- | --- | --- |
| 硬件信息 | C 中的 `resource[]` 和 `platform_data` | 三个子节点的 `reg`，引脚位号和时钟位移仍写在驱动里 |
| 匹配依据 | `pdev->name` 与 `id_table` | 父节点的 `compatible` 与 `of_match_table` |
| 设备粒度 | 每种颜色一个 pdev，分别调用 `probe()` | 整盏 RGB 灯一个 pdev，一次 `probe()` 初始化三路 |
| 用户接口 | `/dev/led0`、`led1`、`led2` 分别写文本电平 | 向 `/dev/rgb_led` 写一个字节，同时指定三路亮灭 |

**为什么这次只调用一次 `probe()`？** 讲义把整盏灯作为一个设备，驱动匹配父节点，再自己解析三个子节点。设备树也可以描述三个独立的平台设备，具体取决于节点组织和驱动设计。[Linux 如何从设备树创建平台设备](https://docs.kernel.org/6.6/devicetree/usage-model.html)

# 二、DTS 如何描述三路寄存器？

下面把讲义的三组地址放在一起。每行 `reg` 都按相同的顺序排列，方便对照驱动中的索引。

```dts
/ {
    rgb_led {
        compatible = "fire,rgb_led";
        #address-cells = <1>;
        #size-cells = <1>;
        ranges;

        rgb_led_red@20c406c {
            compatible = "fire,rgb_led_red";
            reg = <0x020C406C 4>, <0x020E006C 4>, <0x020E02F8 4>,
                  <0x0209C000 4>, <0x0209C004 4>;
            status = "okay";
        };

        rgb_led_green@20c4074 {
            compatible = "fire,rgb_led_green";
            reg = <0x020C4074 4>, <0x020E01E0 4>, <0x020E046C 4>,
                  <0x020A8000 4>, <0x020A8004 4>;
            status = "okay";
        };

        rgb_led_blue@20c4074 {
            compatible = "fire,rgb_led_blue";
            reg = <0x020C4074 4>, <0x020E01DC 4>, <0x020E0468 4>,
                  <0x020A8000 4>, <0x020A8004 4>;
            status = "okay";
        };
    };
};
```

父节点的 `#address-cells` 和 `#size-cells` 都是 1，所以每组 `<地址 长度>` 各用一个 32 位单元表示地址和长度。这里的 `4` 指 4 字节。空的 `ranges;` 表示子地址空间与父地址空间按相同地址映射。

| `of_iomap(np, i)` 的 i | 寄存器 | 用途 |
| --- | --- | --- |
| 0 | CCM_CCGR | 开启 GPIO 时钟 |
| 1 | IOMUXC_SW_MUX_CTL_PAD | 选择 ALT5，复用为 GPIO |
| 2 | IOMUXC_SW_PAD_CTL_PAD | 配置引脚电气属性，讲义取 `0x10B0` |
| 3 | GPIO_DR | 控制输出电平 |
| 4 | GPIO_GDIR | 对应位置 1，配置为输出 |

以红灯为例，`of_iomap(red, 3)` 取第 **4 组** `<0x0209C000 4>`，映射的是 GPIO1_DR。上次实验把 DR 排在第 0 项，换了资源顺序，驱动索引也要跟着调整。

绿灯和蓝灯共用 GPIO4 的时钟、DR 和 GDIR，分别操作第 20 位和第 19 位。它们的第一组地址相同，因此按讲义布局编译时可能看到重复单元地址的警告。

# 三、平台总线怎样找到驱动？

```c
static const struct of_device_id rgb_led[] = {
    { .compatible = "fire,rgb_led" },
    { }
};
MODULE_DEVICE_TABLE(of, rgb_led);

static struct platform_driver led_platform_driver = {
    .probe = led_probe,
    .driver = {
        .name = "rgb-leds-platform",
        .of_match_table = rgb_led,
    },
};

module_platform_driver(led_platform_driver);
```

这里用 `module_platform_driver()` 简写讲义的驱动注册和注销。匹配时，平台总线把 `pdev->dev.of_node` 指向的节点与驱动的 OF 表进行比较。两边的 `"fire,rgb_led"` 一致，即使驱动名叫 `"rgb-leds-platform"` 也可以匹配。

```text
platform_device                         platform_driver
  dev.of_node ──► /rgb_led                driver.of_match_table ──► rgb_led[]
                      │                                                │
                      └── compatible = "fire,rgb_led" ◄────────────────┘
                                          │
                                  led_probe(pdev)
                                          │
                       ┌──────────────────┼─────────────────┐
                    led_red           led_green          led_blue
                    GPIO1_IO04        GPIO4_IO20         GPIO4_IO19
                        └──────────────────┼─────────────────┘
                                    一个 cdev
                                    /dev/rgb_led
```

`MODULE_DEVICE_TABLE(of, rgb_led)` 让构建工具生成模块别名，供用户空间自动加载驱动。运行时匹配用的是 `.of_match_table`。详见 [[Linux-平台设备驱动-答疑1-MODULE_DEVICE_TABLE]]。

# 四、probe() 怎样拿到子节点的资源？

讲义用 `of_find_node_by_path("/rgb_led")` 查父节点。进入 `probe()` 时，当前节点已经保存在 `pdev->dev.of_node` 中，可以直接用它查找子节点。

```c
/* led_probe() 片段：只展示红灯的 DR 映射 */
struct device_node *parent = pdev->dev.of_node;
struct device_node *red;

red = of_get_child_by_name(parent, "rgb_led_red");
if (!red)
    return -ENODEV;

led_red.virtual_DR = of_iomap(red, 3);
of_node_put(red);
if (!led_red.virtual_DR)
    return -ENOMEM;
```

这里用 `of_get_child_by_name()` 把搜索限定在当前设备的直接子节点。查到的 `red` 用完要 `of_node_put()`，借用的 `parent` 无需额外释放。节点引用和寄存器映射各有自己的生命周期，映射在初始化失败回退或驱动解绑时用 `iounmap()` 解除。[Linux OF 接口说明](https://docs.kernel.org/6.6/devicetree/kernel-api.html)

完整的 `probe()` 还做了两件事：

1. **初始化三路 GPIO**。每路用一个 `struct led_resource` 保存五个映射地址。开启时钟，设置复用、PAD 和输出方向，默认输出高电平，三路全灭。红灯用 CCGR1 的第 26～27 位，绿蓝共用 CCGR3 的第 12～13 位。
2. **注册一个字符设备**。`alloc_chrdev_region()` 申请一个设备号，`cdev_init()` 关联操作表，`cdev_add()` 注册字符设备，再通过 `class_create()` 和 `device_create()` 让系统创建设备节点。讲义的 `open()` 只打印日志，初始化已经在 `probe()` 完成。

# 五、为什么 ./test_app 3 会亮青色？

测试程序用 `atoi(argv[1])` 把字符串 `"3"` 转成数值，再用 `write(fd, &cmd, sizeof(cmd))` 写入一个 `unsigned char`。驱动收到的是 **一个字节 `0x03`**。普通的 `echo 3` 会写入字符 `'3'` 和换行，数据格式不同。

```text
0x03 = 0b00000011
              ││└── bit 0 = 1 → 蓝灯亮 → GPIO4_DR[19] = 0
              │└─── bit 1 = 1 → 绿灯亮 → GPIO4_DR[20] = 0
             └──── bit 2 = 0 → 红灯灭 → GPIO1_DR[4]  = 1
```

**命令位的 1 表示点亮，GPIO 的 0 表示低电平。** 板上的 RGB 灯低电平有效，所以驱动要把逻辑亮灭转换成相反的输出电平。

| 命令 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RGB 低三位 | 000 | 001 | 010 | 011 | 100 | 101 | 110 | 111 |
| 颜色 | 全灭 | 蓝 | 绿 | 青 | 红 | 品红 | 黄 | 白 |

下面将讲义中重复三次的寄存器操作提取为一个函数，保留一次写入的核心逻辑。

```c
static void set_channel(void __iomem *dr, unsigned int pin, bool on)
{
    u32 val = readl(dr);

    if (on)
        val &= ~BIT(pin);
    else
        val |= BIT(pin);
    writel(val, dr);
}

static ssize_t led_chr_dev_write(struct file *file, const char __user *buf,
                                 size_t cnt, loff_t *pos)
{
    u8 cmd;

    if (!cnt)
        return 0;
    if (cnt != sizeof(cmd))
        return -EINVAL;
    if (copy_from_user(&cmd, buf, sizeof(cmd)))
        return -EFAULT;

    set_channel(led_red.virtual_DR,   4, cmd & BIT(2));
    set_channel(led_green.virtual_DR, 20, cmd & BIT(1));
    set_channel(led_blue.virtual_DR,  19, cmd & BIT(0));
    return sizeof(cmd);
}
```

这段按单次写入演示。绿、蓝两路共享同一个 DR，读改写时要保留其他位。允许多个进程同时写入时，应对整组三路更新加锁。

> 讲义里 `write_data` 只有 1 字节，直接按用户传入的 `cnt` 拷贝可能越界。上面先检查长度，再检查 `copy_from_user()` 的返回值。它返回未复制的字节数，成功时为 0。驱动的 `write()` 成功时则返回已写入的字节数 1。[内核用户空间拷贝接口](https://www.kernel.org/doc/htmldocs/kernel-hacking/routines-copy.html)

# 六、上板验证顺序

1. 在野火配套内核中修改 `imx6ull-mmc-npi.dts`，用 `npi_v7_defconfig` 配置后编译 `dtbs`。在例程目录执行 `make`，得到 `rgb_led.ko` 和 `test_app`。
2. 让开发板加载新的 `imx6ull-mmc-npi.dtb` 并重启。先确认当前设备树中有 `/rgb_led`，再加载模块。
3. 观察 `probe()` 日志和设备文件，最后按颜色验证命令。

```sh
ls /proc/device-tree/rgb_led/
sudo insmod ./rgb_led.ko
sudo dmesg | tail -20
ls -l /dev/rgb_led

sudo ./test_app 4    # 红
sudo ./test_app 3    # 绿 + 蓝 = 青
sudo ./test_app 7    # 全亮
sudo ./test_app 0    # 全灭
```

若提示资源忙，检查板上原有的 LED 驱动或 `/boot/uEnv.txt` 中启用的设备树插件是否已经占用这些引脚。以上为讲义的预期现象。

相关笔记　[[linux-设备树进阶学习]] · [[Linux-设备驱动框架]]
