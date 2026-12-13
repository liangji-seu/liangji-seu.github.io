
# 安装交叉编译工具链

- host架构x86, 系统ubuntu22.04
- 目标架构riscv64

编译工具链在compile_tools/下

![[Pasted image 20261121140654.png|384]]


# qemu虚拟机安装

这里是源码下载，./configure构建cmake编译项目，conda qemu环境，源码编译好的

从结果来看，qemu其实就是编译出一堆qemu-xxx的工具。借助里面的api来实现虚拟机的制作

看了介绍，**大致可以把qemu理解为是一组普通进程（线程来模拟虚拟机的多cpu）和内核进程（负责内存管理）**


./build/下编译出来的就是qemu提供的各个可执行文件的工具，下面简单浏览一下

![[Pasted image 20261121141308.png|603]]



## 模拟一台完整的计算机

### `qemu-system-aarch64`

模拟的是一台完整计算机。

```
qemu-system-aarch64
    │
    ├── 虚拟 CPU
    ├── 虚拟 RAM
    ├── 虚拟中断控制器
    ├── 虚拟 UART
    ├── 虚拟磁盘
    │
    └── Guest Linux Kernel
          ├── 进程管理
          ├── 内存管理
          ├── VFS
          └── 设备驱动
```

因此，你可以直接启动自己编译的 ARM64 Linux 内核，观察内核启动过程、调试驱动程序。


### `qemu-aarch64`

它不模拟完整计算机，而是模拟 ARM64 用户态程序的执行环境。

例如，在 x86_64 Linux 上运行一个 ARM64 ELF 程序：

```
qemu-aarch64 ./hello_arm64
```

它不会启动 ARM64 Linux 内核，而是借助宿主机 Linux 内核提供系统调用服务（并处理架构间的差异）。



### 常用工具

**①** `qemu-system-aarch64`**：启动 ARM64 Linux 内核**

```
./build/qemu-system-aarch64 \
    -M virt \
    -cpu cortex-a57 \
    -m 1024 \
    -smp 4 \
    -kernel Image \
    -nographic
```

这里的参数分别表示：

|参数|含义|
|---|---|
|`-M virt`|选择 ARM 虚拟开发板|
|`-cpu cortex-a57`|选择虚拟 CPU 型号|
|`-m 1024`|提供 1024 MiB 虚拟 RAM|
|`-smp 4`|创建 4 个 vCPU|
|`-kernel Image`|指定 Linux 内核镜像|
|`-nographic`|不使用图形界面|
这只是一个启动参数示例。实际启动 Linux 还可能需要指定设备树、内核启动参数和根文件系统。


---


**②** `qemu-img`**：创建虚拟磁盘**

例如：

```
./build/qemu-img create -f qcow2 disk.qcow2 10G
```

这会创建一个最大虚拟容量为 10 GiB 的磁盘镜像文件。

其中 `qcow2` 是 QEMU 常见的虚拟磁盘格式，支持按需分配空间、快照等功能。

---


**③** `qemu-system-x86_64`**：调试 x86 Linux 内核**

```
./build/qemu-system-x86_64 \
    -m 2048 \
    -smp 4 \
    -kernel bzImage \
    -append "console=ttyS0" \
    -nographic \
    -s -S
```

其中：

- `-s`：开启 GDB 调试端口（默认 TCP 1234）。
    
- `-S`：启动后暂停 CPU，等待调试器继续执行。
    

这个组合特别适合学习 Linux 内核的启动、内存管理、调度等源码。



# qemu源码分析

这边先来学习理解一下qemu是如何进行设备模拟的，这样我们下面才好自行添加自己的设备

## 主体代码
system/main.c

![[Pasted image 20261122100831.png|676]]

> 我们这里说的是qemu-system这个指令工具的启动，他应该是负责组装所有提供的硬件的


可以看到，主要过程就3个：
- **qemu_init**
	- 负责 QEMU 的初始化，包括参数解析、设备初始化并根据解析的参数进行配置
- **qemu_default_main**
	- QEMU 的主循环，它将**循环监听事件**并进行处理

至少能看出，**他是如何启动你的virt的虚拟板卡的**



## 参数解析过程

![[Pasted image 20261122101148.png]]

先整体看一下，源码里面确实都有这些方法的调用

```txt
QEMU 主程序
│
├── ① 解析命令行参数
│      │
│      ├── -M quard-star
│      ├── -smp 4
│      └── -m 512M
│
├── ② 将参数保存到 QEMU 配置对象
│      │
│      ├── Machine 类型 = quard-star
│      ├── machine->smp.cpus = 4
│      └── machine->ram_size = 512 MiB
│
├── ③ 初始化 Quard Star 板卡
│      │
│      ├── quard_star_cpu_create()
│      │      └── 根据 SMP 配置创建 Hart
│      │
│      ├── 创建 MROM、SRAM
│      │
│      ├── 创建 DRAM
│      │      └── 使用 machine->ram_size
│      │
│      └── 创建 UART 等设备
│
└── ④ 启动虚拟 CPU
```

### 相关数据结构

#### 基础数据结构
include/qemu/queue.h
定义了四种数据结构：单链表，双向链表，简单队列，尾队列


- QSLIST 单链表
- QLIST  双向链表
- QSIMPLEQ 简单队列
- QTAILQ       尾队列

![[Pasted image 20261122101409.png|540]]



这边都有提供对应的库接口，和linux内核源码很像




#### 参数选项的结构体

参数链表， include/qemu/option.h，   Opts=options=选项，参数

```c
struct QemuOptsList {

    const char *name;
    const char *implied_opt_name;
    bool merge_lists;  /* Merge multiple uses of option into a single list? */
    QTAILQ_HEAD(, QemuOpts) head;     //持有一个元素为struct QemuQpts的队列
    QemuOptDesc desc[];
};


struct QemuOpts {

    char *id;
    QemuOptsList *list;
    Location loc;
    QTAILQ_HEAD(, QemuOpt) head;     //持有一个元素为struct QemuOpt的队列
    QTAILQ_ENTRY(QemuOpts) next;     //指向下一个QemuOpts队列元素
};


//这个应该就是一个具体的参数结构体了
struct QemuOpt {

    char *name;
    char *str;

    const QemuOptDesc *desc;

    union {
        bool boolean;
        uint64_t uint;
    } value;

    QemuOpts     *opts;             //指向其所属的 `QemuOpts` 实例
    QTAILQ_ENTRY(QemuOpt) next;     //执行下一个QemuOpt队列元素
};

//描述一个选项的若干信息
typedef struct QemuOptDesc {

    const char *name;
    enum QemuOptType type;
    const char *help;
    const char *def_value_str;
    
} QemuOptDesc;
```

综上，可以看出，参数选项，用一个QemuOptsList实例，来组织了一个**二维的选项网络**


qemu_init的第一部分：就是通过
- qemu_add_opts()
	- 把QemuOptsList这个二维参数网络，加入**vm_config_groups**
- qemu_add_drive_opts()
	- 把QemuOptsList这个二维参数网络，加入**drive_config_groups**

**把所有的参数收集好，进行存储**

之后`QEMU` 会调用 `module_call_init(MODULE_INIT_OPTS)` 进行**参数模块类型链表** `ModuleTypeList` 的初始化




### 参数解析

在通过
- qemu_add_opts
- qemu_add_drive_opts
- module_call_init
初始化好配置存储，参数模块类型链表的初始化后，下面就是要来**解析参数**了（**这里解析的是启动** `qemu-system-riscv64` **时传入的命令行参数，而不是** `virt.h` **中定义的板卡参数**）
![[Pasted image 20261122105124.png|526]]![[Pasted image 20261122105136.png|421]]








解析分为**两个阶段**，**所有可用的参数**以 `QEMUOption` 类型存储在 `qemu_options` 数组中，这个数组是根据 `qemu-options.hx` 文件进行填充的。（也就是说，qemu_options是从qemu-options.hx中读取出来的）

- **参数解析的第一阶段**会通过 `lookup_opt()` 函数在该数组中进行查找，以确定是否是合法参数，并将其后跟随的参数（如果有）存入 `poptarg`。
- **第二阶段**同样使用 `lookup_opt()` 函数进行查找，判断模拟的目标是否支持该参数，并根据选项的类型执行不同的分支，具体实现在 `softmmu/vl.c` 中




<mark style="background:#fff88f">可以看到，他把qemu-system-riscv64 指令的 -kernel 参数指定的参数，存储到一个静态变量里面</mark>
![[Pasted image 20261122105335.png|365]]![[Pasted image 20261122105413.png|260]]




<mark style="background:#fff88f">最后在qemu_validate_options中，检查指令的参数是否合法</mark>
![[Pasted image 20261122105537.png|376]]

比如检查一些参数搭配是否合法
![[Pasted image 20261122105605.png]]


下面列一下常用的参数，混个眼熟


 **① 虚拟机硬件配置**

| 命令行参数             | 内部标识符                | 作用             |
| ----------------- | -------------------- | -------------- |
| `-M` / `-machine` | `QEMU_OPTION_M`      | 选择虚拟板卡类型       |
| `-cpu`            | `QEMU_OPTION_cpu`    | 选择 CPU 模型      |
| `-smp`            | `QEMU_OPTION_smp`    | 配置 vCPU 数量及拓扑  |
| `-m`              | `QEMU_OPTION_m`      | 配置虚拟机 RAM 容量   |
| `-numa`           | `QEMU_OPTION_numa`   | 配置 NUMA 拓扑     |
| `-device`         | `QEMU_OPTION_device` | 添加虚拟硬件设备       |
| `-object`         | `QEMU_OPTION_object` | 创建 QOM 用户可配置对象 |

例如：

```
-M virt -cpu rv64 -smp 4 -m 512M
```

就是让 QEMU 创建一台具有 4 个 vCPU、512 MiB RAM 的 RISC-V `virt` 虚拟机。

**Machine 类型定义的是一套虚拟硬件平台，而不是一台 CPU 数量、内存容量全部固定的计算机**

**板卡设计规定硬件资源如何连接、如何寻址；启动参数决定这次实例化多少资源、分配多大容量**

例如，`virt` 板卡的 DRAM 基地址可以固定为：

```
0x80000000
```

但是 DRAM 容量可以是：

```
-m 128M
-m 512M
-m 2G
```

基地址不变，容量变化。CPU 也是类似的道理。






 **② 启动与镜像加载**

| 命令行参数     | 内部标识符                | 作用            |
| --------- | -------------------- | ------------- |
| `-kernel` | `QEMU_OPTION_kernel` | 指定内核或直接启动镜像   |
| `-bios`   | `QEMU_OPTION_bios`   | 指定固件镜像        |
| `-initrd` | `QEMU_OPTION_initrd` | 指定初始 RAM 文件系统 |
| `-append` | `QEMU_OPTION_append` | 向内核传递启动参数     |
| `-drive`  | `QEMU_OPTION_drive`  | 配置虚拟磁盘后端      |
| `-boot`   | `QEMU_OPTION_boot`   | 配置启动顺序等选项     |

例如：

```
-kernel Image \
-append "console=ttyS0" \
-initrd rootfs.cpio.gz
```

其中 `-append` 指定的是 **Guest Linux 内核的命令行参数**，而不是 QEMU 自身的参数。

 **③ 显示、串口、调试**

| 命令行参数        | 内部标识符                   | 作用                     |
| ------------ | ----------------------- | ---------------------- |
| `-nographic` | `QEMU_OPTION_nographic` | 关闭图形显示，终端复用串口和 Monitor |
| `-display`   | `QEMU_OPTION_display`   | 选择图形显示后端               |
| `-serial`    | `QEMU_OPTION_serial`    | 配置虚拟串口后端               |
| `-monitor`   | `QEMU_OPTION_monitor`   | 配置 QEMU Monitor        |
| `-S`         | `QEMU_OPTION_S`         | 启动后暂停 vCPU             |
| `-s`         | `QEMU_OPTION_s`         | 启用默认 GDB 调试端口          |
| `-gdb`       | `QEMU_OPTION_gdb`       | 配置 GDB 调试接口            |
| `-d`         | `QEMU_OPTION_d`         | 输出 QEMU 内部执行日志         |
| `-D`         | `QEMU_OPTION_D`         | 指定日志文件                 |

例如：

```
qemu-system-riscv64 \
    -M virt \
    -nographic \
    -S -s
```

适合使用 GDB 调试 RISC-V 启动流程。

 **④ 运行加速与其他常见选项**

|命令行参数|内部标识符|作用|
|---|---|---|
|`-accel`|`QEMU_OPTION_accel`|选择 TCG、KVM 等加速器|
|`-netdev`|`QEMU_OPTION_netdev`|配置网络后端|
|`-chardev`|`QEMU_OPTION_chardev`|配置字符设备后端|
|`-no-reboot`|`QEMU_OPTION_no_reboot`|Guest 重启时退出 QEMU|
|`-no-shutdown`|`QEMU_OPTION_no_shutdown`|Guest 关机后保留 QEMU 进程|

以上名称参考了 QEMU 官方源码中的 `qemu-options.hx`，不同版本的选项及内部枚举可能存在差异。






## virt板卡的初始化

### QOM，注册一个板卡
QOM（QEMU Object Model）实现了面向对象机制

它**提供了一个框架**用于**注册**用户可创建的**类**，并**实例化**这些类的**对象**。它提供了以下特性：
- 一个支持**动态地注册“类”**的系统
- “类”的单继承
- “无状态接口”的多重继承

**QEMU 中的机器组件（Machine）就是通过 QOM 进行抽象的**

![[Pasted image 20261122110826.png]]

QOM 中定义一个类 `MyType` 一般需要 
- `TypeInfo`
	- 用户定义类时提供的该类的信息，其会在注册到系统时被转换成 `TypeImpl`
- `MyTypeClass`，
	- 提供该**类的虚函数列表**供子类实现
- `MyTypeState`，
	- 记录了**该类的对象**的相关信息
- `TypeImpl` 等结构，

