下面开始学习input子系统

# 没有input子系统

在没有的时候，我们假设，gpio5上，接了不同的按键设备，我们肯定会实现对应的button驱动

按照之前学习的知识，我们完全可以自己实现。

```
                  用户应用程序
                       │
                  open / read
                       │
                       ▼
                  /dev/button
                       │
                       ▼
                file_operations
                       │
                       ▼
                 按键设备驱动
                       │
              ┌────────┴────────┐
              ▼                 ▼
          GPIO子系统          IRQ子系统
              │                 │
              └────────┬────────┘
                       ▼
                    物理按键
```

我们需要**自己实现一个按键驱动的驱动运行时资源**。

```c
struct button_data {

    dev_t devno;

    struct cdev cdev;                    //用户空间接口

    struct class *class;
    struct device *device;

    struct gpio_desc *gpio;             //gpio子系统的一个实例

    int irq;                            //中断子系统的一个IRQ资源

    int key_value;                      //保存中断读取的按键事件

    wait_queue_head_t wait_queue;       //进程上下文睡眠的等待队列
};
```

所以<mark style="background:#fff88f"><font color="#000000">当read进入内核态的驱动后，就直接开始sleep阻塞，然后直到发生中断，读取按键值，然后唤醒进程上下文，拷贝到用户空间，返回</font></mark>

当按键产生中断时：

```c
static irqreturn_t button_irq_handler(int irq, void *dev_id)
{
    struct button_data *button = dev_id;

    button->key_value = gpiod_get_value(button->gpio);        //中断里面写好按键值

    wake_up_interruptible(&button->wait_queue);               //唤醒进程上下文

    return IRQ_HANDLED;
}
```

然后在自己实现的 `read()` 中，将按键状态拷贝给用户空间。

<mark style="background:#ff4d4f">但是，如果系统中存在大量不同的输入设备呢</mark>？

```
/dev/button
/dev/keyboard
/dev/mouse
/dev/touchscreen
/dev/joystick
/dev/remote_control
```

每个驱动开发者都需要自己实现：

- 字符设备注册。
- `open()`、`read()`、`poll()`。
- 中断事件缓存。
- 阻塞与唤醒。
- 用户空间数据传递。
- 自定义输入数据格式。

甚至不同开发者对按键的定义都可能不一样。

```
驱动A：1表示按下，0表示松开
驱动B：0表示按下，1表示松开
驱动C：0x01表示按下，0x02表示松开
```

上层应用程序就必须针对不同设备进行适配。

于是 Linux 提供了统一的输入子系统。



# 有了 Input 子系统

把信息上报这件事情，和驱动操作字符设备，拆分开来，<mark style="background:#fff88f">如果一个设备有上报的需求，就单独弄一个文件</mark>，**不用再像以前那样，用户直接read设备文件**。

```
                    用户应用程序
                          │
                     open / read
                          │
                          ▼
                 /dev/input/eventX
                          │
                          ▼
                ┌──────────────────┐
                │   Input 子系统    │
                │                  │
                │  统一事件格式     │
                │  统一设备管理     │
                │  统一事件分发     │
                │  统一用户接口     │
                └────────┬─────────┘
                         │
       ┌─────────┬───────┴───────┬─────────┐
       ▼         ▼               ▼         ▼
    按键驱动   键盘驱动        鼠标驱动   触摸屏驱动
       │         │               │         │
       ▼         ▼               ▼         ▼
      GPIO      USB             USB       I2C
```

设备驱动开发者只需要完成两件核心工作：

1. 告诉 Input 子系统，这个设备能够产生哪些输入事件。
2. 当硬件产生输入事件时，将事件上报给 Input 子系统。

至于字符设备注册、事件缓存、用户空间读取等公共工作，可以交给 Input 子系统中的通用处理模块完成。

这就是 Input 子系统最重要的设计思想。



# input子系统整体架构

Linux 将 Input 子系统划分为三个主要层次。

```
════════════════════ 用户空间 ════════════════════

         Qt / 桌面环境 / evtest / 用户程序
                         │
                   open/read/poll
                         │
                         ▼
    /dev/input/event0   event1   event2   ...

════════════════════ 内核空间 ════════════════════

┌───────────────────────────────────────────────┐
│              Input Handlers                   │
│                事件处理层                      │
│                                               │
│     evdev        mousedev        joydev       │
│                                               │
│       struct input_handler                    │
└──────────────────────┬────────────────────────┘
                       │
              struct input_handle
                       │
┌──────────────────────┴────────────────────────┐
│                 Input Core                    │
│                  核心层                        │
│                                               │
│    输入设备管理    能力管理    状态管理         │
│    设备匹配        事件过滤    事件分发         │
│                                               │
│              drivers/input/input.c            │
└──────────────────────┬────────────────────────┘
                       │
             input_report_xxx()
                       │
┌──────────────────────┴────────────────────────┐
│                Input Drivers                  │
│                 硬件驱动层                     │
│                                               │
│    gpio_keys    USB键盘    鼠标    触摸屏      │
│                                               │
│              struct input_dev                 │
└──────────────────────┬────────────────────────┘
                       │
════════════════════ 硬件层 ══════════════════════
                       │
           GPIO / USB / I2C / SPI
```



下面来逐一介绍，看看到底是如何把原来的cdev，read，sleep，handler中wakeup的事件上报功能，给单独剥离开来的。

这样以后，我们如果要实现上面的逻辑，就没有必要在button的驱动运行时资源中，自己定义一个cdev了，直接定义一个input_dev就行，这样button完成一次中断后，就会自己进行通知上层打开input_handle的多个对象。实现批量**自定义类型通知**。
































