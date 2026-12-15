---
title: "来源：UnifiedKV 跨阶段池化与逐层物理回收"
date: 2026-12-11
draft: false
tags: [llm-inference, memory, sparse-attention]
id: "1bb0d80f-6416-4d96-9feb-03cab81b8656"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
---

## Identity

Jiazhi Mi、Zicong Hong、Jian Lin、Ye Yang、Jiawei You、Haodong Wang、Yi Xiong、Qianli Liu、Yangjia Hu、Bochao Wang、Song Guo，*UnifiedKV: Cross-Phase KV Pooling for Disaggregated Sparse LLM Serving*，2026，[arXiv:2612.15197v1](https://arxiv.org/abs/2612.15197v1)。首提 2026-12-09T15:54:29Z，12-10 公告，本轮补遗漏。

2026-12-11 指定深读 [v1 HTML](https://arxiv.org/html/2612.15197v1) §§2.2–4.4.2、5、6.1–6.5，式 1–3、Figs.4–16 相关正文与图注；未 PDF 图像、代码、原 logs 或 GPU 复现。

## Mechanism

动态稀疏注意力减少当前读取，但以后步骤可能重新选中冷 KV，因此仍需保存完整历史。UnifiedKV 在同一 NVLink 域中配对 prefill/decode GPU，将热 KV 留 decode、冷 prompt KV 放 prefill HBM。逐层块表解除跨层块号绑定，使热冷分别聚集后能整块回收；容量准入同时看即时 HBM 和在途提交。

§4.4 的 D 端页缓存与 token buffer 配合：未命中项从远端获取，未晋升页可仅取 token；元数据仍按块。热度系数 0.7、晋升阈值 1.5、每层每步最多 4 交换是所述实现选择。远端读取只在可重叠部分被本地 attention 覆盖，仍有选择、远项 attention 与合并成本。

## Comparison-and-limits

测试使用 vLLM 0.25.0、32 张 H20-3e（每张 141 GiB）、2P2D、三种 MLA+DSA MoE、FP8 KV；AgentX 长上下文闭环每并发级运行 30 min，过滤短/子代理请求并裁剪上下文。2.4 TB MooncakeStore 提供前缀缓存。goodput 是同时满足 TTFT/ITL 门槛的请求输出 token/s；常规 ITL 25 ms，TTFT 对 DeepSeek/GLM 为 15 s，对 Mistral 为 30 s。

逐层 40% 热 KV 迁移在跨层绑定布局中只释放 7.6% 物理块。另在 GLM、149K 上下文的热缓存消融中，热比例 12%→40% 使 miss 6%→1.2%，最大 decode 并发却由 23.6→13.6。后者是作者报告的最大并发量，不是本库运行或单请求时延；不将更少 miss 直接改写为更好服务。

端到端需分比较栈：UnifiedKV 的 PP2×TP4 与同拓扑不池化 vLLM-TP4 用于隔离容量；另有 DP8×EP8 和 512 GiB host 的 HiSparse。严格 GLM 门槛下相对 HiSparse 的最高比值，不等于相对最强同拓扑基线的比值。本库不以摘要最大值作通用排名。

支持[跨阶段 KV 池化](../notes/kv-cache-optimization.md#cross-phase-pooling-and-layer-reclaim)与[热度碎片的结构比较](../notes/hotness-fragmentation-and-net-reclaim.md#layer-block-analogy)。研究/启发价值高，整体可靠性中；没有核原实现、全请求正确性或完整 trace，2026-12-18 以原 logs/代码及相同负载推进。