QOM 中**注册的类**在 **main 函数执行之前**就统一**添加到了链表**中


<mark style="background:#fff88f">以 virt 设备为例</mark>，在 `hw/riscv/virt.c` 中，代码的最后通过 `type_init(virt_machine_init_register_types)` 将 virt 设备注册到了系统中

**说明在编译阶段，就被注册到静态区域了**
![[Pasted image 20261122111245.png|352]]



**所以在main.c执行前，就已经静态完成了板卡设计的注册，main.c解析参数，启动，只是指定启用哪些具体的板卡配置**


![[Pasted image 20261122111520.png|611]]



---

## qemu-system源码trace

下面来看一下，qemu-system是如何注册一个板卡类型，然后进行实例化，装配的

下面先了解一下这些类的设计

- **struct MachineClass**  表示一个板卡类
	- 他的具体对象，比如struct MachineClass virt,    struct MachineClass quard_star， 表示一个板卡的相关基础配置，操作函数（装配行为等）
- **struct MachineState** 表示一个具体的板卡类
	- struct MachineState instance, 表示一个具体的板卡实例，定义多少个cpu核心等等。
- **strcut TypeInfo**
	- 表示你要注册的一个板卡类型信息
- **struct TypeImpl**
	- 表示一个已经注册生效了的板卡类型信息

---

下面接着来看一个C语言实现面向对象机制的技巧
1. **类对象/实例对象**
因为C语言没有类的机制，所以你需要一块内存，用来描述一个已经创建的类class mytype，然后你也需要一块内存，来描述这个mytype xxx的类实例。

2. **Object, ObjectClass字段**
和linux内核链表的使用一样，一般会在一个实例内存的开头，嵌入一些Object的字段，用来标记这个实例对象，是属于哪一个类的，或者和哪个类对象相关。用这种方式，把一个实例和另一个实例进行关联。




---

下面来简单总结一下，qemu-system，**注册，构造板卡，装配板卡的一个流程**

```txt
进程启动
│
├─ main() 之前：登记初始化回调
│  │
│  └─ type_init(virt_machine_init_register_types)
│       展开生成的 constructor 由运行时执行
│       └─ register_module_init(fn, MODULE_INIT_QOM)
│            └─ QOM 初始化队列 ← fn
│
└─ main()
   └─ qemu_init()
      │
      ├─ ① 登记类型
      │  qemu_init_subsystems()
      │  └─ module_call_init(MODULE_INIT_QOM)
      │     └─ 执行队列里的回调
      │        ├─ machine_register_types()
      │        │  └─ machine_info → TypeImpl → 类型表["machine"]
      │        └─ virt_machine_init_register_types()
      │           └─ virt_machine_typeinfo → TypeImpl → 类型表["virt-machine"]
      │
      ├─ ② 初始化类，选出 virt
      │  qemu_create_machine()
      │  └─ select_machine()
      │     ├─ object_class_get_list(TYPE_MACHINE, false)
      │     │  └─ 枚举到 virt-machine，按需执行 type_initialize()
      │     │     ├─ 确保父类 machine 已初始化
      │     │     ├─ 分配 virt 自己的类对象，沿用 MachineClass 布局
      │     │     ├─ 复制父类的字段和方法
      │     │     ├─ machine_class_base_init() → mc->name = "virt"
      │     │     └─ virt_machine_class_init()
      │     │        ├─ mc->init = virt_machine_init
      │     │        └─ 给类添加 aia 属性，关联 getter / setter
      │     └─ find_machine("virt", ...) → 选中 virt 的类对象
      │
      ├─ ③ 创建板卡实例（仍在 qemu_create_machine() 内）
      │  object_new_with_class(virt 的类对象)
      │  ├─ 分配 sizeof(RISCVVirtState)，让实例指向它的类对象
      │  ├─ machine_initfn()               → 初始化通用 MachineState
      │  └─ virt_machine_instance_init()  → 创建 flash 对象等
      │  current_machine 指向这块板卡，挂到 QOM 树的 /machine
      │
      ├─ ④ 把命令行选项写入实例
      │  qemu_apply_machine_options()
      │  └─ virt_set_aia() → 这台机器的 s->aia_type = VIRT_AIA_TYPE_APLIC
      │
      └─ ⑤ 按实例配置装配板卡
         qemu_init_board()
         └─ machine_run_board_init(current_machine, ...)
            └─ machine_class->init(machine)
               └─ virt_machine_init(machine)
                  ├─ 根据配置创建 hart 和中断控制器
                  ├─ 装配 VirtIO MMIO、PCIe 等设备
                  └─ 以 UART0 为例：serial_mm_init()
                     ├─ qdev_new(TYPE_SERIAL_MM) → 创建设备实例
                     ├─ 设置设备属性 → realize
                     ├─ 接到中断控制器的第 10 号输入
                     └─ 将 UART MMIO 映射到 0x10000000
```

### main()之前
![[Pasted image 20261123160924.png|316]]


![[Pasted image 20261123161009.png|467]]


![[Pasted image 20261123161032.png|522]]


![[Pasted image 20261123161106.png|431]]


用宏type_init，来注册了一个（注册类型的静态方法）到**QOM注册方法链表**里面



### main()

下面就是开始主流程运行
![[Pasted image 20261123161206.png|307]]
#### qemu_init()

![[Pasted image 20261123161229.png|293]]

上面这一块都是我们的参数解析了，这边不是注册装配的重点

##### 注册TypeInfo

**真正的核心是qemu_init_subsystems**, 在这个里面，**开始注册各个模块**（调用之前注册的静态方法）

![[Pasted image 20261123161331.png|325]]![[Pasted image 20261123161419.png|195]]

![[Pasted image 20261123161606.png|411]]

针对每一个注册的静态方法，都区调用他的init(), 这个init函数指针，就是指向的我们上面注册的fn，也就是我们的**静态方法**

---

这里就开始跳转到virt.c， 使用type_register_static， 来把TypeInfo这个板卡类型，给注册进去
![[Pasted image 20261123161736.png|357]]

```txt
static const TypeInfo virt_machine_typeinfo = {

    .name       = MACHINE_TYPE_NAME("virt"),       //"virt-machine"
    .parent     = TYPE_MACHINE,                    //"machine"
    .class_init = virt_machine_class_init,         //指向MachineClass表示的这一类板卡的的通用装配函数
    .secure     = true,
    .instance_init = virt_machine_instance_init,   //指向MachineState表示的实例对象的构造方法
    .instance_finalize = virt_machine_instance_finalize,
    .instance_size = sizeof(RISCVVirtState),       //指向MachineState表示一个实例对象的空间大小
    .is_available = target_base_riscv,
    .interfaces = (const InterfaceInfo[]) {
         { TYPE_HOTPLUG_HANDLER },
         { }
    },
};

```

![[Pasted image 20261123162044.png|331]]


下面开始使用type_register_static来注册TypeInfo这片内存

![[Pasted image 20261123162135.png|317]]

![[Pasted image 20261123162157.png|457]]


**type_new，实现了从一个TypeInfo内存，到TypeImple内存的返回，TypeImple就表示这个类型，被注册了**

![[Pasted image 20261123162646.png|474]]

**这边可以看到，就是构造了一个TypeImple的实例，然后拷贝TypeInfo的东西。**


然后type_table_add， 把我们的这个TypeImple注册类型实例，**加入哈希表**


**至此，就完成了这个TypeInfo的注册**


---
##### 创建板卡

qemu_init_system，注册了TypeImple之后，下面就是qemu_create_machine具体构造出板卡实例了

![[Pasted image 20261123162936.png|401]]


![[Pasted image 20261123163050.png]]


---
**我们先看如何构造出MachineClass类对象的，这块内存，用来描述一个抽象的板卡，其中qdict，就是我们参数解析出来的-M 后面的板卡名，比如virt**， 可以看到select_machine返回的就是构造好的MachineClass的内存指针

![[Pasted image 20261123163406.png|530]]
machine_type = "virt"

![[Pasted image 20261123163502.png|429]]
![[Pasted image 20261123163547.png|495]]

这里开始遍历表里面，属于machine类型的，如果是属于machine类型下面的，就触发收集回调，然后遍历函数里面，也负责进行构造相应的MachineClass

![[Pasted image 20261123164033.png|505]]
**object_class_foreach_tramp, 这个就是对每一个machine属类下的类型，进行构造MachineClass内存实例**

![[Pasted image 20261123164149.png|409]]


**type_initialize负责构造一个MachineClass实例，然后记录到TypeImple->class指针字段**

![[Pasted image 20261123164326.png|313]]![[Pasted image 20261123165127.png|593]]

**先申请一块MachineClass空内存，然后从TypeImple的父类那里先拷贝一下class字段的内容（这个应该就是MachineClass基类对象了）**
![[Pasted image 20261123164521.png|407]]
然后在这个virt-machine的MachineClass实例的type字段，和TypeImple进行绑定

之后就可以开始class_init的初始化（<mark style="background:#fff88f">这里我上面说错了，仅仅只是初始化一些板卡的默认配置， 比如父类的MachineClass的class_init设置默认RAM=128MB</mark>）

父类的 `machine_class_init()` 在 `hw/core/machine.c:1070`，它会把 `default_ram_size` 设为 `128 MiB`

看一下父TypeImple的内容，和父MachineClass的class_init方法，**设置默认属性**
![[Pasted image 20261123165342.png|279]]![[Pasted image 20261123165328.png|392]]



**之后就可以看看，子TypeImple的（virt板卡），他的MachineClass，实际上就是直接拷贝的父MachineClass的内存**
![[Pasted image 20261123165558.png|543]]
![[Pasted image 20261123164713.png|428]]


```txt
TypeImpl["machine"].class       ──▶ 父类对象，布局 MachineClass
                                       │
                                       │ 复制父类已有字段和方法
                                       ▼
TypeImpl["virt-machine"].class  ──▶ virt 类对象，布局也是 MachineClass
```



**之后呢，virt-machine也开始初始化自己这一类板卡的基础通用配置**

![[Pasted image 20261123165621.png|390]]

> 可以看到，就是初始化MachineClass类对象的具体字段，比如这一类板卡的名称，最大核心数等，里面mc->init，**才是真正的板卡启动装配的方法**

![[Pasted image 20261123165701.png|503]]




---
然后回到我们构造MachineClass类对象的方法
![[Pasted image 20261123170006.png|481]]

**我们已经创建好了所有MachineClass对象，现在要返回我们需要的，也就是find_machine**

![[Pasted image 20261123170040.png|470]]

**实际上就是返回一个指针**， <mark style="background:#fff88f">至此，MachineClass类对象，构造完毕</mark>

> 每个MachineClass类对象，他和父MachineClass挂钩，也和对应的TypeImple对象挂钩


![[Pasted image 20261123170113.png]]


---

下面开始构造具体的板卡MachineState实例，每个实例对象，代表一个具体的板卡

![[Pasted image 20261123170308.png]]


![[Pasted image 20261123170327.png|237]]

这个就是个强制类型转换
![[Pasted image 20261123170346.png|587]]


![[Pasted image 20261123170402.png|222]]![[Pasted image 20261123170416.png|413]]

看一下每个MachineClass类对象的开头字段，就是**ObjectClass字段**

所以current_machine = MACHINE(object_new_with_class(OBJECT_CLASS(machine_class)));//创建State实例

这句话就是，我们现在看这个virt的MachineClass类对象的开头字段，调用<mark style="background:#fff88f">object_new_with_class</mark>
![[Pasted image 20261123170613.png|305]]

![[Pasted image 20261123170714.png|392]]

**这函数的作用就是，从MachineClass的开头字段，获得对应的TypeImple，然后得到对应的MachineState的大小，然后分配内存，然后先用Object* obj的头部字段的指针表示他（表示一个未创建完毕的MachineState）**

**然后object_initialize_with_type，来初始化MachineState的实例对象的内存**

![[Pasted image 20261123171000.png|505]]
![[Pasted image 20261123171032.png|340]]

**然后调用你注册的MachineState的instance_init的方法（注册在TypeImple中），对你的这个具体的板卡实例，MachineState, 进行具体的初始化**

> 这一块是递归调用的，**父先子后**

![[Pasted image 20261123171331.png|406]]

![[Pasted image 20261123171129.png|423]]

---

下面来看一下具体板卡RISCVVirtState类，和内部的MachineState的具体定义
![[Pasted image 20261123171505.png|416]]

![[Pasted image 20261123171445.png|485]]


---
<mark style="background:#fff88f">下面看一下Virt的RISCVVirtState的具体init</mark>

![[Pasted image 20261123171638.png|356]]

可以看到，直接从头部字段Obj，就直接强制转换地址类型，开始解析整个RISCVVirtState

这个函数用 `RISCV_VIRT_MACHINE(obj)` 取得完整的 `RISCVVirtState *`，然后
- 执行 `virt_flash_create(s)`，
- 设置 `oem_id`、`oem_table_id`，
- 并把 `acpi`、`iommu_sys` 设为 `AUTO`。

先是进行virt_flash_create(s), 往他的字段里面，塞了两个flash
![[Pasted image 20261123171744.png|437]]
```
virt_machine_instance_init(A)                hw/riscv/virt.c:985
  └─ virt_flash_create(s)                     hw/riscv/virt.c:129
       ├─ riscv_flash_create(..., "virt.flash0", "pflash0", ...)
       └─ riscv_flash_create(..., "virt.flash1", "pflash1", ...)
            ├─ qdev_new(TYPE_PFLASH_CFI01)     hw/riscv/device-common.c:62
            ├─ 设置扇区大小、总线宽度等属性
            ├─ 把 flash 挂为这台机器的 QOM 子对象
            └─ 把机器的 pflash0/pflash1 属性指向对应 flash 的 drive 属性
```

`virt_flash_create()` 把两个设备指针存进 `s->flash[0]` 和 `s->flash[1]`。

而 `s->aia_type` 仍是清零得到的 `VIRT_AIA_TYPE_NONE`。

