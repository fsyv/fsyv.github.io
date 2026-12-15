---
title: "Pathak：便宜服务基准与部署选择损失"
date: 2026-12-07
draft: false
tags: [inference, benchmarking, papers]
id: "a91dc180-fd0d-4866-8d9d-a6206fbf205a"
kind: source
maturity: seed
endorsement: not-applicable
read_status: partial
---

## Identity-and-reading

Prashant Kumar Pathak，*When Does a Cheaper LLM Serving Benchmark Pick the Wrong Deployment? A Preregistered Test Across Models and Engines*，2026。[arXiv2612.04608v1](https://arxiv.org/abs/2612.04608v1)，首提 2026-12-02T20:38:31Z，12-04 公告；本轮补上次监测前已首提的遗漏，不称 12-04 之后新首发。

2026-12-07 实际指定深读 [v1 HTML](https://arxiv.org/html/2612.04608v1) §§III–IV、VI–VIII、X 及 Tables I–VII。未视觉核图、读引用全文、取得冻结 receipt/逐任务数据/分析脚本或复现 GPU。Artifact Availability 仍承诺接受后公开，不将前言 release 字样当已读工件；“预注册”按作者自述，未独立证明冻结时刻或第三方登记。

## Evidence

§III 定义真实正确且按时比例、基准按时比例、1 个百分点并列集、最差成员选择损失与共同 live-calibration 参照。§IV 的集合包含性质只适用于最差成员损失，不由此推出随机并列规则同序。40 个 2–80 秒期限是保存结果的离线重评分，实际完成/120 秒超时策略未改变。

确认主块使用 RTX A6000 48GB；Qwen2.5-7B-Instruct/Mistral-7B-Instruct-v0.3，vLLM0.11.2/SGLang0.5.23；八配置为并发 8/32×批 token 2048/8192×prefix cache 关闭/开启。FP16、temperature0、seed7，每调用128token，主三调用链每秒4任务，每cohort60题、两重复，fresh server/candidate block。跨引擎对应旋钮近似，不是完全相同机制。

Table V 的 Qwen/vLLM、45.4 秒窗口：flatten 全八候选进 99.2%–100% 并列集，replay 仅四个并发 32 候选；测试最好51.7%、最差27.9%，此点live参照损失0，最差成员超额23.8个百分点。随机并列全网格峰10.8个百分点，不等于每次必损23.8。Table IV 的低并发/cache关闭对照，live/flatten/replay首内容均值12.20/20.61/12.17秒，任务中位数46.1/24.1/46.0秒（跨cohort与重复取均值），支持等待重叠解释；首内容不是纯queue。

§VII 的 H1 平均超过5个百分点未通过：vLLM均值4.2/单侧下界2.4，SGLang6.0/下界1.7；Mistral无正超额。replay主块未见正超额、上界至多3.7，但live参照不为零，另1任务/秒条件中其与replay都可损失6.7。不同期限最大值不直接相减。后验计时与正确性解释不冒充预先确认机制。

## Limits-and-support

GSM8K、一GPU类型、两重复限制外推。重抽题目的bootstrap固定运行与分歧集，不覆盖排队相依、新host/到达schedule噪声；跨engine同题不是独立样本。依赖replay也不能自动模拟新输出引起的prompt分岔。约5%GPU墙钟增量不是全评估费用。支持[基准保真与选择](../notes/benchmark-fidelity-and-deployment-choice.md)的机制和限定比较，作者测量可靠性中，未完成独立运行复核。
