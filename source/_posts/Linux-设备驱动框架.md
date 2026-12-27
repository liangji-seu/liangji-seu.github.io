
这里，我们来开始学习基础的设备驱动框架

# linux设备分类
而在文件系统的linux下面，都有对于文件与这些设备关联的，访问这些文件就可以访问实际硬件。 像访问文件那样去操作硬件设备，一切都会简单很多，不需要再调用以前com,prt等接口了。 直接读文件，写文件就可以向设备发送、接收数据。 按照读写存储数据方式，我们可以把设备分为以下几种：
- 字符设备
	- 按字节/字符来读写数据的设备
- 块设备
	- 支持随机存取和寻址，并使用缓存器
	- 数据的读写只能以块的倍数进行
- 网络设备
	- 是一种特殊设备，它并不存在于/dev下面，主要用于网络数据的收发


Linux内核中处处体现面向对象的设计思想，为了统一形形色色的设备，Linux系统将设备分别抽象为
- **struct cdev** 
- **struct block_device**
- **struct net_devce**

三个对象，**具体的设备**都可以<mark style="background:#fff88f">包含着三种对象</mark>从而**继承和三种对象属性和操作**， 并通过各自的对象添加到相应的驱动模型中，从而进行统一的管理和操作

# 字符设备

## 整体介绍

Linux内核中将字符设备抽象成一个具体的数据结构(<mark style="background:#fff88f">struct cdev</mark>), 我们可以理解为字符设备对象， 

**cdev**记录了字符设备的相关信息（**设备号**、**内核对象kobj**），字符设备的打开、读写、关闭等**操作接口**（file_operations）

在我们想要添加一个字符设备时，就是**将这个对象注册到内核中**，**通过创建一个文件（设备节点）绑定对象的cdev**（udev，devtmpfs负责管理)

当我们对这个**文件进行读写操作时**，就可以通过虚拟文件系统，在内核中找到这个对象及其操作接口，从而控制设备。

> 所以简单来说，就是
> 
> <mark style="background:#fff88f">内核里面有一个cdev实例，里面包含了sysfs的kobj节点，同时有设备号来唯一确定设备和驱动，然后提供了fops操作方法，来接入VFS里面的file，然后devtmpfs会负责创建对应的inode设备文件，负责给用户进行操作</mark>
> 
> 这就构成了一整套的驱动框架

这就是用户空间的进程在内核中的实例，他持有打开的设备文件，然后调用通用的VFS的fops接口，
![[Pasted image 20261211092710.png|425]]

之后，VFS检测到是设备文件，跳转到对应的驱动实现的fops方法中，open就是设备初始化，close就是设备释放
![[Pasted image 20261211092801.png|440]]

<mark style="background:#fff88f">关于fops的这些设备方法，如何具体实现？</mark>
在硬件层，我们可以通过查看硬件的原理图、芯片的数据手册，确定底层需要配置的寄存器，**这类似于裸机开发**。 将对底层寄存器的配置，读写操作放在文件操作接口里面，也就是实现file_operations结构体。

> 这里只是裸机开发的思路，后面我们会遇到驱动子系统，给我们封装好了各种操作

**其次在驱动层，我们将文件操作接口注册到内核，内核通过内部散列表来登记记录主次设备号**。

**在文件系统层，新建一个文件绑定该文件操作接口，应用程序通过操作指定文件的文件操作接口来设置底层寄存器**

实际上，<mark style="background:#fff88f">在Linux上写驱动程序，都是做一些“填空题”。</mark>因为Linux给我们提供了一个基本的框架， 我们只需要按照这个框架来写驱动，内核就能很好的接收并且按我们所要求的那样工作。

有句成语工欲善其事,必先利其器， 在理解这个框架之前我们得花点时间来学习字符设备驱动相关概念及数据结构。



## 相关概念

### 设备号

设备编号来表示设备
- 主设备号区分设备类别
	- 对应驱动，针对一类设备
- 次设备号标识具体的设备

在/dev目录下，执行ls -l

![[Pasted image 20261211093504.png|475]]

开头是`c`用来标识**字符设备**，`b`用来标识**块设备**  `,`前面是主设备号，后面是次设备号

一般来说，**主设备号指向设备的驱动程序**，**次设备号指向某个具体的设备**


在内核中，`struct dev_t`用来表示**设备编号**，dev_t是一个<mark style="background:#fff88f">32位</mark>的数，其中，**高12位表示主设备号**，**低20位表示次设备号**。 也就是理论上主设备号取值范围：0-2^12，次设备号0-2^20

实际上在内核源码中__register_chrdev_region(…)函数中，**major被限定**在0-CHRDEV_MAJOR_MAX，CHRDEV_MAJOR_MAX是一个宏，**值是512**, 所以最多512个驱动

> 内核中，提供了宏来直接从**dev_t**中获取**主设备号**，和**次设备号**
![[Pasted image 20261211093845.png|459]]


###  cdev结构体

内核通过一个**哈希表**来记录**设备编号**

内核用`struct cdev`结构体实例来**描述一个字符设备**，并通过`struct kobj_map`类型的 **哈希表实例**<mark style="background:#fff88f">cdev_map</mark>来管理当前系统中的所有字符设备

![[Pasted image 20261211094136.png|489]]


```c
//定义一个字符设备
struct cdev {
   struct kobject kobj;
   struct module *owner;                           //字符设备驱动程序所在的【内核模块】对象的指针
   const struct file_operations *ops;              //给vfs提供的文件操作方法
   struct list_head list;
   dev_t dev;                                      //设备编号
   unsigned int count;                             //同主设备号（驱动）下的次设备号的个数。
};
```

### 设备节点（文件）

设备节点（**设备文件**）：Linux中设备文件是通过“**mknod**”命令来创建的。**一个设备节点其实就是一个文件**， Linux中称为设备文件。

有一点必要说明的是，在Linux中，<mark style="background:#fff88f">所有的设备访问都是通过文件的方式</mark>， 一般的数据文件程序普通文件，设备节点称为设备文件。

**设备节点被创建在/dev下**，是连接内核与用户层的枢纽，就是设备是接到对应哪种接口的哪个ID 上。 相当于硬盘的inode一样的东西，记录了硬件设备的位置和信息在Linux中，**所有设备都以文件的形式存放在/dev目录下**， 都是**通过文件的方式进行访问**。 


注意：

- `mknod`：手动创建设备节点。
- `devtmpfs + udev`：现代 Linux 系统中自动创建和管理设备节点。

教材这里讲的是 `mknod` 创建设备节点的基本原理，并不是说现代 Linux 必须通过 `mknod` 来创建设备文件。

手动创建一个字符设备节点：

```
sudo mknod /dev/mydevice c 240 0
```

|参数|含义|
|---|---|
|`/dev/mydevice`|设备节点路径|
|`c`|字符设备|
|`240`|主设备号|
|`0`|次设备号|

注意：`mknod` 只是在文件系统中创建一个设备节点，**并不会创建真实硬件，也不会注册驱动**。

> 所以mknod就是vfs的一个功能，闹着玩呢

---

**现代 Linux 如何自动创建设备节点？**

![[Pasted image 20261211094915.png|427]]


这里需要区分两个角色：

**devtmpfs**

这是内核提供的**特殊文件系统**，挂载在 `/dev`，负责根据内核设备注册信息自动创建和删除设备节点。

**udev**

这是运行在用户空间的设备管理程序，监听内核发出的 uevent，根据规则进一步管理设备文件。

例如：
- 修改设备文件权限。
- 设置设备文件属主。
- 创建符号链接。
- 根据设备属性制定命名规则。

**那么 mknod 还有什么用？**

主要有以下场景：

1. 嵌入式 Linux 没有启用 devtmpfs 时，手动创建设备节点。
2. 使用 BusyBox 等精简系统，设备管理机制不完整时，手动创建。
3. 调试驱动时，手动创建一个设备节点，测试驱动是否能够正常工作。

例如，你以后自己编写字符设备驱动：
```c
//自己只在内核构造过cdev实例，没管过vfs部分的设备节点
alloc_chrdev_region(&dev, 0, 1, "mydevice");
cdev_init(&my_cdev, &my_fops);
cdev_add(&my_cdev, dev, 1);
```

如果没有进一步调用 `device_create()` 创建设备模型中的 device 对象，那么你就可以通过 `mknod` 手动创建对应的设备节点。

当然，前提是驱动已经正确注册，主次设备号也匹配。


### 数据结构

在驱动开发过程中，不可避免要涉及到三个重要的的内核数据结构分别包括
- 文件操作方式（file_operations）
- 文件描述结构体（struct file）
- inode结构体

---


1.  **file_operations结构体**

把系统调用和驱动程序关联起来的关键数据结构。这个结构的每一个成员都对应着一个系统调用。 读取file_operation中相应的函数指针，接着把控制权转交给函数指针指向的函数，从而完成了Linux设备驱动程序的工作

![[Pasted image 20261211095403.png|443]]

它定义在`ebf_buster_linux/include/linux/fs.h`中


常用的有
```c
struct file_operations {
   struct module *owner;
   loff_t (*llseek) (struct file *, loff_t, int);                               //偏移读写光标位置
   ssize_t (*read) (struct file *, char __user *, size_t, loff_t *);            //读取设备数据，写入用户空间，需要copy_to_user, 返回字节数
   ssize_t (*write) (struct file *, const char __user *, size_t, loff_t *);     //写设备数据
   long (*unlocked_ioctl) (struct file *, unsigned int, unsigned long);         //给设备传参
   int (*open) (struct inode *, struct file *)                                  //硬件初始化
   int (*release) (struct inode *, struct file *);                              //设备释放
};
```
![[Pasted image 20261211142132.png|543]]


---


2. **file结构体**

这个就很熟悉了，每个task_struct持有一个打开的文件的操作入口，就是struct file

我们关注的是：
```c
struct file {
	const struct file_operations *f_op;                           //设备文件的操作方法
	/* needed for tty driver, and maybe others */
	void *private_data;                                           //只会在设备驱动程序中被使用，指向描述设备的结构体，比如cdev
};
```

---


3.  **inode结构体**

这个就是vfs里面的，代表一个设备文件的inode节点了。

inode 包含文件访问权限、属主、组、大小、生成时间、访问时间、最后修改时间等信息。 它是Linux 管理文件系统的最基本单位，也是文件系统连接任何子目录、文件的桥梁。 内核使用inode结构体在内核内部表示一个文件

inode结构体包含了一大堆文件相关的信息，但是就针对驱动代码来说，我们只要关心其中的两个域即可：

- **dev_t i_rdev：** 表示设备文件的结点，这个域实际上包含了**设备号**。
- **struct cdev *i_cdev：** struct cdev是内核的一个内部结构，它是用来表示字符设备的，当inode结点指向一个字符设备文件时，此域为一个指向cdev结构的指针。

```c
struct inode {
	dev_t i_rdev;               //设备号
	struct cdev i_cdev;         //同struct file里面的private_data，指向cdev
}
```

---

## 字符设备驱动框架

我们在实际开发自己的模块，然后在里面创建字符设备什么的，制作我们自己的驱动模块的时候，我们肯定不可能自己构造：
- struct cdev
- struct file
- struct inode
- struct dev_t
- 创建设备文件

我们肯定是需要一套现成的框架方法，来一起创建好的，这就是我们的**字符设备驱动程序框架**

![[Pasted image 20261211143222.png|590]]


我们**创建一个字符设备**的时候，
- 首先要的到一个<mark style="background:#fff88f">设备号</mark>，
	- 分配设备号的途径有静态分配和动态分配； 拿到设备的唯一ID，
- 我们需要实现<mark style="background:#fff88f">file_operation并保存到cdev中</mark>，实现cdev的初始化；
- 然后我们需要将我们所做的工作告诉内核，使用cdev_add(<mark style="background:#fff88f">)注册cdev</mark>； 
- 最后我们还需要<mark style="background:#fff88f">创建设备节点</mark>，以便我们后面调用file_operation接口。

**注销设备时**我们需
- 释放内核中的cdev，
- 归还申请的设备号，
- 删除创建的设备节点。


> 所以，看到了吧，其实还是围绕这些关键的数据结构：
> **设备对象实例cdev的初始化 + 注册**
> **设备号的分配**
> **用户空间的设备文件的创建**
> **fops的操作方法的绑定实现**

<mark style="background:#fff88f">下面就来总结一下这个框架提供的方法</mark>


### cdev对象构造/析构

提供了两种方式来定义字符设备

```c
//第一种方式，常见的变量定义
static struct cdev chrdev;

// 第二种方式,内核提供的动态分配方式，调用该函数之 后，会返回一个struct cdev类型的指针，用于描述字符设备
// 估计是slub分配器
struct cdev *cdev_alloc(void);
```

如果需要析构一个cdev实例
```c
void cdev_del(struct cdev *p)
```

