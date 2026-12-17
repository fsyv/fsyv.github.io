---
title: "Hensen 等 2015：事件就绪电子自旋 Bell 检验"
date: 2026-11-27
draft: false
tags: [quantum-foundations, experimental-inference]
id: "a99780f4-9835-40e1-aa7e-f0b1c63437d4"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
math: true
---

## Identity

B. Hensen、H. Bernien、A. E. Dréau 等，*Loophole-free Bell inequality violation using electron spins separated by 1.3 kilometres*，Nature 526，682–686，2015，DOI [10.1038/nature15759](https://www.nature.com/articles/nature15759)，正式页面 online 2015-10-21。

作者预印本 [arXiv:1508.05949v1](https://arxiv.org/abs/1508.05949v1) 标题为 *Experimental loophole-free violation of a Bell inequality using entangled electron spins separated by 1.3 km*，首次提交 2015-08-24T20:11:08Z。预印本和正式论文按同一研究去重。2026-11-27 读取对象为 v1 的指定部分，不把正式 DOI 身份核验当正式版全文通读。

2026-11-27 读取 [v1 PDF](https://arxiv.org/pdf/1508.05949v1) 的式 (1)、PDF 第 3–7 页指定正文和图 1、2、4 图注，并以 [HTML 入口](https://arxiv.org/html/1508.05949)辅助文本检索。未读 Methods、补充材料或逐试次原始数据，未复现实验与统计检验。

## Evidence

- 式 (1) 定义四相关的 Bell 统计量与局域界。正文说明中间站的光子探测用于事件就绪宣告，远端电子自旋测量提供输出。
- 图 1、2 及相关正文交代 1.3 km 分隔、设置选择与测量的时空安排；需要按因果条件理解，不能简写为所有参考系中的单一时间顺序。
- 图 4 与相关统计段报告 220 h 的 245 个试次及 $S=2.42$ 。独立同分布和高斯近似下 $p=0.019$ ；允许设备记忆并考虑随机数发生器缺陷的分析给 $p=0.039$ 。两者的分析条件不同，不能只挑较小的数。
- 已宣告的试次不再按本地读出是否探测到光子丢弃；读数都映为输出。这支持事件就绪与事后缺测筛选的区别。

## Support-and-limits

支持[事件就绪与共同试次总体](../notes/bell-local-models-and-event-ready-tests.md#event-ready-test)的实验实例。知识页的筛选反例与共同分布证明为 AI 解释，不是作者数据。 $p$ 值不是局域模型为真的概率；2026-11-27 尚未核完整停止规则、随机性界或原数据，不能将教学二项尾或代数枚举称为复现。

## Data-and-supplement

2026-12-18 重看预印本第 6 页图 4，补读同一研究的 [Nature 补充材料](https://static-content.springer.com/esm/art%3A10.1038%2Fnature15759/MediaObjects/41586_2015_BFnature15759_MOESM113_ESM.pdf) §§E、F、I、J、K、N–S 指定段，核对第 7、14–16、23 页原图。§E 图 S2 给出中站的时间窗，§F 说明主分析采用 3700 ns 本地读出。§I 第 7 页由随机源测试取超额可预测性 $1.08\times 10^{-5}$ 。§§J–K 说明实验控制与试次选取。

配套资料为 B. Hensen 等，*Loophole-free Bell-inequality violation using electron spins separated by 1.3 kilometres (dataset)*，[4TU.ResearchData v1](https://doi.org/10.4121/uuid:6e19e9b2-4a2d-40b5-8dd3-a660bf3c0a31)，2015-10-26。读数据说明、列字典与 `bell_open_data_analysis_example.py` 第 44–140 行，未执行作者脚本。对 `bell_open_data.txt` 全部 4746 行另行计算。这是双光子候选记录，之前未产生候选的尝试不在这个分母里。

中站探测器 0 和 1 的早窗分别为从同步脉冲后 5426.35 和 5425.70 ns 起的 52.45 ns，晚窗各后移 250 ns，取左闭右开。两个点击都落在相应窗内剩 1028 行，要求不同探测通道剩 361 行。排除任一侧无效标记距离在 1–250 的记录剩 248 行，再排除激发后点击剩 245 行。两端本地读出各用大于 10620 且不超过 14320 ns 的区间。窗内有点击记正一，否则记负一。

| 设置 | 双正 | 仅左正 | 仅右正 | 双负 | 胜数 / 试次 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 00 | 23 | 3 | 4 | 23 | 46 / 53 |
| 01 | 33 | 11 | 5 | 30 | 63 / 79 |
| 10 | 22 | 10 | 6 | 24 | 46 / 62 |
| 11 | 4 | 20 | 21 | 6 | 41 / 51 |

## Statistical-scope

补充材料 §N 式 (5)–(8) 定义就绪次数、胜数及参考分布。§O 式 (9)–(13) 与顺序条件限定随机性和局域性。§P 第 16 页式 (20) 后明确就绪总数须独立于已见数据决定。§Q 第 23 页式 (75) 为不等式，式 (83) 排作等式。[固定试次数的上界](../notes/bell-local-models-and-event-ready-tests.md#fixed-trial-count)给出保留不等号的推导与反例。§§R–S 讨论无偏时的紧性以及与四相关量的关系。

复算覆盖候选筛选、分组相关、胜数与指定参数的参考尾概率。未独立验证随机源、全程尝试记录、时空隔离或事前固定 245 次的记录。知识页的两次查看方案为 AI 反例，与实验停止经过无关。
