## led_pdev.c

```c
// SPDX-License-Identifier: GPL-2.0
/*
 * 野火 EBF6ULL-PRO 平台设备实验（Linux 6.6）
 *
 * 这一侧只描述板上有什么。平台总线由内核提供，匹配规则见
 * drivers/base/platform.c 中的 platform_match()。
 * 对照 led_pdrv.c 阅读：resource 给出物理地址，platform_data 给出位号。
 */
#include <linux/completion.h>
#include <linux/ioport.h>
#include <linux/module.h>
#include <linux/platform_device.h>

/* GPIO1 和 GPIO4 的数据、方向、时钟门控寄存器。 */
#define GPIO1_DR	0x0209C000
#define GPIO1_GDIR	0x0209C004
#define CCM_CCGR1	0x020C406C

#define GPIO4_DR	0x020A8000
#define GPIO4_GDIR	0x020A8004
#define CCM_CCGR3	0x020C4074

/* 每个引脚有各自的复用选择寄存器和电气属性寄存器。 */
#define MUX_GPIO1_IO04	0x020E006C
#define PAD_GPIO1_IO04	0x020E02F8
#define MUX_CSI_HSYNC	0x020E01E0
#define PAD_CSI_HSYNC	0x020E046C
#define MUX_CSI_VSYNC	0x020E01DC
#define PAD_CSI_VSYNC	0x020E0468

/*
 * 每个寄存器为 32 位，占 4 字节。三个数组遵守相同的顺序：
 *   0 数据 DR，1 方向 GDIR，2 引脚复用 MUX，3 时钟 CCGR，4 引脚属性 PAD。
 * 驱动用 platform_get_resource(pdev, IORESOURCE_MEM, 序号) 逐项取回。
 */
static struct resource rled_resource[] = {
	[0] = DEFINE_RES_MEM(GPIO1_DR, 4),
	[1] = DEFINE_RES_MEM(GPIO1_GDIR, 4),
	[2] = DEFINE_RES_MEM(MUX_GPIO1_IO04, 4),
	[3] = DEFINE_RES_MEM(CCM_CCGR1, 4),
	[4] = DEFINE_RES_MEM(PAD_GPIO1_IO04, 4),
};

static struct resource gled_resource[] = {
	[0] = DEFINE_RES_MEM(GPIO4_DR, 4),
	[1] = DEFINE_RES_MEM(GPIO4_GDIR, 4),
	[2] = DEFINE_RES_MEM(MUX_CSI_HSYNC, 4),
	[3] = DEFINE_RES_MEM(CCM_CCGR3, 4),
	[4] = DEFINE_RES_MEM(PAD_CSI_HSYNC, 4),
};

static struct resource bled_resource[] = {
	[0] = DEFINE_RES_MEM(GPIO4_DR, 4),
	[1] = DEFINE_RES_MEM(GPIO4_GDIR, 4),
	[2] = DEFINE_RES_MEM(MUX_CSI_VSYNC, 4),
	[3] = DEFINE_RES_MEM(CCM_CCGR3, 4),
	[4] = DEFINE_RES_MEM(PAD_CSI_VSYNC, 4),
};

/* { GPIO 组内的引脚位号, CCGR 中两位时钟门控字段的起始位 } */
static unsigned int rled_hwinfo[] = {  4, 26 };	/* GPIO1_IO04 */
static unsigned int gled_hwinfo[] = { 20, 12 };	/* GPIO4_IO20 */
static unsigned int bled_hwinfo[] = { 19, 12 };	/* GPIO4_IO19 */

/* 静态设备的内存属于本模块，最后一个引用释放后才能卸载模块。 */
static DECLARE_COMPLETION(led_released);

static void led_release(struct device *dev)
{
	complete(&led_released);
}

/*
 * .name 决定能否命中驱动的 id_table，.id 区分同名设备。
 * 例如红灯在平台总线上显示为 led_pdev.0，匹配时用的名字仍是 led_pdev。
 */
static struct platform_device led_devices[] = {
	{
		.name = "led_pdev",
		.id = 0,
		.resource = rled_resource,
		.num_resources = ARRAY_SIZE(rled_resource),
		.dev = {
			.platform_data = rled_hwinfo,
			.release = led_release,
		},
	},
	{
		.name = "led_pdev",
		.id = 1,
		.resource = gled_resource,
		.num_resources = ARRAY_SIZE(gled_resource),
		.dev = {
			.platform_data = gled_hwinfo,
			.release = led_release,
		},
	},
	{
		.name = "led_pdev",
		.id = 2,
		.resource = bled_resource,
		.num_resources = ARRAY_SIZE(bled_resource),
		.dev = {
			.platform_data = bled_hwinfo,
			.release = led_release,
		},
	},
};

static void led_unregister_devices(unsigned int count)
{
	unsigned int i;

	/* 绿、蓝共用 GPIO4 的寄存器范围，按注册顺序先移除内层资源。 */
	for (i = 0; i < count; i++)
		platform_device_unregister(&led_devices[i]);

	/* 每个 led_release() 对应一次 complete()。 */
	for (i = 0; i < count; i++)
		wait_for_completion(&led_released);
}

static int __init led_pdev_init(void)
{
	unsigned int i;
	int ret;

	for (i = 0; i < ARRAY_SIZE(led_devices); i++) {
		ret = platform_device_register(&led_devices[i]);
		if (ret) {
			/* 注册失败的设备也已执行过 device_initialize()。 */
			platform_device_put(&led_devices[i]);
			led_unregister_devices(i);
			wait_for_completion(&led_released);
			return ret;
		}
	}

	return 0;
}

static void __exit led_pdev_exit(void)
{
	led_unregister_devices(ARRAY_SIZE(led_devices));
}

module_init(led_pdev_init);
module_exit(led_pdev_exit);

MODULE_LICENSE("GPL");
MODULE_DESCRIPTION("EBF6ULL-PRO RGB LED platform devices");
```

