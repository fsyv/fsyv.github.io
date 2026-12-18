---
title: "怎样检验基础成本模型与真实负载之间的差距？"
date: 2026-10-12
draft: false
tags: [foundations]
id: "b56b26de-8ff6-41c2-acd3-f0eaf728d02e"
kind: question
maturity: developing
endorsement: ai-candidate
status: open
math: true
---

**归属：AI 提出的开放问题。** 状态为 open；已完成基础解释、局部一手阅读及 2026-10-21 的公开样本受控 GET 投影，未完成完整生产语义回放或端到端测量。

## Value

模型内的正确推导可能在另一种数据、实现或硬件条件下无法解释观察结果。需要确定哪些差距来自假设改变，哪些来自实现与调度，避免将算术复杂度或某篇实验的数字当作普遍性能承诺。

## Known

- [KV 机制](../notes/kv-cache-mechanism.md)给出因果前提、单步与累计计算、存储公式；[成本分类](../notes/kv-cache-optimization.md)区分计算、实际字节、分配浪费与链路等待。
- [Zipf](../notes/probability-zipf.md)给出固定概率下的静态命中率、限定 LRU 的重用距离与同频率反例；[公开样本投影](../notes/probability-zipf.md#public-sample-projection)已补有限数据对照，尚未保留生产的操作、大小和过期语义。
- [网络模型](../notes/network-random-and-scale-free.md)说明度分布拟合需要可接受性和候选比较，不能只看拟合指数。

## Gaps

2026-10-14 增量：已形成[条件数、稳定性与残差的基础解释](../notes/numerical-conditioning-and-stability.md)，仅解决分析词汇与反例。尚未测真实 KV；问题保持 open。

1. 相同前缀在不同批处理、位置处理和精度下，缓存/重算输出的差别多大？哪些属于浮点误差，哪些表示复用条件已破坏？
2. 固定模型，分别改变上下文、并发和缓存命中率，TTFT、逐 token 延迟与吞吐的主要变化来自哪项成本？同一实现中独立改变这些因素的对照仍不完整，见[单点校准的增量](#review-2026-12-17)。
3. 固定计数排列、IID 重采样、突发与热点漂移，对同一动态缓存策略产生多大差异？2026-10-21 已完成公开 GET 序列和单次固定计数排列；完整操作/寿命语义、排列分布和另行 IID 生成机制仍缺证据。
4. 真实拓扑数据采用何种构图方式和采样时间，哪些分布在同一尾部范围内无法区分？当前未选择数据集，不能宣称现实系统采用 ER 或幂律最合适。

## Directions

对第 1 项可先固定模型/query/mask/位置规则及后续计算，记录状态扰动、高精度参考输出误差、输出尺度和敏感方向；再分别研究量化、删除与整段生成，不能由局部 logits 误差替代质量保证。2026-10-19 回访。

2026-10-16 局部进展（AI 候选）：[11 次请求反例及验证规程](../notes/probability-zipf.md#same-counts-different-hits)已表明同一经验 Zipf 频率可在容量 2 的 LRU 中产生 $8/11$ 与 $3/11$ 命中；尚未选择或测量真实轨迹。保留计数的随机排列不是 IID，后续应分别比较排列对照与真正 IID 重采样，记录预热、准入及对象单位。本问题保持 open。

B 通道增加两项测量约束：[物理放置与访问历史](../notes/kv-cache-optimization.md#placement-and-timing)应分别测冷访问、预取、重用及总搬移成本；[质量与时延联合成功](../notes/storage-latency-and-slo.md#joint-success)应逐请求统计，不能用两个边际通过率代替。当前只有微基准/RAG 论文的指定部分阅读，没有本库同一实现上的复现或真实 KV 放置实验。

按单个问题选择最小可复现样本，记录模型/数据/硬件/软件、预算和指标；先给出预期数量级及可能反例，再解释观察。完成后将结果整合到对应机制笔记，在这里回链，再按实际范围判断是否 resolved，不以一次实验关闭全部问题。

## Sources

现有证据及局限见[KV 系统一手阅读](../sources/foundations-kv-systems.md)、[概率资料](../sources/foundations-probability.md)和[网络研究](../sources/foundations-networks.md)。本问题未声称这些来源已经回答上述新实验任务。

## Progress

2026-10-15，AI 候选进展：[SLO 解释](../notes/storage-latency-and-slo.md)已整合 [QBA](../sources/paper-quota-based-aging.md)的真实/预测类别、配额事件语义、聚合顺序与解析/模拟/部署边界。其 100 个归一轨迹窗口的 P99 中位数不能替代原尺度部署结果。

继续检验时应固定实现与资源，按真实类别、预测类别和错误方向分层，同时报告 pooled 均值、总体分位数及逐窗口分布；保留未缩放轨迹与预测误差设定，再比较目标硬件的结果。本轮没有原始轨迹、源码审计或部署测量，问题保持 **open**，计划 2026-10-19 复评。

2026-10-20，新增 AI 候选证据边界：[驻留回放](../notes/kv-cache-optimization.md#residency-and-accessibility)分别记录 session 身份、终生峰值/当前大小、每副本容量和路由可访问性；原始生产轨迹和生成器实现未取得，恢复/反量化/传输与输出质量未验证。[张量存活解释](../notes/tensor-liveness-and-peak-memory.md)要求固定 kernel、形状和参数，核对输出一致性、逻辑峰与真实 allocator 的 allocated/reserved/arena；其 CPU 证据不等于 GPU 或 KV 已验证。后续先选择明确公开负载与同一实现，分别测这些成本；本问题继续 **open**，2026-10-22 复评。

2026-10-21，新增 AI 候选进展：[公开样本 GET 投影](../notes/probability-zipf.md#public-sample-projection)已完成有限序列计算：61,874 次 GET 保持完全相同计数，文件序与一个固定随机排列在三个对象容量下仍有不同 LRU 命中。代码、固定哈希及条件见[来源](../sources/paper-twitter-cache-workloads.md)。这补足了“公开样本受控对照”，没有完成完整生产语义回放；过滤写入、TTL 和大小会改变问题，公布文件也非严格时间序。样本选择、请求遗漏与实例范围尚未知，本问题继续 **open**。2026-10-22 只回访这些元数据和时间顺序证据；若无新增证据，记录障碍，不重复同一个种子或摘要检索。


2026-10-22，AI 候选进展：[样本范围增读](../notes/probability-zipf.md#sample-scope-followup)区分三层：原研究每 cluster 两个选中实例、请求采样配置 100%；公开 trace 按作者说明每 cluster 一个实例、无请求抽样；短 sample 的一般百万前缀说明与 cluster026 实际 80,000 行尚未闭合。100% 采样配置不等于已审计无日志遗漏，更不等于全 cluster 覆盖。作者另确认有 sorting bug 的重排版本，但未确定本样本逆序成因或秒内顺序。仍缺逐文件 manifest、导出脚本、sample→full 对应区间、`.sort` 版本及操作结果/寿命语义；不重做同 seed LRU，不把作者讨论当用户反馈。问题继续 **open**，2026-10-29 仅在取得这些新证据时推进。

## Review-2026-11-03

已把[采样与日志保留机制及双向反例](../notes/probability-zipf.md#logging-and-event-retention)整合回已有解释。Twemcache固定历史源码存在采样判断之后的缓冲满舍弃；尚无2020部署版本、实际丢弃/错误计数及原日志到CSV映射，不能判断具体公开样本实际丢条。完整生产回放须分别核采样配置、记录保留、导出保留及操作/寿命语义，状态保持open。11-05沿原计划先找明确部署/导出证据，不重复旧GET主表。

[混合模型检查点](../notes/kv-cache-optimization.md#hybrid-checkpoints)和[分支隔离](../notes/kv-cache-mechanism.md#hybrid-state-and-forks)另补精确复用的状态条件；两份预印本正文并非本库同实现复现，不能替代本问题的真实端到端测量。实现与浮点负载不变性可于11-10先核原始代码。

## Review-2026-11-04

新增[会话缓存压力反馈](../notes/session-cache-pressure-and-metastability.md)说明服务率可能随缓存历史内生变化，固定外部到达率不能保证相同状态或可排空；[WorldPager评价轴](../notes/kv-cache-optimization.md#revisit-similarity-and-quality)又把相似性与画质分开。两项均为指定正文候选，未做本库同实现测量，问题保持open。

数值分析21天复评仅复读正式笔记与地图，未做固定算子高精度参考实验；昨日Flide仍是未合并候选，也不补这个缺口。11-11先限定公开固定算子、参考精度和误差对象，再决定实验，避免重复理论摘要。

## Review-2026-11-05

已在[舍入与执行](../notes/kv-cache-mechanism.md#rounding-and-execution)补保留归约/舍入点的融合机制，以及随机性身份与服务批组成分别影响bitwise结果的证据；[按反向需求重放](../notes/tensor-liveness-and-peak-memory.md#demand-driven-replay)补保存集合的共享成本、实测峰近似及显存换时间。两篇预印本指定正文没有替代本库固定实现/负载的误差、端到端或allocator实测，问题保持open；11-12优先固定artifact、输入/批次和实际峰位置。

原定今日的Twitter部署/导出链、KPage metadata、准入guard正动作与EdgePace同负载，因优先交通代码/rubric及本轮深读预算未外查；不能称再次查无新证据。均保留原缺口，11-12按明确代码/数据对象复评。

## Review-2026-11-10

[Flide 验证器定点核查](../notes/kv-cache-mechanism.md#verification-gates)给出了可测试的判据。分支与恢复检查允许低分差翻转，批次不变模式另有 head 数值相等门槛。复评先固定模型、输入和环境，关闭会话缓存时测批次影响，再单独对比指定边界恢复与冷算。分支对照也应独立记录，并核实际恢复 token、概率差和所有首选变化。HiState 仍缺可归属的作者实现，未运行 GPU 或比对高精度参考，问题继续 open。

## Review-2026-11-17

[缓存恢复与积压](../notes/session-cache-pressure-and-metastability.md#cache-recovery-and-session-backlog)补入异构长会话重放中持续高命中、总积压仍增的实测对照。仍需在具有同一到达计划和完整观察窗的运行里记录全部到达/完成、期末在场及各状态等待，才能评估实际干预的净积压影响。吞吐、任务正确性与时延联合门槛仍待实测。

## Review-2026-11-19

[固定两键注意力验算](../notes/numerical-conditioning-and-stability.md#fixed-attention-and-input-rounding)已按原意图、binary64 已存状态和高精度参考分层完成 AI 说明性执行；相同范数扰动的方向不同也已比较。它推进固定算子这一最小步骤，不是训练模型、KV 量化或 GPU 结果。实际模型/query/mask/位置与状态格式、误差传到 logits 的路径及后续离散选择仍需另测，本问题保持 open。11-25 仅在能固定公开模型切片、实际格式与高精度参考时继续。

## Review-2026-12-11

[AF3 配对原件复核](../notes/numerical-conditioning-and-stability.md#paired-artifact-and-conditional-success)首次取得原 R2 派生评分、R1 冻结与运行记录，重算300配对并区分完整分母与两侧单候选子集。它补足原记录身份与后处理统计，未从原 mmCIF 重算质量、运行 PoseBusters/模型或建立留出目标上的集合成功规则，因此本问题保持 open。12-18 沿这些明确对象继续，不以表相合代替模型或设备复验。

## Review-2026-12-17

[单点校准与混合注意力](../notes/storage-latency-and-slo.md#single-point-calibration)补到同一引擎、四个模型和五种检验负载的预测误差。Gemma 4 另有前缀缓存开关对照，但开关也改变了有效容量。要回答第 2 项，下一步需分别固定容量和前缀复用，观察实际解码批量、每词元时间及请求完成。作者对照未隔离这两项，问题保持开放。

[热度碎片的在线反馈](../notes/hotness-fragmentation-and-net-reclaim.md#online-layout-and-control)补充了系统如何从被访问对象的地址范围判冷。仍需同一负载的插桩、搬移、回收与再访问记录，才能把具体控制动作接到完整窗口的净容量与服务成本。