<mark style="background:#fff88f">flash 的 `realize` 和地址映射在后续板卡装配时完成</mark>，可以从 `virt.c:950` 的 `virt_flash_map()` 跟到 `hw/riscv/device-common.c:81`。

父子 `instance_init` 都返回后，QOM 还会走一遍父先子的 `instance_post_init`。这条类型链没有配置该回调，所以随后就从 `object_new_with_class()` 返回。


---

之后回到这里，virt的RISCVVirtState，**已经创建完了**


![[Pasted image 20261123172110.png|666]]


![[Pasted image 20261123172438.png]]


##### 把命令行的参数，作用于板卡上


![[Pasted image 20261123172643.png]]






##### 按照实例配置，装配板卡

![[Pasted image 20261123172816.png|648]]

![[Pasted image 20261123172844.png|348]]![[Pasted image 20261123172856.png|349]]


![[Pasted image 20261123172936.png|576]]


**current_machine是RISCVVirtState实例，得到MachineClass字段*

然后进入**machine_run_board_init**

![[Pasted image 20261123173130.png]]



![[Pasted image 20261123173158.png|417]]

![[Pasted image 20261123173323.png|438]]

实际上走的就是装配方法，**virt_machine_init**, 进行装配

![[Pasted image 20261123173418.png|404]]

进行具体的板卡装配，具体设置好这个板卡的硬件描述

**`virt_machine_init()` 就是 RISC-V `virt` 板卡的接线代码**


---

它根据已经写入 `MachineState` 和 `RISCVVirtState` 的配置，
- 先建立 CPU 和中断控制器，
- 再把 RAM、ROM 和外设接入 guest 物理地址空间，
- 最后准备一份设备树给 guest。

```
                     soc0 / RISC-V hart array
                      ├─ hart 0
                      └─ hart 1
                           ▲
                           ├── 本地软件 / 定时器中断 ← CLINT
                           │
                           └── 外部中断 ← PLIC
                                          ├─ 1–8    VirtIO-MMIO transports
                                          ├─ 10     UART0
                                          ├─ 11     Goldfish RTC
                                          ├─ 32–35  PCIe INTx
                                          └─ 64–95  Platform bus 预留

hart 发出的物理地址访问 → system_memory
                           ├─ RAM、启动 ROM、两片 pflash
                           └─ PLIC、UART、VirtIO、PCIe 等 MMIO 区域
```

图里有两条独立的路径。**CPU 访问设备寄存器靠物理地址映射；设备通知 CPU 靠中断接线。** 读这个函数时，遇到一个外设，就分别找它的地址和 IRQ 接在哪里。


![[Pasted image 20261123174129.png]]


针对每一个插槽
![[Pasted image 20261123174227.png|374]]


![[Pasted image 20261123174318.png|618]]


![[Pasted image 20261123174353.png]]


![[Pasted image 20261123174438.png|390]]


> 所以hart，也就是硬件线程 = 虚拟cpu core

































# 学到的东西

- 11_26
	- 设备树
	- 中断架构
		- ![[Pasted image 20261127104736.png|452]]
		- ![[Pasted image 20261127105055.png|498]]
		- 相关官方文档
			- RISCV架构设计：
				- ![[Pasted image 20261127105620.png|239]]
				- https://docs.openhwfoundation.org/projects/cv32e40p-user-manual/en/cv32e40p_v1.2.1/intro.html?utm_source=chatgpt.com
			- mip寄存器设计
				- ![[Pasted image 20261127105637.png|334]]
				- https://docs.riscv.org/reference/isa/priv/machine.html?utm_source=chatgpt.com
				- ![[Pasted image 20261127105712.png]]
	- NUMA架构

# RISCV架构的学习

这里以CV32E40P这个32位的RISCV架构的hart的硬件芯片设计的角度，整体学习一下

## 整体架构图

![[Pasted image 20261127152126.png|555]]


## hart对外接口
![[Pasted image 20261127152150.png|606]]
![[Pasted image 20261127152208.png|542]]



## 指令管线

**CV32E40P 的四级指令流水线（Instruction Pipeline）**


**流水线不是一条指令执行完毕后，再开始执行下一条指令，而是把一条指令的执行过程拆成多个阶段，让多条指令同时处于不同阶段**

CV32E40P 使用四级顺序完成流水线：

1. IF：Instruction Fetch，指令获取。
2. ID：Instruction Decode，指令译码。
3. EX：Execute，执行。
4. WB：Write Back，回写。
![[Pasted image 20261127152838.png|503]]
**所以，hart内部针对每个部分，单独设计了硬件，这样就可以进行流水线并行了**



### IF，指令获取
```txt
Instruction Memory
        |
        v
 Prefetch Buffer
        |
        v
      IF/ID
```

这个模块只干两件事：
- **从存储器中获取指令**
	- PC指针指向一条指令，cpu通过指令接口-MMU-DDR , 读取[PC]的指令，存储器返回指令：`0x007302B3`
- **放入Prefetch Buffer预取缓冲区**
	- 预取缓冲区就是从DDR获取的指令并中间缓存（可以缓存两条32bit的数据），也支持RVC压缩指令解压，把16bit的压缩指令，预解码得到RV32I的32bit的基本指令形式


### ID，指令译码

```txt
Instruction
     |
     v
 Instruction Decoder
     |
     v
 Register File Read
     |
     v
 Forwarding Control
```

干3件事情：
- **指令译码**
	- 从`0x007302B3`，中翻译出指令为： `add x5, x6, x7`     操作类型是ADD，源寄存器x6, x7, 目标x5
- **读取寄存器**
	- 从GPR中读取x6 = 100, x7 = 200
- **数据相关性检查**
	- 就是图中的Forwarding Control， 就是转发控制逻辑
		- 比如`add x5, x6, x7`, `sub x8, x5, x9`, 后一条指令依赖前一条指令，所以产生了RAW（Read After Write）数据相关，避免指令重叠


### EX，指令执行

这里就开始进行真正的运算了
图中的EX区域包括：
- ALU：算术逻辑运算
- Multiplier : 乘法器
- Divider: 除法器
- LSU地址生成部分 ： 计算load/store地址

比如执行 `x5 = x6 + x7`, 也就是 x5 = 100 +200 = 300的计算（通过ALU）

这里有一个 CV32E40P 特有的细节：

**普通 ALU、乘法器和除法器指令的结果可以在 EX 阶段直接写回寄存器文件，并不是所有指令都必须等到 WB 阶段才写回。**

**而 Load 指令的结果需要经过 WB 阶段。**

**另外，分支指令的条件判断在 EX 阶段完成；跳转指令则在 ID 阶段处理。**


### WB，写回阶段

这个阶段主要负责将 **Load 指令**从**内存中读取的数据**写入寄存器文件

比如，指令`lw x5 8(x6)`, 假设`x6 = 0x80002000`, 这个就是源地址

所以EX阶段计算的地址为 `Address = 0x80002000 `

所以在EX阶段，LSU向DDR发起读取请求，等经过MMU-DDR后，DDR返回数据 也就是`DDR[0x80002008] = 0x12345678`

所以，WB阶段，这个结果被写回x5，所以也就是`x5 = 0x1234568`, 

**这就是WB阶段最典型的用途**
`
![[Pasted image 20261127154454.png|196]]



### 指令流水线，多条指令并行

前面我们只是让一条 `lw` 指令走完四个阶段。
但流水线真正的价值是：**当第一条指令进入 ID 阶段时，第二条指令已经可以进入 IF 阶段。**

假设有三条指令：

```txt
I1: add x5, x6, x7
I2: sub x8, x9, x10
I3: lw  x11, 8(x12)
```

![[Pasted image 20261127154553.png|455]]

**这里需要注意：普通 ADD、SUB 的结果在 EX 阶段就可以写回寄存器文件；表格中的 WB 主要体现 Load 指令的回写位置。**


我们用时间图来看：

```
             Cycle 1  2  3  4  5  6
           ┌────────────────────────
I1: ADD    │ IF  ID EX
I2: SUB    │     IF ID EX
I3: LW     │        IF ID EX WB
I4: ADD    │           IF ID EX
I5: SUB    │              IF ID EX
```

这就是**指令流水线**。

<mark style="background:#fff88f">理想情况下，流水线填满后可以做到每个时钟周期完成一条指令</mark>。

注意：这里的每周期一条是理想吞吐率，不代表每条指令只需要一个时钟周期完成。



#### 不同指令阶段之间的握手，交互
![[Pasted image 20261127155815.png|547]]


1. **流水线阶段之间的握手机制**
```txt
if_valid
if_ready

id_valid
id_ready

ex_valid
ex_ready

wb_ready
```
主要用于解决一个问题：

**如果下一个流水线阶段还没有准备好，当前阶段应该怎么办？**

- EX 阶段正在执行一个多周期除法。  
- ID 阶段已经准备好下一条指令。
- 但 EX 还不能接收新的指令。

这时候就需要暂停流水线传递。

![[Pasted image 20261127155949.png|425]]


如果EX阶段被阻塞

![[Pasted image 20261127160100.png|222]]![[Pasted image 20261127160116.png|125]]



这就是**流水线 Stall（停顿）**。

你图中的 `Forwarding Control` 和 `!stall` 就与这种控制机制有关。


#### 阶段中间寄存器

你会看到三个紫色的区域：

- IF/ID
- ID/EX
- EX/WB

它们是流水线寄存器（Pipeline Registers）。

它们的作用就是保存前一个阶段的计算结果和控制信息，供下一个阶段使用


#### EX 阶段的执行单元

ALU 全称是 **Arithmetic Logic Unit（算术逻辑单元）**，是 CPU 中专门负责整数算术运算和逻辑运算的硬件执行单元

你问为什么不能全部交给 ALU？核心原因是：**不同指令需要不同的硬件操作机制，有些操作如果全部用 ALU 实现，硬件效率会很低，甚至需要多个时钟周期。**


![[Pasted image 20261127160408.png|510]]


![[Pasted image 20261127163109.png|310]]





## 指令接口
下面看一下，指令接口，是如何工作的，输入输出有哪些

![[Pasted image 20261127190223.png]]

可以看到，这个指令接口，需要发出：
- 请求标志位
- 指令地址PC

然后DDR返回的是：
- 32bit的指令
- 指令有效位
- 完成标志位


## 数据接口 LSU
也就是**装载-存储单元**

核心的加载/存储单元（LSU）负责访问数据存储器。它支持对字（32 位）、半字（16 位）和字节（8 位）进行加载和存储

![[Pasted image 20261127190528.png]]


可以看到，需要先发出：
- 有效标志位
- **DDR的地址32bit**
- 读写标志位
- 字节使能标志位
- **写入的内容32bit**

然后等待DDR返回：
- **读入内容32bit**
- 读有效标志位
- DDR响应标志位



## 寄存器文件 Register File

CV32E40P 具有 **31 个 32 位宽的寄存器**，这些寄存器构成寄存器`x1`组`x31`。寄存器`x0`静态绑定到 0，只能读取，它不包含任何时序逻辑

**寄存器文件**有**三个读取端口**和**两个写入端口**。寄存器文件读取操作在ID阶段执行，寄存器文件写入操作在WB阶段执行。


## FPU

FPU 全称是 **Floating-Point Unit（浮点运算单元）**，它是 CPU 内部专门负责浮点数运算的硬件执行单元

你前面已经了解了 ALU、Multiplier、Divider、LSU，现在可以将 FPU 加入 CPU 的执行单元体系中

除了新增浮点运算处理单元，还对整数寄存器GPR新增了一组浮点寄存器组FPR

![[Pasted image 20261127191130.png|393]]

![[Pasted image 20261127191625.png|481]]

特别注意：
- `x0` 永远为 0，不需要实际的寄存器存储电路。
- `f0` 是普通浮点寄存器，可以正常读写，并不恒等于 0。


ALU 负责整数加减和逻辑运算，FPU 负责浮点运算。

例如：

```
add     x5, x6, x7    # 整数加法
fadd.s  f5, f6, f7    # FP32 浮点加法
```

虽然都是加法，但是 CPU 会使用不同的硬件执行单元。


![[Pasted image 20261127191258.png|553]]


![[Pasted image 20261127191318.png|509]]


![[Pasted image 20261127191346.png|568]]

<mark style="background:#fff88f">所以，所谓单精度，就是指仅支持FP32一种精度的浮点数进行计算</mark>



## 辅助处理单元 APU

APU 全称是 **Auxiliary Processing Unit（辅助处理单元）**。

在你现在学习的 CV32E40P 中，APU 实际上是一套 **CPU Core 与外部辅助运算单元之间的硬件接口**，允许 CPU 将某些运算任务交给外部运算模块执行，然后接收运算结果。

例如，<mark style="background:#fff88f">刚才学习的 FPU 就是通过 APU 接口接入 CV32E40P 的</mark>。

这里的「外部」指的是 CPU Core 的 RTL 模块之外，并不意味着必须是另一颗芯片

![[Pasted image 20261127192421.png|526]]

![[Pasted image 20261127192434.png|562]]

那么这个APU对外的接口有哪些呢：

![[Pasted image 20261127192511.png]]

## 睡眠单元
有一个相对独立的单元

Sleep Unit（睡眠单元）是 CV32E40P CPU Core 内部专门负责**控制时钟信号、让 CPU 暂停运行以及在需要时唤醒 CPU 的硬件模块**

它的主要目的是**降低 CPU 的功耗**。

![[Pasted image 20261127193229.png|466]]


正常运行时，Sleep Unit 允许时钟通过，CPU 可以正常取指、译码、执行和回写。
进入睡眠时，Sleep Unit 关闭内部时钟，CPU 的流水线和大部分时序电路不再推进。

**这里的 Sleep Unit 是真实的硬件电路，不是操作系统中的一个软件模块。**

<mark style="background:#fff88f">睡眠的工作原理</mark>
![[Pasted image 20261127193309.png|482]]


还有一个**WFI指令**

WFI 全称 **Wait For Interrupt（等待中断）**，是一条 RISC-V 指令

<mark style="background:#fff88f">假设 CPU 当前没有任何需要执行的任务，就可以执行这条指令，让硬件进入低功耗等待状态。</mark>

**举例来说，就是这样**

```txt
CPU 正常执行指令
        │
        ▼