### 申请/释放 设备号
```c
//静态地为一个字符设备申请一个或多个设备编号
/*
	from：dev_t类型的变量，用于指定字符设备的起始设备号，如果要注册的设备号已经被其他的设备注册了，那么就会导致注册失败
	count：指定要申请的设备号个数，count的值不可以太大，否则会与下一个主设备号重叠
	name：用于指定该设备的名称，我们可以在/proc/devices中看到该设备
*/
int register_chrdev_region(dev_t from, unsigned count, const char *name)
```

使用`register_chrdev_region`函数时，都需要去查阅内核源码的`Documentation/admin-guide/devices.txt`文件， 这就十分不方便。

因此，内核又为我们**提供了一种能够动态分配设备编号的方式**：`alloc_chrdev_region`

---


调用`alloc_chrdev_region`函数，内核会自动分配给我们一个**尚未使用的主设备号**。 我们可以通过命令“cat /proc/devices”查询内核分配的主设备号

```c
/*
	dev：指向dev_t类型数据的指针变量，用于存放分配到的设备编号的起始值；
	baseminor：次设备号的起始值，通常情况下，设置为0；
	count、name：同register_chrdev_region类型，用于指定需要分配的设备编号的个数以及设备的名称
*/
int alloc_chrdev_region(dev_t *dev, unsigned baseminor, unsigned count, const char *name)
```


---

下面是释放设备号

我们删除字符设备时候，**我们需要把分配的设备编号交还给内核**，对于使用`register_chrdev_region`函数 以及`alloc_chrdev_region`函数分配得到的设备编号，可以使用`unregister_chrdev_region`函数实现该功能

```c
/*
	from：指定需要注销的字符设备的设备编号起始值，我们一般将定义的dev_t变量作为实参。
	count：指定需要注销的字符设备编号的个数，该值应与申请函数的count值相等，通常采用宏定义进行管理
*/

void unregister_chrdev_region(dev_t from, unsigned count)
```


---
另外，还有一对单独使用的用来申请/释放设备号的方法

内核还提供了`register_chrdev`函数用于**分配设备号**。该函数是一个内联函数，它不 仅支持静态申请设备号，也支持动态申请设备号，并将主设备号返回

```c

/*
	major：用于指定要申请的字符设备的主设备号，等价于register_chrdev_region函数，当设置为0时，内核会自动分配一个未使用的主设备号。
	name：用于指定字符设备的名称
	fops：用于操作该设备的函数接口指针。
*/

static inline int register_chrdev(unsigned int major, const char *name, const struct file_operations *fops)
{
   return __register_chrdev(major, 0, 256, name, fops);
}
```

> 我们从以上代码中可以看到，使用`register_chrdev`函数向内核申请设备号，**同一类字 符设备（即主设备号相同）**，会在内核中**申请了256个**，通常情况下，<mark style="background:#fff88f">我们不需要用到这么多个设备，这就造成了极大的资源浪费</mark>

使用register函数申请的设备号，则应该使用unregister_chrdev函数进行<mark style="background:#affad1">注销</mark>。

```c
/*
	major：指定需要释放的字符设备的主设备号，一般使用register_chrdev函数的返回值作为实参。
	name：执行需要释放的字符设备的名称。
*/
static inline void unregister_chrdev(unsigned int major, const char *name)
{
	__unregister_chrdev(major, 0, 256, name);
}
```


### 初始化cdev (cdev绑定fops)

编写一个字符设备最重要的事情，就是要实现**file_operations这个结构体中的函数**。 实现之后，如何**将该结构体与我们的字符设备结构体相关联呢**？内核提供了`cdev_init`函数，来实现这个过程

```c
/*
	cdev：struct cdev类型的指针变量，指向需要关联的字符设备结构体；
	fops：file_operations类型的结构体指针变量，一般将实现操作该设备的结构体file_operations结构体作为实参。
*/
void cdev_init(struct cdev *cdev, const struct file_operations *fops)
```

![[Pasted image 20261211171659.png|613]]


### 设备注册/注销（cdev绑定dev_t）

`cdev_add`函数用于向内核的**cdev_map哈希表**添加一个新的字符设备

>还记得之前`cdev_map`哈希表是内核用来存放所有字符设备的设备号，来**统计收纳所有的cdev的容器**

```c
/*
	p：struct cdev类型的指针，用于指定需要添加的字符设备；
	dev：dev_t类型变量，用于指定设备的起始编号；
	count：指定注册多少个设备。
*/
int cdev_add(struct cdev *p, dev_t dev, unsigned count)
```

如果要<mark style="background:#affad1">注销</mark>的话，从系统中删除cdev，cdev设备将无法再打开，但任何已经打开的cdev将保持不变， 即使在cdev_del返回后，它们的FOP仍然可以调用。

```c
/*
	p：struct cdev类型的指针，用于指定需要删除的字符设备；
*/
void cdev_del(struct cdev *p)
```


至此，内核的设备对象，也就是驱动的执行后端，全部配置完毕

---

### 设备文件的创建/删除

创建一个**设备**并将其**注册到文件系统**

```c
//成功时返回 struct device 结构体指针, 错误时返回ERR_PTR()
struct device *device_create(
	struct class *class,           //指向这个设备应该注册到的struct类的指针
	struct device *parent,         //指向此新设备的父结构设备（如果有）的指针
    dev_t devt,                    //要添加的字符设备的设备号
    void *drvdata,                 //要添加到设备进行回调的数据
    const char *fmt,               //输入设备名称
    ...
    )
```

这里返回的是一个struct device结构体指针

**删除**使用device_create函数创建的设备

```c
void device_destroy(
	struct class *class,           //指向注册此设备的struct类的指针
	dev_t devt                     //设备号
)
```


> 这里要解释一下，这里的struct device, struct class ， 不理解这些都是什么
> 这里实际上已经开始涉及 **Linux 设备模型（Linux Device Model）**，而不仅仅是字符设备驱动框架了

你之所以会困惑，是因为前面学习字符设备驱动时，我们一直在操作 `struct cdev` 实例，现在突然又出现了 `struct device` 和 `struct class` 实例。

它们实际上属于不同的管理体系。

| 数据结构            | 所属框架       | 主要作用                         |
| --------------- | ---------- | ---------------------------- |
| `struct cdev`   | 字符设备驱动框架   | 管理设备号与 `file_operations` 的关联 |
| `struct device` | Linux 设备模型 | 统一描述和管理设备                    |
| `struct class`  | Linux 设备模型 | 按功能对设备进行分类                   |
| `struct inode`  | VFS 文件系统   | 描述设备节点文件，记录设备号等信息            |
| `struct dentry` | VFS 文件系统   | 建立文件名与 inode 的关联             |

这几个结构体实例可以同时存在于 DDR 中，但是它们各自负责不同的事情。

---
#### 【重要】linux设备模型，字符设备驱动框架，vfs文件系统的关系


![[58f213ce6106b4a392ef35ca0d8d1819.jpg|640]]

先建立一套空间的观念：

ddr内存里面，我们创建cdev, 给他设备号，把他注册到cdev_map里面，这个环境，我们称之为 <mark style="background:#fff88f">设备空间</mark>， **这个设备空间，是用来给上层提供设备操作方法实现的**

向上，因此就有两个操作方法空间，
- **devtmpfs 文件系统操作方法**
	- 借用普通文件的操作方法，使用fops进行对接
- **sysfs 文件系统操作方法**
	- 基于device, device_attribute, class 这些文件项，来构建一个设备的文件系统，使用show/store进行查询访问修改管理

这两个都统一接入vfs中，**因此我们既可以走普通的open, read, write访问devtmpfs， 也可以直接 cat /echo 访问sysfs**

> 注意，cdev是属于设备驱动框架，和devtmpfs一起的，sysfs是在驱动层里面实现方法，不需要基于cdev

![[Pasted image 20261212101225.png|560]]


```
Linux Device Model
│
├── struct class
│
└── struct device
     │
     ├── kobject
     │    └── sysfs 中的设备目录、属性
     │
     └── dev_t
          └── devtmpfs 创建设备节点
```

而字符设备框架有自己独立的映射关系：

```
字符设备框架

dev_t
  │
  ▼
cdev
  │
  ▼
file_operations
```

两者通过相同的 `dev_t` 联系起来，而不是 `struct device` 直接指向 `struct cdev`。
> 所以两条访问路径相对独立，仅仅依靠**设备号**关联起来


**你现在最应该记住的一句话：**

<mark style="background:#d3f8b6">Linux 驱动中存在两套不同的设备操作接口</mark>：

1. `cdev + file_operations`：面向**设备功能**访问，适合数据读写、控制、内存映射等。 
2. `device + sysfs + show/store`：面向**设备属性**查询和配置。

它们通过 Linux 设备模型、设备号等机制相互配合，并统一通过 VFS 向用户空间提供文件访问形式的接口。

---

##### 关键结构体展示

**对于一个典型的字符设备，**`struct cdev` **和** `struct device` **之间，确实通过相同的** `dev_t` **建立设备号层面的对应关系**


###### **struct cdev：字符设备实例**

源码：`include/linux/cdev.h`

```c
struct cdev {
    struct kobject kobj;
    struct module *owner;                     //所属模块
    const struct file_operations *ops;        //devtmpfs操作接口
    struct list_head list;
    dev_t dev;                                //设备号
    unsigned int count;                       //devtmpfs设备文件打开计数
};
```

重点看这几个成员：

|成员|含义|
|---|---|
|`kobj`|cdev 自身的对象管理、生命周期|
|`owner`|所属内核模块|
|`ops`|指向 file_operations|
|`dev`|设备号起始值|
|`count`|管理的连续设备号数量|

```
cdev_init(&led_cdev, &led_fops);
cdev_add(&led_cdev, MKDEV(240, 0), 1);
```

最终相当于：

```
led_cdev
├── dev   = 240:0
├── count = 1
└── ops ──────────► led_fops
```


---

###### **struct file_operations：设备操作方法**

源码：`include/linux/fs.h`

```c
struct file_operations {
    struct module *owner;                                  //所属模块

    loff_t (*llseek)(struct file *, loff_t, int);          

    ssize_t (*read)(
        struct file *,
        char __user *,
        size_t,
        loff_t *
    );

    ssize_t (*write)(
        struct file *,
        const char __user *,
        size_t,
        loff_t *
    );

    long (*unlocked_ioctl)(
        struct file *,
        unsigned int,
        unsigned long
    );

    int (*mmap)(
        struct file *,
        struct vm_area_struct *
    );

    int (*open)(
        struct inode *,
        struct file *
    );

    int (*release)(
        struct inode *,
        struct file *
    );
};
```

这里只保留常见接口，实际定义还有其他成员。它本质上就是一张函数指针表。

**构造一个具体的实例**
```
static const struct file_operations led_fops = {
    .owner          = THIS_MODULE,
    .open           = led_open,
    .read           = led_read,
    .write          = led_write,
    .unlocked_ioctl = led_ioctl,
    .release        = led_release,
};
```

因此：

```
struct cdev
    │
    │ ops
    ▼
struct file_operations
    │
    ├── open
    ├── read
    ├── write
    ├── ioctl
    └── release
```

---

下面我们来看看sysfs方面
###### **struct class：设备类别实例**

源码：`include/linux/device/class.h`

```c
//一个sysfs的class文件项
struct class {
    const char *name;                            //类名

    const struct attribute_group *const *class_groups;
    const struct attribute_group *const *dev_groups;

    int (*dev_uevent)(                           //该类设备事件回调
        const struct device *dev,
        struct kobj_uevent_env *env
    );

    char *(*devnode)(
        const struct device *dev,
        umode_t *mode
    );

    void (*class_release)(const struct class *class);

    void (*dev_release)(struct device *dev);

    const struct dev_pm_ops *pm;
};
```

这里重点关注：

```c
const char *name;
```

例如：

```c
struct class *led_class;
led_class = class_create("myled");
```

这个实例**代表一个设备类别**。注意一个重要细节：

**当前主线内核的** `struct class` **本身没有直接嵌入** `struct kobject`**，也没有** `dev_t` **成员。**

**设备类别**的内部管理由设备模型的其他内部结构负责。


---

###### **struct device：设备模型中的设备实例**

源码：`include/linux/device.h`

这个结构体比较重要，我把关键成员摘出来：
```c
//sysfs的文件项：设备模型
struct device {
    struct kobject kobj;

    struct device *parent;

    const struct bus_type *bus;

    struct device_driver *driver;

    void *driver_data;

    dev_t devt;                                      //设备号
    const struct class *class;                       //所属类别

    void (*release)(struct device *dev);
};
```

重点看：

```c
dev_t devt;
const struct class *class;
```

这里就出现了两个关键关联：

1. `dev->class`：通过指针关联所属的 class 实例。
2. `dev->devt`：保存该设备对应的设备号。

例如：

```
device_create(
    led_class,
    NULL,
    MKDEV(240, 0),
    NULL,
    "led0"
);
```

