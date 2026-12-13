这篇主要用来学习linux kernel 2.6版本为基础的，整体的内核架构设计。




# 内存管理

下面梳理一下linux内核的内存管理的整个架构

![[Pasted image 20261116195957.png|433]]

## CPU架构，地址总线位宽

![[Pasted image 20261117221435.png|346]]

先要了解好**CPU处理器架构位数**，**物理地址总线位宽**这两个之间的不同：

- **CPU处理器架构位数：32bit**
	- 这个指的是，指令集，通用寄存器的位数
	- 注意：我们的VA虚拟地址不一定全部占满这些位数（比如64bit架构，VA仅48bit）
- **物理地址总线位宽：32bit**
	- 这个指的是MMU翻译出PA物理地址后的位数，进入地址译码电路+总线互联
	- <mark style="background:#fff88f">注意：这个物理地址总线位宽，不一定和处理器位数一致，他表示了物理地址空间的范围</mark>




## 地址空间


所谓地址空间，本质上就是xxxbit的编码表示的编号范围。
这里主要分清楚**下面地址空间**的定义：

- **虚拟地址空间**：
	- 是指的CPU的VA的地址空间，比如32bit的VA，那就是4G的虚拟空间
- **物理地址空间**
	- 指的是物理地址总线的位宽表示空间，比如32bit的PA，也就是4G的物理地址空间
	- <mark style="background:#fff88f">注意：这里的物理地址空间是在地址译码电路+总线互联的情况下，把所有设备都算上去的物理地址，不是单独指DDR</mark>




## 页表，虚拟页，物理页


所谓虚拟空间，物理空间，本质上就是一个映射投影关系，而这个具体的投影表（物理页-虚拟页），就存储在页表里面

**页表的物理存储形式，是一个页（4KB），里面包含512个PTE（页表项，8字节=64bit）**

我们CPU发出的**虚拟地址VA** = **VPN**（该虚拟页在页表中PTE的坐标） + **VPO**（虚拟页内偏移）

假设VA是32bit，

页表分为单级页表，多级页表

1. 若使用单级页表，那么一个4G的虚拟地址空间，需要2^20 个PTE才能表示
2. 若采用多级页表，好处就是，申请了虚拟页的部分，可以多级记录，没有申请的，就靠上级模糊记录，这样可以剩下很多的页表占用空间

![[0102ef1f38840d525ef69f2cf4c80426.jpg]]
![[36d5cb8edfd815cc6ec77a84a8d20328.jpg]]




### VA->PA的解析流程

**TLB的概念**，在这里也解释的很清楚了，不再赘述

![[Pasted image 20261117222734.png]]


![[11c35719cd4fc4221512cbe70e24386d.jpg]]



## Linux内核的物理页的管理

下面开始看一下linux内核是如何进行物理页的管理的
### 页

linux内核为每一个物理页（物理地址空间的编号的划分，并没有和任何硬件绑定）=4KB，创建了一个资源节点的实例对象，用来表示 ：**struct page**

<mark style="background:#fff88f">一个struct page的实例对象也就40字节，假设一个4G的DDR，总共需要20M的空间即可</mark>

![[f97e5e5302c277a8c0813404eac80b79.jpg]]


所有这些物理页的实例对象，被存放在**mem_map数组**中（内核的.data段）


### 区

当然，这么大的物理地址空间，并不是随便任意使用的，因为不同物理地址的物理页，他们代表的意义不一样，有的是DDR，有些是GPIO这些外设，有些是PCIe网卡设备等等。

所以，linux内核根据这些不同硬件的特性，对这个物理地址空间划分出来的物理页们，进行一定的分组：

- **低端内存**
	- ZONE_DMA
	- ZONE_DMA32
		- **0-16M**
	- ZONE_NORMAL
		- **16M-896M**
- **高端内存**
	- ZONE_HIGHEM
		- **896M-顶**

下面来说明一下不同分区的意义：

**NORMAL区的内存**，表示的是可以用来被内核虚拟空间，永久直接映射，一般用来存放内核镜像的.text, .data等。
	（但是多余的空间可以被映射到用户空间中去，尽可能高效的利用内存）
**HIGHEM区的内存**，表示的是**不能被永久直接映射到内核虚拟空间去**


><mark style="background:#d2cbff"> 为什么DMA区要放在物理地址空间的前面</mark>
> 
> 因为DMA仅支持物理地址寻址，一般就16M的寻址空间，而且不支持MMU，所以把这个DMA的区放在开头，可以方便管理。

> <mark style="background:#d2cbff">为什么末端还有外设</mark>
> 
> 这个就是译码电路+总线互联的体现了，这也是物理地址空间，而不是DDR的物理内存空间的区别。外设占用的MMIO区域，也就是被分给外设的物理地址总线区域。比如PCI设备的I/O内存映射，video buffer等


> **直接映射，临时映射**
> 
> 可以看到，内核虚拟地址中，3G 到 3G+896M的区域，是直接映射的低端内存。剩余的128M则是用来动态临时映射的，比如ioremap来进行内存映射IO，也就是虚拟页表里面增加了这一段的虚拟地址-MMIO部分的外设寄存器的物理地址。
> 
> 当然，这128M的空间，并不是专门用来和MMIO进行映射的，它可以和整个物理地址空间中，整个高端内存进行映射。
> **也就是说，高端内存的物理页，可以被用户虚拟空间的虚拟页和内核虚拟空间的虚拟页，进行双重映射**



![[b1170ac1db3bd4c016d4ef7050bffdd4.jpg]]





## 映射，直接映射，永久直接映射

- **映射**：
	- 建立VA -> PA 的对应关系（填写PTE页表项来实现）
- **直接映射**：
	- VA = PA + 0xc000 0000
	- 但是仍然需要建立页表
- **永久直接映射**：
	- 就是这个直接映射的页表项是提前一口气建立好的，不是使用时动态建立的

## 虚拟地址空间划分：用户虚拟空间，内核虚拟空间

![[Pasted image 20261118095221.png|297]]![[Pasted image 20261118095242.png|401]]

下面来解释一下，用户虚拟空间和内核虚拟空间的划分，这个虚拟空间的划分，可以看作是linux内核约定好的，上图展示的0-3G为用户空间，3-4G为内核空间，这个是32bit的一个划分（64bit不是这个划分方法）

### 用户虚拟空间

用户虚拟空间， 其实就是用户态，有几个注意的点：
- **起始地址**
	- 约定，以0x08048000为起始地址
- **mmap**
	- 系统调用，把用户虚拟页，映射到物理地址内存页（常用来映射到MMIO的外设区域）
- 这一部分的虚拟地址空间，既可以通过页表，被映射到高端内存，也可以映射部分空闲的低端内存。
- 这一部分的用户页表，不会在虚拟地址空间中存放，因为用户页表，就表示这个虚拟空间，所以用户页表存放在物理内存中，被内核数据结构mm_struct指向，而这个指向的内核虚拟地址-物理地址的映射关系，是存放在内核页表里面的

### 内核虚拟空间

这里先要理清楚，从我们的启动自举 - 进入内核虚拟空间 - 开始构建Buddy Allocator - 页表管理器 - 用户页表 - 进入用户虚拟空间
这一个过程

下面梳理一下内存管理子系统的整个启动过程

---


### 逐渐理解（重要）

<mark style="background:#ff4d4f">我的理解过程</mark>

[[Linux-内存管理子系统-启动流程梳理（简要理解）]]
[[Linux-内存管理子系统-启动流程梳理（详细梳理）]]
[[Linux-内存管理子系统-各种分配机制的实现]]


---







## 物理地址空间划分：地址译码+总线互联


![[Pasted image 20261118095206.png]]





我理解了，下面我简单复述一下这边的知识点

1. CPU的位数指的是寄存器，指令集的位数，VA的位数也不一定全部使用完整位数
2. 物理地址的位宽不一定和CPU的架构位数相同，因为物理地址的位宽考虑到了地址译码器和总线互联（这个设计是把所有的存储器，设备，全部挪到一个物理地址空间中，通过MMU+页表，来统一管理）
3. MMU+页表只管VA->PA的映射关系解析，但是PA具体是DDR还是设备，由地址译码电路和总线互联来决定，从软件上来看，就是PA的整个物理地址空间，会进行一定的划分，一部分专门给DDR，一部分专门给设备的寄存器
4. MMIO说的是，内存映射IO，也就是说，地址译码电路，把一部分物理地址范围，分给外设，导致属于这部分的空间的DDR无法通过现有的所属的物理地址来访问，所以这部分就空着用不到了（这个就是MMIO Hole问题，这个时候，如果DDR硬件本身支持内存重映射，以及地址译码电路的位宽增加，这样就可以把被设备MMIO遮挡的DDR的空间，用4G以外的物理地址来进行访问，但是这需要硬件支持，要么就硬件不支持重映射，这样DDR就是被占掉多少，就用不了）
5. MMIO的内存映射IO，其实就是说，是设备寄存器占用原本专属于DDR的物理地址空间，至于具体占那一部分的物理地址空间，这个根据外设和硬件的不同而不同，如果是SOC内部外设，一般就固定占用一部分的物理地址空间，如果是PCIe设备（网卡等），比如需要16页物理地址空间，那么可以通过bar基地址寄存器，来动态的调整占用DDR的物理地址空间的哪一部分
6. ioremap，其实就是把MMIO部分的物理地址，去内核空间中申请一部分内核虚拟地址页空间，然后加入内核页表





# VFS 虚拟文件系统

## 存储设备，块
![[Pasted image 20261121093857.png|495]]


<mark style="background:#40a9ff">那么，我们的文件，到底如何存放在这些逻辑块里面呢？</mark>


## 文件系统

我现在有一个 /home/user/hello.txt, 那么他到底如何存放在这块磁盘里面呢？

如果没有文件系统，操作系统需要自己解决一系列问题：

- 文件内容应该**存储到哪些 LBA**？
- 如何知道 `hello.txt` 对应哪些数据？
- 如何知道**文件大小**？
- 如何**表示目录** `/home/user/`？
- 文件删除后，如何**回收存储空间**？
- 如何记录**文件权限**、所有者和时间戳？

这些问题，就是<mark style="background:#fff88f">文件系统要解决的</mark>。

**文件系统是一套组织和管理存储数据的规则，以及实现这些规则的软件**

**它定义如何将底层的逻辑块组织成文件、目录以及相关元数据**。

例如，在一个 ext2 文件系统中，可以将存储空间理解为：

```
                    SSD 分区
┌──────────────────────────────────────────┐
│                                          │
│  文件系统元数据                           │
│  ├── Superblock：文件系统整体信息         │
│  ├── Block Bitmap：数据块分配情况         │
│  ├── Inode Bitmap：inode 分配情况         │
│  └── Inode Table：文件元数据              │
│                                          │
│  数据块区域                               │
│  ├── 文件 A 的数据                        │
│  ├── 文件 B 的数据                        │
│  ├── 目录的数据                           │
│  └── 未分配的数据块                       │
│                                          │
└──────────────────────────────────────────┘
```

这是逻辑示意图。实际 ext2 会将空间划分成多个 Block Group，不是简单地将全部元数据集中放在最前面。

注意这里出现了几个关键概念：

| 数据结构            | 作用                                 |
| --------------- | ---------------------------------- |
| Superblock      | **描述整个文件系统的信息**                    |
| Inode           | 描述一个文件的元数据和数据块位置，类似**struct page** |
| Directory Entry | 建立文件名和 inode 之间的对应关系，类似**PTE**     |
| Data Block      | 真正存储文件内容，实际**物理页**                 |
| Bitmap          | 管理哪些块、inode 已经分配                   |



### 文件格式

**文件格式：描述单个文件的内容如何组织**

例如：

- `.txt`：通常存放文本字符数据。
- `.jpg`：按照 JPEG 编码格式组织图像数据。
- `.png`：按照 PNG 格式组织图像数据。
- `.elf`：按照 ELF 格式组织可执行程序或目标文件。

以 ELF 为例，其内部可能是：

```
              程序文件 hello
┌──────────────────────────────┐
│ ELF Header                   │
├──────────────────────────────┤
│ Program Header Table         │
├──────────────────────────────┤
│ .text 代码                   │
├──────────────────────────────┤
│ .rodata 只读数据             │
├──────────────────────────────┤
│ .data 初始化数据             │
├──────────────────────────────┤
│ 其他段和节                   │
└──────────────────────────────┘
```

ELF 规定如何解释这些字节。

至于这些字节存储在哪些 SSD 数据块上，ELF 并不关心。


### 文件系统格式

**文件系统格式：描述整个存储空间如何组织**


例如 **ext2、ext3、ext4、FAT32、NTFS**。

它们决定的是：
- 如何组织目录；
- 如何分配数据块；
- 如何记录文件元数据；
- 如何查找文件；
- 如何维护存储空间的一致性。

因此，同一个 ELF 文件，可以**存储在 ext4、NTFS 或 FAT32 文件系统上**，其 **ELF 内容格式本身并不会因此改变**。

> 简单理解，就是，有些是按写入顺序存放，有些是按大小管理存放，有些是按名称排序存放（举例）


#### ext2, ext3, ext4 关系

它们是 Linux Ext（Extended File System）文件系统家族的不同版本


![[Pasted image 20261121094937.png|596]]

![[Pasted image 20261121095109.png|356]]![[Pasted image 20261121095139.png|344]]


![[Pasted image 20261121095500.png|459]]![[Pasted image 20261121095514.png|452]]



### linux 支持哪些文件系统

![[Pasted image 20261121095647.png|596]]


> **所以记住一句话，文件系统，就是规定操作系统如何写/读磁盘里面的文件，对其进行管理的一套规范，是软件**
> 
> **你把他当成一个子系统就行了，就像设备树子系统负责读写dtb一样**




## VFS

VFS 不规定 ext4 具体如何分配磁盘块，也不负责 SSD 的硬件通信。

它的核心职责是：

**向上提供统一的文件操作接口，向下对接不同文件系统的具体实现。**

```txt
                  用户进程
                     │
        open / read / write / close
                     │
                     ▼
┌─────────────────────────────────────┐
│             系统调用层               │
└─────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────┐
│               VFS                   │
│                                     │
│  struct file                        │
│  struct inode                       │
│  struct dentry                      │
│  struct super_block                 │
│                                     │
│  file_operations                    │
│  inode_operations                   │
│  super_operations                   │
│                                     │
└─────────────────────────────────────┘
                     │
          ┌──────────┼──────────┐
          ▼          ▼          ▼
     ┌────────┐ ┌────────┐ ┌────────┐
     │  ext4  │ │ tmpfs  │ │ procfs │
     └────────┘ └────────┘ └────────┘
          │
          ▼
   Page Cache / Block I/O
          │
          ▼
       块设备驱动
          │
          ▼
         SSD
```



**这里有一个你需要提前掌握的重要概念, 本质上，就是VFS做了一个协调各个文件系统的抽象层api的封装**

VFS 定义了一组统一的数据结构和操作接口。

例如：

```
struct file_operations {
    // 省略其他成员
    ssize_t (*read)(...);
    ssize_t (*write)(...);
    // ...
};
```

这是简化示意，现代 Linux 中常见的普通文件读写还会通过 `read_iter`、`write_iter` 等接口实现。

**不同的文件系统可以提供各自的操作函数**：

```
             VFS
              │
       file_operations
              │
       ┌──────┼──────┐
       ▼      ▼      ▼
     ext4    tmpfs  procfs
       │      │      │
   各自实现具体的文件操作
```

这本质上就是 C 语言通过**结构体 + 函数指针**实现的<mark style="background:#fff88f">多态机制</mark>。

VFS 负责调用统一的接口，具体的实现由对应文件系统提供。

> <mark style="background:#fff88f">所以这里联系驱动子系统，设备文件。这就是linux一切皆文件，就是一套文件操作file_operations，多态实现</mark>![[Pasted image 20261203140443.png]]

### **Unix 文件系统的四个核心抽象**
- **文件**
	- 表示一份数据，比如/home/user/hello.txt，包含两个方面
		- 文件内容，例如 `"Hello Linux!"`
		- 文件属性，大小、所有者、权限、创建或修改时间等
- **目录项** = 文件夹
	- Unix 使用目录将文件组织起来，形成树形结构。
	- ![[Pasted image 20261121101323.png|166]]
	- **目录项负责建立文件名与文件 inode 之间的关联**
	- ![[Pasted image 20261121101822.png|380]]![[Pasted image 20261121101910.png|266]]
- **索引节点** inode
	- **描述文件本身** = struct page
	- **描述一个文件的元数据对象，并提供定位其文件内容所需的信息**
	- ![[Pasted image 20261121102043.png|239]]
- 安装点 = 挂载点
	- **把文件系统接入目录树**
	- 

```txt
              Linux 文件系统
                    │
       ┌────────────┼────────────┐
       │            │            │
       ▼            ▼            ▼
     文件         目录项        安装点
       │            │            │
       │            ▼            │
       │        文件名 → inode    │
       │            │            │
       ▼            ▼            ▼
     inode       inode       文件系统挂载
       │
       ▼
   文件元数据
   文件内容位置
```


**关于安装，挂载的概念理解**

假设你有两个 ext4 文件系统：

```
SSD 分区 A（ext4）
└── /
    ├── home/
    ├── etc/
    └── mnt/

SSD 分区 B（ext4）
└── /
    ├── a.txt
    └── b.txt
```

现在执行：

```
mount /dev/sdb1 /mnt
```

就相当于把分区 B 的文件系统根目录接入当前目录树中的 `/mnt`。

```
Linux 统一目录树
/
├── home/
├── etc/
└── mnt/               ← 挂载点
    ├── a.txt          ← 来自分区 B
    └── b.txt          ← 来自分区 B
```

这里要理解一个关键点：

**挂载不是把文件复制到** `/mnt`**，而是让路径解析在这里切换到另一个文件系统。**

<mark style="background:#fff88f">实际 Linux VFS 会通过挂载对象维护这种关系</mark>。



#### 重新学习

我们现在先着眼于一个具体的文件系统，unix的文件系统，看看磁盘里面的物理存储究竟是如何布局的

1. **什么是文件**

在 Unix 中，文件是一个非常宽泛的抽象。普通文件、目录、字符设备、块设备、管道、Socket 等，都可以通过文件系统的机制进行组织和访问。例如：
```
/home/user/hello.txt
```
这是一个普通文件，它有**两个重要组成部分**：

**1. 文件属性（Metadata）**

- 文件大小
- 文件所有者
- 文件权限
- 修改时间
- inode 编号
- 文件类型
这些信息主要由 inode 描述。

**所以需要一块inode内存来记录这些信息**




**2. 文件内容（Data）**
```
Hello Linux!
```

这些数据存储在文件系统管理的数据区域中。

因此，可以先这样理解：

```
普通文件
   │
   ├── 文件属性（inode）
   │
   └── 文件内容（Data Blocks / Page Cache）
```

注意：inode 并不直接等同于文件内容，它主要描述文件的元数据，并提供定位文件数据的相关信息。


<mark style="background:#fff88f">下面开始讨论目录文件</mark>

---
**目录也是文件**，一个特殊的文件，**目录文件和普通文件一样，也有自己的 inode 和数据部分。区别仅在于：它的数据部分存储的不是普通用户数据，而是目录记录**


这是 Unix 文件系统非常重要的设计思想。

我们平时看到的：

```
/home/user/
```

实际上对应一个目录文件。

普通文件保存的是用户数据，而**目录文件**的**数据部分**保存的是**目录记录**。

例如，假设有这样一个目录：

```
/home/user/
    ├── hello.txt
    ├── test.txt
    └── images/
```

那么 `/home/user` 对应的目录文件，其内容在概念上可以理解为：

|文件名|inode 编号|
|---|---|
|hello.txt|1001|
|test.txt|1002|
|images|1003|

也就是说：

**目录文件的核心作用，就是保存它下面的文件名与 inode 编号之间的映射关系。**

这里有一个特别重要的区别：

- 目录文件是磁盘文件系统中的真实对象。
- dentry 是 Linux VFS 在内存中维护的目录项对象。（这个是内存对象，不是磁盘对象）（一条就代表一个文件）

两者不是同一个东西。****


---
<mark style="background:#fff88f">inode有哪些内容</mark>

前面我们介绍了一个文件的两个方面，一个是inode，一个是数据区。我们现在看看任何一个文件的inode究竟里面有哪些内容

inode（Index Node，索引节点）是文件系统用来描述文件的核心数据结构。

我们可以把它理解为：

**一个文件对应一个 inode，inode 描述这个文件的属性，并提供访问文件数据的方式。**

例如：

```
inode 1001
┌─────────────────────────────┐
│ i_ino       = 1001           │
│ i_mode      = 普通文件       │
│ i_uid       = 1000           │
│ i_gid       = 1000           │
│ i_size      = 13             │
│ i_atime     = ...            │
│ i_mtime     = ...            │
│ i_blocks    = ...            │
│ i_mapping   = ...            │
│                             │
│ 文件数据定位信息             │
└─────────────────────────────┘
              │
              ▼
        文件数据区域
```

这里也是一个磁盘对象

---

<mark style="background:#fff88f">文件名究竟是什么？</mark>

**hello.txt 还是 /home/user/hello.txt？**

答案是：**它们分别是文件名和路径名。**

假设目录结构如下：

```
/
└── home
    └── user
        └── hello.txt
```

这里：

|名称|含义|
|---|---|
|`hello.txt`|文件名（basename）|
|`user/hello.txt`|相对路径（取决于当前目录）|
|`/home/user/hello.txt`|绝对路径|

最关键的是：

**inode 本身通常不保存文件名。**

**文件名 - inode**保存在**目录文件**的**数据区**中。

![[Pasted image 20261203144200.png|490]]

##### 硬链接
```
ln hello.txt hello2.txt
```
此时目录中存在两条记录：
```
hello.txt  → inode #1001
hello2.txt → inode #1001
```

**两个文件名指向同一个 inode**。

因此，文件名不是文件的唯一身份标识，inode 才是文件系统内部识别文件对象的重要标识（严格来说，还需要结合所在文件系统）。

##### 软链接

**硬链接是给同一个 inode 增加一个文件名，软链接则是创建一个新的特殊文件，里面保存目标文件的路径**

![[Pasted image 20261203150123.png|468]]

因此，软链接本身也是一个文件，只不过它是一种特殊文件类型：`S_IFLNK`。







---

既然我们已经了解了目录项，也就是一条 ：` hello.txt -> inode 1001 `, 这个是**磁盘里面的持久化数据**

那么这里来了解一下内存里面是如何表示一个目录项的 = dentry

Linux VFS 为了加速路径查找，会在内存中维护 `struct dentry`， 其实就是一个磁盘的内存镜像

```
当前目录项，指代一个文件
struct dentry {
    struct dentry *d_parent;   //父目录项，也就是父文件（目录文件）
    struct qstr d_name;        //文件名 “hello.txt”
    struct inode *d_inode;     //inode 1001
    struct dentry_operations *d_op;
};
```

它保存了：

- 父目录 dentry
- 当前目录项名称
- 对应的 inode
- 目录项操作接口

所以最终构建了这样一个dentry的文件树
```
DDR 内存

dentry("/")   目录文件 / -> inode xxx
    │
    ▼
dentry("home") 目录文件 home -> inode yyy
    │
    ▼
dentry("user") 目录文件 user -> inode zzz
    │
    ▼
dentry("hello.txt") 实体文件 hello.txt -> inode 1001
    │
    ▼
inode #1001
```

<mark style="background:#fff88f">这就是 VFS 的 dentry 缓存体系。</mark>

>注意：dentry 并不意味着每个目录项都必须始终驻留内存。它是 VFS 管理路径查找的内存对象，可以按需创建和回收。
>所以这个dentry缓存树，仅仅只是查找的一部分，不是把磁盘里面完整的文件树关系拷贝出来了。

---

最后我们再来看看<mark style="background:#fff88f">挂载</mark>是什么意思

硬盘 A 和硬盘 B 各自有独立的文件系统。

那么 Linux 如何让你通过统一的目录树访问它们？

这就需要挂载（Mount）。

**挂载就是把一个独立的文件系统接入 Linux 已有的目录树中。**

举个例子：

硬盘 A：

```
文件系统 A

/
├── home
├── etc
├── usr
└── mnt
```

硬盘 B：

```
文件系统 B

/
├── image1.jpg
├── image2.jpg
└── video.mp4
```

现在执行：

```
mount /dev/sdb1 /mnt
```

意思是：

把 `/dev/sdb1` 上的文件系统挂载到当前目录树的 `/mnt` 位置。

挂载之后：

```
Linux 统一目录树

/
├── home
├── etc
├── usr
└── mnt
    ├── image1.jpg
    ├── image2.jpg
    └── video.mp4
```

你现在访问：

```
ls /mnt
```

看到的就是硬盘 B 文件系统中的内容。

<mark style="background:#fff88f">所以本质上，还是把各个具体的文件系统展示出来的文件树，全部统一挂载到VFS上</mark>，**用相同的dentry缓存树去访问**


可以把它理解为：

```
原来的目录树：

        /
        │
        ▼
       mnt
        │
        ▼
     空目录


挂载之后：

        /
        │
        ▼
       mnt
        │
        │  挂载连接
        ▼
  文件系统 B 的根目录
        │
        ├── image1.jpg
        ├── image2.jpg
        └── video.mp4
```

这里有一个重要的 VFS 结构体：

```
struct mount;
```

它代表 Linux 内核中的一个挂载实例，关联挂载点、被挂载文件系统的根目录等信息。


![[Pasted image 20261203145611.png|535]]

![[Pasted image 20261203145706.png|522]]****



---


### VFS

#### 重新学习

前面我们讲的是文件系统，它包括
- 磁盘镜像的组织方式
- 内存的文件子系统的构造方式

