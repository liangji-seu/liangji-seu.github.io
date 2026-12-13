



1. **关于kvcache管理， 架构设计**
![[Pasted image 20261012211042.png]]








2. **block_pool维护的两个索引表的设计**
![[Pasted image 20261012210918.png|444]]


- req层面
	- list[hash]
- block_pool账本
	- kvcacheblock 抽象节点，**表示一个group 下**的，**一个tensor里**面的一个block节点
	- 维护两个表：
		- dict( hash_group_id ->list[id(tensor), block] ) 
			- 考虑到并发，未来得及建立cache
			- 增加的时候，需要每个group的hash都要考虑
		- id(tensor) -> set(hash_group_id)
			- 一个block id的索引，对应所有group内的hash键的集合


2. **prefix cache的匹配时机**

我们做prefix cache的匹配，仅仅只需要知道prompt的完整的hash内容链即可，所以首次调度这个req就可以知道他匹配了多少prefix的block了，所以即便是在chunked prefill阶段，也不会发生二次prefix cache

Prefix Cache 通常会在 Request 首次调度时，尝试匹配整个已经可用的 Prompt，而不是只匹配本轮 Chunked Prefill 的 Token



3. **kv_cache_manager的设计架构**
![[Pasted image 20261013164706.png]]

**中层**提供req模块的表示，block_pool来维护一个block节点资源库+block~hash的索引表，以及worker模块里面的block的显存规格：
- req:
	- 内容hash表示
- block_pool:
	- 逻辑block资源节点库
	- 资源节点双端队列容器
	- hash - block节点 的索引表
	- block节点id - hash 的索引表
- kvcachespec
	- block在显存中的规格配置

**上层**则是开始构建kvcachemanager， 维护两张表：
- 每个req里面持有哪些逻辑block资源节点
- 每个req的缓存计数


4. TP_group
![[Pasted image 20261019110012.png|521]]



![[Pasted image 20261019205713.png|471]]


---

- 配置定义层
	- v1/request.py
	- v1/core/sched/output.py
	- v1/kv_cache_interface.py  **gpu侧的block定义**，规划显存，没有真正占用
	- v1/core/kv_cache_utils.py **cpu侧block节点定义** + 双向空闲列表
	- config.py
- 容器层
	- v1/core/block_pool.py
- 方法库层
	- tokenizer.py
	- distributed/utils.py
	- distributed/parallel_state.py
	-  attention/triton_flash_attention.py
	-  attention/metadata.py
	- model_executor/model_loader.py
- 组件层
	- v1/core/single_type_kv_cache_manager.py
	- v1/core/kv_cache_coordinator.py
	- v1/core/kv_cache_manager.py
	- v1/core/sched/scheduler.py
	- model_executor/models/qwen2.py



第一组：基础结构——已敲，先校正

01 **config.py**

02 **tokenizer.py**

03 **v1/core/kv_cache_utils.py**

04 **v1/request.py**

05 **v1/kv_cache_interface.py**

06 **v1/core/block_pool.py**

第二组：缓存管理与调度——已敲，重点校正接口

07 **v1/core/single_type_kv_cache_manager.py**

08 **v1/core/kv_cache_coordinator.py**

09 **v1/core/kv_cache_manager.py**

10 **v1/core/sched/output.py**

11 **v1/core/sched/scheduler.py**

第三组：通信——已敲，修复广播文件

12 **distributed/utils.py**

13 **distributed/parallel_state.py**

14 distributed/device_communicators/shm_broadcast.py

第四组：Attention 与模型——前两项校正，Qwen2 补齐

15 **attention/metadata.py**

16 **attention/triton_flash_attention.py**

17 **model_executor/models/qwen2.py**

第五组：从这里继续新增

18 **model_executor/model_loader.py**

19 worker/cpu_gpu_buffer.py

20 **worker/block_table.py**

21 worker/gpu_input_batch.py

22 **compilation/cuda_graph.py**

23 worker/pp_utils.py

24 worker/gpu_model_runner.py

25 worker/worker_base.py

26 worker/gpu_worker.py

第六组：执行器与引擎后端

27 executor/multiproc_executor.py

28 engine/protocol.py

29 engine/core.py

第七组：引擎前端

30 engine/core_client.py

31 engine/async_llm.py

第八组：HTTP 服务与入口

32 entrypoints/server_utils.py

33 routes/health.py

34 routes/chat.py

35 entrypoints/launcher.py

36 entrypoints/api_server.py

37 cli.py



---
![[Pasted image 20261101191857.png]]

![[Pasted image 20261101151319.png]]



![[Pasted image 20261101160740.png]]![[8a36e6fce19f0635e5367e97c58fd196.jpg]]


![[b44b2e3b31e3feee22cc188ee01c96dd 1.jpg]]

![[Pasted image 20261101164027.png]]



### block_pool的两个表，举例
假设现在有 3 个 KV Cache Group，每个 Group 包含 5 个 Layer。我们用一个具体例子展示这两个容器的内容。