创建出来的设备实例可以简化理解为：

```
struct device 实例
│
├── kobj
│
├── class ─────────► led_class
│
├── devt = 240:0
│
└── parent = NULL
```

注意，`device->release` 是**设备对象最终释放时的回调**，与 `file_operations->release`（关闭文件时调用）不是一回事。

> **默认情况下，**`struct cdev` **内部的** `kobj` **和** `struct device` **内部的** `kobj` **是两个完全独立的 kobject 实例，没有天然的关联关系**

---
###### **struct device_attribute：sysfs 的 show/store**

源码：`include/linux/device.h`
```c
struct device_attribute {
    struct attribute attr;

    ssize_t (*show)(
        struct device *dev,
        struct device_attribute *attr,
        char *buf
    );

    ssize_t (*store)(
        struct device *dev,
        struct device_attribute *attr,
        const char *buf,
        size_t count
    );
};
```

它与 `cdev` **没有直接关系**。它是通过**设备模型的 kobject/sysfs 属性机制**关联到 `struct device` 的。

相当于在sysfs文件树里面，创建一个属性文件作为查询管理接口

例如：

```
static DEVICE_ATTR(brightness, 0644,
                   brightness_show,
                   brightness_store);
```

这里创建的属性描述实例中：

```
device_attribute
│
├── attr.name = "brightness"
├── show  ──► brightness_show()
└── store ──► brightness_store()
```

然后通过 `device_create_file()` 等接口注册到设备上。

---

**现在把它们全部关联起来**

假设我们创建一个 LED 字符设备：

- 主设备号：240
- 次设备号：0
- 设备节点：`/dev/led0`
- 设备类别：`myled`

这里是最重要的结构体关联图。

![[Pasted image 20261212103451.png|443]]


这里你要特别关注三个 `dev_t`：

|结构体|成员|值|
|---|---|---|
|`struct device`|`devt`|240:0|
|`struct cdev`|`dev`|240:0|
|`struct inode`|`i_rdev`|240:0|

###### struct inode

```c
struct inode {
    // 文件类型、权限
    umode_t i_mode;

    // 文件所有者
    kuid_t i_uid;
    kgid_t i_gid;

    // inode 操作方法
    const struct inode_operations *i_op;

    // 所属超级块
    struct super_block *i_sb;

    // inode 编号
    u64 i_ino;

    // 硬链接数量
    unsigned int i_nlink;

    // 设备号：字符设备、块设备使用
    dev_t i_rdev;                                  //设备号

    // 文件大小
    loff_t i_size;

    // 时间戳
    time64_t i_atime_sec;
    time64_t i_mtime_sec;
    time64_t i_ctime_sec;

    // 引用计数
    atomic_t i_count;

    // 默认文件操作方法
    const struct file_operations *i_fop;

    // Page Cache 映射
    struct address_space i_data;

    // 字符设备关联的 cdev（缓存）
    struct cdev *i_cdev;                            //关联的字符设备cdev的结构体

    // 文件系统或设备私有数据
    void *i_private;                                
};
```

注意：这里的 `i_fop` 和 `i_cdev` 在当前源码中位于匿名 union 中，以上为了方便理解分开列出。


**关键成员解释**

| 成员            | 含义                             |
| ------------- | ------------------------------ |
| `i_mode`      | 文件类型和权限，例如 `S_IFCHR` 表示字符设备    |
| `i_uid/i_gid` | 文件所有者和所属组                      |
| `i_op`        | inode_operations，负责 inode 级别操作 |
| `i_sb`        | 所属超级块                          |
| `i_ino`       | inode 编号                       |
| `i_nlink`     | 硬链接数量                          |
| `i_rdev`      | 设备节点对应的主次设备号                   |
| `i_count`     | inode 引用计数                     |
| `i_fop`       | inode 对应的默认 file_operations    |
| `i_data`      | 文件的地址空间映射对象                    |
| `i_cdev`      | 已关联的字符设备 cdev                  |
| `i_private`   | 文件系统或设备私有数据                    |

这里对于字符设备，最重要的是：

```
dev_t i_rdev;
struct cdev *i_cdev;
```

前者记录设备号，后者可以缓存查找到的 cdev 实例。

###### struct file

```c
struct file {
    // 保护部分成员的锁
    spinlock_t f_lock;

    // 文件访问模式
    fmode_t f_mode;

    // 文件操作方法
    const struct file_operations *f_op;                        //这边就是驱动方法的接口了

    // 文件对应的地址空间
    struct address_space *f_mapping;

    // 驱动私有数据
    void *private_data;                                        //这个是用来给驱动传递数据的

    // 对应的 inode
    struct inode *f_inode;                                     //对应inode

    // 打开标志
    unsigned int f_flags;

    // 异步 I/O 标志
    unsigned int f_iocb_flags;

    // 打开者凭据
    const struct cred *f_cred;

    // 文件路径
    struct path f_path;

    // 文件当前位置
    loff_t f_pos;

    // 引用计数
    file_ref_t f_ref;

    // 其他成员……
};
```


**关键成员解释**

|成员|含义|
|---|---|
|`f_lock`|保护相关文件状态|
|`f_mode`|内核记录的读写模式|
|`f_op`|当前实际使用的 file_operations|
|`f_mapping`|文件地址空间映射|
|`private_data`|驱动私有数据指针|
|`f_inode`|指向对应的 inode|
|`f_flags`|用户传入的打开标志，如 `O_NONBLOCK`|
|`f_cred`|打开文件时的凭据|
|`f_path`|文件对应的挂载点和 dentry|
|`f_pos`|当前文件偏移量|
|`f_ref`|file 对象引用计数|

这里最重要的是：

```c
struct inode *f_inode;

const struct file_operations *f_op;

void *private_data;
```

它们分别负责：

- `f_inode`：知道自己对应哪个 inode。
- `f_op`：知道当前文件应该调用哪些操作方法。
- `private_data`：**保存驱动自己的上下文数据**。

---
对。`file->private_data` **和** `inode->i_private` **都是通用的** `void *` **私有数据指针，内核没有规定它们必须指向什么类型的数据，也没有规定统一的数据结构。**

但是，<mark style="background:#d3f8b6">它们有不同的使用惯例</mark>。

![[Pasted image 20261212165159.png|646]]

---

###### 总结

所以，哪怕我不构造cdev, mknod， 我就直接在一个模块里面构建device, class， 然后操作设备寄存器

你完全可以编写一个内核模块，只使用：

- `struct class`
- `struct device`
- `struct device_attribute`
- `show()` / `store()`

直接通过 sysfs 操作硬件寄存器，不需要 `cdev`，也不需要 `mknod`，甚至不需要创建 `/dev` 下的设备节点

![[Pasted image 20261212104257.png|514]]


**如何实现？**

首先创建 class 和 device：

```c
static struct class *led_class;
static struct device *led_device;

static int __init led_init(void)
{
    led_class = class_create("myled");

    if (IS_ERR(led_class))
        return PTR_ERR(led_class);

    led_device = device_create(
        led_class,
        NULL,
        0,              // dev_t = 0
        NULL,
        "led0"
    );

    if (IS_ERR(led_device)) {
        class_destroy(led_class);
        return PTR_ERR(led_device);
    }

    return 0;
}
```

这里特别注意：

```
0,  // dev_t = 0
```

因为我们不打算注册字符设备，所以不需要设备号，也就不会通过 devtmpfs 创建 `/dev/led0`。

但是仍然可以创建：

```
/sys/class/myled/led0/
```

接下来，为设备创建一个 brightness 属性。

```c
static ssize_t brightness_show(
    struct device *dev,
    struct device_attribute *attr,
    char *buf)
{
    // 读取硬件寄存器
    return sysfs_emit(buf, "0\n");
}

static ssize_t brightness_store(
    struct device *dev,
    struct device_attribute *attr,
    const char *buf,
    size_t count)
{
    // 解析用户输入
    // 操作硬件寄存器

    return count;
}

static DEVICE_ATTR_RW(brightness);
```

注册属性：

```c
device_create_file(
    led_device,
    &dev_attr_brightness
);
```

这样就有了：

```
/sys/class/myled/led0/
└── brightness
```

其中 `brightness_show()` 和 `brightness_store()` 就是我们自己实现的硬件操作函数。


**什么时候需要 cdev？**
这取决于你想向用户空间提供什么样的接口。

|使用场景|推荐接口|
|---|---|
|查询设备状态|sysfs|
|修改简单设备参数|sysfs|
|控制 LED 亮度|LED 子系统 / sysfs|
|大量数据读写|cdev / 专用设备子系统|
|DMA 缓冲区、mmap|cdev 或专用子系统|
|摄像头图像采集|V4L2|
|输入设备事件|Input 子系统|

sysfs 主要用于简单、结构化的属性访问，不适合传输大量数据。


---
**看一下走devtmpfs的open路径**
![[Pasted image 20261212105825.png]]


用户空间使用open()系统调用函数打开一个字符设备时(int fd = open(“dev/xxx”, O_RDWR))大致有以下过程：

- 在虚拟文件系统VFS中的查找对应与字符设备对应 struct inode节点
- **遍历哈希表cdev_map**，根据inod节点中的 **cdev_t设备号找到cdev对象**
- **创建struct file对象**（系统采用一个数组来管理一个进程中的多个被打开的设备，每个文件秒速符作为数组下标标识了一个设备对象）
- **初始化struct file对象**，将 struct file对象中的 **file_operations成员指向 struct cdev对象中的 file_operations成员**（file->fops = cdev->fops）
- **回调file->fops->open函数**

![[Pasted image 20261212110233.png|545]]



## procfs

这个文件系统，是针对整个linux系统的，可以查询所有的信息

> sysfs则是设备模型文件系统，devtmpfs则是设备文件文件系统

`procfs`（Process File System）是 **Linux 的一种虚拟文件系统，通常挂载在 `/proc` 目录下。**

它提供了**用户空间访问内核内部信息**的接口。

| 文件                 | 展示的信息            |
| ------------------ | ---------------- |
| `/proc/cpuinfo`    | CPU 信息           |
| `/proc/meminfo`    | 内存管理信息           |
| `/proc/modules`    | 已加载的内核模块         |
| `/proc/interrupts` | 中断使用情况           |
| `/proc/devices`    | 已注册的设备主设备号及名称    |
| `/proc/1234/`      | PID 为 1234 的进程信息 |




## 同一个驱动，管理不同设备

（<mark style="background:#fff88f">本质就是不同的cdev设备实例的资源绑定到struct file的private_data上</mark>）

那么如何来识别当前是操作的哪个设备，我用哪个实例呢？也就是面临，一个struct file代表一次操作，多个inode，不同的设备的问题

- 用inode->dev_t设备号区分
- 用inode->cdev 设备实例指针区分

### 在struct inode -> dev_t上做文章

在open方法实现中，利用inode中的次设备号，来分辨不同的设备，然后把每次打开的file->private_data负责指向不同实体设备专属的缓冲区。 即可实现一套驱动，适配不同设备

![[Pasted image 20261212165520.png]]

![[Pasted image 20261212165529.png]]![[Pasted image 20261212165539.png]]




### 在struct inode -> cdev上做文章

其实本质上，每个设备文件，就对应一个inode，每个inode，你肯定就知道他的设备号，以及对应的cdev实例是吧，

所以这个就是靠cdev实例，来得到配套的缓冲区来实现的对吧

```c
struct inode {
	设备号
	cdev* 指针
}

struct file {
	fops*
	private_data             //一般用来绑定该设备cdev的配套资源，比如专属的缓冲区
	inode*
}
```

然后我们执行open操作的时候，就可以根据inode的cdev指针，找到对应的buffer缓冲区，然后绑定buffer到private_data上



---
![[Pasted image 20261212171231.png]]


可以看到设备chrdev1中保存了字符串“hello world”，而设备chrdev2中保存了字符串“123456”。 只需要几行代码，就可以实现**一个驱动程序，控制多个设备**。

总结一下，**一个驱动支持多个设备的具体实现方式的重点在于如何运用file的私有数据成员**。 
- 第一种方法是通过将各自的数据缓冲区放到该成员中，在读写函数的时候，直接就可以对相应的数据缓冲区进行操作；
- 第二种方法则是通过将我们的数据缓冲区和字符设备结构体封装到一起，由于文件结构体inode的成员i_cdev保存了对应字符设备结构体， 使用container_of宏便可以获得封装后的结构体的地址，进而得到相应的数据缓冲区。

到这里，字符设备驱动就已经讲解完毕了。如果你发现自己有好多不理解的地方，学完本章之后，建议重新梳理一下整个过程， 有助于加深对整个字符设备驱动框架的理解


<u><mark style="background:#fff88f">以上，就是从用户空间---虚拟字符设备驱动的一个完整链路学习过程</mark></u>

---


## 实际字符设备驱动案例：led

