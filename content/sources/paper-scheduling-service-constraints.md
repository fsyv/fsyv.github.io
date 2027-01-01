---
title: "五处理器在线调度中的迟开约束与信用预留"
date: 2026-12-24
draft: false
tags: [scheduling, online-algorithms, service]
id: "b7ead7da-b23a-4518-9a62-fcfb273fdfe6"
kind: source
maturity: seed
endorsement: not-applicable
read_status: partial
---

## Identity

Aleksandr E. Lyakh，*Tight Competitive Ratios for Non-Clairvoyant Online Scheduling with Long-Term Service Constraints*，[arXiv:2612.36838v1](https://arxiv.org/abs/2612.36838v1)。2026-12-22 11:36:57 UTC 首次提交，12 月 23 日公告。12 月 24 日首次阅读[预印本 PDF](https://arxiv.org/pdf/2612.36838v1)指定部分。

## Evidence

- 第 3–7 页第 3、4 节的式 (2)–(9)、表 1、图 2、引理 3–5。第 3 节明确了作业时长的可观测性、到达约束、有限输入下的总逗留时间与无限输入下的迟开限制。第 4 节单列了两种策略。安全策略优先照顾已等至少最长时长减一的窄作业。信用策略在等待的窄作业间允许按可见历史确定性选择。图 2 要求先检查新到的宽作业是否被挡。若被挡就消耗冻结额，只有没被挡才检查退款条件。
- 第 1 页定理 1 和式 (1)、第 8–10 页第 5.3 节引理 8 的陈述、证书概述与第 5.4 节，第 10–12 页第 6 节两个下界和第 7.1 节对应说明。作者报告，允许量从零增加时，最长两时隙与三时隙的最优确定性竞争比分别从 5/3 和 7/4 降到 3/2。到达平台所需的允许量分别为 1/7 和 1/5，适用范围止于允许量严格小于 1/2。

## Support-and-limits

[为可能被挡住的宽作业预留信用](../notes/timestamped-admission-and-prefix-budgets.md#reserving-for-future-arrivals)采用第 4 节策略及其逐前缀收支证明。原文表 1 在最长时长为 2、允许量为 1/5 时仅比较一轮。[七轮算例](../notes/timestamped-admission-and-prefix-budgets.md#seven-rounds)将允许量改为 1/7，在同样预留六单位的情形下检验前缀界能否取到等号，属于 AI 推导。

比较总逗留时间时，在线调度器在窄作业到达时不知道其长度。离线最优预知完整输入，只受物理可行性约束。未逐项核对上界的有限证书、形式化证明或代码，未独立证明一般最优性，也未把五处理器模型作为真实 GPU 集群的性能实测。
