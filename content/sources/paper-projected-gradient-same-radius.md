---
title: "Wei、Zhu 与 Xia 提出的投影梯度同半径降幅保证"
date: 2026-12-22
draft: false
tags: [optimization, convex-optimization, projected-gradient]
id: "4d8fb427-3da0-48c9-bb69-b41aa4a46291"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
math: true
---

## Identity

Yinlu Wei、Zhihan Zhu、Yong Xia，*A Same-Radius Guarantee for Projected Gradient Descent in Convex Optimization*，2026，[arXiv:2612.29890v1](https://arxiv.org/abs/2612.29890v1)。首提 2026-12-18 02:17:48 UTC，12 月 21 日在 math.OC 公告。12 月 22 日读 [v1 PDF](https://arxiv.org/pdf/2612.29890v1) 以下部分，编号按 PDF。

## Evidence

第 3–4 页 §2.1 定理 1、命题 1 及式 (2.1)–(2.5) 给出比较对象、条件与最优统一因子。目标凸、可微，梯度在全空间全局 $L$-Lipschitz，从非空闭凸集内开始，以 $1/L$ 为固定步长作精确欧氏投影。定理逐步比较当前降幅与相同净位移半径内的最大可行降幅。命题 1 还允许缩短最后一步，笔记只取全部为完整步长的情形。

第 6 页 §2.3 式 (2.7)–(2.10) 在二维凸二次函数上构造等号，令球约束的乘子取 $c^3+c^2+c=1$ 的正根，说明对全部步数通用的因子不能再提高。笔记以二分法复算参数、两个半径和两种降幅。该例在整个平面上无下界。

第 8–10 页 §3 导言、式 (3.2)–(3.3)、§3.1 引理 1 至式 (3.5) 及其后的投影处理，说明单步的插值权重、配方与法向量项。多步改用共同的比较点，须另行处理加权后的剩余项。

## Support-and-limits

[投影梯度的同半径比较](../notes/projected-gradient-same-radius.md)据此区分净位移、实际路径长度与全局最优差距。多步保证按作者定理陈述，未独立复核 §§3.2–3.5 及附录的完整证明。未据此推断近似投影、非光滑目标或机器舍入下的相同保证。