- 在系统中没有操作系统的情况下，工程师可以根据硬件设备的特点自行定义接口，如对LED定义LightOn()、LightOff()等。 
- 而在有操作系统的情况下，设备驱动的架构则由相应的操作系统定义，**驱动工程师必须按照相应的架构设计设备驱动**
	- 如在本次实验中**必须设计file_operations的接口**。这样，设备驱动才能良好地整合到操作系统的内核中

**操作系统的存在究竟带来了什么好处呢**？

首先操作系统完成了**多任务并发**； 

- 其次操作系统为我们提供了**内存管理机制**，32位Linux操作系统可以让每个进程都能**独立访问4GB的内存空间**；
- 对于应用程序来说，应用程序将可使用统一的系统调用接口来访问各种设备， 通过write()、read()等函数读写文件就可以访问各种字符设备和块设备，而不用管设备的具体类型和工作方式。


### ioremap

这里最关键的，因为我们肯定要访问设备的内核地址空间MMIO嘛，所以呢，我们肯定是需要用到内存管理子系统的ioremap区域的，还记得吗？这个和vmalloc共享同一个区域

地址映射函数 (内核源码/arch/arc/mm/ioremap.c)

```c
void __iomem *ioremap(phys_addr_t paddr, unsigned long size)
#define ioremap ioremap
```

- **paddr：** 被映射的IO起始地址（物理地址）；
- **size：** 需要映射的空间大小，以字节为单位；
**返回值：** 一个指向__iomem类型的指针，**当映射成功后便返回一段虚拟地址空间的起始地址**，我们可以通过访问这段虚拟地址来实现实际物理地址的读写操作。

**ioremap 本质上就是建立一组新的页表映射关系。**

它不会分配 DDR，也不会把 UART 寄存器复制到 DDR 中。
它只是让 CPU 能够通过内核虚拟地址访问总线上的硬件寄存器。

> 所以，这里要注意纠正一下我们之前的理解偏差，我们前面学习内存管理子系统自举到启动完成的过程，建立的内核页表的直接映射，实际上是把DDR的物理ram的区域，映射到内核虚拟地址空间了。

**所以，cpu读取的地址全部都是虚拟地址（内核虚拟地址/用户虚拟地址），需要内核页表来翻译成物理地址。**

**所以，外设的MMIO的物理地址，本身并不会被直接映射到内核虚拟地址空间，而是由ioremap进行临时映射的。**


在使用**ioremap函数将物理地址转换成内核虚拟地址之后**，理论上我们便可以直接读写I/O内存，但是**为了符合驱动的跨平台以及可移植性**， 我们应该**使用linux中指定的函数**（如：<mark style="background:#fff88f">iowrite8()、iowrite16()、iowrite32()、ioread8()、ioread16()、ioread32()</mark>等）**去读写I/O内存**， 而非直接通过映射后的指向虚拟地址的指针进行访问

```c
unsigned int ioread8(void __iomem *addr)
unsigned int ioread16(void __iomem *addr)
unsigned int ioread32(void __iomem *addr)

void iowrite8(u8 b, void __iomem *addr)
void iowrite16(u16 b, void __iomem *addr)
void iowrite32(u32 b, void __iomem *addr)
```

- 第1行：读取一个字节（8bit）
- 第2行：读取一个字（16bit）
- 第3行：读取一个双字（32bit）
- 第5行：写入一个字节（8bit）
- 第6行：写入一个字（16bit）
- 第7行：写入一个双字（32bit）


对于读I/O而言，他们都只有一个__iomem类型指针的参数，指向被映射后的地址，返回值为读取到的数据据； 对于写I/O而言他们都有两个参数，第一个为要写入的数据，第二个参数为要写入的地址，返回值为空。

<mark style="background:#fff88f">与这些函数相似的还有writeb、writew、writel、readb、readw、readl等</mark>， 

在ARM架构下，writex（readx）函数与iowritex（ioreadx）有一些区别， <mark style="background:#fff88f">writex（readx）不进行端序的检查，而iowritex（ioreadx）会进行端序的检查</mark>。



### iounremap

这个就是释放映射了
```c
void iounmap(void *addr)
#define iounmap iounmap
```

**参数：**

- **addr：** 需要取消ioremap映射之后的起始地址（虚拟地址）。

**返回值：** 无

例如我们要取消一段被ioremap映射后的地址可以用下面的写法。
```c
iounmap(va_dr);     //释放掉ioremap映射之后的起始地址（虚拟地址）
```


---

### led驱动
![[Pasted image 20261212194659.png]]

![[Pasted image 20261212194726.png]]

![[Pasted image 20261212194748.png]]

![[Pasted image 20261212194802.png]]
![[Pasted image 20261212194809.png]]

![[Pasted image 20261212194920.png]]

![[Pasted image 20261212194929.png]]

> 可以看到，<mark style="background:#fff88f">这里使用的是第二种驱动写法，在inode->cdev上做文章</mark>


![[Pasted image 20261212195042.png]]

```c
#define container_of(ptr, type, member) ({                      \
        const typeof( ((type *)0)->member ) *__mptr = (ptr);    \
        (type *)( (char *)__mptr - offsetof(type,member) );})
```

函数参数和返回值如下：

**参数：**

- **ptr：** 结构体变量中某个成员的地址
- **type：** 结构体类型
- **member：** 该结构体变量的具体名字

**返回值：** 结构体type的首地址

原理其实很简单，就是通过已知类型type的成员member的地址ptr，计算出结构体type的首地址。 type的首地址 = ptr - size ，需要注意的是它们的大小都是以字节为单位计算的，container_of()函数的如下：

- 判断ptr 与 member 是否为同一类型
- 计算size大小，结构体的起始地址 = (type *)((char *)ptr - size) (注：强转为该结构体指针)

通过此函数我们便可以轻松地获取led_chrdev结构体的首地址了。

![[Pasted image 20261212195236.png]]

><mark style="background:#fff88f"> 所以，对于第二种驱动写法，我们一般会把file->private_data来指向当前该设备的全部资源的自定义结构体</mark>

![[Pasted image 20261212195335.png]]


![[Pasted image 20261212195412.png]]

![[Pasted image 20261212195632.png]]![[Pasted image 20261212195650.png]]

![[Pasted image 20261212195806.png]]


完整代码如下：

```c
#include <linux/init.h>
#include <linux/module.h>
#include <linux/cdev.h>
#include <linux/fs.h>
#include <linux/uaccess.h>
#include <linux/io.h>

#define DEV_NAME            "led_chrdev"
#define DEV_CNT                 (3)

static dev_t devno;
struct class *led_chrdev_class;

struct led_chrdev {
    struct cdev dev;
    unsigned int __iomem *va_dr;
    unsigned int __iomem *va_gdir;
    unsigned int __iomem *va_iomuxc_mux;
    unsigned int __iomem *va_ccm_ccgrx;
    unsigned int __iomem *va_iomux_pad;

    unsigned long pa_dr;
    unsigned long pa_gdir;
    unsigned long pa_iomuxc_mux;
    unsigned long pa_ccm_ccgrx;
    unsigned long pa_iomux_pad;

    unsigned int led_pin;
    unsigned int clock_offset;
};

static int led_chrdev_open(struct inode *inode, struct file *filp)
{

    unsigned int val = 0;
    struct led_chrdev *led_cdev =
        (struct led_chrdev *)container_of(inode->i_cdev, struct led_chrdev,
                                          dev);
    filp->private_data =
        container_of(inode->i_cdev, struct led_chrdev, dev);

    printk("open\n");

    led_cdev->va_dr = ioremap(led_cdev->pa_dr, 4);                  /*  */
    led_cdev->va_gdir = ioremap(led_cdev->pa_gdir, 4);
    led_cdev->va_iomuxc_mux = ioremap(led_cdev->pa_iomuxc_mux, 4);
    led_cdev->va_ccm_ccgrx = ioremap(led_cdev->pa_ccm_ccgrx, 4);
    led_cdev->va_iomux_pad = ioremap(led_cdev->pa_iomux_pad, 4);

    val = ioread32(led_cdev->va_ccm_ccgrx);
    val &= ~(3 << led_cdev->clock_offset);
    val |= (3 << led_cdev->clock_offset);

    iowrite32(val, led_cdev->va_ccm_ccgrx);
    iowrite32(5, led_cdev->va_iomuxc_mux);
    iowrite32(0x1F838, led_cdev->va_iomux_pad);

    val = ioread32(led_cdev->va_gdir);
    val &= ~(1 << led_cdev->led_pin);
    val |= (1 << led_cdev->led_pin);

    iowrite32(val, led_cdev->va_gdir);

    val = ioread32(led_cdev->va_dr);
    val |= (0x01 << led_cdev->led_pin);
    iowrite32(val, led_cdev->va_dr);

    return 0;
}

static int led_chrdev_release(struct inode *inode, struct file *filp)
{
    struct led_chrdev *led_cdev =
        (struct led_chrdev *)container_of(inode->i_cdev, struct led_chrdev,
                                          dev);
    iounmap(led_cdev->va_dr);
    iounmap(led_cdev->va_gdir);
    iounmap(led_cdev->va_iomuxc_mux);
    iounmap(led_cdev->va_ccm_ccgrx);
    iounmap(led_cdev->va_iomux_pad);
    return 0
}

static ssize_t led_chrdev_write(struct file *filp, const char __user * buf,
                            size_t count, loff_t * ppos)
{
    unsigned long val = 0;
    unsigned long ret = 0;

    int tmp = count;

    kstrtoul_from_user(buf, tmp, 10, &ret);
    struct led_chrdev *led_cdev = (struct led_chrdev *)filp->private_data;

    val = ioread32(led_cdev->va_dr);
    if (ret == 0)
            val &= ~(0x01 << led_cdev->led_pin);
    else
            val |= (0x01 << led_cdev->led_pin);

    iowrite32(val, led_cdev->va_dr);
    *ppos += tmp;
    return tmp;
}

static struct file_operations led_chrdev_fops = {
    .owner = THIS_MODULE,
    .open = led_chrdev_open,
    .release = led_chrdev_release,
    .write = led_chrdev_write,
};

static struct led_chrdev led_cdev[DEV_CNT] = {
    {.pa_dr = 0x0209C000,.pa_gdir = 0x0209C004,.pa_iomuxc_mux =
     0x20E006C,.pa_ccm_ccgrx = 0x20C406C,.pa_iomux_pad =
     0x20E02F8,.led_pin = 4,.clock_offset = 26},
    {.pa_dr = 0x20A8000,.pa_gdir = 0x20A8004,.pa_iomuxc_mux =
     0x20E01E0,.pa_ccm_ccgrx = 0x20C4074,.pa_iomux_pad =
     0x20E046C,.led_pin = 20,.clock_offset = 12},
    {.pa_dr = 0x20A8000,.pa_gdir = 0x20A8004,.pa_iomuxc_mux =
     0x20E01DC,.pa_ccm_ccgrx = 0x20C4074,.pa_iomux_pad =
     0x20E0468,.led_pin = 19,.clock_offset = 12},
};

static __init int led_chrdev_init(void)
{
    int i = 0;
    dev_t cur_dev;
    printk("led chrdev init\n");

    alloc_chrdev_region(&devno, 0, DEV_CNT, DEV_NAME);

    led_chrdev_class = class_create(THIS_MODULE, "led_chrdev");

    for (; i < DEV_CNT; i++) {

            cdev_init(&led_cdev[i].dev, &led_chrdev_fops);

            led_cdev[i].dev.owner = THIS_MODULE;

            cur_dev = MKDEV(MAJOR(devno), MINOR(devno) + i);

            cdev_add(&led_cdev[i].dev, cur_dev, 1);

            device_create(led_chrdev_class, NULL, cur_dev, NULL,
                          DEV_NAME "%d", i);
    }

    return 0;
}

module_init(led_chrdev_init);

static __exit void led_chrdev_exit(void)
{
    int i;
    dev_t cur_dev;
    printk("led chrdev exit\n");

    for (i = 0; i < DEV_CNT; i++) {

            cur_dev = MKDEV(MAJOR(devno), MINOR(devno) + i);

            device_destroy(led_chrdev_class, cur_dev);

            cdev_del(&led_cdev[i].dev);

    }
    unregister_chrdev_region(devno, DEV_CNT);
    class_destroy(led_chrdev_class);
}

module_exit(led_chrdev_exit);

MODULE_AUTHOR("embedfire");
MODULE_LICENSE("GPL");
```






# linux设备模型

这里就是只的sysfs这条分支了

在前面写的驱动中，我们发现编写驱动有个固定的模式只有往里面套代码就可以了，它们之间的大致流程可以总结如下：

- **模块实现**：实现入口函数xxx_init()和卸载函数xxx_exit()
- **申请设备号** register_chrdev_region()
- **初始化字符设备**，cdev_init函数（绑定fops）、cdev_add(绑定dev_t)函数
- **硬件初始化open**，如时钟寄存器配置使能，GPIO设置为输入输出模式等。
- 构建file_operation结构体内容，**实现硬件各个相关的操作(read, write)**
- 在终端上使用mknod根据设备号来进行创建设备文件(节点) (也可以在驱动使用class_create创建设备类、在类的下面device_create创建设备节点)

