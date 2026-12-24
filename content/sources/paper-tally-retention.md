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

## Shard-evaluation

2026-12-24 复核[版本记录](https://arxiv.org/abs/2612.23871)，仍为 v1。就后片需要保留什么，复读 [HTML](https://arxiv.org/html/2612.23871v1) 第 2 节假设 1、第 3.1–3.2 节、算法 1 第 4–10 行、第 3.4 节、第 4 节命题 1、6 与成本段、附录 B 对应证明。补读第 5.1 节设置与第 5.3–5.5 节表 2–4 及邻文。

- 表 4 将 128K 词元的输入分片，每片各用一张 A100，每个键值头保留 256 槽。由一片到八片，查询时仍保留的事实比例从 86.9% 降到 81.0%。八片的预填加速比相对一张卡为 5.05，合并用时为 1.8 毫秒。这里的保留指标没有分开持有旧值和持有最新值。
- 表 3 的 5.1% 是 Update-128K 全部答案中返回旧值的比例。该任务含 40% 仍在近期窗口的对照和 60% 延迟查询。这个数无法给出表 4 按分片数划分的旧值率。
- 表 2 中按人工标注的事实对检验，免训练余弦匹配的精确率和召回率分别为 96.8% 与 84.1%。第 5.1 节还设了衰减和读刷新。第 5.5 节明确指出，分片看不到完整前文，键、值和权重本身也会改变。

[空摘要之外的信息下界](../notes/kv-cache-optimization.md#latest-value-information)与[保留日志时的块索引](../notes/kv-cache-optimization.md#looking-up-the-log)是 AI 在固定类标识等附加条件下推导的候选。未在论文所用的 Llama-3.1-8B-Instruct 上测试索引、时延或错误率，也未复算作者的实验表。