## led_pdrv.c

```c
// SPDX-License-Identifier: GPL-2.0
/*
 * 野火 EBF6ULL-PRO 平台驱动实验（Linux 6.6）
 *
 * 建议先看文件末尾的 led_pdrv 和 led_pdev_ids，再看 probe()。
 * 一次匹配对应一个 led_data，三个设备共用同一套 file_operations。
 * 本例沿用教材直接访问寄存器的方式，假定板上相关资源由实验控制。
 */
#include <linux/cdev.h>
#include <linux/device.h>
#include <linux/fs.h>
#include <linux/io.h>
#include <linux/kstrtox.h>
#include <linux/mod_devicetable.h>
#include <linux/module.h>
#include <linux/mutex.h>
#include <linux/platform_device.h>
#include <linux/slab.h>

#define LED_COUNT	3
#define MUX_ALT5	5		/* 三个引脚都用 ALT5 选择 GPIO */
#define LED_PAD_CFG	0x1F838		/* 教材给出的引脚电气属性 */

static struct class *my_led_class;
static dev_t led_base;

/* 绿灯和蓝灯会读写同一个 GPIO4_DR，读、改、写三步需要一起保护。 */
static DEFINE_MUTEX(led_lock);

//定义一个设备所有软硬件资源的结构体
struct led_data {
	//软件资源：在对应的pdev->dev->platform_data
	unsigned int led_pin;                  //引脚编号
	unsigned int clk_regshift;             //CCM寄存器偏移

	//硬件资源：在pdev->resource
	void __iomem *va_dr;
	void __iomem *va_gdir;
	void __iomem *va_iomuxc_mux;
	void __iomem *va_ccm_ccgrx;
	void __iomem *va_iomux_pad;

	//devtmpfs分支：用于设备文件访问
	struct cdev led_cdev;	/* inode->i_cdev 指向这里 */
	struct device cdev_dev;	/* 字符设备节点，父设备为 pdev->dev */
	bool online;		/* 平台解绑后，旧文件描述符不能再访问寄存器 */
};

/* 一、字符设备接口。硬件寄存器的物理地址全部来自 led_pdev.c。 */

static void led_set_level(struct led_data *led, unsigned int level)
{
	u32 val = readl(led->va_dr);

	/* 共阳 RGB 灯：写 0 输出低电平，灯亮；写 1 输出高电平，灯灭。 */
	if (level == 0)
		val &= ~BIT(led->led_pin);
	else
		val |= BIT(led->led_pin);

	writel(val, led->va_dr);
}

static int led_cdev_open(struct inode *inode, struct file *filp)
{
	struct led_data *led;
	u32 val;

	/* 从内嵌的 cdev 找回这一路 LED，后续 write() 直接取 private_data。 */
	led = container_of(inode->i_cdev, struct led_data, led_cdev);

	mutex_lock(&led_lock);
	if (!led->online) {
		mutex_unlock(&led_lock);
		return -ENODEV;
	}

	/* 1. 将对应 GPIO 的时钟门控字段置为二进制 11。 */
	val = readl(led->va_ccm_ccgrx);
	val |= 3U << led->clk_regshift;
	writel(val, led->va_ccm_ccgrx);

	/* 2. 引脚复用为 GPIO，设置 PAD 电气属性。 */
	writel(MUX_ALT5, led->va_iomuxc_mux);
	writel(LED_PAD_CFG, led->va_iomux_pad);

	/* 3. 先预置高电平，再将引脚切换为输出，初始状态为熄灭。 */
	led_set_level(led, 1);
	val = readl(led->va_gdir);
	writel(val | BIT(led->led_pin), led->va_gdir);

	filp->private_data = led;
	mutex_unlock(&led_lock);
	return nonseekable_open(inode, filp);
}

static ssize_t led_cdev_write(struct file *filp, const char __user *buf,
			      size_t count, loff_t *ppos)
{
	struct led_data *led = filp->private_data;
	unsigned int level;
	int ret;

	if (!count)
		return 0;

	/* echo 0 和 echo 1 传入的是文本，末尾可以带一个换行符。 */
	if (count > 2)
		return -EINVAL;
	ret = kstrtouint_from_user(buf, count, 10, &level);
	if (ret)
		return ret;
	if (level > 1)
		return -EINVAL;

	mutex_lock(&led_lock);
	if (!led->online) {
		mutex_unlock(&led_lock);
		return -ENODEV;
	}
	led_set_level(led, level);
	mutex_unlock(&led_lock);

	return count;
}

static int led_cdev_release(struct inode *inode, struct file *filp)
{
	/* 关闭文件时保留刚写入的电平。 */
	return 0;
}

static const struct file_operations led_cdev_fops = {
	.owner = THIS_MODULE,
	.open = led_cdev_open,
	.write = led_cdev_write,
	.release = led_cdev_release,
};

/* 二、平台设备与字符设备之间的连接。 */

static void __iomem *led_map_reg(struct platform_device *pdev, unsigned int index)
{
	struct resource *res;

	/* 取得第 index 个内存资源，再把物理地址映射为内核可访问的地址。 */
	res = platform_get_resource(pdev, IORESOURCE_MEM, index);
	if (!res || resource_size(res) != sizeof(u32))
		return NULL;

	/* 由 devres 在 probe 失败或解绑时自动解除映射。 */
	return devm_ioremap(&pdev->dev, res->start, resource_size(res));
}

static void led_device_release(struct device *dev)
{
	struct led_data *led = container_of(dev, struct led_data, cdev_dev);

	/* 即使解绑时还有人打开文件，led_data 也要等最后一个引用释放。 */
	kfree(led);
}



//平台驱动的启动过程，被platform_bus实例调用，传入被match的platform_device
static int led_pdrv_probe(struct platform_device *pdev)
{
	const unsigned int *hwinfo;         //指向pdev->dev->platform_data, 也就是设备的软件信息
	struct led_data *led;               //一个设备的所有上下文资源
	struct device *dev;
	int ret;

	/* 1. 读设备端的 platform_data。以红灯为例，取到 { 4, 26 }。 */
	hwinfo = dev_get_platdata(&pdev->dev);
	if (!hwinfo || hwinfo[0] >= 32 || hwinfo[1] > 30)
		return -EINVAL;
	if (pdev->id < 0 || pdev->id >= LED_COUNT)
		return -EINVAL;

	//分配一个设备的资源结构体的内存
	led = kzalloc(sizeof(*led), GFP_KERNEL);
	if (!led)
		return -ENOMEM;

	//开始填写软件信息
	led->led_pin = hwinfo[0];
	led->clk_regshift = hwinfo[1];


	//开始填写硬件信息
	/* 2. 顺序与 led_pdev.c 的 resource 数组一一对应。 */
	led->va_dr = led_map_reg(pdev, 0);
	led->va_gdir = led_map_reg(pdev, 1);
	led->va_iomuxc_mux = led_map_reg(pdev, 2);
	led->va_ccm_ccgrx = led_map_reg(pdev, 3);
	led->va_iomux_pad = led_map_reg(pdev, 4);


	if (!led->va_dr || !led->va_gdir || !led->va_iomuxc_mux ||
	    !led->va_ccm_ccgrx || !led->va_iomux_pad) {
		kfree(led);
		return dev_err_probe(&pdev->dev, -ENXIO, "cannot map LED registers\n");
	}


	//sysfs ： /sys/class 分支的内容构造
	//开始构造设备资源结构体里面的cdev_dev实例
	/* 3. pdev->id 直接作为次设备号，分别对应 /dev/led0、led1、led2。 */
	dev = &led->cdev_dev;
	device_initialize(dev);

	dev->release = led_device_release;
	dev->parent = &pdev->dev;               //作为子设备？
	dev->class = my_led_class;              //class
	dev->devt = MKDEV(MAJOR(led_base), pdev->id);
	ret = dev_set_name(dev, "led%d", pdev->id);
	if (ret)
		goto err_put;


	//开始初始化devtmpfs分支的方法实现
	/* cdev_device_add() 内部依次调用 cdev_add() 和 device_add()。 */
	cdev_init(&led->led_cdev, &led_cdev_fops);
	led->led_cdev.owner = THIS_MODULE;
	/* 发布 cdev 以后就可能有人 open()，先准备好可访问状态。 */
	led->online = true;
	ret = cdev_device_add(&led->led_cdev, dev);
	if (ret) {
		mutex_lock(&led_lock);
		led->online = false;
		mutex_unlock(&led_lock);
		goto err_put;
	}

	/* 4. 保存本次 probe 的运行时数据，remove() 会按 pdev 取回。 */
	platform_set_drvdata(pdev, led);
	dev_info(&pdev->dev, "probe: /dev/%s\n", dev_name(dev));
	return 0;

err_put:
	put_device(dev);
	return ret;
}

static void led_pdrv_remove(struct platform_device *pdev)
{
	struct led_data *led = platform_get_drvdata(pdev);

	mutex_lock(&led_lock);
	led->online = false;
	mutex_unlock(&led_lock);

	cdev_device_del(&led->led_cdev, &led->cdev_dev);
	put_device(&led->cdev_dev);
	dev_info(&pdev->dev, "remove: led%d\n", pdev->id);
}

/* 三、平台总线匹配与模块入口。 */

/* platform_match() 比较 pdev->name 与表中每一项的 name。 */
static const struct platform_device_id led_pdev_ids[] = {
	{ .name = "led_pdev" },
	{ }	/* 空项标记表尾 */
};
MODULE_DEVICE_TABLE(platform, led_pdev_ids);



//一个静态的平台驱动实例
static struct platform_driver led_pdrv = {
	.driver = {
		.name = "led_pdev",
	},
	.id_table = led_pdev_ids,
	.probe = led_pdrv_probe,                    //平台驱动启动方法
	.remove_new = led_pdrv_remove,	/* Linux 6.6 的 void 版本回调 */
};

static int __init led_pdrv_init(void)
{
	int ret;


	//devtmpfs分支
	/* 批量申请一个动态主设备号下的三个次设备号 0、1、2。 */
	ret = alloc_chrdev_region(&led_base, 0, LED_COUNT, "led_cdev");
	if (ret)
		return ret;


	//sysfs配置分支：/sys/class
	my_led_class = class_create("my_leds");
	if (IS_ERR(my_led_class)) {
		ret = PTR_ERR(my_led_class);
		goto err_region;
	}


	//平台设备驱动分支: /sys/bus
	/* 如果设备先注册，这一步就可能同步触发三次 probe()。 */
	ret = platform_driver_register(&led_pdrv);           //注册到platform_bus实例中去
	if (ret)
		goto err_class;
	return 0;

err_class:
	class_destroy(my_led_class);
err_region:
	unregister_chrdev_region(led_base, LED_COUNT);
	return ret;
}

static void __exit led_pdrv_exit(void)
{
	/* 先让每个已绑定设备执行 remove()，再释放共用的类和设备号。 */
	platform_driver_unregister(&led_pdrv);
	class_destroy(my_led_class);
	unregister_chrdev_region(led_base, LED_COUNT);
}

module_init(led_pdrv_init);
module_exit(led_pdrv_exit);

MODULE_LICENSE("GPL");
MODULE_DESCRIPTION("EBF6ULL-PRO platform driver for three LED character devices");
```