下面我们来看看VFS

> 一句话，VFS，其实就是一个抽象的文件系统，用来对接所有的文件子系统。他通过一系列的实例和数据结构，方法，来维护部分磁盘缓存

所以，对VFS的讨论，主要着重于VFS在内存中的维护的对象

假设现在有一台机器，8G DDR，一块磁盘，里面有一个文件系统 /home/user/hello.txt

此时，<mark style="background:#fff88f">磁盘里面的内容</mark>时候
```txt
磁盘，EXT4文件系统
[super_block]
[inode table]
	[inode 1000] //目录文件
	[inode 1001] //实体文件
	...
	
[数据区]
	[目录文件数据区]
		[目录项1]
		[目录项2]
		...
	[实体文件数据区]
		[hello, world!]
```


我们在系统启动后，我们肯定要访问磁盘里面的文件，所以VFS必须要维护一下几种实例

##### VFS的管理对象
- `struct super_block`
	- 描述一个文件系统的格式等信息，一个实例，代表一个具体的文件系统
- `struct inode`
	- 描述一个文件的元信息，一个实例，代表一个文件
- `struct dentry`
	- 内存中的描述一条“文件名->inode”的对应关系，一个实例代表一个文件
- `struct mount`
	- 描述一个挂载连接的信息，一个实例代表一个挂载事件
- `struct file`
	- 描述一个进程对一个文件的打开句柄，一个实例表示文件被操作的通道。



##### **文件数据缓存**

- `struct address_space`
	- 描述用来作为磁盘文件缓存的内存物理页们
- `struct folio`
- `struct page`
	- 这两个就是具体的内容


下面我们逐一介绍

###### struct super_block

它代表**一个已经加载到内存中的文件系统实例**。

例如：

```
mount /dev/sda1 /
mount /dev/sdb1 /data
```

此时 Linux 内核至少需要管理两个独立的文件系统实例。

```
DDR

┌──────────────────────────────┐
│ struct super_block           │
│                              │
│ s_type = ext4                │
│ s_root ──────────────────────┼──→ 根目录 dentry
│ s_op   ──────────────────────┼──→ super_operations
│ s_inodes                     │
│                              │
└──────────────────────────────┘

┌──────────────────────────────┐
│ struct super_block           │
│                              │
│ s_type = ext4                │
│ s_root ──────────────────────┼──→ /data 对应文件系统的根 dentry
│ s_op   ──────────────────────┼──→ super_operations
│ s_inodes                     │
│                              │
└──────────────────────────────┘
```

```txt
struct super_block {
	s_type // 文件系统的格式
	s_root // 该文件系统挂载的dentry（代表一个目录文件）
	s_op   // 超级操作方法集合
}
```


###### **struct mount**
Linux 中的挂载对象主要通过 `struct mount` 实现，它是 VFS 内部使用的挂载结构。

（`vfsmount` 是对外可见的挂载接口类型，`struct mount` 内部包含 `struct vfsmount`。）

简化后的关系：

```
struct mount {
	mnt_parent      // 父挂载实例 struct mount
	mnt_mountpoint  // 原文件系统中的挂载点 dentry  (代表一个目录文件)
	mnt_root        // 新文件系统的根 dentry     (代表一个目录文件)
	mnt_sb          // 新文件系统的 super_block
}
```
例如：
```
mount /dev/sdb1 /mnt
```

内存关系：
```
原文件系统 A

dentry("/")
   │
   ▼
dentry("mnt")  ← mnt_mountpoint
                     │
                     │
                struct mount
                     │
                     ├── mnt_root
                     │      │
                     │      ▼
                     │   dentry("/")
                     │   新文件系统 B 的根目录
                     │
                     └── mnt_sb
                            │
                            ▼
                        super_block B
```

这就形成了多个文件系统之间的连接关系。



###### **dentry 和 inode**

- dentry：管理路径中的名字、父子关系，以及对应的 inode。
- inode：描述实际文件对象的元数据。

所以这两个分别形成了两个缓存库：
- **dentry cache**
	- 文件名->inode的关系网络，也就是文件树的拓朴结构
- **inode cache**
	- 文件元数据库


VFS 在内存中可以维护如下对象：

```
DDR：Dentry Cache

dentry("/")
    │
    ├── d_name = "/"
    ├── d_parent = 自身
    └── d_inode ──────────────→ inode #2
                                  │
                                  └── S_IFDIR

        │ d_subdirs
        ▼

dentry("home")
    │
    ├── d_parent ─────────────→ dentry("/")
    └── d_inode ──────────────→ inode #100
                                  │
                                  └── S_IFDIR

        │ d_subdirs
        ▼

dentry("user")
    │
    ├── d_parent ─────────────→ dentry("home")
    └── d_inode ──────────────→ inode #200
                                  │
                                  └── S_IFDIR

        │ d_subdirs
        ▼

dentry("hello.txt")
    │
    ├── d_parent ─────────────→ dentry("user")
    └── d_inode ──────────────→ inode #1001
                                  │
                                  └── S_IFREG
```

注意这里的目录树是内存中 dentry 的组织关系。

真实的 `struct dentry` 还有**哈希链表**、**子目录链表**等成员，实际实现比这个示意复杂。

另外，<mark style="background:#fff88f">dentry 和 inode 并不要求始终全部驻留内存</mark>。VFS 可以<mark style="background:#fff88f">按需加载和回收缓存对象</mark>。（这里是不是有什么LRU一级缓存？）


###### **打开文件：struct file**

这个结构体实例，表示一个文件被打开后的通道，一般被一个task_struct持有，表示这个进程打开了这个文件，后续可以进行操作，这就是<mark style="background:#fff88f">文件描述符 file description = fd</mark>

但是进程执行：
```
int fd = open("/home/user/hello.txt", O_RDWR);
```

还需要创建一个重要对象：
```
struct file;
```

它表示一次打开的文件实例，也就是内核中的 open file description。
简化来看：
```
struct file {
    struct path f_path;      //文件名
    struct inode *f_inode;   //inode元数据
    const struct file_operations *f_op; //操作方法集合

    loff_t f_pos;                       //当前读写位置

    struct address_space *f_mapping;    //内存缓冲区的页们
};
```

注意，这里只是帮助理解的简化成员示意，并非完整源码定义。


它和 inode 的关系：

```
struct file
    │
    ├── f_path
    │     ├── mnt ──────→ struct mount
    │     └── dentry ───→ dentry("hello.txt")
    │
    ├── f_inode ────────→ inode #1001
    │
    ├── f_op ───────────→ file_operations
    │
    ├── f_pos = 0
    │
    └── f_mapping ──────→ inode->i_mapping
```

这里有几个重要认识：

1. <mark style="background:#fff88f">一个 inode 可以对应多个 struct file</mark>。说明多个进程都可以同时打开同一个文件
2. 同一个文件被不同进程独立 open，可以创建不同的 struct file。
3. `dup()` 或者 `fork()` 等操作可以让多个文件描述符共享同一个 struct file。
4. `f_pos` 记录打开文件实例的**当前读写位置。**

###### **进程的文件描述符表：fdtable**
这个就是每个进程task_struct，用来存放这个进程打开的所有文件的槽位

每个进程都有一个 `task_struct`。
其中有一个成员：
```
struct files_struct *files;
```

它负责管理这个进程打开的文件描述符。
整个关系是：
```
task_struct
    │
    ▼
files_struct
    │
    ▼
fdtable
    │
    ├── fd[0] ──→ struct file A
    │
    ├── fd[1] ──→ struct file B
    │
    ├── fd[2] ──→ struct file C
    │
    └── fd[3] ──→ struct file D
```

假设内核分配的文件描述符为 3，那么：
```
task_struct
    │
    ▼
files_struct
    │
    ▼
fdtable
    │
    └── fd[3] ──→ struct file
                       │
                       ▼
                  dentry("hello.txt")
                       │
                       ▼
                   inode #1001
```

这里一定要区分：

|对象|表示什么|
|---|---|
|fd = 3|一个整数索引|
|fdtable[3]|文件描述符表中的一个槽位|
|struct file|一次打开文件的内核对象|
|dentry|文件名对应的目录项|
|inode|文件本身的元数据对象|

所以，用户程序拿到的 `fd` 不是 inode 编号，也不是 `struct file` 的地址。
它只是当前进程文件描述符表中的一个索引。

###### **文件内容在 DDR 中：Page Cache**
假设：

```
read(fd, buf, 4096);
```

内核需要从文件中读取数据。

如果数据已经存在于 DDR 的 Page Cache 中，就可以直接从缓存读取，不需要访问 SSD。

这里涉及三个重要对象：

- `struct address_space`
- `struct folio`
- `struct page`


每个被打开的文件，**struct file里面都有一个address_space**,它负责管理这个文件在内存中的缓存页。

例如：

```
inode #1001
    │
    ▼
address_space
    │
    ├── i_pages
    │
    └── 缓存索引
          │
          ├── 文件偏移 0
          │       └── folio A
          │
          ├── 文件偏移 4096
          │       └── folio B
          │
          └── 文件偏移 8192
                  └── folio C
```

注意，现代 Linux 使用 XArray 管理这里的缓存索引，不是简单的普通链表。

**folio / page**

假设文件大小为 12KB，系统基础页大小为 4KB。

当文件的三个页面被读入 Page Cache 后：

```
DDR

address_space（inode #1001）
        │
        ▼
    XArray
        │
        ├── index 0 ──→ folio A
        │                  │
        │                  ▼
        │               物理页框 A
        │               0x...0000
        │
        ├── index 1 ──→ folio B
        │                  │
        │                  ▼
        │               物理页框 B
        │               0x...A000
        │
        └── index 2 ──→ folio C
                           │
                           ▼
                        物理页框 C
                        0x...5000
```

这里的物理页框地址仅表示不同物理位置，实际地址由系统分配。

你可以看到：

- 文件的逻辑偏移是连续的。
- DDR 中的物理页框可以是不连续的。
- `address_space` 通过 XArray 管理这些缓存页。


|内存管理|文件系统|
|---|---|
|虚拟地址空间|文件逻辑偏移空间|
|页表|address_space 的缓存索引|
|物理页框|Page Cache 中的 folio/page|
|进程虚拟内存映射|文件数据的内存映射|


###### **文件数据究竟存在哪里？**

例如：

```
文件 hello.txt

磁盘：
┌──────────────────────┐
│ Hello Linux!         │
└──────────────────────┘

DDR：
┌──────────────────────┐
│ folio A              │
│ Hello Linux!         │
└──────────────────────┘
```

DDR 中的 folio 是磁盘文件数据的缓存副本。

如果文件被修改，内核可以先修改 Page Cache 中的数据，<mark style="background:#fff88f">随后通过回写机制写入磁盘</mark>。

因此，<mark style="background:#fff88f">文件系统并不是每次 read/write 都直接操作 SSD</mark>。



![[Pasted image 20261205111748.png|629]]****

![[Pasted image 20261205111844.png]]










#### 设备文件操作的转发流程
![[Pasted image 20261205163956.png|609]]




#### mmap的过程

##### 用户虚拟空间开辟mmap空间
假设用户程序执行：

```
int fd = open("/home/user/hello.txt", O_RDONLY);

void *addr = mmap(
    NULL,
    4096,
    PROT_READ,
    MAP_PRIVATE,
    fd,
    0
);
```

这里的 `mmap()` 会在**当前进程的用户虚拟地址空间**中创建一个 VMA（Virtual Memory Area）。

也就是：

```
struct vm_area_struct
```

它描述一段<mark style="background:#fff88f">连续的虚拟地址范围</mark>。（用户空间）


![[Pasted image 20261205164626.png|585]]


在 x86-64 Linux 上，它通常位于较高地址的用户空间，具体布局受 ASLR、架构和进程配置影响。

所以：

- `mmap()`：建立用户 VA 到**内存物理页**的映射。
- `vmalloc()`：在内核虚拟地址空间分配虚拟连续的内存。
    

两者不是一回事。

![[Pasted image 20261205164738.png|240]]

> 可以看到，这个vm_area_struct，在mm_struct里面，也就是用户虚拟地址空间里面，有一个struct file，这个就是我们内存物理页

例如：

```
struct vm_area_struct
┌──────────────────────────────┐
│ vm_start = 0x7f100000        │
│ vm_end   = 0x7f101000        │
│ vm_pgoff = 0                 │
│ vm_file  ────────────────────┼──→ struct file
│ vm_ops   ────────────────────┼──→ filemap_vm_ops
└──────────────────────────────┘
```



`struct file` 的两个关键成员：
```
struct file {
    struct path f_path;
    struct inode *f_inode;
    struct address_space *f_mapping;
    const struct file_operations *f_op;

    // ...
};
```

其中：
```
file->f_mapping
```

通常指向：
```
file->f_inode->i_mapping
```

也就是说，`struct file` 通过 `f_mapping` 找到这个文件对应的 `address_space`。

而 `address_space` 管理的就是<mark style="background:#fff88f">这个文件在 DDR 中的 Page Cache</mark>。

> 所以每个打开文件的file->address_space，就是所谓的**页缓存**


```
struct file
┌───────────────────────────────┐
│ f_inode ──────────────────────┼────┐
│                               │    │
│ f_mapping ────────────────────┼─┐  │
└───────────────────────────────┘ │  │
                                  │  │
                                  │  ▼
                                  │ struct inode
                                  │ ┌─────────────────────┐
                                  │ │ i_ino = 1001        │
                                  │ │ i_size = 12288      │
                                  │ │                     │
                                  └─┼→ i_mapping          │
                                    └─────────────────────┘
                                               │
                                               ▼
                                    struct address_space
                                    ┌─────────────────────┐
                                    │ host → inode        │
                                    │ i_pages → XArray    │
                                    │ a_ops → 回调接口    │
                                    └─────────────────────┘
```

注意：`file->f_mapping` 和 `inode->i_mapping` 通常指向同一个 `address_space` 实例，不是两个独立的缓存。


这意味着：

**同一个文件无论被多少个进程打开，通常都共享同一份 Page Cache。**

```
进程 A                         进程 B
  │                              │
  ▼                              ▼
struct file A                struct file B
  │                              │
  └──────────┐      ┌────────────┘
             │      │
             ▼      ▼
          同一个 inode
                │
                ▼
          同一个 address_space
                │
                ▼
             XArray
                │
          ┌─────┴─────┐
          ▼           ▼
       folio 0     folio 1
```

<mark style="background:#fff88f">这也是 Linux 文件缓存能够被多个进程共享的重要原因</mark>。


> 页缓存和inode绑定，保证了多个用户打开操作文件，实际上都是对同一个文件，保证了同步




![[Pasted image 20261205165143.png|523]]

---

##### 缺页异常，mmap区域VA映射页缓存（物理内存页）


用户程序执行，<mark style="background:#fff88f">开始真正访问这块页缓存</mark>

```
char c = *((char *)addr);
```

CPU 访问：

```
VA = 0x7f100000
```

但是此时这个 VA 对应的页表项可能还没有建立。
![[Pasted image 20261205165204.png|241]]

所以是靠**缺页异常**，来建立的**VA->页缓存物理页的映射（内存物理页）**

整个过程：
```
CPU 访问 VA
    │
    ▼
Page Fault
    │
    ▼
找到 vm_area_struct
    │
    ├── vm_file
    │      │
    │      ▼
    │   struct file
    │      │
    │      ▼
    │   f_mapping
    │      │
    │      ▼
    │   address_space
    │      │
    │      ▼
    │   XArray
    │      │
    │      ▼
    │   查找对应文件偏移的 folio
    │
    ▼
建立 VA → PA 的页表映射
```

这里干了两件事：
- 缺页异常
	- 检查XArray里面是否已经分配物理页，没有就要分配物理页
- 检查这个物理页块folio，是否有效（内容是否更新）
	- 如果有，就可以直接使用，不需要读取磁盘。
	- **如果没有，就需要从磁盘加载**

##### folio有效性检查


```
文件 hello.txt

文件偏移 0～4095
```

**对应的 Page Cache 中的folio无效**。

那么 Linux 需要从 SSD 读取文件内容。
这里涉及三个层次：

1. 文件系统：文件逻辑偏移对应磁盘上的哪些块？
2. 块层：如何向块设备提交读请求？
3. 设备驱动：如何通过硬件将磁盘数据传输到 DDR？



###### **第一层：文件系统找到磁盘物理块**

文件 inode 中保存了文件数据的存储映射信息。

假设：

```
hello.txt

文件逻辑块：
LBN 0 → 磁盘块 10000
LBN 1 → 磁盘块 10001
LBN 2 → 磁盘块 20000
```

注意：

这里的 LBN 是文件内部的逻辑块编号，磁盘块是文件系统管理的存储块，并不是 DDR 物理页。

文件系统通过 ext4 的块映射机制，将文件逻辑偏移转换成底层块设备上的位置。

现代 ext4 通常使用 extent tree 来管理文件数据块的映射。


###### **申请 DDR 物理页，提交磁盘读请求给块层**


假设 Page Cache 需要缓存文件偏移 0～4095。

内核通过页分配机制分配一个物理页：

```
DDR

物理页框 PA = 0x80000000

┌──────────────────────────────┐
│ folio                        │
│                              │
│ Page Cache 数据区域          │
│                              │
│ 尚未填充文件内容              │
└──────────────────────────────┘
```

然后，文件系统通过相应的读数据接口，把这个 folio 交给块层。

在传统的缓冲 I/O 路径中，通常涉及：

```
struct bio;
```

它描述一次块设备 I/O 请求。

简化理解：

```
bio
┌──────────────────────────────┐
│ bi_bdev  = 对应块设备        │
│ bi_iter  = 读取范围           │
│ bi_io_vec = DDR 缓冲区       │
│                              │
│ DDR PA = 0x80000000          │
│ 长度 = 4096                  │
└──────────────────────────────┘
```

注意：`bio` 可以包含多个物理内存段，并不一定只有一个物理页。



###### **第三层：SSD 控制器把数据写入 DDR**

随后，**块层**将请求交给对应的**块设备驱动**。

以 NVMe SSD 为例：

```
Linux 文件系统
      │
      ▼
块层（Block Layer）
      │
      ▼
NVMe 驱动
      │
      ▼
NVMe 控制器 （看来也是个总线主设备）
      │
      │ DMA
      ▼
DDR 物理页框
PA = 0x80000000
```

这里非常重要：

**SSD 并不是通过 CPU 把数据逐字节复制到 DDR，而通常是通过 DMA 将数据传输到内核提供的内存缓冲区。**

具体由 **NVMe 控制器执行数据传输**，**驱动负责准备和管理 I/O 请求、DMA 映射以及完成处理**。

数据读取完成之后：

```
DDR：Page Cache

物理页框 PA = 0x80000000

┌──────────────────────────────┐
│ Hello Linux!                 │
│                              │
│ 文件的实际内容               │
└──────────────────────────────┘
```

此时 folio 中已经有了磁盘文件的数据。

文件系统完成相应的读取操作，并通知缺页处理路径数据已经可用。



##### 完成
最终：

```
进程 A

VA 0x7f100000
       │
       ▼
    MMU 查页表
       │
       ▼
PA 0x80000000
       │
       ▼
DDR Page Cache
       │
       ▼
"Hello Linux!"
```

此时 CPU 再次执行：

```
char c = *((char *)addr);
```

就可以直接通过 MMU 完成地址转换，读取 DDR 中的数据，不需要再经过文件系统和 SSD。

如果后续访问同一个 VA，且页表映射仍然有效，就不会再次发生缺页异常。


##### page cache的内容写回磁盘

对于 `MAP_SHARED`，修改文件映射中的数据后，通常会使对应 Page Cache folio 变脏（Dirty）。

内核通过回写机制将脏页写入磁盘。

大致过程：

```
用户程序修改 mmap 区域
          │
          ▼
     Page Cache
          │
          ▼
       Dirty
          │
          ▼
    Writeback
          │
          ▼
    文件系统映射
          │
          ▼
        bio
          │
          ▼
    块设备驱动
          │
          ▼
        SSD
```

如果需要主动要求同步，可以使用：

```
msync(addr, length, MS_SYNC);
```

注意，`munmap()` 本身**不保证**所有修改已经同步持久化到磁盘。


---


##### dcache/icache的缓存内容

这两个就可以理解为是分别占用内存的一块数据结构，他们并没有完整缓存完整的文件树，而是动态进行更新的

我们以cd / ls 来看看

因为 `cd` 和 `ls` 恰好涉及 VFS 的两种不同工作：

- `cd`：进行路径解析，找到目标目录，并更新进程的当前工作目录。
- `ls`：读取目录文件的数据，获取目录中保存的文件名列表。

**最重要的一个区别：执行** `ls` **并不意味着 VFS 会把目录下所有文件的 dentry 和 inode 全部加载到 DDR。**

我们用一个具体例子，从内存缓存的变化来理解。

磁盘上有：

```
/
└── home/
    └── user/
        ├── hello.txt
        ├── test.txt
        ├── images/
        │   └── a.jpg
        └── code/
            └── main.c
```

假设最开始，这些目录和文件都没有被访问过，dcache 和 icache 中没有它们的缓存（暂时忽略根目录等启动阶段已经建立的缓存）。

**执行 cd /home/user**

首先要明确：`cd` 通常是 Shell 内置命令，不会启动一个新的进程，而是 Shell 自己调用：

```
chdir("/home/user");
```

内核大致执行以下工作。

内核需要从当前进程的根目录开始，逐级解析：

```
/home/user
```

首先查找 `/`，然后查找 `home`，最后查找 `user`。

假设这几个目录项都没有缓存，那么就需要调用底层文件系统的 `lookup()` 操作。

例如 ext4：

```
路径查找
    │
    ▼
查找 dentry("/")
    │
    ▼
查找 dentry("home")
    │
    ├── dcache 未命中
    │
    ▼
ext4_lookup()
    │
    ▼
读取父目录的目录记录
    │
    ▼
找到 home 对应的 inode 编号
    │
    ▼
加载 /home 对应的 inode
    │
    ▼
创建 dentry("home")
```

然后继续查找 `user`，过程类似。

![[Pasted image 20261205195315.png|616]]










**执行 ls**

现在 Shell 已经位于 `/home/user`。

执行：

```
ls
```

这里发生的事情与 `cd` 不一样。

`ls` 通常会：

1. 打开当前目录。
2. 调用 `getdents64()` 系统调用读取目录内容。
3. 将目录中的文件名列表返回给用户空间。
4. 根据需要进一步查询文件属性。

例如：

```
int fd = open(".", O_RDONLY | O_DIRECTORY);
```

VFS 根据当前进程的 `fs_struct->pwd` 找到当前目录。

然后创建一个 `struct file` 实例：

```
进程
 │
 ▼
fs_struct
 │
 ▼
pwd = /home/user
 │
 ▼
struct path
 ├── mnt
 └── dentry("user")
       │
       ▼
     inode #200
       │
       ▼
struct file
 ├── f_path
 ├── f_inode
 └── f_op
```

这里的 `struct file` 表示本次打开的目录实例。

接下来：

```
getdents64(fd, buffer, sizeof(buffer));
```

内核会通过 VFS 的目录读取接口，最终调用具体文件系统的目录遍历实现。

以 ext4 为例，主要涉及：

```
getdents64
    │
    ▼
iterate_dir()
    │
    ▼
file->f_op->iterate_shared()
    │
    ▼
ext4_readdir()
    │
    ▼
读取目录文件的数据
```

这里有一个非常重要的认识：

**目录本身也是文件，因此读取目录，就是读取目录文件的数据。**

例如，`/home/user` 对应的目录文件，其磁盘数据中有：

|文件名|inode 编号|类型|
|---|---|---|
|hello.txt|1001|普通文件|
|test.txt|1002|普通文件|
|images|1003|目录|
|code|1004|目录|

ext4 遍历这些目录记录，将文件名、inode 编号、文件类型等信息填充到用户空间的 `linux_dirent64` 结构中。

例如：

```
struct linux_dirent64 {
    ino64_t        d_ino;
    off64_t        d_off;
    unsigned short d_reclen;
    unsigned char  d_type;
    char           d_name[];
};
```

所以，`ls` 可以直接拿到文件名列表。

**这里有一个关键细节：ls 不一定创建所有子文件的 dentry 和 inode**

假设读取 `/home/user` 目录文件时，内核获得了：

```
hello.txt
test.txt
images
code
```

这并不意味着内核已经为这四个文件分别创建了：

```
struct dentry;
struct inode;
```

因为 ext4 的目录遍历可以直接从目录文件的数据中读取目录记录，并把记录返回给用户空间。

它不需要为了返回每一个文件名，都先创建一个 VFS dentry 和 inode。


![[Pasted image 20261205195522.png|605]]






### procfs, sysfs, 设备文件系统

下面来看看几个特殊的文件子系统

**VFS 不仅可以管理磁盘上的文件系统，还可以把内核中的数据结构、进程状态、设备硬件抽象成文件，让用户空间通过统一的文件接口访问它们。**

你之前学习的 ext4 是典型的磁盘文件系统，而：

- `procfs`：把**进程信息**和**部分内核信息**组织成文件。
- `sysfs`：把**内核设备模型**中的**对象**和**属性**组织成文件。
- `devtmpfs`：在 `/dev` 下提供设备节点，让用户空间通过文件接口访问设备。
    

它们都接入 VFS，但底层实现方式不一样。

![[Pasted image 20261205200117.png|512]]


这里先纠正一个容易混淆的概念：

**伪文件系统和内存文件系统不是一回事。**

例如：

- tmpfs：真的在内存中存储文件内容。
- **procfs**：**文件内容通常由内核根据当前运行状态动态生成**。
- **sysfs**：**文件内容通常由内核对象的属性回调动态生成**。