首先纠正一个关键点：`cached_block_hashes_by_block` 并不是完整的反向表。它只记录一个 `KVCacheBlock` 对应的额外 Hash。主 Hash 存在 `KVCacheBlock.block_hash` 里面。

## 1. 假设有如下结构

模型总共有 15 层：

```
Group 0: Layer 0 ~ 4
Group 1: Layer 5 ~ 9
Group 2: Layer 10 ~ 14
```

假设 `block_size = 16`，现在 Request A 输入了 32 个 Token，产生两个完整的逻辑 Block。

- `H16`：前 16 个 Token 的累计前缀 Hash。
    
- `H32`：前 32 个 Token 的累计前缀 Hash。
    

三个 Group 分别分配了两个 `KVCacheBlock`：

|Group|第一个逻辑 Block|第二个逻辑 Block|
|---|---|---|
|Group 0|block_id=1|block_id=2|
|Group 1|block_id=3|block_id=4|
|Group 2|block_id=5|block_id=6|

每个 `KVCacheBlock` 对应本 Group 内 5 层的物理 KV 存储。

## 2. 第一个表：cached_block_hash_to_block

这个表真正负责通过 Prefix Hash 查找缓存资源。

为了便于理解，用 `(Hash, GroupId)` 表示键（实际源码使用打包后的 bytes）。

```
self.cached_block_hash_to_block._cache = {    # Group 0    (H16, 0): KVCacheBlock(block_id=1),    (H32, 0): KVCacheBlock(block_id=2),    # Group 1    (H16, 1): KVCacheBlock(block_id=3),    (H32, 1): KVCacheBlock(block_id=4),    # Group 2    (H16, 2): KVCacheBlock(block_id=5),    (H32, 2): KVCacheBlock(block_id=6),}
```

这里是没有重复缓存副本时的实际简化结构。若同一个 Hash 对应多个 Block，内部还可以保存 `dict[block_id, KVCacheBlock]`。

vLLM+1

相应的每个资源节点：

```
block_1.block_hash = (H16, 0)block_2.block_hash = (H32, 0)block_3.block_hash = (H16, 1)block_4.block_hash = (H32, 1)block_5.block_hash = (H16, 2)block_6.block_hash = (H32, 2)
```

假如后来 Request B 也输入相同的前 32 个 Token：

```
get_cached_block(H16, [0, 1, 2])
```

返回：

```
[    KVCacheBlock(block_id=1),    KVCacheBlock(block_id=3),    KVCacheBlock(block_id=5),]
```

也就是三个 Group 的第一块前缀缓存。

vLLM

## 3. 第二个表：cached_block_hashes_by_block

在你前面说的“不考虑更细粒度”的情况下，这张表是空的。

```
self.cached_block_hashes_by_block = {}
```

原因是当前每个 `KVCacheBlock` 只有一个主 Hash，直接存储在 `block.block_hash` 中，不需要额外登记。

什么时候这个表才有内容？

例如启用更细粒度前缀索引，一个 Group 0 的 `KVCacheBlock(block_id=7)` 被登记了三个 Hash：

```
block_7.block_hash = (H16, 0)   # 主 Hashself.cached_block_hashes_by_block = {    7: {        (H32, 0),        (H48, 0),    }}
```

同时，正向表里面存在：

```
(H16, 0) -> block_7(H32, 0) -> block_7(H48, 0) -> block_7
```

这里反向表保存的是额外的两个 Hash，且它们都属于 Group 0，而不是分别属于三个不同 Group。

vLLM

## 4. 最终总结

|容器 / 属性|Key|Value|用途|
|---|---|---|---|
|`cached_block_hash_to_block`|Hash + GroupId|KVCacheBlock（或同 Hash 的多个 Block）|Prefix Cache 正向查找|
|`KVCacheBlock.block_hash`|—|主 Hash + GroupId|记录节点主缓存身份|
|`cached_block_hashes_by_block`|block_id|额外 Hash 集合|驱逐时清理额外缓存索引|

所以你代码里的注释建议改成：

```
# (hash, group_id) -> KVCacheBlock# 正向索引：通过前缀 Hash 查找缓存 Blockself.cached_block_hash_to_block = BlockHashToBlockMap()# block_id -> set(额外的 HashWithGroupId)# 仅记录主 block_hash 之外的额外 Hash# 普通完整 Block 缓存场景下可以为空# 用于驱逐时清理该 Block 的所有额外索引self.cached_block_hashes_by_block = {}
```

最重要的理解：第一个表才是 Prefix Cache 的主要索引库；第二个表是为了维护多 Hash 指向同一个 Block 时的清理关系，并不是三个 Group 之间的关联表。


```text

             ModelRunner
                  │
                  ▼
         CUDAGraphDispatcher
                  │
         判断当前 Batch Spec
                  │
          ┌───────┴────────┐
          ▼                ▼
      Eager模式        CUDA Graph模式
          │                │
          │        CUDAGraphWrapper
          │                │
          │          ┌─────┴─────┐
          │          ▼           ▼
          │       未捕获       已捕获
          │          │           │
          │       Capture      Replay
          │          │           │
          └──────────┴───────────┘
                     │
                     ▼
                  Output
```































