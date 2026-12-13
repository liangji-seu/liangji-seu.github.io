# 简单总结

我们原来学习的经典的MHA，以及后来的GQA，但是目前很多主流的前沿模型，还有使用更加新的模型架构，比如MLA，KDA这些。

这些注意力机制的变化，主要是用来解决，在模型能力没有大幅度下降的前提下，优化推理性能，具体包括：
- **容量要求**
	- kvcache的显存占用，包括：<mark style="background:#d2cbff">维度</mark>+<mark style="background:#d2cbff">上下文长度</mark>两个
- **长序列计算要求**：
	- 算的快（少算一点）
- decode阶段的**显存带宽要求**：
	- 读的快（高并发要求）


所以
- GQA，MQA
	- 这几个主要是在kvcache的维度这个角度上做优化
- MLA（多头潜在注意力）
	- 设计了新的kvcache形式，减小了整体的kvcache的显存占用，本质上是一个<mark style="background:#fff88f">专注于kvcache的压缩和恢复的优化</mark>
	- ![[Pasted image 20261006160540.png|496]]
	- 这个还是比较巧妙的，一个是<mark style="background:#fff88f">潜在注意力的设计</mark>，一个是<mark style="background:#fff88f">rope和内容的解耦</mark>
- SWA（滑动窗口注意力）
	- 他是通过限制每个token的注意范围，来让长序列计算的快，本质就是一个token的计算复杂度下降
	- 因为这个是局部注意力，所以多层传播之后，长链路推理肯定能力会下降，所以一般会局部层和全局层混合，即<mark style="background:#fff88f">周期性的加入全局注意力层</mark>
	- **局部层高效处理邻近上下文，全局层周期性整合全局信息**
- DSA（deepseek稀疏注意力）
	- 和SWA一样，通过选择有效token来进行注意力计算，DeepSeek 稀疏注意力（DeepSeek Sparse Attention, DSA）是 DeepSeek-V3.2 系列中引入的长上下文注意力优化机制，后续也被 GLM-5 等模型采用
	- 希望**避免每个 token 都对完整上下文做 dense attention**，从而<mark style="background:#fff88f">降低长上下文下的计算成本</mark>。但两者的稀疏方式不同



所以，各种注意力，模型架构，是从不同角度来进行优化的，下面全部汇总一下


```txt
LLM Sequence Modeling
│
├══════════════════════════════════════
│  Attention
│
├── Softmax Attention
│   │
│   ├──【Head / KV 组织】
│   │   ├── MHA    (qkv头数一致)
│   │   ├── MQA    (kv头=1，所有q头共用一个kv头)
│   │   ├── GQA
│   │   └── MLA    (多头潜在注意力，压缩kvcache->ccache)
│   │
│   ├──【Attention 范围】
│   │   ├── Full Attention   (global的意思，表示能看到所有历史token)
│   │   ├── Causal Attention (这个表示因果注意力)
│   │   ├── Local Attention  (局部注意力，也是表示看到的范围)
│   │   │   └── SWA              (滑动窗口注意力)
│   │   │
│   │   └── Sparse Attention     (稀疏注意力)
│   │       ├── Block Sparse       (块稀疏)
│   │       ├── Static Sparse      (静态稀疏)
│   │       └── Dynamic Sparse
│   │           └── DSA            (动态稀疏注意力)
│   │
│   └──【调制】
│       ├── Gated Attention
│       ├── QK Norm
│       └── Attention Sink...
│
├── Linear / Recurrent Attention
│   │
│   ├── Kernel Linear Attention
│   │   ├── Linear Transformer
│   │   └── Performer
│   │
│   ├── Retention
│   │   └── RetNet
│   │
│   ├── Lightning Attention
│   │
│   ├── Gated Linear Attention
│   │   └── GLA
│   │
│   ├── Delta Rule
│   │   ├── DeltaNet
│   │   ├── Gated DeltaNet
│   │   └── KDA...
│   │
│   └── 共同特点
│       ├── 避免 N×N Attention Matrix
│       ├── O(N) / near-linear
│       └── inference 可 recurrent
│
├══════════════════════════════════════
│  Non-Attention Sequence Mixer
│
├── SSM
│   ├── S4
│   ├── Mamba
│   └── Mamba-2
│
└══════════════════════════════════════
   Hybrid Architecture

    ├── Full + SWA
    ├── Full + Sparse
    ├── Full + Linear
    ├── Full + DeltaNet
    └── Full Attention + Mamba/SSM
```



# 注意力架构
## softmax 注意力架构

### kvcache组织形式

#### MHA (baseline)
这个最基础的多头注意力，假设输入的prompt的token序列是<mark style="background:#fff88f">（batch_size, seq_len, d_model）</mark>

![[Pasted image 20261007124422.png|364]]


所以，MHA中，最重要的特点是：
- QKV是同维度，头数也相同，一个q头对应一个kv头
- token感知范围是full，casual

![[Pasted image 20261007124907.png|378]]
所以是最经典的，同时模型能力是最高的。但是随着模型上下文的增多，成本太高

**总体来看，MHA 在短到中等长度上下文中表达能力很强，但在长上下文和高并发推理场景下，KV Cache 成本较高。这也是后续 MQA、GQA、MLA 等注意力变体出现的直接原因**


#### GQA 
原本MHA是QKV头数相同，每个q头对应独立的kv头。

但是在GQA中，每一组q头，对应一个独立的kv头。

这样**能够节省kvcache的容量压力，但是计算量没有减少**

