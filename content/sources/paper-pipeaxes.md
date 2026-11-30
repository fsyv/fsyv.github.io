---
title: "PipeAxes：分别控制计算与通信粒度的限定服务比较"
date: 2026-11-30
draft: false
tags: [inference, systems, papers]
id: "baa853ef-9a00-41e7-860a-976d016cda0f"
kind: source
maturity: seed
endorsement: not-applicable
read_status: partial
---

## Identity

- 作者：Xiaoqiang Guo、Yifan Lin、Yang Liu、Jianan Zhang、Yingqi Peng、Jiamei Lv、Yi Gao、Wei Dong。
- 标题：*PipeAxes: Decoupling Compute and Communication Granularities for Pipeline-Parallel LLM Serving*，2026。
- Canonical：[arXiv:2611.34615v1](https://arxiv.org/abs/2611.34615v1)，首提 2026-11-25T16:03:12Z，11-26 公告；[固定 HTML](https://arxiv.org/html/2611.34615v1)。
- 2026-11-27 仅读题录/摘要，2026-11-30 首次指定正文深读，属于补遗漏与读取范围增量，不是上次运行后新首发。

## Reading

HTML §§2.1–2.3、3、4.1–4.3、5.1–5.3、6.1–6.4、7.1–7.7、8 的指定文字，Tables 1–3 及相关图注；另核 §10 availability。为确认 goodput 分母，增读同篇 PDF 打印页1、6、7、10 的定义、表和公开声明，并检索计量起止关键词；没有 PDF 像素核图。未读源码、原日志或运行 GPU，没有完整审阅论文证明。

## Evidence

- 机制部分分别控制 token 宽度、连续层数和传输行组。H-INT4 是激活的有损表示，StreamingParent 是分组发送/调度，不能统称 KV 压缩。
- §7.1/Table 1 同 188 请求、双 4090、Qwen3-8B、6.45 请求/s、同 V2 栈，输出速率与全部 SLO 达标计数不同排名。Revisit 为同引擎内调度移植。
- §7.7/Figure 12a 在双 3090、74 请求、250 Mbps 下按顺序叠加功能；180.6 token/s 时仅1/74达标，再加 StreamingParent 为58/74，不能视作各功能独立贡献。
- §7.4 人为 2 s 轮间隔的 SWE 重放，首token短/长目标放宽为4/24 s、TPOT和ITL门槛不变。WAN 完整会话 p95 的排名与跨请求 p95 TPOT/SLO 不同；180.7–181.1/83.5–84 ms是后者的p95，不是总体平均TPOT。表内 ITL 尾部先按请求取 p95，再跨请求取 p90。
- 质量对照的有限任务分数与 agreement 分开；§8 主实验关 prefix cache，§7.3 另测缓存。

## Limits-and-support

原文说 goodput 为每秒满足全部 SLO 的请求，但指定正文、表注及 PDF 定点核验没有给足计量时段起止、初始化或排空处理。本库不按达标率×到达率计算它，也不逆推运行时长。§10 所列代码、移植实现、逐请求 JSON 日志和脚本是 publication 时公开的未来承诺，本次未取得，不能称原件已经开放或可复现。

支持[预填与传输粒度](../notes/prefill-layer-slicing-and-transport-granularity.md)及[服务目标](../notes/storage-latency-and-slo.md)的分层比较。研究价值高、启发价值高；局部机制清楚，原结果未经独立复现、goodput分母不全，因此整体可靠性中。
