---
title: "Hotness Fragmentation：布局、zswap 与净回收容量"
date: 2026-12-03
draft: false
tags: [memory, compression, evidence]
id: "63a663cd-5118-4681-9ce7-7cc39da74581"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
---

## Identity

- 作者：Lin Ju。
- 标题：*Hotness Fragmentation Limits Linux Proactive Reclaim: An Experimental Study of Object Placement, zswap, and cgroup v2 memory.reclaim*。
- 版本：[arXiv:2612.02176v1](https://arxiv.org/abs/2612.02176v1)，首次提交 2026-12-01T16:35:10Z，12-02 公告；本轮首次发现，未核正式期刊/会议版本。
- 实读：[官方 HTML](https://arxiv.org/html/2612.02176v1) §§2.1–2.5、3.1–3.2、4.1–4.5、5.1–5.2、6.1–6.6、7.1–7.3、8 的指定正文，访问 2026-12-03；未读 PDF 像素、源码或原 CSV，未复现。

## Evidence

§§2–3 解释 64 B 对象与 4 KiB 页的粒度差异，全冷页布局项再乘压缩后的净省比例。独立对象热度是散布公式的近似条件；实际固定数量的随机热集不等于独立 Bernoulli 抽样。压缩比由同轮计数器输入，不把式子与结果吻合说成独立事前预测。

§§4–5 给 4 GiB arena、同数据/热数、持续热循环与 36 次配对矩阵。每步回收 128 MiB、等待 2 秒；禁用透明大页、zswap 写回/shrinker 和交换预读。memory.current 包含压缩池，净节省与仅逐出的原页数不同。原文报告的 VM 为 EC2 m5.large/Ubuntu24.04/Linux7.0.0-1018-aws。

§6.1 的 5% 热集结果为 lz4 聚集48.0%/分散1.9%，zstd 聚集66.7%/分散2.6%。§6.3 区分等待后稳态和整个回收窗口：过量回收可造成1.3–2.7倍区间慢化，却没有进一步净容量；冷页阶段仍有4–23%窗口成本。§8 的静态已知热集、预先给定目标布局，未计在线识别/搬移成本与单 VM 条件限制外推。

## Support-and-limits

[完整解释](../notes/hotness-fragmentation-and-net-reclaim.md)将页粒度、压缩池核算和测量窗口串起来；与[持久记录重排](../notes/record-reordering-and-compression-granularity.md)的方法联系是布局与执行边界共同决定收益，具体机制不同。

研究价值与启发价值均高；指定机制可定位，原性能整体可靠性中。HTML 外链未提供可绑定作者仓库的入口，不据此断言实现不存在。本次没有动态热集、识别/搬移成本或其他机器的证据。
