---
title: "BranchCert：固定评分表的顺序证书与共享付费"
date: 2026-12-02
draft: false
tags: [statistics, validation, sequential-testing]
id: "4b3432c7-3ecb-4b20-9946-6caf6a3d572f"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
---

## Identity

Ziming Wang、Jingmin Zhu、Yuheng He、Qingyu Yin、Xiuyu Li，*Pay Once, Certify Every Round: Anytime-Valid Verdicts for Self-Improving Programs*，2026，arXiv:2611.41181v1。[题录与历史](https://arxiv.org/abs/2611.41181v1)、[固定正文](https://arxiv.org/html/2611.41181v1)。首提 2026-11-30T13:37:08Z，12-01 公告；本轮首次发现。首提早于昨日监测，公告可见范围与首提时刻分别记录。

2026-12-02 指定读 §§3、4.1–4.3（Theorems 1–2、Lemma 1、式 1–4）、5.1–5.5/Tables 1–3、6 与正文重执行边界；未读完整 Appendix A 证明、B 参数、源码或原日志，未复现。Statements 给出[作者仓库指针](https://github.com/ZenAlexa/pay-once-certify-every-round)，本轮只读指针，未访问源码或固定提交。

## Object-and-evidence

§3 固定每轮 parent、候选、目标与已实现二元评分表。Accept 是任一全部目标达标候选，不是最优候选；None Better 是无合格候选；预算尽则 Undecided。distinct program/task 的首次或已缓存 score 构成一个格子；非确定性重执行不保证同分。

式 2 的 exact 区间以已读 candidate 分数和减 parent 分数和为 R，下界减未读 parent 格数，上界加未读 candidate 格数。一个 parent 读取收紧全部候选比较，区间对任意调度和停时成立。§4.1 每目标均匀随机排列，各候选共享此前缀，parent 惰性读取，候选过半后付完整 parent。

§4.2 冻结历史预测作残差控制变量，给定全表总差时由剩余真实差、剩余预测差和剩余格数得到下一残差条件均值；非负鞅与 time-uniform confidence set 控错误。Theorem 2/Lemma 1 为每轮 wrong Accept 与 wrong None Better 各至多 alpha/2，总事件至多 alpha；lower 单路 alpha/(2K)、upper alpha/(2Q)，分别用不合格候选的失败目标证人和一个合格候选跨目标的证人并集。路径事件覆盖任意全局读取 index，不把依别行的调度误当本行 stopping time。跨轮须预算求和，不能每轮重复同一 alpha 后宣称全链相同界。保证不是以已决定运行作分母的条件错误率。

§4.3 六类条件含冻结预测/range/mixture weights、条件均匀排列、table 不随 batch/read-order 改变、范围与 parent 缓存一致、bet 只看冻结预测及本行 prefix、新 parent 信息只入 exact 区间、整数网格覆盖真值。Table 3 的 HELM 固定读序消融 Wrong 为 20.8%，对照 stated alpha 0.05；仅属该表实验，非普遍风险估计。

## Measurements

§5.2/Table 1：Qwen3.5-9B 重写 system prompt，六 chains×八 rounds，每轮八 candidates+parent、1500 MATH 与 1500 MMLU，27000 格。前者平均提升门槛 0.02，后者 −0.02。完整表记录后，各规则八随机读序；跨轮 alpha_r=0.05/[zeta(2)r²]，历史从空累积。mean paid share 为 exact along 同类 schedule 39.9%、顺序证书 23.2%、加历史 19.4%；每证书 384 回放均符完整表。pooled saving 16.4% 与六链单位均值 16.7%（SE 2.9）不同，知识页只用 shares，避免混口径。

§5.5 实执行另例，27000 全表格，顺序配置 executed/read 为 11136/9595，加历史 8860/7856。预执行未读格也花成本。temperature 0 重执行与历史分数有 6.6%/5.7% 不同，不把温度零当评分恒同。另 H200 walltime 的 batch/window 可改变收益：64 task 增长窗口时顺序配置约同 full；full-first-batch 为 1735 秒，对两种 full 为 2385/3212 秒。不把 19.4% read 当墙钟比例。新五百 MATH 与五百 MMLU 为额外经验验证，非 finite-table 定理覆盖的新总体保证。

## Support-and-limits

[固定表与顺序判决](../notes/finite-score-tables-and-sequential-verdicts.md)解释对象、共享信息、随机性、错误事件预算及费用口径。[自适应留出复用](../notes/adaptive-validation-and-holdout-reuse.md)继续回答新任务泛化，两者不互相替代。

研究与启发价值均高；可靠性中。完整数学证明和实际评分执行契约未独立核验，不宣称复现全部定理或工程成本收益。
