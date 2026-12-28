---
title: "DéjàVu：首次重复的多数共识及记忆状态"
date: 2026-11-30
draft: false
tags: [probability, networks, papers]
id: "3c790190-eb55-4b90-888a-9147d42bcccc"
kind: source
maturity: seed
endorsement: not-applicable
read_status: partial
---

## Identity

- 作者：Niccolò D’Archivio、George Giakkoupis、Frédéric Giroire、Emanuele Natale。
- 标题：*DéjàVu: Plurality Consensus by First Repetition*，2026。
- Canonical：[arXiv:2611.34534v1](https://arxiv.org/abs/2611.34534v1)，首提 2026-11-25T15:17:53Z，11-26 公告；[固定 HTML](https://arxiv.org/html/2611.34534v1)。
- 本次读取：2026-11-30，作为监测窗口补遗漏；不是上次运行后新首发。

## Reading-and-evidence

指定部分深读 §1/1.1 的 Theorem 1/3 与比较条件、§2.1–2.2 的机制和式5–7、§3 精确定义、§6 内存、§8 结论与开放边界。未完整审 §4–5 证明、附录或 Lean、源码、真实网络实验。

§3 的每轮独立均匀 PULL、空记忆初始化和重复后清空定义支持[完整规则](../notes/repetition-memory-and-plurality-consensus.md#rule-and-first-repetition)；同意见采纳也清空。§2.1–2.2 按重置时点分组，区别当前票数与隐藏记忆、年龄组的退出。Theorem 1 是带自环完全图等条件下的渐近收敛报告，不能称本库独立证明。Theorem 3 的比较对象是事前固定 h、同消息轮成本的 streaming h-Majority，不推广到自适应 h。

§6 的集合不记频数仍需标签内存。§8 将异步过程与其他图留为开放方向；没有拜占庭、身份攻击或账本最终性保证。

## Interpretation-and-limits

两轮平方放大和四节点状态不闭合反例是 AI 推导。主控以精确分数枚举下一轮抽样复核反例，未运行作者实验或复核大规模收敛。定义和有限推导可直接核验，整体可靠性仍受定理证明未完整审查所限。

支持[首次重复与群体状态](../notes/repetition-memory-and-plurality-consensus.md)，并与[概率与网络地图](../maps/probability-and-networks.md)建立动态分支。不能把完全图里的群体意见选择外推为现实社会心理或 Web3 的安全保证。


## Finite-followup

2026-12-14 回访仍为 v1，无新版本。实际指定范围深读两次：§3 Configurations、uniform PULL、DéjàVu（HTML 行 403–412）核同步旧状态、自环、独立观察、空记忆与同标签重置；§2.1–2.2 及 §4.2 Definition 8/Lemma 9（行 267–333、531–552）核以完整公开意见和重置历史为条件的记忆律。未完整阅读大规模证明、其他附录、作者代码或真实网络实验。

[三节点有限吸收](../notes/repetition-memory-and-plurality-consensus.md#finite-absorption-and-three-probabilities)是按原规则新做的 AI 数学计算，不是论文已有测量。意见—记忆配对的 80 暂态商链经有理消元和独立节点索引枚举得到相同胜率与期望时间；原文条件记忆律用于解释状态，不把它误写成无条件独立或仅票数闭合。最终胜率约 0.77725 只属于三节点 AAB 初态，不能据此改写作者的渐近条件定理。

## Conditional-winners

2026-12-21 回访同一 v1 的题录和第 3 节，定位核对同步独立均匀抽样、允许抽到自己、空集合初始化及首次重复即采纳并清空的规则。[五节点条件胜率的翻转](../notes/repetition-memory-and-plurality-consensus.md#memory-and-conditional-winners)由 AI 根据这些规则枚举得到。该例区分已知公开历史与另知具体记忆两种预测条件。关于 Lemma 9 的解释沿用上次对第 4.2 节的阅读，此次未另审大规模收敛证明。

## Topology-scope

2026-12-28 回访同一 v1。[第 3 节](https://arxiv.org/html/2611.34534v1#S3)的模型允许抽到自己，要求同步、独立、均匀地读取上一轮意见。各点起初记忆为空，出现重复就采纳并清空，采纳自己的原意见也清空。[第 8 节](https://arxiv.org/html/2611.34534v1#S8)结尾的第三个问题把其他图和异步模型留作开放方向。

[固定分组何时足够](../notes/repetition-memory-and-plurality-consensus.md#sampling-without-self)和[奇环与最终一致](../notes/repetition-memory-and-plurality-consensus.md#odd-cycles)是把抽样范围改为不含自身的邻居后所作的 AI 推导。前者只判定分组配对计数能否精确给出下一轮分布。后者限定有限连通简单无向图和二元意见。四环上的数值用独立邻居选择枚举，未用原文的多数胜率定理。这些结果没有解决原文针对更广模型的记忆分布分析，也未给出一般图上的初始多数胜率。
