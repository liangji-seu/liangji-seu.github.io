
# MoE架构计算过程
![[Pasted image 20261110194905.png|565]]


![[d5d781a9ccf6dadb034aaa0da9ad22bc 1.jpg]]


# EP，专家并行


![[Pasted image 20261110200012.png]]
简单来说，就是，EP并行，是通过每张卡完整持有专家的权重，不再对MLP进行TP的切分。

所以DP + EP，就是说，我们每个有dp_size个模型副本，但是每个layer的attention层部分，复制dp_size份，所有dp模型副本，共用一个Moe部分。


![[Pasted image 20261110200554.png|431]]

![[Pasted image 20261110200640.png]]
![[Pasted image 20261110200805.png]]
![[Pasted image 20261110200950.png]]

---



![[Pasted image 20261110201529.png]]****
<mark style="background:#fff88f">vllm里面的EP是让全体显卡负责</mark>
![[Pasted image 20261110201517.png]]

<mark style="background:#fff88f">在默认 `expert_placement_strategy="linear"` 且没有 EPLB 冗余专家的情况下，128 个专家会按连续编号分配到 8 个 EP rank 上，每个 rank 约持有 16 个专家。</mark>



# Fused Moe，融合kernel
这里指的是融合Moe算子，因为EP并行，所以每张GPU持有部分MLP专家，然后接收到的各个token，要来输入给对应的MLP专家进行计算。如果挨个输入N个token，就要有N次kernel launch。

但这里的 Fused 不是指把多个 Expert 的权重融合成一个大权重，而是指通过**算子融合**（Kernel Fusion），**减少 MoE 计算过程中的 Kernel Launch**、**临时 Tensor 和显存读写开销**。

你之前学过 Fused RMSNorm、Fused Attention，Fused MoE 的思想也是类似的。

![[Pasted image 20261110202246.png|464]]



![[Pasted image 20261110202334.png|517]]



![[Pasted image 20261110202458.png]]

















































































