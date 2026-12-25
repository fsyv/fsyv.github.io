---
title: "PARK：多轮推理中的联合路由与缓存保留"
date: 2026-11-27
draft: false
tags: [llm-serving, cache, optimization]
id: "c184fa01-7f23-4366-bd50-94a5ad54f6ea"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
math: true
---

## Identity

Sentao Miao、Tianjiao Nie、Yuan Zhou、Song Yuan、Yuanwei Lu、Yibo Zhu，*Routing and Cache Retention for Multi-Turn LLM Inference: Theory and Implementation*，[arXiv:2611.34584v1](https://arxiv.org/abs/2611.34584v1)，首次提交 2026-11-25T15:45:44Z、11-26 公告。本轮 11-27 发现的新预印本。

实际读取 [v1 HTML](https://arxiv.org/html/2611.34584v1) §3.1–3.2、4.2–4.3、5.1–5.3 的声明与假设、6.1–6.3 和表 2–6，以及附录 10.1–10.2 遥测、forecast、物理块与表 7 指定部分。附录 8–9 证明只零散定位，未完整核证 Theorem 5.2。未读作者实现或原始日志，未视觉核 PDF、运行 GPU 或复现。

## Evidence

本节数据及策略描述均对应 v1。

- §4.2 比较 continuation value 与即时资源价格，允许当前 warm 归属与未来路由分开。§4.3 式 (4.12) 的有效保留时长用期望持有时长除期限内返回概率，再在有限整数期限 $1\le u\le N=H-t-1$ 内取最小值；若可选期限的返回概率都为零则定义为无穷，不是直接平均回访时间。
- §5.3 用每字节、每有效 epoch 的预期节约价值形成 index；回报封顶、线性存储和二次重建成本可导致保护中间长度。共享块累加会话量化 index 后按 bucket 回收 unpinned blocks。
- Theorem 5.2 的 buffer-reserve 策略每期精确解 LP，固定 horizon、状态和端点，容量/到达同比 $n$ 扩张、条件次高斯和初始缓冲 LP 可行等假设下，以约 $\sqrt{n\log n}$ 缓冲获得相对 fluid completed-turn 基准同阶缺口。实际 PARK 是秒级价格、一轮 lookahead 和局部 index，没有直接获得该定理保证。
- §6 表 4 与附录 10：同 Step3.7 Flash 约 197B、16 H200、TP8×2、共有 vLLM 栈和最大 pending 512；每组三小时，从 first admission 开始、不删 warmup/ramp，持续替补已结束会话。输出率按每五秒 Prometheus 累计输出 token / 墙钟。SWE：PARK 6575，对最强 SGLang-routing-port 5296；Terminal-Bench：8590，对最强 ShortestQueue 6135 token/s。SGLang 仅固定 `cache_aware_zmq` revision `a176ba2f7b74` 的路由移植，非整个引擎。基线使用原生 LRU/即时准入，PARK 同时改三项控制。
- 表 6：8 H200 单副本 SWE、round-robin、最大 pending 256、5 min 预热+30 min 测量，只换 idle KV 回收选择。LRU 到 index 的 prior-prefix-token-loss 13.26%→2.17%，verified rebuild 30.77→6.62 M token，全部 scheduled prefill 55.52→29.70 M，输出 2326→3179 token/s，平均 TTFT 25.56→16.49 s。prefix-loss 的历史分母与 Bloom 估计限制见附录 10.1，不等于总 prompt 命中率。

## Support-and-limits

支持[联合路由与保留解释](../notes/kv-cache-optimization.md#joint-routing-and-retention)，增加既有寿命/可访问性之后的控制策略和两层比较。两负载的已完成会话长度统计来自 PARK 自己的轨迹，不可据此声称所有方案经过同样的实际轨迹。128 GPU 的 scale 展示不构成同对照的线性加速定理。本轮不据吞吐判断任务质量、完整会话 SLO、外生冲击恢复或净能耗；12-04 先核明确实现和同轨迹的任务/请求/会话完成原件。研究与启发价值高，原测量证据可靠性中。

## Version-boundary

2026-12-18 补记 [v2](https://arxiv.org/abs/2611.34584v2)，该版于 2026-12-10 15:48:29 UTC 提交。仅比较两版题录和摘要。v1 的一步迁移前瞻与五条基线，在 v2 摘要中改述为多轮折扣出价与七条基线。16 张 H200 上相对最强基线的吞吐增幅，SWE 从 24.2% 改报 22.3%，Terminal-Bench 从 40.0% 改报 36.9%。当时尚未核对 v2 正文、具体基线与日志，增幅变化本身不足以判定方法退步。[联合路由与保留](../notes/kv-cache-optimization.md#joint-routing-and-retention)中的结果仍对应 v1。

## Routing-and-baselines

2026-12-21 对读 [v1 正文](https://arxiv.org/html/2611.34584v1)和 [v2 正文](https://arxiv.org/html/2611.34584v2)的第 5.3、6.1–6.3、10.1–10.2 节指定段落及 v1 表 2–7、v2 表 2–8 的相关项目。此次补充的是既有版本的方法与对照条件。

第 5.3 节和附录第 10.2 节给出路由差异。v1 迁移时以 0.25 乘下一轮成本差，并考虑持续负载差、报价改善门槛与距上次绑定的时间。v2 式 (5.5) 给当轮及未来三轮按 0.7 逐轮折扣打分，对未来假设同副本命中。第 10.2.4–10.2.7 节与表 8 明确等待加分每 60 秒增加一分，上限两分。等满 1,500 秒则优先按到达顺序处理，可跳过报价非负要求。所有分配均须满足计算和显存约束，只为当轮扣减资源。v2 未再明列 v1 该组迁移参数。两版参数表中的保留价值上限从 v1 表 7 的 131,072 调为 v2 表 8 的 80,000，应与工作预算分开。

两版表 4 中，SWE 最强基线为 SGLang 路由移植，Terminal-Bench 为最短队列。新增 LBGR+RLT 和 Sticky 均未超过相应基线。v2 第 6.3 节报告 SWE 的 PARK 在 154,628 次回访中无一跨副本。Sticky 使用相同保留策略，但首次分配、即时准入及后续绑定的规则不同。[未换端时的吞吐比较](../notes/kv-cache-optimization.md#routing-without-switching)据此检验对换端的解释。约 2.80 倍是表中两组输出速率之比，不能归给打分公式中的某一项。

未取得逐轮日志或运行 GPU 复现。版本间相同的基线数值只能核对书面比较对象，不能由此认定作者固定或复用了同一运行轨迹。
