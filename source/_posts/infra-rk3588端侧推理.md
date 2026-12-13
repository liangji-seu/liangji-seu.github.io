---
title: infra RK3588 端侧推理
date: 2026-10-06
categories: [学习笔记, AI Infra, 端侧部署]
tags: [RK3588, Qwen2.5, llama.cpp, GGUF, KV Cache]
excerpt: "在 LubanCat-5 V2 上部署 Qwen2.5-0.5B-Instruct，记录环境、模型转换、CPU 推理与性能测试。"
---

## 目标与当前进度

已在开发板本机跑通 Qwen2.5-0.5B-Instruct 的 CPU 推理，完成 BF16→F16 GGUF 转换、Q8/Q4 量化、同条件性能比较和正确聊天模板下的简单问答。F16 与 Q4 对“2+3”都输出 `5`，并正常退出。本项目当前完成 CPU 基线与量化实验，NPU 路线留作后续独立阶段。

## 环境与网络

| 项目 | 已验证信息 |
|---|---|
| 开发板 | Embedfire LubanCat-5 V2，RK3588 |
| CPU | 4 核 Cortex-A76 + 4 核 Cortex-A55，aarch64 |
| 内存与存储 | 8GB RAM + 标称 64GB eMMC；系统识别 7.73 GiB RAM，eMMC 58.25 GiB |
| 系统 | Debian 12 bookworm，内核 6.1.99-rk3588 |
| 板端网络 | eth0 192.168.64.10/24；eth1 192.168.64.11/24，eth1 尚未接线 |
| Windows 网络 | 有线 192.168.64.12/24；Wi-Fi 负责访问服务器 |
| SSH | liangji@192.168.64.10，密码和专用密钥认证已分别测试成功，可 sudo |
| 模型服务器 | liangji@10.192.26.253，用户指定 conda 环境 vllm_study |

两端静态 IP 已持久保存。Windows 与板端 eth0 双向 ping 均为 0% 丢包，延迟小于 1 ms。板子没有互联网默认路由，部署材料通过 Windows 中转，不改变当前网络配置。

```bash
# Windows 终端登录开发板
ssh liangji@192.168.64.10

# 已执行的板端检查命令
cat /etc/os-release
uname -r
free -b
lsblk -b -o NAME,SIZE,TYPE,MOUNTPOINTS,MODEL
ip -br -4 addr
ip -4 route
```

板上已有 cmake 3.25.1、gcc、g++、git、Python 3.11.2，根分区约剩余 51 GiB。NPU 驱动 rknpu 0.9.8 已加载，本轮 CPU 测试不使用 NPU。

## 原始模型检查

服务器目录：`/home/liangji/huggingface/Qwen2.5-0.5B-Instruct`。

已检查 config.json、tokenizer 文件与 safetensors 文件头：

- model.safetensors 为 988097824 字节，实际权重类型是 **BF16**，没有做 INT8 或 INT4 量化。
- 模型结构是 Qwen2ForCausalLM，24 层、hidden_size 896、14 个 attention heads、2 个 KV heads。
- tokenizer.json、tokenizer_config.json、vocab.json、merges.txt 和 generation_config.json 存在。
- 服务器默认 Python 未发现 torch 等转换依赖；实际转换已使用用户指定的 vllm_study 环境完成。

只读取 safetensors 文件头便可核实 dtype，无需把完整权重加载进内存：

```python
import json
import struct

with open("model.safetensors", "rb") as f:
    header_length = struct.unpack("<Q", f.read(8))[0]
    header = json.loads(f.read(header_length))
print(sorted({v["dtype"] for k, v in header.items() if k != "__metadata__"}))
# ['BF16']
```

## 首轮方案

采用官方 llama.cpp，固定版本并记录 commit。将原始 BF16 模型转换成 F16 GGUF，保留原始文件，随后在板端编译 CPU 版本。先使用 4 线程、1024 上下文、最多 128 个输出 token。