IF：获取 WFI 指令
        │
        ▼
ID：识别 WFI 指令
        │
        ▼
CPU 内部控制逻辑
        │
        ├── 检查是否允许睡眠
        ├── 等待必要的硬件操作完成
        └── 确认没有需要立即处理的事件
        │
        ▼
Sleep Unit
        │
        ├── core_sleep_o = 1
        └── 关闭内部时钟
        │
        ▼
CPU 进入睡眠
```

即便hart进入睡眠，仅仅只是不执行指令了，还是**可以通过中断唤醒的**

如果 CPU 的全部硬件都停止工作，那自然就无法检测中断，也就永远不能唤醒了。
因此，**负责唤醒的硬件路径不能依赖已经关闭的 CPU 内部时钟才能工作。**

![[Pasted image 20261127194031.png|497]]


```txt
CPU 执行 WFI
    │
    ▼
内部时钟关闭
    │
    │ 此时外部定时器仍然运行
    │
    ▼
CLINT：mtime >= mtimecmp
    │
    ▼
定时器中断请求信号有效
    │
    ▼
Hart 唤醒逻辑检测到中断
    │
    ▼
Sleep Unit 恢复内部时钟
    │
    ▼
CPU 恢复运行
```
**整个唤醒过程不需要 CPU 在睡眠期间执行任何指令。**

<mark style="background:#fff88f">所以，中断唤醒仅仅只是借用中断触发的机制来退出睡眠，也就是睡眠状态下，中断机制变成了唤醒机制</mark>


## 硬件循环

**硬件循环（Hardware Loop，HWLoop）是指由 CPU 内部的专用硬件电路负责循环计数、循环结束判断以及 PC 跳转，而不需要软件在每次循环中执行计数、比较和分支指令**

它的主要目的是减少循环控制带来的指令执行开销。

你正在学习的 CV32E40P 就支持这种机制，属于 CORE-V 自定义指令集扩展，并不是所有 RISC-V CPU 都具有的功能。


![[Pasted image 20261127201021.png|413]]

![[Pasted image 20261127201113.png|486]]

![[Pasted image 20261127201131.png|657]]








































## CSR

这边就是最重要的

CSR（Control and Status Registers，控制与状态寄存器）是 CPU 内部的一组特殊寄存器，用于**控制 CPU 硬件的运行行为，以及记录 CPU 当前的硬件状态**

CV32E40P v1.2.1 **并没有实现 RISC-V 规范中的全部 CSR**，而是**根据自身硬件功能实现了所需要的一部分**。它主要支持 **M-mode** 和 Debug Mode，**不支持常规 Linux 所需要的 S-mode 特权环境**。

![[Pasted image 20261127194732.png|406]]

<mark style="background:#fff88f">GPR 和 FPR 主要用于保存运算数据，而 CSR 主要用于控制硬件及记录状态</mark>

那么这些如何访问呢？直接使用指令访问即可

```txt
add x5, x6, x7      # 使用 GPR
fadd.s f5, f6, f7   # 使用 FPR

csrr x5, mip        # 读取 CSR
csrw mie, x6        # 写入 CSR
```

![[Pasted image 20261127194922.png|467]]


```
csrr x5, mip
```

与：

```
csrr x5, 0x344
```

<mark style="background:#fff88f">表达的是同一个操作。</mark>


硬件执行路径大致如下：
```
CPU 取指
    │
    ▼
ID：指令译码
    │
    ├── 识别 CSR 访问指令
    ├── CSR 编号 = 0x344
    └── 目标 GPR = x5
    │
    ▼
CSR 访问硬件
    │
    ├── 检查访问权限
    └── 选择 mip 对应的状态
    │
    ▼
将读取结果写入 x5
```

整个过程中，不需要通过 LSU 向 DDR 或 MMIO 设备发送访存请求。


### CSR读写权限
**当然这些CSR也并非随便访问，需要有一定的权限才能访问**

![[Pasted image 20261127195106.png|303]]


#### **CPU 身份与架构信息 CSR**
![[Pasted image 20261127195426.png|561]]


![[Pasted image 20261127195643.png|438]]


这就是为什么 OpenSBI 等底层固件可以通过读取 `misa`，获知处理器支持哪些架构功能


#### **CPU 状态与中断控制 CSR**

![[Pasted image 20261127195948.png|419]]


![[Pasted image 20261127200025.png|411]]

**对于 CV32E40P，mip 的有效中断 Pending 字段是只读的。**

软件可以读取这些字段，但不能直接通过写入 `mip` 来制造对应的硬件中断。

它们反映的是 CPU 外部输入的中断请求状态。


#### **Trap 处理相关 CSR**

![[Pasted image 20261127200151.png|426]]


#### **FPU 控制与状态寄存器**
![[Pasted image 20261127200434.png|456]]

#### **性能计数器 CSR**
![[Pasted image 20261127200657.png|531]]


#### **硬件循环 CSR**
![[Pasted image 20261127200823.png|497]]




## 异常，中断

这边就是我们之前理解的，当中断发生时，先把当前PC，保存到mepc这个CSR中，然后跳转到mtvec的IVT的位置。
当中断程序中执行到MRET后，再返回。
![[Pasted image 20261129181456.png|639]]

下面看一下一个硬件hart的中断接口物理电路的构成：
![[Pasted image 20261129181621.png]]

可以看到，输入就是不同类型的中断输入。输出是hart对CLINT/PLIC的响应

**另外还可以通过代码实现嵌套中断**， 可以看到，我们编写芯片的底层代码的时候，是直接通过读写CSR来实现的控制hart的硬件行为的。所以，<mark style="background:#fff88f">心里一定要有hart执行指令的概念，我们所有对芯片的操作，都是通过指令来执行的</mark>。

![[Pasted image 20261129181722.png]]



## 调试

**CPU 调试（Debug）是指：在程序运行过程中，开发人员能够主动控制 CPU 的执行状态，并观察、读取或修改 CPU 内部的运行状态，从而定位程序错误**

CV32E40P 已经提供了一套硬件调试机制。它不仅能让 CPU 暂停运行，还能让外部调试器读取 GPR、CSR、PC 等内部状态，甚至修改寄存器、设置断点、单步执行

这里最重要的是区分：

- **普通程序运行**：CPU 自己按照指令流执行。
- **异常与中断**：CPU 因为程序异常或外部事件进入 Trap。
- **Debug 调试**：外部调试器可以主动控制 CPU，或者通过断点、触发器让 CPU 进入 Debug Mode。

```txt
CPU 正在执行程序
       │
       ▼
外部调试器发送 Halt 请求
       │
       ▼
CPU 暂停正常执行
       │
       ▼
进入 Debug Mode
       │
       ▼
调试器读取：
       ├── PC
       ├── GPR
       ├── CSR
       └── 内存
       │
       ▼
开发人员分析程序状态
```

这就是硬件调试的基本目的。


当然，这是需要一系列的硬件的支持的
![[Pasted image 20261129182147.png|528]]


![[Pasted image 20261129182201.png|458]]


CV32E40P 文档明确列出了三种进入 Debug Mode 的触发条件：

1. 外部调试请求 `debug_req_i`。
2. 硬件 Trigger 匹配事件。
3. 执行 `EBREAK` 指令，并且满足 `DCSR.EBREAKM == 1`。






## RISCV-中断架构，AIA架构

1. **中断架构：一个外设产生中断后，信号如何经过中断控制器，最终到达某个 Hart？**

你之前学习过 CLINT、PLIC、ACLINT、APLIC、IMSIC，但还没有把它们放在同一张硬件连接图中理解

我们先来区分一下，非AIA架构，和AIA架构

### 非AIA架构

这里就是比较经典的简单中断架构了
![[Pasted image 20261129190536.png]]



当然这里的CLINT，也可以换成更全面的ACLINT
![[Pasted image 20261201142659.png|449]]

所以从功能上可以这样理解：

```
传统 CLINT
│
├── MSWI 功能
└── MTIMER 功能


ACLINT 规范
│
├── MSWI 独立设备
├── MTIMER 独立设备
└── SSWI 独立设备（新增）
```








### AIA架构

AIA 全称 Advanced Interrupt Architecture，是 RISC-V 的<mark style="background:#fff88f">高级中断架构</mark>。


它并不是完全推翻原来的中断架构，而是在原来的特权架构基础上，增加了更加灵活的中断处理机制。
其中最重要的两个硬件组件：

- APLIC：Advanced Platform-Level Interrupt Controller。
- IMSIC：Incoming Message-Signaled Interrupt Controller。

AIA 的目标之一，就是更好地支持 MSI（Message-Signaled Interrupt）。


#### 总线设备

这里要先学会什么是总线设备

**外设能否主动发起总线写事务，取决于它是否具有 Bus Master（总线主设备）接口，而不是是否具有 IOMMU**

> iommu，是**负责地址转换的工具**，不是让一个硬件有访问的能力的工具

![[Pasted image 20261130151015.png|497]]

![[Pasted image 20261130151044.png|283]]

- CPU 通过 Slave 接口配置 APLIC 的内部寄存器。
- APLIC 通过 Master 接口主动发起 MSI 写事务。

**整个过程不需要 CPU 执行任何指令**。


<mark style="background:#fff88f">那么，这个设备的主设备接口，也就意味着这个设备可以发起总线事务访问</mark>

但是注意，**具有 Master Interface，只代表这个设备具备主动发起总线访问事务的硬件能力，并不代表它可以任意访问整个系统物理地址空间。**具体取决于设备自身的硬件设计、Interconnect 的路由规则和访问权限控制机制。


下面分四个层次来理解为什么不是随意访问
![[Pasted image 20261130154426.png|555]]


![[Pasted image 20261130154441.png]]

![[Pasted image 20261130154450.png]]

![[Pasted image 20261130154459.png]]![[Pasted image 20261130154507.png]]

![[Pasted image 20261130154515.png]]

![[Pasted image 20261130154534.png]]

```txt
┌──────────────────────────────┐
│             DMA              │
│                              │
│ Master Interface             │
│ 32 bit 地址输出               │
└──────────────┬───────────────┘
               │
               │ IOVA
               ▼
┌──────────────────────────────┐
│            IOMMU             │
│                              │
│  IOTLB                       │
│  Page Table Walker           │
│  地址转换逻辑                 │
│  权限检查逻辑                 │
└──────────────┬───────────────┘
               │
               │ PA
               ▼
┌──────────────────────────────┐
│       Bus Interconnect       │
└──────────────┬───────────────┘
               │
               ▼
              DDR
```
![[Pasted image 20261130154551.png]]




![[Pasted image 20261130154657.png]]













---

#### 总线

首先，要对总线有一定的了解，所谓总线，**包括以下几个部分**：
![[Pasted image 20261130152252.png|369]]

**物理线路 + 芯片内部的总线通信协议+芯片的总线接口电路 + 用于多个硬件互联的仲裁电路 + 不同总线协议转换的电路**


**实际 SoC 内部芯片互联，通常是很复杂的**
![[Pasted image 20261130152407.png|213]]

<mark style="background:#fff88f">先来看一下最简单的总线连接</mark>
![[Pasted image 20261130152423.png|286]]


<mark style="background:#fff88f">一旦系统里不止 CPU 能发起访问</mark>，就复杂了。

比如：

- CPU0 想访问 DDR
- CPU1 想访问 UART
- DMA 想搬运数据到 DDR
- PCIe 控制器也可能发请求

这时 SoC 内部更像这样：
```txt
Masters
┌────────┐
│ CPU 0  │
└───┬────┘
    │
┌───▼────┐
│ CPU 1  │
└───┬────┘
    │
┌───▼────┐
│  DMA   │
└───┬────┘
    │
┌───▼────┐
│ PCIe   │
└───┬────┘
    │
    └──────────────┐
                   ▼
        ┌───────────────────────┐
        │   Bus Interconnect    │
        │                       │
        │  - Arbitration        │
        │  - Address Decode     │
        │  - Routing            │
        │  - Buffering          │
        │  - Protocol Convert   │
        └───────┬───────┬───────┘
                │       │
       ┌────────┘       └───────────────┐
       ▼                                ▼
┌──────────────┐                 ┌──────────────┐
│ DDR Ctrl     │                 │ AXI->APB Brg │
└──────────────┘                 └──────┬───────┘
                                        │
                             ┌──────────┼──────────┐
                             ▼          ▼          ▼
                          ┌─────┐    ┌─────┐    ┌─────┐
                          │UART │    │GPIO │    │PLIC │
                          └─────┘    └─────┘    └─────┘
```


![[Pasted image 20261130152620.png|549]]


![[Pasted image 20261130152630.png|533]]

![[Pasted image 20261130152722.png|227]]![[Pasted image 20261130152739.png|297]]

![[Pasted image 20261130152752.png|332]]![[Pasted image 20261130152805.png|220]]


下面这个图更接近真实 SoC 的组织方式：

```txt
                    ┌────────────────────────────┐
                    │        CPU Cluster         │
                    │  ┌──────┐  ┌──────┐        │
                    │  │CPU0  │  │CPU1  │        │
                    │  └──┬───┘  └──┬───┘        │
                    └─────┼─────────┼────────────┘
                          │         │
                          └────┬────┘
                               ▼
                    ┌────────────────────────────┐
                    │   High-Speed AXI Fabric    │
                    │                            │
                    │  Arbiter / Router / QoS    │
                    └───┬─────────┬─────────┬────┘
                        │         │         │
                        │         │         │
                        ▼         ▼         ▼
                 ┌──────────┐ ┌──────────┐ ┌────────────┐
                 │ DDR Ctrl │ │ PCIe RC  │ │ DMA Engine │
                 └──────────┘ └────┬─────┘ └─────┬──────┘
                                   │             │
                                   │             │
                                   ▼             │
                          ┌────────────────┐     │
                          │ MSI / IOMMU    │◄────┘
                          └────────────────┘
                                   │
                                   ▼
                             ┌──────────┐
                             │ IMSIC    │
                             └──────────┘

                        ┌───────────────────┐
                        │ AXI-to-APB Bridge │
                        └───────┬───────────┘
                                │
                      ┌─────────┼──────────┬──────────┐
                      ▼         ▼          ▼          ▼
                   ┌─────┐   ┌─────┐    ┌─────┐    ┌──────┐
                   │UART │   │SPI  │    │GPIO │    │APLIC │
                   └─────┘   └─────┘    └─────┘    └──────┘
