---
title: "Unison：扩容带宽与推理请求的联合 SLO"
date: 2026-12-14
draft: false
tags: [inference, scheduling, systems]
id: "46d97940-3f18-4adf-a0f3-8b53480a1e4f"
kind: source
maturity: seed
endorsement: not-applicable
read_status: partial
---

## Identity

- 作者：Junjie Chen、Yang Li、Huijun Shen、Hongyu Wang、Xiaoqian Liu、Anqi Shen、Bang Li、Jianfeng Tan、Guo Chen。
- 标题：*Unison: SLO-Driven Bandwidth Scheduling for Elastic LLM Serving*，2026。
- Canonical：[arXiv:2612.16457v1](https://arxiv.org/abs/2612.16457v1)；[固定 HTML](https://arxiv.org/html/2612.16457v1)。
- 首提 2026-12-10T09:53:55Z，12-11 公告；2026-12-14 在监测窗口内首次读取，不称今日首发。

## Reading-and-evidence

实际指定范围深读 §§2.2–3.4、4–6，式 1–5、Algorithm 1、Tables 1–3，以及 Fig. 4/6/14–19 的文字与图注。未视觉读图、读取作者源码或原 logs，也未运行 GPU。

§§2–3 的共享 RDMA 带宽和新副本准备依赖解释严格推理优先可能损害排队请求 TTFT。§3.3–4 的事件预测、同请求集合上的联合达标净差、有限候选计划与 125 ms 滚动执行支持[扩容与净联合服务目标](../notes/storage-latency-and-slo.md#scale-out-bandwidth-and-joint-success)；窗口约束使已投递 RDMA 的撤回尾部成为可测对象，§5.2 的 1.33/1.10 ms 是指定 5/10 Gbps 测试的观测最大值，非普遍定理。

Tables 1–2 在 PD 名义 SLO 中，Qwen3-1.7B 联合达标为 SP 58.85%、最佳其他 EDF 80.02%、Unison 93.49%；Llama3.2-3B 为 SP 84.22%、最佳其他 Karuna 93.18%、Unison 93.70%，Unison TPOT 达标为 98.55%，其他两方案为 100%。硬件虽有 200 Gbps NIC，实验人为限每源 5/10 Gbps，条件必须随表保留。§5.1/Fig. 14 的带宽敏感性提示竞争缓解后优势缩小。

## Limits

同模型、负载、栈和 SLO 下的对照不能扩成所有基线或大型生产系统排名。预测与候选集优化不保证逐请求不受损。部分原文表格交叉编号不一致，colocated 名义 100% 与消融 99.78% 的口径本轮未解释，不拼接这两数。主解释只使用有明确表格条件的 PD 对照。

研究价值与启发价值高；整体可靠性中，机制和限定测量来自作者指定原文，未独立验证预测、实现、原日志或 GPU。下一步核固定代码、逐请求得失和较宽带负载，不替代持久副本迁移的版本/故障证据。