BF16 转 F16 是浮点表示转换，会发生舍入；它不属于 INT8 或 INT4 整数量化。GGUF 中还可能包含少量 F32 辅助张量，以实际转换日志为准。

模型转换由服务器承担，推理必须在开发板本机完成。操作记录保留版本、命令、模型哈希、回答、prefill/decode 速度与内存；不记录密码或私钥。

## 操作记录

### 1 固定 llama.cpp 版本

选用官方 llama.cpp `v0.6.0`，commit：`d81235049384534c167caea52b85a694f6103d14`。后续转换、板端编译和源码学习对照这一版本。

### 2 在服务器转换 GGUF

实际使用的 Python：`/home/liangji/miniconda3/envs/vllm_study/bin/python`。转换工具传到服务器 `/home/liangji/llama-convert-v060`，原始权重目录保持原样。

记录的环境版本：Python 3.10.20、torch 2.11.0+cu130、transformers 5.8.0、safetensors 0.7.0。转换在服务器完成，板端推理不依赖这套 CUDA 环境。

```bash
cd /home/liangji/llama-convert-v060
/home/liangji/miniconda3/envs/vllm_study/bin/python convert_hf_to_gguf.py \
  /home/liangji/huggingface/Qwen2.5-0.5B-Instruct \
  --outfile /home/liangji/Qwen2.5-0.5B-Instruct-f16.gguf \
  --outtype f16
```

结果：退出码 0；转换日志显示 290 个张量，总权重数据约 988.2 MB，并确认成功导出。完整本地日志文件为 `convert-source.log`，最终项目记录会收录精简日志和文件哈希。

### 3 经 Windows 中转模型

板子不能直接访问服务器网段，因此使用 Windows 同时连接服务器与开发板。中转程序从服务器 SSH 流式读取文件，逐块写入板端 SFTP，并计算 SHA256；原始 Hugging Face 文件和转换后的 GGUF 共约 2GB。

板端目标目录为 `/home/liangji/edge-llm-study/models`。原始模型目录与 GGUF 已完成传输，重新计算服务器与板端的 SHA256，两份主要文件逐一相同：

```text
model.safetensors
fdf756fa7fcbe7404d5c60e26bff1a0c8b8aa1f72ced49e7dd0210fe288fb7fe

Qwen2.5-0.5B-Instruct-f16.gguf
9afbb73f271d4490222101ca772cd7d0f988a6b68f1e910f37fdda4db6e572e8
```

检查命令：`sha256sum 文件路径`。哈希比较记录保留在项目证据中。

### 4 在板端编译 CPU 版本

源码目录：`/home/liangji/edge-llm-study/llama.cpp-v0.6.0`。源码归档从 Windows 传入，解包后在板子本机编译。实际执行：

```bash
cd /home/liangji/edge-llm-study/llama.cpp-v0.6.0
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release \
  -DGGML_NATIVE=ON -DGGML_OPENMP=OFF -DGGML_RPC=OFF \
  -DGGML_VULKAN=OFF -DGGML_CUDA=OFF -DGGML_METAL=OFF \
  -DLLAMA_BUILD_SERVER=OFF -DLLAMA_BUILD_TESTS=OFF \
  -DLLAMA_BUILD_EXAMPLES=ON
cmake --build build --config Release -j4
```

上面是首轮配置，benchmark 与量化工具生成，但 CLI 未成功生成。核实固定版本的 `tools/cli/CMakeLists.txt` 后发现，`llama-cli-impl` 依赖 `llama-server-impl`，因此不能关闭 server 库构建。

修复方式：保持已有 build 目录，增量修改配置：

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release \
  -DGGML_NATIVE=ON -DGGML_OPENMP=OFF -DGGML_RPC=OFF \
  -DGGML_VULKAN=OFF -DGGML_CUDA=OFF -DGGML_METAL=OFF \
  -DLLAMA_BUILD_SERVER=ON -DLLAMA_BUILD_APP=OFF \
  -DLLAMA_BUILD_TESTS=OFF -DLLAMA_BUILD_EXAMPLES=ON