```

这个图里你可以看到：

- **CPU cluster** 通过高速 AXI Fabric 连很多高带宽模块
- **DDR / PCIe / DMA** 都在高速主干上
- **UART / SPI / GPIO / APLIC** 这些低速外设挂在 APB 侧
- **IMSIC** 也是一个被访问的目标设备
- **APLIC / PCIe** 都可能通过消息或 MSI 与 IMSIC 发生联系


如果 SoC 很大，比如手机 SoC、服务器 SoC，就不能简单靠一个共享总线了。

会演化成 **NoC（Network on Chip，片上网络）**。

它更像片上“路由网络”。

```
         ┌──────┐      ┌──────┐      ┌──────┐
         │ CPU0 │──────│ R0   │──────│ DDR0 │
         └──────┘      └──┬───┘      └──────┘
                           │
         ┌──────┐      ┌───▼───┐      ┌──────┐
         │ CPU1 │──────│ R1    │──────│ DDR1 │
         └──────┘      └───┬───┘      └──────┘
                           │
         ┌──────┐      ┌───▼───┐      ┌──────┐
         │ GPU  │──────│ R2    │──────│ PCIe │
         └──────┘      └───────┘      └──────┘
```

这里的 `R0 / R1 / R2` 可以理解成片上的路由节点。

特点：

- 可扩展性更好
- 多个请求可并行走不同路径
- 更适合大规模复杂 SoC

所以你后面如果继续学到更复杂 SoC，会看到：

- Bus
- Crossbar
- Fabric
- NoC

这些词本质都和“片内互联”有关，只是复杂度越来越高。

---
<mark style="background:#fff88f">关于设备物理地址的问题</mark>

在典型的 SoC 中，物理地址空间的分配主要由 SoC 设计者决定，并通过 **Bus Interconnect 内部的地址译码电路（Address Decoder）** 实现。

通常，从设备不需要知道自己在整个 SoC 物理地址空间中的基地址，只需要知道自己的内部寄存器偏移。


假设我们设计一个 RISC-V SoC，规定如下物理地址空间：

|设备|起始物理地址|结束物理地址|
|---|---|---|
|CLINT|`0x02000000`|`0x0200FFFF`|
|PLIC|`0x0C000000`|`0x0FFFFFFF`|
|UART|`0x10000000`|`0x10000FFF`|
|SPI|`0x10001000`|`0x10001FFF`|
|IMSIC|`0x28000000`|`0x28000FFF`|
|DDR|`0x80000000`|`0xBFFFFFFF`|

这些地址是 SoC 设计者在设计硬件时分配的，具体的映射关系由 Interconnect 中的地址译码逻辑实现。

```
                    CPU / DMA
                        │
                        │ ADDR / DATA / CTRL
                        ▼
┌─────────────────────────────────────────────┐
│             Bus Interconnect                │
│                                             │
│   Address Decoder（地址译码电路）             │
│                                             │
│   0x02000000 ~ 0x0200FFFF  → Port 0          │
│   0x0C000000 ~ 0x0FFFFFFF  → Port 1          │
│   0x10000000 ~ 0x10000FFF  → Port 2          │
│   0x10001000 ~ 0x10001FFF  → Port 3          │
│   0x28000000 ~ 0x28000FFF  → Port 4          │
│   0x80000000 ~ 0xBFFFFFFF  → Port 5          │
│                                             │
└───┬──────┬──────┬──────┬──────┬──────┬─────┘
    │      │      │      │      │      │
  Port0  Port1  Port2  Port3  Port4  Port5
    │      │      │      │      │      │
  CLINT   PLIC   UART   SPI   IMSIC   DDR
```

因此，假设将 UART 接到 Port 2，那么 UART 就会被映射到 `0x10000000` 这个物理地址区间。

不过，并不是 Port 2 天生就代表这个地址，而是地址译码电路规定了这个映射关系。

<mark style="background:#fff88f">所以，从设备一般不知道自己所处的物理地址</mark>


所以，从理解的角度上，总线设备和总线，应该理解成星状连接
![[Pasted image 20261130153328.png|489]]





#### AIA架构硬件连接

既然已经搞懂了总线，总线设备的概念，那么下面我们来看看中断硬件的总线连接情况吧



你现在需要区分三个不同层次的东西：

- **Hart 的中断输入接口**：硬件信号线，用于通知 Hart 某一类中断发生了。
- **Interrupt Cause（中断原因编号）**：Hart 用于区分不同类型中断的架构级编号（**M-mode/S-mode中断**）。

- **Interrupt ID（中断身份编号）**：PLIC、IMSIC 等中断控制器用于进一步区分**具体中断（哪个设备**）的编号。


##### IMSIC
这个就是一个总线设备
**每个 Hart 的 IMSIC 都具有 MMIO 接口，占用系统物理地址空间**

但是 IMSIC 比较特殊，它同时具有两种软件访问接口：

- MMIO 接口：用于接收其他硬件发送的 MSI 写事务。（<mark style="background:#fff88f">从设备</mark>）
- CSR 接口：用于所属 Hart 查询、配置和处理 Interrupt File 中的中断状态。（<mark style="background:#fff88f">从设备</mark>）这个**是核心能力**

![[Pasted image 20261130160459.png|418]]

例如，假设一个双核 RISC-V SoC 的物理地址空间如下：
```txt
系统物理地址空间（示例）

0x80000000  ┌────────────────────┐
            │        DDR         │
            │                    │
            └────────────────────┘

0x28001000  ┌────────────────────┐
            │ Hart 1 M-mode      │
0x28001FFF  │ IMSIC MMIO Page    │
            └────────────────────┘

0x28000000  ┌────────────────────┐
            │ Hart 0 M-mode      │
0x28000FFF  │ IMSIC MMIO Page    │
            └────────────────────┘
```
每个 **Interrupt File 有一个 4 KiB 的 MSI 接收地址页**。

假设**某个外设发起如下总线写事务**：

```
// 示意：向 Hart 1 的 M-mode IMSIC 发送 ID 35
*(volatile uint32_t *)0x28001000 = 35;
```

这里不是把整数 35 存储到 DDR 中，而是由总线进行地址译码，将写事务发送给 Hart 1 的 IMSIC。

IMSIC 内部的硬件逻辑识别到这个写事务后：

```
Hart 1 IMSIC

EIP[35] = 1
```

也就是**将 Interrupt ID 35 对应的 Pending Bit 置位**。

注意，上面的地址是为了说明硬件机制而假设的地址，不代表你的 quard_star 板卡实际配置。

官方 AIA 规范也明确规定，每个 IMSIC 在系统物理地址空间中具有独立的 MSI 接收地址。


##### hart intc接口
这里的irq_i[31:0], 每一条线路，就是一个中断cause
![[Pasted image 20261130160655.png|557]]


可以看到，我们的CLINT的内部中断：
- M-mode定时器中断
	- 中断cause = 7
- M-mode软件中断
	- 中断cause = 3
![[Pasted image 20261130160801.png|288]]



那下面看一下CLINT， PLIC是如何接到intc上去的
![[Pasted image 20261130160833.png|350]]


从硬件角度来看：

- CLINT 的软件中断输出连接 Hart 的 M-mode 软件中断输入。
- CLINT 的定时器中断输出连接 Hart 的 M-mode 定时器中断输入。
- PLIC 的 M-mode 外部中断输出连接 Hart 的 M-mode 外部中断输入。
- PLIC 的 S-mode 外部中断输出连接 Hart 的 S-mode 外部中断输入。

所以你在设备树里面看到：

```
interrupts-extended = <&cpu0_intc 3>,
                      <&cpu0_intc 7>;
```

描述的就是 CLINT 和 Hart 本地中断接口之间的连接关系。

而 PLIC：

```
interrupts-extended = <&cpu0_intc 11>,
                      <&cpu0_intc 9>;
```

描述的是 PLIC 与 Hart 外部中断接口之间的连接关系。

**这里的 3、7、9、11，就是 Hart 视角下的中断 Cause 编号。**

另外，设备树中的 `cpu-intc` 并不意味着 Hart 内部一定存在一个独立封装的中断控制器模块，它代表的是 Hart 的本地中断控制逻辑。



##### IMSIC 接入intc

**从架构层面来说，IMSIC 和 PLIC 最终使用的是同一类 Hart 外部中断接口**


![[Pasted image 20261130160931.png|447]]


![[Pasted image 20261130160938.png|455]]



IMSIC 的每一个 M-mode、S-mode Interrupt File 分别提供一个外部中断信号：

|IMSIC 输出|Hart 中断 Cause|Hart CSR|
|---|---|---|
|M-mode Interrupt File|11|`mip.MEIP`|
|S-mode Interrupt File|9|`mip.SEIP`|

AIA 官方规范明确规定了这种对应关系。

所以，AIA 改变的主要是**外部中断的收集、传输、管理和识别方式**，而不是取消 Hart 原本的外部中断入口。



##### IMSIC的中断ID

这个是单纯用来管理不同中断源的
![[Pasted image 20261130161036.png|576]]


假设这个 IMSIC 的 S-mode Interrupt File 支持 63 个有效中断 ID。

那么你可以把它内部的硬件寄存器理解成：

```
Hart 0 IMSIC
┌───────────────────────────────────┐
│ S-mode Interrupt File             │
│                                   │
│ EIP 寄存器组（Pending）           │
│ ┌───────────────────────────────┐ │
│ │ bit 10 = 0  UART              │ │
│ │ bit 20 = 1  SPI               │ │
│ │ bit 30 = 0  GPIO              │ │
│ │ bit 40 = 1  PCIe 网卡         │ │
│ └───────────────────────────────┘ │
│                                   │
│ EIE 寄存器组（Enable）            │
│ ┌───────────────────────────────┐ │
│ │ bit 10 = 1                    │ │
│ │ bit 20 = 1                    │ │
│ │ bit 30 = 1                    │ │
│ │ bit 40 = 1                    │ │
│ └───────────────────────────────┘ │
│                                   │
│ eidelivery  = 1                   │
│ eithreshold = 0                   │
│                                   │
│ 硬件中断仲裁逻辑                  │
│ 当前最高优先级 ID = 20            │
│                                   │
└────────────────┬──────────────────┘
                 │
                 │ SEIP = 1
                 │ 一根逻辑信号线
                 ▼
┌───────────────────────────────────┐
│ Hart 0                            │
│                                   │
│ mip[9] = 1                        │
│                                   │
│ 本地中断仲裁逻辑                  │
│ Trap 处理逻辑                     │
└───────────────────────────────────┘
```

这里 ID 20 和 ID 40 都处于 Pending 且 Enabled 的状态。

IMSIC 规定较小的 Interrupt ID 具有更高的优先级，因此当前最高优先级的中断为 ID 20。

docs.riscv.org

**但是 IMSIC 并不会把 ID 20 通过 20 号中断线发送给 Hart**。

**它只是将 S-mode 外部中断信号拉高**。

<mark style="background:#fff88f">Hart 此时只知道：有 S-mode 外部中断需要处理</mark>。


假设当前满足进入 S-mode 中断的条件，Hart 进入 Trap Handler。

硬件设置：

```
scause.Interrupt = 1
scause.ExceptionCode = 9
```

对于 RV64，整个 `scause` 的值就是：

```
scause = 0x8000000000000009
```

但是此时 Linux 只知道这是 S-mode 外部中断，还不知道是 SPI 还是 PCIe 网卡。

这时就需要读取 AIA 新增的 CSR：

```
csrr a0, stopei
```

`stopei` 的全称是 Supervisor Top External Interrupt CSR。

```
stopei
┌─────────────┬───────────┬───────────┬─────────────┐
│    WPRI     │ Interrupt │   WPRI    │ Interrupt   │
│             │ Identity  │           │ Priority    │
├─────────────┼───────────┼───────────┼─────────────┤
│   XLEN-1:27 │   26:16   │   15:11   │    10:0     │
└─────────────┴───────────┴───────────┴─────────────┘
```

CPU 就可以通过这个 CSR 得到当前最高优先级的 Interrupt ID。

实际处理中，可以通过一条 CSR 指令同时读取并认领中断：

```
csrrw a0, stopei, x0
srli  a0, a0, 16
```

此时：

```
a0 = 20
```

Linux 根据事先建立的 IRQ 映射关系，就可以找到 SPI 对应的中断处理函数。


![[Pasted image 20261130161222.png|437]]








## NUMA架构
2. **NUMA 架构：多个 Socket 为什么要划分内存？多个 CPU 不能直接共享同一块 DDR 吗？**


**NUMA 并不意味着每个 CPU 必须拥有一块完全独立的 DDR，而是指系统中不同 CPU/NUMA Node 访问不同内存区域的代价不一样。**

仅仅只是访问代价不一样

NUMA 全称：

<mark style="background:#fff88f">Non-Uniform Memory Access，非一致性内存访问</mark>。

这里的 Non-Uniform 指的是访问延迟和带宽不均匀，不是内存数据不一致。

### UMA，统一内存访问
假设一个计算机有两个 CPU Core，它们连接到同一个内存控制器，访问同一组 DDR

```txt
           CPU Core 0
                │
                │
           CPU Core 1
                │
                │
                ▼
        ┌───────────────┐
        │ Memory Bus    │
        └───────┬───────┘
                │
                ▼
        ┌───────────────┐
        │ Memory        │
        │ Controller    │
        └───────┬───────┘
                │
          ┌─────┴─────┐
          │           │
        DDR 0       DDR 1