它们都可能使用 DDR，但数据组织和生命周期完全不同。






#### **procfs：把进程和内核信息变成文件**
先看我们平时经常使用的：

```
ls /proc
```

你会看到：

```
/proc
├── 1
├── 2
├── 1000
├── 1024
├── cpuinfo
├── meminfo
├── mounts
├── uptime
└── ...
```

你可能会有一个疑问：

这些文件究竟存在哪里？


例如：

```
cat /proc/meminfo
```

它显示：

```
MemTotal:       ...
MemFree:        ...
MemAvailable:   ...
Buffers:        ...
Cached:         ...
```

难道内核真的在 DDR 中创建了一个 `/proc/meminfo` 文件，然后把这些信息写进去吗？

**不是。**

`/proc/meminfo` 本质上是一个由 procfs 提供的**虚拟文件接口**。

当用户执行：

```
read(fd, buf, size);
```

内核调用 procfs 对应的**读取回调**，根据当前系统内存管理状态生成文本内容，再返回给用户。


例如 `/proc/meminfo`：

```
用户进程
    │
    ▼
open("/proc/meminfo")
    │
    ▼
VFS
    │
    ▼
procfs
    │
    ▼
proc 文件对应的 file_operations
    │
    ▼
内核回调函数
    │
    ├── 获取内存管理统计
    ├── 获取物理内存统计
    └── 格式化为文本
    │
    ▼
copy_to_user()
    │
    ▼
用户空间
```

> 所以类似一个纯软的驱动一样

这里有一个重要区别：

ext4 的读取过程是：

```
read()
  ↓
VFS
  ↓
ext4
  ↓
Page Cache / 磁盘 I/O
  ↓
文件数据
```

而 procfs 的读取过程是：

```
read()
  ↓
VFS
  ↓
procfs
  ↓
内核回调函数
  ↓
动态生成文本
```

procfs 不需要先从磁盘加载文件内容。












































---

## 旧


###  Unix 文件系统是分层存储结构

第二段提到：

> 从本质上讲文件系统是特殊的数据分层存储结构，它包含文件、目录和相关的控制信息。

这里其实包含两个层面的组织关系。

第一层是用户看到的目录树：

```
/
├── bin/
├── home/
│   └── user/
│       └── hello.txt
└── etc/
```

第二层是具体文件系统内部的数据结构：

```
ext2 文件系统
│
├── Superblock
│
├── Block Group
│   ├── Block Bitmap
│   ├── Inode Bitmap
│   ├── Inode Table
│   │   ├── inode 2   （根目录）
│   │   ├── inode 100 （hello.txt）
│   │   └── ...
│   └── Data Blocks
│
└── 更多 Block Group
```

**第一层解决文件如何被用户命名和组织的问题，第二层解决文件如何被实际存储和管理的问题。**

这也是为什么 Unix 文件系统会区分目录项和 inode。


### 磁盘上的文件系统的超级块 superblock

文件系统的控制信息存储在超级块中，超级块是一种包含文件系统信息的数据结构。

超级块与普通 inode 不一样。
- inode 描述一个文件。
- Superblock 描述整个文件系统。

例如 ext2 磁盘上的 Superblock 包含：

```
       ext2 Superblock
┌────────────────────────────┐
│ inode 总数量               │
│ 数据块总数量               │
│ 空闲数据块数量             │
│ 空闲 inode 数量            │
│ 每组数据块数量             │
│ 文件系统块大小相关参数     │
│ 文件系统状态               │
│ 文件系统 UUID              │
│ ...                        │
└────────────────────────────┘
```

假设一个 ext2 文件系统有：

```
总数据块：100000
已分配：  60000
空闲：    40000
```

文件系统需要知道这些全局信息，才能管理整个存储空间。

所以超级块就是整个文件系统的全局元数据。

注意：**磁盘上的 ext2 Superblock，与 VFS 的内存** `struct super_block` **不是同一个对象。**

前者是磁盘上的持久化结构，后者是 Linux 内核挂载文件系统后创建和维护的内存对象。



### VFS 的4个主要对象

- **超级块对象**
	- 代表一个具体的已安装文件系统
- **inode对象**
	- 代表一个具体文件
- **目录项对象**
	- 代表一个目录项
- **文件对象**
	- 代表由进程打开的文件


- **操作对象**：
	- super_operations 对象
		- 包括内核针对特定**文件系统**所能调用的方法
		- write_inode(), sync_fs()
	- inode_operations 对象
		- 包括内核对**特定文件**所能调用的方法
		- create(), link()
	- dentry_operations对象
		- 包括内核针对**目录文件**所能调用的方法
		- d_compare(), d_delete()
	- file_operations对象
		- 包括对**进程已打开的文件**的操作
		- read(), write()

> 操作对象，本质是一个结构体指针，指向的结构体里面，包含了**操作其父对象**的**函数指针**， 之所以仅仅为函数指针，就是因为VFS并不具体实现这些操作，他这些操作仅仅只是对底层的各个实体文件系统的各个接口的一个抽象封装


### 磁盘超级块对象与 VFS 超级块对象

磁盘超级块，就是磁盘开头用来记录整个磁盘文件的组织信息（也就是磁盘这边的文件系统信息）
VFS超级块，就是在内存里面维护一个从这个磁盘里面读出来的超级块的内存实例，方便内核操作

```txt
                 SSD / HDD
┌─────────────────────────────────────────┐
│              ext4 文件系统              │
│                                         │
│  ext4 Superblock（持久化）              │
│  ┌───────────────────────────────────┐  │
│  │ s_inodes_count                    │  │
│  │ s_blocks_count_lo                 │  │
│  │ s_free_blocks_count_lo            │  │
│  │ s_log_block_size                  │  │
│  │ ...                               │  │
│  └───────────────────────────────────┘  │
└───────────────────┬─────────────────────┘
                    │
              挂载时读取
                    │
                    ▼
                 DDR
┌─────────────────────────────────────────┐
│              Linux 内核                 │
│                                         │
│  struct super_block                    │
│  ┌───────────────────────────────────┐  │
│  │ s_blocksize                        │  │
│  │ s_maxbytes                         │  │
│  │ s_type                             │  │
│  │ s_op                               │  │
│  │ s_fs_info ──────────────┐          │  │
│  └─────────────────────────┼─────────┘  │
│                            │            │
│                            ▼            │
│                 struct ext4_sb_info     │
│                 ┌────────────────────┐  │
│                 │ s_es ───────────┐   │  │
│                 │ ext4 私有状态   │   │  │
│                 └─────────────────┼──┘  │
│                                   │     │
│                                   ▼     │
│                      ext4_super_block   │
│                      的内存表示         │
└─────────────────────────────────────────┘
```

这里实际上有三个关键结构体：

|结构体|作用|
|---|---|
|`struct ext4_super_block`|定义 ext4 磁盘超级块的格式|
|`struct super_block`|VFS 维护的通用超级块对象|
|`struct ext4_sb_info`|ext4 文件系统在内存中的私有管理信息|
其中：

```
struct super_block {
    // 省略其他成员
    unsigned long s_blocksize;
    const struct super_operations *s_op;
    void *s_fs_info;
};
```

`s_fs_info` 指向 ext4 私有的 `ext4_sb_info`。

而 `ext4_sb_info` 中的 `s_es` **指向磁盘超级块数据在内存中的表示**。

因此，**VFS 超级块不只是简单复制磁盘数据**，还包含：

- 文件系统类型。
- 文件系统操作函数表。
- 挂载后的运行状态。
- 文件系统私有管理对象的指针。
- VFS 需要的其他管理信息。

#### VFS的超级块实例的构造流程
以 ext4 挂载为例，可以简化为：

```
mount("/dev/sdb1", "/mnt", "ext4", ...)
                  │
                  ▼
           VFS 挂载流程
                  │
                  ▼
        ext4_get_tree()
                  │
                  ▼
         get_tree_bdev()
                  │
                  ▼
      获取/创建 struct super_block
                  │
                  ▼
           ext4_fill_super()
                  │
          ┌───────┴────────┐
          ▼                ▼
   读取磁盘超级块      分配 ext4_sb_info
          │                │
          └───────┬────────┘
                  ▼
       初始化 VFS super_block
                  │
                  ▼
      设置文件系统操作函数表
                  │
                  ▼
            完成挂载
```

这是一条简化的现代 Linux ext4 挂载路径，实际还涉及块设备打开、文件系统验证、根 inode 构建、错误处理等步骤。

注意，VFS 的通用 `super_block` 实例通常由 **VFS 基础设施分配**，而 **ext4 负责填充与具体文件系统有关的信息**。


#### 超级块的修改调用流程

**不会因为修改了** `struct super_block` **就自动把整个对象写入磁盘。**

因为内存结构体与磁盘结构体根本不是相同的格式。

例如，`struct super_block` 中的函数指针 `s_op`，只在内核运行期间有意义，不可能写入 ext4 的磁盘超级块。
实际流程是：

```
文件系统运行期间
        │
        ▼
修改相关内存状态
        │
        ▼
ext4 根据需要执行元数据更新
        │
        ▼
通过日志、写回等机制
        │
        ▼
更新磁盘上的持久化元数据
```

因此，也不能认为内存超级块中的所有状态都必须持久化。





但对于 `tmpfs`、`procfs` 等虚拟文件系统：

**它们也有 VFS** `struct super_block` **实例，却不一定存在对应的磁盘物理超级块。**

这进一步说明：VFS 超级块本质是 Linux 内核对一个文件系统实例的通用管理对象，而不是磁盘超级块的简单缓存。

**最终你可以这样记忆：**

- **磁盘** `ext4_super_block`：持久化的文件系统元数据。
- **内存** `ext4_sb_info`：ext4 自己维护的文件系统运行时管理信息。
- **内存** `super_block`：VFS 维护的统一文件系统管理对象。





### 索引节点对象

```txt
                         DDR
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│  一、VFS 超级块对象                                           │
│                                                              │
│  0xffff900000000000                                          │
│  ┌─────────────────────────────────────┐                     │
│  │ struct super_block                  │                     │
│  │                                     │                     │
│  │ s_type    ──> ext4_fs_type          │                     │
│  │ s_op      ──> super_operations      │                     │
│  │ s_fs_info ──> ext4_sb_info          │                     │
│  └─────────────────────────────────────┘                     │
│                                                              │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  二、Dentry Cache：目录项对象                                 │
│                                                              │
│  dentry("/")                                                  │
│       │                                                      │
│       └── d_inode ───────────────> inode("/")                │
│       │                                                      │
│       ▼                                                      │
│  dentry("home")                                               │
│       │                                                      │
│       ├── d_parent ──────────────> dentry("/")               │
│       └── d_inode ───────────────> inode("home")             │
│       │                                                      │
│       ▼                                                      │
│  dentry("user")                                               │
│       │                                                      │
│       ├── d_parent ──────────────> dentry("home")            │
│       └── d_inode ───────────────> inode("user")             │
│       │                                                      │
│       ├───────────────┬────────────────┐                     │
│       ▼               ▼                ▼                     │
│  dentry("a.txt") dentry("b.txt") dentry("docs")              │
│       │               │                │                     │
│       │               │                │                     │
│       ▼               ▼                ▼                     │
│  inode(a.txt)    inode(b.txt)     inode(docs)                │
│                                        │                     │
│                                        ▼                     │
│                                  dentry("c.txt")             │
│                                        │                     │
│                                        ▼                     │
│                                   inode(c.txt)               │
│                                                              │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  三、Inode Cache：内存中的 inode 对象                         │
│                                                              │
│  inode("/")                                                  │
│  inode("home")                                               │
│  inode("user")                                               │
│  inode("a.txt")                                              │
│  inode("b.txt")                                              │
│  inode("docs")                                               │
│  inode("c.txt")                                              │
│                                                              │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  四、文件数据：Page Cache                                     │
│                                                              │
│  a.txt ──> Page Cache ──> "文件 A 的实际内容"                 │
│  b.txt ──> Page Cache ──> "文件 B 的实际内容"                 │
│  c.txt ──> Page Cache ──> "文件 C 的实际内容"                 │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```


---


# 块IO层

先定位一下，所谓块IO层，其实就是块设备子系统，上对接具体的文件子系统，下对接块设备驱动

## 概念梳理

1. **磁盘扇区**
	1. 磁盘管理的最小单元，假设是512B
2. **磁盘文件系统块**
	1. 磁盘上文件系统用来读写使用的单位，假设是1KB
3. **内存物理页**
	1. 这个就是struct page, 4KB
4. **内存块缓冲区**
	1. 这个就是磁盘文件系统块在内存中的对应存储空间，1KB

另外还有之前VFS中的概念
- struct file
	- f_mapping = 页缓冲区
		- folio，也就是一小个页组
			- struct page

一个进程task_struct，他打开的page cache，实际上就是一组struct page串起来的链表。所谓folio，其实就是物理上相近的page的一个称呼，所以page cache也可以看成是folio的链表。这是**VFS层的对page cache的管理视角**。



之后操作访问，比如open，read，其实就是开始下放到具体的文件子系统，比如EXT4，这个时候就会去使用这些page cache了，但是我们使用肯定不是一口气就写满一页，前面也说了，文件系统读写单位是块，也就是块缓冲区。

所以在page cache的folio, page之上，又建立了一层更细致的封装，这个就是**bio_vec，用来实现块缓冲区的链表层**。

> 新版本的是使用bio的，旧版本是仅使用struct buffer_head，来作为块缓冲区的管理元数据的

**struct buffer_head**就是这老版本的每个内存块缓冲区的管理元数据。

`buffer_head` 就是描述某个块缓冲区的内核管理对象。

它需要记录：
- 这段缓冲区在 DDR 中的位置。
- 这段缓冲区的大小。
- 这段缓冲区对应哪个块设备。
- 这段缓冲区对应磁盘上的哪个块。
- 缓冲区中的数据是否有效、是否被修改。

简化结构如下：

```
struct buffer_head {
    unsigned long b_state;

    struct buffer_head *b_this_page;
    struct page *b_page;

    sector_t b_blocknr;
    size_t b_size;
    char *b_data;

    struct block_device *b_bdev;

    // ...
};
```

这里使用传统的 `b_page` 成员形式讲解，较新内核也提供 folio 相关成员和接口。

![[Pasted image 20261207095431.png|339]]


---

## 块IO层的输入：bio

前面讲了块IO层，如何来描述页缓存，那么我们如果想要使用这些块缓冲区，**如何来读写操作他们呢？**这就是bio的作用了

所谓bio，就是一次读写操作的提交，由**文件子系统 -> 块IO层**

假设 ext4 已经知道：

```
SSD Block 100 → DDR PA 0x90000000
SSD Block 101 → DDR PA 0x90000400
```

那么现在 ext4 需要通知块 I/O 子系统：

> 请帮我把指定块设备上的指定位置的数据，读取到指定的 DDR 内存位置。

这个任务至少需要描述以下信息：

|信息|示例|
|---|---|
|操作类型|READ|
|目标块设备|NVMe SSD|
|磁盘起始扇区|Sector 200|
|传输大小|2048 B|
|DDR 缓冲区|PA 0x90000000 开始的 2048 B|
|完成回调|数据读取完成后调用哪个函数|

Linux 将这种 I/O 操作封装成一个 `struct bio` 实例。

**bio 是上层向块 I/O 子系统提交的块 I/O 操作描述对象。**



简化结构如下：

```
struct bio {
    struct bio *bi_next;
    struct block_device *bi_bdev;
    blk_opf_t bi_opf;
    struct bvec_iter bi_iter;
    unsigned short bi_vcnt;
    struct bio_vec *bi_io_vec;
    bio_end_io_t *bi_end_io;
    void *bi_private;
    // ...
};
```

|成员|作用|
|---|---|
|`bi_next`|关联其他 bio|
|`bi_bdev`|要访问的块设备|
|`bi_opf`|读写类型及操作标志|
|`bi_iter`|磁盘起始扇区、剩余长度及向量遍历状态|
|`bi_vcnt`|I/O 向量数量|
|`bi_io_vec`|I/O 向量数组|
|`bi_end_io`|I/O 完成回调|
|`bi_private`|提交者的私有上下文|

里面的关键数据，其实就是我们上面提到的，bi_io_vec，也就是IO向量了，也就是**块缓冲区的链表**


```
struct bio_vec {
    struct page *bv_page;
    unsigned int bv_len;
    unsigned int bv_offset;
};
```

三个成员就可以描述一段物理内存：

- `bv_page`：缓冲区起始页的描述实例。
- `bv_offset`：缓冲区相对于起始页的偏移。
- `bv_len`：缓冲区的字节长度。

例如：
```
struct bio_vec vec[2] = {
    {
        .bv_page   = page_A,
        .bv_offset = 0,
        .bv_len    = 4096,
    },
    {
        .bv_page   = page_B,
        .bv_offset = 0,
        .bv_len    = 4096,
    },
};
```

这样就能够描述两段物理地址不连续的缓冲区。

**这种方式也称为 Scatter-Gather（分散聚集）I/O**。

> 注意，这里我们通过bio_vec的设计，可以让一个bio，来操作一块分散的内存块缓冲区链表，如果对应磁盘的对应的文件系统块，如果他们是不连续的，**我们一般仅用一个bio来操作一块连续的磁盘文件系统块**。


这样的好处是，文件子系统负责封装bio操作，然后交给块IO层。bio 把 I/O 操作本身抽象出来。

```
文件系统 / Direct I/O / 其他提交者
                │
                ▼
            struct bio
                │
                ▼
          bio_vec 数组
                │
       ┌────────┼────────┐
       ▼        ▼        ▼
     page A   page B   page C
```

这样，**块层就不需要知道上层是如何组织文件缓存的**，也不要求必须存在 `buffer_head`。

反正块IO层就负责调度管理bio操作就行了

![[Pasted image 20261207101151.png|394]]


## 块IO层的输出：request

我们块IO层，接收到各个并发提交的bio后，肯定是需要进行调度的。所以最后的调度结果，肯定是塞给块设备驱动，进行执行。这个调度结果，也就是**request**

假设三个不同进程同时访问 SSD。

文件系统分别提交了三个 bio：
```
bio A：读取 Sector 200～203
bio B：读取 Sector 204～207
bio C：读取 Sector 1000～1003
```

对于块设备而言，A 和 B 的磁盘访问位置是相邻的。

那么块 I/O 子系统就可以尝试把这两个操作合并成一个更大的硬件请求。

```
合并之前：

bio A → Sector 200～203
bio B → Sector 204～207

合并之后：

request A → Sector 200～207
              │
              ├── bio A
              └── bio B
```

因此：

**bio 是上层提交给块层的 I/O 操作单位，而 request 是块层组织后交给典型请求型块设备驱动的 I/O 请求单位。**

一个 request 可以关联一个或多个 bio

---
下面看一下struct request的定义

```
struct request {
    struct request_queue *q;

    struct blk_mq_ctx *mq_ctx;
    struct blk_mq_hw_ctx *mq_hctx;

    struct bio *bio;
    struct bio *biotail;

    blk_opf_t cmd_flags;

    sector_t __sector;
    unsigned int __data_len;

    int tag;

    // ...
};
```

| 成员           | 含义        |
| ------------ | --------- |
| `q`          | 所属块设备请求队列 |
| `bio`        | bio 链表的头部 |
| `biotail`    | bio 链表的尾部 |
| `__sector`   | 请求的起始扇区   |
| `__data_len` | 请求的数据长度   |
| `tag`        | 请求标识      |
| `mq_ctx`     | 软件队列上下文   |
| `mq_hctx`    | 硬件分发队列上下文 |

### 上下文
这里先来解释一下，上下文，是什么意思，所谓上下文，其实就是运行时环境，运行时信息

这里的「上下文（Context）」并不是指一个队列，而是指**为了管理某项功能或执行某项任务，内核所维护的一组相关的运行时信息。**

在 C 语言中，通常就是一个包含各种管理成员的结构体实例。

你可以把上下文理解成一个**管理环境**

实际上，你之前学习的 Linux 内核中，已经遇到过很多类似的概念。

|上下文|管理实例|保存的信息|
|---|---|---|
|进程上下文|`task_struct` 等|进程状态、调度信息、执行环境|
|内存上下文|`mm_struct`|页表、VMA、地址空间信息|
|文件系统上下文|`fs_struct`|根目录、当前工作目录|
|软件队列上下文|`blk_mq_ctx`|软件请求队列及相关管理信息|
|硬件队列上下文|`blk_mq_hw_ctx`|硬件分发队列及相关管理信息|

Context 并不是一种特定的数据结构，也不是一种特殊的内核机制，只是一种描述性的命名。

例如，**如果让你自己设计一个队列管理子系统**，你可能会这样定义：

```
struct queue_context {
    struct list_head queue;
    spinlock_t lock;

    unsigned int queue_id;
    unsigned int pending_count;

    void *private_data;
};
```

这里：

- `queue` 才是真正的队列。
- `lock` 负责并发保护。
- `queue_id` 标识队列。
- `pending_count` 记录队列状态。
- `private_data` 保存私有信息。

整个 `struct queue_context` 实例就可以称为一个队列上下文。

---

**那我们现在再回头看看我们的硬件队列/软件队列上下文**


### 软件队列上下文 **blk_mq_ctx**

所谓软件队列，其实就是每个cpu，每个hart一个单独的队列，给他提交任务，叫做**blk-mq 的请求队列**

其结构体可以简化为：

```c
struct blk_mq_ctx {
    spinlock_t lock;    //锁
    struct list_head rq_lists[HCTX_MAX_TYPES]; //等待处理的request链表
    unsigned int cpu;   //hart组 id
    struct blk_mq_hw_ctx *hctxs[HCTX_MAX_TYPES]; //关联的硬件队列上下文
    struct request_queue *queue;                 //软件队列本体

    // ...
};
```

这里省略了部分成员，具体定义随内核版本有所变化。

| 成员         | 作用                       |
| ---------- | ------------------------ |
| `lock`     | 保护软件请求队列                 |
| `rq_lists` | 等待处理的 request 链表         |
| `cpu`      | 所属 CPU 编号                |
| `hctxs`    | 关联的硬件队列上下文               |
| `queue`    | **所属的 request_queue 实例** |
这里**每个 CPU 都拥有对应的软件队列管理实例**。
这样做的目的，**是避免所有 CPU 提交 I/O 时，都竞争同一个全局请求队列的锁**。


### 硬件分发队列上下文 **blk_mq_hw_ctx**

硬件队列上下文也是一个普通的内核结构体实例。

它负责管理一组面向设备驱动的请求分发资源。

```c
struct blk_mq_hw_ctx {
    spinlock_t lock;
    struct list_head dispatch;
    struct request_queue *queue; //队列本体
    struct blk_mq_tags *tags;    
    struct blk_mq_ctx **ctxs;    //关联的软件上下文
    unsigned int nr_ctx;
    void *driver_data;

    // ...
};
```

| 成员            | 作用                |
| ------------- | ----------------- |
| `dispatch`    | 等待重新或继续分发的请求链表    |
| `tags`        | 管理请求标识和请求槽位等资源    |
| `ctxs`        | 关联的软件队列上下文        |
| `nr_ctx`      | 关联的软件上下文数量        |
| `driver_data` | 驱动私有管理实例          |
| `queue`       | 所属的 request_queue |

`struct blk_mq_hw_ctx` **仍然是 DDR 中的软件管理实例**。

<mark style="background:#fff88f">它之所以叫硬件队列上下文，是因为它面向底层驱动的请求分发队列。</mark>


![[Pasted image 20261207102834.png|447]]


上面三个层次都有 DDR 中的管理实例，但只有最下面 NVMe 的 Submission Queue、Completion Queue 是供控制器直接参与访问的硬件通信队列。


### **完整的对象层次关系**

```
struct request_queue 实例
│
├── 软件队列上下文
│   ├── blk_mq_ctx 0
│   │   └── rq_lists
│   ├── blk_mq_ctx 1
│   │   └── rq_lists
│   ├── blk_mq_ctx 2
│   │   └── rq_lists
│   └── blk_mq_ctx 3
│       └── rq_lists
│
├── 硬件队列上下文
│   ├── blk_mq_hw_ctx 0
│   │   ├── dispatch
│   │   ├── tags
│   │   └── driver_data
│   │
│   └── blk_mq_hw_ctx 1
│       ├── dispatch
│       ├── tags
│       └── driver_data
│
├── I/O 调度器实例
│
├── 设备队列限制参数
│
└── mq_ops → 驱动操作函数表
```


![[Pasted image 20261207103042.png|399]]

这里涉及两个重要的管理实例：

- `struct blk_mq_ctx`：软件队列上下文，通常按 CPU 组织。
- `struct blk_mq_hw_ctx`：硬件分发队列上下文。

`request_queue` 负责关联这些管理实例，而不再仅仅代表一条简单的请求链表。

现代块层还支持直接分发，并非所有请求都必须完整经过软件等待队列



## IO调度程序

前面只是讲了如何从bio->request的分发构造，下面看看调度

假设现在块层有五个 request 等待处理：

```
Request A：读取 Sector 8000
Request B：读取 Sector 1000
Request C：读取 Sector 5000
Request D：读取 Sector 1004
Request E：读取 Sector 2000
```

请求到达顺序并不一定是最适合硬件执行的顺序。

尤其是机械硬盘，如果读写顺序频繁跳跃，就会导致额外的磁头移动时间。

![[Pasted image 20261207103159.png|357]]

**I/O 调度程序主要考虑**：

- 相邻请求合并。
- 请求执行顺序。
- 减少请求等待时间。
- 防止某些请求长期得不到处理。
- 提高设备吞吐量。
- 不同进程之间的 I/O 公平性。

 **I/O 调度程序在 DDR 中是什么？**

