
AWQ 的实现可以拆成 5 个步骤：统计激活值 → 搜索通道缩放因子 → 等价变换权重 → INT4 分组量化 → 推理时反量化计算。

我们就以你熟悉的 `Linear` 层为例，沿用之前约定的符号，逐步推导，再用具体数值验证。

AWQ 的全称是 Activation-aware Weight Quantization，发表于 MLSys 2024，主要用于 W4A16 等低比特 Weight-only 量化。

proceedings.mlsys.org

## 1. AWQ 到底想解决什么问题？

假设一个 Linear：

$$ Y_x=W_x^TX_x $$

其中：

- $X_x$：FP32 激活值。
    
- $W_x$：FP32 原始权重。
    
- $Y_x$：FP32 输出。
    

我们要把 $W_x$ 量化成 INT4，但保留 $X_x$ 的 FP16/BF16 精度。

先来看一个问题。

假设输入激活值：

$$ X_x=\begin{bmatrix}100.0\\1.0\end{bmatrix} $$

权重：

$$ W_x=\begin{bmatrix}0.2\\1.0\end{bmatrix} $$

FP32 计算结果：

$$ Y_x=100.0\times0.2+1.0\times1.0=21.0 $$

这里存在一个很明显的现象：

第一个权重虽然只有 `0.2`，但它对应的激活值是 `100.0`，因此它对最终输出的影响非常大。

如果第一个权重量化产生了误差，最终输出误差也会被 `100.0` 放大。

这就是 AWQ 的出发点：

权重的重要性，不应该只根据权重本身的大小判断，还应该考虑与它相乘的激活值。

## 2. 不使用 AWQ，直接 INT4 量化会发生什么？

先采用最简单的对称 INT4 量化。

为方便计算，使用整数范围 `[-7, 7]`，两个权重共享一个量化 Scale。

原始权重：

$$ W_x=[0.2,\ 1.0]^T $$

最大绝对值：

$$ \max|W_x|=1.0 $$

所以：

$$ W_s=\frac{1.0}{7}\approx0.142857 $$

按照量化公式：

$$ W_q=\operatorname{round}\left(\frac{W_x}{W_s}\right) $$

得到：

$$ \boxed{W_q=[1,7]^T\quad(\mathrm{INT4})} $$

再反量化：

$$ \hat W_x=W_qW_s $$

$$ \hat W_x\approx[0.142857,\ 1.0]^T $$

虽然第二个权重没有误差，但第一个权重从 `0.2` 变成了 `0.142857`。

现在用量化后的权重计算：

$$ \hat Y_x=100.0\times0.142857+1.0\times1.0 $$

$$ \boxed{\hat Y_x\approx15.285714} $$

而原始 FP32 结果是 `21.0`。

因此：

$$ |\hat Y_x-Y_x|\approx5.714286 $$

误差很大。

## 3. AWQ 如何改善这种情况？

AWQ 引入一个新的逐输入通道缩放向量 $S$。

注意：$S$ 是 AWQ 的缩放因子，不是 INT4 的量化 Scale $W_s$。

我们先人为选择：

$$ S=[4.0,\ 1.0]^T $$

然后对激活值和权重进行相反的缩放。

新的激活值：

$$ X_x'=\begin{bmatrix}100.0/4.0\\1.0/1.0\end{bmatrix} =\begin{bmatrix}25.0\\1.0\end{bmatrix} $$

新的权重：

$$ W_x'=\begin{bmatrix}0.2\times4.0\\1.0\times1.0\end{bmatrix} =\begin{bmatrix}0.8\\1.0\end{bmatrix} $$

重新计算：

$$ Y_x'=25.0\times0.8+1.0\times1.0=21.0 $$

发现没有？

激活值与权重虽然都变了，但 FP32 计算结果完全不变。

现在我们不量化原始权重 $W_x$，而是量化变换后的 $W_x'$。

新的 Scale：

$$ W_s'=\frac{1.0}{7}\approx0.142857 $$

新的 INT4 权重：

