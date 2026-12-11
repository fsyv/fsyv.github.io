---
title: "进化与选择：贡献重加权和传递改变"
date: 2026-12-01
draft: false
tags: [evolution, selection]
id: "dc2eca3e-e14f-41ee-ae0b-db29d7526aa8"
kind: map
maturity: developing
endorsement: ai-candidate
---

## Overview

本图从进化生物学自身的问题进入：两代群体的性状均值改变，究竟来自谁留下更多后代，还是后代的性状本身改变？当前分支是谱系映射、贡献重加权与传递改变、均值抵消，以及恒等式对预测和因果解释的边界。组织与理解为AI候选，范围限Price两篇原文的指定部分，不构成完整进化遗传学课程。

## Prerequisites

需要加权平均、总体协方差和亲本—后代关系。先固定总体、代际边界与后代归属，再解释“贡献”；本轮教学采用封闭总体、无性繁殖和离散世代，有性繁殖和迁入须另定义权重。

## Reading

1. [总体与谱系映射](../notes/selection-covariance-and-transmission.md#question-and-mapping)：先界定每个后代属于谁，以及哪些变化被计入。
2. [均值变化的两项分解](../notes/selection-covariance-and-transmission.md#decomposition)：插入保持亲本性状的重加权均值，理解协方差项和后代加权传递项为何分开。
3. [两项抵消的精确例](../notes/selection-covariance-and-transmission.md#cancellation-example)：在总体均值不变时，检查贡献与性状分布仍怎样改变。
4. [预测与因果边界](../notes/selection-covariance-and-transmission.md#prediction-and-causality)：分开恒等记账、过程模型与干预识别。[来源页](../sources/price-selection-covariance.md)保留原页公式和未读范围。

## Connections

[遗传与实验识别](molecular-genetics-and-experimental-inference.md)研究复制材料怎样分给后代、选择前是否已有可遗传存活倾向。它提供谱系和传递机制的实验问题，本图则在映射已定义后分解代际均值；两者互补，代数分解不能替代原实验的竞争机制检验。

## Questions

什么公开谱系数据能同时记录亲本性状、后代数与对应后代性状，分别测两项而非只报告均值？有性繁殖中如何分摊贡献，迁入或重叠世代怎样改变映射？群内/群间分解与可干预的选择机制之间还缺哪些证据？本轮未建立真实机制，2026-12-22优先回访可归属的谱系与传递原件。

[返回主题地图](_index.md) · [返回知识库入口](../_index.md)。
