---
title: "生态与动力学：持续性、扰动与临界转变"
date: 2026-10-15
draft: false
tags: [ecology, dynamics]
id: "e924b45f-3fe9-40df-9dc9-ae4bc43200f3"
kind: map
maturity: developing
endorsement: ai-candidate
---

## Overview

生态学首先要解释系统自身：种群数量波动时，系统关系如何持续；什么扰动会改变长期状态；跃迁前能观察到什么？本图以局部恢复、吸引域和扰动过程为三条分析线，进入临界减速与预警条件。当前包含两篇理论资料的部分读取、受控酵母实验主文/2015后续方法、限定模型计算和教学推导，另设物候分支，讨论越冬后的萌芽时间。阅读路径及解释均为 AI 候选。

## Questions

- 返回某一平衡的速度，与仍保持原系统关系的能力有什么区别？Holling 与后续预警文献怎样使用 resilience？
- 相同瞬时扰动为何对两个恢复速度不同的系统有不同后果？方向、持续时间与发生概率怎样改变问题？
- 自相关或方差变化何时提示临界减速，何时只是噪声、采样或外力改变？

## Prerequisites

先理解状态变量、平衡、导数符号及随机变量的方差。局部线性化解释小偏移的恢复；吸引域解释有限偏移的长期去向；两者作用范围不同。AR(1) 部分还需独立噪声与平稳方差的基本概念，不能用一个公式替代对真实观测过程的识别。

## Reading

1. 从[生态恢复与预警](../notes/ecological-resilience-and-early-warning.md)的 Question/Terms-and-mechanisms 开始，理解生态学自身的持续性问题及术语差异。
2. 继续该笔记 Local-and-finite-disturbance：用有明确扰动方向和单位的教学反例区分局部恢复与吸引域边界，再加入扰动过程。
3. 再读 Critical-slowing-down/Boundaries-and-open-questions：先列局部指数恢复、噪声和采样假设，再解释自相关/方差及误报漏报。不要把任意突变都当作同一种分岔。
4. 再读[受控酵母与采样设计](../notes/ecological-resilience-and-early-warning.md#controlled-yeast-and-sampling)：把固定点定位、持续盐冲击及平行种群相关分开，理解相关时标为何不是预警提前量。原数据/补充未读，不把原报告当本库复现。
5. 再读[驱动路径与扰动单位](../notes/ecological-resilience-and-early-warning.md#driver-paths-and-disturbance-units)：将两组固定驱动实验与联合模型分开，比较绝对/比例密度损失，理解恢复更快为何不自动排序同一有限容限。
6. 对照[合并来源记录](../sources/ecological-resilience-foundations.md)，按 Holling 的定义/吸引域、Scheffer 等的预警和 Dai 等的受控实验分支回查证据位置。来源记录明确未读部分，不能由“经典”推断全部结论已核验。

## Branches

持续性分支关注系统关系及有限扰动；动力学分支关注局部恢复与全局状态结构；观测分支关注统计量如何反映机制。这三条线共享一篇完整解释，后续有生态数据或新问题再决定是否拆分，避免按文献数量复制知识。

## Phenology

物候学关心萌芽等季节性事件何时发生。这个分支可以独立阅读，只需了解温差、平均速度和分组均值。先用[耐寒起点和失去耐寒的速率](../notes/budbreak-and-cold-hardiness.md#starting-point-and-rate)解释相同萌芽天数怎样来自不同过程，再对照[葡萄品种与处理](../notes/budbreak-and-cold-hardiness.md#cultivar-and-treatment)，判断总趋势能否给同一品种的处理排序。回到[斜率的含义](../notes/budbreak-and-cold-hardiness.md#what-the-slope-measures)，追问转暖后的连续测量能否单独识别对温暖的响应。这里关注到达萌芽阶段所需的时间，和临界转变预警中的局部恢复率要分开。

## Connections

[存储与服务地图](storage-and-serving.md)中的修复速度、共同故障结构和时延评价可以提供结构类比，但生态局部恢复未证明等价于修复率，吸引域边界也未证明等价于数据丢失阈值。[SLO 解释](../notes/storage-latency-and-slo.md)与本主题共同强调评价对象及外部驱动；服务时限不从生态预警公式推出。

映射必须补齐状态、反馈、控制、扰动和目标集合。人工修复、离散重配置与任务时限可能破坏自治连续系统假设；生态时变/空间系统也不能一律用静态势阱。当前无数学等价或跨系统经验关系。

[流体力学地图](fluid-mechanics-and-dynamic-similarity.md)提供结构类比：相似参数与入口扰动必须分开，染料混匀后还可能失去对下游状态的辨识能力。该联系帮助检查观测判据，未建立生态吸引域、分岔或预警量与管流的映射。

[服务会话的缓存反馈](../notes/session-cache-pressure-and-metastability.md)提供有限扰动后持续退化的结构类比：延迟改变会话寿命与后续成本。计算服务的会话人口、流量和缓存不等于生态状态或资源，不搬用阈值，也不构成数学等价。

## Open-questions

[形态发生与空间动力学](morphogenesis-and-spatial-dynamics.md)增加一个稳定性维度：孤立或均匀扰动稳定，不代表非均匀空间模态稳定。其[两细胞反例](../notes/diffusion-driven-pattern-instability.md)复用局部线性化方法，但并非本图生态系统的已验证机制，亦不把空间失稳等同于有限扰动越过吸引域。

噪声强度、采样与控制参数同时变化时，哪些观测或扰动实验能区分恢复变慢与驱动变化？问题保留在[完整解释](../notes/ecological-resilience-and-early-warning.md)；已有受控实验主文，尚无本库原数据复算、误报率或提前量验证，不能标记已解决。潜在存储映射也只作待检验方向，不另建同义问题。

[返回地图入口](_index.md)。

2026-12-10新增2015指定主文/补充及模型计算路径；恢复率的每日映射斜率与绝对固定点距离分开估计，动态自相关不显著和原数据缺口保留。2026-12-17优先匹配可读原数据与扰动单位，不以新模型替代2012数据复算。
