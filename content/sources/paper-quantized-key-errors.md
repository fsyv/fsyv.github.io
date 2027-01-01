---
title: "Song 等 2026：键量化误差的方向与单层精度分配"
date: 2026-12-25
draft: false
tags: [attention, kv-cache, quantization, numerical-analysis]
id: "e41f9979-0848-46aa-be5e-d80af762d546"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
---

## Identity

Wei Song、Hongzhe Zhang、Yanming Zhu、Hui Tian、Jie Hao、Yuxin Cao，*Locating the Errors That Matter in a Quantized KV Cache*，[arXiv:2612.38796v1](https://arxiv.org/abs/2612.38796v1)。预印本于 2026-12-23 10:36:34 UTC 首次提交，12 月 24 日公告，12 月 25 日发现。下列证据来自 [v1 原文](https://arxiv.org/pdf/2612.38796v1)的指定部分。

## Interventions

第 2.2、2.4 节及表 1、3 说明任务、精度、检查点和题目复用。方向诊断和选层检验使用不同题集。Qwen2.5-7B 的版本前缀是 a09a35458c70，OLMo2-7B 是 470b1fba1ae0。八位浮点使用 E4M3，默认尺度为 1。GSM8K 比较采用贪心生成，最多 512 个词元，按最终数字判分。

[第 4.1、4.3 节](https://arxiv.org/pdf/2612.38796v1#page=5)式 (4)、(6)、(7) 从位置旋转后的提示键均值定义方向，区分相同平移与随键不同的误差投影。第 7 页图 5 和表 9 的一百题实验只对第 0 层键施加扰动，第 0 层注意力用 FP32，其余层 BF16。Qwen2.5-7B 无扰动答对 84 题，全部误差保留时 6 题，只保留平行分量时 15 题，只保留正交分量时 89 题。随机修正三次平均为 5.3 题。5.44% 指提示中平行分量所占误差平方和比例的平均值。第 9 页评分段说明方向实验全部自动判分。

图 5 后的对照段同时匹配修正量和剩余误差的范数，并报告沿无扰动续写历史的前 16 步比较。第 4.4 节表 10 则在舍入前移动坐标原点，使用 BF16 重构。按原键计算尺度并冻结时，直接舍入答对 0 题，先减去提示均值、舍入后再加回均值，则答对 82 题。它会同时改变多个误差分量，与图 5 逐键修正的基线不同。

## Layer-placement

[第 3.2 节式 (2)](https://arxiv.org/pdf/2612.38796v1#page=4)先对每个头的键矩阵和误差矩阵分别减去各自的平均行向量，再取误差矩阵的 Frobenius 范数除以键矩阵的同类范数。第 5.1–5.2 节式 (8)–(9)说明额外字节和逐题等权的损失差。校准用 32 道训练题，损失按给定参考答案前缀逐词预测，最多使用 256 个答案词元。

第 5.2–5.4 节、表 12 及紧随其后的评分段记录混合精度缓存的 200 道留出题。Transformers 用 BF16 视图进行注意力计算。相同层位置共用一次结果。Qwen2.5-7B 保护第 0 层和第 27 层的键分别答对 169 和 8 题。经辅助复核，整组 6,400 项评分中有 14 项改判，作者未做独立盲审。纯自动评分时，两种选层方案分别答对 169 和 12 题。

## Support

[键误差的投影](../notes/numerical-conditioning-and-stability.md#key-error-direction)把共同平移的精确性质、舍入后的方向效应和给定模型的答题表现分开。[单层预算](../notes/numerical-conditioning-and-stability.md#one-layer-budget)用不同检查点检验以重构误差或答案损失选层的差别。以上为指定章节和表格的核对，未读取逐题原日志、运行模型或复测引擎吞吐。作者的干预支持特定检查点上的方向敏感性，未给出其他模型和任务的通用选层保证。
