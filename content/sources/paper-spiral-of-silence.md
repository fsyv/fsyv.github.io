---
title: "Charalambous 的群体意见更新与共识人数条件"
date: 2026-12-23
draft: false
tags: [probability, opinion-dynamics]
id: "e1233887-afc0-4261-be48-b232f24dd0cc"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
---

## Identity

Christos Charalambous，*A spiral of silence in temporal group interactions slows consensus and shifts it toward the majority*，[arXiv:2612.33268v1](https://arxiv.org/abs/2612.33268v1)。2026-12-20 13:53:52 UTC 首提，12 月 22 日公告，12 月 23 日首次读取[该版正文](https://arxiv.org/html/2612.33268v1)。

## Evidence

第 II.1–II.5 节交代两派初态、临时或持续的会面、发言选择与式 (4) 的意见更新。听者把自己算入，方差分母是人数减一，判据使用严格小于。第 II.8 节另把两派均值差低于 0.1 且至少九成的意见落在距中位数 0.1 以内作为有限轮模拟的共识判据。

第 III.1–III.4 节中，命题 1 给出跨簇方差下界，命题 2 对点状初态另加式 (7) 的总人数要求、会面条件、发言条件与固定步长。附录 D 式 (15) 和两步证明先处理逐人收敛，再限制不同极限的数目和每个极限能容纳的人数。摘要对精确阈值的概括省去了总人数不等式，引用范围以命题正文为准。

## Scope

[同样会面机会下的两种六人初态](../notes/group-size-and-opinion-consensus.md#six-people)是按原更新式构造的 AI 对照。抽会规则专为比较人数构成设计，未沿用作者模拟中的组规模频率。没有独立证明附录引用的随机平均定理，也未重跑仿真或校准现实发言概率。