```


在这种架构下，所有 CPU 对内存的访问通常具有比较统一的延迟特征。

这种结构叫 UMA（Uniform Memory Access）。

注意，**UMA 并不要求所有访问在物理上完全相同，只是内存访问的拓扑和延迟特征相对统一**。


### **NUMA：每个 Socket 有本地内存**

现在假设服务器有两个 Socket。

每个 Socket 都有自己的内存控制器和本地 DDR。

```txt
                 Socket 0
              ┌──────────────┐
              │ CPU Cores    │
              │              │
              │ Memory       │
              │ Controller 0│
              └──────┬───────┘
                     │
                     ▼
                  DDR 0
                     │
                     │
              ┌──────┴───────┐
              │              │
              │ 互连网络      │
              │              │
              └──────┬───────┘
                     │
                     │
                  DDR 1
                     ▲
                     │
              ┌──────┴───────┐
              │ Memory       │
              │ Controller 1│
              │              │
              │ CPU Cores    │
              └──────────────┘
                 Socket 1
```


在这个结构中：

- Socket 0 访问 DDR 0：本地访问。
- Socket 0 访问 DDR 1：远端访问。
- Socket 1 访问 DDR 1：本地访问。
- Socket 1 访问 DDR 0：远端访问。

远端访问需要经过 Socket 之间的互连网络，通常延迟更高。

所以称为 Non-Uniform Memory Access。


### NUMA架构存在的必要性
![[Pasted image 20261130162731.png]]


原因就是访问存储器的带宽问题，hart一多，就会拥堵



### QEMU的NUMA实现

![[Pasted image 20261130162842.png|493]]

![[Pasted image 20261130162852.png|535]]





![[Pasted image 20261130162910.png|356]]![[Pasted image 20261130162927.png|281]]

![[Pasted image 20261130162956.png]]





# RISCV的不同启动方式
首先，我们有多级引导程序

![[Pasted image 20261201093020.png|508]]![[Pasted image 20261201093029.png|515]]


![[Pasted image 20261201093120.png]]


## 刚上电的硬件细节
![[Pasted image 20261201093624.png|517]]

所以能直接用的是
- hart
- MaskROM
- SRAM

**Flash，需要初始化SPI控制器才能使用**
**DDR，需要初始化DDR设备才能使用**

![[Pasted image 20261201095016.png|348]]

### ** 真实 RISC-V SoC 的启动过程**

下面假设我们自己设计一块 RISC-V SoC，采用以下物理地址布局。

|硬件|物理地址|容量|
|---|---|---|
|Mask ROM|`0x00000000`|64 KiB|
|SRAM|`0x10000000`|256 KiB|
|SPI Controller|`0x20000000`|4 KiB 寄存器空间|
|DDR Controller|`0x30000000`|4 KiB 寄存器空间|
|DDR|`0x80000000`|1 GiB|

这些是为了讲解而假设的地址，不对应某款具体芯片。

#### **阶段一：Hart 上电，执行 Mask ROM**

```
SoC 物理地址空间

0x00000000 ┌──────────────────────────────┐
           │ Mask ROM                     │
           │                              │
           │ BootROM .text                │ ◄── PC
           │ BootROM .rodata              │
           │                              │
0x00010000 └──────────────────────────────┘

0x10000000 ┌──────────────────────────────┐
           │ SRAM                         │
           │                              │
           │ 尚未加载程序                 │
           │                              │
0x10040000 └──────────────────────────────┘

0x80000000 ┌──────────────────────────────┐
           │ DDR                          │
           │                              │
           │ 尚未完成初始化               │
           │ 无法正常访问                 │
           │                              │
0xC0000000 └──────────────────────────────┘
```

与此同时，外部 Flash 中已经烧录好了固件：

```
外部 SPI NOR Flash
（这里是 Flash 芯片内部偏移，不是 CPU 物理地址）

0x00000000 ┌──────────────────────────────┐
           │ U-Boot SPL                   │
0x00040000 ├──────────────────────────────┤
           │ OpenSBI                      │
0x00080000 ├──────────────────────────────┤
           │ U-Boot Proper                │
0x00400000 ├──────────────────────────────┤
           │ Linux Kernel                 │
           │                              │
0x01400000 ├──────────────────────────────┤
           │ DTB                          │
           └──────────────────────────────┘
```

Mask ROM 中的启动代码通常负责最基本的时钟、启动介质以及片上资源初始化，然后从外部存储器读取下一阶段启动程序。

#### **阶段二：Mask ROM 将 SPL(flash里面) 加载到 SRAM**

> 注意： **Hart 上电后，就是直接从 Mask ROM 中取指令并执行的**

> **Hart 执行 Mask ROM 中的 BootROM 程序，由这个程序控制 SPI Controller，将外部 Flash 中的 SPL 镜像读取出来，再写入 SRAM**
![[Pasted image 20261201094420.png|293]]

SPL 全称 Secondary Program Loader，是一个体积很小的早期 Bootloader。

此时 DDR 还不能使用，但是片上 SRAM 可以作为临时运行空间。

```
Mask ROM 中的代码正在执行
            │
            │ 配置 SPI Controller
            ▼
       外部 SPI Flash
            │
            │ 读取 SPL 镜像
            ▼
       片上 SRAM
```

执行完毕后，物理地址空间变成：

```
0x00000000 ┌──────────────────────────────┐
           │ Mask ROM                     │
           │ BootROM                      │
0x00010000 └──────────────────────────────┘

0x10000000 ┌──────────────────────────────┐
           │ SRAM                         │
           │                              │
           │ SPL .text                    │ ◄── PC 跳转到这里
           │ SPL .rodata                  │
           │ SPL .data                    │
           │ SPL .bss                     │
           │ SPL Stack                    │
           │                              │
0x10040000 └──────────────────────────────┘

0x80000000 ┌──────────────────────────────┐
           │ DDR 尚未初始化               │
0xC0000000 └──────────────────────────────┘
```

此时 Hart 开始从 SRAM 取指执行，而不是从外部 Flash 逐条读取 SPL 的指令。、

**简单展示一下SPI读取flash到SRAM的过程**
![[Pasted image 20261201094904.png|445]]

![[Pasted image 20261201094852.png|383]]

#### **阶段三：SPL 初始化 DDR 控制器**

SPL 执行过程中，通过 MMIO 访问 DDR Controller 的寄存器。

```
Hart
  │
  │ 执行 SRAM 中的 SPL 指令
  │
  ├── 配置 DDR Controller
  ├── 配置 DDR PHY
  ├── 设置时序参数
  └── 执行 DDR Training
                │
                ▼
          DDR 可以正常使用
```

完成之后：

```
0x10000000 ┌──────────────────────────────┐
           │ SRAM                         │
           │ SPL                          │ ◄── PC
           │ SPL Stack                    │
0x10040000 └──────────────────────────────┘

0x80000000 ┌──────────────────────────────┐
           │ DDR                          │
           │                              │
           │ 已经完成初始化               │
           │ 可以正常读写和取指           │
           │                              │
0xC0000000 └──────────────────────────────┘
```

#### **阶段四：SPL 将 OpenSBI 和 U-Boot 加载到 DDR**

现在 DDR 已经可以使用，SPL 就可以通过 Flash、SD 或 eMMC 控制器读取固件镜像，并将它们复制到 DDR。

```
外部 Flash                    DDR

┌──────────────┐         ┌─────────────────┐
│ OpenSBI      │ ──────> │ OpenSBI         │ 0x80000000
├──────────────┤         ├─────────────────┤
│ U-Boot       │ ──────> │ U-Boot          │ 0x80200000
└──────────────┘         └─────────────────┘
```

SPL 加载完成后，物理地址空间变成：

```
0x10000000 ┌──────────────────────────────┐
           │ SRAM                         │
           │ SPL                          │
0x10040000 └──────────────────────────────┘

0x80000000 ┌──────────────────────────────┐
           │ OpenSBI .text                │ ◄── PC 跳转到这里
           │ OpenSBI .rodata              │
           │ OpenSBI .data                │
           │ OpenSBI 运行时保留区域       │
0x80200000 ├──────────────────────────────┤
           │ U-Boot                       │
           │                              │
           │ ...                          │
0xC0000000 └──────────────────────────────┘
```

现在 Hart 就可以正常从 DDR 中取指执行 OpenSBI。

<mark style="background:#fff88f">这也是 RISC-V 平台常见的多阶段启动方案</mark>。

RISC-V International+1

#### **阶段五：OpenSBI 进入 U-Boot，U-Boot 加载 Linux**

OpenSBI 完成 M-mode 初始化之后，通过 `mret` 进入 S-mode 的 U-Boot。

U-Boot 再通过存储控制器读取 Linux Kernel、DTB 等文件，将它们加载到 DDR。

最终 DDR 可能形成这样的布局：

```
DDR 物理地址空间（示例）

0x80000000 ┌──────────────────────────────┐
           │ OpenSBI 固件                 │
           │                              │
           │ M-mode Runtime               │
           │ 保留，不被 Linux 覆盖        │
0x80200000 ├──────────────────────────────┤
           │ U-Boot 初始加载区域          │
           │                              │
0x80400000 ├──────────────────────────────┤
           │ Linux Kernel                 │ ◄── 最终 PC 进入
           │ .text                        │
           │ .rodata                      │
           │ .data                        │
           │ .bss                         │
           │ ...                          │
0x82400000 ├──────────────────────────────┤
           │                              │
           │ Linux 可使用的内存区域       │
           │                              │
0xBE000000 ├──────────────────────────────┤
           │ DTB                          │
           ├──────────────────────────────┤
           │ U-Boot 重定位区域等          │
0xC0000000 └──────────────────────────────┘
```

OpenSBI 与普通 Bootloader 还有一个区别：Linux 启动后，OpenSBI 通常仍然驻留在内存中，继续提供 M-mode 的 SBI 运行时服务。


> 注意，**我们这里讲的是真实硬件SOC的启动流程，而我们的这里的virt的QEMU虚拟板卡，他的memmap中，是没有SRAM的，因为我们这里的QEMU主要是模拟虚拟环境，不是硬件模拟，所以都是默认可以直接用的**


![[Pasted image 20261201095821.png|605]]


![[Pasted image 20261201100020.png|476]]

![[Pasted image 20261201104656.png]]













# 向qemu源码中添加我们的板卡（机器），重新编译




## 我们目标quard-star板卡资源
![[Pasted image 20261121143028.png]]



- 8核 ： riscv-64架构
- mmu : sv39 
- plic: 平台级中断控制器
- clint: 内部中断控制器
- mask-rom：32KB， <mark style="background:#fff88f">内部ROM</mark>
- PFLASH： 32MB，<mark style="background:#fff88f">内部ROM</mark>
- DDR : 1GB : <mark style="background:#fff88f">外部RAM</mark>
- NANO Flash : 256MB : <mark style="background:#fff88f">外部ROM</mark>
- soc内部外设资源：
	- CAN
	- DMA
	- TIMER
	- ETH
	- USB
	- SPI
	- I2C
	- ADC
	- GPIO
	- SDMMC
	- UART
	- RTC
	- WATCHDOG



## MaskROM的内存模型

看一下MaskROM的内存模型
```txt
MROM

0x00001000 ┌──────────────────────────┐ ◄── t0
           │ reset_vec[0]             │
           │ reset_vec[1]             │
           │ reset_vec[2]             │
           │ reset_vec[3]             │
           │ reset_vec[4]             │
           │ reset_vec[5]             │
           │ start_addr               │
           │ fdt_load_addr            │
           │                          │
           │ 共40字节                 │
0x00001028 ├──────────────────────────┤ ◄── a2
           │ fw_dynamic_info64        │
           │                          │
           │ OpenSBI启动参数实例      │
0x00001058 └──────────────────────────┘
```

> 因为MaskROM, pFlash，DDR，SRAM都是XIP，可以原地执行代码的。


所以bootROM的指令内容如下：
![[Pasted image 20261201134148.png]]

![[Pasted image 20261201134215.png|570]]


![[Pasted image 20261201134506.png|583]]



那多hart如何进入启动呢？不是一起并发执行的
```txt
Hart 0      Hart 1      Hart 2      Hart 3
   │           │           │           │
   ▼           ▼           ▼           ▼
┌─────────────────────────────────────────┐
│           MROM BootROM                  │
│                                         │
│   获取Hart ID、DTB地址、固件信息地址       │
└─────────────────────────────────────────┘
   │           │           │           │
   ▼           ▼           ▼           ▼
┌─────────────────────────────────────────┐
│               OpenSBI                   │
│                                         │
│            启动协调机制                  │
└─────────────────────────────────────────┘
   │           │           │           │
   ▼           ▼           ▼           ▼
Cold Boot     等待         等待         等待
  Hart
   │           │           │           │
全局初始化      │           │           │
   │           │           │           │
   ├───────────┴───────────┴───────────┘
   │
   ▼
启动Linux
   │
   ▼