它本质上是内核代码加上对应的运行时管理实例。
例如：
```
DDR

内核 .text 区域
┌────────────────────────────────┐
│ I/O 调度算法的函数代码         │
│                                │
│ 插入请求                       │
│ 合并请求                       │
│ 分发请求                       │
└────────────────────────────────┘


内核静态数据区域
┌────────────────────────────────┐
│ 调度算法的类型及操作接口表     │
│                                │
│ struct elevator_type 等        │
└────────────────────────────────┘


动态分配区域
┌────────────────────────────────┐
│ struct elevator_queue 实例     │
│                                │
│ 调度算法类型                   │
│ elevator_data                  │
└────────────────────────────────┘

┌────────────────────────────────┐
│ 具体调度算法的私有管理实例     │
│                                │
│ 等待请求链表                   │
│ 排序树                         │
│ 统计信息                       │
│ 时间限制                       │
└────────────────────────────────┘
```

例如 `mq-deadline` 可以维护用于排序和处理请求超时的相关数据结构。

调度程序同样不是把 I/O 数据存储起来，而是管理 `struct request` 实例。


![[Pasted image 20261207103317.png|439]]

你可以在自己的 Ubuntu 上执行：

```
cat /sys/block/nvme0n1/queue/scheduler
```

例如可能输出：

```
[none] mq-deadline
```

方括号表示当前正在使用的调度策略。

对于高速 NVMe SSD，减少软件调度开销通常比单纯按照扇区排序更有意义。

# 完整磁盘读写流程
---
VFS

假设用户执行：

```
int fd = open("/home/user/hello.txt", O_RDONLY);

read(fd, buf, 4096);
```

我们按照时间顺序观察 DDR 中的变化。

## **Step 1：VFS 找到文件的 Page Cache**

```
struct file
    │
    └── f_mapping
          │
          ▼
    struct address_space
          │
          └── i_pages[0] = NULL
```

发现所需的文件数据尚未缓存在 DDR 中。

## **Step 2：分配物理页**

通过内存管理子系统分配一个 4 KiB 物理页。

```
PA 0x90000000
┌───────────────────────────────┐
│ 已分配的物理页                │
│                               │
│ 尚未填充有效文件数据          │
└───────────────────────────────┘
PA 0x90001000
```

并将对应的 folio 加入 `address_space.i_pages`。

此时：

```
PG_uptodate = 0
```

---
EXT4
## **Step 3：ext4 确定磁盘块位置**

ext4 根据 inode 中的 extent 等信息得到：

```
文件逻辑块 0 → 磁盘 Block 100
文件逻辑块 1 → 磁盘 Block 101
文件逻辑块 2 → 磁盘 Block 500
文件逻辑块 3 → 磁盘 Block 501
```

如果采用 buffer_head 路径，可以建立四个 buffer_head 实例，描述四段缓冲区。

## **Step 4：构造 bio**

由于磁盘上的四个块分成两个连续区间，可以构造两个 bio。

```
bio A
    operation = READ
    sector    = 200
    size      = 2048
    vec:
        page   = page_A
        offset = 0
        len    = 2048


bio B
    operation = READ
    sector    = 1000
    size      = 2048
    vec:
        page   = page_A
        offset = 2048
        len    = 2048
```

然后向块层提交：

```
submit_bio(bio_A);
submit_bio(bio_B);
```

这就是文件系统接入块 I/O 子系统的典型入口之一。

---
块IO层

## **Step 5：块层建立和组织 request**

块层接收 bio 后，尝试与已有的请求进行合并，或者建立新的 request 实例。

由于这里两个 bio 的磁盘地址不连续，因此通常不能合并成一个普通的连续读请求。

```
request A
    └── bio A

request B
    └── bio B
```

## **Step 6：I/O 调度与请求分发**

请求进入块层的管理体系。

如果使用 I/O 调度算法，则可以根据调度策略组织请求；否则可以走更直接的分发路径。

最终，通过驱动注册的操作接口进入具体驱动。

例如：

```
struct blk_mq_ops {
    blk_status_t (*queue_rq)(...);

    // ...
};
```

这和你之前学习的 UART 子系统提供 `uart_ops` 的设计模式非常相似。


---
块驱动
## **Step 7：NVMe 驱动操作硬件**

NVMe 驱动根据 request 中的信息：

- 确定读写方向、起始 LBA 和传输长度。
    
- 为目标 DDR 缓冲区建立 DMA 映射。
    
- 准备 NVMe 硬件命令。
    
- 将命令放入 Submission Queue。
    
- 通过 MMIO 写入 Doorbell 寄存器通知控制器。
    

NVMe 控制器执行读操作，并通过 DMA 将 SSD 数据写入 DDR。

```
SSD                       DDR

Block 100 ───────DMA────→ 0x90000000

Block 101 ───────DMA────→ 0x90000400

Block 500 ───────DMA────→ 0x90000800

Block 501 ───────DMA────→ 0x90000C00
```

这里画的是最终的数据落点。

实际设备使用的是 DMA 地址，存在 IOMMU 时，DMA 地址不一定等于 CPU 所看到的 DDR PA。

## **Step 8：I/O 完成**

控制器通过完成队列和中断等机制通知驱动。

驱动完成 request，块层执行相应的 bio 完成处理。

文件系统确认数据读取成功后，将对应的缓存数据标记为有效。

```
struct folio
    PG_uptodate = 1

DDR PA 0x90000000
┌──────────────────────────────┐
│ 文件前 4096 B 的有效数据     │
└──────────────────────────────┘
```

最后，普通 `read()` 路径将文件数据复制给用户空间缓冲区。

如果是之前学习的 `mmap()` 路径，则可以通过缺页处理建立用户 VA 到对应缓存物理页的页表映射。

## 总结

![[Pasted image 20261207103636.png|480]]




# 进程地址空间

下面终于开始进入下一个章节了

我们之前在内存管理子系统里面，弄懂了一个进程，他的管理实例时task_struct, 然后里面有一个mm_struct，用来管理他的VA空间。

下面我们根据这个mm_struct，来具体分析一下进程地址空间，这里主要理解两个结构体：
- **mm_struct**
	- 表示进程VA地址空间的管理实例
- **vm_area_struct**
	- 表示用户虚拟地址空间的一个区域，比如.text, 数据段，heap段等

## mm_struct

`struct mm_struct` 是 Linux 内核用于管理一套用户虚拟地址空间的实例。
你可以把它理解为进程地址空间的总管理对象。
简化后的结构体如下：

```c
struct mm_struct {

    // 用户虚拟地址区域管理
    struct maple_tree mm_mt;          //这个就是一个vm_area_struct, 也就是vma的容器

    // 顶级页表
    pgd_t *pgd;                       //这个就是指向我们这个task_struct的内核页表+用户页表

    // 引用计数
    atomic_t mm_users;
    atomic_t mm_count;

    // VMA 实例数量
    int map_count;

    // 地址空间管理锁
    struct rw_semaphore mmap_lock;

    // 用户空间布局
    unsigned long start_code, end_code;
    unsigned long start_data, end_data;
    unsigned long start_brk, brk;
    unsigned long start_stack;

    // 内存统计
    unsigned long total_vm;
    unsigned long locked_vm;

    // 架构相关的地址空间上下文
    mm_context_t context;

    // ...
};
```

这里采用现代 Linux 的成员进行简化讲解。

|成员|作用|
|---|---|
|`mm_mt`|管理当前地址空间中的所有 VMA|
|`pgd`|指向顶级页表|
|`mm_users`|地址空间使用者引用计数|
|`mm_count`|mm_struct 实例的生命周期引用计数|
|`map_count`|当前 VMA 实例数量|
|`mmap_lock`|保护地址空间管理信息|
|`start_code/end_code`|代码段地址范围|
|`start_brk/brk`|堆的起始位置和当前结束位置|
|`start_stack`|用户栈的初始位置|
|`total_vm`|虚拟内存页数统计|
|`context`|架构相关管理信息，例如 ASID 相关信息|

最重要的是下面两个成员：

```
struct maple_tree mm_mt;
pgd_t *pgd;
```

因为一个负责管理虚拟地址空间的区域划分，另一个负责实际的 VA → PA 映射。


假设：

- DDR 起始地址：`0x80000000`
- DDR 大小：512 MiB
- 基础页大小：4 KiB

```
DDR 物理地址空间

PA
0x80000000 ┌─────────────────────────────────┐
           │ OpenSBI / 启动保留区域           │
0x80200000 ├─────────────────────────────────┤
           │ Linux 内核镜像                  │
           │                                 │
           │ .text                           │
           │ .rodata                         │
           │ .data                           │
           │ .bss                            │
           ├─────────────────────────────────┤
           │ 其他内核内存                    │
           │                                 │
0x83000000 ├─────────────────────────────────┤
           │ struct page 描述符体系          │
           ├─────────────────────────────────┤
           │ 其他内存                        │
           │                                 │
0x88000000 ├─────────────────────────────────┤
           │ task_struct A 实例              │
           │                                 │
           │ mm ──────────────────────┐     │
           │ active_mm ────────────────┤     │
           ├───────────────────────────┼─────┤
           │ 其他内核实例              │     │
           │                           │     │
0x88100000 ├───────────────────────────┼─────┤
           │ mm_struct A 实例          ◄─┘     │
           │                                 │
           │ mm_mt：VMA 管理树               │
           │ pgd → 顶级页表                  │
           │ map_count = 5                   │
           │ mm_users = 1                    │
           │ start_code = 0x400000           │
           │ ...                             │
           ├─────────────────────────────────┤
           │ 其他内存                        │
           │                                 │
0x88200000 ├─────────────────────────────────┤
           │ vm_area_struct 实例 A           │
           │ vm_area_struct 实例 B           │
           │ vm_area_struct 实例 C           │
           │ vm_area_struct 实例 D           │
           │ vm_area_struct 实例 E           │
           ├─────────────────────────────────┤
           │ 其他内存                        │
           │                                 │
0x89000000 ├─────────────────────────────────┤
           │ 进程 A 顶级页表                 │
0x89001000 ├─────────────────────────────────┤
           │ 其他下级页表                    │
           ├─────────────────────────────────┤
           │ 其他内存                        │
           │                                 │
0x90000000 ├─────────────────────────────────┤
           │ 进程 A 的代码物理页             │
0x90001000 ├─────────────────────────────────┤
           │ 其他物理页                      │
           │                                 │
0x94000000 ├─────────────────────────────────┤
           │ 进程 A 的堆物理页               │
0x94001000 ├─────────────────────────────────┤
           │ 其他物理页                      │
           │                                 │
0x96000000 ├─────────────────────────────────┤
           │ 进程 A 的栈物理页               │
0x96001000 ├─────────────────────────────────┤
           │ 其他已分配或空闲内存            │
0xA0000000 └─────────────────────────────────┘
```

这里所有 PA 都是教学示例，结构体实例也不一定按照图中的顺序连续分配。

需要明确：

- `task_struct` 是动态分配的管理实例。
- `mm_struct` 是动态分配的管理实例。
- `vm_area_struct` 也是动态分配的管理实例。
- 页表通常通过页表分配接口获得物理内存。
- 用户程序真正使用的数据，存储在相应的物理页中。

这些对象全部建立在你之前学习的内存管理子系统之上。


**那合适创建mm_struct呢**

最典型的是创建一个拥有独立地址空间的新进程。比如你执行了fork()系统调用的时候

内核需要为子进程建立自己的地址空间管理体系。

```
fork() 之前

task_struct A
     │
     ▼
mm_struct A
     ├── VMA 管理树 A
     └── 页表 A


fork() 之后

task_struct A          task_struct B
     │                       │
     ▼                       ▼
mm_struct A            mm_struct B
     │                       │
     ├── VMA 管理树 A        ├── VMA 管理树 B
     └── 页表 A              └── 页表 B
```

但是，父进程的物理内存并不需要全部复制一份。所以仅仅只是构造了一个新的mm_struct， 和VMA管理树，然后复制了页表而已

后面通过Linux 可以通过 **COW（Copy On Write，写时复制）机制**，让**父子进程暂时共享原来的私有映射物理页**
当其中一个进程尝试写入时，内核才可能分配新的物理页，复制原来的内容，并更新相应页表


**那创建线程呢**

例如使用 `pthread_create()` 创建线程。

```
task_struct A ────────┐
                      │
task_struct B ────────┤
                      ▼
                 mm_struct
                      │
task_struct C ────────┘
                      │
                      ├── 同一套 VMA 管理体系
                      └── 同一套用户页表
```

这些线程有各自的 `task_struct`、内核栈和执行状态，但共享同一个 `mm_struct`。

这就是为什么同一进程中的多个线程能够直接访问相同的全局变量和堆内存。

> <mark style="background:#fff88f">这就是进程和线程在底层的区别</mark>



---
### 两个计数：mm_users, mm_count

mm_struct里面的两个计数值
```
atomic_t mm_users;
atomic_t mm_count;
```

两者不能混淆。这两个是用来管理mm_struct的回收析构的。

|引用计数|管理对象|
|---|---|
|`mm_users`|用户地址空间的使用生命周期|
|`mm_count`|`mm_struct` 管理实例本身的生命周期|

简单说，就是mm_users是指的，**不同线程，共享同一个mm_struct**。所以当新创建一个进程之后，mm_users = 1, 表示被一个进程持有。

最后一个地址空间使用者释放引用后，**内核开始清理用户地址空间**：

- 删除 VMA。
- 解除用户页表映射。
- 释放对物理页的引用。
- 回收相应的页表资源。
- 释放文件映射引用。

但此时 `mm_struct` 实例本身不一定立即销毁。

当 `mm_count` 最终归零时，才完成该管理实例的释放。

**而mm_count表达的范围更宽泛，不一定非得是被一个用户进程指向，还可以作为内核进程的activate_mm指向，使用通用的内核页表部分。这也算被引用**

主要涉及的接口有：

|接口|作用|
|---|---|
|`mmget()`|增加 mm_users|
|`mmput()`|减少 mm_users|
|`mmgrab()`|增加 mm_count|
|`mmdrop()`|减少 mm_count|

<mark style="background:#fff88f">内核线程</mark>不需要运行用户空间程序。

因此**普通用户进程**和**内核线程**存在以下区别。

```
普通用户进程

task_struct
┌──────────────────────────────┐
│ mm ──────────────────────────┼──→ mm_struct A
│ active_mm ───────────────────┼──→ mm_struct A
└──────────────────────────────┘


普通内核线程

task_struct
┌──────────────────────────────┐
│ mm = NULL                    │
│ active_mm ───────────────────┼──→ 借用的 mm
└──────────────────────────────┘
```

普通内核线程没有自己的用户地址空间，因此：

```
current->mm == NULL
```

但是 CPU 仍然需要一个能够正常执行内核代码的地址转换环境。

在支持相应机制的架构上，<mark style="background:#fff88f">内核线程可以通过 `active_mm` 借用已有的地址空间上下文</mark>，减少不必要的地址空间切换，这里的减少不必要的地址空间切换，就是指CR3页表基地址寄存器不会切换，**所以这个内核线程就直接用active_mm指向前面调度进程的mm_struct，这样就不用切换页表了。**

注意，这并不意味着内核线程拥有被借用进程的用户地址空间。




---

## vm_area_struct
这是本章最重要的部分。

这个表示一个VA段，比如数据段，代码段等，每一个段就是一个VMA

假设一个进程的用户 VA 空间中有以下五个区域：

|VA 起始地址|VA 结束地址（不含）|用途|
|---|---|---|
|`0x00400000`|`0x00410000`|代码段|
|`0x00600000`|`0x00610000`|数据段|
|`0x00800000`|`0x00840000`|堆|
|`0x2000000000`|`0x2000010000`|文件映射|
|`0x3FFFF00000`|`0x3FFFFFF000`|用户栈|

内核需要通过五个 VMA 实例描述这些区间。

```c
struct vm_area_struct {

    unsigned long vm_start;     //va起始地址
    unsigned long vm_end;       //va结束地址

    struct mm_struct *vm_mm;    //归属进程的mm_struct

    pgprot_t vm_page_prot;
    vm_flags_t vm_flags;

    const struct vm_operations_struct *vm_ops;

    struct file *vm_file;      //这个是mmap段va对应的page_cache的file
    unsigned long vm_pgoff;

    void *vm_private_data;

    // ...
};
```

VMA 的本质是：

**描述一段连续的、具有相同访问属性和映射语义的用户 VA 区间。**

**VMA 在 DDR 中的样子**

```
DDR：动态分配的内核管理实例

PA 0x88100000
┌───────────────────────────────────┐
│ struct mm_struct                  │
│                                   │
│ mm_mt → VMA 管理树                │
│ pgd   → 进程顶级页表              │
│ map_count = 5                     │
└───────────────────────────────────┘


PA 0x88200000
┌───────────────────────────────────┐
│ struct vm_area_struct A           │
│                                   │
│ vm_start = 0x00400000             │
│ vm_end   = 0x00410000             │
│ vm_flags = READ | EXEC            │
│ vm_file  → 可执行文件             │
│ vm_mm    → mm_struct              │
└───────────────────────────────────┘

PA 0x88200200
┌───────────────────────────────────┐
│ struct vm_area_struct B           │
│                                   │
│ vm_start = 0x00600000             │
│ vm_end   = 0x00610000             │
│ vm_flags = READ | WRITE           │
│ vm_mm    → mm_struct              │
└───────────────────────────────────┘

PA 0x88200400
┌───────────────────────────────────┐
│ struct vm_area_struct C           │
│                                   │
│ vm_start = 0x00800000             │
│ vm_end   = 0x00840000             │
│ vm_flags = READ | WRITE           │
│ vm_file  = NULL                   │
│ vm_mm    → mm_struct              │
│                                   │
│ 这是 Heap 对应的匿名 VMA          │
└───────────────────────────────────┘

PA 0x88200600
┌───────────────────────────────────┐
│ struct vm_area_struct D           │
│                                   │
│ vm_start = 0x2000000000           │
│ vm_end   = 0x2000010000           │
│ vm_flags = READ                   │
│ vm_file  → hello.txt 的 file      │
│ vm_pgoff = 0                      │
│ vm_ops   → 文件映射操作表         │
└───────────────────────────────────┘

PA 0x88200800
┌───────────────────────────────────┐
│ struct vm_area_struct E           │
│                                   │
│ vm_start = 0x3FFFF00000           │
│ vm_end   = 0x3FFFFFF000           │
│ vm_flags = READ | WRITE           │
│          | GROWSDOWN              │
│ vm_file  = NULL                   │
│                                   │
│ 这是用户栈对应的 VMA              │
└───────────────────────────────────┘
```

注意，**VMA 实例本身只占用一个结构体及其相关管理资源的内存，它并不占用 vm****_****start 到 vm****_****end 这么大的 DDR 空间。**

> 所以，这里的VMA，仅仅只是表示一段VA空间，而我们的页表，也就是mm_struct->pgt，表示的是VA空间-PA空间的映射关系

![[Pasted image 20261207190258.png|395]]

|对比|VMA|页表|
|---|---|---|
|管理粒度|一段 VA 区间|页或大页|
|管理者|Linux 内核软件|内核建立，MMU 使用|
|描述内容|地址范围、权限、映射来源|VA → PA 转换及硬件权限|
|CPU MMU 是否直接读取|否|是|
|是否要求已有物理页|否|有效的驻留映射需要物理地址|
|主要用途|地址空间管理|地址转换|



---
### vma的权限

每一个 VMA 都有：

```
vm_flags_t vm_flags;
```

用来描述该 VA 区域的使用属性。

|标志|含义|
|---|---|
|`VM_READ`|允许读取|
|`VM_WRITE`|允许写入|
|`VM_EXEC`|允许执行|
|`VM_SHARED`|共享映射属性|
|`VM_MAYREAD`|允许设置读取权限|
|`VM_MAYWRITE`|允许设置写入权限|
|`VM_MAYEXEC`|允许设置执行权限|
|`VM_GROWSDOWN`|允许向低地址方向扩展|
|`VM_LOCKED`|具有内存锁定属性|
|`VM_IO`|特殊 I/O 映射|
|`VM_PFNMAP`|特殊 PFN 映射|
|`VM_DONTCOPY`|fork 时不复制该 VMA|

例如：

```
代码段 VMA
vm_flags = VM_READ | VM_EXEC

堆 VMA
vm_flags = VM_READ | VM_WRITE

用户栈 VMA
vm_flags = VM_READ | VM_WRITE | VM_GROWSDOWN
```


**所以这个flag仅仅表示这一段va空间的访问权限**

而这个vma的权限，和pte页表项的权限，不一样

例如 COW：

```
VMA：允许写入， 说明应该要写入，这是我们的需求
PTE：暂时禁止写入，说明这个是借用的人家的复制页表，要自己复制
```

当 CPU 执行写操作时，**产生页故障**。

内核检查 VMA，**发现该区域实际上允许写入**，于是可以执行 COW 操作，**建立新的可写映射**。

这也是 Linux 为什么必须同时维护 VMA 权限和页表权限。


### vma的操作

VMA 也采用相同的函数指针抽象思想。

```
struct vm_operations_struct {

    void (*open)(struct vm_area_struct *vma);
    void (*close)(struct vm_area_struct *vma);
    vm_fault_t (*fault)(struct vm_fault *vmf);
    vm_fault_t (*page_mkwrite)(struct vm_fault *vmf);

    // ...
};
```

| 方法             | 作用                    |
| -------------- | --------------------- |
| `open`         | 新 VMA 引用建立等情况下的**回调** |
| `close`        | VMA 销毁时的相关**回调**      |
| `fault`        | 处理特定映射的缺页             |
| `page_mkwrite` | 文件映射页准备转为可写时的相关处理     |
| `map_pages`    | 在适用情况下批量建立附近页面的映射     |
> **open, close，仅仅只是构造析构的回调**

例如你之前学习的普通文件 mmap：

```
vm_area_struct
    │
    ├── vm_file → struct file
    │
    └── vm_ops → filemap_vm_ops
                      │
                      └── fault → filemap_fault()
```

当用户访问文件映射 VA 时，内存管理子系统可以通过 `vm_ops->fault()` 进入具体文件映射的缺页处理逻辑。

这与你刚刚理解的块 I/O 层调用驱动函数指针是相同的设计模式。

不过，匿名内存的普通缺页处理并不要求设置一套这样的 `vm_ops`，内核可以直接走通用的匿名内存处理路径。

这里有**文件映射**，和**匿名映射**，这个**主要是针对.mmap段的vma的**

先记住最核心的区别：

- **文件映射：将文件的内容映射到进程 VA，物理页通常来自文件的 Page Cache。**
- **匿名映射：创建不依赖普通文件内容的虚拟内存区域，缺页时由内核提供匿名物理页。**

#### 文件映射

假设磁盘上存在一个文件：

```
/home/user/hello.txt

文件内容：
Hello Linux!
This is a test.
```

通常情况下，如果想读取文件，需要：

```
read(fd, buf, size);
```

内**核将文件数据从 Page Cache 复制到用户空间的 `buf`**。

而**文件映射采用另一种方式**：

```
void *addr = mmap(
    NULL,
    4096,
    PROT_READ,
    MAP_SHARED,
    fd,
    0
);
```

它直接建立：

**进程 VA 与文件 Page Cache 物理页之间的映射关系。**

用户程序之后可以直接通过指针访问文件内容，不需要再执行一次 `read()` 将数据复制到用户缓冲区。


我们假设：

- 文件大小：8KB。
- 基础页大小：4KB。
- 映射长度：8KB。
- 映射偏移：0。
    

首先，VFS 中已经存在文件对象：

```
DDR：VFS 对象

struct file
┌─────────────────────────────┐
│ f_inode ────────────────────┼──┐
│                             │  │
│ f_mapping ─────────────────┼──┼──┐
└─────────────────────────────┘  │  │
                                 │  │
                                 ▼  │
                         struct inode
                         ┌───────────────┐
                         │ i_ino = 1001  │
                         │ i_size = 8192 │
                         │               │
                         │ i_mapping ────┼──┤
                         └───────────────┘  │
                                           ▼
                                  address_space
                                  ┌─────────────────┐
                                  │ i_pages         │
                                  │ a_ops           │
                                  └─────────────────┘
```

这里 `file->f_mapping` 和 `inode->i_mapping` 指向同一个 `address_space`。

接下来执行 `mmap()`，创建 VMA。

```
DDR：进程地址空间管理对象

struct mm_struct
       │
       ▼
    mm_mt
       │
       ▼
struct vm_area_struct
┌──────────────────────────────────┐
│ vm_start = 0x7f100000            │
│ vm_end   = 0x7f102000            │
│ vm_pgoff = 0                     │
│                                  │
│ vm_file ─────────────────────────┼──→ struct file
│                                  │
│ vm_ops ──────────────────────────┼──→ 文件映射操作表
│                                  │
│ vm_flags = VM_SHARED             │
└──────────────────────────────────┘
```

现在要注意：

**VMA 创建完成，并不意味着两个物理页已经分配，也不意味着文件数据已经读取到 DDR。**

它只是建立了文件与用户 VA 区间之间的映射描述。

###### ** 第一次访问文件映射 VA**

假设用户执行：

```
char c = *((char *)0x7f100000);
```

CPU 访问这个 VA，**发现对应的 PTE 尚未建立**，于是**触发 Page Fault**。

内核通过 **VMA 找到文件映射关系**：

```
Page Fault
    │
    ▼
找到 vm_area_struct
    │
    ├── vm_file
    │      │
    │      ▼
    │   struct file
    │      │
    │      ▼
    │   f_mapping
    │      │
    │      ▼
    │   address_space
    │
    └── vm_ops
           │
           ▼
          fault()
           │
           ▼
      filemap_fault()
```

