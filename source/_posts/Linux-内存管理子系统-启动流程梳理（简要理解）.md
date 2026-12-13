
重点回答你一直在追问的几个问题：

- Linux 第一条内核指令在哪里执行？
- **第一张页表究竟存放在 DDR 的哪个物理地址？**
- 在没有 Buddy Allocator 的时候，谁来分配页表页面？
- 内核什么时候真正开始使用高虚拟地址？
- `struct page`、Zone、Buddy、SLUB 分别在哪个阶段出现？
- 第一个用户进程的 `task_struct`、`mm_struct`、页表和用户数据页如何创建？

对照了 Linux 的 **x86 启动源码**。下面主要采用 **32 位 x86 Linux、3G/1G 地址布局、4 KB 页面**这个模型。

需要明确：现代 Linux 的启动代码比你截图里的流程复杂，尤其要区分压缩内核启动阶段和解压后的正式内核启动阶段。我们先建立完整过程，再对应真实源码。

# **一、 Linux 启动的整体架构**

1. **硬件启动与 Bootloader**
   CPU 复位 → 固件初始化 → 加载 Linux 镜像 → 跳转内核启动入口。

2. **早期地址转换环境**
   执行 `startup_32` → 准备初始页表 → 配置 CR3 → 开启分页 → 使用内核虚拟地址。

3. **初始化内核基础设施**
   进入 `start_kernel()`，读取硬件内存地图，建立早期内存管理和必要的正式内核映射。

4. **初始化物理内存管理**
   `memblock` → PFN / `struct page` → NUMA Node / Zone → Buddy Allocator。

5. **初始化内核分配器**
   SLUB、页表分配辅助机制、vmalloc 等逐步就绪。

6. **建立进程管理与用户地址空间**
   创建内核任务，准备 `task_struct`、`mm_struct`、VMA、用户页表。

7. **进入用户态**
   加载用户程序、建立用户栈等，必要时触发 Page Fault 分配数据页，开始执行用户代码。

这里不是严格的七段互不重叠的流水线。比如早期物理内存管理和内核页表扩展可能交错，最初的任务也早于完整的 SLUB 初始化。

# **二、第一阶段：CPU 加电**

## **2.1 CPU 上电时，bootloader启动（物理地址空间）**

以传统 PC 的 BIOS 启动路径为例：
```
CPU Reset
    ↓
执行固件代码
    ↓
BIOS 初始化基本硬件
    ↓
启动 Bootloader
    ↓
Bootloader 读取 Linux bzImage
    ↓
准备启动参数
    ↓
跳转到 Linux 的启动入口
```

Bootloader 需要为内核准备合适的运行环境。

按照 Linux x86 32 位启动协议，进入相应的 32 位内核入口时，CPU 应当处于：

- 32 位保护模式。
- 分页关闭。
- 使用平坦分段。
- 中断关闭。
- 某些寄存器保存启动参数的位置。

这点非常重要：**Linux 的完整分页机制此时还没有建立，但 CPU 已经可以执行存放在物理内存中的机器指令。**



## **2.2 内核镜像加载到DDR （物理地址）**

传统 x86 的 `bzImage` 启动协议中，保护模式内核部分的**经典加载地址**是：

![[Pasted image 20261118105124.png|127]]也就是物理地址 **1 MiB**。


但要注意，`bzImage` 是**压缩启动镜像**，不等于已经解压好的 `vmlinux`。（<mark style="background:#d2cbff">vm就是镜像里面的地址都是内核虚拟地址</mark>）

Bootloader 装入的是启动镜像，随后解压程序会将正式内核放到满足要求的物理内存位置。

较新的内核还支持重定位和 KASLR，因此不能认为所有 Linux 版本的正式内核都固定存放在 1 MiB。

Linux 官方启动协议对传统 `bzImage` 的加载地址有明确说明。


## **2.3 此时 DDR 中有什么？**

![[Pasted image 20261118105242.png|405]]



---



# **三、第二阶段：第一张页表到底放在哪里？**

这是你目前最应该掌握的部分。

先给出明确答案：