cmake --build build --config Release -j4
```

开启 server 构建用于满足 CLI 的代码依赖，本轮先执行 CLI 和 benchmark，不启动常驻 HTTP 服务。使用 Release 优化和板端原生 CPU 特性，并行编译上限为 4。日志写入 `/home/liangji/edge-llm-study/llama-build.log`。修复后日志确认 `[100%] Built target llama-cli`，CLI 文件位于 `build/bin/llama-cli`，同时生成了 `llama-bench` 与 `llama-quantize`。

板端系统时钟还停留在 2025 年，源码时间戳较新，make 会出现时钟偏差警告。本次操作日期统一按 Windows 的 2026-10-06 记录，不把板端日志日期当真实测试日期。

### 5 首次 F16 CPU 推理

已在板端运行 `build/bin/llama-cli`，4 个线程、4 个 prefill 线程、1024 上下文，最多生成 128 个 token，temperature 0、seed 42。

```bash
BIN=/home/liangji/edge-llm-study/llama.cpp-v0.6.0/build/bin/llama-cli
MODEL=/home/liangji/edge-llm-study/models/Qwen2.5-0.5B-Instruct-f16.gguf
"$BIN" -m "$MODEL" -t 4 -tb 4 -c 1024 -n 128 \
  --temp 0 --seed 42 --no-display-prompt --simple-io -p "$PROMPT"
```

首轮 PROMPT 是手工 ChatML，要求中文解释 RK3588。程序生成了中文文本并正常退出，说明权重、CPU 后端与生成链路已经跑通。

| 首轮指标 | 实测值 |
|---|---:|
| 输入处理速度 | 119.2 token/s |
| 生成速度 | 22.6 token/s |
| 采样得到的峰值 RSS | 1051876 KiB，约 1.003 GiB |
| 包含启动的总耗时 | 9.062 s |
| 退出码 | 0 |

限制：回答把 RK3588 的 CPU 架构写成 Cortex-A72，事实错误；实测硬件是 A76+A55。模型也没有遵守“两点说明”，输出在 128 token 上限处截断。跑通推理不代表答案准确，不引用这段生成作为硬件资料。

首轮手写 ChatML 与 CLI 默认 conversation 模式存在重复套模板的风险。后续采用普通中文 `-p` 配合 `--single-turn`，由运行程序应用模型自带模板；或者手工模板配合 `--no-conversation`，两种方式选其一。

内存通过每秒读取进程 `/proc/PID/status` 中的 VmHWM 采样，总耗时也包含采样等待粒度，属于初步测量。日志中的 `b0-unknown` 来自源码归档不含 `.git`；代码版本依据归档来源与 commit 记录，而不是这段运行时标签。

### 6 首次 llama-bench 检查

```bash
/home/liangji/edge-llm-study/llama.cpp-v0.6.0/build/bin/llama-bench \
  -m /home/liangji/edge-llm-study/models/Qwen2.5-0.5B-Instruct-f16.gguf \
  -t 4 -p 32 -n 64 -r 1 -ngl 0 -o md --offline