> 这样一来，KV Cache 中需要保存的 K/V head 数量就从 32 组减少到 8 组，KV Cache 体积约减少 75%。推理时，同一组内的多个 Query heads 会复用相同的 K 和 V。这样可以**显著减少 KV Cache 的显存占用**和**内存带宽压力**(因为读的东西少了，相同的kv头可以缓存复用，而且首次加载kv读取的东西也少了)，同时在合理分组比例下尽量保持接近 MHA 的模型效果

![[Pasted image 20261007125521.png|434]]




实际中，GQA就是一个兼顾了结构简单，但是能带来一定程度的优化（长上下文，少推理成本）的一个选择，即便MLA能带来更大的上下文和更少的推理成本，但是GQA能满足要求，一般工程上实现简单。


**因此，GQA 并不是过时方案，在实际模型设计中，它仍然是一个非常实用的默认选择。MLA 等结构更适合对长上下文、KV Cache 压缩和推理成本有更高要求的大模型，但也会带来更高的实现、训练和系统适配复杂度。**




#### MLA多头潜在注意力

前面MHA，MQA，GQA，都是在显存里面存kvcache，就是这个kvcache的占用太大。

所以MLA就是通过时间换空间，不存kvcache，而是仅存ccache，要用的时候，再上下投影恢复出来，存的时候压缩进去。

> 这个主要是DeepSeek-V2 中提出的注意力机制，核心目标是**进一步压缩推理阶段的 KV Cache**，从而降低长上下文和高并发推理中的<mark style="background:#fff88f">显存占用</mark>与<mark style="background:#fff88f">内存带宽压力</mark>


特点：
- 新的ccache存储形式，来存储kvcache的内容（注意，mla节省的是常驻的kvcache显存， 但是实际计算的时候因为要恢复，所以需要用完释放kv临时占用）
- rope和内容解耦
- **本质上是压缩版的MHA**，因为恢复出来是QKV头数相同，所以模型能力比GQA好


![[Pasted image 20261007132238.png]]
![[Pasted image 20261007132439.png|554]]
![[Pasted image 20261007132519.png]]


### 感知范围

如果说，上面的几种注意力，是针对kvcache来进行优化的，主要目标是减少显存占用，下面就是通过优化感知范围，来让序列算的更快，这样，也能提示注意力计算的性能。
#### SWA 滑动窗口注意力

SWA这种动态滑窗注意力，既然**只用到固定窗口长度的历史token**，那么超过这个窗口长度的token的kvcache是不是就可以直接丢弃了，或者说，**这一层的kvcache就默认是固定token数**，弄成一个队列了

这个就很简单了，实现也是，不再赘述![[Pasted image 20261007133834.png]]


> SWA 和 GQA 一般会一起使用



#### DSA (动态稀疏注意力)

前面SWA只是静态的固定一个历史范围，这里的DSA则是选择先快速打分，然后选择一个top-k的动态窗口。


![[Pasted image 20261007135248.png|382]]

![[Pasted image 20261007135310.png]]



这边稍稍有些复杂，可以看到DSA的主体结构和MLA很像，多了一个index的语义空间。

下面从张量维度的角度梳理一下这个index部分的流程。


简单说，这里的Index，有两个设计点：
- <mark style="background:#fff88f"> token之间</mark>
	- Q的潜在表示 + RoPE + 投影，得到Q轻量索引表示
	- KV的潜在表示 + RoPR + 投影， 得到K轻量索引表示
	- reshape，把头这个轴放到前面，每个头的通道，计算各自的相关性
- <mark style="background:#fff88f">头之间</mark>
	- hidden_state + 投影， 得到**Q轻量索引表示**的**每个头的权重**关系
	- 计算完各个头的通道内的相关性后，调整token的各个头的权重关系
	- **最终得到一个输入prompt的tokens的轻量化的，动态稀疏注意力索引**。


![[Pasted image 20261008212726.png]]



#### Gated Attention 门控注意力

这个结构就很简单了
![[Pasted image 20261008214016.png]]

简单说就是，hidden_state除了投影成QKV计算出attention输出，还投影成门控token，这样两者加起来，就可以实现，对prompt的token的一个处理：
- token之间：稀疏选择看哪些token，不看哪些token
- 头之间：调整不同头的权重。


**这里有一个attention sink的问题**：
这个是说，如果这个token和历史token的关联性不大，但是softmax必须强制分配100%的权重，因此会训练成权重全部集中在开头的token

然后gated attention的加入，相当于给模型增加了一个用来抑制这个token的通路，这样就能很轻松的做到输出一个和所有历史token关联都不大的token，而不是把权重全部放在BOS上
![[Pasted image 20261008215310.png]]


![[Pasted image 20261008215601.png]]




## 线性注意力架构
这些主要会被用在混合架构中，充当轻量级的多数层



主要有下面：

- DeltaNet
- KDA
- Lightning Attention
- Mamba-2


### Gated DeltaNet
这个简单说，就是输入一个token的向量，他不再计算和历史token的相关性，而是计算和一个状态变量S的相关性

具体计算流程，我们后面用到了再具体分析，逻辑不复杂

### KDA
KDA= kimi Delta Attention
所以这个也是轻量层。用更细粒度门控改进 Delta 类线性注意力，承担低成本长上下文建模。

KDA 可以看作对 Gated DeltaNet 的进一步细化。它重点细化的是 **状态衰减 / 遗忘门控**，而不是把所有门控都改成逐通道形式