**早期页表的存储空间，可以在编译链接内核时就预先安排在内核镜像的静态区域中，也可以由启动代码从预留的早期物理内存中取得。**

在我们正在讨论的 x86 32 位 Linux 源码中，两种方式都能看到。

## **3.1 静态预留：initial_page_table**

看 Linux 的真实源码：

`arch/x86/kernel/head_32.S`

其中能找到类似以下定义：

```
__PAGE_ALIGNED_BSS

    .align PGD_ALIGN

initial_page_table:
    .fill 1024,4,0
```

这里为了展示主要机制，省略了条件编译及其他符号。

这段代码表达的是：

- 在页对齐的 BSS 区域预留空间。
- `initial_page_table` 是一个符号。
- `.fill 1024,4,0` 预留 1024 个 4 Bytes 元素。
- 合计<mark style="background:#d2cbff"> 4096 Bytes</mark>。

也就是说，**在非 PAE 的对应配置下，内核镜像已经为初始页目录准备了一张 4 KB 的存储空间。**

它不需要通过 `kmalloc()` 创建，也不需要先初始化 Buddy。
真实源码中还定义了 `swapper_pg_dir` 等符号，而 PAE 配置下的初始页表组织略有不同。

> <mark style="background:#fff88f">所以是镜像中预留了一个页大小的空间，你拷贝镜像后，就存在于DDR中了</mark>


### **这张表的物理地址是多少？（物理地址）**

假设链接器为它安排了**虚拟地址**：（因为是vmlinux，所以里面的镜像内容都有内核虚拟地址）

```
initial_page_table
VA = 0xC0800000
```

再假设这个内核采用：（<mark style="background:#fff88f">所以这个是裸机物理地址就可以直接计算出来的</mark>）
![[Pasted image 20261118105531.png|179]]
那么：

```
initial_page_table
PA = 0x00800000
```

这个 `0x00800000` 是**示例物理地址，不是 Linux 固定规定的地址**。

它的真实位置由：

1. 链接脚本中的布局；
2. 内核实际物理加载位置；
3. 重定位配置；
4. 编译生成的符号偏移；

共同决定。因此，不能脱离具体内核版本和镜像，直接说 `initial_page_table` 一定存放在 DDR 的某个固定地址。





## **3.2 没开启分页，怎么访问这个静态符号？（物理地址空间）**

<mark style="background:#fff88f">现在还是处于裸机的bootloader的阶段，所以CPU的寄存器里面都是物理地址，通过上面我们可以直接得到vmlinux里面的早期页表的页的物理地址</mark>

真实的 `head_32.S` 中存在：
```
#define pa(X) ((X) - __PAGE_OFFSET)
```

然后启动代码可以使用类似：
```
movl $pa(initial_page_table), %eax
```

的表达式。

含义是：
**虽然符号具有内核高虚拟地址形式的链接值，但早期汇编代码可以根据已知的地址偏移，计算出启动阶段要使用的物理地址。**

注意，真实系统还可能有重定位修正；这里先理解固定加载偏移的情况即可。**并不需要 CPU 先开启 MMU，才能计算这个符号的物理地址。**




## **3.3 动态预留：早期页表页存放在 \_\_brk_base 后面**

这比静态定义更值得你研究。

真实的 `arch/x86/kernel/head32.c` 中可以找到：
```
pte_t *ptep =
    (pte_t *)__pa_nodebug(__brk_base);
```

以及：
```
void __init mk_early_pgtbl_32(void)
{
    // 建立早期页表
}
```

源码明确说明，早期创建的一组页表位于 `__brk_base` 之后，并且会更新 `_brk_end` 来标记已使用区域的末尾。

<mark style="background:#fff88f">如下就是这个早期页表的内部的结构，是从__brk_base开始的</mark>
![[Pasted image 20261118105848.png|439]]



**编译链接时，内核就已经为它安排或预留了可使用的存储区域。启动代码只是把符合 MMU 格式的页表项写进这些真实的物理内存字节中。**

<mark style="background:#fff88f">这也解释了为什么它不依赖 Buddy Allocator</mark>。


---



# **四、开启分页：从物理地址执行转为内核虚拟地址执行**

