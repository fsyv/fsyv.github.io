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

实际指定读取§§2.1–3.3、4.1–4.4、Algorithms1–2、§5、§§6.1–6.4及AppendixB模型、Propositions5–6、Theorem3。AppendixA/C未完整核验，没有全文/视觉、代码、原trace或GPU复现。

## Recovery-and-pricing

混合层要求全注意力KV、循环边界状态及滑窗历史共同满足恢复条件。Fig7的四块例子说明必要对象互补、多个完整恢复点替代，单块删除损失随其余保留状态改变。RadixGraph的requires闭包与derives重算边共同定义分层装载加剩余重算费用；GPU至host迁出与host删除分别以重载费用和失去恢复点的重算差定价，并随依赖变化重定价。

AppendixB仅分析单层线性注意力，无跨上下文共享，KV按单位大小/费用、循环状态占S块，在线容量k、离线容量h不大于k；浅回退、预留Λ及 $k-h\ge9\Lambda+16S$ 是条件。9/8是相对于最佳确定性在线竞争比的竞争比之比，不能改写为本法费用不超过离线最优1.125倍或生产多层统一保证。

## Measured-scope

B200上的Qwen3.8-27B采用TP2/2GPU、GLM5.3Flash采用DEP4/4GPU、MuseSparkOpen采用DP4TP2EP8/8GPU，后者有滑窗而无循环层；每GPU配190GB host。prefill/decode分离，只量prefill TTFT。Prod约189K调用、8.9K会话，另含TraceLab与AgentX；以长度元数据合成token并保前缀，缩session到达但保内部结构。

比较匹配预算、并行、精度、块与GPU分区，SGLang0.5.23逐负载选择较佳变体，另与vLLM0.34、Marconi比较。P99 TTFT不超过10秒时，作者报告对vLLM平均prompt-token吞吐2.8倍；对SGLang与Marconi的另两数不可混作同一基线。模拟gap指标未在本库独立核离线界，正文不引用该百分数。

## Support-and-limits

扩[恢复集合的条件价值](../notes/kv-cache-optimization.md#conditional-value-of-recovery-sets)，接在HiState恢复充分性之后。模型与系统范围、prefill吞吐与完整交付分开。未审实现、原logs、GPU及AppendixA/C完整证明，read_status保持partial。
