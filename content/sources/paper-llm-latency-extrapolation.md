---
title: "推理时延估计的单点缩放与缓存配置对照"
date: 2026-12-17
draft: false
tags: [inference, latency, measurement]
id: "c7b243bf-d118-4002-9105-fadad00fa5d1"
kind: source
maturity: seed
endorsement: not-applicable
read_status: partial
---

## Identity

Yasmin Moslem、John D. Kelleher，*Estimating LLM Serving Latency Near and Beyond the Training Data*。[arXiv:2612.25078v1](https://arxiv.org/abs/2612.25078v1) 于 2026-12-15T18:38:29Z 首次提交，12 月 16 日公告。12 月 17 日读[预印本](https://arxiv.org/pdf/2612.25078v1)第 3–4 节有关协议和式 (1) 的段落、第 5.5 节、附录 A 第 27–28 页表 17 及说明、附录 D 第 33–34 页表 26–27 及相邻正文。

## Evidence

第 4 节与附录 A 界定留出负载。第 5 批 SGLang 沿用第 3 批的设计。按标称输入长度、输出长度、并发上限列举，单点缩放用 1k/1k/8，双点法另用 8k/1k/64。算分排除这两个点，各模型留下 1k/1k/1、1k/1k/64、8k/1k/2、8k/1k/16、1k/8k/8。标称长度不等于逐请求实长。

第 8 页第 4.2 节式 (1) 下方给出每步预填次数，等于运行批量除以输出长度。把式中各效率设为 1、额外开销归零，即得未拟合的 Roofline 估计。第 4.3 节另述单点缩放。附录 D 表 26–27 的 Roofline TPOT 行或列给出相应结果。四模型共 20 次运行，目标为每次运行的逐输出词元生成时间中位数。绝对百分误差的中位数由 29.3% 变为 4.2%。按模型分组的结果见[校准与容量](../notes/storage-latency-and-slo.md#single-point-calibration)。文中另名为 calibrated roofline 的拟合器未与此方法合并。

附录 A 表 17 的 Gemma 4 额外对照发生在第 5 批打分之后。关闭和开启 radix 缓存时，全注意力容量分别为 23,745 和 102,835 个词元。未缩放的 Roofline 误差分别为 54.8% 与 17.7%，单点缩放后分别为 47.9% 与 19.6%。这里比较估计误差，所列百分比没有给出开关前后的吞吐或时延增益。

## Limits

该预印本报告的分配规则与可用批量支持机制解释。没有隔离开关涉及的全部行为，未独立查验引擎实现、原始日志或重跑 H100，不以事后对照替换正式批次分数。
