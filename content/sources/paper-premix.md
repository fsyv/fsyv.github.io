---
title: "Premix：混合模型恢复集合的条件价值"
date: 2026-12-15
draft: false
tags: [inference, caching, hybrid-models]
id: "ac91f212-b05e-4959-8f6d-8f0871b4a09a"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
math: true
---

## Identity

Yi Pan、Yibo Wu、Kan Zhu、Ziming Mao、Shu Liu、Hanfei Yu、Yiyu Liu、William X. Zheng、Ziyun Chen、Xingyang Li、Hongtao Zhang、Yichuan Wang、Yibo Peng、Kunjun Li、Baris Kasikci、Ion Stoica，*Premix: Towards Optimal Caching for Hybrid LLM Serving*，2026，[arXiv2612.17776v1](https://arxiv.org/abs/2612.17776v1)，[HTML](https://arxiv.org/html/2612.17776v1)。首提2026-12-10T23:24:48Z，12-14公告；本库12-15在近期窗口内首次指定深读，不称今日首发。

2026-12-15 指定读取 §§2.1–3.3、4.1–4.4、算法 1–2、§5、§§6.1–6.4 及附录 B 模型、命题 5–6、定理 3。未核全文、图像、代码、原始轨迹或 GPU 运行。

2026-12-22 回访题录仍为 v1。复查 [§3.1 定义 2 及线性注意力例子](https://arxiv.org/html/2612.17776v1#S3.SS1)、§3.2 定价、命题 2 与图 7 的说明、§4.2 式 (1) 和算法 1–2、§4.3 排队提示。增读附录 C 的问题、变量、约束、目标、求解方法与变体，未独立求解离线界。

## Recovery-and-pricing

混合层要求全注意力KV、循环边界状态及滑窗历史共同满足恢复条件。Fig7的四块例子说明必要对象互补、多个完整恢复点替代，单块删除损失随其余保留状态改变。RadixGraph的requires闭包与derives重算边共同定义分层装载加剩余重算费用；GPU至host迁出与host删除分别以重载费用和失去恢复点的重算差定价，并随依赖变化重定价。

AppendixB仅分析单层线性注意力，无跨上下文共享，KV按单位大小/费用、循环状态占S块，在线容量k、离线容量h不大于k；浅回退、预留Λ及 $k-h\ge9\Lambda+16S$ 是条件。9/8是相对于最佳确定性在线竞争比的竞争比之比，不能改写为本法费用不超过离线最优1.125倍或生产多层统一保证。

## Decisions-before-arrival

命题 2 固定请求与单层缓存集合。分层情形下，算法 1 第 1–11 行从冷启动方案开始，在可用恢复点中比较装载加剩余重算的费用。第 13–18 行给主机对象定价时，取包含该对象的最早可用点 $q$ 和它之前最近的可用点 $a$ ，用两点间的重算费 $w_{a,q}$ 计价。算法 2 第 7–23 行还限制可淘汰对象，结合单位大小的信用与已知后续使用顺序。§4.3 的提示来自已排队的请求。附录 C 的离线问题则给定回放顺序、时间、各请求生成的对象、依赖图和各层容量。

[下一轮到达前的检查点选择](../notes/kv-cache-optimization.md#checkpoint-choice-before-arrival)借用恢复语义与装载费用，另设一个槽、两种未来请求和固定回载成本。续写概率、期望成本分界及数值例均为 AI 推导，未测试作者策略。

## Measured-scope

B200上的Qwen3.8-27B采用TP2/2GPU、GLM5.3Flash采用DEP4/4GPU、MuseSparkOpen采用DP4TP2EP8/8GPU，后者有滑窗而无循环层；每GPU配190GB host。prefill/decode分离，只量prefill TTFT。Prod约189K调用、8.9K会话，另含TraceLab与AgentX；以长度元数据合成token并保前缀，缩session到达但保内部结构。

比较匹配预算、并行、精度、块与GPU分区，SGLang0.5.23逐负载选择较佳变体，另与vLLM0.34、Marconi比较。P99 TTFT不超过10秒时，作者报告对vLLM平均prompt-token吞吐2.8倍；对SGLang与Marconi的另两数不可混作同一基线。模拟gap指标未在本库独立核离线界，正文不引用该百分数。

## Support-and-limits

扩[恢复集合的条件价值](../notes/kv-cache-optimization.md#conditional-value-of-recovery-sets)，接在HiState恢复充分性之后。模型与系统范围、prefill吞吐与完整交付分开。未审实现、原logs、GPU及AppendixA/C完整证明，read_status保持partial。