现在早期页表已经存放在 DDR 中，**也已经填写了部分映射**。<mark style="background:#fff88f">此时PC指针仍然是物理地址，但是已经指向了vmlinux的.text开始执行了</mark>


## **4.1 先准备两套映射**

为了便于理解，假设：

- 内核早期代码物理地址：`0x00100000`
- 内核虚拟地址基址：`0xC0000000`

早期页表可以包含：

| VA           | PA           | 用途      |
| ------------ | ------------ | ------- |
| `0x00100000` | `0x00100000` | 恒等映射    |
| `0xC0100000` | `0x00100000` | 内核高地址映射 |

这两种映射指向相同的物理内存。真实的 `mk_early_pgtbl_32()` 就会准备低地址恒等映射与 `PAGE_OFFSET` 对应的内核映射。



## **4.2 将页表根物理地址写入 CR3**

真实的 `head_32.S` 中，可以找到以下关键指令：

```
movl $pa(initial_page_table), %eax
movl %eax, %cr3

movl $CR0_STATE, %eax
movl %eax, %cr0
```

第一部分，把初始页表根的物理地址交给 CR3。
第二部分，通过写入包含 PG 位的 CR0 状态开启分页。
源码随后使用远跳转等方式同步执行状态，并把栈指针调整到内核虚拟地址范围。

<mark style="background:#fff88f">至此，PC指针已经从物理地址空间，进入了内核虚拟地址空间</mark>
![[Pasted image 20261118110301.png|420]]



这里有个重要细节：

**早期页表不需要完整映射全部 DDR，只需要保证即将执行的代码、使用的栈和必要的数据能够访问。**

后续内核才会逐步扩展正式映射。

> <mark style="background:#fff88f">所以，现在PC指针仅仅只能依靠早期页表，访问特定的执行代码</mark>




## **4.3 然后进入 start_kernel()**

真实源码中的关键路径可以理解为：

```
startup_32
    ↓
mk_early_pgtbl_32()
    ↓
设置 CR3、开启分页
    ↓
转入高地址执行环境
    ↓
i386_start_kernel()
    ↓
start_kernel()
```

其中 `i386_start_kernel()` 位于：`arch/x86/kernel/head32.c`


它在完成早期架构准备后调用 `start_kernel()`。而 `start_kernel()` 位于：`init/main.c`

这是 Linux 通用内核初始化的重要入口。


> <mark style="background:#fff88f">这个时候，已经进入了内核虚拟空间，但是物理资源，DDR究竟有多大，如何访问所有的内核源码，都还是一个问题</mark>


# **五、第三阶段：Linux 如何识别并管理 DDR？（受限早期页表的内核虚拟空间）**

<mark style="background:#fff88f">CPU 已经进入内核虚拟地址执行环境。但此时，Linux 还没有把全部物理页面变成一个完整的 Buddy 资源池</mark>。

## **5.1 Linux 首先需要知道物理内存地图**

假设机器安装了 2 GiB DDR。

Linux 不能简单地认为：

```
0x00000000～0x7FFFFFFF
全部都是可用 RAM
```

因为其中可能存在：

- BIOS 保留区域；
- ACPI 数据；
- 内核镜像；
- initrd；
- 设备 MMIO；
- 其他不可分配区域。

在传统 x86 PC 上，固件通常通过 E820 等机制提供物理内存地图。（<mark style="background:#fff88f">这个E820，简单说，就是bootloader的硬件探测结果的软件接口</mark>）

**E820 返回的是一张描述物理地址范围的表，而不是为物理内存创建页表，也不是执行地址译码。**


##### E820如何工作
![[Pasted image 20261118111017.png|443]]

![[Pasted image 20261118111041.png|448]]

![[Pasted image 20261118111110.png|479]]

例如：

| 物理地址          | 类型              |
| ------------- | --------------- |
| 0～640 KiB     | RAM（部分可能被保留）    |
| 640 KiB～1 MiB | 固件/设备保留         |
| 1 MiB～2 GiB   | RAM（还需扣除其他保留范围） |

这是高度简化的示例，不代表某台真实机器的 E820 表。

因此，Linux 会先根据硬件提供的内存地图，确定哪些物理地址属于可管理 RAM。