因此，在Linux开发驱动，只要能够掌握了这些“套路”，开发一个驱动便不是难事

<mark style="background:#fff88f">如果使用device_create，创建sysfs节点后，就会触发uevent，然后在devtmpfs里面自动创建对应的设备文件inode? 如果没有device_create的话，那么就要自己手动mknod设备文件节点</mark>

`device_create()` **不只是创建 sysfs 节点，它还会注册一个设备对象，并在设备注册过程中触发设备事件、创建对应的 devtmpfs 设备节点。**

但严格来说，<mark style="background:#fff88f">devtmpfs 创建设备节点并不是简单地监听 uevent 后再创建的，两者是设备注册过程中的协同机制</mark>。(这个了解就好了)


---

只要这样根据步骤来编写我们的驱动代码简单粗暴，但是**这存在着问题**，<mark style="background:#d2cbff">我们将硬件的信息都写进了驱动里了</mark>， 根据某个硬件编写的驱动只要修改了一下引脚接口，这个驱动代码就得重新修改才能使用，这显然是不合理的， 那有没有合适的解决方案呢？答案是肯定的，

<mark style="background:#fff88f">Linux引入了设备驱动模型分层的概念</mark>， 将我们编写的驱动代码分成了两块：**设备**与**驱动**。<mark style="background:#fff88f">设备负责提供硬件资源</mark>而<mark style="background:#fff88f">驱动代码负责去使用这些设备提供的硬件资源</mark>。 并**由总线将它们联系起来**。这样子就构成以下图形中的关系



![[Pasted image 20261212200845.png]]

设备模型通过几个数据结构来反映当前系统中总线、设备以及驱动的工作状况，提出了以下几个重要概念：

- **设备(device)** ：挂载在某个总线的物理设备；
- **驱动(driver)** ：与**特定设备相关的软件**，负责初始化该设备以及**提供一些操作该设备的操作方式**；
- **总线（bus)** ：负责管理挂载对应总线的设备以及驱动；
- **类(class)** ：对于具有相同功能的设备，归结到**一种类别**，进行分类管理；

> 这边其实是对**sysfs**的设备模型的更深入的理解

在根文件系统中有个/sys文件目录，里面记录各个设备之间的关系。 下面介绍/sys下几个较为重要目录的作用。

- **/sys/bus目录**下的**每个子目录**都是注册好了的**总线类型**。
	- 这里是设备按照**总线类型**分层放置的目录结构， **每个子目录(总线类型)下包含两个子目录**——<mark style="background:#fff88f">devices和drivers文件夹</mark>；
	- **其中devices下是该总线类型下的所有设备**， <mark style="background:#d3f8b6">而这些设备都是符号链接，它们分别指向真正的设备(/sys/devices/下)</mark>；如下图bus下的usb总线中的device则是Devices目 录下/pci()/dev 0:10/usb2的符号链接。
	- 而**drivers下是所有注册在这个总线上的驱动**，每个driver子目录下 是一些可以观察和修改的driver参数。

- **/sys/devices**目录下是**全局设备结构体系**，<mark style="background:#fff88f">包含所有被发现的注册在各种总线上的各种物理设备</mark>。一般来说， 所有的物理设备都按其在总线上的拓扑结构来显示。/sys/devices是内核对系统中所有设备的分层次表达模型， 也是/sys文件系统管理设备的最重要的目录结构。

- **/sys/class**目录下则是**包含所有注册在kernel里面的设备类型**，这是<mark style="background:#fff88f">按照设备功能分类的设备模型</mark>， 我们知道每种设备都具有自己特定的功能，比如：鼠标的功能是作为人机交互的输入，按照设备功能分类无论它 挂载在哪条总线上都是归类到/sys/class/input下。
![[Pasted image 20261212201318.png]]
将它们统一起来就形成了上面的拓扑图，记录着<mark style="background:#fff88f">设备与设备之间的关系</mark>。而我们这章的**重心则放在bus文件夹目录下**，创建自己的总线类型以及devices和drivers。

> 所以，总线设备驱动模型，其实是说的左侧的组织形式

![[Pasted image 20261212201632.png]]


在**总线上**管理着**两个链表**，分别管理着设备和驱动：
- 设备链表
	- 我们向系统注册一个**设备**时，便会向设备的管理链表插入我们的新设备
- 驱动链表
	- 当我们向系统注册一个**驱动**时，便会向驱动的管理链表插入我们的新驱动

在**插入的同时**总线会执行一个<mark style="background:#fff88f">bus_type结构体中</mark>**match的方法**对新插入的设备/驱动进行匹配
> 它们之间最简单的匹配方式则是对比名字，存在名字相同的设备/驱动便成功匹配)

在**匹配成功**的时候会调用**驱动**device_driver结构体中**probe方法**(通常在probe中获取设备资源，具体的功能可由驱动编写人员自定义)， 并且在**移除设备或驱动时**，会调用device_driver结构体中**remove方法**。
> 有点类似open，close?

以上只是设备驱动模型的 **机制** ，上面的match、probe、remove等方法需要我们来实现需要的功能


sysfs文件系统用于把内核的设备驱动导出到用户空间， 用户便可通过访问sys目录及其下的文件，来查看甚至控制内核的一些驱动设备

## 总线

总线是连接处理器和设备之间的桥梁，总线代表着同类设备需要共同遵守的工作时序，是连接处理器和设备之间的桥梁
> 这个就是说的是内部的外设总线

![[Pasted image 20261212202130.png]]

**总线驱动**则负责实现总线的各种行为，其管理着**两个链表**，分别是**添加到该总线的设备链表**以及**注册到该总线的驱动链表**

<mark style="background:#fff88f">当你向总线添加（移除）一个设备（驱动）时，便会在对应的列表上添加新的节点</mark>

> 所以，看起来，总线驱动，linux看来把soc的总线电路也当成外设了，只不过这是一个特殊的外设

<mark style="background:#fff88f">同时对挂载在该总线的驱动以及设备进行匹配，在匹配过程中会忽略掉那些已经有驱动匹配的设备</mark>

![[Pasted image 20261212202309.png]]

在内核中使用**结构体bus_type来表示总线**，如下所示

> 应该就是一个静态的全局变量实例了

```c
//定义一个总线设备 结构体
struct bus_type {
    const char              *name;
    const struct attribute_group **bus_groups;
    const struct attribute_group **dev_groups;
    const struct attribute_group **drv_groups;

    int (*match)(struct device *dev, struct device_driver *drv);
    int (*uevent)(struct device *dev, struct kobj_uevent_env *env);
    int (*probe)(struct device *dev);
    int (*remove)(struct device *dev);

    int (*suspend)(struct device *dev, pm_message_t state);
    int (*resume)(struct device *dev);

    const struct dev_pm_ops *pm;

    struct subsys_private *p;

};
```

- **name** :指定<mark style="background:#fff88f">总线的名称</mark>，当新注册一种总线类型时，会在<mark style="background:#fff88f">/sys/bus目录创建一个新的目录</mark>，目录名就是该参数的值；
    
- **drv_groups、dev_groups、bus_groups** :分别表示**驱动**、**设备**以及**总线的属性**。<mark style="background:#fff88f">这些属性可以是内部变量、字符串等等</mark>。通常会在<mark style="background:#fff88f">对应的/sys目录下在以文件的形式</mark>存在，
	- 对于驱动而言，在目录/sys/bus/**bus-name**/**driver**/driver-name存放了驱动的默认属性；
		- ![[Pasted image 20261212202705.png|390]]
	- 设备则在目录/sys/bus/**bus-name**/**devices**/device-name中。这些文件一般是可读写的，用户可以通过**读写操作**来**获取和设置这些attribute的值**。
		- ![[Pasted image 20261212202804.png|557]]
    
- **match** :当向总线注册一个新的设备或者是新的驱动时，**会调用该回调函数**。该回调函数主要负责判断是否有注册了的驱动适合新的设备，或者新的驱动能否驱动总线上已注册但没有驱动匹配的设备；
	- 这就是自动适配驱动机制
- **uevent** :<mark style="background:#fff88f">总线上的设备发生添加、移除或者其它动作时</mark>，就会**调用该函数**，**来通知驱动做出相应的对策**。
    
- **probe** :当**总线将设备以及驱动相匹配之后**，执行该**回调函数**,最终会调用驱动提供的probe函数。
	- 有点类似open
    
- **remove** :当**设备从总线移除时**，调用该**回调函数**；
	- 有点类似close
    
- **suspend、resume** :电源管理的相关函数，
	- 当**总线进入睡眠模式**时，会调用**suspend回调函数**；
	- 而**resume回调函数**则是在**唤醒总线的状态下执行**；
    
- **pm** :电源管理的结构体，存放了一系列跟总线电源管理有关的函数，与device_driver结构体中的pm_ops有关；
    
- **p** :该结构体用于存放**特定的私有数据**，其成员klist_devices和klist_drivers记录了挂载在该总线的设备和驱动；


---
在实际编写linux驱动模块时，**Linux内核已经为我们写好了大部分总线驱动**，<mark style="background:#fff88f">正常情况下我们一般不会去注册一个新的总线</mark>， 内核中提供了**bus_register函数来注册总线**，以及**bus_unregister函数来注销总线**，其函数原型如下

![[Pasted image 20261212203138.png|560]]


当我们成功注册总线时，会在/sys/bus/目录下创建一个新目录，目录名为我们新注册的总线名。**bus目录中包含了当前系统中已经注册了的所有总线**，例如i2c，spi，<mark style="background:#fff88f">platform等</mark>

我们看到**每个总线目录都拥有两个子目录devices和drivers**， **分别记录着挂载在该总线的所有设备以及驱动**

![[Pasted image 20261212203238.png|143]]



---

## 设备

好，既然上面讲完了总线，讲了他是如何管理设备，驱动的注册匹配的，下面看一下设备这个概念

**驱动开发的过程中，我们最关心的莫过于设备以及对应的驱动了**

- **/sys/devices**目录记录了**系统中所有设备**，实际上在sys目录下所有设备文件最终都会指向该目录对应的设备文件；
- **/sys/dev**记录所有的**设备节点**， 但实际上都是些链接文件，同样指向了devices目录下的文件
	- ![[Pasted image 20261212203604.png]]
	- ![[Pasted image 20261212203627.png]]

![[Pasted image 20261212203642.png]]


在内核使用**device结构体**来描述我们的**物理设备**
```c
struct device {
		struct kobject kobj;
		const char *init_name;
        struct device           *parent;
        struct bus_type *bus;
        struct device_driver *driver;
        void            *platform_data;
        void            *driver_data;
        struct device_node      *of_node;
        dev_t                   devt;
        struct class            *class;
		void (*release)(struct device *dev);
        const struct attribute_group **groups;  /* optional groups */ //这是二级指针，groups指向一组指针地址
		struct device_private   *p;
};
```
- **init_name** :指定该**设备的名称**，总线匹配时，一般会根据比较名字，来进行配对；
    
- **parent** :表示该设备的父对象，前面提到过，旧版本的设备之间没有任何关联，引入Linux设备模型之后，**设备之间呈树状结构，便于管理各种设备**；
    
- **bus** :表示该**设备依赖于哪个总线**，当我们注册设备时，内核便会将该设备注册到对应的总线。
    
- **of_node** :存放<mark style="background:#fff88f">设备树</mark>中**匹配的设备节点**。当内核使能设备树，总线负责将驱动的of_match_table以及设备树的compatible属性进行比较之后，将**匹配的节点保存到该变量**(<mark style="background:#fff88f">这个应该就是从设备树中加载出来的设备树节点</mark>)。
    
- **platform_data** :<mark style="background:#fff88f">特定设备的私有数据</mark>，通常定义在板级文件中；
    
- **driver_data** :同上，驱动层可通过dev_set/get_drvdata函数来获取该成员；
    
- **class** :<mark style="background:#fff88f">指向了该设备对应类</mark>，开篇我们提到的触摸，鼠标以及键盘等设备，对于计算机而言，他们都具有相同的功能，都归属于输入设备。我们可以在/sys/class目录下对应的类找到该设备，如input、leds、pwm等目录;
    
- **dev** :dev_t类型变量，字符设备章节提及过，它是用于标识设备的<mark style="background:#fff88f">设备号</mark>，该变量主要用于向/sys目录中导出对应的设备。
    
- **release** :回调函数，<mark style="background:#fff88f">当设备被注销时，会调用该函数</mark>。如果我们没定义该函数时，移除设备时，会提示“Device ‘xxxx’ does not have a release() function, it is broken and must be fixed”的错误。
    
- **group** :指向struct attribute_group类型的指针，<mark style="background:#fff88f">指定该设备的属性</mark>；