`filemap_fault()` 负责寻找对应文件偏移的 Page Cache。

例如：

|用户 VA|文件偏移|Page Cache 索引|
|---|---|---|
|`0x7f100000`|0|0|
|`0x7f101000`|4096|1|

如果 XArray 中没有对应的 folio，就需要准备缓存物理页，并通过文件系统读取数据。

![[Pasted image 20261207191256.png|508]]

<mark style="background:#fff88f">所以这个时候，就可以看到mmap里面指定了fd，所以可以建立.mmap的VA空间->page cache的物理页的映射关系到页表里面了</mark>

当然，文件映射，也有两种映射方式：

##### **MAP_SHARED：共享映射**

```
mmap(NULL, 4096,
     PROT_READ | PROT_WRITE,
     MAP_SHARED,
     fd, 0);
```

假设进程 A 和 B 都映射同一个文件。

```
进程 A                         进程 B

VA_A                           VA_B
 │                              │
 ▼                              ▼
页表 A                          页表 B
 │                              │
 └──────────┐       ┌───────────┘
            ▼       ▼
          Page Cache
          folio A
          PA 0x90000000
```

两个进程映射到同一个物理页。

现在：

```
// 进程 A
((char *)addr)[0] = 'X';
```

进程 B 再读取对应位置，就能看到修改。

因为它们访问的是同一个物理页。

而且**文件缓存会被标记为 Dirty**，后续通过回写机制写入磁盘。



##### **MAP_PRIVATE：私有映射**

```
mmap(NULL, 4096,
     PROT_READ | PROT_WRITE,
     MAP_PRIVATE,
     fd, 0);
```

它的特点是：

**读取时可以共享 Page Cache，但是修改时采用写时复制（COW），不会将私有修改回写到原文件。**
![[Pasted image 20261207191720.png|426]]


这个被修改的副本，就不再是page cache, cow创建的就是一个简单的物理页映射，也就是匿名映射。**比如同时加载一个进程./program的时候**



![[Pasted image 20261207193612.png|501]]

![[Pasted image 20261207193801.png|506]]





#### 匿名映射


假设用户程序执行：

```
void *addr = mmap(
    NULL,
    8192,
    PROT_READ | PROT_WRITE,
    MAP_PRIVATE | MAP_ANONYMOUS,
    -1,
    0
);
```

这里没有传入文件描述符。

它的意思是：

> **请内核在我的用户虚拟地址空间中创建一段 8KB 的内存区域，这段内存不需要关联普通文件**。

这就是匿名映射。

你平时使用的：

```
malloc(1024);
```

在大块内存分配时，底层也可能通过匿名 mmap 获得虚拟地址空间。

当然，**小块 malloc 通常由用户空间分配器管理已有堆空间**，不一定每次都调用 mmap。

与文件映射最大的区别在于，它没有普通文件作为后备对象。

```
DDR

struct mm_struct
       │
       ▼
    mm_mt
       │
       ▼
struct vm_area_struct
┌──────────────────────────────────┐
│ vm_start = 0x7f200000            │
│ vm_end   = 0x7f202000            │
│                                  │
│ vm_file = NULL                  │
│                                  │
│ vm_flags = VM_READ | VM_WRITE   │
│            | VM_ANON            │
│                                  │
│ vm_ops 通常为 NULL              │
└──────────────────────────────────┘
```

这里有一个重要细节：

现代 Linux 还会通过 `anon_vma` 等结构组织匿名映射的反向映射关系。`vm_file = NULL` 不意味着没有其他内核管理对象。

##### **第一次访问匿名映射 VA**

假设执行：

```
int *p = addr;

*p = 100;
```

CPU 访问：

```
VA = 0x7f200000
```

由于**页表没有对应的有效 PTE，触发 Page Fault**。

内核找到对应的 **VMA，判断它是匿名映射**。

接下来走**匿名内存缺页处理路径**。

```
Page Fault
    │
    ▼
找到 vm_area_struct
    │
    ▼
检查访问权限
    │
    ▼
发现是匿名映射
    │
    ▼
do_anonymous_page()
    │
    ▼
Buddy Allocator 分配物理页
    │
    ▼
初始化物理页
    │
    ▼
建立页表映射
```

注意，这里没有：

- `struct file`
- 文件的 `address_space`
- 文件 Page Cache 查询
- 磁盘块映射
- ext4_lookup()
- 普通文件读取

这就是匿名映射与文件映射最大的区别。

所以，匿名映射 + 页表缺页处理分配物理页之后，就可以直接实现**VA->PA的映射**了

---

假设映射了 8KB。

第一次访问两个页面后：

```
DDR：进程管理对象

struct mm_struct
       │
       ▼
    mm_mt
       │
       ▼
struct vm_area_struct
┌──────────────────────────────┐
│ vm_start = 0x7f200000        │
│ vm_end   = 0x7f202000        │
│ vm_file  = NULL             │
└──────────────────────────────┘


DDR：页表

VA 0x7f200000 → PA 0x90000000
VA 0x7f201000 → PA 0x94000000


DDR：物理内存

PA 0x90000000
┌──────────────────────────────┐
│ 匿名物理页 A                  │
│                              │
│ p[0] = 100                   │
└──────────────────────────────┘

PA 0x94000000
┌──────────────────────────────┐
│ 匿名物理页 B                  │
│                              │
│ 其他匿名数据                  │
└──────────────────────────────┘
```

这里的物理页由 Buddy Allocator 提供。

它们不属于普通文件的 Page Cache，而是匿名内存页。



#### 对比

![[Pasted image 20261207194525.png|488]]

![[Pasted image 20261207194558.png|569]]


![[Pasted image 20261207195059.png|302]]![[Pasted image 20261207195109.png|368]]



### vma的树状容器
这里需要重点介绍新老内核的区别。

#### **老版 Linux：红黑树 + 链表**

你的教材所介绍的是传统 Linux VMA 管理方式。

每个 `mm_struct` 同时维护：

```
struct vm_area_struct *mmap;

struct rb_root mm_rb;
```

每个 VMA 则具有类似的成员：

```
struct vm_area_struct *vm_next;
struct vm_area_struct *vm_prev;

struct rb_node vm_rb;
```

也就是说，同一批 VMA 实例同时被组织成链表和红黑树。

```
                 mm_struct
                     │
          ┌──────────┴──────────┐
          │                     │
         mmap                  mm_rb
          │                     │
          ▼                     ▼

链表结构                   红黑树结构

 VMA A                        VMA C
   ↕                         /     \
 VMA B                    VMA A    VMA D
   ↕                         \        \
 VMA C                      VMA B     VMA E
   ↕
 VMA D
   ↕
 VMA E
```

这里并没有创建两套 VMA 实例。

只是同一个 VMA 结构体中，同时嵌入了链表成员和红黑树节点成员。

#### **现代 Linux：Maple Tree**

从 Linux 6.1 开始，进程 VMA 的主要组织结构转换为 Maple Tree。

```
struct mm_struct {
    struct maple_tree mm_mt;
    // ...
};
```

Maple Tree 适合管理地址区间，并且能够支持高效的区间查找和遍历。**现代内核文档中已经明确使用 Maple Tree 管理 VMA**。


```
mm_struct
    │
    └── mm_mt
          │
          ▼
     Maple Tree 节点
          │
    ┌─────┼─────┬─────┐
    ▼     ▼     ▼     ▼
  VMA A VMA B VMA C VMA D
```

|对比|教材中的旧实现|现代 Linux|
|---|---|---|
|VMA 管理容器|红黑树 + 链表|Maple Tree|
|区域遍历|VMA 链表|Maple Tree 迭代|
|区间查找|红黑树|Maple Tree|
|地址空间锁|`mmap_sem`|`mmap_lock` 等|
|VMA 本质|VA 区间描述实例|不变|

你现在只需要掌握 Maple Tree 在这里承担的是**区间管理容器**的职责，暂时不必深入它的底层节点算法




### vma的操作接口

现在 `mm_struct` 已经管理了一系列 VMA。

内存管理子系统自然需要提供一些查找接口。

假设当前有三个 VMA：

```
VA

0x10000 ┌───────────────┐
        │ VMA A         │
0x14000 └───────────────┘

         未使用区间

0x18000 ┌───────────────┐
        │ VMA B         │
0x1C000 └───────────────┘

         未使用区间

0x20000 ┌───────────────┐
        │ VMA C         │
0x24000 └───────────────┘
```


- **find_vma()**
	- 它返回第一个满足：`vma->vm_end > addr`的 VMA。
- **find_vma_prev()**
	- 这个函数在查找 VMA 的同时，还提供前一个 VMA。
	- 这种操作在内存区域插入、拆分、合并等管理场景中非常有用。
- **find_vma_intersection()**
	- 它判断指定的 VA 区间是否与已有 VMA 存在交集。



## **mmap() 和 do_mmap()：创建地址区间**

这部分你之前在学习 VFS 时已经接触过，现在我们从地址空间管理子系统重新理解。

首先，mmap 不仅可以映射文件，也可以创建匿名内存映射。

|映射类型|数据来源|
|---|---|
|文件映射|普通文件的内容|
|匿名映射|不依赖普通文件内容的内存|
|设备映射|驱动提供的设备资源或内存|
|共享映射|允许相应的映射共享数据|
|私有映射|私有修改通常通过 COW 实现|

### **1. mmap 创建 VMA 的过程**

例如：

```
void *addr = mmap(
    NULL,
    16384,
    PROT_READ | PROT_WRITE,
    MAP_PRIVATE | MAP_ANONYMOUS,
    -1,
    0
);
```

我们现在希望创建一个 16 KiB 的匿名 VA 区域。

#### **第一阶段：寻找空闲 VA**

```
当前 mm_struct 管理的 VA 空间

0x10000 ┌───────────────────┐
        │ VMA A             │
0x14000 └───────────────────┘

        空闲 VA 区间
        0x14000 ~ 0x18000

0x18000 ┌───────────────────┐
        │ VMA B             │
0x1C000 └───────────────────┘
```

内核可以根据地址分配策略选择合适的空闲区域。

#### **第二阶段：创建 VMA 实例**

假设选择了 `0x14000`，并且该映射不能与相邻 VMA 合并。

```
DDR：SLUB 动态分配区域

┌───────────────────────────────┐
│ 新 vm_area_struct 实例        │
│                               │
│ vm_start = 0x14000            │
│ vm_end   = 0x18000            │
│ vm_flags = READ | WRITE       │
│ vm_file  = NULL               │
│ vm_mm    → mm_struct          │
└───────────────────────────────┘
```

#### **第三阶段：加入 VMA 管理容器**

```
mm_struct
    │
    └── mm_mt
          │
          ├── VMA A
          ├── 新 VMA
          └── VMA B
```

此时用户空间就可以获得返回地址：

```
addr = (void *)0x14000;
```

但是通常尚未为这四个 VA 页建立实际物理页映射。

#### **第四阶段：第一次访问**

例如：

```
*((int *)addr) = 100;
```

CPU 访问 VA `0x14000`，发现页表中没有对应的有效映射，于是产生 Page Fault。

内核：

1. 根据 `current->mm` 找到地址空间。
2. 找到对应 VMA。
3. 检查 VMA 是否允许写入。
4. 分配匿名物理页并完成必要的初始化。
5. 建立 VA → PA 页表映射。
6. 返回用户态，重新执行发生缺页的指令。


### **2. 匿名 mmap 和文件 mmap 的区别**

![[Pasted image 20261207195842.png|477]]

### **3. mmap 对 DDR 内存的影响**

|阶段|是否存在 VMA|是否分配数据物理页|是否存在有效页表映射|
|---|---|---|---|
|mmap 之前|否|否|否|
|普通按需 mmap 之后|是|不一定|不一定|
|第一次访问并成功处理缺页后|是|是或复用已有页|是|
|后续访问|是|通常已存在|通常已存在|

如果使用 `MAP_POPULATE` 等特殊参数，也可能提前建立部分映射。


## **munmap() 和 do_munmap()：删除地址区间**

`munmap()` 的作用与 `mmap()` 相对应。

但是它不是简单地释放一个 VMA 实例。

假设当前存在一个 16 KiB 的 VMA：

```
VMA A

[0x10000, 0x14000)
```

执行：

```
munmap((void *)0x11000, 8192);
```


![[Pasted image 20261207200011.png|530]]


所以 `munmap()` 需要同时处理以下几类资源：

| 管理资源       | 需要进行的操作        |
| ---------- | -------------- |
| **VMA**    | 删除、缩短或拆分       |
| Maple Tree | 更新区间管理关系       |
| **页表**     | 删除对应的有效映射      |
| TLB        | 使对应**旧缓存**映射失效 |
| 物理页        | 释放对应映射的引用      |
| 文件对象       | 在必要时释放文件映射引用   |
需要特别注意：

**解除用户 VA 映射，并不意味着对应物理页一定会立即释放。**

例如文件 mmap：

```
munmap 之前

用户页表 ──────────┐
                    ▼
             Page Cache 物理页
                    ▲
                    │
            inode.address_space


munmap 之后

用户页表：映射已删除

             Page Cache 物理页
                    ▲
                    │
            inode.address_space
```

文件的物理页仍然可能作为 Page Cache 保留在 DDR 中。

同样，**如果匿名物理页仍被其他进程共享，也不会因为当前进程执行 munmap 就立即释放**。


## 页表

这个就没什么了，内存管理子系统已经弄清除了。

这里就提一下就是内核页表，用户页表是不做区分的，都在一个里面

```
struct mm_struct {
    pgd_t *pgd;
    // ...
};
```

`pgd` 指向当前地址空间的顶级页表。

以 RV64 Sv39 为例：

```
VA：39 位有效地址

┌─────────┬─────────┬─────────┬────────────┐
│ VPN[2]  │ VPN[1]  │ VPN[0]  │ Offset     │
│ 9 bits  │ 9 bits  │ 9 bits  │ 12 bits    │
└─────────┴─────────┴─────────┴────────────┘
```

在典型的三级页表中：

```
mm_struct
    │
    └── pgd
          │
          ▼
      顶级页表
          │
          ▼
      中间页表
          │
          ▼
      最低级页表
          │
          ▼
      DDR 物理页
```

RISC-V CPU 则通过 `satp` CSR 获得当前地址转换模式、ASID 和根页表物理页号等信息。

在 Linux 的通用页表抽象中还存在 PGD、P4D、PUD、PMD、PTE 等层次名称，具体架构会折叠不需要的层级。


## 完整总结
### **最完整的 DDR 内存对象关系**

现在把进程管理、内存管理、VFS 和块 I/O 全部串起来。

```
DDR 中的内核管理实例

┌──────────────────────────────────────────┐
│ task_struct                              │
│                                          │
│ mm ───────────────────────────────┐      │
│ files → files_struct              │      │
└───────────────────────────────────┼──────┘
                                    │
┌───────────────────────────────────┼──────┐
│ mm_struct                         ◄┘      │
│                                          │
│ mm_mt ────────────┐                      │
│ pgd ──────────────┼───────────┐          │
└───────────────────┼───────────┼──────────┘
                    │           │
                    ▼           │
         ┌──────────────────┐   │
         │ Maple Tree       │   │
         └────────┬─────────┘   │
                  │             │
         ┌────────┴─────────┐   │
         ▼                  ▼   │
┌────────────────┐ ┌───────────┐│
│ VMA A          │ │ VMA B     ││
│ 匿名内存       │ │ 文件映射  ││
│ vm_file = NULL │ │ vm_file ──┼─────┐
└────────────────┘ └───────────┘│    │
                                │    ▼
                                │  struct file
                                │    │
                                │    ▼
                                │  address_space
                                │    │
                                │    ▼
                                │  XArray
                                │    │
                                │    ▼
                                │  struct folio
                                │    │
                                ▼    │
                           顶级页表  │
                                │    │
                           下级页表  │
                                │    │
                            ┌───┴─┐  │
                            │ PTE │  │
                            └──┬──┘  │
                               │     │
                               ▼     ▼

DDR 实际数据物理页

PA 0x90000000
┌──────────────────────────────────────────┐
│ 匿名物理页：进程堆数据                    │
└──────────────────────────────────────────┘

PA 0x94000000
┌──────────────────────────────────────────┐
│ Page Cache 物理页：文件实际数据           │
└──────────────────────────────────────────┘
                     ▲
                     │
              Block I/O / DMA
                     │
                     ▼
                   SSD
```

这里几乎把你之前学习的所有内核子系统联系起来了。




# 页高速缓存，页回写

这一章节，主要就是两个点要搞懂：
- page cache页缓存
	- 看如何管理增长
- 后台脏页回写
	- 这部分了解一下历史的机制，以及现代的机制即可

## 建立概念

**主要有3块概念需要梳理一下层次**：
- 进程，虚拟空间层面
	- VA，vma, struct file, i_mapping(管理page cache的folio的链表)
- 页表
	- pgt
- 物理页层面
	- folio, page_cache

然后在增加page cache进行读取的时候，还有一个预读机制。

![[Pasted image 20261208100956.png|448]]

这里需要再次明确：

- `inode`：描述文件。
- `address_space`：管理文件数据的内存映射。
- `XArray`：根据文件页索引找到对应 folio。
- `folio`：承载实际文件数据的物理内存页或连续物理页组。


**所以，页缓存之所以需要，其实就是把这块DDR缓冲区，作为磁盘设备的缓存，避免频繁读写磁盘**

所以这边的重点，就两个：
- 写缓存
- 缓存回收

## 读写缓存, page cache动态增长，预读机制

这边需要掌握的就是一个page cache的动态增长的机制

首先，随着我们每次调用系统调用read，文件指针的偏移，肯定会出现缺页情况，这个时候就会调用file->file_ops->fault负责申请新的page到我们的page cache中，从而完成page cache的动态增长，这部分不需要依赖vma来映射，相当于直接管理每个打开文件的address_space.

**当然，我们不可能每次读完一个page，就申请一个page，这边就是有一个预读机制，一般是以2的指数增长的**

所以这个时候用的都是内核页表来访问的page cache的物理页的

举个例子，假设 SSD 上有一个文件：

```
/home/user/data.bin

文件大小：100 MB
基础物理页大小：4 KB
```

我们用一个简化的文件偏移模型：

| 文件偏移                | Page Cache 索引 | 对应 folio    |
| ------------------- | ------------- | ----------- |
| 0～4095              | 0             | folio 0     |
| 4096～8191           | 1             | folio 1     |
| 8192～12287          | 2             | folio 2     |
| 12288～16383         | 3             | folio 3     |
| ...                 | ...           | ...         |
| 104853504～104857599 | 25599         | folio 25599 |

100MB 文件一共包含：

![[Pasted image 20261208101836.png|166]]个基础页。

注意：这里假设使用 Order-0 folio，也就是一个 folio 对应一个 4KB 基础物理页。实际 Linux 也可能使用大 folio，一个 folio 覆盖多个文件页索引。

**1. 文件对应的内存管理实例**

在 DDR 中，文件对应：

```
struct inode
┌─────────────────────────────────┐
│ i_ino = 1001                    │
│ i_size = 100 MB                 │
│                                 │
│ i_mapping ──────────────────────┼──┐
└─────────────────────────────────┘  │
                                     ▼
                          struct address_space
                          ┌──────────────────────┐
                          │ host → inode        │
                          │                      │
                          │ i_pages → XArray     │
                          │ a_ops                │
                          │                      │
                          └──────────────────────┘
```

这里最重要的是：

```
inode->i_mapping->i_pages
```

它负责管理这个文件已经缓存的 folio。

例如：

```
XArray

index 0  → folio 0
index 1  → folio 1
index 2  → folio 2
index 3  → folio 3
...
```

现在假设这个文件从未被读取，Page Cache 为空：
![[Pasted image 20261208101920.png|487]]
接下来我们分别模拟四种操作。

 **二、open()：打开文件，会不会增加 Page Cache？**

先执行：

```
int fd = open("/home/user/data.bin", O_RDONLY);
```

这里需要分清楚：`open()` 主要是完成路径解析和文件打开，不负责把整个文件加载到 Page Cache。

**1. open() 做了什么？**

内核大致经历：

```
open()
  │
  ▼
VFS 路径解析
  │
  ▼
dcache 查找
  │
  ▼
必要时调用 ext4_lookup()
  │
  ▼
获取 inode
  │
  ▼
创建 struct file
  │
  ▼
返回 fd
```

这里可能发生一些缓存增长：

- 路径解析过程中，目录文件的数据可能被读取到 Page Cache。
- 目标文件的 inode 可能被加载到 icache。
- 对应路径的 dentry 可能被加入 dcache。
- 创建一个新的 `struct file` 实例。

但是，**目标文件** `data.bin` **的实际内容通常还没有被加载到 Page Cache。**

例如：

```
DDR

dcache
  └── data.bin → dentry

icache
  └── inode #1001

file
  ├── f_inode → inode #1001
  └── f_mapping → address_space


address_space
  └── XArray：空
```

目标文件 Page Cache 仍为 0 KB
这里有一个例外：路径查找过程中，父目录的目录文件数据可能已经进入 Page Cache。
所以不能说 `open()` 绝对不会增加 Page Cache，只能说它通常不会主动加载目标普通文件的全部内容。

**三、read()：Page Cache 最典型的增长场景**

现在执行：

```
char buf[4096];
read(fd, buf, 4096);
```

这次我们只读取文件开头的 4KB。

 **1. 第一次 read：Page Cache 未命中**

内核检查：

```
file->f_mapping->i_pages
```

发现：

```
index 0 → 不存在
```

于是需要为文件偏移 0～4095 准备缓存页。

典型过程：

```
read()
  │
  ▼
VFS
  │
  ▼
文件系统读取路径
  │
  ▼
Page Cache 查询 index 0
  │
  ▼
没有对应 folio
  │
  ▼
Buddy Allocator 分配物理页
  │
  ▼
创建 folio
  │
  ▼
加入 address_space.i_pages
  │
  ▼
文件系统读取磁盘数据
  │
  ▼
folio 标记 Uptodate
  │
  ▼
复制数据到用户 buf
```

假设分配到：

```
DDR PA = 0x90000000
```

那么：

```
address_space
    │
    ▼
XArray
    │
    └── index 0
          │
          ▼
        folio 0
          │
          ▼
        PA 0x90000000
          │
          ▼
        4KB 文件数据
```

Page Cache = 4 KB

注意，这里有两个不同的内存区域：

```
DDR

PA 0x90000000
┌──────────────────────────────┐
│ Page Cache folio 0           │
│ 文件偏移 0～4095             │
└──────────────────────────────┘


用户进程自己的内存

用户 VA buf
┌──────────────────────────────┐
│ 复制过来的 4KB 文件数据      │
└──────────────────────────────┘
```

普通 `read()` 最终会把数据复制到用户空间的缓冲区。

所以，Page Cache 和用户的 `buf` 是两份内存数据。

 **2. 第二次 read：继续读取后面的 4KB**

现在执行：

```
read(fd, buf, 4096);
```

此时文件偏移已经移动到 4096。

内核查询：

```
XArray[index 1]
```

发现没有对应 folio。

于是又分配一个物理页：

```
address_space
    │
    ▼
XArray
    ├── index 0 → folio 0
    └── index 1 → folio 1
```

Page Cache = 8 KB

**3. 连续读取 1MB**

继续执行：

```
while (read(fd, buf, sizeof(buf)) > 0) {
    // 处理数据
}
```

随着文件偏移不断增加，新的 folio 会不断进入 XArray。

但是这里还有一个重要机制：Readahead（预读）。

例如第一次读取 index 0 时，Linux 可能不只读取 index 0，还会提前读取 index 1、2、3……甚至更多。

![[Pasted image 20261208102157.png|498]]

这里要特别注意：

如果重复读取已经缓存的文件偏移：

```
pread(fd, buf, 4096, 0);
pread(fd, buf, 4096, 0);
pread(fd, buf, 4096, 0);
```

通常不会再分配三个新的 folio。

它们会命中同一个 `index 0`。

**因此，read() 不会每调用一次就让 Page Cache 增长，只有访问了尚未缓存的文件数据，或者预读了新的文件数据，才可能增加缓存。**

---

**write()：即使只写入几个字节，也可能增加 Page Cache**

现在重新假设文件的 Page Cache 为空。

执行：

```
int fd = open("/home/user/data.bin", O_WRONLY);

write(fd, "Hello", 5);
```

这次只写入 5 个字节。

你可能会问：只写 5 个字节，为什么也会分配一个 4KB folio？

因为内核通常以 folio 为单位管理文件缓存，而不是每个字节分配一块内存。

**1. 第一次写入一个完全没有缓存的文件**

假设：

```
文件偏移：0
写入长度：5 B
```

内核需要准备文件偏移 0 所在的缓存页。

```
DDR

PA 0x90000000
┌────────────────────────────────┐
│ folio 0                        │
│                                │
│ Hello                          │
│ 后面剩余空间                   │
│                                │
│ Dirty = 1                      │
└────────────────────────────────┘
```

虽然只写了 5B，但是分配了一个 4KB 的物理页。

Page Cache 增加 4 KB

而且，这次写入不一定需要先从 SSD 读取旧数据。

例如，文件原本为空，或者本次写入覆盖了整个文件页，内核可能直接初始化缓存页再填入新数据。

如果是修改已有文件中的部分内容，为了保留未修改的部分，通常需要先读取原有数据，或者确保原有数据已经在缓存中。

 **2. 继续写入文件的不同偏移**

现在执行：

```
pwrite(fd, "A", 1, 0);
pwrite(fd, "B", 1, 4096);
pwrite(fd, "C", 1, 8192);
```

对应的文件偏移：

|写入位置|Page Cache 索引|是否需要新 folio|
|---|---|---|
|0|0|是|
|4096|1|是|
|8192|2|是|

