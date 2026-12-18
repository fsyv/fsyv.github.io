---
title: "TALLY 的带权保留界与分片合并规则"
date: 2026-12-17
draft: false
tags: [attention, streaming, evidence]
id: "c27f9caa-b186-4ce2-a093-6fb38d627317"
kind: source
maturity: seed
endorsement: not-applicable
read_status: partial
---

## Identity

Zhihao Peng、Haotian Liu、Xin Zhang、Jingyi Zhang、Minghao Xu，*Which Evicted Tokens Should a Constant-Memory Model Keep? Heavy-Hitter Guarantees for Streaming Attention*。[arXiv:2612.23871v1](https://arxiv.org/abs/2612.23871v1) 于 2026-12-15T06:55:59Z 首次提交，12 月 16 日公告。12 月 17 日读[预印本](https://arxiv.org/pdf/2612.23871v1)第 2–4 节、算法 1、附录 B 命题 1 与 6 的证明，以及第 5.1、5.5 节指定段落。未运行模型或检验实验分数。

## Evidence

第 2 节假设 1 规定，同一事实的任意两把键的余弦相似度至少达到匹配阈值，不同事实的键低于阈值。第 3.1 节与算法 1 第 5–10 行给出同类替换、空槽插入、满槽抵消。第 3.2 节允许不衰减。第 3.4 节要求不相交分片使用同一衰减参照，同类合并时取较晚的键值对，再按排名第 M+1 的计数截减。

第 4 节命题 1 先给逐类计数误差界，再断言超过总权重指定份额的类保有最新键值对。命题 6 对合并结果援引命题 1。附录 B 对合并的论证指出计数误差界保持，随后沿用命题 1 的推理。命题 1 证明末尾所依赖的同类覆盖动作发生在顺序写入时。

## Scope

[分片摘要的计数与版本](../notes/kv-cache-optimization.md#merged-counts-and-latest-values)在共同尺度下直接核算合并的计数损失，另用不同更新产生相同摘要的 AI 反例检验最新值。反例限定固定的抽象到达序列，不要求真实分片产生相同注意力。第 5.5 节的分片上下文差异会另外改变到达本身。未独立查阅论文引用的早期摘要算法文献。
