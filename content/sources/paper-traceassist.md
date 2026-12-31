---
title: "TraceAssist：轨迹测量、症状判决与解释审计"
date: 2026-12-10
draft: false
tags: [systems, measurement, evidence]
id: "0f131018-b980-45c4-8f74-1a13e85b72b5"
kind: source
maturity: developing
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

支持[轨迹证据与故障判决](../notes/trace-evidence-and-diagnostic-verdicts.md)的机制、比较分母及文字解释边界。单机/单内核/30秒/单故障、无跨CPU唤醒测试、锁owner不可见与loopback截断限制外推。12 月 10 日未下载原轨迹，未重跑模型、工业部署或因果处置。研究价值高、启发价值高，整体效果可靠性中；可取冻结表和复算不等于独立复现实验。

## Paired-records

2026-12-24 复核。Patel 等的预印本仍为 v1。作者的[工具仓库新提交](https://github.com/sneh2001patel/traceassist-icpe2027/commit/04ce6381fd96b90327cd4e2f1b11f32c1ace44db)于 2026-12-17 16:43:23 UTC 补入 48 份症状表。[目录说明](https://github.com/sneh2001patel/traceassist-icpe2027/blob/04ce6381fd96b90327cd4e2f1b11f32c1ace44db/bench/README.md)和[调度延迟表](https://github.com/sneh2001patel/traceassist-icpe2027/blob/04ce6381fd96b90327cd4e2f1b11f32c1ace44db/bench/blueprint_results/21_scheduling_delay.md)说明表中是原三轮旧答卷，列出了路由与作者的事后解释。没有据此认定新的诊断规则已经运行。

- 实读上述说明及调度延迟表。程序读取 48 份表的逐题判决行，按题号、轨迹、措辞、轮次核对上文冻结的两份 CSV。516 条措辞记录的真值与 1,548 次三轮判决均相符。没有逐篇审核全部事后归因。
- 定点读 [run1](https://github.com/sneh2001patel/traceassist-icpe2027/tree/04ce6381fd96b90327cd4e2f1b11f32c1ace44db/bench/results/traceassist/run1)、[run2](https://github.com/sneh2001patel/traceassist-icpe2027/tree/04ce6381fd96b90327cd4e2f1b11f32c1ace44db/bench/results/traceassist/run2)、[run3](https://github.com/sneh2001patel/traceassist-icpe2027/tree/04ce6381fd96b90327cd4e2f1b11f32c1ace44db/bench/results/traceassist/run3) 中两条轨迹的 Q40a、Q40b 共十二份 JSON。核问题、回答、首行、分析路由和目标线程，并比对记录中的构建与知识库标识。未从二进制重建标识。
- 例证为第三轮单次长等待的[精确问法](https://github.com/sneh2001patel/traceassist-icpe2027/blob/04ce6381fd96b90327cd4e2f1b11f32c1ace44db/bench/results/traceassist/run3/Q40a__ticker-5f2b.json)及[日常问法](https://github.com/sneh2001patel/traceassist-icpe2027/blob/04ce6381fd96b90327cd4e2f1b11f32c1ace44db/bench/results/traceassist/run3/Q40b__ticker-5f2b.json)，以及高频等待的[精确问法](https://github.com/sneh2001patel/traceassist-icpe2027/blob/04ce6381fd96b90327cd4e2f1b11f32c1ace44db/bench/results/traceassist/run3/Q40a__ticker-1759.json)及[日常问法](https://github.com/sneh2001patel/traceassist-icpe2027/blob/04ce6381fd96b90327cd4e2f1b11f32c1ace44db/bench/results/traceassist/run3/Q40b__ticker-1759.json)。两题同属 Q40，在调度延迟表的错误说明中均被作者归为按时间占比判断。

[三轮错误分布与配对](../notes/trace-evidence-and-diagnostic-verdicts.md#repeated-verdicts)由 AI 重计。对每个可评分的措辞记录，真值为有且未报有，或真值为无却报有，均计一次错误。再按题号、轨迹配对比较错误次数。JSON 记有分析所得条数，未凭此当成完整测量清单。截至 12 月 24 日，答卷写到的数字可以重判，原轨迹真值、每项测量和模型内部理由仍未核实。

## Ticker-1759

2026 年 12 月 31 日复查预印本题录和摘要，仍为 v1。新增证据来自 Sneh Patel 于 2026 年 11 月 24 日发布的 [TraceAssist: Answering Kernel Trace Questions in Natural Language](https://doi.org/10.5281/zenodo.24489091)（Zenodo，CC BY 4.0），以及上文 12 月 17 日的工具仓提交。以下只核 Q40 在一条轨迹上的回答。

### Inputs

按[数据说明](https://github.com/sneh2001patel/traceassist-icpe2027/blob/04ce6381fd96b90327cd4e2f1b11f32c1ace44db/data/README.md)定位 [ticker-1759 单个归档](https://zenodo.org/api/records/24489091/files/ticker-1759.tar.xz/content)，共 9,538,248 字节。其 SHA-256 为 `365763b3ed42e1a04cc6f737bb546001259c3a707a8394d3c132081f3b96377c`，与[校验表](https://github.com/sneh2001patel/traceassist-icpe2027/blob/04ce6381fd96b90327cd4e2f1b11f32c1ace44db/data/SHA256SUMS)相符。另看了[该场景目录](https://github.com/sneh2001patel/traceassist-icpe2027/tree/04ce6381fd96b90327cd4e2f1b11f32c1ace44db/bench/runs/ticker-1759)中的采集记录和真值文件开头。

按归档内 `trace/kernel/metadata` 的 CTF 2 格式扫描 16 条流、17 个包共 2,039,214 条事件，核对包边界和各流时间顺序。包内丢弃计数均为零。全流首事件到最晚包尾相距 30,820.134902 毫秒。只提取与采样线程及两个最长片段有关的调度事件，两个片段都在第 3 号处理器。

[两种等待的复算](../notes/trace-evidence-and-diagnostic-verdicts.md#two-starts)把 `sched_waking` 或线程仍可运行时的切出（`sched_switch` 中 `prev_state=0`）配至下次切入。首次等待从 `sched_process_fork` 起算。另以 `sched_wakeup` 代替普通唤醒起点作对照。原始事件的时间差与答卷数字吻合只支持这一重建口径，未重建 Trace Compass 的完整状态系统。

### Plans-and-code

复读上述 run1、run2、run3 中 `Q40a__ticker-1759.json` 和 `Q40b__ticker-1759.json` 的提问、回答、判决、分析计划、结果条数与构建标识。三轮均选中同一采样线程和调度延迟分析，计划的起止时间均为空。精确问法每次都命中 `once` 并查找慢周期，日常问法三次均未触发。精确问法三轮都列出 98 次，日常问法只在第三轮列出。六份记录声明的构建和知识库标识相同。

同一提交的 `AnswerPipeline.java` 中，[慢周期触发条件](https://github.com/sneh2001patel/traceassist-icpe2027/blob/04ce6381fd96b90327cd4e2f1b11f32c1ace44db/traceassist/plugin/src/org/eclipse/tracecompass/helloworld/ui/views/AnswerPipeline.java#L8715-L8758)和[窗口选择](https://github.com/sneh2001patel/traceassist-icpe2027/blob/04ce6381fd96b90327cd4e2f1b11f32c1ace44db/traceassist/plugin/src/org/eclipse/tracecompass/helloworld/ui/views/AnswerPipeline.java#L9301-L9356)说明何时在全轨迹以外另取片段。[逐窗分支](https://github.com/sneh2001patel/traceassist-icpe2027/blob/04ce6381fd96b90327cd4e2f1b11f32c1ace44db/traceassist/plugin/src/org/eclipse/tracecompass/helloworld/ui/views/AnswerPipeline.java#L2997-L3043)显示，已有局部窗口时，整段仍做相应调度统计，随后跳过整段的占用分析。

[调度延迟](https://github.com/sneh2001patel/traceassist-icpe2027/blob/04ce6381fd96b90327cd4e2f1b11f32c1ace44db/traceassist/plugin/src/org/eclipse/tracecompass/helloworld/ui/views/AnswerPipeline.java#L3545-L3625)按前一状态区分阻塞和运行。前者的最大值写入 `worst_ms`，后者写入 `preempted_longest_ms`，达到 1 或 10 毫秒的次数合并统计。[占用分析](https://github.com/sneh2001patel/traceassist-icpe2027/blob/04ce6381fd96b90327cd4e2f1b11f32c1ace44db/traceassist/plugin/src/org/eclipse/tracecompass/helloworld/ui/views/AnswerPipeline.java#L4224-L4255)用全部就绪等待更新 `longest_wait_ms`，未紧随运行的等待都会计入排队。

这解释了[最大值与计数可覆盖不同事件](../notes/trace-evidence-and-diagnostic-verdicts.md#counts-and-maxima)。未独立验证二进制、重跑模型或获得每次生成所见的完整测量清单。