DDR 中：

```
inode #1001
    │
    ▼
address_space
    │
    ▼
XArray
    │
    ├── index 0 → folio 0
    │               PA 0x90000000
    │               Dirty = 1
    │
    ├── index 1 → folio 1
    │               PA 0x94000000
    │               Dirty = 1
    │
    └── index 2 → folio 2
                    PA 0x96000000
                    Dirty = 1
```

Page Cache = 12 KB

注意：每个 `pwrite()` 只修改 1B，但三个不同的文件页偏移分别需要缓存页。

 **3. 如果一直写一个 100MB 的新文件呢？**

例如：

```
char buf[4096] = {0};

for (int i = 0; i < 25600; i++) {
    write(fd, buf, sizeof(buf));
}
```

假设文件初始为空，且没有提前回写或回收。

那么：

- 第一次写入：创建 folio 0。
- 第二次写入：创建 folio 1。
- 第三次写入：创建 folio 2。
- ...
- 第 25600 次写入：创建 folio 25599。

最终：

```
address_space
    │
    ▼
XArray
    │
    ├── index 0     → folio 0
    ├── index 1     → folio 1
    ├── index 2     → folio 2
    ├── index 3     → folio 3
    │
    │       ...
    │
    └── index 25599 → folio 25599
```

Page Cache 最多达到约 100 MB

这里的前提是没有同步回写、缓存回收等操作。实际运行中，内核可能一边写入、一边回写，缓存占用不一定一直单调增长。


---
<mark style="background:#fff88f">如果在mmap时，也是一样，创建映射不一定增长，当访问时，才会动态增长，其实就是懒分配</mark>

这是你之前学习过的内容，现在我们专门从 Page Cache 增长的角度来看。

假设：
```
void *addr = mmap(
    NULL,
    100 * 1024 * 1024,
    PROT_READ,
    MAP_SHARED,
    fd,
    0
);
```

映射整个 100MB 文件。

**1. mmap 创建 VMA 时**

内核主要创建：

```
mm_struct
    │
    ▼
vm_area_struct
┌──────────────────────────────┐
│ vm_start = 0x7f100000        │
│ vm_end   = 0x7f164000        │
│                              │
│ vm_file → struct file        │
│ vm_pgoff = 0                 │
│ vm_ops → 文件映射操作表      │
└──────────────────────────────┘
```

此时只是预留了一段 100MB 的用户 VA 区间。

并不意味着：

```
100MB 的 Page Cache 已经创建
```

也不意味着：

```
100MB 的 DDR 物理页已经分配
```

仅创建 VMA，目标文件 Page Cache 可以仍为 0 KB

**2. 用户第一次访问一个页面**

执行：

```
char c = ((char *)addr)[0];
```

触发 Page Fault。

内核进入：

```
filemap_fault()
```

查询：

```
mapping->i_pages
```

如果 index 0 不存在，就准备对应的 folio，并读取文件数据。

```
用户 VA
0x7f100000
    │
    ▼
Page Fault
    │
    ▼
VMA
    │
    ▼
filemap_fault()
    │
    ▼
address_space
    │
    ▼
XArray[index 0]
    │
    ▼
分配 folio 0
    │
    ▼
读取 SSD
```

现在 Page Cache 增长了 4KB。

**3. 如果用户只访问文件的部分页面**

假设用户只访问：

```
char a = ((char *)addr)[0];
char b = ((char *)addr)[4096 * 10];
char c = ((char *)addr)[4096 * 100];
```

那么直接访问的文件页索引分别是：

```
index 0
index 10
index 100
```

在忽略预读的情况下，可能只需要三个基础页：

```
XArray

index 0   → folio 0
index 10  → folio 10
index 100 → folio 100
```

Page Cache = 12 KB

尽管整个文件映射长度是 100MB，但实际访问的页面只有 12KB。

不过，实际 Linux 可能通过文件预读提前缓存相邻页面，因此不一定恰好只有三个 folio。

**4. 如果顺序遍历整个 mmap 区域**

例如：

```
char *p = addr;

for (int i = 0; i < 100 * 1024 * 1024; i += 4096) {
    volatile char c = p[i];
}
```

这会逐渐触发不同文件页的缺页处理。

最终可能形成：

```
address_space
    │
    ▼
XArray
    │
    ├── index 0 → folio 0
    ├── index 1 → folio 1
    ├── index 2 → folio 2
    ├── index 3 → folio 3
    │
    │ ...
    │
    └── index 25599 → folio 25599
```

Page Cache 就可能逐渐增长到 100MB。

**因此，mmap 的映射长度不决定 Page Cache 的实际大小，真正的访问行为才决定哪些文件页需要进入缓存。**


## **缓冲区高速缓存（Buffer Cache）**

上面的页高速缓存，是从文件系统 读写 page cache的角度来设计的，所以单位为page

而往下磁盘读写的角度，则是**更细分的块缓冲区缓存**，**buffer cache**



## 页回写，回收机制
前面我们知道，文件写入后，数据首先可能进入 Page Cache，并被标记为 Dirty。

但是这些 Dirty 数据不能一直留在 DDR 中。

它们最终需要写入 SSD。

那么谁负责执行这个工作？

答案就是：**后台回写机制（Writeback），由内核的回写工作线程执行。**

教材把这一部分称为 flusher 线程。
![[Pasted image 20261208103021.png|477]]

Linux 并不是只有一个固定的定时器负责写回。

常见触发因素包括：

| 触发条件         | 含义                      |
| ------------ | ----------------------- |
| Dirty 数据超过阈值 | 脏页比例或数量过高               |
| 脏页存在时间过长     | 数据需要及时写回                |
| 内存回收         | 回收过程中遇到脏页               |
| 用户主动同步       | `fsync()`、`fdatasync()` |
| 系统主动同步       | `sync()`                |
| 文件系统自身需要     | 文件系统提交或相关管理操作           |


例如：

```
sync
```

要求系统将需要同步的文件系统缓存数据提交到存储设备。

而：

```
fsync(fd);
```

则针对指定文件请求同步其相关数据及必要的元数据。

注意，后台回写不等同于完整的持久化保证。文件系统日志、设备写缓存和硬件缓存刷新等还涉及额外的持久化语义。

Linux 不同历史阶段如何实现后台回写。

### **1. bdflush**

这是早期 Linux 的脏页回写机制。

它负责：

- 检查脏缓冲区。
- 将需要写回的数据提交给磁盘。
- 根据系统情况执行缓冲区回写和回收。

早期 Linux 的 Buffer Cache 机制与它关系密切。

### **2. kupdated**

它主要负责周期性检查和更新缓存数据。
你可以把它理解为早期内核中的定期回写工作机制。

例如：

```
kupdated
    │
    ▼
定期检查 Dirty 数据
    │
    ▼
发现需要写回的数据
    │
    ▼
启动相应的回写操作
```

### **3. pdflush**

随着 Linux 进入 2.6 系列，出现了 pdflush 机制。

相比早期机制，它引入了多个回写线程，能够更好地利用多核 CPU，并处理不同设备的回写任务。

```
pdflush 线程池

pdflush 0 ──→ 回写任务
pdflush 1 ──→ 回写任务
pdflush 2 ──→ 回写任务
pdflush 3 ──→ 回写任务
```

这些线程可以并发处理不同的回写工作。

### **4. 现代 Linux 的回写机制**

这一点你必须特别注意。

`bdflush`、`kupdated`、`pdflush` 都是历史机制。

现代 Linux 已经不再使用这三个传统守护线程作为当前的标准回写架构。

现代 Linux 主要通过：

- `writeback` 子系统。
- `struct bdi_writeback`。
- `struct backing_dev_info`。
- `struct writeback_control`。
- `writeback` 工作线程及 workqueue 机制。

组织后台回写。

你可以先建立以下关系：

```
现代 Linux

address_space
     │
     ▼
Dirty folio
     │
     ▼
writeback 子系统
     │
     ▼
bdi_writeback
     │
     ▼
writeback worker
     │
     ▼
文件系统 writepages()
     │
     ▼
bio
     │
     ▼
Block Layer
     │
     ▼
设备驱动
```

这里 `bdi_writeback` 代表某个后备存储设备相关的回写管理上下文。

现代实现还会考虑内存 cgroup、写入者节流、回写控制以及多个设备的独立回写。

所以不要把现代回写线程简单理解成旧版 pdflush 的原样延续。

 ### **5. 避免拥塞的方法：使用多线程**

这一节实际上是在讨论为什么回写不能完全依赖一个线程。

假设系统中有两块 SSD：

- SSD A：正在进行大量写入。
- SSD B：只有少量写入。

如果只有一个全局回写线程：

```
唯一回写线程
      │
      ├── SSD A：大量回写
      │
      └── SSD B：少量回写
```

当 SSD A 的 I/O 很慢时，SSD B 的回写工作也可能受到影响。

因此，多线程回写可以提高并发能力。

现代 Linux 的回写体系会围绕不同的 backing device、CPU、工作队列和 cgroup 等因素组织回写任务。

不过，它并不是简单地给每个 CPU 固定分配一个独立回写线程，而是有更复杂的工作队列和上下文管理机制。





## 总结
我把这次的知识压缩成一张图：

```
                 open()
                   │
                   ▼
            路径解析、inode
                   │
                   ▼
              struct file
                   │
                   │
       ┌───────────┼────────────┐
       │           │            │
       ▼           ▼            ▼
     read()      write()       mmap()
       │           │            │
       ▼           ▼            ▼
   文件读取      文件写入      创建 VMA
       │           │            │
       ▼           ▼            ▼
   Cache Miss   Cache Miss    第一次访问
       │           │            │
       ▼           ▼            ▼
   读取 folio   准备 folio   Page Fault
       │           │            │
       ▼           ▼            ▼
       └───────────┼────────────┘
                   │
                   ▼
          address_space.i_pages
                   │
                   ▼
              XArray
                   │
                   ▼
             folio / Page
                   │
                   ▼
              DDR 物理页
                   │
        ┌──────────┴──────────┐
        │                     │
        ▼                     ▼
   Clean folio             Dirty folio
        │                     │
        ▼                     ▼
    可以回收              后台 Writeback
                              │
                              ▼
                             SSD
```

**最重要的三个认识：**

1. `open()` 主要建立文件访问关系，不等于加载文件内容。
2. `read()`、`write()` 和 `mmap()` 在访问尚未缓存的文件区域时，都可能让新的 folio 进入 Page Cache。
3. Page Cache 增长之后，Linux 还会通过回写和缓存回收机制动态控制它的占用。





# 模块，设备

## 模块

### 编译链，符号表，链接概念梳理

我们现在假设有main.c, 和add.c 这两个文件

`main.c`
```c
#include <stdio.h>

extern int add(int a, int b);

int main()
{
    int result = add(10, 20);
    printf("%d\n", result);
    return 0;
}
```


`add.c`
```c
int add(int a, int b)
{
    return a + b;
}
```

我们最终希望把这两个文件变成一个可以在 Linux 上运行的程序app。

![[Pasted image 20261209103636.png|394]]


#### 预处理

预处理器主要做三件事情：

- 展开 `#include`，将头文件内容引入。
- 展开 `#define`，将宏替换成对应内容。
- 处理 `#ifdef`、`#ifndef` 等条件编译指令。

**处理完成后，得到一个展开后的 C 文件**。

> 所以，预处理，本质上，还是c语言这种高级语言

```
gcc -E main.c -o main.i
```

这里的 `main.i` 仍然是 C 语言代码，只不过已经完成了预处理。


#### 编译

编译，就是把**C语言**，转变成**目标架构**的**指令集**的**汇编指令**

例如：
```
int add(int a, int b)
{
    return a + b;
}
```

在 x86-64 平台上，可能转换成类似下面的汇编代码：

```
add:
    mov eax, edi
    add eax, esi
    ret
```

这里：

- `mov`：数据传送指令。
- `add`：加法指令。
- `ret`：函数返回指令。
- `edi`、`esi`：按照 x86-64 System V ABI 约定，用于传递前两个整数参数的寄存器。
- `eax`：存放整数返回值的寄存器。

这个里面如果有出现地址，那应该全部都是VA虚拟地址。

执行：

```
gcc -S add.c -o add.s
```

就可以得到汇编文件。

> 这里main.c, add.c， 都是单独编译的，**所以main.c并不知道call add该跳转到那里去，不知道他的地址**

<mark style="background:#fff88f">因此，编译器实际上承担了将高级语言转换成底层机器指令的核心工作</mark>。



#### 汇编

上一阶段得到的是：

```
mov eax, edi
add eax, esi
ret
```

但 CPU 并不能直接执行这些字符串。

汇编器（Assembler）需要把它们转换成对应的二进制机器指令。

```
gcc -c add.c -o add.o
```

最终得到：

```
add.o
```

这个文件就是我们经常看到的**目标文件（Object File）**。

> 所以这里的汇编过程，仅仅只是把.S中的汇编指令，翻译成机器码而已

`.o` 文件不是纯粹的机器码文件。他已经是**一个ELF格式的文件了**，ELF类型是可重定位文件

所以，此时
- main.o
	- ELF_RET
- add.o
	- ELF_RET
**两个文件都是独立的，都有各自的ELF header，符号表，代码段，数据段这些内容，但是内容相互独立**。

下面详细来介绍ELF文件的构成

##### ELF格式
ELF 全称：**Executable and Linkable Format**
中文一般称为：**可执行与可链接格式。**

它是 Linux 等 Unix-like 系统广泛采用的二进制文件格式。你可以把 ELF 理解成一种标准化的二进制文件组织规范。

它规定：
- 文件开头应该有什么信息。
- 机器指令放在哪里。
- 全局变量放在哪里。
- 函数符号如何记录。
- 哪些地址需要在链接时修正。
- 程序运行时需要映射哪些内容。

所以，**ELF 并不等于可执行文件**。`.o`、`.ko`、可执行程序、`.so` 都可能是 ELF 文件

###### **ELF 的三种主要类型**

ELF Header 中有一个重要字段：

```
e_type
```

它用来表示 ELF 文件的类型。

| ELF 类型                                         | 宏定义     | 常见文件         | 用途                    |
| ---------------------------------------------- | ------- | ------------ | --------------------- |
| <mark style="background:#fff88f">可重定位文件</mark> | ET_REL  | `.o`、`.ko`   | 等待进一步**链接**或**装载重定位** |
| <mark style="background:#fff88f">可执行文件</mark>  | ET_EXEC | 普通可执行程序      | 可以被操作系统加载执行           |
| <mark style="background:#fff88f">共享目标文件</mark> | ET_DYN  | `.so`、PIE 程序 | 动态链接或位置无关执行           |

---

**1. 可重定位文件 ET_REL**
我们之前针对每个.c，**把他们处理成.o之后，得到可重定位文件**
```
gcc -c main.c -o main.o
gcc -c add.c -o add.o
```

这两个 `.o` 文件都是可重定位文件。

> 什么叫做可重定位？
> 因为在这个阶段(.o文件)，**经过了编译器和汇编器**，**但是还没有确定它们最终在内存中的绝对地址**，不知道加载到VA虚拟地址空间的哪里
>
> 比如，main.o里面，肯定有一个这个指令`call add`, 但是呢，编译汇编main.o的时候，编译器不知道add方法最终会在app这个可执行镜像的那个地址，也不知道在该进程的VA的哪里，也不知道add.o的代码段是如何和main.o的代码段如何拼接的搭配app的代码段的。
>
>【<mark style="background:#fff88f">重点</mark>】所以, 汇编器生成main.o（ELF_RET格式）的时候，**只能先生成一条调用指令**。并在这个main.o的ELF文件中，**留下一个需要修正的位置记录，这个位置对应的记录信息，就被存放在main.o这个ELF_RET文件的重定位表中**

![[Pasted image 20261209160854.png|529]]

所以，可重定位文件有两个重要特点：

- 它已经有机器指令了，但**不一定能够独立运行**。
- 它**可能存在尚未解析的外部符号**，以及**需要修正的地址**。

这就是为什么它需要链接器进一步处理


---

**2. 可执行文件 ET_EXEC**

下面我们在经过链接之后，就可以让不同的.o进行连接起来，从而得到app，这个**ELF_EXEC的可执行文件**

```
main.o
add.o
```

交给链接器。

```
gcc main.o add.o -o app
```

链接器会：

1. 将多个目标文件中的**相应 Section 合并**。
2. 查找符号表，找到 `add()` 函数的定义。
3. 解析 `main.o` 中对 `add()` 的引用。
4. 根据最终布局计算目标地址。
5. 修改机器指令中的相应地址或偏移量。
6. 生成最终的 ELF 文件。

> <mark style="background:#fff88f">section和segment的区别</mark>：
> 	**section**指的是功能性分区：代码段，数据段，......
> 	**segment**指的是权限分区：只读段，读写段, ......

> <mark style="background:#fff88f">ELF_RET里面的符号表是什么？</mark>
> 	你在编译 C 程序时，会定义**各种函数**、**全局变量**。
> 	这些**函数和全局变量**都会**对应符号**
> 	ELF 文件中通常通过`.symtab，.strtab`来保存**符号信息**和**符号名称**。
> 	![[Pasted image 20261209161636.png|383]]
> 	![[Pasted image 20261209161721.png|295]]


> <mark style="background:#fff88f">ELF_RET里面的可重定位表是什么？</mark>
> ![[Pasted image 20261209161900.png|483]]

最终得到：

```
app
```

对于传统非 PIE 的 Linux 可执行文件，它通常是 ET_EXEC 类型。

这个文件已经完成了静态链接所需的工作，**可以交给 Linux 加载器加载**。

---


**3. 共享目标文件 ET_DYN**

这种就是**ELF_RET可重定位文件**的另一种链接分化，前面可以链接成**ELF_EXEC可执行文件**。这种就叫做**静态链接**。因为add.o的代码<mark style="background:#d3f8b6">被合并到app这个ELF_EXEC的可执行镜像文件里面了</mark>，

还有一种链接方向，就是连接成**共享目标文件ELF_DYN**, 也就是`.so`, 也就是**动态链接库**。这就叫做**动态链接**。

<mark style="background:#fff88f">为什么需要共享库</mark>？

假设你的系统中有 100 个程序，都需要使用：

```
printf()
malloc()
memcpy()
```

**如果每个程序都把这些函数的机器码完整复制一份，那么就会造成大量重复**。

因此，我们可以把这些公共函数编译、链接成共享库：
```
add.so
```

**程序只需要记录自己依赖哪些共享库，以及需要使用哪些符号**。

运行时，由**动态链接器**负责加载共享库、解析符号、完成必要的重定位。

> 所以，<mark style="background:#fff88f">编译阶段的链接器</mark>，是把ELF_RET(.o) -> ELF_DYN(.so) 文件
> 而，<mark style="background:#fff88f">运行阶段的动态链接器</mark>，则是和加载器放在一起的概念，是在执行app的之后，跳转执行.so


```
ldd ./app
```

可以查看一个动态链接程序依赖哪些共享库。

ET_DYN 不仅用于 `.so`，现代 Linux 默认生成的 PIE 可执行程序通常也属于 ET_DYN


---





















#### 链接

前面我们已经理解了一下的流程
- .c
	- i
		- s
			- .o (ELF_RET)
				- .ko, app (ELF_EXEC) 静态链接
				- .so (ELF_DYN)          动态链接

下面我们来看看链接的具体过程，是如何操作每个.o 的符号表，可重定位表，以及各种段的。

##### 静态链接为例
先以静态链接为例：

![[Pasted image 20261209162840.png|500]]

> **.symtab就是符号表**， **.rela.text就是可重定位表**

<mark style="background:#fff88f">再来展示一下，每个.o的ELF文件的内部组成</mark>：
![[Pasted image 20261209162957.png|455]]


**Section（节）和 Segment（段）。**

这两个东西非常容易混淆。
- **Section** 主要服务于**编译、汇编和链接**，告诉链接器各类**内容如何组织**。
- **Segment** 主要服务于**程序加载**，告诉操作系统应该将 ELF 文件的**哪些区域映射到进程地址空间**。

链接器可以把：

```
.text
.rodata
```

<mark style="background:#d2cbff">组织到一个可读、可执行的 LOAD Segment 中</mark>。

```
.data
.bss
```

<mark style="background:#d2cbff">组织到另一个可读、可写的 LOAD Segment 中</mark>。

<mark style="background:#d3f8b6">Linux 加载程序时，主要根据 ELF 的 Program Header Table（程序头表）中的 PT_LOAD 等信息进行内存映射</mark>。

而不是简单地把整个 ELF 文件原封不动地复制到 DDR 中。

---

##### 动态链接为例
我们继续使用之前的 `main.c` 和 `add.c`，这次把它们改造成一个**动态链接的程序**，看看 `.so` 共享库究竟是怎么工作的。

`main.c`：

```c
#include <stdio.h>

extern int add(int a, int b);

int main()
{
    int result = add(10, 20);
    printf("%d\n", result);
    return 0;
}
```

`add.c`：

```c
int add(int a, int b)
{
    return a + b;
}
```

之前我们是这样编译的：

```
gcc -c main.c -o main.o
gcc -c add.c -o add.o

gcc main.o add.o -o app
```

这里链接器将 `main.o` 和 `add.o` 链接在一起，生成一个可执行程序。

现在我们换一种方式：**把 add.c 单独编译成共享库，让 main.c 在运行时调用它。**, 也就是**把 add.c 编译成共享库**

```
gcc -fPIC -c add.c -o add.o
gcc -shared add.o -o libadd.so
```

这里有两个重要参数：

- `-fPIC`：生成**位置无关代码**（Position Independent Code），使代码能够适应共享库被映射到不同虚拟地址的情况。
- `-shared`：告诉链接器生成**共享目标文件**，也就是 `.so`。

现在我们有：

```
add.c
  |
  | gcc -fPIC -c
  v
add.o
  |
  | gcc -shared
  v
libadd.so
```

可以查看 ELF 类型：

```
readelf -h libadd.so
```

你会发现：

```
Type: DYN (Shared object file)
```

也就是说，`libadd.so` <mark style="background:#fff88f">是一个 ELF ET_DYN 文件。</mark>


下面，我们开始**编译 main.c，但不把 add.c 链接进去**，<mark style="background:#fff88f">因为我们要在运行的时候，动态链接这个libadd.so的库</mark>

先**编译**
```
gcc -c main.c -o main.o
```

然后开始**链接**
```
gcc main.o -L. -ladd -o app
```

这里：

- `-L.`：告诉链接器去当前目录寻找共享库。
- `-ladd`：链接 `libadd.so`。

注意，<mark style="background:#fff88f">这次链接器并没有把 `add()` 的机器指令复制进 `app`。</mark>

它主要做了两件事情：
1. **检查** `libadd.so` 是否提供了 `add` 符号。
2. 在**最终程序中记录**对 `libadd.so` **的依赖**，以及**需要动态解析的符号引用**。

因此，最终生成的 `app` 仍然需要 `libadd.so` 才能正常运行。

最终，<mark style="background:#fff88f">我们查看自己的编译目录</mark>：

```
.
├── main.c
├── main.o       //ELF_RET
├── add.c
├── add.o        //ELF_RET
├── libadd.so    //ELF_DYN
└── app          //ELF_EXEC
```

我们查看 app 的依赖：

```
ldd ./app
```

可能看到：

```
linux-vdso.so.1
libadd.so => ./libadd.so
libc.so.6 => /lib/.../libc.so.6
/lib64/ld-linux-x86-64.so.2                   //动态链接器，负责运行时的动态链接工作
```

其中：

- `libadd.so`：<mark style="background:#fff88f">我们自己编写的共享库。</mark>
- `libc.so.6`：C 标准库，提供 `printf()` 等函数。
- `ld-linux-x86-64.so.2`：动态链接器，负责程序运行时的动态链接工作。

这里也能看到，实际上我们的 `main.c` 中还有一个 `printf()`，它同样依赖动态共享库 libc。


<mark style="background:#fff88f">目前，我们已经得到了app这个ELF_EXEC了，我们接下来，就要开始执行了</mark>

Linux 内核首先通过 `execve()` 加载 `app`文件。
但是，**内核不会自己完成所有共享库的符号解析工作**。

![[Pasted image 20261209164908.png|458]]

这里有一个值得注意的地方：

动态链接器加载 `libadd.so` 后，**并不是简单地把整个共享库复制到 app 后面，而是把共享库映射到当前进程的虚拟地址空间中**。

![[Pasted image 20261209165000.png|450]]

**所以动态链接，就是在加载运行时的用户地址空间的时候，给你拼接上去**。


<mark style="background:#fff88f">至于具体是如何调用共享库里面的方法的呢，这边主要是动态链接器的工作了，简单了解一下</mark>
![[Pasted image 20261209165443.png|352]]

**例如第一次调用 `add()` 时，动态链接器可以解析它的真实地址，并更新 GOT 中对应的表项。后续调用就可以直接通过 GOT 找到目标函数**


##### 静态链接vs动态链接 总结

![[Pasted image 20261209170221.png]]















---
#### 回过头看.ko文件

例如你编写一个内核模块：

```c
#include <linux/module.h>
#include <linux/kernel.h>

static int __init hello_init(void)
{
    printk("Hello Kernel\n");
    return 0;
}

static void __exit hello_exit(void)
{
    printk("Goodbye Kernel\n");
}

module_init(hello_init);
module_exit(hello_exit);

MODULE_LICENSE("GPL");
```

编译之后：

```
hello.ko
```

它是**ELF ET_REL**, 所以**和.o文件是一类的**， <mark style="background:#fff88f">它本质上就是一个 ELF 可重定位文件</mark>。

为什么不是普通的 ET_EXEC 可执行文件？

