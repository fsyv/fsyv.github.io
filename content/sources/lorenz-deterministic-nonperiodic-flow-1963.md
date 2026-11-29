---
title: "Lorenz 1963：非周期流、数值轨道与理想化返回图"
date: 2026-11-30
draft: false
tags: [dynamics, prediction, papers]
id: "dde07e95-d87c-4d53-859f-81094f17127f"
kind: source
maturity: seed
endorsement: not-applicable
read_status: partial
---

## Identity

- 作者：Edward N. Lorenz。
- 标题：*Deterministic Nonperiodic Flow*，*Journal of the Atmospheric Sciences* 20(2), 130–141，1963-03-01。
- Canonical DOI：`10.1175/1520-0469(1963)020<0130:dnf>2.0.co;2`；[出版元数据](https://journals.ametsoc.org/view/journals/atsc/20/2/1520-0469_1963_020_0130_dnf_2_0_co_2.xml)。
- 实际阅读：[UVM 大学原刊扫描镜像](https://cdanfort.w3.uvm.edu/research/lorenz-1963.pdf)，2026-11-30。11-23 仅由 Sol 题录/片段初筛，本日为旧资料首次指定深读，不是新发表。

## Reading-and-evidence

使用 PDFKit 与 Vision 内存 OCR 阅读印刷134–141页。公式/表列部分存在坏字，没有采用未核条目；没有把网页截图工具未返回可见像素记为视觉核图。指定范围为：

- p.134/§4：固定有限位数的有限状态确定性数值轨道最终重复。
- pp.135–136/§6、式30–31：小体积指数收缩，不等于缩为一点；p.136 将线性理论限于扰动仍小时。
- pp.136–138/§7 与 Figures 1–4 图注：参数、步长和初态设置，有限轨迹的极大值与经验返回图。
- p.139/式35、Figure 5 对应文字：理想化 tent 返回映射，不是原 ODE 的精确归约。
- p.140：小差异翻倍的讨论，并承认有限数值结果的非周期推断不是数学证明。
- p.141：没有给真实大气的预测期限。

[MIT 入口](https://wind.mit.edu/~emanuel/Lorenz/EdLorenz/Deterministic_63.pdf)在网页工具识别为12页，但本机读取返回非 PDF；截图未获得可见像素。本次未读取前半130–133页，不称通读或原模型完整推导复核。

## Support-and-limits

支持[确定性与预测期限](../notes/deterministic-chaos-and-prediction-horizons.md)中耗散、方向增长、有限计算和理想化误差放大的区分。初值误差为二的负幂的算例是 AI 新构造，由研究员与主控以精确分数独立核对，不是论文轨迹重现、原 ODE 的 Lyapunov 指数测量或真实天气期限。

研究价值中、启发价值高；指定原文和条件算例可核，原 ODE 全局性质及现实预测未验，整体可靠性中。