## **5.2 memblock：Buddy 之前的早期资源管理器**

这是你之前提到的“先有鸡还是先有蛋”的另一部分答案。**前面我们已经通过E820来获得了硬件的物理地址的整体布局**

`memblock` 是 Linux 的<mark style="background:#fff88f">早期物理内存管理机制</mark>。它记录的不是每个 4 KB 页框的完整分配状态，而是较大粒度的物理内存范围。

![[Pasted image 20261118111252.png|485]]



例如，初始化正式内存管理之前，内核需要申请一块区域存放某种管理结构。
就可以使用类似：

```
phys_addr_t pa;
pa = memblock_phys_alloc(size, align);
```

**分配一段可用的物理内存**。**它不依赖 Buddy**。

Linux 官方文档明确将 `memblock` 定义为**常规内存分配器可用前**的<mark style="background:#fff88f">启动期内存管理机制</mark>。




## **5.3 为物理页建立 struct page**

接下来，Linux 要把物理 RAM 中的页框纳入管理。假设安装了 2 GiB RAM，页面大小 4 KB。

理论页框数量：
![[Pasted image 20261118111457.png|198]]

也就是约 52 万个页框。

Linux 需要为所管理的页框建立描述信息。

概念上：

```
PFN 0      → struct page[0]
PFN 1      → struct page[1]
PFN 2      → struct page[2]
...
PFN 524287 → struct page[524287]
```

实际还要考虑物理地址空洞、内存模型和页描述符的组织方式。

**这些`struct page`本身也是内核数据结构，需要真实的物理内存存储。**

但此时还不能假定 Buddy 已经可用，所以初始化阶段可以通过 memblock 等机制提供必要的管理内存。

例如，假设每个页描述符占用 64 Bytes：
![[Pasted image 20261118111601.png|163]]

这只是一个估算，实际 `struct page` 大小取决于架构和内核配置。




## **5.4 建立 Node 和 Zone （受限早期页表的内核虚拟空间+早期内存管理系统）**

有了可管理的物理页框信息，Linux 还需要按硬件位置和分配约束组织资源。

例如我们讨论的传统 32 位 x86：
![[Pasted image 20261118111819.png|584]]


这里：
- `struct page`：描述具体物理页框。
- `struct zone`：描述一类物理页管理区域。
- `pg_data_t`：描述 NUMA Node。
- `memblock`：负责启动期间的可用/保留物理内存范围管理。

它们形成了后续 Buddy Allocator 的基础。


---


# **六、第四阶段：Buddy Allocator 如何真正接管物理内存？**

现在 Linux 已经知道：

- 哪些物理地址属于 DDR；
- 哪些区域被保留；
- 哪些页框有对应的 `struct page`；
- 这些页框分别属于哪个 Node、Zone。

下一步，才是把**可以正常分配的空闲物理页面交给 Buddy Allocator**。

## **6.1 初始化每个 Zone 的 free_area**

例如：
```
struct zone {
    // 省略其他字段
    struct free_area free_area[NR_PAGE_ORDERS];
};
```

**Buddy 按不同 order 组织空闲页块。**
![[Pasted image 20261118111937.png|612]]


这里特别注意：

**不是所有 DDR 页都交给 Buddy。**

比如：

- 内核 `.text` 所在页；（<mark style="background:#d3f8b6">因为直接映射了，不需要交给buddy分配了</mark>）
- 正在使用的早期页表；（<mark style="background:#d3f8b6">当前还在用，也不准分配</mark>）
- 固件保留页；
- `struct page` 管理元数据使用的页面；（<mark style="background:#d3f8b6">资源节点占用，32MB的空间，也不需要交给buddy</mark>）

这些页面不能简单加入空闲链表，否则后续分配可能覆盖正在使用的内核数据。







## **6.2 从 memblock 切换到 Buddy**

> <mark style="background:#d3f8b6">这里开始，先把早期内存页资源节点管理系统，升级成正式的</mark>

Linux 初始化完基本的页管理结构后，**会把符合条件的空闲页面释放到 Buddy**。（<mark style="background:#d3f8b6">所以Buddy类似KVCacheManager，struct page类似KVCacheBlock</mark>）


