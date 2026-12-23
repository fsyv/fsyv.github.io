---
title: "FolioKV 中的稀疏索引、前缀复用与回收对照"
date: 2026-12-23
draft: false
tags: [llm-inference, kv-cache, sparse-attention]
id: "0db3e56e-ddea-420d-9e7b-0d08d9026d72"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
---

## Identity

Chunyang Zhao，*FolioKV: State-Complete Prefix Reuse for Disaggregated Sparse-Attention Serving*，[arXiv:2612.34721v1](https://arxiv.org/abs/2612.34721v1)。2026-12-21 13:01:34 UTC 首提，12 月 22 日公告，12 月 23 日初读[该版正文](https://arxiv.org/html/2612.34721v1)。

## State

第 1 节和第 2.1–2.3 节给出一次主 KV 仍匹配 516,096 个 token、索引却丢失 8,064 页的回访。索引保存每个历史位置供新查询打分的键。78 层分别保存主 KV，21 个锚点层计算选择，其余 57 层沿用选择。共用位置集合的层仍按各层自身的数据和地址取值。第 3.2 节给出 BAR 的回收条件，原来的页面引用和在途使用限制仍需满足。

## Same-decoder

第 4 节、表 2 说明 GLM-5.3 使用 W4A8 权重和 FP8 KV，预填和解码各用一台八卡 H20 节点。基线启用了原生前缀缓存、HiSparse 及图执行的解码。第 5.1–5.4 节中，表 6 是[固定解码器比较预填改动](../notes/kv-cache-mechanism.md#sparse-index-and-prefix-reuse)的直接依据。每种配置换新引擎，只跑一种顺序。基线、只改读取和只改回收三组分别耗时 1,981、1,510、669 秒。两种预填改动都开启的 488 秒一组还换了解码器。虽然表后文字提到两因素设计，作者随即注明未跑基线解码器下同时开启两项改动的那一组，因此不能仅靠这四行分解两种预填改动的交互作用。

表 3 的正反两种运行顺序另比基线和整套方案。第 5.1 节指出正向比较中四个首轮输出仅两个逐项相同，后续各自沿原输出继续。表 6 的连续性检查也只要求接续各自的历史。第 5.3 节主机预算 96 GiB 时主 KV 放不下的例子来自较早版本。表 7 是压力下的解码预算对照。这些测量不能拼成同一组回收消融。

## Limits

第 5.7–5.8 节和表 12 给出另一负载的边界。16 个 256K 输入各生成 32,000 个 token，解码设备 KV 预算 20 GiB，基线和完整方案分别用时 1,221.2 与 1,379.5 秒。两组都无拒绝或抢占，只跑了一种顺序，各一次。未核作者逐请求日志或复跑 GPU。上述计时只比较指定负载，不构成逐位相同或任意并发下更快的保证。
