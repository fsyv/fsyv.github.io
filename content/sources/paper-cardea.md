---
title: "Cardea 如何衡量多调用任务的等待与缓存压力"
date: 2026-12-31
draft: false
tags: [llm-serving, kv-cache, measurement]
id: "3cc4ed8f-dd21-4d33-b6b5-ffaaf28c165a"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
---

## Identity

Reza Sajjadinasab、Xiteng Yao、Martin Herbordt，*Thrashing in the KV Cache: Load Control for Multi-Agent LLM Serving*。[arXiv:2612.45137v1](https://arxiv.org/abs/2612.45137v1) 于 2026 年 12 月 28 日 16:50:47 UTC 首次提交，29 日公告，31 日首次选读。以下依据预印本。

## Evidence

[正文](https://arxiv.org/html/2612.45137v1)第 II、III 节的工作负载、计分、校准与统计段，以及表 II、III，规定了两套分母。逐任务计分要求同一任务完成并同时满足三项时限。评价一个负载点时，比较的是汇总首词元和各调用输出用时的第 99 百分位、任务时长的第 95 百分位及至少 95% 的完成率。一个负载点对应一个随机种子与一个到达率。任务时长包含准入前的排队，扣除外部工具停顿。

第 IV 节 Q1、Q5 附近的分析、图 6–8 与表 V 给出[引擎外排队的对照](../notes/session-cache-pressure-and-metastability.md#final-call-and-task)。主试验用种子 3、4 校准，用 5–12 比较同到达与同长度的策略。作者对八个种子的配对增益做 2,000 次有放回重抽，给出百分位区间。表 V 仅用 5–7 三个种子，每档容量比较 15 个负载点。另核摘要、图 1、其他负载与结论相关段落，以及 [PDF](https://arxiv.org/pdf/2612.45137v1) 第 1、2、9 页。图 8b 的工作调用数在 2 至 8 间变化，按预计占用加权还需要在准入时知道工作调用数。

## Limits

第 III 节写到的 751 个任务、图 1 的 6,519 个任务和正文跨速率的汇总首词元比例没有足够的逐项对应关系。本页不据此倒推失败数。文中的 20.5 个百分点按种子配对，整项任务时限的百分比按跨速率汇总，不能直接相减来还原某个任务群体。未复跑服务或取得逐任务事件，实验不检验生成内容是否正确。