在当前内核的 `mm/mm_init.c` 中，可以看到这样的初始化关系：
``` c
memblock_free_all();
mem_init();
kmem_cache_init(); //构建一个Buddy
```

这里是截取的关键调用，具体还涉及更早的 `free_area_init()` 等步骤。

`memblock_free_all()` 是将早期可释放的内存交给常规页分配体系的重要步骤，随后 SLUB 等对象分配器完成初始化。

注意，`memblock` 中的“保留”和 Buddy 中的“已分配”是不同阶段的管理方式，转换时需要正确保留仍在使用的页面。





---


# **七、第五阶段：SLUB、内核对象和页表分配机制逐步就绪**

到这里，Linux 才有了你熟悉的完整内存分配链路：
![[Pasted image 20261118112428.png|603]]
例如：

```
struct task_struct *task;
task = kmem_cache_alloc(task_struct_cachep, GFP_KERNEL);
```

这类**对象**可以利用 **SLUB 管理**的缓存进行分配。



而**页表页面**通常通过**专门的页表分配接口**获得：
```
pgd_alloc(...);
pte_alloc(...);
```

它们在底层也需要物理页面。




你现在就能理解为什么早期页表和运行期页表的创建机制不同：

|            | 启动早期页表      | 正常运行期页表               |
| ---------- | ----------- | --------------------- |
| 物理空间来源     | 静态预留、早期分配   | 常规页分配机制               |
| 是否依赖 Buddy | 不要求         | 通常依赖                  |
| 存储内容       | MMU 硬件页表项   | MMU 硬件页表项             |
| 存储位置       | DDR 中的物理内存  | DDR 中的物理内存            |
| 访问方式       | 启动阶段按特殊规则处理 | MMU 使用 PA，内核软件使用适当 VA |

**页表的硬件格式没有改变，改变的是 Linux 在不同启动阶段如何获得并管理这些页表页面。**



---


# **八、第六、七阶段：从内核进程管理进入用户空间**

<mark style="background:#fff88f">现在开始升级早期页表到内核页表</mark>，但是要注意，内核升级早期页表到内核页表，不是一口气直接升级好的，而是逐步升级的

**实际 Linux 会逐步补全内核映射，有些映射可以一直沿用，有些临时映射则会被撤销**。

这一部分就与你之前研究的 `task_struct → mm_struct → pgd` 完全联系起来了。


## 先梳理对象
![[Pasted image 20261118113202.png|581]]

- init_tast， 是vmlinux里面就存在的一个struct tast的静态实例对象

![[Pasted image 20261118113259.png|428]]

![[Pasted image 20261118113333.png|435]]

这意味着：
- PID 0 和 PID 1 拥有不同的 `task_struct`。
- **PID 0 最初就已经存在**。（静态的初始tast对象）
- <mark style="background:#fff88f">PID 1 是在内核已经拥有任务分配、调度和内存管理能力后创建的</mark>。
- PID 1 并非一诞生就在用户态运行，它会先执行 `kernel_init()` 这样的内核函数。

 > 所以在初始化的过程中，就已经启用了调度功能了
 
在当前 Linux `init/main.c`<mark style="background:#fff88f">(PID0</mark>)(静态任务实例) 中，`rest_init()` 使用 `kernel_clone()` 创建执行 `kernel_init` 的task_struct(<mark style="background:#fff88f">PID1</mark>)，再创建 `kthreadd`(<mark style="background:#fff88f">PID2</mark>)。

而 `kernel_init()` 最终尝试通过 `execve` 类机制执行 `/init`、`/sbin/init` 等用户程序。

这与你熟悉的 xv6 很类似：初始执行任务先把系统带起来，之后才创建第一个用户进程。不过两者的实现细节不同。

> PID0, 这个初始创建的tast_struct, 是一个只有内核空间，没有用户空间的任务，而后面创建出来的PID1，PID2则是需要依赖Buddy,调度子系统启动完成后才能创建的

![[Pasted image 20261118162328.png|193]]





## 完整的内核页表如何创建的

![[Pasted image 20261118113908.png|409]]


