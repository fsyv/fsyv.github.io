---
title: "任务级顺序评估：可预测生成深度与费用效率"
date: 2026-12-14
draft: false
tags: [statistics, validation, sequential-testing]
id: "a51348fb-000a-412b-85b9-8a33c0206f83"
kind: source
maturity: seed
endorsement: not-applicable
read_status: partial
math: true
---

## Identity

- 作者：Tatiana Bielakova。
- 标题：*Anytime-Valid LLM Evaluation with Cost-Aware Adaptive Generation Depth*，2026。
- Canonical：[arXiv:2612.17256v1](https://arxiv.org/abs/2612.17256v1)；[固定 HTML](https://arxiv.org/html/2612.17256v1)。
- 首提 2026-12-10T18:32:30Z，12-11 公告；2026-12-14 首次读取，不称今日首发。

## Reading-and-evidence

实际指定范围深读 §§3–5、Appendix A.1–A.3、C.1–C.3 及 Tables 1/3/5。未读取作者代码、原始生成、全部模拟或执行模型。C 节的匿名仓库指针本轮未打开，不据此称工件已审。

§3 的任务模型与方差分解区分任务间和任务内噪声，支持[任务聚类与可预测深度](../notes/adaptive-validation-and-holdout-reuse.md#task-clusters-and-predictable-depth)。Appendix A.3 的检验超鞅需在看到当前任务前选择深度与赌注，每个允许深度的条件均值满足原假设，赌注截断保持因子非负。平方根深度规则是费用/方差或二次证据增长近似的效率选择，不能与检验有效性混为一谈。

C.1–C.3 的 HumanEval 回放使用固定 164 题和预录生成，任务有放回；开题/生成成本比是设计情景，非实测费用。200 个 discovery 顺序筛比较后，另 1000 个 validation 顺序评估。前 25 题固定深度十既计成本也入证据。Table 1 参考是各指标在 validation 上事后最佳固定深度，不是可直接部署的已知最优策略；未拒绝计满预算。

## Interpretation-and-limits

统一深度下误当独立的方差低估因子和 $J=10,\rho=1/2$ 算例是 AI 推导，不是测得 benchmark 相关系数。固定两模型、独立任务与条件生成的模型不覆盖根据同一反馈不断创造模型，也不能自动覆盖任务漂移、看本题部分生成后选本题深度或非交换生成。

研究价值高，补充同题聚类和停止时机的保证条件；启发价值高，可分开有效性、证据增长与费用。限定证明推理可靠性中高，冻结数据随机回放的部署外推可靠性中，未独立复验代码/生成/真实计费。
