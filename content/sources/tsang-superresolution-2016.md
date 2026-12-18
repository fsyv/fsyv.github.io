---
title: "Tsang、Nair 与 Lu 的非相干双源估计及空间模式测量"
date: 2026-12-16
draft: false
tags: [wave-optics, imaging, estimation]
id: "e5fd4438-fb25-4fb0-847e-5a2dc9cd41b4"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
---

## Identity

Mankei Tsang、Ranjith Nair、Xiao-Ming Lu，*Quantum Theory of Superresolution for Two Incoherent Optical Point Sources*，[Physical Review X 6, 031033](https://doi.org/10.1103/PhysRevX.6.031033)，2016-08-29 发表。[arXiv:1511.00552](https://arxiv.org/abs/1511.00552) 的 v1、v2、v3 分别提交于 2015-11-02、2016-05-05、2016-08-29。此处按期刊版定位。

## Evidence

2026-12-16 增读[期刊 PDF](https://journals.aps.org/prx/pdf/10.1103/PhysRevX.6.031033) 的以下部分。

- 031033-2 页 §II 式 (2.1)–(2.4) 给出两个独立非相干点源的弱光模型。条件于探测到一个光子，两来源按权重混合。相互独立的来源不先相加振幅。
- 031033-3 页 §III 式 (3.1)–(3.4)、(3.6)、(3.7)、(3.9) 区分直接成像的位置采样和所估参数的信息。论文讨论位置与间距的估计精度。
- 031033-7 页 §VI 式 (6.1)–(6.2) 和图 9 图注引入二元空间模式分选。分别检测居中点扩散函数对应的模式与其正交余空间，平移后与居中模式的重叠决定落入该模式的概率。

## Scope

[一源和两源的判决算例](../notes/aperture-shaping-and-resolution-criteria.md#one-versus-two)采用这种测量，再按 [Lu 等的检测问题](lu-one-versus-two-2018.md)计算误判概率。估计间距与判定源数的损失函数不同。算例的遮挡比例、两区边界和预算比较均由 AI 指定。未通读附录或独立核验完整量子估计界，未进行仪器实验。
