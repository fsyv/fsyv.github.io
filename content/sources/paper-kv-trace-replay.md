---
title: "Jia 等：KV trace 的身份合同与回放调度"
date: 2026-12-08
draft: false
tags: [kv-cache, trace, simulation]
id: "7ea41aa0-6c87-4967-9a40-e0f8e3abed56"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
math: true
---

## Identity-and-reading

Zixin Jia、Chengzhu Zhang、Siwei Chen、Qianyi Zhou、Huixuan Liang，*What a KV-Cache Trace Must Preserve for Replay*，[arXiv:2612.07778v1](https://arxiv.org/abs/2612.07778v1)，首提 2026-12-04T16:41:29Z，12-07 公告。本轮首次深入，不是新版本，也非上次监测终点后首提。

2026-12-08 实际读 [HTML](https://arxiv.org/html/2612.07778v1) §§1–6、Tables 1–5、身份归纳与串行合同，未读 PDF 或视觉核图。另读[固定伴随仓库](https://github.com/zixinzenith/kv-cache-replay/tree/68333c32786af374c0ab5d43bc4558df20f9fb86)的 README、manifest、reproduce.py、check_table5.py 四文件全文；固定提交时间 12-04T14:38:32Z。同研究代码不另计来源，不运行、导入作者程序或下载原 trace。

## Evidence

§1 的 parent+fresh-count 编码保完整前缀节点相等关系。串行归纳要求相关初态、ghost/pins/queues、访问顺序及策略输入对应，且所有转移对标签重命名等变。任意数值 ID 并列规则不自动满足此条件。

§§2–3 的压缩比较只对指定 20,000 请求窗、匹配 codec 和排除元数据的 identity bytes 成立；六请求 fixture 在 zstd 下反转。读端 parent table 内存与磁盘体积不同。strict x86 12 对结果是作者报告；64 位 FNV-style 空洞摘要不是原始日志的密码学等同检查，聚合淘汰数不验证受害者次序。

§4 的锁定、FIFO 准入和失败残留给出宽度反例；Table 4 固定 8,192 块 LRU，FreeInference 宽度 1→128 时，服务块命中率 0.4327→0.6118，提供块命中率 0.2651→0.2416。两者由 $H/B_o=(H/B_s)(B_s/B_o)$ 相连，不能写成吞吐收益。

§5、Table 5 是 Grace CPU/GB300、Qwen3-0.6B、引擎单输出 token 的探针；模拟器采用原输出长度/百万 token 每秒，不是完整服务时间匹配。FreeInference 留出窗两宽度的最后页调整后聚合差为 −0.29%/−0.36%，逐请求相合率仅 92.33%/91.13%。客户端提交与模拟准入次序不同，不提供引擎准入因果证据。原文 §§5–6 明确保留残差解释的假设性质。

本轮独立 Decimal 计算只核 Table 5 八行的 raw/adjusted 共 16 个印刷百分数。没有用这些聚合数反推或声称检查逐请求身份。

## Availability-and-support

固定仓库 `historical_strict_build_revision` 为 null，未提供 Table 3 的 12 对原日志及精确 verifier build、Table 4 的 258 格矩阵、Table 5 的原 engine/event joins。所给 CPU 命令仅重算 TraceB 窗口压缩、Bailian 完整块数和印刷总数算术，本库本轮未执行这些命令。

支持[身份、调度与分母的完整解释](../notes/kv-trace-identity-and-replay-schedule.md)。研究价值高、启发价值高；限定串行论证可靠性高，历史测量独立复核中。未从隐藏符号推导隐私保证，未复现引擎或全部回放；2026-12-15 按原 build、矩阵、joins 或明确引擎事件对象回访。