```

| 首轮 benchmark | 结果 |
|---|---:|
| 后端 | CPU，GPU layers 0 |
| 模型参数量 | 494.03 M |
| 工具报告的权重数据体积 | 942.43 MiB |
| pp32 输入处理 | 131.57 token/s |
| tg64 生成 | 23.98 token/s |
| 采样峰值 RSS | 1031336 KiB，约 0.984 GiB |
| 总耗时 | 5.030 s |
| 退出码 | 0 |

注意：工具显示 `qwen2 1B F16` 是其内部型号分类标签；实际参数量是 494.03 M，与已校验的 Qwen2.5-0.5B 权重一致。首轮只重复一次，表中的 `±0.00` 不代表性能没有波动。后续量化比较将统一使用 3 次重复。

### 7 板端量化与同条件比较

使用已经构建好的 `llama-quantize`，从 F16 GGUF 分别生成 Q8_0 和 Q4_K_M，原始文件不覆盖：

```bash
cd /home/liangji/edge-llm-study
mkdir -p quantization
./llama.cpp-v0.6.0/build/bin/llama-quantize \
  models/Qwen2.5-0.5B-Instruct-f16.gguf \
  quantization/Qwen2.5-0.5B-Instruct-Q8_0.gguf Q8_0
./llama.cpp-v0.6.0/build/bin/llama-quantize \
  models/Qwen2.5-0.5B-Instruct-f16.gguf \
  quantization/Qwen2.5-0.5B-Instruct-Q4_K_M.gguf Q4_K_M
```

两次退出码均为 0。含每秒采样等待的总耗时分别约 3.034 s 与 5.073 s。Q4_K_M 是混合张量量化方案，文件大小包含元数据、量化块信息与部分较高精度张量，不能简单按“参数量 × 4 bit”推算。

随后对三份模型统一执行：

```bash
./llama.cpp-v0.6.0/build/bin/llama-bench \
  -m "$MODEL" -t 4 -p 32 -n 64 -r 3 -ngl 0 -o jsonl --offline
```

均使用 CPU、4 线程、pp32、tg64、3 次重复。这里的 pp/tg 是合成性能测试，与前面的中文问答输入不同；不混用两类测试的速度。

| 格式 | GGUF 完整文件大小 | pp32 token/s | tg64 token/s | 采样峰值 RSS |
|---|---:|---:|---:|---:|
| F16 | 994.2 MB | 131.98 ± 0.06 | 23.78 ± 0.001 | 1007.3 MiB |
| Q8_0 | 531.1 MB | 303.92 ± 5.14 | 43.14 ± 0.06 | 1067.5 MiB |
| Q4_K_M | 397.8 MB | 81.87 ± 0.02 | 45.97 ± 0.03 | 648.2 MiB |

MB 使用十进制，MiB 使用二进制；± 为工具报告的 3 次重复标准差，不是置信区间。GGUF 完整文件大小来自 `stat`，bench 的 model_size 是权重数据体积，不包含全部文件元数据。

本次 Q4 的 decode 速度约为 F16 的 1.93 倍，且 RSS 更低；但 Q4 的 pp32 比 F16 慢，Q8 的 pp32 最快。Q8 的文件更小，采样 RSS 却高于 F16，说明权重文件大小不能直接代替运行内存。后端转换、缓冲区等都会影响内存，具体原因需要进一步跟踪实现，当前不凭文件大小推断。

这是短输入、短生成的 CPU 基线比较，未做长上下文、并发压力、严格准确率或 NPU 实验。

### 8 修正聊天模板并核验问答

最终使用普通中文 prompt，由模型自带模板处理，加上 `--single-turn` 保证单轮退出。F16 与 Q4_K_M 均在板端运行成功：

```bash
cd /home/liangji/edge-llm-study
./llama.cpp-v0.6.0/build/bin/llama-cli \
  -m quantization/Qwen2.5-0.5B-Instruct-Q4_K_M.gguf \
  -t 4 -tb 4 -c 1024 -n 16 --temp 0 --seed 42 \
  --single-turn --no-display-prompt --simple-io \
  -p '请用中文回答：2+3等于多少？只回答数字。'
