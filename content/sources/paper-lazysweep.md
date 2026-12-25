---
title: "LazySweep 如何决定带前缀缓存的上下文何时改写？"
date: 2026-12-21
draft: false
tags: [kv-cache, context, scheduling]
id: "721525c2-d3ad-4c99-8d20-4a70a7e58b27"
kind: source
maturity: seed
endorsement: not-applicable
read_status: partial
---

## Identity

Haoxuan Jia、Yingguang Yang 等，*Mark Now, Sweep Later: Scheduling Context Edits under Prefix Caching in LLM Agents*，2026，[arXiv:2612.28038v1](https://arxiv.org/abs/2612.28038v1)。2026-12-17 06:49:19 UTC 首次提交，12 月 18 日公告。12 月 21 日读[该版 PDF](https://arxiv.org/pdf/2612.28038v1)下列段落。

## Evidence

第 3–5 页第 2、3.1–3.5 节与第 15 页附录 A.1 引理 1 给出输入序列、可编辑性、最长公共前缀计费、费用分解及清理规则。定理 2 只用于清理全部待删段的受限策略。[何时编辑缓存历史](../notes/kv-cache-optimization.md#when-to-edit-cached-history)按此拆分保留费和重读差价，四次持平的例子由 AI 自设。

第 9–11 页并发实验及第 7 节局限，另核第 23–24 页附录 B、C 的表 7、8。表 8 将两组 SWE-agent 运行的输入按前缀重新计价。每轮替换十轮以前的观察结果时，相对不编辑的费用随价比变化。表内命中率由供应商报告，不直接用来计算该比值。表 7 在受限容量下回放 16 个 Codex 会话，比较立即清理和 LazySweep 的实际时长。

## Limits

两组 SWE-agent 运行不共享相同的调用轨迹。单张 A100 的并发实验每个策略和容量的组合只有一次运行。固定轨迹且缓存常驻的费用分解不能直接预测这些运行的时延。未复跑模型、服务端或重新采集原始轨迹。
