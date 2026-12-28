---
title: "优化与数值分析：模型保证如何变成可信计算？"
date: 2026-10-14
draft: false
tags: [optimization, numerical-analysis]
id: "aa55af3b-ba8a-486e-a14f-8731bdb6f611"
kind: map
maturity: developing
endorsement: ai-candidate
---

## Overview

这条路径回答两个相邻但独立的问题：参数改变后，精确优化模型的结论是否仍成立；在固定数学问题上，有限精度计算是否可信。组织方式与新解释均为 AI 候选，当前路径连接线性规划灵敏度、迭代收敛和数值误差，也用内存调度、整数投影与模型剪枝说明保证范围的变化。

## Prerequisites

需要矩阵乘法、逆与向量范数，理解线性约束和目标。进入 LP 分支还需了解基本/非基本变量、原始与对偶可行性；进入数值分支需了解可微映射和一阶展开。未掌握 LP 术语时，可先阅读数值笔记的标量例子，再回看矩阵例子。

## Reading

1. [问题敏感和算法不稳定怎样区分](../notes/numerical-conditioning-and-stability.md)：先固定问题、输入域、范数与允许扰动，通过三个反例建立条件数、前向/后向误差与残差的区别。
   接着看同页[固定注意力与输入表示](../notes/numerical-conditioning-and-stability.md#fixed-attention-and-input-rounding)：将原意图、已存输入与机器输出分开，理解移位避免溢出与恢复丢失键差的区别。再用[量化键的误差方向](../notes/numerical-conditioning-and-stability.md#key-error-direction)把两键算例推广到一个注意力头，比较同一大小的误差沿不同方向如何改变权重，以及何时会传到生成答案。
2. [右端同时变化时原基何时仍最优](../notes/lp-rhs-sensitivity-certificates.md)：再研究精确 LP 中固定矩阵/目标/基的证书，理解单项范围为何不能任意组合，以及充分区域之外为何仍可能可行。
   接着读[储能时间聚合](../notes/storage-time-aggregation-and-dual-values.md)。先看供给晚于负荷时平均为何失真，再看无自放电模型如何用块内两类恒定的最优对偶价值证明精确聚合，即使活跃约束不同也可能保住最优成本。再用[自放电算例](../notes/storage-time-aggregation-and-dual-values.md#self-discharge)考察所有供给都早于负荷的情形，计算只保留平均供给时无法消除的成本估计误差。最后看[容量不足时的交付量](../notes/storage-time-aggregation-and-dual-values.md#capacity-and-overflow)，理解为何要把各次超额折到同一时刻后取最大值。加入[中间需求](../notes/storage-time-aggregation-and-dual-values.md#intermediate-demand)后，还要检查逐时库存是否会跌到零以下。
3. [总分配与存活峰值](../notes/tensor-liveness-and-peak-memory.md)：固定计算图后比较执行顺序，再检查模型内最优证书与实际 wrapper/allocator 的一致性；需额外掌握有向无环图、依赖与存活期。接着读[训练激活压缩与换出](../notes/tensor-liveness-and-peak-memory.md#compression-and-offload)，理解表示改变时为何必须重新建模准入、传输与重算；再读[按需求重放和保存集合](../notes/tensor-liveness-and-peak-memory.md#demand-driven-replay)，共享上游使保存收益不相加，有限候选前沿上的DP不证明全局Pareto最优。
4. [剪枝与修复的复合目标](../notes/depth-pruning-and-repair.md)：改变允许变换后重新定义目标、搜索空间和实现开销；精确枚举仅消除该空间的搜索遗漏，不保证独立任务质量。前置为[Transformer完整生成链](../notes/transformer-generation.md)中的层结构，以及校准/测试的区别。
5. [可行性泵与连续投影](../notes/feasibility-pump-and-continuous-projection.md)：在LP证书之后理解连续松弛、舍入与整数外循环，分开单次凸投影收敛、首个整数可行解和原MILP最优性，再检查GPU表示与计时边界。
   熟悉凸性、梯度与欧氏投影后，另读[投影梯度的同半径降幅](../notes/projected-gradient-same-radius.md)。先分清净位移和路径长度，再用单步配方与二维取等例理解球内比较为何不依赖全局最小值。这里的投影作用于一次梯度更新，与可行性泵的绝对距离子问题有不同的假设。
6. [双块 ADMM 的乘子步长](../notes/two-block-admm-multiplier-step.md)另开连续优化迭代分支。先分开罚参数、两块更新和乘子反馈，再读约束像中的能量证书与投影周期。用[十二周期的有限值反例](../notes/two-block-admm-multiplier-step.md#short-polyhedral-cycle)检验两个子步的次梯度，说明目标达到最优值仍需检查可行性。接着读[六步轨迹的条件](../notes/two-block-admm-multiplier-step.md#six-step-geometry)，比较保留函数、只保留点列和另选五维点列时的步长范围。再读[独立上界见证](../notes/two-block-admm-multiplier-step.md#independent-upper-witness)，理解循环对称、投影法向条件和有理区间怎样验证一个反例，仍与一般收敛下界分开。这一精确算术反例可和第一步的机器误差比较。
7. 回到应用时分别列出“模型假设/可行性证书”和“实际误差/测量证据”，检查两层都有哪些缺口。这些分支尚未建立具体系统中的联合保证。

[机器舍入与执行边界](../notes/kv-cache-mechanism.md#rounding-and-execution)为数值分支增加工程实例：固定批次下保留归约与舍入，和容量变化后的重新分组分别验证；不能用若干请求bit相同替代普遍稳定性证明。

[精确求和与布局变化](../notes/certified-summation-and-layout-invariance.md)接在数值误差分支之后：先固定量化项，再核中间和证书、跨设备精确合并和最后舍入。它补充允许归约树变化的条件，不由逐位一致推出未量化目标的误差或训练质量。

## Connections

与[存储与服务](storage-and-serving.md)的联系是建模启发：费用回本、可行迁移和计算证书各有条件。整数副本、时变约束与协议执行不自动符合 LP 右端扰动模型。

与 [KV 优化](../notes/kv-cache-optimization.md)的联系是待验证的数值分析方向：容量或字节减少与输出误差需要分别评估。局部连续敏感性不直接推广到状态删除、采样与整段生成。

内存调度与 [KV 驻留](../notes/kv-cache-optimization.md#residency-and-accessibility)都需明确对象寿命和容量计费，但单次图内 root 与跨调用可重建 session 不等价；最优逻辑峰也不保证更低物理显存或时延。

[天文观测推断](astronomy-and-observational-inference.md)提供互补例子：共同距离标尺可由比例参数抵消，拟合残差不能独立识别绝对尺度；这不等于条件数大或算法不稳定。先分开可识别性与固定问题的计算误差，再判断各需什么证据。

[晶体结构推断](crystallography-and-structural-inference.md)提供可识别性的互补问题：相同理想反射位置可对应不同胞内排列；额外信息不足不等于数值不稳定，精确求解也不会自动补回缺失信息。

[酶动力学的准稳态识别](../notes/enzyme-quasi-steady-state-and-identifiability.md)补充另一种缺口：两组不同结合/解离速率可以给出相同约化饱和曲线。提高数值精度不能在该观测层面区分它们，需要瞬态等额外观测；这是可识别性的方法联系，与ADMM收敛或机器稳定性没有等价关系。

[下界全频证书](../notes/two-block-admm-multiplier-step.md#independent-lower-certificate)接在上界见证之后：通过零频因子消除、Hermitian主子式与精确Bernstein区间树，分开全频代数条件和实际初始化轨道的解析桥梁。独立通过的局部证书没有替代其余步长段与完整定理复核。

[输出分区与forward保证](../notes/certified-summation-and-layout-invariance.md#output-partitions-and-forward-guarantees)补充归约布局路线：能消除的部分求和先消除，必须合并的部分固定项与尺度，再把逐位一致和接近参照分别验收。

[有限记忆core证书](../notes/two-block-admm-multiplier-step.md#independent-core-certificate)接在近端点全频证书之后：下降与状态下界必须分别成立，八端点的精确LDL复算仅覆盖core四段[1.5,1.885]，其后读[原子步可解性与小步长桥梁](../notes/two-block-admm-multiplier-step.md#attainment-and-small-step-bridge)：12-15已核先行定理在像空间单位算子下的适用条件，原变量子步取得最小值仍须单独保证。完整近端点解析桥梁继续开放。

[同一数值计划与跨厂商前向](../notes/certified-summation-and-layout-invariance.md#logical-plan-and-cross-vendor-forward)接在布局保证之后：先固定每个 tier 的算术对象，再把绝对位置的随机选择、投机提交和执行检查接起来。逐位相同可与明确近似并存，不能把同 checkpoint 等同原生 BF16 bits。

## Questions

[基础模型与真实负载的差距](../questions/foundations-validation.md)包含固定切片的状态扰动与高精度参考检验，仍 open。LP 分支尚需选择仅右端改变的真实应用，并检查退化/近奇异基的计算误差；没有应用数据时不宣称证书已落地。

[返回主题地图](../maps/_index.md)。

## Cross-platform-selection

[AF3 的同种子跨平台测量](../notes/numerical-conditioning-and-stability.md#af3-cross-platform-selection)接在两键算子之后：先固定模型、输入与每 seed 的候选集合，再以同平台重编译作对照，分开连续坐标差、top1 身份变化和阈值成功。它提供作者实测而非本库复现，不能由可重复性推出质量或一般稳定性。

接着读[近并列与输出约定](../notes/numerical-conditioning-and-stability.md#near-ties-and-output-contracts)：固定模型之后还须固定返回单一候选还是集合。圆整或扩大候选集可以改变表面一致性，统计分母也随指标改变，不能用后处理一致替代数值误差或成功质量检验。

[配对原件与条件成功](../notes/numerical-conditioning-and-stability.md#paired-artifact-and-conditional-success)接在近并列规则之后：沿冻结身份重算300配对，区分原成功翻转、留下的单候选与改为多候选的排除组。派生表/哈希链相合不等于重新计算原结构质量或运行模型。