> 页表根，就是L1的页表页
> initial_page_table 就是早期页表
> swapper_pg_dir 就是正式的内核页表

在当前 32 位 x86 Linux 源码中，`initial_page_table` 和 `swapper_pg_dir` 都能在 `arch/x86/kernel/head_32.S` 中找到**静态预留**的定义

但是，**正式内核页表并不是在 Buddy 初始化完成后才从零创建的。**

### 启动时早期页表运行

![[Pasted image 20261118161257.png|379]]


### **逐步建立 swapper_pg_dir 所管理的正式映射**

![[Pasted image 20261118161342.png|334]]


**也就是在早期页表的基础上，访问这个正式内核页表，然后加入内核的直接映射**

![[Pasted image 20261118161520.png|389]]

![[Pasted image 20261118161534.png|500]]
所以此时，**CPU的CR3也开始切换到正式内核页表了**

注意，**正式内核页表也不是从此绝对不变**。**例如 `vmalloc()`、`ioremap()`、模块装载都会涉及后续动态映射**。（这部分就是顶部的128M）



> <mark style="background:#fff88f">实际内核启动，是复杂的交错逻辑，正式内核页表的切换，并不需要等待Buddy系统构建</mark>


![[Pasted image 20261118161914.png|510]]











## 完整流程
![[Pasted image 20261118162502.png|603]]

























---





# **九、最终：把内核镜像、早期页表、Buddy、用户页表全部放进 DDR**

这是你这次最想看到的完整关系。

## **系统运行后的 DDR 物理内存**

![[Pasted image 20261118162612.png|564]]

**早期页表、运行期页表、内核代码、用户数据、SLUB 对象，最终都是 DDR 中的物理内存内容。区别只在于它们何时被创建、由谁管理，以及如何被虚拟地址映射。**

# **十、建议你现在按这几个源码文件追踪**

| 源码                                                                                                                  | 重点内容                                                     |
| ------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| [head_32.S](https://github.com/torvalds/linux/blob/master/arch/x86/kernel/head_32.S?utm_source=chatgpt.com)         | `startup_32`、`initial_page_table`、CR3、开启分页               |
| [head32.c](https://github.com/torvalds/linux/blob/master/arch/x86/kernel/head32.c?utm_source=chatgpt.com)           | `mk_early_pgtbl_32()`、`__brk_base`、`i386_start_kernel()` |
| [vmlinux.lds.S](https://github.com/torvalds/linux/blob/master/arch/x86/kernel/vmlinux.lds.S?utm_source=chatgpt.com) | 内核镜像的链接地址、加载地址、各 Section 的布局                             |
| [init/main.c](https://github.com/torvalds/linux/blob/master/init/main.c?utm_source=chatgpt.com)                     | `start_kernel()`、`rest_init()`、`kernel_init()`           |
| [mm/memblock.c](https://github.com/torvalds/linux/blob/master/mm/memblock.c?utm_source=chatgpt.com)                 | 早期物理内存管理                                                 |
| [mm/page_alloc.c](https://github.com/torvalds/linux/blob/master/mm/page_alloc.c?utm_source=chatgpt.com)             | Buddy、Zone、物理页分配                                         |
| [mm/mm_init.c](https://github.com/torvalds/linux/blob/master/mm/mm_init.c?utm_source=chatgpt.com)                   | 物理内存核心初始化和分配器就绪                                          |

## **最后整理成一条完整的资源依赖链**

```
固件 / Bootloader
        │
        ▼
物理内存中已有 Linux 启动代码
        │
        ▼
使用静态预留空间构建早期页表
        │
        ▼
CR3 + MMU，进入内核虚拟地址环境
        │
        ▼
读取硬件内存地图
        │
        ▼
memblock 管理早期物理内存
        │
        ▼
建立 struct page / Node / Zone
        │
        ▼
Buddy Allocator 接管可分配物理页
        │
        ▼
SLUB / 页表分配 / vmalloc 等机制就绪
        │
        ▼
创建和管理普通进程地址空间
        │
        ▼
建立用户 VMA、页表和必要的映射
        │
        ▼
CPU 开始执行用户态程序
```

