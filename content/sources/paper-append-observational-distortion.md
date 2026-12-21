---
title: "追加词元后怎样评价 KV 压缩的失真？"
date: 2026-12-21
draft: false
tags: [attention, kv-cache, compression]
id: "064fbf10-62ac-4460-b792-ed43a8e16d2a"
kind: source
maturity: seed
endorsement: not-applicable
read_status: partial
---

## Identity

Jun He、Deying Yu，*Beyond Static Fidelity: Append-Observational Distortion for KV Cache Compression*，2026，[arXiv:2612.27765v1](https://arxiv.org/abs/2612.27765v1)。2026-12-17 02:17:16 UTC 首次提交，12 月 18 日公告。12 月 21 日读[该版 PDF](https://arxiv.org/pdf/2612.27765v1)下列段落。

## Evidence

第 2 页第 II 节式 (1)–(3) 区分固定查询下的历史加权平均与未归一化权重和。两个历史的平均值均为 1，权重和分别为 1 和 10，加入同样的新词元后输出分开。这个算例支持[追加后输出的代数比较](../notes/kv-cache-optimization.md#attention-after-append)。第 7 页 Optimality Scope 第 (2) 项给出混合权重差在几何平均处取最大值，并指出一般输出差可有不同极值。本库按式 (2) 在两份历史均值相等、后缀均值固定时复推二者的关系。

第 6–7 页第 V 节式 (21)–(23) 及 Optimality Scope 说明在线评分和优化范围。用历史打分估计取样范围，取连续近似区间内的五个测试值（包括零）来评估各注意力头不同精度下的追加失真。求解器以给定候选分数表为准。解码前的物理预算计入块头、量化元数据、稀疏保护和预留的 BF16 尾部。

第 9–12 页图 3、表 II 和结果段比较在相同预算、八档候选、量化器和求解器下更换评分目标的效果。600 次评测只涉及 220 个提示 ID。教师强制下，跳过共同预填的第一个预测，比较其余 47 个位置由完整 KV 到压缩 KV 的全词表前向 KL。总体均值下降 10.47%，Qwen2.5-7B 的 32K 一格则上升 7.23%，该格经六项 Holm 校正后的 p 值为 0.535。

第 11 页对该格分任务分析。在线 KL 在 LongBench 降低 0.70%，在 RULER 上升 15.53%，RULER 四种策略都答对 50 题中的全部题目。五条提示占差值 95.6% 的归因限于离线对照。第 12 页另报 300 次 LongBench 的生成得分，在线当前输出误差方案为 0.4145，在线 AOD 为 0.4113。

## Limits

指定段落支持[注意力归一化](../notes/attention-qkv.md#computation)在追加前后的代数比较，以及同一物理预算内的分布评估。没有复跑模型或审计原始日志。有限候选评分的最优性不保证真实后续预测的 KL 最小，教师强制对照也没有直接检验自由生成质量或服务提速。
