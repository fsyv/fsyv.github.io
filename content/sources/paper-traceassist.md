---
title: "TraceAssist：轨迹测量、症状判决与解释审计"
date: 2026-12-10
draft: false
tags: [systems, measurement, evidence]
id: "0f131018-b980-45c4-8f74-1a13e85b72b5"
kind: source
maturity: seed
endorsement: not-applicable
read_status: partial
---

## Identity

- 作者：Sneh Patel、Yuvraj Sehgal、Mahsa Panahandeh、Francois Tetreault、Naser Ezzati-Jivan。
- 标题：*Let Code Measure, Let the LLM Explain: Answering Kernel Trace Questions with TraceAssist*。
- 版本：[arXiv:2612.12143v1](https://arxiv.org/abs/2612.12143v1)，首提2026-12-07T22:08:07Z，即12-08 06:08:07上海；12-09公告。本日补公告/遗漏，首提早于上轮12-09 07:30终点。
- 2026-12-10实读：[HTML](https://arxiv.org/html/2612.12143v1)§§3.1–3.7、4.2–4.5、5.1–5.6、6.1–6.3及Tables2–8；图只文字和图注，未PDF视觉、原轨迹或重跑模型。

## Evidence

§3给确定轨迹处理、线程/视图选择、findings和writer分工；§3.5明确成稿除verdict首行外只靠prompt约束，没有程序验证全部文字与findings一致。§4.3在各程序的全体轨迹上选门槛，§6.2明确开发基准而非heldout，thread_finder用较大模型，writer的prompt包含基线未获batch_server线程名。

Table6首轮在148正、356负的504个分级答案上，TraceAssist TP/FN/FP/TN为137/11/24/332，Codex为134/14/113/243；12个不可观察答案单列，首轮12/12弃答、第二轮11/12。§5.4的一人事后误报分类是机制解释线索，不是单因素因果消融。内容审计另取60个正例匹配答案，完全正确为23/60对12/60，不能与判决分母互换。§3.1说明尚未移植Ciena环境，不称工业实测。

## Frozen-results-and-check

研究员实际读取[naser/tracesymptoms固定e8f7cd9c6c0f3e68ec4f11d7aa69efb59f5832ac](https://github.com/naser/tracesymptoms/tree/e8f7cd9c6c0f3e68ec4f11d7aa69efb59f5832ac)（committer2026-11-24T05:40:36Z）的完整递归树、README、dataset/DATASET_CARD.md、[items.csv](https://github.com/naser/tracesymptoms/blob/e8f7cd9c6c0f3e68ec4f11d7aa69efb59f5832ac/dataset/items.csv)、[results.csv](https://github.com/naser/tracesymptoms/blob/e8f7cd9c6c0f3e68ec4f11d7aa69efb59f5832ac/dataset/results.csv)及analysis/content_audit/final_results.json。两CSV blob分别为7226d40a0f185bd701d3256d1e45abb1b8b2a7e3与e159900b530990d652dc14f78b54f2c2fa6a95ad。

JS按item_id连接258条真值，逐3612行由truth与verdict重归TP/FN/FP/TN，cannot_see单列；重算与全部发布outcome前缀0冲突。复得首轮计数，TraceAssist第2/3轮为136/12/24/332及138/10/22/334。没有运行作者scorer或调用模型，表中真值也未由原trace独立确认。

作者代码库[sneh2001patel/traceassist-icpe2027固定8cf12334b142510a16d8300ec0e2195d9b2f5b0e](https://github.com/sneh2001patel/traceassist-icpe2027/tree/8cf12334b142510a16d8300ec0e2195d9b2f5b0e)（2026-12-03T07:10:57Z）仅读README，声明frozen build a4162fd526b12d22与KB1d7092adf385d1ab；未独立验二进制fingerprint。

## Support-and-limits

支持[轨迹证据与故障判决](../notes/trace-evidence-and-diagnostic-verdicts.md)的机制、比较分母及文字解释边界。单机/单内核/30秒/单故障、无跨CPU唤醒测试、锁owner不可见与loopback截断限制外推。未下载原trace、未公开机器个人路径，未重跑模型、工业部署或因果处置。研究价值高、启发价值高，整体效果可靠性中；可取冻结表和复算不等于独立复现实验。
