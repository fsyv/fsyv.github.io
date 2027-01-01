---
title: "Wogrin 与 Santosuosso：储能时间聚合的精确条件"
date: 2026-12-08
draft: false
tags: [optimization, storage, temporal-aggregation]
id: "e8c3fc85-0db0-4aa9-8c3d-78ca7fca6998"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
math: true
---

## Identity-and-reading

Sonja Wogrin、Luca Santosuosso，*Necessary and Sufficient Conditions for Exact Time Series Aggregation with Storage Constraints*，[arXiv:2612.07609v1](https://arxiv.org/abs/2612.07609v1)。首提 2026-12-04T15:01:57Z，12-07 公告。

2026-12-08 实际读 [HTML](https://arxiv.org/html/2612.07609v1) §§I–V，含模型 (1)、KKT (2–3)、聚合 (4–5)、Theorem 1 的双向证明 (6–12)、Corollary 1 和案例设置及图注。未读 PDF、视觉核图、原数据或作者代码，未运行作者 LP。

2026-12-22 回访题录仍为 v1，复读 [§II-A](https://arxiv.org/html/2612.07609v1) 式 (1a)–(1c)，并核对式 (1d)–(1h) 的变量界。式 (1c) 将期初电量全额结转，效率仅作用于充放电量，储存期间没有自放电。

2026-12-29 复核 v1 的 §II-A 式 (1a)–(1h) 和 §II-C 式 (4)–(5)。原文按时长加权平均供需参数，只给块端库存施加上下界，块内逐时库存不再单独出现。

## Evidence

§II 模型是固定成本、恒定充放功率/效率/能量容量的线性调度；需求与发电可用容量可变，初态固定、末态自由有界，没有循环末态、爬坡或启停。缺供变量仅有非负约束，没有额外 $p^{\mathrm{ns}}\le D$ ，故说明例的下界须用累计能量而非断言某期必定缺供。

Theorem 1 与 Corollary 1：首尾调度时段各单独保留的连续分块精确保持最优目标，当且仅当存在同一组全模型最优对偶解，块内功率平衡乘子 $\lambda_t$ 和储能转移乘子 $\gamma_{t+1}$ 各为常数。充分性用平均原始解及互补条件构造聚合 KKT；必要性复制价值、按时长分摊功率界乘子、将删除状态的界乘子置零，提升相同目标的对偶可行解。它不是所有逐时方案相同或任意最优对偶都恒定的命题。

§IV 的 8,736 小时、24 配置对照在 548–723 匹配块数下，双价分块保最优值、时序层次聚类目标误差 16.8%–42.5%；缺供罚 10,000 €/MWh、初空、充放效率均 0.9。没有由印刷结果声称复现或通用误差界，93.7% 是时段数减少比例，不是运行加速。

## Support-and-limits

支持[时序反例与双价值证明解释](../notes/storage-time-aggregation-and-dual-values.md)。四时段成本 100/1/1 为 AI 教学例，主控独立以 Fraction 原始/对偶可行性、站立、非负及互补条件精确核验；未使用求解器，不是作者新实验。

直接判据一般依赖全模型最优对偶值，不构成先验低成本聚类法。时变成本、自放电、整数启停、爬坡或固定末态等扩展超出定理范围。[自放电与平均供给的误差界](../notes/storage-time-aggregation-and-dual-values.md#self-discharge)沿用式 (1a) 的缺供罚价结构和式 (1b) 的供需平衡，另行改变式 (1c) 的期初电量系数。该模型、成本区间与均匀分配算例均属 AI 候选推导。

[容量不足时的最大折损超额](../notes/storage-time-aggregation-and-dual-values.md#capacity-and-overflow)与[块内有负荷时的取等条件](../notes/storage-time-aggregation-and-dual-values.md#intermediate-demand)沿用式 (1g) 的库存界和式 (1h) 的非负缺供约束。它们在加入自放电的模型中研究输入摘要能保留多少成本信息。两项推导与三小时算例均由 AI 给出，未将论文的双价值判据推广到该模型。