因为内核模块不是一个独立进程，不需要 Linux 像执行普通应用程序那样为它创建独立的用户态地址空间。

**因此它需要被加载到当前运行的内核地址空间中**。<mark style="background:#fff88f">所以，他需要后面被当成模块，被拆分代码段，数据段，符号表什么的，看看他提供了什么函数啊，提供了哪些全局变量，然后把他添加到我们的kernel镜像这个大的app中</mark>

![[Pasted image 20261209163430.png|585]]


这里有一个非常重要的联系：

假设你的模块中调用了：

```c
printk("Hello Kernel\n");
```

那么 `printk` 并不是在你的模块源码中定义的，而是在内核中定义的（因此，肯定需要链接器进行连接起来）。

<mark style="background:#fff88f">编译模块时，编译器并不知道当前运行的 Linux 内核中 `printk` 的实际地址。</mark>

因此，在 `.ko` 文件中：

```
printk
```

<mark style="background:#fff88f">是一个等待解析的外部符号</mark>。

<mark style="background:#fdbfff">内核模块加载器会从内核的符号表中找到 `printk`，再结合重定位信息修正模块中的调用位置</mark>。

这就是为什么你之前学习的：

```
EXPORT_SYMBOL(printk);
```

以及模块导出符号表非常重要。

<mark style="background:#fff88f">内核通过导出符号机制，允许模块引用内核或者其他模块提供的符号</mark>。

**所以，内核模块本质上就是一种可以在运行时由内核加载、进行符号解析和重定位的 ELF 可重定位文件。**

---

### linux内核 insmod .ko模块

下面，我们来了解一下linux内核如何来动态的链接安装模块

我们先来了解一下linux image镜像是个什么样子吧

#### linux内核镜像格式

以 x86-64 Linux 为例，内核编译后会产生：

| 文件           | 含义                   |
| ------------ | -------------------- |
| `vmlinux`    | 未压缩的内核 ELF 文件        |
| `bzImage`    | 经过启动封装、通常经过压缩的内核启动镜像 |
| `System.map` | 内核符号地址映射表            |
| `.ko`        | 可加载内核模块              |


其中最重要的是：`vmlinux`, 它通常是一个 **ELF ET_EXEC 文件**，包含完整的内核代码、数据以及符号信息。

但它和普通用户态 app 有一个重要区别：

**普通 app 由 Linux 内核的 ELF 加载器加载；Linux 内核本身则由 Bootloader、内核解压代码和架构相关的启动代码装载。**

例如 x86-64 的 `bzImage` 并不是一个可以直接交给普通 `execve()` 使用的 ELF 文件。

RISC-V 也有自己的启动流程，通常会涉及 OpenSBI 将控制权交给 Linux 内核。


#### 模块如何被加载到linux 内核镜像中

一个模块的ko文件，就是一个.o的可重定向文件。

当我们执行insmod的时候，这个本质上会触发系统调用

实际流程是：

```
insmod hello.ko
       |
       v
用户态程序
       |
       | init_module() / finit_module()
       v
Linux 内核
       |
       v
内核模块加载器
       |
       +---- 解析 ELF 文件
       |
       +---- 分配模块内存
       |
       +---- 加载代码段和数据段
       |
       +---- 解析未定义符号
       |
       +---- 执行重定位
       |
       +---- 完成模块初始化
       |
       v
调用 hello_init()
```

这里**内核模块加载器实现了链接器的一部分核心功能**。


所以，当linux内核启动后，DDR的内存布局如下：
![[Pasted image 20261209192748.png|496]]

假设你执行：

```
insmod hello.ko
```

内核模块加载器解析 `.ko` 文件后，会通过内核内存分配机制，为模块分配独立的内存。

注意，这里是通过建立在**内存分配机制**上，才实现的，

![[Pasted image 20261209192839.png|472]]

这里最关键的是：

**模块有自己独立的代码和数据内存区域，并不会直接追加到原有内核镜像的** `.text` **和** `.data` **后面。**

这也意味着：
- 卸载模块时，可以释放模块自己的内存。
- 加载多个模块时，**每个模块都有独立的内存布局**。
- <mark style="background:#fff88f">模块可以引用内核提供的函数</mark>。
- 内核可以维护每个模块自己的生命周期和状态。

实际 Linux 内核中还会根据内存权限、架构和配置，将模块代码、只读数据、可写数据等放入不同的内存区域。


<mark style="background:#fff88f">那模块被加载到分配的内存上后，内核kernel，和这个模块，要如何互相链接呢</mark>？
- 比如模块需要printk方法，肯定需要kernel导出printk的符号到符号表
- 又比如，内核需要调用add方法，但是肯定需要知道add方法在模块的内存地址

这就是上面那个insmod的底层实现了

实际流程是：

```
insmod hello.ko
       |
       v
用户态程序
       |
       | init_module() / finit_module()
       v
Linux 内核
       |
       v
内核模块加载器
       |
       +---- 解析 ELF 文件
       |
       +---- 分配模块内存
       |
       +---- 加载代码段和数据段
       |
       +---- 解析未定义符号
       |
       +---- 执行重定位
       |
       +---- 完成模块初始化，也就是由内核调用注册的模块init方法
       |
       v
调用 hello_init()
```

也就是说，linux内核镜像，和add模块，建立链接，是在内核模块加载器里面，执行**重定位**来实现的。

假设你的模块中有：

```
static int __init hello_init(void)
{
    printk("Hello Kernel\n");
    return 0;
}
```

编译得到的 `hello.ko` 中：

```
模块符号表：

hello_init     已定义
hello_exit     已定义
printk         未定义
```

为什么 `printk` 未定义？

因为 `printk` 的实现位于**内核本身**，而不是模块中。
**内核模块加载器会**：
1. 从当前内核导出的符号表中查找 `printk`。
2. 获取 `printk` 在内核中的地址。
3. 根据 `.ko` 中的**重定位表，找到需要修改的指令位置**。
4. 将**正确的地址或相对偏移写入模块代码**。

这样，模块中的 `printk()` 就可以正常调用内核中的 `printk()` 了。

例如内核中存在：

```
int my_function(int x)
{
    return x * 2;
}

EXPORT_SYMBOL(my_function);
```

内核编译时，会把这个符号加入内核的导出符号信息中。

模块中：

```
extern int my_function(int x);

static int __init hello_init(void)
{
    return my_function(10);
}
```

模块编译后：

```
hello.ko:

my_function    UND
```

加载时：

```
hello.ko 的未定义符号
          |
          v
内核导出符号表
          |
          v
找到 my_function
          |
          v
获取函数地址
          |
          v
重定位模块中的调用位置
```

注意，并不是内核所有函数都能被模块引用，通常只有导出的符号才能通过模块符号解析机制使用，还需要满足许可证、命名空间等相关约束。

![[Pasted image 20261209203733.png|589]]



### insmod和module_install的区别

我现在已经用host服务器上的/lib/module/version/build/下的Kbuild编译环境，在源码外面编译了一个hello.c的模块

```txt
[2346646.967479] hello: module verification failed: signature and/or required key missing - tainting kernel  
[2346646.968608] hello  
[2346663.965081] bye
```

**然后insmod, rmmod，已经成功了**

那么问题又来了
**insmod 和 modules_install 有什么区别？/lib/modules 又是什么**

这对应两个不同的行为：实际上存在两个完全不同的操作：
- 将模块文件安装到**磁盘文件系统**。
- 将模块加载到**正在运行的内核中**。

首先：

```
/lib/modules/
```

就是 <mark style="background:#fff88f">Linux 根文件系统</mark>中的一个普通目录。

例如 Ubuntu：这个其实就是host主机服务器的ubuntu系统的磁盘文件

```
/lib/modules/
    ├── 6.8.0-xx-generic/
    │   ├── kernel/
    │   │   ├── drivers/
    │   │   ├── fs/
    │   │   └── net/
    │   ├── modules.dep
    │   ├── modules.alias
    │   └── modules.symbols
    │
    └── 其他内核版本/
```

它里面存放的是**不同内核版本对应的模块文件**，以及**模块依赖**、**别名等索引信息**。

注意：

**它属于磁盘文件系统，不属于内核运行时的模块内存区域。**

这些 `.ko` 文件都还只是**磁盘上的普通文件**。

它们并没有因为存在于 `/lib/modules` 就自动进入内核。

---

##### **insmod：把磁盘中的模块加载到内核内存**


```
sudo insmod ./hello.ko
```

它直接指定一个 `.ko` 文件。

然后：

```
磁盘
│
└── ./hello.ko
       |
       | insmod
       ▼
内核模块加载器
       |
       ▼
解析 ELF
       |
       ▼
分配内存
       |
       ▼
符号解析 + 重定位
       |
       ▼
执行初始化函数
       |
       ▼
模块进入运行状态
```

所以 `insmod` 不会自动把文件复制到 `/lib/modules`。

它只负责将模块加载到当前正在运行的内核。


##### **modules_install：把模块文件安装到磁盘**

```
sudo make -C "$KDIR" M="$PWD" modules_install
```

这个命令的工作是：

将编译生成的 `.ko` 文件**安装到目标内核对应的模块目录**。

例如：

```
/lib/modules/6.8.0-xx-generic/
```

对于外部模块，通常会放到：

```
/lib/modules/6.8.0-xx-generic/updates/
```

具体安装目录可以通过安装规则和发行版配置调整。

<mark style="background:#fff88f">这个操作并不会把模块加载到正在运行的内核</mark>。

因此：

| 命令                | 做什么           | 是否修改运行时内核 |
| ----------------- | ------------- | --------- |
| `make`            | 编译生成 `.ko`    | 否         |
| `insmod`          | 加载模块到内存       | 是         |
| `rmmod`           | 卸载内存运行中的模块    | 是         |
| `modules_install` | 将 `.ko` 安装到磁盘 | 否         |
| `modprobe`        | 查找并加载模块       | 是         |
| `depmod`          | 生成模块依赖索引      | 否         |

##### **modprobe** 自动安装依赖模块的insmod

```
module_A.ko
    |
    +---- 依赖 module_B.ko
```

如果你直接执行：

```
sudo insmod module_A.ko
```

内核会尝试解析 `module_A` 依赖的符号。

如果 `module_B` 没有加载，那么可能出现：

```
Unknown symbol
```

而：

```
sudo modprobe module_A
```

就不一样了。

`modprobe` 是用户空间的模块管理工具。

它会读取：

```
/lib/modules/<kernel-version>/
```

下面的依赖信息，自动查找并加载所需的依赖模块。

所以：

- `insmod`：直接加载指定路径的模块。
- `modprobe`：根据模块名称和依赖关系查找、加载模块。

![[Pasted image 20261209211602.png|514]]






### 编译环境的要素

我们前面经常会碰到，比如编译内核，编译模块等等，经常被一堆编译环境和指令弄得头晕，还提到什么Kbuild环境，这个到底是什么东西，下面就来整理一下，编译到底需要哪些东西：

先区分一下以下的概念

- **Kbuild**：Linux 内核自己的构建系统，负责组织和管理编译过程。
	- <mark style="background:#fff88f">这个就是源码+Makefile+Kconfig</mark>
	- ![[Pasted image 20261210093056.png|463]]
	- ![[Pasted image 20261210093119.png|459]]
- **Toolchain（工具链）**：真正执行编译、汇编、链接的工具，例如 GCC、AS、LD。
	- <mark style="background:#fff88f"> 交叉编译工具链，gcc-xxx什么的</mark>
	- ![[Pasted image 20261210093220.png|484]]
- **Kernel Build Directory（内核构建目录）**：提供目标内核的头文件、配置、构建规则、符号信息等。
	- `/lib/modules/$(uname -r)/build` 并不是编译器，也不是一套独立的 Kbuild 系统。它是一个**指向**特定内核构建**目录**的符号链接，里面包含了**编译**<mark style="background:#fff88f">针对这个内核的</mark>**外部模块**所需要的头文件、配置和构建产物。而且，**编译整个 Linux 内核，不需要依赖这个目录。**
	- 所以你看到，就是针对host主机的外部模块，相当于<mark style="background:#d2cbff">运行时编译环境</mark>，<mark style="background:#b1ffff">你可以把他简单理解为一个内核镜像的符号表</mark>


---


说那么多，我用一个简单的x86的ubuntu上，编译riscv的linux kernel就明白了

假设你从 GitHub 下载了 Linux 内核源码：

```
/home/user/
    |
    +── linux/             # 内核源码目录
```

里面有：

```
linux/
├── Makefile
├── Kconfig
├── arch/
├── drivers/
├── fs/
├── include/
├── kernel/
├── mm/
└── scripts/
```

这些是 Linux 内核的源代码和 Kbuild 构建规则。

现在你执行：

```
cd linux

make ARCH=riscv \
     CROSS_COMPILE=riscv64-linux-gnu- \
     defconfig
```

**Kbuild 默认将构建产物放在源码目录里面。**

```
linux/
├── Makefile
├── arch/
├── drivers/
├── include/
├── kernel/
├── mm/
├── scripts/
│
├── .config
├── Module.symvers
├── vmlinux
├── System.map
└── include/generated/
```

也就是说：源码和构建产物混合在一起。<mark style="background:#b1ffff">这是 Linux 内核默认的构建方式</mark>。

**如果想把构建产物单独放到 linux-build，需要 O 参数**

Linux Kbuild 提供了一个参数：

```
O=<output_directory>
```

意思是：**指定一个独立的目录，用于存放内核构建过程中产生的配置文件、生成文件和编译产物。**

例如：

```
cd /home/user/linux

make O=/home/user/linux-build \
     ARCH=riscv \
     CROSS_COMPILE=riscv64-linux-gnu- \
     defconfig
```

这时 Kbuild 会自动创建 `linux-build` 目录（如果不存在），并将构建输出放到里面。

![[Pasted image 20261210102918.png|456]]

注意：这里的 `linux-build` 是我随意取的名称，你完全可以叫：

```
build/
output/
riscv-build/
kernel-output/
```

都可以。

**那么，linux-build 是什么时候产生的？**

不是必须等整个 Linux 内核编译完成才产生。

而是从第一次执行带 `O=` 的 Kbuild 命令时，就可以创建这个目录。

完整过程：

**第一步：配置内核**

```
make O=../linux-build \
     ARCH=riscv \
     CROSS_COMPILE=riscv64-linux-gnu- \
     defconfig
```

生成：

```
linux-build/
└── .config
```

**第二步：准备构建环境**

```
make O=../linux-build \
     ARCH=riscv \
     CROSS_COMPILE=riscv64-linux-gnu- \
     modules_prepare
```

生成必要的头文件、配置相关文件和构建辅助产物。

**第三步：完整编译内核**

```
make O=../linux-build \
     ARCH=riscv \
     CROSS_COMPILE=riscv64-linux-gnu- \
     -j$(nproc)
```

这时才会产生完整的内核编译产物，包括 `vmlinux` 和相应的 `Module.symvers` 等。

特别注意：如果启用了 `CONFIG_MODVERSIONS`，单独执行 `modules_prepare` 不会生成完整的 `Module.symvers`，需要完整构建内核。


**最后，如何使用 linux-build 编译外部模块？**

假设你现在有：

```
/home/user/
├── linux/
├── linux-build/
└── hello/
    ├── hello.c
    └── Makefile
```

你想给刚才编译的 RISC-V 内核增加一个外部模块。

那么：

```
cd /home/user/hello

make -C /home/user/linux \
     O=/home/user/linux-build \
     ARCH=riscv \
     CROSS_COMPILE=riscv64-linux-gnu- \
     M=$PWD \
     modules
```

|参数|含义|
|---|---|
|`-C /home/user/linux`|使用这份 Linux 源码树中的 Kbuild|
|`O=/home/user/linux-build`|使用对应的内核构建输出目录|
|`ARCH=riscv`|目标架构是 RISC-V|
|`CROSS_COMPILE=...`|使用 RISC-V 交叉编译工具链|
|`M=$PWD`|外部模块源码目录|
|`modules`|编译外部模块|

这样得到的 `.ko` 就是针对这份 RISC-V 内核构建环境编译的。



---





## 编译linux内核源码

下面我来实战编译一下内核源码
![[Pasted image 20261210144019.png|496]]

需要准备以下内容：
- **源码树**
- **编译工具链**
- **Make，python工具依赖**

- **指定目标架构ARCH**
- **执行make defconfig，得到.config，配置好内核的各种Kconfig，选择编译哪些功能**
- **指定O=，也就是配置生成文件，符号表的构建输出目录**


---

1. <mark style="background:#fff88f">拉取linux内核源码，然后解压</mark>
```shell
wget https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-6.6.164.tar.xz
tar -xf linux-6.6.164.tar.xz
```

**这就是干净的linux内核源码**
```txt
(qemu) liangji@ubun:~/LINUX/linux_kernel/linux-6.6.164$ ls  
arch COPYING Documentation include ipc kernel MAINTAINERS net samples sound virt  
block CREDITS drivers init Kbuild lib Makefile README scripts tools  
certs crypto fs io_uring Kconfig LICENSES mm rust security usr
```


2. <mark style="background:#fff88f">安装编译内核需要的工具环境</mark>
```
sudo apt update

sudo apt install -y \
    build-essential \
    flex \
    bison \
    bc \
    libssl-dev \
    libelf-dev \
    libncurses-dev \
    dwarves
```


3. <mark style="background:#fff88f">开始配置我们的编译目标.config</mark>
这一步就是执行make defconfig, 目标是生成.config

直接执行`make defconfig`之后, 
- 因为我们没有指定目标架构ARCH，所以**默认本机同样的架构**，也就是x86_64, 
- 然后也没有指定编译工具链，所以使用**默认编译工具链**，也就是**本机的x86_64的gcc工具链**

![[Pasted image 20261210153455.png|461]]

可以看到，**是直接挪用的默认的x86_64_defconfig的默认配置作为.config**的
![[Pasted image 20261210153535.png|472]]


4. <mark style="background:#fff88f">menuconfig，进一步配置我们的需求</mark>

执行`make menuconfig`, 可以用可视化界面来配置我们的.config，如果失败，说明少一些工具，apt-get install安装就好了

先来了解一下，配置的规则，
```txt

	---> 表示有子配置
	[*] 表示使能
	[*] Networking support --->，  表示既能整体勾选，也有子配置
	-*- Enable the block layer --->，  表示这项在当前配置下已启用，状态受其他配置约束，无法直接在这一行切换。你仍然可以进入子菜单
	
进入【驱动配置】后，还会有
	<*> 表示编译进内核
	<M> 表示编译成.ko的外部模块
	<> 表示不编译
```


我们来看一下首页，有哪些可以配置的

![[Pasted image 20261210153712.png|416]]


<mark style="background:#fdbfff">内核要运行在什么机器上</mark>

| 截图中的菜单                                  | 它负责什么                                                                                                                                                                                              |
| --------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **General setup**                       | 内核的<mark style="background:#fff88f">通用设置</mark>。比如<mark style="background:#fff88f">版本号后缀、内核抢占模式、进程间通信机制</mark>，以及启动时使用的初始内存文件系统 `initramfs`。                                                       |
| **64-bit kernel**                       | 决定构建 64 位还是 32 位 x86 内核。你图里已经启用，对应 x86_64。                                                                                                                                                         |
| **Processor type and features**         | 内核怎样使用 <mark style="background:#fff88f">CPU 和平台特性</mark>。比如是否<mark style="background:#fff88f">支持多个 CPU 核心（SMP</mark>）、最多支持多少个逻辑 CPU、是否<mark style="background:#fff88f">支持 NUMA</mark>，以及针对哪类处理器优化。 |
| **Mitigations for CPU vulnerabilities** | 针对处理器硬件漏洞的缓解措施，例如 Spectre、Meltdown。这些选项会影响内核怎样处理某些权限切换和推测执行风险。                                                                                                                                     |
| **Power management and ACPI options**   | <mark style="background:#fff88f">电源</mark>和固件管理，包括挂起、休眠、CPU 调频和空闲状态。ACPI 还让内核读取固件提供的设备和电源信息。                                                                                                       |
| **Bus options (PCI etc.)**              | 和 x86 总线有关的平台设置。这个标题保留了 `PCI` 字样，但在 6.6 系列中，查找常用的 PCI 支持选项时，主要看 **Device Drivers → PCI support**。                                                                                                  |
| **Binary Emulations**                   | x86 用户程序的二进制兼容能力。典型例子是让 <mark style="background:#fff88f">64 位内核运行旧的 32 位 x86 程序</mark>。后面看到的 **Executable file formats** 则负责识别 ELF 等文件格式。                                                          |
| **Virtualization**                      | 主要是让这份<mark style="background:#fff88f">内核提供 KVM 等虚拟化能力</mark>。如果你在服务器上用 QEMU 启动自己编译的 Linux，服务器是**宿主机**，你编译的是**客户机内核**。QEMU 使用 KVM 加速依赖宿主机的 KVM 支持；客户机使用的 virtio 磁盘和网卡驱动在 **Device Drivers** 里。     |

<mark style="background:#fdbfff">内核怎样运行程序、管理资源和访问设备</mark>

| 截图中的菜单                                                     | 它负责什么                                                                                                                                                             |
| ---------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **General architecture-dependent options**                 | 各种依赖架构和工具链支持的通用机制。比如探测内核函数执行的 Kprobes、探测用户程序的 Uprobes。前面的 **Processor type and features** 更关注 x86 机器本身，这里更关注<mark style="background:#fff88f">架构能为内核提供哪些机制</mark>。 |
| **Enable loadable module support**                         | 让内核在运行后加载 `.ko` <mark style="background:#fff88f">模块</mark>。子项包括模块卸载、版本校验和签名。比如系统启动后用 `modprobe` 加载一个驱动，就用到了这部分能力。                                                 |
| **Enable the block layer**                                 | <mark style="background:#fff88f">块设备的通用读写层</mark>。硬盘、SSD 和虚拟磁盘都可以表现为块设备。这一层处理“读写哪些数据块”，具体磁盘由相应驱动访问。                                                               |
| **Executable file formats**                                | 内核怎样<mark style="background:#fff88f">识别并启动用户程序</mark>。例如 ELF 加载器负责常见的 Linux 可执行文件，脚本支持负责识别 `#!/bin/sh` 这样的解释器声明。                                                  |
| **Memory Management options**                              | 内核怎样分配、组织和回收<mark style="background:#fff88f">内存</mark>。典型内容有交换空间（swap）、大页、内存压缩和内存热插拔。                                                                             |
| **Networking support**                                     | <mark style="background:#fff88f">网络协议</mark>和数据处理机制，例如 Unix 域套接字、TCP/IP、IPv6、网桥和包过滤。以 QEMU 为例，TCP/IP 协议栈在这里，虚拟网卡的驱动在下一项。                                          |
| **<mark style="background:#fff88f">Device Drivers</mark>** | 内核怎样操作具体设备。QEMU 实验里常见的有 **virtio 磁盘、virtio 网卡、串口控制台**。以后如果你指定了 `console=ttyS0`，串口驱动和串口控制台支持就在这一大类里找。                                                              |
| **File systems**                                           | 内核能<mark style="background:#fff88f">识别和挂载哪些文件系统</mark>。除了磁盘上的 ext4、XFS、Btrfs，还有内存中的 tmpfs，以及向用户空间展示内核信息的 `/proc`、`/sys`。                                          |

<mark style="background:#fdbfff">安全、公共代码和内核调试</mark>

| 截图中的菜单                | 它负责什么                                                                                                                     |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **Security options**  | 系统<mark style="background:#fff88f">安全策略</mark>与访问控制框架，例如 SELinux、AppArmor、Yama。它关心的问题包括“这个进程有没有权限访问这个资源”。                 |
| **Cryptographic API** | 给内核其他部分提供哈希、<mark style="background:#fff88f">加密、解密等能力</mark>，例如 SHA-256 和 AES。磁盘加密和部分网络协议会调用这些实现。                         |
| **Library routines**  | 多个内核子系统<mark style="background:#fff88f">复用的公共算法</mark>和辅助代码，例如 CRC 校验和压缩、解压缩例程。许多选项会由需要它们的驱动或子系统自动选中。                     |
| **Kernel hacking**    | 内核开发、<mark style="background:#fff88f">调试</mark>和故障诊断。比如生成调试信息以便用 GDB 对照源码、用 ftrace 跟踪执行过程、用 KASAN 检查内核内存错误。你截图里的光标就停在这一项。 |



5. 配置完成，开始编译

```
make -j$(nproc)
```
![[Pasted image 20261210155724.png|343]]

至此，目标x86_64架构的内核编译完成。

![[Pasted image 20261210155811.png]]

以下就是我们需要的内核压缩镜像bzImage，以及解压镜像vmlinux


<mark style="background:#fff88f">6. 清除编译结果</mark>
![[Pasted image 20261210155916.png|616]]




---
<mark style="background:#fff88f">7. riscv编译</mark>

下面我们又来用build_kernel.sh编译ARCH=riscv架构的linux

![[Pasted image 20261210161340.png|365]]

这里我的交叉编译工具链，使用的是riscv64-unknown-elf-, 注意，这里会编译失败，原因是工具链的问题，**虽然能编译很多东西，但是最终失败了**

![[Pasted image 20261210161433.png|562]]

这说明链接器已经安装，也能运行。前面那么多 `.o` 文件能成功生成，也是因为那些步骤只需要编译；<mark style="background:#d2cbff">到了生成 vDSO 这一步</mark>，内核需要把几个 `.o` 链接成共享对象，才遇到这个限制，也就是**链接器（编译工具链）功能不够全面**

**你装的是面向 RISC-V 裸机的工具链，它的链接器不支持这次 Linux 内核构建需要的 `-shared` 功能。**

**如果你的目标是编译 RISC-V Linux 内核**，<mark style="background:#fff88f">换用 Linux 目标的交叉工具链</mark>

