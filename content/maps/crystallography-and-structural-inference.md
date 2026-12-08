---
title: "晶体学与结构推断：反射位置、强度与可识别性"
date: 2026-11-04
draft: false
tags: [crystallography, inverse-problems]
id: "05419ae3-04e4-405a-b0ea-ac767a3906f4"
kind: map
maturity: developing
endorsement: ai-candidate
---

## Overview

这条路径研究重复原子排列怎样约束X射线散射，以及位置和强度分别能识别什么。当前从Bragg的历史论证和理想周期算例出发，区分晶面间距、晶胞内部排列与唯一反演。组织与推导为AI候选，未建立真实材料的完整结构求解流程。

## Prerequisites

需理解波长、相位、光程差和复数模平方。先能解释为什么相差整数波长的两条波相长，再进入多中心振幅；角度必须区分对晶面、对法线及入射/散射夹角。

## Reading

按[衍射几何与结构推断](../notes/bragg-diffraction-and-structural-inference.md)的顺序阅读：

1. 用相邻晶面的光程差理解Bragg关系，再固定波长和级次推晶面间距。
2. 区分面间距与任意原子距离、周期允许反射与单元内抵消。
3. 在同周期双中心模型中先加振幅，再计算两级强度，理解峰位之外新增了什么信息。
4. 用实振幅镜像不变反例检查唯一性，再读[异常散射与成对反射](../notes/bragg-diffraction-and-structural-inference.md#anomalous-scattering-and-inversion-pairs)，理解复因子怎样允许反演不对称，以及平均化为何会丢掉信号。
5. 在反演畴模型中分开比例、配对差和估计不确定度，再读[实际配对与固定模型拟合](../notes/bragg-diffraction-and-structural-inference.md#paired-data-and-weighted-fit)：先辨认不含畴比例的平均通道，再用商通道估计；固定参数的条件误差与联合精修另验。

[1922讲座来源](../sources/bragg-crystal-diffraction-1922.md)列实际页码与历史近似，不能把奖年或历史振幅模型当现代实验条件。

## Connections

[地球物理反演](geophysics-and-inverse-evidence.md)与[分子遗传实验识别](molecular-genetics-and-experimental-inference.md)提供方法类比：相同观测摘要可对应不同机制，追加观测须给出可区分的预测。磁异常、密度分布与X射线振幅的物理模型不同，未证明数学等价。

[数值分析](optimization-and-numerics.md)提供互补边界：结构尚不可识别和已固定问题的计算不稳定不同，小残差或精确计算不能自动补回缺失信息。

[波动光学与成像](wave-optics-and-imaging.md)延伸振幅与强度的前置方法：孔径内相干场先加再平方，独立发光线则按强度相加。两者的相干条件不同，双线分辨判据不替代晶体结构识别。

[电化学与储能](electrochemistry-and-energy-storage.md)提供结构测试的器件边界：可逆嵌入需要关注宿主排列，但结构恢复不足以证明电位、界面或循环寿命。两条路径的测量互补，不能只凭衍射给出完整电芯保证。

## Open

真实强度中的散射因子、热运动、吸收与多重散射怎样改变简化模型？哪些追加观测或先验能打破同强度结构的歧义？2026-11-25 的[强度商原文](../sources/parsons-flack-wagner-absolute-structure-2013.md)补上异常散射与反演畴精修的条件证据；完整结构唯一性仍未解决。2026-12-09 已打开指定补充成员并完成近似条件拟合，尚未重建从 FCF 到最终 284 条商的筛除链，未运行联合精修。2026-12-16 仅在同处理阶段的反射—商—筛除—协方差可绑定时推进。

[返回地图入口](_index.md)。
