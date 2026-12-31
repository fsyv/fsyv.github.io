---
title: "Lu 等的一源与两源判决及空间模式分选"
date: 2026-12-16
draft: false
tags: [wave-optics, imaging, hypothesis-testing]
id: "3ea172ea-aad3-4b50-8def-bc7284e4b7a8"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
---

## Identity

Xiao-Ming Lu、Hari Krovi、Ranjith Nair、Saikat Guha、Jeffrey H. Shapiro，*Quantum-optimal detection of one-versus-two incoherent optical sources with arbitrary separation*，[npj Quantum Information 4, 64](https://doi.org/10.1038/s41534-018-0114-y)，2018-12-07 发表。期刊 2018-02-16 收稿，11-15 接受。[arXiv:1802.02300](https://arxiv.org/abs/1802.02300) 仅列 2018-02-07 的 v1，PDF 版首另印的日期不作为新版本。

## Evidence

2026-12-16 读取[期刊正文](https://www.nature.com/articles/s41534-018-0114-y)的指定范围，并对照[预印本 v1](https://arxiv.org/pdf/1802.02300v1)第 2–6 页的相应段落。

- Results 的 One source versus two sources 式 (1)、B-SPADE 及式 (8)–(9) 给出两种假设、误判风险和居中模式的分选概率。两种来源布局具有相同总亮度，单源位于双源的几何中点。
- Weak-source model 式 (11)–(14)、Direct imaging 式 (17) 给出弱光混合与位置读数的分布。期刊版式 (12)、(17) 可以按两源亮度分配权重，v1 第 4、5 页的相应式子仅列等权。有关不等亮度的说明采用期刊版。
- Decision rule 式 (19) 附近与 Discussion 说明正交端有点击这一判据的依据及暗计数、对轴误差带来的限制。另核 Contributions 关于合并前期工作的说明。

## Scope

[孔径与两种二元读出](../notes/aperture-shaping-and-resolution-criteria.md#one-versus-two)结合 [Tsang 等的模式投影](tsang-superresolution-2016.md)，把同一判决任务放在两种矩形瞳面下比较。文中给出了测量和判决的依据，本库的两区数值积分、遮挡前后排序及按入射计的推导为 AI 算例。未完整核 Methods、表 2 及前期独立稿，未复现实验或证明一般量子最优性。

## Fixed-location

2026-12-23 复读期刊 Results 中 One source versus two sources、B-SPADE 与式 (9)–(10)，以及 Weak-source model 式 (11)–(14) 附近的条件单光子态与不同时间模式的乘积结构。矩形孔径的模式重叠取决于位置差。原文假设单源位于中点，Discussion 也提到实际对准的问题。

[位置固定但未知的两点算例](../notes/aperture-shaping-and-resolution-criteria.md#fixed-unknown-source)由 AI 改设位置先验、重选匹配模式并推导序列误判率。布局给定时才用独立乘积，最后对整个观测共同的主源位置求平均。半轴积分与三种读出对照均为该算例的结果，未据此推断一般未知位置的仪器极限。

## Conditional-risk

2026 年 12 月 31 日针对非正交模式复查同一篇[期刊原文](https://www.nature.com/articles/s41534-018-0114-y)。Results 的 One source versus two sources 式 (1)–(2) 及相邻文字给出按先验加权的最小错误和正特征子空间判决。原文以双源减单源，正值判双源。笔记为方便解释同号结果取相反差值，正值相应判单源。式 (9)–(10) 给出矩形孔径的场与模式内积。Weak-source model 式 (11)–(14) 说明非相干来源按亮度混合，以及给定光子数时不同时间模式的乘积结构。另复查 Discussion 的对准假设。

原文单源居中。[非正交两模式的判决](../notes/aperture-shaping-and-resolution-criteria.md#nonorthogonal-modes)另外假定单源在两个候选点中等概率选一个并保持不动。给定布局后才用乘积结构。两光子判据、[固定入射数下的开口比较](../notes/aperture-shaping-and-resolution-criteria.md#two-incident-photons)和[固定分选器的偏移算例](../notes/aperture-shaping-and-resolution-criteria.md#alignment)均为 AI 推导。未在真实仪器上测量，也没有推及连续位置先验或同一时间模式内的多光子态。