内核也提供相关的API来注册和注销设备，如下所示

![[Pasted image 20261212204125.png|600]]

## 驱动

前面两小节，已经大致介绍完总线以及设备。设备能否正常工作，取决于驱动。<mark style="background:#fff88f">驱动需要告诉内核， 自己可以驱动哪些设备，如何初始化设备</mark>。在内核中，使用device_driver结构体来描述我们的驱动，如下所示

```c
struct device_driver {
        const char              *name;
        struct bus_type         *bus;

        struct module           *owner;
        const char              *mod_name;      /* used for built-in modules */

        bool suppress_bind_attrs;       /* disables bind/unbind via sysfs */

        const struct of_device_id       *of_match_table;
        const struct acpi_device_id     *acpi_match_table;

        int (*probe) (struct device *dev);
        int (*remove) (struct device *dev);

        const struct attribute_group **groups;
        struct driver_private *p;

};
```

- **name** :指定**驱动名称**，总线进行匹配时，利用该成员与设备名进行比较；
    
- **bus** :表示**该驱动依赖于哪个总线**，内核需要保证在驱动执行之前，对应的总线能够正常工作；
    
- **suppress_bind_attrs** :布尔量，用于指定是否通过sysfs导出**bind与unbind文件**，**bind与unbind文件**是<mark style="background:#fff88f">驱动对象</mark>用于绑定/解绑关联的<mark style="background:#fff88f">设备对象</mark>。
    
- **owner** :表示该驱动的拥有者，一般设置为THIS_MODULE；
    
- **of_match_table** :**指定该驱动支持的设备类型**。当内核使能设备树时，会利用**该成员与设备树中的compatible属性进行比较**。
    
- **remove** :当<mark style="background:#fff88f">设备从操作系统中拔出或者是系统重启时，会调用该回调函数</mark>；
    
- **probe** :当**驱动以及设备匹配后，会执行该回调函数**，对设备进行初始化。通常的代码，都是以main函数开始执行的，但是在内核的驱动代码，都是从probe函数开始的。
	- 所以感觉可以把probe理解为这个实例对象的<mark style="background:#fff88f">启动函数</mark>
    
- **group** :指向struct **attribute_group类型的指针**，指定**该驱动的属性**；

内核提供了driver_register函数以及driver_unregister函数来注册/注销驱动，成功注册的驱动会记录在/sys/bus/bus-name/drivers目录， 函数原型如下所示：

![[Pasted image 20261212205126.png|673]]


到为止简单地介绍了**总线**、**设备**、**驱动**的**数据结构**以及**注册/注销接口函数**。下图是总线关联上设备与驱动之后的数据结构关系图![[Pasted image 20261212205425.png]]


![[Pasted image 20261212210340.png]]


系统启动之后会调用**buses_init函数**创建/sys/bus文件目录，这部分系统在开机时已经帮我们准备好了， 

接下去就是通过**总线注册函数bus_register进行总线注册**，

注册完总线后在**总线的目录下生成devices文件夹和drivers文件夹**， 

最后分别通过**device_register**以及**driver_register**函数**注册相对应的设备和驱动**

---

## attribute 文件

上面的bus, device, driver, 每个实例，都对应着/sys/下的一个目录

而下面我们的要介绍的attribute对象，则是对应一个具体的文件，对应一个暴露给用户的操作接口


```c
struct attribute {
    const char              *name;
    umode_t                 mode;
};
```

- **name** :指定文件的文件名；
- **mode** :指定文件的权限，


bus_type、device、device_driver结构体中都包含了一种数据类型**struct attribute_group**，如下所示，它是**多个attribute文件的集合**， **利用它进行初始化**，可以避免一个个注册attribute。


```c
struct attribute_group {
    const char              *name;
    umode_t                 (*is_visible)(struct kobject *,
                        struct attribute *, int);
    struct attribute        **attrs;
    struct bin_attribute    **bin_attrs;
};
```



### 设备属性文件

在开发单片机的时候，如果想要读取某个寄存器的值，你可能需要加入一些新的代码，并重新编译。

但对于Linux内核来讲，每次都需要编译一遍源码， 实在太浪费时间和精力了。

为此，**Linux提供以下接口**，来**注册和注销一个设备属性文件**。我们可以通过这些接口直接在用户层进行查询/修改，避免了重新编译内核的麻烦


```c
struct device_attribute {
    struct attribute        attr;
    ssize_t (*show)(struct device *dev, struct device_attribute *attr,
            char *buf);
    ssize_t (*store)(struct device *dev, struct device_attribute *attr,
            const char *buf, size_t count);
};

#define DEVICE_ATTR(_name, _mode, _show, _store) \
        struct device_attribute dev_attr_##_name = __ATTR(_name, _mode, _show, _store)
extern int device_create_file(struct device *device,
                const struct device_attribute *entry);
extern void device_remove_file(struct device *dev,
                const struct device_attribute *attr);
```

- **DEVICE_ATTR宏** 
	- 定义用于**定义一个device_attribute类型的变量**，##表示将##左右两边的标签拼接在一起，因此， 我们得到变量的名称应该是带有dev_attr_前缀的。该宏定义需要传入四个参数_name，_mode，_show，_store，分别代表了文件名， 文件权限，show回调函数，store回调函数。show回调函数以及store回调函数分别对应着用户层的cat和echo命令， 当我们使用cat命令，来获取/sys目录下某个文件时，最终会执行show回调函数；使用echo命令，则会执行store回调函数。 参数_mode的值，可以使用S_IRUSR、S_IWUSR、S_IXUSR等宏定义，更多选项可以查看读写文件章节关于文件权限的内容。
    
- **device_create_file** 函数
	- 用于**创建文件**，它有两个参数成员，第一个参数表示的是设备，前面讲解device结构体时，其成员中有个bus_type变量， 用于指定设备挂载在某个总线上，并且会在总线的devices子目录创建一个属于该设备的目录，**device参数可以理解为在哪个设备目录下，创建设备文件**。 **第二个参数则是我们自己定义的device_attribute类型变量**。
    
- **device_remove_file** 
	- 函数用于删除文件，**当我们的驱动注销时，对应目录以及文件都需要被移除**。 其参数和device_create_file函数的参数是一样。




### 驱动属性文件
驱动属性文件，和设备属性文件的作用是一样，唯一的区别在于函数参数的不同，函数接口如下

```c
struct driver_attribute {
    struct attribute attr;
    ssize_t (*show)(struct device_driver *driver, char *buf);
    ssize_t (*store)(struct device_driver *driver, const char *buf,
            size_t count);
};

#define DRIVER_ATTR_RW(_name) \
    struct driver_attribute driver_attr_##_name = __ATTR_RW(_name)
#define DRIVER_ATTR_RO(_name) \
    struct driver_attribute driver_attr_##_name = __ATTR_RO(_name)
#define DRIVER_ATTR_WO(_name) \
    struct driver_attribute driver_attr_##_name = __ATTR_WO(_name)

extern int __must_check driver_create_file(struct device_driver *driver,
                                    const struct driver_attribute *attr);
extern void driver_remove_file(struct device_driver *driver,
                const struct driver_attribute *attr);
```


- **DRIVER_ATTR_RW、DRIVER_ATTR_RO** 以及 **DRIVER_ATTR_WO** 宏定义
	- 用于**定义一个driver_attribute类型的变量**，**带有driver_attr_的前缀**，<mark style="background:#fff88f">区别在于文件权限不同</mark>， 
		- RW后缀表示文件可读写，
		- RO后缀表示文件仅可读，
		- WO后缀表示文件仅可写
	- 而且你会发现，DRIVER_ATTR类型的宏定义没有参数来设置show和store回调函数， **那如何设置这两个参数呢**？在写驱动代码时，**只需要你提供xxx_store以及xxx_show这两个函数**， 并确保**两个函数的xxx**和DRIVER_ATTR类型的**宏定义中名字**是一致的即可。
> 这个看来就是默认指向同名+后缀的方法
    
- **driver_create_file** 和 **driver_remove_file** 函数用于**创建和移除**文件，使用driver_create_file函数， 会在/sys/bus/bus-name/drivers/driver-name/目录下创建文件。

### 总线属性文件

同样的，Linux也为总线通过了相应的函数接口，如下所示：

```c
struct bus_attribute {
    struct attribute        attr;
    ssize_t (*show)(struct bus_type *bus, char *buf);
    ssize_t (*store)(struct bus_type *bus, const char *buf, size_t count);
};

//宏定义工厂方法：构造属性实例
#define BUS_ATTR(_name, _mode, _show, _store)       \
        struct bus_attribute bus_attr_##_name = __ATTR(_name, _mode, _show, _store)
        
        
        
//工厂方法：创建sysfs的对应的文件inode
extern int __must_check bus_create_file(struct bus_type *,
                    struct bus_attribute *);
extern void bus_remove_file(struct bus_type *, struct bus_attribute *);****
```

- **BUS_ATTR宏定义**
	- 用于定义一个bus_attribute变量，
- 使用**bus_create_file函数**，
	- 会在/sys/bus/bus-name下**创建对应的文件**。
- **bus_remove_file**
	- 则用于**移除该文件**。



---

### 答疑
![[Pasted image 20261213101918.png|469]]

你的三个问题实际上都指向 Linux 设备模型最核心的设计：**总线负责设备与驱动的匹配和协调，驱动负责具体设备的初始化与操作，sysfs 负责向用户空间暴露属性接口**


---

#### **1. drvname_show() 中的 buf 究竟是什么地址？**

你的判断完全正确：**这是内核虚拟地址（Kernel Virtual Address），不是用户虚拟地址。**
```
ssize_t drvname_show(
    struct device_driver *drv,
    char *buf)
{
    return sprintf(buf, "%s\n", name);
}
```

这里的 `buf` 是 **sysfs 内核框架提供的内核缓冲区**。所以可以直接使用：
```
sprintf(buf, "%s\n", name);
```

不需要 `copy_to_user()`。因为用户执行：
```
cat /sys/bus/xbus/drivers/xdev/drvname
```

实际调用过程可以简化为：
```
用户空间
    │
    │ read()
    ▼
VFS
    │
    ▼
sysfs / kernfs
    │
    │ 分配或准备内核缓冲区
    ▼
drvname_show(drv, buf)
    │
    │ sprintf(buf, "%s\n", name)
    ▼
内核缓冲区中得到字符串
    │
    ▼
sysfs / kernfs
    │
    │ copy_to_user()
    ▼
用户空间缓冲区
```

所以这里存在两次不同的操作：

|操作|地址空间|函数|
|---|---|---|
|驱动向 sysfs 缓冲区写入数据|内核空间|`sprintf()`、`sysfs_emit()`|
|sysfs 将数据返回给用户|内核到用户空间|内核内部完成用户数据拷贝|

反过来，`store()` 也是类似的。
```
ssize_t xdev_id_store(
    struct device *dev,
    struct device_attribute *attr,
    const char *buf,
    size_t count)
{
    kstrtoul(buf, 10, &id);

    return count;
}
```

这里的 `buf` 同样是内核空间地址。用户执行：
```
echo 100 > /sys/devices/.../xdev_id
```

sysfs 会先将用户写入的数据复制到内核缓冲区，然后调用你的 `store()`。所以也不需要 `copy_from_user()`。

**记住：sysfs 的 show/store 回调函数工作在内核空间，传入的 buf 也是内核空间地址。**

另外，现代内核推荐使用 `sysfs_emit()` 代替 `sprintf()` 来实现 show 回调，避免缓冲区越界


---

#### **2. 为什么 bus、device、device_driver 都有自己的回调函数？**

你发现的重复确实存在，但它们不是重复实现同一个功能，而是**不同层级对设备生命周期的分工**。

先看各自的职责：

| 所属结构体           | 回调函数        | 职责                                 |
| --------------- | ----------- | ---------------------------------- |
| `bus_type`      | `match()`   | 判断设备和驱动是否匹配                        |
| `bus_type`      | `probe()`   | **总线层**的设备初始化入口/代理（设备初始化的**一级**处理） |
| `bus_type`      | `remove()`  | **总线层**的设备解绑入口/代理（设备解绑的**一级**处理）   |
| `device_driver` | `probe()`   | 驱动初始化具体设备（设备初始化的**二级**处理）          |
| `device_driver` | `remove()`  | 驱动解除绑定时清理设备（设备解绑的**二级**处理）         |
| `device`        | `release()` | 设备对象生命周期结束时**释放对象内存**              |

这里有三个特别重要的区别。


**bus_type.match：负责匹配**
这个你已经理解了。

```
int xbus_match(struct device *dev,
               struct device_driver *drv)
{
    if (!strcmp(dev_name(dev), drv->name))
        return 1;

    return 0;
}
```

它只回答一个问题：

> 这个驱动是否能够管理这个设备？

它不负责初始化硬件，也不负责分配资源。