$$ W_q'=\operatorname{round}\left(\frac{W_x'}{W_s'}\right) =\begin{bmatrix}6\\7\end{bmatrix} $$

反量化：

$$ \hat W_x'=\begin{bmatrix}0.857143\\1.0\end{bmatrix} $$

计算：

$$ \hat Y_x'=25.0\times0.857143+1.0\times1.0 $$

$$ \boxed{\hat Y_x'\approx22.428571} $$

与 FP32 原始结果 `21.0` 相比，误差只有约 `1.428571`。

同一层 Linear：AWQ 前后的量化误差

普通 INT4 量化

**5.7143**

输出绝对误差

AWQ 缩放后 INT4

**1.4286**

输出绝对误差

普通量化

AWQ

教学示例：只调整了一个通道的缩放因子，输出绝对误差降低 75%。不代表实际 LLM 的平均提升幅度。

你应该已经发现了 AWQ 的关键：

原来重要的权重 `0.2`，因为太小，在 INT4 量化时损失较大。现在先将它放大为 `0.8`，再量化就能够保留更多有效信息。

而激活值相应除以 `4.0`，保证原始计算在量化之前不变。

这也是 AWQ 与普通 MinMax 量化最大的区别。

## 4. 实际 AWQ 如何找到缩放因子 S？

刚才我们人为设置了：

$$ S=[4.0,1.0]^T $$

但在真实 LLM 中，一个 Linear 层可能有 4096 个输入通道，不可能人工为每个通道设置缩放因子。

AWQ 使用**校准数据 + 网格搜索（Grid Search）**来自动寻找。

### 第一步：统计每个输入通道的激活大小

假设校准数据经过某个 Linear 层，得到：

$$ X_x\in\mathbb{R}^{N\times4096} $$

其中 $N$ 是收集的校准 token 数量。

对第 $j$ 个输入通道，计算：

$$ \boxed{ A_j=\frac{1}{N}\sum_{i=1}^{N}|X_{x,i,j}| } $$

这里的 $A_j$ 表示该通道激活值的平均绝对值，类型为 FP32。

假设得到：

$$ A=[100.0,\ 1.0,\ 5.0,\ 20.0] $$

AWQ 会认为激活较大的通道更值得关注，因为对应权重上的误差可能对输出产生更大影响。

### 第二步：根据激活统计生成缩放因子

AWQ 原论文采用的核心搜索形式是：

$$ \boxed{S_j=A_j^\alpha} $$

其中：

- $A_j$：第 j 个通道的平均激活绝对值。
    
- $\alpha$：控制缩放强度的超参数，通常在 `[0.0, 1.0]` 搜索。
    
- $S_j$：第 j 个通道的缩放因子。
    

例如：

|通道|$A_j$|$\alpha=0.0$|$\alpha=0.5$|$\alpha=1.0$|
|---|---|---|---|---|
|1|100.0|1.0|10.0|100.0|
|2|1.0|1.0|1.0|1.0|
|3|5.0|1.0|2.236|5.0|
|4|20.0|1.0|4.472|20.0|

你可以看到：

- $\alpha=0.0$：不进行通道差异化缩放。
    
- $\alpha=0.5$：适度保护高激活通道。
    
- $\alpha=1.0$：缩放更激进。
    

真实实现通常还会归一化 $S$，提高数值稳定性。

### 第三步：搜索最合适的 α

AWQ 会遍历不同的 $\alpha$，每次都：

1. 根据当前 $\alpha$ 生成缩放因子 $S$。
    
2. 对 $W_x$ 进行缩放，得到 $W_x'$。
    
3. 模拟将 $W_x'$ 量化成 INT4，然后反量化。
    
4. 使用校准激活值计算输出。
    
5. 与原始 FP32 输出比较误差。
    

目标函数可以写成：

$$ \boxed{ \alpha^*=\arg\min_\alpha \left\|Y_x-\hat Y_x'(\alpha)\right\|_2^2 } $$

例如，搜索结果可能是：

|α|输出 MSE（示意值）|
|---|---|
|0.0|0.120|
|0.25|0.075|
|0.5|0.031|
|0.75|0.048|
|1.0|0.096|

那么选择：

$$ \alpha^*=0.5 $$

这里的误差只是说明搜索方法的示例数据。

为什么不是 $\alpha$ 越大越好？

因为过度放大重要权重，可能导致同一个量化组内其他权重的精度下降。

因此 AWQ 要寻找整体输出误差较小的缩放方案，而不是无限放大重要权重。

proceedings.mlsys.org+1

## 5. 确定 S 后，如何进行真正的 INT4 量化？

假设已经找到最优缩放向量：

$$ S^*=[S_1,S_2,\ldots,S_{4096}] $$

对权重进行变换：

$$ W_x'=\operatorname{diag}(S^*)W_x $$

然后对 $W_x'$ 执行你之前学过的常规线性量化：

$$ \boxed{ W_q=\operatorname{round}\left( \frac{W_x'}{W_s'}\right)+W_{zero}' } $$

再执行 Clamp，映射到 INT4 的量化范围。

这里存在两种完全不同的缩放因子：

|变量|类型|作用|
|---|---|---|
|$S^*$|FP32 向量|AWQ 搜索得到的逐输入通道缩放因子|
|$W_s'$|FP32|经过 AWQ 变换后，权重的 INT4 量化 Scale|
|$W_{zero}'$|整数|INT4 权重量化的 Zero Point|
|$W_q$|INT4|最终保存的量化权重|

真实 AWQ 通常采用分组量化，例如 `group_size = 128`。

也就是每个输出通道对应的权重，沿输入维度每 128 个共享一组量化参数。

此外，AWQ 还可以通过权重截断（Clipping）搜索进一步降低误差。

GitHub

## 6. 推理时还需要执行这些缩放吗？

这是 AWQ 工程实现中很重要的一点。

AWQ 不会每次推理都重新统计激活，也不需要重新搜索 $\alpha$。

这些都是离线完成的。

对于：

$$ Y_x=W_x^TX_x $$

等价变换：

$$ Y_x=(W_x')^TX_x' $$

其中：

$$ W_x'=\operatorname{diag}(S)W_x $$

$$ X_x'=\operatorname{diag}(S)^{-1}X_x $$

权重缩放可以提前完成。

而输入激活除以 $S$ 的操作，在合适的网络结构中，还可以融合到前面的 LayerNorm 或 RMSNorm。

例如：

$$ X_x=\operatorname{RMSNorm}(H;\gamma) $$

那么：

$$ \frac{X_x}{S} =\operatorname{RMSNorm}(H;\gamma/S) $$

因此可以直接修改 RMSNorm 的权重：

$$ \boxed{\gamma'=\gamma/S} $$

这样推理时就不需要额外执行一次 `X / S`。

官方 AWQ 实现的 `scale_ln_fcs` 就采用了这种思路。

GitHub

最终执行的是：

校准后的模型输入

FP16 / BF16

已融合缩放参数的 RMSNorm

输出 FP16 / BF16 激活

W4A16 GEMM Kernel

读取打包 INT4 权重及其 Scale / Zero Point

融合反量化与浮点矩阵乘法

输出 FP16 / BF16

这和你之前学习的 W8A8 Kernel 不一样。

AWQ 典型的 W4A16 Kernel 通常是：

$$ \boxed{ \mathrm{FP16}\times \operatorname{Dequant}(\mathrm{INT4}) \rightarrow\mathrm{FP16} } $$

中间通常使用浮点累加，而不是此前 W8A8 的 INT32 累加 + INT8 重量化路线。

## 7. 用 PyTorch 实现一个简化的 AWQ 搜索

下面这个例子包含实际的逐通道缩放搜索和分组 INT4 模拟量化。

为了代码更容易理解，采用 `W_x` 形状 `(input_size, output_size)`，因此执行 `X_x @ W_x`。PyTorch `nn.Linear` 内部实际存储的权重方向与此相反。

```

import torch

# 模拟对称 INT4 分组量化，再反量化为 FP32
def fake_int4(W_x, group_size=2):
    K, N = W_x.shape
    assert K % group_size == 0

    # [groups, group_size, output_size]
    w = W_x.reshape(K // group_size, group_size, N)

    # 每组、每输出通道一个量化 Scale
    W_s = w.abs().amax(dim=1, keepdim=True)
    W_s = W_s.clamp_min(1.0e-8) / 7.0

    W_q = (w / W_s).round().clamp(-7, 7)

    # Fake Quantization：反量化后评估误差
    W_hat = W_q * W_s
    return W_hat.reshape(K, N)


@torch.no_grad()
def search_awq(X_calib, W_x, group_size=2):
    # 原始 FP32 输出
    Y_ref = X_calib @ W_x

    # 每个输入通道的平均激活绝对值
    A = X_calib.abs().mean(dim=0).clamp_min(1.0e-5)

    best_error = float("inf")
    best_alpha = None
    best_S = None

    # 搜索 alpha = 0.0, 0.05, ..., 1.0
    for i in range(21):
        alpha = i / 20.0

        # AWQ 缩放因子
        S = A.pow(alpha)

        # 归一化，改善数值稳定性
        S = S / (S.max() * S.min()).sqrt()

        # 等价变换
        W_scaled = W_x * S[:, None]
        X_scaled = X_calib / S

        # 模拟 INT4 权重量化
        W_hat = fake_int4(W_scaled, group_size)

        # 量化重建输出
        Y_hat = X_scaled @ W_hat

        # 选择最小输出 MSE
        error = (Y_ref - Y_hat).square().mean().item()

        if error < best_error:
            best_error = error
            best_alpha = alpha
            best_S = S.clone()

    return best_alpha, best_S, best_error


# 简单测试数据：3 条校准激活
X_calib = torch.tensor([
    [100.0, 1.0],
    [80.0, 2.0],
    [120.0, 1.5],
])

W_x = torch.tensor([
    [0.2],
    [1.0],
])

alpha, S, mse = search_awq(X_calib, W_x)

print("Best alpha:", alpha)
print("Best S:", S)
print("Output MSE:", mse)
```

这份代码只模拟量化误差，没有真正将权重压缩存储成 4-bit，也没有实现推理 Kernel。

实际实现还需要把 INT4 权重打包存储，并在 CUDA Kernel 中融合反量化和 GEMM。

官方实现可以重点看这两个文件：

- [auto_scale.py：AWQ 缩放因子搜索与应用](https://github.com/mit-han-lab/llm-awq/blob/main/awq/quantize/auto_scale.py?utm_source=chatgpt.com)
    
- [pre_quant.py：离线量化准备流程](https://github.com/mit-han-lab/llm-awq/blob/main/awq/quantize/pre_quant.py?utm_source=chatgpt.com)
    

## 8. 最后总结 AWQ 的整体逻辑

|阶段|执行的工作|输出|
|---|---|---|
|1. 校准|统计每个输入通道的激活大小|$A_j$|
|2. 搜索|遍历 α，模拟 INT4 量化，比较输出误差|最优 $S$|
|3. 等价变换|对激活和权重进行相反缩放|$W_x'$ 及模型参数调整|
|4. 权重量化|对变换后的权重做 INT4 分组量化|$W_q,W_s',W_{zero}'$|
|5. 推理|INT4 权重融合反量化，执行 W4A16 GEMM|FP16/BF16 输出|

你可以将之前学过的算法放在一起比较：

- MinMax、KL：主要研究量化范围如何选择。
    
- SmoothQuant：主要解决 W8A8 中激活值难量化的问题。
    
- AWQ：利用激活统计保护重要权重通道，降低低比特权重量化造成的输出误差。
    

对于你的推理框架项目，重点应理解 AWQ 为什么要缩放权重、如何搜索 S，以及最终的 INT4 权重如何被 W4A16 Kernel 消费。

这三部分分别对应量化算法、离线量化过程和实际推理算子。