Linux通过SBI HSM等机制启动其他Hart
```

你之前看到的：

```
struct fw_dynamic_info64 {
    int64_t magic;
    int64_t version;
    int64_t next_addr;
    int64_t next_mode;
    int64_t options;
    int64_t boot_hart;
};
```

其中的 `boot_hart` 就可以用于指定首选启动 Hart，特别是协调 FW_DYNAMIC 固件的早期重定位过程。

OpenSBI 内部还需要处理全局初始化、各 Hart 独立的运行环境初始化等工作


## 每个hart的寄存器别名
前面我们知道hart的GPR，有32个整数寄存器，但是为什么上面又有ax，又有tx，实际上，硬件叫xx，a,t都是别名

![[Pasted image 20261201134916.png]]

- tx
	- 临时数据
- ax
	- 传递参数
- sx
	- 保存数据
- 特殊用途
	- ra
		- 返回地址
	- sp
		- 栈指针
	- gp
		- 全局指针
	- tp
		- 线程指针


![[Pasted image 20261201135145.png|587]]

需要特别注意：**这些用途主要是软件 ABI 约定，而不是硬件对寄存器用途的强制限制**


注意，PC指针既不属于GPR，也不属于CSR
```txt
RISC-V Hart（RV64）
┌───────────────────────────────────────┐
│ GPR：整数通用寄存器组                 │
│                                       │
│ x0  (zero)     64 bit                 │
│ x1  (ra)       64 bit                 │
│ x2  (sp)       64 bit                 │
│ ...                                   │
│ x5  (t0)       64 bit                 │
│ ...                                   │
│ x10 (a0)       64 bit                 │
│ x11 (a1)       64 bit                 │
│ x12 (a2)       64 bit                 │
│ ...                                   │
│ x31 (t6)       64 bit                 │
├───────────────────────────────────────┤
│ PC：独立的程序计数器                  │
│                                       │
│ pc             64 bit                 │
├───────────────────────────────────────┤
│ CSR：控制状态寄存器                   │
│                                       │
│ mstatus                               │
│ mhartid                               │
│ mepc                                  │
│ mtvec                                 │
│ mip / mie                             │
│ satp                                  │
│ ...                                   │
└───────────────────────────────────────┘
```

所以禁止随意访问PC，而是必须要使用专门的指令
![[Pasted image 20261201135434.png|533]]


![[Pasted image 20261201135601.png]]


> 这里有一个架构的区别，为什么既有ra，又有sp，一般函数调用，不是自动入栈返回地址吗
> ![[Pasted image 20261201140319.png|409]]
> 实际上是这样的：riscv没有x86那种硬件自动入栈的硬件机制，所以**需要编译器自己在函数的开头自己负责维护返回地址的入栈**

![[Pasted image 20261201140423.png|478]]

![[Pasted image 20261201140438.png|345]]

![[Pasted image 20261201140513.png|648]]







# **制作自己的裸机启动固件**

目前我们已经在MaskROM里面写好了10行bootrom的代码

![[Pasted image 20261201154248.png|593]]

下面我们要编写flash开头的固件代码，作为一个最简易的M-mode下的opensbi引导程序，来操控我们的串口看看

也就是reset_vec[5]的jr t0指令，跳转到openSBI的入口地址，也就是start_addr

上电前的物理地址布局如下
```txt
Guest Physical Address Space

0x00001000 ┌─────────────────────────────────┐
           │ Mask ROM                        │
           │                                 │
           │ BootROM 启动指令                 │
           │ start_addr = 0x20000000         │
           │                                 │
0x00010000 └─────────────────────────────────┘

            ......

0x02000000 ┌─────────────────────────────────┐
           │ CLINT / ACLINT                  │
           │ 软件中断、定时器                  │
           └─────────────────────────────────┘

            ......

0x10000000 ┌─────────────────────────────────┐
           │ UART0 MMIO                      │
           │ 发送数据寄存器                   │
           │ 其他控制、状态寄存器              │
0x10000100 └─────────────────────────────────┘

            ......

0x20000000 ┌─────────────────────────────────┐
           │ PFlash 0                        │
           │                                 │
           │ lowlevelboot 固件镜像            │
           │                                 │
           │ _start:                         │
           │     csrr a0, mhartid            │
           │     li   t0, 0                  │
           │     beq  a0, t0, _core0         │
           │     ......                      │
           │                                 │
0x22000000 ├─────────────────────────────────┤
           │ PFlash 1                        │
0x24000000 └─────────────────────────────────┘

            ......

0x80000000 ┌─────────────────────────────────┐
           │ DDR                             │
           │                                 │
           │ 当前测试不需要使用DDR             │
           │                                 │
0xC0000000 └─────────────────────────────────┘
```

因为我们的flash是pflash，所以也可以XIP原地执行


下面看一下startup.S的开头
```S
_start:                        //函数入口
    csrr    a0, mhartid        //每个hart都读取自己的CSR中的mhartid到a0寄存器
                               //mhartid寄存是定义了内核的hart id，这里读取到a0寄存器里
    li		t0,	0x0            //li是伪指令，加载立即数0到t0
	beq		a0, t0, _core0     //比较a0和t0,相等则跳转到_core0地址处，否则向下执行
_loop:                         //定义一个_loop符号
	j		_loop              //跳转到_loop，此处形成循环，用意为如果当前cpu core不为
                               //hart 0则循环等待，为hart 0则继续向下执行
_core0:                        //定义一个core0才能执行到此处
	li		t0,	0x100          //t0 = 0x100
	slli	t0,	t0, 20         //t0左移20位 t0 = 0x10000000
		li		t1,	'H'            //t1 = 'H' 字符的ASCII码值写入t1
	sb		t1, 0(t0)          //s是store写入的意思，b是byte，这里指的是写入t1
                               //的值到t0指向的地址，即为写入0x10000000这个寄存器
                               //这个寄存器正是uart0的发送data寄存器，此时串口会输出"H"
	li		t1,	'e'            //接下来都是重复内容
	sb		t1, 0(t0)
	li		t1,	'l'
	sb		t1, 0(t0)
	li		t1,	'l'
	sb		t1, 0(t0)
	li		t1,	'o'
	sb		t1, 0(t0)
	li		t1,	' '
	sb		t1, 0(t0)
	li		t1,	'Q'
	sb		t1, 0(t0)
	li		t1,	'u'
	sb		t1, 0(t0)
	li		t1,	'a'
	sb		t1, 0(t0)
	li		t1,	'r'
	sb		t1, 0(t0)
	li		t1,	'd'
	sb		t1, 0(t0)
	li		t1,	' '
	sb		t1, 0(t0)
	li		t1,	'S'
	sb		t1, 0(t0)
	li		t1,	't'
	sb		t1, 0(t0)
	li		t1,	'a'
	sb		t1, 0(t0)
	li		t1,	'r'
	sb		t1, 0(t0)
	li		t1,	' '
	sb		t1, 0(t0)
	li		t1,	'b'
	sb		t1, 0(t0)
	li		t1,	'o'
	sb		t1, 0(t0)
	li		t1,	'a'
	sb		t1, 0(t0)
	li		t1,	'r'
	sb		t1, 0(t0)
	li		t1,	'd'
	sb		t1, 0(t0)
	li		t1,	'!'
	sb		t1, 0(t0)
	li		t1,	'\n'
	sb		t1, 0(t0)          //到这里就会输出"Hello Quard Star board!"  
	j		_loop              //完成后进入loop

    .end                       //汇编文件结束符号
```

<mark style="background:#fff88f">说明仅有hart0能执行这个startup的代码，其他hart都死循环</mark>

然后直接往0x10000000内存写数据，就可以用uart了，这里是因为我们qemu已经后台帮你初始化好了uart设备，比如配置时钟，波特率这些。

如果我们使用的是真实的硬件，那么这个openSBI肯定是需要自己配置的

![[Pasted image 20261201155526.png|545]]


```txt
SoC
│
├── Hart
│
├── System Interconnect
│   │
│   ├── Clock Controller   ← 配置UART时钟
│   ├── Reset Controller   ← 解除UART复位
│   ├── Pinmux Controller  ← 配置TX/RX引脚
│   │
│   └── UART Controller
│       ├── 波特率配置寄存器
│       ├── 通信格式配置寄存器
│       ├── 状态寄存器
│       ├── TX数据寄存器
│       └── RX数据寄存器
│
└── 物理引脚
    ├── UART_TX
    └── UART_RX
```

> 注意看这个物理引脚和soc的外设输出也是有一个控制器可以配置的


下面我们就要开始做链接脚本boot.lds文件为链接脚本，用来告诉编译我们的代码需要**放在什么地址上加载和运行**


```txt
OUTPUT_ARCH( "riscv" )  /*指定目标指令集架构*/

ENTRY( _start )         /*指定程序入口*/

MEMORY                  /*定义目标板卡的存储区域*/
{ 
    /*
    flash 
        这是链接脚本中定义的一个内存区域名称，可以自行命名，例如 FLASH、ROM、BOOT_FLASH
    rxai!w
        这是链接器用于选择存储区域的属性条件
                字符	全称	含义
                r	Read-only	只读段
                w	Read/Write	可读写段
                x	Executable	可执行代码段
                a	Allocatable	需要分配运行空间的段
                i	Initialized	包含初始化内容的段
                l	Loadable	在 MEMORY 属性中与 i 同义
                !	Invert	    对后续属性取反
                这些属性只是链接器的段分配规则，不是硬件访问权限

    ORIGIN 和 LENGTH
        表示这段固件可使用的 Flash 地址空间
         0x20000000 ┌────────────────────────────┐
                    │                            │
                    │ lowlevelboot 可使用区域     │
                    │                            │
                    │ 512 KiB                    │
                    │                            │
            0x20080000 ├────────────────────────────┤
                    │                            │
                    │ Flash 其他区域              │
                    │                            │
                    │ 可以存放其他固件镜像        │
                    │                            │
                    └────────────────────────────┘
    */
	flash (rxai!w) : ORIGIN = 0x20000000, LENGTH = 512k 
}
/*
链接，也负责把多个.o文件汇总成一个elf文件
        lowlevelboot.elf
        ┌───────────────────────────────┐
        │ 输出段 .text                  │
        │                               │
        │ startup.o 的 .text            │
        │                               │
        │ uart.o 的 .text               │
        │                               │
        │ timer.o 的 .text              │
        └───────────────────────────────┘
*/
SECTIONS                /*定义段域*/
{
  .text :               /*.text段域, 是最终ELF的整体的.text段*/
  {
    KEEP(*(.text))      /* 这里的.text是指的匹配所有输入文件中的.text段*/
                        /* KEEP() 的作用是告诉链接器：不要通过段垃圾回收机制删除这些匹配的输入段 */
  } >flash              /*>flash 就是告诉链接器：将输出段 .text 分配到前面 MEMORY 定义的 flash 区域中*/
}
```


这个 `boot.lds` 是 **GNU Linker Script（GNU 链接脚本）**，它负责告诉链接器：**程序的各个段应该放在什么地址**、**占用哪些存储区域**，以及**程序的入口地址**是什么


## 编译-汇编-链接-执行的流程
```txt
startup.s
    │
    │ 汇编器（as）
    ▼
startup.o
    │
    │ 此时已有机器指令、符号、段信息
    │ 但尚未确定最终运行地址
    │
    ▼
链接器（ld） ◄──── boot.lds
    │
    │ 根据链接脚本分配地址
    ▼
lowlevelboot.elf
    │
    │ objcopy -O binary
    ▼
lowlevelboot.bin
    │
    │ 写入Flash镜像
    ▼
PFlash
物理地址 0x20000000
```


所以最后是这样链接后的elf是这样
```txt
lowlevelboot.elf
┌──────────────────────────────────┐
│ ELF Header                       │
│                                  │
│ Architecture = RISC-V            │
│ Entry Point  = 0x20000000        │
├──────────────────────────────────┤
│ .text                            │
│                                  │
│ _start:                          │
│     csrr a0, mhartid             │
│     li   t0, 0                   │
│     ...                          │
├──────────────────────────────────┤
│ Symbol Table                     │
│ ...                              │
└──────────────────────────────────┘
```




这里要注意，三个地址的不同：
**Flash 的基地址、固件的加载地址、固件的入口地址，是三个不同的概念**

不过，在你目前的 QUARD_STAR 项目中，它们恰好都是 `0x20000000`，这是因为板卡开发者和固件开发者事先约定好了启动方式


![[Pasted image 20261201161522.png|506]]


![[Pasted image 20261201161554.png|485]]

![[Pasted image 20261201161615.png|511]]

![[Pasted image 20261201161634.png|515]]

> 所以这就是elf转bin的原因，就是去掉elf头，直接让入口=固件开头
> **BIN 文件不仅去掉了 ELF 的头部信息，还去掉了符号表、段描述表、调试信息等元数据，只保留需要加载到目标存储器中的原始二进制内容，并按照 LMA 组织这些内容。**
> 
> ![[Pasted image 20261201161831.png|474]]

![[Pasted image 20261201161707.png|548]]


```txt
startup.s
    │
    ▼ 汇编
startup.o
    │
    ▼ 链接（boot.lds）
lowlevelboot.elf
    │
    │ 记录了 _start = 0x20000000
    │ 记录了 .text 的 LMA / VMA
    │
    ▼ objcopy -O binary
lowlevelboot.bin
    │
    │ 只保留实际机器指令和数据
    │
    ▼ 写入 Flash 镜像偏移 0
PFlash
0x20000000 ┌──────────────────────┐
           │ csrr a0, mhartid     │ ◄── Hart 从这里取指
           │ li   t0, 0           │
           │ beq  a0, t0, _core0  │
           │ ...                  │
           └──────────────────────┘
```


**对于裸机固件烧录，通常使用 BIN 就足够了；但在程序加载、调试、操作系统运行应用程序等场景中，ELF 非常重要。**

ELF 和 BIN 的选择，主要取决于加载器是否已经知道程序的加载地址、入口地址和内存布局

![[Pasted image 20261201162027.png|442]]


![[Pasted image 20261201162045.png|564]]

![[Pasted image 20261201162055.png|519]]

![[Pasted image 20261201162112.png|557]]


![[Pasted image 20261201162124.png|535]]




## 制作镜像

![[Pasted image 20261201163010.png|540]]



这里的两条 `dd` 命令，实际上是在**制作一份完整的 Flash 存储镜像，并将前面编译好的 lowlevelboot 裸机程序写入 Flash 镜像的起始位置**。


你需要区分两个文件：

|文件|含义|
|---|---|
|`lowlevel_fw.bin`|编译得到的裸机固件，仅包含机器指令和相关数据|
|`fw.bin`|整个 Flash 芯片的存储内容镜像，大小为 32 MiB|

fw.bin就是用来全覆盖flash的，

我们的flash大小是**0x2000000 = 33,554,432 字节 = 32,768 KB（即 32 MB）**


![[Pasted image 20261201163242.png|546]]

这里：

```
if=/dev/zero
```

表示从 Linux 提供的特殊设备 `/dev/zero` 读取数据。它可以不断提供值为 `0x00` 的字节。


执行完后，Host 磁盘中的文件布局如下：

```
Host 文件系统

