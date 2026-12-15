---
title: "电化学与储能：可逆反应、界面与器件能量"
date: 2026-12-04
draft: false
tags: [electrochemistry, batteries, energy]
id: "29bea5d3-4fdf-4100-a849-cd1846891fd2"
kind: map
maturity: developing
endorsement: ai-candidate
---

## Overview

这条路径先研究电化学自身的问题：化学反应怎样经由分离的离子与电子通路做电功，可逆宿主为何仍需两极及电解质共同相容，材料理论能量怎样变成完整器件的可用能量。当前依据两份2019讲演的指定部分建立候选路径，不是现代电池综述。

## Core-questions

- 电解质传导离子、电子走外电路，各自承担什么功能？
- 宿主可逆嵌入怎样与两极电位、可循环锂范围配套？
- 热力学稳定窗口与界面膜提供的动力学稳定为何不同？
- 材料、全电芯与充放电效率的分母如何分别核对？

## Prerequisites

需要电荷、电压、功和能量的单位，区分离子与电子，知道晶体宿主由原子排列构成。涉及电芯设计时还需固定放电方向，区分相对于金属锂的半电池电位与完整电池端电压；本路径不要求先掌握完整能带理论。

## Reading

1. 先读[离子与电子通路](../notes/intercalation-voltage-and-cell-energy.md#ion-and-electron-paths)，理解外电路做功与可逆宿主分别解决什么问题。
2. 接着读[电位及界面相容性](../notes/intercalation-voltage-and-cell-energy.md#voltage-and-interface-compatibility)，把更高正极电位、更换负极和电解质反应放在同一个全电池问题中。
3. 再读[电芯能量与分母](../notes/intercalation-voltage-and-cell-energy.md#energy-and-denominators)，用端电压积分和Table2辨认材料理论量、完整器件量及往返效率。
4. 按[两讲演来源](../sources/goodenough-whittingham-battery-lectures-2019.md)核原页码、图表脚注与未读范围。不能以发现者回顾代替原始循环记录。

传输、材料结构、电极配对、界面动力学和器件计量是相互依赖的分支，先共用一篇完整解释，不按单个材料重复建笔记。

## Connections

[晶体学与结构推断](crystallography-and-structural-inference.md)提供宿主结构的观测方法。结构可逆不自动给出电位、界面稳定或寿命，衍射和电化学测试承担互补证据义务；当前没有跨学科数学等价。

## Open-questions

对同一个完整电芯，若固定组成质量、倍率、温度、截止电压及循环序号，哪些因素改变可输出电荷，哪些改变电压，哪些只增加分母？界面膜何时持续保护，何时继续消耗可循环锂？当前缺原始放电与循环记录及完整组成清单，2026-12-25凭明确对象回访。

[返回主题地图](_index.md)。
