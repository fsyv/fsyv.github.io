---
title: "投机解码的共同步骤成本，怎样由不同请求承担？"
date: 2026-12-04
draft: false
tags: [llm-serving, speculative-decoding, scheduling]
id: "943ad32a-5862-4e68-a12b-3e03e636a355"
kind: note
maturity: developing
endorsement: ai-candidate
math: true
---

**判断归属：AI 候选。** 依据[Cadence原文指定部分](../sources/paper-cadence.md)解释共同延迟与逐请求预算；二请求计数为AI说明例，性能为作者报告，未读实现或原日志、运行GPU或复现实验。

## Shared-step-and-private-gain

批量投机解码先为各请求产生草稿，再让目标模型一并验证。所有请求都要等待这个共同步骤完成，接受的最终token数却因请求而异。草稿验证把步骤拉长时，低接受请求可能仍只产出一个token，因此总吞吐提高与部分请求变慢可以同时出现。

AI说明例固定两个请求，参考步骤耗时1，各产出1个最终token；投机步骤耗时1.5，分别产出1和3个。总吞吐由2升至 $4/1.5=8/3$ ，但第一个请求的速度由1降至 $1/1.5=2/3$ 。这只是共同成本与私人收益的计数例，不含论文测量或能量归属。

要判断一个步骤对请求是否划算，先比较单位最终token所花时间。若请求 $r$ 在共同步骤时长 $L$ 内产出 $A_r$ 个最终token，同批量参考AR步骤时长为 $L_{\rm AR}$ ，原文§2.3的收益条件可写为 $A_r>L/L_{\rm AR}$ 。实际接受数须执行后才知道，不能当在线确定预测。

## Per-request-accounting

Cadence在执行前按最少剩余额度的请求限制共同步骤，并逐步选择草稿深度。执行后用实测步骤时长扣账，再按该请求实际产出的最终token返还参考额度。原文§3.2的累计损失与cap为

$$
H_r\leftarrow H_r+L_{\rm meas}-A_rL_{\rm AR},\qquad
H_r\le\varepsilon T_r^{\rm AR}+\beta.
$$

这里 $H_r$ 是相对参考AR步骤的累计损失， $T_r^{\rm AR}$ 按请求实际经历的批量、以相同最终产出核算参考时间， $\varepsilon$ 为容忍比例， $\beta$ 为入场初始额度。这不是另外运行完整AR调度而得到的逐请求反事实，也不包含完整请求的预填与排队保证。

参考步骤本身仍有草稿器成本。作者不验证草稿的AR-step保留drafter catch-up，在满112请求时耗时32.9 ms；完全关闭草稿器的SGL-AR为28.8 ms。因此 $\varepsilon=0.25,\beta=40$ ms的上限约为无草稿器decode时间的1.43倍再加40 ms，不能译成“相对普通解码最多慢25%”。

## Evidence-and-constraints

作者主实验固定单张H200、Qwen3-32B BF16、EAGLE-3、greedy与最多112请求。600秒到达轨迹的中间200秒均值为33.8请求/s、突发67.7请求/s；每配置10 seed，固定请求到达、prompt及人为抽取的输出长度。高负载下，Cadence相对SGL-AR吞吐1.30倍，相对SGL-SD为1.26倍；后者的退步请求比例31.4%，Cadence为0.53%。

吞吐的计时分母是步骤开始时队列仍有等待者的decode steps实测总时长，不是整段600秒墙钟，主测量也不含prefill。输出长度取自共同分布并与接受率独立，所以这些结果不直接给自主任务或完整会话的完成收益。

消融限制了因果归属：主 $\varepsilon=0.25$ 时cap未改变任何计划，收益主要来自草稿深度选择；去掉all-or-none floor的日志与完整策略逐位相同。因而不能把所有收益都归给cap或floor。

原界需要每一步满足profile overshoot条件，overlap时允许最多两步overshoot。主轨迹0.18%的步骤因host stall违反条件，虽最终没有请求越cap，仍不能据此给无条件硬SLO。长上下文及expert parallelism未测，原实现与步骤日志也未独立核验。

## Links-and-open-questions

[既有投机能量解释](storage-latency-and-slo.md#accepted-tokens-and-energy)先核最终产出与总资源分母；本页补充共同步骤时延由哪群请求承担，尚未建立能量分摊的同一合同。[CPU KV准入](cpu-kv-commit-return-and-admission.md)提供互补取舍：更早入场可改变资源竞争，先开始并不自动等于更快完成。

[存储与服务地图](../maps/storage-and-serving.md)把本页接在逐请求时延和投机产出之后。研究价值高，补充请求异质性与cap参照；启发价值高，平均收益可能掩盖承担共同成本的一群请求；指定测量可靠性中。2026-12-11优先固定实现、步骤原日志、profile校准与含prefill的完整请求，不由现有条件界关闭[基础验证问题](../questions/foundations-validation.md)。
