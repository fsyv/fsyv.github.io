---
title: "Tao 的乘子松弛 ADMM 短周期反例"
date: 2026-12-16
draft: false
tags: [optimization, admm, convex-analysis]
id: "81a2ac19-845f-4fcd-b9a2-9252d6c50b40"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
math: true
---

## Identity

Min Tao，*Short periodic counterexamples for multiplier-relaxed ADMM*，[arXiv:2612.20876v1](https://arxiv.org/abs/2612.20876v1)，2026-12-13T15:32:36Z 首次提交，12 月 15 日公告。2026-12-16 按 v1 阅读。

## Evidence

[预印本 PDF](https://arxiv.org/pdf/2612.20876v1) 第 2–5 页 §§2–3 的迭代式 (2.3)、(2.5)、Theorem 2.2 与有限凸插值方法，规定了乘子的负号和两次更新使用的新旧变量。第 8–11 页 §§5–7 的式 (5.1)–(5.13) 及 Corollary 6.1 给出同一对目标、依赖步长的乘子初值、精确十二周期与罚参数缩放。第 14–15 页附录 C、D 的正定性证明与表 2、式 (D1)–(D2) 支持下述代数核验。另一组六周期只读定理陈述，未核 §4、附录 A–B，也未重做搜索过程。

## Exact-data

为复核[十二周期](../notes/two-block-admm-multiplier-step.md#short-polyhedral-cycle)的所有内积，只需式 (5.1) 的三行整数。按从左到右的顺序构造三个十二阶矩阵 $A,B,C$ ，分别以对应行为首行，每一行是上一行向右循环移一格。

~~~text
A    178   -97   119   -63     6   -28   -51   -28     6   -63   119   -97
B    864  -342   705  -202   181  -202  -185  -340   -23  -477   501  -480
C   4822 -1352  3331 -1860   370 -2349 -1101 -2349   370 -1860  3331 -1352
~~~

将这三块组成 Gram 矩阵 $M=\begin{pmatrix} A&B\\ B^\top&C\end{pmatrix}$ 。取正定平方根 $R=M^{1/2}$ ，它的前十二列为 $y_i$ ，后十二列为 $z_i$ 。计算时直接把向量表示为相对于 $R$ 各列的系数。若两个系数列是 $u,v$ ，其内积就是 $u^\top Mv$ 。例如 $q_1=(9z_1+10z_2)/19$ ，故 $19\langle q_1,y_1\rangle=9\cdot864+10(-342)=4356$ 。把第二个向量换为 $y_1-y_2$ ，得到 $9(864+480)+10(-342-864)=36$ ，对应表 2 第一个位移的第三列。

本次分别采用 Bareiss 整数消元和有理 $LDL^\top$ 分解，24 个顺序主子式及对应主元均正，行列式为 $48285520249670685575289$ 。两路计算都使用原矩阵，不依赖浮点平方根。下表按原表 2 的列序汇总式 (D1) 的四种正余量，前两列取第一块差 $\Delta x=x_i-x_j$ ，后两列取第二块差 $\Delta y=y_i-y_j$ 。与原点比较时直接取 $\Delta x=x_i,\ \Delta y=y_i$ 。

| 比较范围 | $361\langle p_i,\Delta x\rangle$ | $19\langle z_i,\Delta x\rangle$ | $19\langle q_i,\Delta y\rangle$ | $\langle z_i,\Delta y\rangle$ |
| --- | ---: | ---: | ---: | ---: |
| 所有不同点间各列最小值 | 145 | 2933 | 31 | 159 |
| 与原点比较 | 184291 | 45324 | 4356 | 864 |

十二个起点各有十一个异点和一个原点，共检查 $12\times12\times4=576$ 项，均严格为正。循环移位只保留十一种非零位移，逐行结果与表 2 及原点式 (D2) 一致。独立核验限于这组精确代数条件和轨道代入，没有运行作者代码或重新求解统一收敛端点。