fw.bin（32 MiB）

文件内部偏移
0x00000000 ┌────────────────────────────┐
           │ 00 00 00 00 00 00 00 00    │
           │ 00 00 00 00 00 00 00 00    │
           │                            │
           │ 全部填充为0                 │
           │                            │
           │                            │
0x02000000 └────────────────────────────┘
```

此时已经有了一份完整容量的 Flash 镜像，但是里面还没有任何有效的固件程序。


![[Pasted image 20261201163316.png|480]]

![[Pasted image 20261201163330.png|477]]




> 注意，我们这里编写的lowlevel，并不是作为openSBI的平替，这个仅仅只是作为openSBI的前级引导程序


# 分级启动引导程序

你编写的 `lowlevelboot` 并不是 OpenSBI 的平替，而是 OpenSBI 的前一级加载程序，也就是 FSBL。


![[Pasted image 20261201202414.png|499]]


![[Pasted image 20261201202439.png|631]]


在 Guest Hart 开始运行之前，QEMU 已经准备好了以下存储内容：

```
Guest 物理地址空间

0x00001000 ┌──────────────────────────────┐
           │ Mask ROM                     │
           │                              │
           │ ZSBL                         │
           │ reset_vec[]                  │
           │                              │
           │ 6条机器指令 + 16字节地址数据  │
           │ start_addr = 0x20000000      │
0x00010000 └──────────────────────────────┘

           ......其他硬件......

0x20000000 ┌──────────────────────────────┐
           │ Flash                        │
           │                              │
           │ FSBL（lowlevelboot）          │
           │                              │
           │ _start:                      │
           │   csrr a0, mhartid           │
           │   li   t0, 0                 │
           │   beq  a0, t0, _core0        │
           │   ......                     │
           │   串口打印                    │
           │   j _loop                    │
           ├──────────────────────────────┤
           │ Flash 剩余空间                │
           └──────────────────────────────┘

           ......其他硬件......

0x80000000 ┌──────────────────────────────┐
           │ DDR                          │
           │                              │
           │ 尚未加载 OpenSBI             │
           │ 尚未加载 U-Boot              │
           │ 尚未加载 Linux               │
           │                              │
0xC0000000 └──────────────────────────────┘
```


**那么，为什么需要ZSBL，FSBL呢**？

## **ZSBL：解决最初的取指问题**

ZSBL 一般是芯片制造时固化在 Mask ROM 中的程序。

由于 Mask ROM 内容无法轻易修改，因此它的功能通常比较简单：

- 初始化最基本的硬件资源。
- 选择启动介质。
- 将 FSBL 从 Flash、eMMC、SD 等存储介质加载到可执行的存储区域。
- 跳转到 FSBL。

在典型真实 SoC 中：

```
Mask ROM 中的 ZSBL
       │
       │ 控制存储设备
       │ 将 FSBL 从 Flash 搬运到 SRAM
       ▼
SRAM 中的 FSBL
       │
       ▼
开始执行 FSBL
```

但是 QEMU QUARD_STAR 使用的 PFlash 支持直接取指，因此不需要这个搬运过程。

你的 ZSBL 只需要执行：

```
ld t0, 24(t0)
jr t0
```

就可以直接跳转到 Flash 中执行 FSBL。


## **FSBL：解决完整运行环境的建立问题**

<mark style="background:#fff88f">FSBL 通常负责更复杂的初始化工作</mark>，例如**时钟配置**、**DDR 初始化**，以及**后续固件的加载**。

真实 SoC 上：

```
FSBL（运行于 SRAM）
│
├── 初始化 Clock Controller
├── 初始化 DDR Controller
├── 执行 DDR PHY Training
├── 将 OpenSBI 加载到 DDR
├── 准备设备树
├── 准备下一阶段固件
└── 跳转到 OpenSBI
```

但是对于 QEMU QUARD_STAR：

```
FSBL（运行于 Flash）
│
├── DDR 初始化不需要（QEMU 已经准备好了）
├── 将 OpenSBI 从 Flash 搬运到 DDR
├── 将 DTB 从 Flash 搬运到 DDR
├── 准备 OpenSBI 启动参数
├── 按启动方案准备 U-Boot
└── 跳转到 OpenSBI
```

这就是你截图中第二阶段所说的内容，也是你接下来要实现的功能。

所以，原来我们的pflash里面仅仅存放了lowlevel的代码，这个是FSBL，接下来我们还需要通过-drive，直接烧录更多的内容

```txt
Host：fw.bin

文件偏移
0x00000000 ┌──────────────────────────────┐
           │ FSBL：lowlevelboot           │
0x00080000 ├──────────────────────────────┤
           │ OpenSBI 固件镜像              │
0x00100000 ├──────────────────────────────┤
           │ DTB                          │
0x00200000 ├──────────────────────────────┤
           │ U-Boot 固件镜像               │
           ├──────────────────────────────┤
           │                              │
           │ 剩余 Flash 空间               │
0x02000000 └──────────────────────────────┘
```

映射到 Guest 物理地址空间之后：

```
Flash

0x20000000 ┌──────────────────────────────┐
           │ FSBL：lowlevelboot           │
           │ 在这里直接取指执行            │
0x20080000 ├──────────────────────────────┤
           │ OpenSBI 固件镜像              │
0x20100000 ├──────────────────────────────┤
           │ DTB                          │
0x20200000 ├──────────────────────────────┤
           │ U-Boot 固件镜像               │
           ├──────────────────────────────┤
           │ Flash 剩余空间                │
0x22000000 └──────────────────────────────┘
```

此时，你的 lowlevelboot 不再只是打印字符串，而是需要执行类似下面的逻辑：

```
// FSBL功能伪代码

void fsbl_main(void)
{
    uart_init();

    // QEMU中DDR已经可以使用

    // 将OpenSBI从Flash搬运到DDR
    memcpy(opensbi_ram_addr,
           opensbi_flash_addr,
           opensbi_size);

    // 将DTB从Flash搬运到DDR
    memcpy(dtb_ram_addr,
           dtb_flash_addr,
           dtb_size);

    // 根据启动方案准备下一阶段固件

    // 准备OpenSBI启动参数
    prepare_boot_args();

    // 跳转到OpenSBI
    jump_to(opensbi_ram_addr);
}
```

注意这只是功能伪代码。如果你使用 C 语言实现，还需要先建立栈和必要的 C 运行环境。


## Runtime ： OpenSBI

这里的runtime，也就是riscv下的runtime，就是指的openSBI

SBI = Supervisor Binary Interface 

所以说白了，就是给S下的OS提供一些调用M-mode硬件资源的接口

OpenSBI则是指西数开发的一种**开源SBI实现**

![[Pasted image 20261201203527.png]]

### opensbi的三种启动模式
这三种类型是 OpenSBI 提供的三种不同的**固件启动模式（Firmware 类型）**。

它们的区别不在于 OpenSBI 的核心功能，而在于：

1. OpenSBI 如何获得下一阶段程序。
2. 下一阶段程序存放在哪里。
3. OpenSBI 如何确定下一阶段的入口地址。
4. 下一阶段程序由谁负责加载。

- **FW****_****PAYLOAD：把下一阶段程序直接打包进 OpenSBI。**
- **FW****_****JUMP：提前约定下一阶段程序的固定入口地址。**
- **FW****_****DYNAMIC：由前一级 Bootloader 动态告诉 OpenSBI 下一阶段在哪里。**



#### **1. FW_PAYLOAD：固件和下一阶段程序打包**

假设我们希望启动 U-Boot。

使用 FW_PAYLOAD 时，OpenSBI 在编译时就将 U-Boot 镜像作为 Payload 一起打包。

```
Flash
0x20000000 ┌──────────────────────────────┐
           │ OpenSBI FW_PAYLOAD           │
           │                              │
           │ ┌──────────────────────────┐ │
           │ │ OpenSBI M-mode Runtime   │ │
           │ ├──────────────────────────┤ │
           │ │ U-Boot Payload           │ │
           │ │                          │ │
           │ │ U-Boot S-mode            │ │
           │ └──────────────────────────┘ │
           │                              │
           └──────────────────────────────┘
```

启动时：

```
Hart
 │
 ▼
Mask ROM
 │
 ▼
OpenSBI FW_PAYLOAD
 │
 ├── 初始化 M-mode 运行环境
 ├── 提供 SBI 服务
 └── 跳转到内置 U-Boot
          │
          ▼
       U-Boot
          │
          ▼
        Linux
```

这里的关键是：**不需要 FSBL 在运行时再单独查找 U-Boot，因为 U-Boot 已经被编译进 OpenSBI 固件镜像。**

注意，Payload 不一定非得是 U-Boot，也可以是 Linux 或其他支持相应启动协议的程序。


#### **2. FW_JUMP：固定地址跳转**

FW_JUMP 不会将 U-Boot 或 Linux 打包进 OpenSBI。

它的特点是：**OpenSBI 在编译时就已经知道下一阶段程序的入口地址。**

例如：

```
OpenSBI 编译配置：

FW_TEXT_ADDR = 0x80000000
FW_JUMP_ADDR = 0x80200000
```

假设 FSBL 已经将 OpenSBI 和 U-Boot 分别加载到 DDR：

```
DDR

0x80000000 ┌──────────────────────────────┐
           │ OpenSBI FW_JUMP              │
           │                              │
           │ M-mode Runtime               │
           │                              │
0x80040000 ├──────────────────────────────┤
           │                              │
           │ 预留空间                      │
           │                              │
0x80200000 ├──────────────────────────────┤
           │ U-Boot                       │
           │ S-mode                       │
           │                              │
0x81000000 └──────────────────────────────┘
```

启动流程：

```
FSBL
 │
 ├── 将 OpenSBI 加载到 0x80000000
 │
 ├── 将 U-Boot 加载到 0x80200000
 │
 └── 跳转到 0x80000000
          │
          ▼
      OpenSBI
          │
          ├── 初始化 M-mode
          ├── 提供 SBI 服务
          │
          └── 跳转到固定地址 0x80200000
                    │
                    ▼
                  U-Boot
                    │
                    ▼
                  Linux
```

这里的关键是：

```
next_addr = FW_JUMP_ADDR;
```

**这个地址在编译 OpenSBI 时就已经确定**，不需要 FSBL 运行时再传递下一阶段的入口地址。

**当然，FSBL 仍然需要负责将 U-Boot 放到这个固定地址，否则 OpenSBI 跳过去也无法执行**。


#### **3. FW_DYNAMIC：动态传递下一阶段地址**

这是你之前在 QEMU virt 中接触最多的一种，也是最值得你理解的一种。

FW_DYNAMIC 的设计思想是：

**OpenSBI 不提前知道下一阶段程序在哪里，而是由前一级 Bootloader 在运行时告诉它。**

假设 FSBL 将 OpenSBI 和 U-Boot 加载到 DDR：

```
DDR

0x80000000 ┌──────────────────────────────┐
           │ OpenSBI FW_DYNAMIC           │
           │                              │
           │ M-mode Runtime               │
0x80040000 ├──────────────────────────────┤
           │                              │
0x80200000 ├──────────────────────────────┤
           │ U-Boot                       │
           │                              │
0x81000000 └──────────────────────────────┘
```

FSBL 除了加载固件，还需要准备一个结构体：

```
struct fw_dynamic_info64 {
    uint64_t magic;
    uint64_t version;

    uint64_t next_addr;
    uint64_t next_mode;

    uint64_t options;
    uint64_t boot_hart;
};
```

假设：

```
fw_info.magic     = 0x4942534F;
fw_info.version   = 2;

fw_info.next_addr = 0x80200000;
fw_info.next_mode = 1;  // S-mode

fw_info.options   = 0;
fw_info.boot_hart = 0;
```

然后 FSBL 将这个结构体放到一个约定的物理地址，例如：

```
0x80010000
```

在跳转 OpenSBI 之前，按照启动协议准备寄存器：

```
# a0 = 当前 Hart ID
li a0, 0

# a1 = DTB 地址
li a1, 0x80020000

# a2 = fw_dynamic_info 地址
li a2, 0x80010000

# 跳转到 OpenSBI
li t0, 0x80000000
jr t0
```

这里的地址只是教学示例。

OpenSBI 启动后，就能通过 `a2` 找到结构体：

```
struct fw_dynamic_info64 *info =
    (void *)a2;
```

读取：

```
next_addr = info->next_addr;
next_mode = info->next_mode;
```

然后完成自身初始化，最终跳转到 U-Boot。


#### **4. 三种类型的核心区别**

现在把三种方案放在一起比较：

|对比|FW_PAYLOAD|FW_JUMP|FW_DYNAMIC|
|---|---|---|---|
|下一阶段程序|打包进 OpenSBI|独立存放|独立存放|
|下一阶段入口|固件内部确定|编译时固定|运行时传递|
|是否需要 FSBL 加载下一阶段|不需要单独加载|需要|需要|
|地址配置方式|编译时布局|`FW_JUMP_ADDR`|`fw_dynamic_info`|
|典型 Payload|U-Boot、Linux|U-Boot、Linux|U-Boot、Linux|

这里还有一个共同点：

三种固件都可以接收前一级传递的：

- `a0`：Hart ID。
- `a1`：DTB 地址。

FW_DYNAMIC 还需要额外通过 `a2` 获取动态启动信息结构体。


### openSBI源码分析

先看一下open SBI的源码结构
![[Pasted image 20261201211212.png|574]]


> 在继续往下之前，需要进行完整的linux内核的设备树的学习，至少知道驱动是如何使用这些的。[[#linux设备树学习]]



# linux设备树学习

在这里，[完整学习一下linux设备树相关的知识](https://doc.embedfire.com/linux/imx6/driver/zh/latest/linux_driver/driver_tree.html#id1)

然后下面我们进阶学习设备树相关的知识
















