**bus_type.probe 和 device_driver.probe** <mark style="background:#fff88f">两层probe过程</mark>

在你这份教程对应的 Linux 4.19 风格实现中，驱动核心 `really_probe()` 有这样一段逻辑：

```
if (dev->bus->probe) {
    ret = dev->bus->probe(dev);
} else if (drv->probe) {
    ret = drv->probe(dev);
}
```

也就是说：

**如果 bus****_****type 实现了 probe，就优先调用 bus****_****type.probe；否则才直接调用 device****_****driver.probe。**

这两个函数并不是驱动核心自动连续调用的两个初始化阶段。


<mark style="background:#fff88f">为什么要设计两层</mark>？

<mark style="background:#d3f8b6">因为不同总线可能有自己的初始化流程。</mark>

例如**某个总线可能需要**：

1. 先完成**总线特有的配置**。
2. 配置**设备的时钟**或**电源域**。
3. **再调用具体驱动的 probe**。

因此，<mark style="background:#fff88f">总线层可以提供一个统一的初始化代理，再由它调用具体驱动的初始化函数</mark>。

你可以把它理解成：

```
Driver Core
    │
    ▼
bus_type.probe()
    │
    ├── 总线特有的初始化
    │
    ▼
device_driver.probe()
    │
    ├── 具体设备初始化
    │
    ▼
硬件初始化完成
```

注意：**这是总线选择采用代理模式时的逻辑，并不是内核自动保证的调用链。**






**device.release 和 device_driver.remove**

这两个更不是一回事。假设有一个设备：
```
struct xdev {
    struct device dev;

    void __iomem *regs;
};
```

**device****_****driver.remove()**
<mark style="background:#fff88f">当驱动解除与设备的绑定时调用</mark>。

例如：
```
static int xdrv_remove(struct device *dev)
{
    // 停止硬件
    // 关闭中断
    // 注销设备接口
    // 释放驱动管理的资源

    return 0;
}
```
<mark style="background:#d3f8b6">它负责的是驱动与设备之间的绑定生命周期</mark>。

**device.release()**
<mark style="background:#fff88f">当设备对象的引用计数最终归零时调用</mark>。

例如：
```
static void xdev_release(struct device *dev)
{
    struct xdev *x;

    x = container_of(dev, struct xdev, dev);

    kfree(x);
}
```
<mark style="background:#d3f8b6">它负责的是设备对象本身的内存释放</mark>。

两者的区别：
- `remove()`：**驱动不再管理这个设备**。
- `release()`：这个设备对象本身已经不再需要，可以**释放内存**。

`device_unregister()` 会先将设备从设备模型中注销，再减少引用计数。如果引用计数还没有归零，`release()` 还不会执行











#### **3. probe 究竟是什么？为什么设备匹配后需要执行它？**

这是整个设备模型最核心的部分。你的理解有一部分是正确的：`probe()` 确实负责初始化设备，初始化成功后，驱动就可以开始提供服务。

但需要纠正一个认识：

**probe 并不是 sysfs 专门提供的回调，而是 Linux 设备模型中设备与驱动绑定过程中的生命周期回调。**

sysfs 只是设备模型对用户空间提供的一种接口。

你的实验有三个模块：
- `xbus`：虚拟总线。
- `xdev`：虚拟设备。
- `xdrv`：虚拟驱动。

加载顺序假设是：

```
insmod xbus.ko
insmod xdev.ko
insmod xdrv.ko
```
![[Pasted image 20261213103801.png]]![[Pasted image 20261213103811.png]]![[Pasted image 20261213103825.png]]


这就是你执行：
```
dmesg | tail
```
看到 `xbus_match` 和 `xdrv_probe` 被调用的原因。






**如果是真实硬件，probe 要做什么？**

假设我们现在不是虚拟设备，而是真正的 SoC UART。
设备树：
```c
uart0: serial@10000000 {
    compatible = "ns16550a";
    reg = <0x10000000 0x1000>;
    interrupts = <10>;
};
```

设备和驱动匹配成功后，执行 UART 驱动的 `probe()`。
```c
static int uart_probe(struct platform_device *pdev)
{
    struct resource *res;
    void __iomem *base;

    // 1. 获取设备树中的 MMIO 资源
    res = platform_get_resource(
        pdev,
        IORESOURCE_MEM,
        0
    );

    // 2. 映射寄存器
    base = devm_ioremap_resource(
        &pdev->dev,
        res
    );

    if (IS_ERR(base))
        return PTR_ERR(base);

    // 3. 获取并配置时钟
    // 4. 获取并配置中断
    // 5. 初始化 UART 寄存器
    // 6. 注册串口子系统接口

    return 0;
}
```

这里 probe 做的事情非常重要：

|初始化工作|目的|
|---|---|
|获取设备资源|确认 MMIO、IRQ 等资源|
|ioremap|建立寄存器虚拟地址映射|
|时钟初始化|让硬件正常工作|
|GPIO / PinCtrl|配置引脚|
|IRQ 初始化|配置中断处理|
|硬件初始化|配置具体寄存器|
|注册子系统接口|向上层提供设备功能|

这才是真正的驱动初始化。

注意，UART 驱动实际通常通过 `serial_core` 注册串口接口，而不是简单创建一个自己的 sysfs 属性文件。


![[Pasted image 20261213104055.png|512]]

> 所以，<mark style="background:#d3f8b6">这就是各种驱动子系统了，他们都建立在linux的设备模型之上</mark>





#### **4. 回到你这个实验**

你这个实验实际上创建了三类 sysfs 属性：

|属性|创建方式|所属对象|
|---|---|---|
|`xbus_test`|`bus_create_file()`|总线|
|`xdev_id`|`device_create_file()`|设备|
|`drvname`|`driver_create_file()`|驱动|

它们并不需要等到 `probe()` 执行后才能创建。
例如：
```c
device_register(&xdev);

device_create_file(
    &xdev,
    &dev_attr_xdev_id
);
```

这里 `xdev_id` 属性在设备注册阶段就创建了，即使当时还没有驱动匹配成功，也可以访问它。
而：
```c
driver_register(&xdrv);

driver_create_file(
    &xdrv,
    &driver_attr_drvname
);
```

`drvname` 则属于驱动对象本身。Linux 设备模型允许设备、驱动和总线分别导出自己的属性。


这也说明：**sysfs 并不只是驱动初始化之后的操作接口，它是整个 Linux 设备模型的统一信息和属性接口。**






#### 【重要】5. **最后总结这三个层次**

|层次|核心问题|主要回调|
|---|---|---|
|Bus|哪个驱动可以管理哪个设备？如何协调绑定？|`match / probe / remove`|
|Driver|如何初始化、操作和解除管理具体设备？|`probe / remove`|
|Device|设备对象本身如何创建、管理和释放？|`release`|

你可以把整个过程记成：

```
设备注册 + 驱动注册
        │
        ▼
   bus.match()
        │
        ▼
     匹配成功
        │
        ▼
   bus.probe()
   或 driver.probe()
        │
        ▼
   设备初始化完成
        │
        ▼
      绑定成功
        │
        ▼
  注册/使用功能接口
        │
        ├── /dev
        ├── /sys
        ├── Input
        ├── V4L2
        └── 其他子系统
        │
        ▼
     设备解绑
        │
        ▼
 bus.remove() 或 driver.remove()
        │
        ▼
  device_unregister()
        │
        ▼
  最后引用释放
        │
        ▼
   device.release()
```

**你目前学习的这个 xbus 实验非常有价值：它实际上让你看到了 Linux Device Model 的核心机制——设备注册、驱动注册、总线匹配、probe、绑定、解绑和对象释放。**






# 平台设备驱动

在之前的字符设备程序中驱动程序，我们只要调用open()函数打开了相应的设备文件，就可以使用read()/write()函数， 通过file_operations这个文件操作接口来进行硬件的控制。**这种驱动开发方式简单直观**，<mark style="background:#ff4d4f">但是从软件设计的角度看，却是一种十分糟糕的方式</mark>


它有一个严重的问题，<mark style="background:#ff4d4f">就是设备信息和驱动代码杂糅在一起</mark>，在我们驱动程序中各种硬件寄存器地址随处可见。 本质上，<mark style="background:#ff4d4f">这种驱动开发方式与单片机的驱动开发并没有太大的区别</mark>，一旦硬件信息发生变化甚至设备已经不在了，就必须要修改驱动源码。 <mark style="background:#d3f8b6">我们之前做的事情只不过是简单地给它套了一个文件操作接口的外壳</mark>


**为了解决这种驱动代码和设备信息耦合的问题**，linux提出了<mark style="background:#fff88f">设备驱动模型</mark>。前面章节我们已经对设备驱动模型进行了深入剖析，

在设备驱动模型中， 引入**总线的概念**可以对**驱动代码**和**设备信息**进行分离。但是**驱动中总线的概念是软件层面的一种抽象**，与我们SOC中物理总线的概念并不严格相等：

- **物理总线**：芯片与各个功能外设之间传送信息的公共通信干线，其中又包括数据总线、地址总线和控制总线，以此来传输各种通信时序。
- **驱动总线**：负责<mark style="background:#fff88f">管理设备和驱动。制定设备和驱动的匹配规则</mark>，一旦总线上注册了新的设备或者是新的驱动，总线将尝试为它们进行配对。


一般对于**I2C、SPI、USB这些常见类型的物理总线**来说，Linux内核**会自动创建与之相应的驱动总线**，因此I2C设备、SPI设备、 USB设备自然是注册挂载在相应的总线上。

但是，实际项目开发中还有很多**结构简单的设备**，对它们进行控制并不需要特殊的时序。 它们**也就没有相应的物理总线**，比如**led、rtc时钟、蜂鸣器、按键**等等，Linux**内核将不会为它们创建相应的驱动总线**， <mark style="background:#fff88f">也就是没有bus_type的结构体了</mark>

为了使这部分设备的驱动开发也能够遵循设备驱动模型，Linux内核引入了一种虚拟的总线——**平台总线（platform bus)**。 <mark style="background:#fff88f">平台总线</mark>用于管理、挂载那些**没有相应物理总线的设备**，这些设备被称为**平台设备**，对应的设备驱动则被称为**平台驱动**

> 原来是这样，这个就是我们说的那些SOC直连hart的总线设备

**平台设备驱动**的核心依然是Linux设备驱动模型，
- **平台设备使用platform_device结构体**来进行表示，其<mark style="background:#fff88f">继承了设备驱动模型中的device结构体</mark>。 
- 而**平台驱动使用platform_driver结构体**来进行表示，其则是**继承了设备驱动模型中的device_driver结构体**。


## 平台总线

platform_bus, 对应于 bus_type, 其实还是一样的，就是**创建了一个唯一的实例，用来作为平台总线**

在Linux的设备驱动模型中，总线是最重要的一环。上一节中，我们提到过**总线是负责匹配设备和驱动**， 它**维护着两个链表**，里面记录着各个**已经注册的平台设备**和**平台驱动**。每当有新的设备或者是新的驱动加入到总线时， 总线便会调用**platform_match**函数对<mark style="background:#fff88f">新增的设备或驱动，进行配对</mark>。内核中使用bus_type来抽象描述系统中的总线，平台总线结构体原型如下所示

```c
struct bus_type platform_bus_type = {

    .name           = "platform",
    .dev_groups     = platform_dev_groups,
    .match          = platform_match,
    .uevent         = platform_uevent,
    .pm             = &platform_dev_pm_ops,

};

EXPORT_SYMBOL_GPL(platform_bus_type);
```

内核用**platform_bus_type 对象实例**来描述**平台总线**，该总线在linux内核启动的时候**自动进行注册**

![[Pasted image 20261213110201.png|600]]

可以看到注册接口调用是一样的

这里重点是**platform总线的match函数指针**，该函数指针指向的函数将**负责实现平台总线和平台设备的匹配过程**。

**对于每个总线**， 它都必须实例化该函数指针。platform_match的函数原型如下：

```c
#define to_platform_device(x)     (container_of((x), struct platform_device, dev)
#define to_platform_driver(drv)   (container_of((drv), struct platform_driver, driver))

static int platform_match(struct device *dev, struct device_driver *drv)
{
	//基类变子类指针
    struct platform_device *pdev = to_platform_device(dev); 
    struct platform_driver *pdrv = to_platform_driver(drv);

    /* When driver_override is set, only bind to the matching driver */
    if (pdev->driver_override)
        return !strcmp(pdev->driver_override, drv->name);

    /* Attempt an OF style match first */
    if (of_driver_match_device(dev, drv))
        return 1;

    /* Then try ACPI style match */
    if (acpi_driver_match_device(dev, drv))
        return 1;

    /* Then try to match against the id table */
    if (pdrv->id_table)
        return platform_match_id(pdrv->id_table, pdev) != NULL;

    /* fall-back to driver name match */
    return (strcmp(pdev->name, drv->name) == 0);

}
```

