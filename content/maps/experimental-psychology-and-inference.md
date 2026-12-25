---
title: "实验心理学：任务与对照怎样约束机制解释？"
date: 2026-10-23
draft: false
tags: [experimental-psychology, experimental-inference]
id: "647a28ae-f9b3-4af2-ab0c-3674d64b0244"
kind: map
maturity: developing
endorsement: ai-candidate
---

## Overview

本路径从实验心理学自身的问题进入：当同一刺激包含冲突信息时，任务、练习与测量怎样改变可观察反应？路径包含 Stroop 的冲突、两色同键与一条独立的语音知觉分支，检验音位标签能解释多少辨别表现。组织与解释均为 AI 候选。

## Core-questions

什么是任务相关维度？干扰量相对哪种基线定义？错误惩罚与整表完成时间能测到什么？练习前后变化还需要哪些对照才能识别机制？用单音标签概率预测声音匹配时，怎样发现类别之外的信息？

## Prerequisites

只需理解平均、差值、任务指令与对照；先区分刺激维度、要求的反应、实际计分单位，不需要预先接受自动化解释。

## Reading

沿 [Stroop 干扰的完整解释](../notes/stroop-interference-and-experimental-controls.md)阅读：

1. 先定义读词与报色，同一彩词在不同任务下有不同正确答案。
2. 再比较黑字/异色读字及色块/冲突报色，分别保留样本与计分。
3. 接着看练习日程和 50 项均值，分开描述性缩差与有对照的因果估计。
4. 辨认历史实验的习惯解释和仍未排除的竞争机制。
5. 再读[两色同键实验](../notes/stroop-interference-and-experimental-controls.md#two-to-one-mapping)。先看映射如何让不同颜色指向相同反应，再看试次配比怎样去掉词对正确键的预测，最后判断中性基线能识别哪一种差。

[1935 年来源](../sources/stroop-interference-1935.md)记录整表计分和样本流转。[2014 年来源](../sources/paper-stroop-two-to-one-mapping.md)定位逐试次反应时、条件概率和贝叶斯比较。两种计量各自依赖任务。

## Speech-perception

[音位标注与 ABX 匹配](../notes/phoneme-labels-and-abx-discrimination.md)可独立阅读。先看等步距的合成刺激在边界内外怎样变化，再从单音标注概率建立 ABX 预测，最后用真实匹配结果检验只经过类别的解释。[1957 年原件与勘误位置](../sources/liberman-phoneme-boundary-1957.md)保留两种任务的试次条件。

再读[词首塞音的起声时间](../notes/phoneme-labels-and-abx-discrimination.md#voice-onset-time)，先比较两组听者怎样给同样的时间值分类，再把个体辨别曲线的横坐标还原成两段声音。最后[按三选一规则另算预测](../notes/phoneme-labels-and-abx-discrimination.md#oddity-from-labels)，看判断所需的标签概率和试次配比是否齐备。

## Connections

与 [分子遗传实验识别](molecular-genetics-and-experimental-inference.md)只有结构类比：单一模型与观察相容仍需替代预测和追加对照，不是同一物理机制或数学模型。与 [知识实践](knowledge-practice.md)仅有尚待验证的设计关系：评价解释组织时，同时看用时、遗漏与顺序熟悉，不能用本实验替代读者研究。

[嗅觉组合与投射](sensory-neuroscience-and-coding.md)提供跨层的结构类比：受体响应和神经连接保留了哪些刺激差异，仍需独立任务与行为读出才能讨论知觉。它没有把细胞活动等同于人的判断。

[房间声学](room-acoustics.md)给出传到各测点的声音怎样变化。若要把反射能量的差异和人的听辨联系起来，须另外设计听者任务。音位实验提供设计上的参照，无法直接推断房间听感。

## Open

下一步比较修改版同键设计，检查语义竞争、按键促进和词项预测分别如何变化。样本层速度与准确性取舍以及反应方式仍是外推边界。语音分支已有跨母语的汇总标注比较。仍待取得个体逐刺激概率和三选一试次记录，并用匹配的非语音刺激区分类别形成与额外声学线索。

[返回地图入口](_index.md)。