# 5
```

| 问答核验 | F16 | Q4_K_M |
|---|---:|---:|
| 回答 | 5 | 5 |
| 退出码 | 0 | 0 |
| 采样总耗时 | 3.017 s | 3.017 s |
| 采样峰值 RSS | 1050644 KiB | 668372 KiB |

单个简单问题只用于模板、加载、生成与退出链路的 smoke test，不能当作准确率评估。输出 token 太少，也不采用这次 CLI 打印的生成速度作为性能比较依据；性能比较使用前面的 tg64 三次 benchmark。

日常交互可去掉 `--single-turn` 与 `-p`，保留模型路径、线程数和上下文参数：

```bash
ssh liangji@192.168.64.10
# 登录板子后执行
cd /home/liangji/edge-llm-study
./llama.cpp-v0.6.0/build/bin/llama-cli \
  -m quantization/Qwen2.5-0.5B-Instruct-Q4_K_M.gguf \
  -t 4 -tb 4 -c 1024 -n 128 --simple-io
# /exit 退出
```

### 9 复现与日志位置

板端主目录：`/home/liangji/edge-llm-study`。已保存模型、固定版本源码、编译日志、CPU baseline 与量化日志。主要重跑脚本：

```bash
sh /home/liangji/edge-llm-study/run_cpu_accuracy.sh
sh /home/liangji/edge-llm-study/run_q4_accuracy.sh
sh /home/liangji/edge-llm-study/run_quant_bench.sh
```

本机项目产物包括学习指南、无密码的操作脚本、`evidence.json`、原始问答日志、JSONL benchmark、进程指标和哈希比较。Python 中转脚本依赖本项目 work 中的 paramiko 与已核实的 SSH 密钥/主机记录；复制到其他机器后需另行准备认证。板端 shell 脚本按当前用户名、地址与项目目录组织，可直接重跑。

本机产物目录：

```text
C:\Users\liangji\Documents\Codex\2026-10-06\win-com5-lubancat-5-rk3588-com5\outputs
```

从 `README.md` 开始阅读；`cpu-baseline/steps.md` 是执行记录，`cpu-baseline/evidence.json` 是结构化证据，`cpu-baseline/scripts` 是操作脚本，`cpu-baseline/logs` 与 `cpu-baseline/quantization` 保存测试日志。交付目录中的 Python 启动脚本已实际运行验证；不需要重新搬运或转换模型即可使用板端重跑入口。

## 需要关注的 infra 概念

输入文本先按聊天模板组织，再经 tokenizer 变为 token。Prefill 批量处理输入并填充 KV cache；decode 复用缓存逐步生成 token。两者形状与计算特点不同，速度需要分别记录。

计算图描述张量算子的依赖关系，由执行后端分配缓冲区并调用算子。这个项目首先使用 CPU 后端建立基线；后续 NPU 路线使用 RKLLM。

以本模型配置、1024 个上下文 token、K/V 均为 F16 估算，KV 数据量为：

```text
24 层 × 1024 token × K/V 两份 × 2 个 KV 头 × 每头 64 维 × 2 字节
= 12 MiB
```

这不包括对齐、元数据、模型权重或计算缓冲区，实际内存以测试结果为准。

固定版本中的源码阅读入口：

| 文件与入口 | 关注内容 |
|---|---|
| [src/models/qwen2.cpp build_arch_graph](https://github.com/ggml-org/llama.cpp/blob/v0.6.0/src/models/qwen2.cpp#L49) | 单层 QKV、RoPE、attention、FFN 如何构造计算图 |
| [src/llama-context.cpp process_ubatch](https://github.com/ggml-org/llama.cpp/blob/v0.6.0/src/llama-context.cpp#L1400) | 批次如何进入图执行 |
| [src/llama-context.cpp graph_compute](https://github.com/ggml-org/llama.cpp/blob/v0.6.0/src/llama-context.cpp#L2609) | 图如何交给后端调度器 |
| [ggml-cpu.c ggml_compute_forward_mul_mat](https://github.com/ggml-org/llama.cpp/blob/v0.6.0/ggml/src/ggml-cpu/ggml-cpu.c#L1255) | CPU 矩阵乘法算子入口 |

建议沿着“模型图构造 → 批次处理 → 后端调度 → CPU 算子”阅读，再将日志中的张量类型、计算缓冲区和计时对应到代码。

## 参考

- [llama.cpp 官方仓库](https://github.com/ggml-org/llama.cpp)
- [llama.cpp 编译说明](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md)
- [瑞芯微 RKLLM](https://github.com/airockchip/rknn-llm)
- [TensorRT 硬件支持矩阵](https://docs.nvidia.com/deeplearning/tensorrt/latest/getting-started/support-matrix.html)，TensorRT 面向 NVIDIA 硬件，不适用于本次 RK3588 部署。

## SSH 空闲断连排查（2026-10-06）

症状：Q4 模型已经加载并显示 `>`，Windows SSH 报 `client_loop: send disconnect: Connection reset`。

已验证：

- 板子没有重启；内核日志没有 OOM、推理进程被杀或后续以太网 Link Down。
- 断连后板上原来的 `llama-cli` 与 SSH 会话仍在，表明客户端连接重置不等于模型退出。
- 两端网卡错误/丢弃计数为 0；8 次 ping 全部通过，延迟 <1 ms。
- Windows 原生 SSH 与 Python Paramiko 均可复现；有/无伪终端都出现断连，因此不能归因于 llama.cpp 或某一种 SSH 客户端。
- 15 秒保活仍失败；Paramiko 测试约 5.5 秒空闲即收到 10054。客户端改为 2 秒保活后，40 秒终端空闲测试通过。
- Windows 存在 aTrust 网络代理进程，网卡有节能选项，但目前没有抓包证据确定哪个组件发出 RST；未关闭安全软件、未修改网卡选项。

持久缓解：开发板新增 `/etc/ssh/sshd_config.d/00-lubancat-keepalive.conf`，仅对来自本机 `192.168.64.12` 的连接启用：

```text
Match Address 192.168.64.12
    ClientAliveInterval 2
    ClientAliveCountMax 15