```shell
sudo apt install gcc-riscv64-linux-gnu binutils-riscv64-linux-gnu
```


<mark style="background:#fff88f">所以替换交叉编译工具链后，就可以完成正常的RISCV64架构的linux内核的交叉编译了</mark>

![[Pasted image 20261210162555.png]]
**这个时候的压缩镜像也变成了Image.gz了**

| 文件                         | 含义                                                                             |
| -------------------------- | ------------------------------------------------------------------------------ |
| `vmlinux`                  | 链接完成的 ELF 格式内核，保留符号信息，方便用 `gdb`、`nm` 或 `readelf` 分析。                           |
| `arch/riscv/boot/Image`    | 从 `vmlinux` 生成的未压缩 RISC-V 启动镜像。后面用 `qemu-system-riscv64` 启动时，可以把它传给 `-kernel`。 |
| `arch/riscv/boot/Image.gz` | 对 `Image` 做 gzip 压缩得到的文件，就是日志里提示 `is ready` 的那个。                               |
|                            |                                                                                |

![[Pasted image 20261210163306.png|456]]


---
<mark style="background:#fff88f">8. 开始编译目标内核的外部模块</mark>
![[Pasted image 20261210164630.png]]


同样外部模块也要指定，ARCH，CROSS_COMPILE, 和内核源码保持一致，注意-C是要指定内核链接库的

![[Pasted image 20261210164734.png|650]]


至此，就完成了模块章节的全部学习内容

---

## 设备模型

Linux 内核里面有成千上万个设备、驱动、总线和控制器。

如果每个驱动都自己定义对象、自己管理生命周期、自己维护父子关系，那么内核将会非常混乱。

因此 Linux 引入了一套**通用对象模型**。

它的核心就是：
- kobject
- ktype
- kset

### kobject **内核对象**

首先看结构体：
```c
struct kobject {
    const char *name;
    struct list_head entry;
    struct kobject *parent;
    struct kset *kset;
    struct kobj_type *ktype;
    struct kernfs_node *sd;
    struct kref kref;
    ...
};
```

这里可以先把 kobject 理解为：

**Linux 内核中用于统一管理对象生命周期、引用计数、层次关系以及 sysfs 表示的基础结构。**

我们逐个理解它的成员。

| 成员     | 作用                                                          |
| ------ | ----------------------------------------------------------- |
| name   | 对象<mark style="background:#fff88f">名称</mark>                |
| entry  | 用于加入 **kset** 的<mark style="background:#fff88f">链表节点</mark> |
| parent | <mark style="background:#fff88f">父对象</mark>                 |
| kset   | 所属的<mark style="background:#fff88f">对象集合</mark>             |
| ktype  | <mark style="background:#fff88f">对象类型</mark>及其操作规则          |
| sd     | 对应的 <mark style="background:#fff88f">sysfs 节点</mark>        |
| kref   | <mark style="background:#fff88f">引用计数</mark>管理              |

特别注意：kobject 不是具体的硬件设备。

<mark style="background:#fff88f">它是一个通用的内核对象管理基础设施</mark>。

例如：

```
struct device {
    struct device *parent;
    struct device_private *p;
    struct kobject kobj;
    ...
};
```

你看，Linux 的 `struct device` 内部包含了一个 `kobject`。因此，Linux 设备模型可以在统一的对象管理机制上构建更复杂的设备对象。


### ktype 管理规则类型

既然 kobject 是一个通用对象，那么不同类型的对象，应该有不同的管理方式。例如：

- 对象释放时，**如何释放资源**？
- **sysfs 属性应该如何读写**？
- 对象应该暴露哪些**默认属性**？

这些规则由 `kobj_type` 描述。

```
struct kobj_type {
    void (*release)(struct kobject *kobj);
    const struct sysfs_ops *sysfs_ops;
    const struct attribute_group **default_groups;
    ...
};
```

可以这样理解：
- kobject：一个具体的对象实例。
- kobj_type：这个对象所属类型的管理规则。

例如：

```
DDR 中：

kobject_A 实例
    |
    +---- ktype_A

kobject_B 实例
    |
    +---- ktype_A

kobject_C 实例
    |
    +---- ktype_B
```

A 和 B 属于相同类型，因此可以共用一套管理规则。C 属于另一种类型，因此使用另一套规则。


### kset
如果说 kobject 管理单个对象，那么 kset 就是管理一组 kobject 的集合。例如：

```
kset
  |
  +---- kobject_A
  |
  +---- kobject_B
  |
  +---- kobject_C
```

它除了管理对象集合之外，<mark style="background:#fff88f">还具有自己的 kobject</mark>，因此也可以进入整个设备模型的层次结构。

kset 还参与对象的组织和 <mark style="background:#fff88f">uevent 事件处理</mark>。


### 对kobject的操作api

接下来就是一系列 API。
```
kobject_init()
kobject_add()
kobject_init_and_add()
kobject_del()         //sysfs层次结构中移除kobj对象
kobject_get()         //增加kobj的引用计数   = 获取
kobject_put()         //减少kobj的引用计数， =  放回
```

其中最重要的是：

**kobject****_****put()**

它会减少对象的引用计数。当<mark style="background:#fff88f">引用计数归零时，内核会调用对应 ktype 中的 `release()` 回调，完成对象释放</mark>。

注意，`kobject_del()` 和 `kobject_put()` 不是一回事：
- `kobject_del()`：从 sysfs 层次结构中移除对象。
- `kobject_put()`：减少引用计数，必要时触发对象释放。

这与你前面学习的内核内存管理、引用计数和对象生命周期管理有直接联系。


那为什么需要引用计数呢？假设：

```
驱动 A 创建了一个设备对象。

其他内核模块也获得了这个对象的引用。

驱动 A 想要释放设备对象。
```

如果直接释放内存，其他模块可能还在访问它，就会发生 UAF（Use After Free）。因此：

```
创建对象：
refcount = 1

其他模块获得引用：
refcount = 2

驱动 A 释放自己的引用：
refcount = 1

其他模块释放引用：
refcount = 0

调用 release()
释放对象
```

这就是引用计数的核心价值。



## sysfs
前面讲了 kobject。现在考虑一个问题：<mark style="background:#fff88f">内核中存在大量 kobject，但是用户空间如何观察它们？</mark>

例如，我想知道：

- 当前有哪些设备？
- 某个设备属于哪个总线？
- 某个设备的运行状态是什么？
- 某个设备的配置参数是什么？

Linux 提供了 sysfs。它是一个虚拟文件系统，通常挂载在：
```
/sys
```

例如：

```
/sys
├── devices
│   ├── platform
│   ├── pci0000:00
│   └── virtual
│
├── bus
│   ├── pci
│   ├── usb
│   └── platform
│
├── class
│   ├── net
│   ├── block
│   └── tty
│
└── dev
    ├── char
    └── block
```

这里可以看到：sysfs 将内核设备模型中的**对象关系**，**以目录和文件的形式暴露出来**。

---
下面看一下，sysfs伪文件系统，是如何和kobj对象的组织关系，给解析出来的

当**一个 kobject 注册到设备模型中时**，通常会**在 sysfs 中创建对应的目录节点**。例如：

```
kobject_init_and_add(&obj->kobj,
                     &obj_ktype,
                     parent,
                     "my_device");
```

那么对应的 sysfs 中可能出现：

```
/sys/.../my_device/
```

注意：具体路径取决于 parent 的层次关系。也就是说：

**kobject 是内核中的对象，sysfs 是它在用户空间中的文件系统表示。**

---

例如，想给设备添加一个属性：
```
/sys/.../my_device/value
```

用户空间可以执行：
```
cat /sys/.../my_device/value
```

读取设备的某个参数。也可以：
```
echo 100 > /sys/.../my_device/value
```
修改参数。

**驱动中通常通过属性回调实现**：<mark style="background:#fff88f">最终修改的都是一个设备实例的kobj字段的内存</mark>
```
//sysfs读取回调
static ssize_t value_show( 
    struct kobject *kobj,
    struct kobj_attribute *attr,
    char *buf)
{
    return sysfs_emit(buf, "%d\n", 100);
}

//sysfs写入回调
static ssize_t value_store(
    struct kobject *kobj,
    struct kobj_attribute *attr,
    const char *buf,
    size_t count)
{
    return count;
}
```

定义属性：
```
static struct kobj_attribute value_attr =
    __ATTR(value, 0644, value_show, value_store);
```

然后通过 sysfs 接口将它注册到对应的 kobject。这就实现了用户空间通过文件接口访问内核对象属性。

这里需要区分：

- `show()`：用户读取文件时调用。
- `store()`：用户写入文件时调用。

<mark style="background:#fff88f">sysfs 文件不是磁盘上的普通文件，而是通过内核回调动态提供内容</mark>。**因此，sysfs是基于内存的实时返回的，由回调方法构成的伪文件系统。**

#### 内核事件层

前面我提到uevent，这个来讲一下是什么

假设一个 USB 设备被插入了电脑。内核**创建了相应的设备对象**，也在 **sysfs 中建立了相应的目录**。

但是用户空间的 `udev` 怎么知道有新设备插入了？

##### udev

不能要求 udev 每隔一秒扫描一次 `/sys`。因此 Linux 引入了 uevent 机制。

> **udev 是 Linux 用户空间的设备管理器（Userspace Device Manager）。**

简单理解：**Linux 内核负责发现和管理硬件设备**，而 **udev 负责在用户空间接收内核的设备事件**，<mark style="background:#fff88f">并根据规则管理 `/dev` 下的设备文件、权限和设备命名</mark>。它不是内核驱动，也不是内核子系统，而是<mark style="background:#fff88f">运行在用户空间的一个服务程序</mark>。

> **所以udev原来就是管理/dev设备文件各种权限的一个用户态的回调进程**




假设你把一个 USB U 盘插入电脑。

内核完成设备枚举后，可能创建了这些对象：

```
Linux Kernel
    |
    +── USB Device
    |
    +── USB Interface
    |
    +── SCSI Device
    |
    +── Block Device
```

这些对象属于 Linux 设备模型，并且在 sysfs 中有对应的目录。

但是，用户空间还有一个需求：
```
ls /dev/
```

你希望看到：
```
/dev/sda
/dev/sda1
```

如果是串口设备，希望看到：
```
/dev/ttyUSB0
```

问题来了：**内核创建了设备对象，谁负责把这些设备信息转换成用户空间方便使用的设备接口？**

这就是 udev 要解决的问题之一。作为用户进程，负责监听内核的设备事件，然后给用户创建设备文件接口

![[Pasted image 20261210185215.png|513]]


###### udev的工作内容
主要有三个工作。

**1. 接收内核发送的设备事件**

例如 USB 设备插入。

内核通过 kobject uevent 机制发送：
```
ACTION=add
DEVPATH=/devices/...
SUBSYSTEM=usb
```
udevd 通过 Netlink 接收这些事件。

当设备拔出时，内核也会发送：
```
ACTION=remove
```
udevd 收到之后就可以执行相应的清理操作。


**2. 管理 /dev 设备文件**
例如你有一个 USB 串口设备。<mark style="background:#fff88f">内核发现设备后，会创建相应的设备对象，并为字符设备分配设备号</mark>：
```
主设备号：188
次设备号：0
```

对应的用户空间设备节点可能是：
```
/dev/ttyUSB0
```

你可以执行：

```
ls -l /dev/ttyUSB0
```

看到类似：

```
crw-rw---- 1 root dialout 188, 0 ...
```

这里：
- `c` 表示字符设备。
- `188` 是主设备号。
- `0` 是次设备号。

注意一个细节：

现代 Linux 通常使用 `devtmpfs` 在**内核侧自动创建基本设备节点**，而 **udev 负责进一步管理这些节点**，例如修改权限、建立符号链接、设置所有权等。
<mark style="background:#fff88f">所以不要简单理解成所有 `/dev` 文件都是 udev 从零创建的。</mark>

**3. 根据规则管理设备**

udev 支持**规则文件**。

例如：
```
/etc/udev/rules.d/
```

你可以**编写规则**：
```
SUBSYSTEM=="tty", \
KERNEL=="ttyUSB*", \
MODE="0666"
```

意思是：**当发现 tty 子系统中的 ttyUSB 设备时，将其权限设置为 `0666`。**
这样普通用户也可以访问对应的串口设备。

udev 还可以实现：
- **固定设备名称**。 (这不就是我之前的usb_scan吗)
- 创建**自定义符号链接**。
- **设置设备权限**。
- 设置设备所有者和用户组。
- **运行特定的用户空间辅助程序**。

例如，同一个 U 盘可能因为插入顺序不同而被命名为 `/dev/sda` 或 `/dev/sdb`。

udev 可以**根据设备的 UUID 建立稳定的符号链接**：

```
/dev/disk/by-uuid/xxxx
```

这样就不必依赖容易变化的 `/dev/sdX` 名称。





---



这个时候我们再来看看uevent，

##### uevent

**uevent（Userspace Event）是 Linux 内核向用户空间发送的设备事件通知机制。其本质是利用socket网络子系统的Netlink通信机制来实现的，也就是加了一层协议包装而已**

简单来说
- `kobject`：管理内核对象。
- `sysfs`：把内核对象及其属性暴露给用户空间。
- `uevent`：当内核对象发生变化时，通知用户空间。
- `udev`：接收 uevent，并根据事件执行设备管理操作。

注意：**uevent 是内核产生的事件通知机制，不是一个独立运行的进程，也不是一个设备驱动。**

假设现在有一个 USB 设备插入电脑。内核经过 USB 枚举、驱动匹配等过程，创建了相应的设备对象。

```
Linux Kernel
    |
    +── struct device
            |
            +── kobject
                    |
                    +── sysfs 节点
```

此时**内核已经知道有一个新设备了**。但是**用户空间的 udev 并不知道**。

<mark style="background:#fff88f">如果没有事件通知机制，udev 就只能不断扫描 `/sys`，检查有没有新设备。这显然不够高效</mark>。

因此 Linux 提供了 uevent：

**当内核中的 kobject 发生某些重要变化时，主动向用户空间发送一条事件消息。**

---
下面看一下实现原理，**uevent 是如何实现的**

它主要依赖两个东西：
1. `kobject_uevent()`：内核产生事件。
2. **Netlink**：**内核与用户空间之间传递事件消息**。

![[Pasted image 20261210190456.png|477]]

这里要特别注意：**Netlink 是通信机制**，**uevent 是传递的事件消息**，两者不是同一个概念。

###### netlink通信机制

**Netlink 是 Linux 内核与用户空间之间的一种 Socket 通信机制（IPC，进程间通信）。**
它允许：
- **用户空间向内核**发送请求。
- **内核向用户空间发送**事件通知。
- **内核与用户空间进行双向**数据交互。
- **内核向多个用户空间进程**广播或组播消息。

你刚刚学习的 uevent，就是利用 Netlink 实现内核到用户空间的设备事件通知。

先回忆一下，你之前学习过用户态和内核态的隔离。

```
              用户空间
    ┌────────────────────────┐
    │                        │
    │   udevd                │
    │   ip                   │
    │   NetworkManager       │
    │                        │
    └───────────┬────────────┘
                │
          系统调用接口
                │
    ════════════╪════════════
                │
              内核空间
    ┌───────────▼────────────┐
    │                        │
    │   Linux Kernel         │
    │                        │
    │   Device Model         │
    │   Network Subsystem    │
    │   Routing Subsystem    │
    │                        │
    └────────────────────────┘
```

内核和用户空间不能直接随意访问对方的内存。

因此，需要一种规范的通信机制来交换信息。

你之前已经接触过几种方式：

| 机制      | 主要用途                  |
| ------- | --------------------- |
| 系统调用    | 用户空间请求内核执行操作          |
| ioctl   | 用户空间向设备驱动发送控制命令       |
| procfs  | 用户空间读取或操作内核信息         |
| sysfs   | 用户空间访问设备模型的对象属性       |
| Netlink | **内核**与**用户空间进行消息通信** |

Netlink 就是其中一种专门的通信机制。

**Netlink 本质上是什么？**

它其实是 Linux **Socket 子系统**提供的一种特殊 Socket。

你之前学习过 <mark style="background:#fff88f">TCP Socket</mark>：
```
socket(AF_INET, SOCK_STREAM, 0);
```

这里：
- `AF_INET`：IPv4 地址族。
- `SOCK_STREAM`：流式通信。

而 <mark style="background:#fff88f">Netlink</mark> 使用：

```
socket(AF_NETLINK, SOCK_RAW, NETLINK_KOBJECT_UEVENT);
```

这里：
- `AF_NETLINK`：指定使用 Netlink 地址族。
- `SOCK_RAW`：使用 Netlink 原始消息接口。
- `NETLINK_KOBJECT_UEVENT`：指定通信协议为内核对象事件。

注意，<mark style="background:#fff88f">Netlink 并不是 TCP/IP 网络通信。它不需要网卡，也不需要经过物理网络，而是在本机内核与用户空间之间传递消息</mark>。

![[Pasted image 20261210191746.png|500]]


**Netlink 不只有一种协议**

这是一个非常重要的设计。

Linux 并不是只使用一种 Netlink 通信协议，而是为不同的内核子系统定义了不同的 Netlink 协议类型。例如：

|协议|用途|
|---|---|
|NETLINK_ROUTE|网络接口、路由、邻居表管理|
|NETLINK_KOBJECT_UEVENT|内核设备事件通知|
|NETLINK_GENERIC|通用 Netlink 框架|
|NETLINK_NETFILTER|Netfilter 防火墙相关通信|
|NETLINK_SOCK_DIAG|查询 Socket 状态|

例如，你在 Ubuntu 中执行：
```
ip link show
```
或者：
```
ip route show
```
用户空间的 `ip` 工具就可以通过 Netlink 与**内核网络子系统通信**，查询网络接口和路由信息。

再比如：
```
ip link set eth0 up
```
`ip` 工具可以通过 Netlink 向内核发送请求，让内核将网络接口设置为 UP。

所以你会发现：**Netlink 不仅能用于设备事件通知，还被 Linux 大量用于系统配置和状态查询。**

![[Pasted image 20261210191947.png|439]]

> 麻了， 这里好像又冒出来没学到的知识点，socket 网络子系统。
























































# linux内核子系统
## 全景

![[Pasted image 20261210192442.png]]



## socket网络子系统

假设用户空间有一个网络服务器进程：这些都是用户空间调用的 Socket API。
```
int fd = socket(AF_INET, SOCK_STREAM, 0);

bind(fd, ...);
listen(fd, ...);
accept(fd, ...);
recv(fd, ...);
send(fd, ...);
```

但是，这些 API 并不是 libc 自己实现了完整的网络通信。

它们最终会进入 Linux 内核，**由内核网络子系统完成实际工作**。

- 创建 Socket 对象。
- 维护 TCP 连接状态。
- 实现 TCP 三次握手。
- 实现 IP 数据包处理。
- 实现路由选择。
- 实现数据包发送和接收。
- 管理网络设备。

**这些功能共同构成了 Linux 网络子系统**。

![[Pasted image 20261210192628.png|564]]![[Pasted image 20261210192638.png|564]]
这张图是简化的逻辑分层，不代表所有协议族都必须经过 TCP/IP 协议栈。

例如：
- **AF_INET 的 TCP 通信需要经过 TCP/IP 协议栈**。
- **AF_NETLINK 是本机内核与用户空间的消息通信，不经过网卡和 TCP/IP**。
- **AF_UNIX 是本机进程间通信，也不需要网卡**。

这也解释了为什么我们之前讨论的 Netlink 属于 Socket 体系。它使用了 Socket 提供的通用通信接口，但不属于 TCP/IP 网络协议。

---

**Socket 子系统和 VFS 是什么关系？**

这里有一个非常有意思的设计。你之前学习过 VFS，应该知道 Linux 把很多资源统一抽象成文件。

Socket 也使用了类似的设计。例如：
```
int fd = socket(AF_INET, SOCK_STREAM, 0);
```
这个函数返回一个**文件描述符**。

这个 fd 对应内核中的文件对象：
```
struct file
```
而 `struct file` <mark style="background:#fff88f">又关联 Socket 对象</mark>。

可以简化理解为：
![[Pasted image 20261210193012.png|505]]

所以 Socket 子系统会使用 VFS 的一些基础设施。
但它并不是 VFS 的一个子模块。
它们是相对独立的子系统，通过统一的文件对象接口进行衔接。
这就是 Linux 内核设计中很典型的思想：

**不同子系统可以相互依赖，但不意味着它们存在严格的上下级关系。**


<mark style="background:#d4b106">正好趁这个机会，就稍微学一下socket子系统</mark>


Linux 提供了 Socket API，让应用程序只需要：

```
int fd = socket(AF_INET, SOCK_STREAM, 0);

bind(fd, ...);
listen(fd, ...);

int client = accept(fd, ...);

recv(client, buf, sizeof(buf), 0);
send(client, buf, len, 0);
```

就可以完成网络通信。

至于 TCP 三次握手、IP 数据包封装、路由选择、网卡 DMA 等工作，由内核网络子系统负责。

### **Socket 子系统最重要的数据结构**

#### **struct socket**
它是 Socket 通用接口层的对象。

可以理解为：

**代表一个用户创建的 Socket 通信端点，提供统一的操作接口。** <mark style="background:#fff88f">和struct file一样，是代表一个进程对一个inode的操作接口</mark>

简化结构：
```
struct socket {
    socket_state state;
    short type;
    struct file *file;
    struct sock *sk;                  //网络协议的实现实例：包含各种关键数据结构容器
    const struct proto_ops *ops;
};
```

几个重要成员：

| 成员    | 含义                                                                 |
| ----- | ------------------------------------------------------------------ |
| state | Socket <mark style="background:#fff88f">当前状态</mark>                |
| type  | SOCK_<mark style="background:#fff88f">STREAM</mark>、SOCK_DGRAM 等类型 |
| file  | <mark style="background:#fff88f">关联的 VFS 文件对象</mark>               |
| sk    | 指向<mark style="background:#fff88f">底层通用 Socket 协议对象</mark>         |
| ops   | Socket 操作函数表                                                       |

#### **struct sock**

这是**底层网络协议实现使用的重要通用结构**。

例如：
```
struct sock {
    struct sock_common __sk_common;
    struct sk_buff_head sk_receive_queue;    //通信协议实现的重要数据结构：队列
    struct sk_buff_head sk_write_queue;
    struct proto *sk_prot;
    ...
};
```

它主要负责**维护 Socket 的运行状态**，例如：

- 本地地址和远端地址。
- 端口信息。
- 接收队列。
- 发送队列。
- 协议状态。
- 等待队列。
- 协议操作关联。

这里你会发现一个之前没接触过的重要数据结构：

`sk_buff`。

它是 Linux 网络子系统中用于**表示网络数据包的核心结构**。

<mark style="background:#fff88f">例如 TCP 收到一个数据包，网络协议栈处理之后，就会将相应的数据放入 Socket 的接收队列，等待用户进程读取</mark>。

![[Pasted image 20261210193553.png|497]]

这里需要注意：`struct file` 和 `struct socket` 是<mark style="background:#fff88f">关联关系</mark>，`struct sock` 则由 `struct socket` 通过 `sk` 指针关联。

这就是**为什么 Socket 可以使用 Linux 统一的文件描述符接口**。


### socket如何实现**实现不同的通信方式**

看一下：
```
socket(AF_INET, SOCK_STREAM, 0);
```

这里有两个非常重要的参数。

**第一个：AF****_****INET**

指定<mark style="background:#fff88f">地址族</mark>，也就是**通信地址和协议体系**。也就是<mark style="background:#fff88f">大的通信方式</mark>

| 地址族        | 用途                 |            |
| ---------- | ------------------ | ---------- |
| AF_INET    | IPv4               |            |
| AF_INET6   | IPv6               |            |
| AF_UNIX    | Unix Domain Socket | 进程间通信      |
| AF_NETLINK | Netlink            | 内核和用户空间的通信 |
| AF_PACKET  | 网络数据包接口            |            |

**第二个：SOCK****_****STREAM**

指定 Socket 类型。也就是<mark style="background:#fff88f">具体的通信协议</mark>

| 类型          | 含义        | 典型协议       |
| ----------- | --------- | ---------- |
| SOCK_STREAM | 可靠、有序的字节流 | TCP        |
| SOCK_DGRAM  | 数据报通信     | UDP        |
| SOCK_RAW    | 原始协议访问    | Raw Socket |

所以：
```
socket(AF_INET, SOCK_STREAM, 0);
```
表示创建一个 **IPv4 TCP Socket**。

而：
```
socket(AF_NETLINK, SOCK_RAW, NETLINK_KOBJECT_UEVENT);
```

表示创建一个**用于接收 Kobject Uevent 的 Netlink Socket**。

这就把我们前面学习的 Netlink 联系起来了。

所以这里再总结一下udevd这个守护进程：

> **udev 本质上就是一个运行在用户空间的设备管理守护进程，它通过 Netlink Socket 监听内核发送的设备事件，然后管理** `/dev` **下的设备节点及其相关属性。**

---

### 一次socket通信流程

![[Pasted image 20261210194045.png|517]]


如果以后想深入 Socket 子系统，可以重点关注：

|源码目录|主要内容|
|---|---|
|`net/socket.c`|Socket 系统调用和通用接口|
|`net/core/`|网络核心机制|
|`net/ipv4/`|IPv4、TCP、UDP 等|
|`net/ipv6/`|IPv6|
|`net/netlink/`|Netlink 实现|
|`net/unix/`|Unix Domain Socket|
|`include/linux/net.h`|struct socket、proto_ops|
|`include/net/sock.h`|struct sock|
|`drivers/net/`|网络设备驱动|