- 第8-21行：**platform总线提供了四种匹配方式**，并且这四种方式**存在着优先级**：
	- 设备树机制>ACPI匹配模式>id_table方式>字符串比较。
	- 虽然匹配方式五花八门，但是并没有涉及到任何复杂的算法，都只是在匹配的过程中，**比较一下设备和驱动提供的某个成员的字符串是否相同**。 
		- <mark style="background:#fff88f"> 设备树</mark>是一种描述硬件的数据结构，它用一个非C语言的脚本来描述这些硬件设备的信息。驱动和设备之间的匹配时通过比较compatible的值。
		- <mark style="background:#fff88f">acpi主要是用于电源管理</mark>，基本上用不到，这里就并不进行讲解了。关于设备树的匹配机制，会在设备树章节进行详细分析。

<mark style="background:#fff88f">下面来简单介绍一下，platform_bus的match机制之一：id_table匹配方式</mark>

在定义结构体**platform_driver**时，我们需要**提供一个id_table的数组**，该数组<mark style="background:#fff88f">说明了当前的驱动能够支持的设备</mark>。当加载该驱动时，总线的match函数发现id_table非空， 则会比较**id_table中的name成员和平台设备的name成员**，若相同，则会返回匹配的条目

```c
static const struct platform_device_id *platform_match_id(
            const struct platform_device_id *id,
            struct platform_device *pdev)

{
    while (id->name[0]) {
        if (strcmp(pdev->name, id->name) == 0) {
            pdev->id_entry = id;
            return id;
        }
        id++;
    }
    return NULL;
}
```

这里的代码实现并不复杂，只是通过字符串进行配对

每当有新的驱动或者设备添加到总线时，总线便会调用match函数对新的设备或者驱动进行配对。 
- platform_match_id函数中第一个参数为驱动提供的id_table，
- 第二个参数则是待匹配的平台设备
![[Pasted image 20261215164453.png]]



![[Pasted image 20261215164511.png]]
## 平台设备

### **platform_device结构体**

内核使用platform_device结构体来描述平台设备
```c
 struct platform_device {
     const char *name;                                 //设备名称
     int id;
     struct device dev;                                //基类对象
     u32 num_resources;
     struct resource *resource;
     const struct platform_device_id *id_entry;        //驱动识别的设备项
     /* 省略部分成员 */
 };
```

- **name：** <mark style="background:#fff88f">设备名称</mark>，总线进行匹配时，会<mark style="background:#fff88f">比较设备和驱动的名称是否一致</mark>；
- **id：** 指定<mark style="background:#fff88f">设备的编号</mark>，Linux支持同名的设备，而**同名设备之间则是通过该编号进行区分**；
- **dev：** 基类结构体，Linux设备模型中的device结构体，linux内核大量使用了面向对象思想，platform_device通过继承该结构体可复用它的相关代码，方便内核管理平台设备；
- **num_resources：** 记录**资源的个数**，当结构体成员resource存放的是数组时，需要记录resource数组的个数，内核提供了宏定义ARRAY_SIZE用于计算数组的个数；
- **resource：** **平台设备提供给驱动的资源**，如<mark style="background:#fff88f">irq，dma，内存等等</mark>。该结构体会在接下来的内容进行讲解；
- **id_entry：** **平台总线提供的另一种匹配方式**，原理依然是通过比较字符串，这部分内容会在平台总线小节中讲，这里的id_entry用于保存匹配的结果；


### 设备信息

平台设备的工作是为驱动程序提供设备信息,设备信息包括**硬件信息**和**软件信息**两部分

- **硬件信息**：驱动程序需要使用到什么**寄存器**，占用哪些**中断号**、**内存资源**、IO口等等
- **软件信息**：以太网卡设备中的MAC地址、**I2C设备中的设备地址**、SPI设备的片选信号线等等

对于硬件信息，使用结构体struct resource来保存设备所提供的资源，比如设备使用的中断编号，寄存器物理地址等，结构体原型如下

```c
/*
* Resources are tree-like, allowing
* nesting etc..
*/

struct resource {
    resource_size_t start;
    resource_size_t end;
    const char *name;
    unsigned long flags;
    /* 省略部分成员 */
};
```

- **name：** 指定资源的名字，可以设置为NULL；
- **start、end：** 指定资源的起始地址以及结束地址
- **flags：** 用于指定该**资源的类型**，在Linux中，资源包括I/O、Memory、Register、IRQ、DMA、Bus等多种类型，最常见的有以下几种：
![[Pasted image 20261215165205.png|413]]

**设备驱动程序的主要目的是操作设备的寄存器**。

不同架构的计算机提供不同的操作接口，主要有**IO端口映射**和**IO內存映射**两种方式。 

- 对应于**IO端口映射**方式，只能通过专门的接口函数（如inb、outb）才能访问； 
	- 一般不用
- 采用**IO内存映射**的方式，可以像访问内存一样，去读写寄存器。<mark style="background:#fff88f">在嵌入式中，基本上没有IO地址空间，所以通常使用IORESOURCE_MEM</mark>

在资源的**起始地址**和**结束地址**中，对于IORESOURCE_IO或者是IORESOURCE_MEM，他们**表示要使用的内存的起始位置以及结束位置**； 若是只用一个中断引脚或者是一个通道，则它们的start和end成员值必须是相等的。

而对于<mark style="background:#fff88f">软件信息</mark>，这种特殊信息需要我们以<mark style="background:#fff88f">私有数据的形式进行封装保存</mark>，我们注意到platform_device结构体中，**有个device结构体类型的成员dev**。在前面章节，我们提到过Linux设备模型使用device结构体来抽象物理设备， 该结构体的成员<mark style="background:#fff88f">platform_data可用于保存设备的私有数据</mark>。**platform_data是void类型的万能指针**，无论你想要提供的是什么内容，只需要把数据的地址赋值给platform_data即可，还是以GPIO引脚号为例，示例代码如下

```c
unsigned int pin = 10;

struct platform_device pdev = {
    .dev = {
        .platform_data = &pin;
    }
}
```

将保存了GPIO引脚号的变量pin地址赋值给platform_data指针，**在驱动程序中通过调用平台设备总线中的核心函数**，可以获取到我们需要的引脚号

### 注册/注销平台设备

![[Pasted image 20261215165747.png]]

> 到这里，平台设备的知识已经讲解完毕，
> 
> 平台设备的主要内容是将硬件部分的代码与驱动部分的代码分开，注册到平台设备总线中。平台设备总线为设备和驱动之间搭建 了一座桥——统一的数据结构以及函数接口，设备和驱动的数据交互直接在“这座桥上”进行




## 平台驱动

### platform_driver结构体

```c
struct platform_driver {
    int (*probe)(struct platform_device *);
    int (*remove)(struct platform_device *);
    struct device_driver driver;
    const struct platform_device_id *id_table;

};

struct platform_device_id {
    char name[PLATFORM_NAME_SIZE];       //这个就是一个char*,也就是驱动支持的设备名称
    kernel_ulong_t driver_data;          //这个是支持的这个设备的配置，比如寄存器相关信息

};
```

- **probe：** 函数指针，**驱动开发人员需要在驱动程序中初始化该函数指针**，当总线为设备和驱动匹配上之后，会回调执行该函数。我们一般通过该函数，**对设备进行一系列的初始化**。
    
- **remove：** 函数指针，驱动开发人员需要在驱动程序中初始化该函数指针，**当我们移除某个平台设备时**，会回调执行该函数指针，该函数实现的操作，**通常是probe函数实现操作的逆过程**。
    
- **driver：** Linux设备模型中用于抽象驱动的device_driver结构体，platform_driver继承该结构体，也就获取了设备模型驱动对象的特性；
    
- **id_table：** 表示该驱动能够兼容的设备类型。

![[Pasted image 20261215170126.png]]


![[Pasted image 20261215170818.png]]

### 注册/注销平台驱动

这个还是经典的两个方法
![[Pasted image 20261216143415.png|503]]


### probe中获取platform_device的软硬件设备信息

![[Pasted image 20261216143505.png|560]]
假若资源类型为IORESOURCE_IRQ，平台设备驱动还提供以下函数接口，来获取<mark style="background:#fff88f">中断引脚</mark>，
![[Pasted image 20261216143550.png|601]]



![[Pasted image 20261216143726.png]]



## 平台设备驱动框架使用方法
![[Pasted image 20261216143826.png]]


<mark style="background:#fff88f">感觉基本上就是框架编程了</mark>

![[Pasted image 20261216143926.png]]

- 使用宏定义来对GPIO引脚的寄存器进行封装，具体每个寄存器的作用，可以参考《IMX6ULRM》用户手册。

![[Pasted image 20261216144350.png]]

![[Pasted image 20261216144732.png]]




![[Pasted image 20261216144741.png]]


![[Pasted image 20261216144828.png]]




![[Pasted image 20261216145257.png]]

![[Pasted image 20261216145329.png]]


```c
struct led_data {
    unsigned int led_pin;
    unsigned int clk_regshift;

    unsigned int __iomem *va_dr;               //这边是定义好内核虚拟空间对象，用来ioremap到设备资源里面的物理地址MMIO
    unsigned int __iomem *va_gdir;
    unsigned int __iomem *va_iomuxc_mux;
    unsigned int __iomem *va_ccm_ccgrx;
    unsigned int __iomem *va_iomux_pad;

    struct cdev led_cdev;                      //同时新增了cdev的文件操作路径接口，这样和sysfs一样可以控制
};

static int led_pdrv_probe(struct platform_device *pdev)
{
    struct led_data *cur_led;
    unsigned int *led_hwinfo;

    struct resource *mem_dr;
    struct resource *mem_gdir;
    struct resource *mem_iomuxc_mux;
    struct resource *mem_ccm_ccgrx;
    struct resource *mem_iomux_pad;

    dev_t cur_dev;
    int ret = 0;

    printk("led platform driver probe\n");

    //第一步：提取平台设备提供的资源
    cur_led = devm_kzalloc(&pdev->dev, sizeof(struct led_data), GFP_KERNEL);
    if(!cur_led)
        return -ENOMEM;

    led_hwinfo = devm_kzalloc(&pdev->dev, sizeof(unsigned int)*2, GFP_KERNEL);
    if(!led_hwinfo)
        return -ENOMEM;

    /* get the pin for led and the reg's shift */
    led_hwinfo = dev_get_platdata(&pdev->dev);
    cur_led->led_pin = led_hwinfo[0];
    cur_led->clk_regshift = led_hwinfo[1];

    /* get platform resource */
    mem_dr = platform_get_resource(pdev, IORESOURCE_MEM, 0);
    mem_gdir = platform_get_resource(pdev, IORESOURCE_MEM, 1);
    mem_iomuxc_mux = platform_get_resource(pdev, IORESOURCE_MEM, 2);
    mem_ccm_ccgrx = platform_get_resource(pdev, IORESOURCE_MEM, 3);
    mem_iomux_pad = platform_get_resource(pdev, IORESOURCE_MEM, 4);

    cur_led->va_dr =
        devm_ioremap(&pdev->dev, mem_dr->start, resource_size(mem_dr));

    cur_led->va_gdir =
        devm_ioremap(&pdev->dev, mem_gdir->start, resource_size(mem_gdir));

    cur_led->va_iomuxc_mux =
        devm_ioremap(&pdev->dev, mem_iomuxc_mux->start,resource_size(mem_iomuxc_mux));

    cur_led->va_ccm_ccgrx =
        devm_ioremap(&pdev->dev, mem_ccm_ccgrx->start,
            resource_size(mem_ccm_ccgrx));

    cur_led->va_iomux_pad =
        devm_ioremap(&pdev->dev, mem_iomux_pad->start,resource_size(mem_iomux_pad));

    //第二步：注册字符设备
    cur_dev = MKDEV(DEV_MAJOR, pdev->id);

    register_chrdev_region(cur_dev, 1, "led_cdev");
    cdev_init(&cur_led->led_cdev, &led_cdev_fops);

    ret = cdev_add(&cur_led->led_cdev, cur_dev, 1);
    if(ret < 0)
    {
        printk("fail to add cdev\n");
        goto add_err;
    }

    device_create(my_led_class, NULL, cur_dev, NULL, DEV_NAME "%d", pdev->id);

    /* save as drvdata */
    platform_set_drvdata(pdev, cur_led);
    return 0;

add_err:
    unregister_chrdev_region(cur_dev, 1);
    return ret;

}
```
![[Pasted image 20261216145642.png]]




具体可以参考

- [[Linux-平台设备驱动-答疑1-MODULE_DEVICE_TABLE]]
- [[Linux-平台设备驱动-答疑2-整体驱动架构]]
- [[Linux-平台设备驱动-答疑3- pdev,pdrv关联关系分析]]
- [[Linux-平台设备驱动-答疑4-open中，inode定位运行时资源]]
- [[Linux-平台设备驱动-答疑5-实例内存分配]]


