Match all
```

执行 `sudo /usr/sbin/sshd -t` 检查通过后，使用 `sudo systemctl reload ssh` 重载。使用 `sshd -T -C user=liangji,host=lubancat,addr=192.168.64.12` 已确认生效。保活用于维持空闲连接，不能保证消除所有 TCP 重置；此次属于经对比测试有效的缓解，不是已查明根因。

Windows 手动登录（密码仍为原来的密码）：

```powershell
ssh -o ServerAliveInterval=2 -o ServerAliveCountMax=15 liangji@192.168.64.10
```

进入开发板后：

```bash
cd /home/liangji/edge-llm-study
./llama.cpp-v0.6.0/build/bin/llama-cli \
  -m quantization/Qwen2.5-0.5B-Instruct-Q4_K_M.gguf \
  -t 4 -tb 4 -c 1024 -n 256 --simple-io
```

回滚本次新增的板端设置：

```bash
sudo rm -- /etc/ssh/sshd_config.d/00-lubancat-keepalive.conf
sudo /usr/sbin/sshd -t && sudo systemctl reload ssh
```

15 秒试验配置备份：`/home/liangji/edge-llm-study/ssh-keepalive-15s.conf`。本次没有修改 Windows 用户目录的 SSH 配置。

参考：[OpenSSH ssh_config 保活参数](https://man.openbsd.org/OpenBSD-current/man/ssh_config)。
最终验证：启用板端 2 秒保活后，Windows 原生 SSH 未额外添加客户端保活参数，使用伪终端空闲 90 秒，输出 SERVER_KEEPALIVE_PASS，正常退出（exit 0）。其他来源地址的有效 ClientAliveInterval 仍为 0，确认配置只针对本机。短时验证已通过，仍需实际长时间使用观察。

### SSH 退出与模型生命周期

当前运行的是 SSH 终端中的前台 `llama-cli`，没有启动常驻模型服务。正常关闭终端会话时应随终端挂断结束；异常网络重置时，服务器可能尚未检测到客户端消失。

本次旧连接创建于保活配置生效之前，重载 sshd 不会更新已经存在的连接。已核对 PID/用户名/父进程后，对遗留的 `llama-cli` PID 1033800 发送 TERM，关闭旧 SSH 会话，并确认 `pgrep -a -x llama-cli` 无结果，模型已停止、相关进程内存已释放。

推荐退出顺序：模型输入 `/exit`，回到 shell 后输入 `exit`。新建 SSH 连接已经使用 2 秒一次、最多 15 次未响应的保活配置；如果服务器收不到客户端响应，通常约 30 秒会断开失效会话，再触发终端挂断。这个时间是检测窗口，不是断网瞬间立即退出的承诺。若以后使用 tmux、nohup 或 systemd，进程生命周期应单独约定；本次没有启用这些方式。

参考：[OpenSSH sshd_config 的 ClientAliveInterval 与 ClientAliveCountMax](https://man.openbsd.org/sshd_config)。
## 中文退格导致 UTF-8 崩溃的排查与修复

报错：`common_json_error` / `json.exception.type_error.316` / `invalid UTF-8 byte ... 0xE8`。这次是进程主动 abort，与此前 SSH 连接重置不同。

源码路径：`tools/cli/cli-context.cpp::generate_completion` 对包含输入消息的请求执行 `body.dump()`；`common/console.cpp::readline_simple` 的 POSIX 分支直接使用 `std::getline(std::cin, line)`。`--simple-io` 下的退格编辑由终端 canonical 模式处理。

隔离 PTY 测试发送“你好解” → DEL 退格一次 → “题” → 换行：

| 设置 | 程序收到的字节（hex） | 结果 |
|---|---|---|
| `stty -iutf8` | `e4bda0e5a5bde8a7e9a2980a` | “解”的最后一个字节被删掉，留下 `e8 a7`，不是合法 UTF-8 |
| `stty iutf8` | `e4bda0e5a5bde9a2980a` | 正确删除整个“解”，得到“你好题\n” |

新建测试 SSH PTY 的默认设置中确有 `-iutf8`。由此复现了一个能触发同类 JSON 异常的输入损坏机制；原始用户会话是否实际使用了中文退格没有逐键记录，不作未经验证的断言。

修复：新增 `/home/liangji/edge-llm-study/run_chat.sh`，在交互终端中先执行 `stty iutf8`，再以 `exec` 运行同一个 Q4 llama-cli。只改变当前终端设置，不修改全局 locale、不改模型和量化文件、不启动后台服务。

```bash
cd /home/liangji/edge-llm-study
./run_chat.sh
```

也可在原来的手动启动命令之前执行 `stty iutf8`。终端控制标志与 locale 是两回事，只设置 LANG=UTF-8 不会自动保证中文退格按字符处理。

真实模型验证：输入原题“鸡兔同笼，头12个，脚18只”，在末尾添加汉字“错”、退格一次、再提交；成功生成，重新显示 `>`，没有 UTF-8/JSON 异常。随后发送 `/exit`，测试进程 exit 0。本次 Prompt 81.8 t/s，Generation 41.8 t/s，未作为新的性能基准。

原题本身无非负整数解：12 个头至少需要 24 只脚；联立方程得到鸡 15、兔 -3，不满足实际数量要求。0.5B 模型本次回答先列式并算出鸡15，输出达到256 token上限后截断；这次验收仅证明输入与退出流程正常，不证明模型数学推理正确。

本地证据：`outputs/utf8-byte-test.json`、`outputs/utf8-chat-test.json`；启动脚本副本：`outputs/run_chat.sh`。参考：[Linux termios IUTF8 对 canonical 模式字符删除的说明](https://man7.org/linux/man-pages/man3/termios.3.html)。