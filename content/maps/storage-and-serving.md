---
title: "存储与推理服务：放置、迁移与服务目标"
date: 2026-10-12
draft: false
tags: [storage, systems]
id: "ba99ecc2-b590-4773-acc9-c1de4848d42c"
kind: map
maturity: developing
endorsement: ai-candidate
---

## Overview

数据放在哪里、请求从哪里读、何时值得搬动，决定成本、可用性和时延。本图将故障结构、正常服务与重配置过程连起来；同时区分分布式副本、单机混合介质和 LLM 缓存这些不同对象。组织方式为 AI 候选。

## Prerequisites

先掌握副本提供替代副本这一基本目的，并区分永久数据丢失与暂时不可读。进入 LLM 分支前阅读[KV 为什么可复用](../notes/kv-cache-mechanism.md)与[缓存优化的不同成本](../notes/kv-cache-optimization.md)，避免把容量增加直接理解成访存更快。

## Reading

1. [为什么相同副本数仍有不同风险](../notes/storage-replica-reliability.md)：先看共同故障和修复窗口，理解可行落点为何受结构约束。
2. [为什么还要决定路由与迁移](../notes/storage-placement-and-migration.md)：在可行布局之间加入读写成本与到达过程，再读[在线重配置](../notes/storage-placement-and-migration.md#live-reconfiguration)中确认、路由与恢复的执行链；区分字节复制完成、全局完成和逐请求服务，再比较相同外生请求下的费用回本。
3. [平均时延、尾概率与 SLO](../notes/storage-latency-and-slo.md)：最后明确优化对象、真实/预测类别和窗口聚合顺序，再区分解析近似、模拟与部署，防止不同论文的“更快”被直接合并。

4. [陈旧记录下的概率准入与前缀保护](../notes/timestamped-admission-and-prefix-budgets.md)：在指标定义之后，分别理解外生状态的概率分配、校准数据覆盖和未解决标签占额；这些保证不自动适用于动作改变容量的真实集群。再看[宽作业迟开与信用预留](../notes/timestamped-admission-and-prefix-budgets.md#reserving-for-future-arrivals)。当两件窄作业占据处理器，先用到达间隔推算可能挡住几次请求，再问长期约束能否加强为每个前缀的界。

LLM 分支沿[精确与近似复用](../notes/kv-cache-mechanism.md#approximate-reuse)→[物理放置与计时](../notes/kv-cache-optimization.md#placement-and-timing)→[质量/时延联合成功](../notes/storage-latency-and-slo.md#joint-success)阅读：先检查复用改变了什么，再检查访问成本，最后判断请求是否成功。

若服务可以拒绝请求，接着读[总体达标与分组交付](../notes/storage-latency-and-slo.md#cohort-delivery)。先把拒绝的可答请求放回分母，计算最多有多少损失可以集中在一组，再用[窗口起点的间距](../notes/storage-latency-and-slo.md#monitoring-offsets)判断固定切窗会漏掉多长的连续违规。

[跨调用 KV 驻留](../notes/kv-cache-optimization.md#residency-and-accessibility)扩展容量问题：回收时限、对象表示和路由可访问性分别改变哪项成本？生产遥测的替身估计与 pooled 回放不能直接回答真实副本预算和请求耗时。

在迁移分支先问源端能提供什么信息。[仅靠分页的首次复制](../notes/storage-placement-and-migration.md#paginated-replication)用相同回复下的不同历史推导写入量，说明为什么仅知道表的最大行数还不足以估计迁移开销。再看[结束标志与读预算](../notes/storage-placement-and-migration.md#twenty-reads)，比较两种可排除的区间，理解为什么已经取得全部必要样本，有时还需再问一页才能少写一行。

然后固定同一个结束标志，比较[任意定位、只能前进和页末令牌](../notes/storage-placement-and-migration.md#cursor-contracts)。先检查能否从一页的第一键之后续读，再看重开扫描为何仍然无法替代这项权限。把这些预算用于具体数据库前，还要查令牌是否绑定同一快照。

[早转归属与恢复依赖](../notes/storage-placement-and-migration.md#early-ownership-and-recovery)在Squall之后比较另一种迁移协议：先交归属会把新写和旧数据分置两侧日志，须单列恢复依赖；作者未完成的恢复扩展不能当实现保证。LLM分支再读[直存控制与完成顺序](../notes/kv-cache-optimization.md#direct-storage-and-ordering)，区分payload直达GPU、CPU控制及同流依赖，比较性能前先核raw块设备与文件语义。

[结果新鲜度与实际控制路径](../notes/storage-latency-and-slo.md#freshness-and-actuation)接续SLO分支：先分清观测年龄和前景deadline，再比较Hold后的排空/恢复与后台吞吐；微秒决策不等于资源已让出，实测profile不等于最坏时限证明。

[模式诊断到端到端验证](../notes/storage-latency-and-slo.md#patterns-and-end-to-end)继续评价分支：先区分日志模式与根因，再核建议的语义和等价工作下配对总耗时；分类F1、建议减少或局部写步加速都不能跨过这些证据义务。

[轨迹证据与故障判决](../notes/trace-evidence-and-diagnostic-verdicts.md)在这一链条前再拆测量与判决：整条轨迹测到真实等待后，先核量级及所问阈值，再核完整解释。开发基准上的误报比较与工业根因、处置收益分别验证。

[固定实现与完成口径](../notes/storage-placement-and-migration.md#implementation-and-completion)把 Rocksteady 设计推进到历史代码的状态、重试与停表事件，区分后台重放结束、side log 提交和恢复证据。再看[同目标读值顺序](../notes/storage-placement-and-migration.md#client-visible-version-order)，把本地索引更新变为可以测试的客户端值与版本断言，并另行核查恢复摘要。

[最终产出 token 与能量](../notes/storage-latency-and-slo.md#accepted-tokens-and-energy)在同批量对照中分开板卡能量与平均时延。[单次缓存命中](../notes/kv-cache-mechanism.md#cached-context-energy)再问已缓存历史还增加多少生成成本，对零历史与长历史调用都扣除闲置功耗贡献。[逐请求能量归属](../notes/storage-latency-and-slo.md#request-energy-attribution)转向包含忙时底功耗的口径，解释如何对共同执行步骤、共享前缀和改变调度的反事实分账。

评估整个服务池时，转到[等待与忙卡准入](../notes/storage-latency-and-slo.md#waiting-and-pool-energy)。先看新收到的词元怎样改变派发判断，再比较固定到达与输出长度下四种组合的能量和时延达标率。此时空闲卡仍然通电，必须计入总量。

[混合模型检查点分层](../notes/kv-cache-optimization.md#hybrid-checkpoints)接续跨调用驻留：先核完整状态能否在匹配前缀处恢复，再按访问量与保留量安排KV和循环检查点。全请求尾部、命中差筛选子集均值及不同存储预算的基线必须分别比较；这不证明各混合引擎已组合。

[会话人口与缓存压力](../notes/session-cache-pressure-and-metastability.md)接在跨调用驻留之后：先识别tool期的未来前缀需求，再理解延迟—会话寿命—miss重算反馈。再读[持续高命中与系统积压](../notes/session-cache-pressure-and-metastability.md#cache-recovery-and-session-backlog)，按命中窗口、净流出和固定到达队列的完整交付分别理解恢复。

了解缓存压力后，再读[全未命中下的更新过程](../notes/session-cache-pressure-and-metastability.md#all-miss-renewal)。先数总剩余工作，再看完成会话的构成，避免用陷阱吞吐替代排空阈值。

回到混合模型的[等待期准入](../notes/session-cache-pressure-and-metastability.md#recovery-obligations)，区分回收物理页和缩短恢复计划。对照只追加与频繁改写时的两组消融，再按整个会话的时延目标比较动态准入和固定上限。

再看[四副本的路由与完成时限](../notes/session-cache-pressure-and-metastability.md#fleet-deadlines)。先按计划到达划定同一批会话，纳入准入等待和未完成者，再逐档比较按时完成数，解释为何中位耗时和尾部耗时都较短的策略仍会在中间两档落后。

[汇总等待与整项任务时限](../notes/session-cache-pressure-and-metastability.md#final-call-and-task)把同一项任务的两个计时起点分开。先看客户端排队如何影响汇总，再区分逐项同时达标与整组分位数达标。

[工具并发与批次收尾](../notes/storage-latency-and-slo.md#batch-completion-and-environment)与开放到达的缓存陷阱使用不同负载。先看固定任务集怎样在工具槽位受限时供给推理工作，再区分末任务终止、最后一段的长度以及会话成功。

[服务配置与排队放大](../notes/storage-latency-and-slo.md#configuration-and-queueing)接续端到端目标：先核版本/分块 prefill，再核持续负载与吞吐不足，最后读时延分位数。它说明缓存结构之外的配置如何影响比较，不把残差全部归于单一架构。

[单点校准的适用范围](../notes/storage-latency-and-slo.md#single-point-calibration)接着问同一引擎能否只测一个负载就估计其他负载。先比较逐次与分组误差，再检查混合注意力的容量分配和实际批量。

[同键版本顺序](../notes/storage-placement-and-migration.md#version-order-during-handoff)接续固定实现：先区分分配下界与单键已有版本，再核对新写确认和后台回放的先后。这个历史分支的静态推演给出恢复实验前应检查的正常执行条件。

[遥测与控制后的瞬态](../notes/telemetry-response-and-control-sufficiency.md)接续 SLO 指标：先核所调控制与所观测统计是否匹配，再比较静态增益与完整响应曲线。参考 Jackson 网络的充分性不自动适用于缓存反馈或真实服务率。

[压缩记录与物理邻接](../notes/record-reordering-and-compression-granularity.md)另开持久布局分支，接在放置概念之后：先看相似块能否共享匹配历史，再把逻辑恢复映射、存储空间与写入和随机读代价一起比较。它不改变副本数，也不是 KV 的近似删除。

[CLOCK 的平均容量近似](../notes/clock-ttl-approximation-and-capacity.md)接在放置与服务指标之后：固定等大小对象与外生请求，先求长期命中，再问共同计时是否保留真实槽位约束。其 Poisson 单槽反例解释平均容量匹配为何仍可偏离原策略，不提供 KV 或协同学习的服务保证。

## Compute-and-transport-granularity

在服务指标与会话完成之后，读[预填宽度、层间让出和传输行组](../notes/prefill-layer-slicing-and-transport-granularity.md)。先解释三个粒度分别占用哪种资源，再读同请求集的输出速率、全部SLO达标与完整会话时长，避免把激活压缩当KV压缩，或把一种排名替代另一种。

[异步结果与服务观测](../notes/kv-cache-optimization.md#async-result-and-service-observation)接续直存执行路径：入队、I/O返回字节数、内容比较与服务脚本通过分别验收。作者固定测试和脚本只读，未验证实际集成结果传播与故障行为。

## Sources

阅读范围是本次记录，不能由“经典”或发表场所替代。完整作者与版本见各来源页。

| 分支 | 来源与用途 | 本次范围 |
| --- | --- | --- |
| 可靠性基础 | [副本放置、修复速度与可靠性](../sources/paper-replica-placement-reliability.md)：修复速度与组合风险；[分层故障域中的副本放置](../sources/paper-hierarchical-failure-domains.md)：树形共同故障；[Kinesis：结构与在线选择相结合的放置](../sources/paper-kinesis.md)：隔离结构与选择自由 | A01 第 1—3 节及第 4 节比较机制；其余摘要 |
| 资源利用 | [SRS：同时考虑机架与存储利用率的放置](../sources/paper-storage-rack-sensitive-placement.md)：机架与节点容量一起参与启发式 | 作者 PDF 主要章节，未逐格核表 |
| 放置目标 | [纠删码存储的平均时延与成本联合优化](../sources/paper-erasure-coded-latency-cost.md)：平均时延/成本；[纠删码存储中的尾时延优化](../sources/paper-erasure-coded-tail-latency.md)：尾概率；[容量与负载约束下的地理数据放置](../sources/paper-capacity-load-data-placement.md)：容量、负载与传输成本 | 摘要 |
| 迁移与动态管理 | [CRANE：副本迁移过程的调度](../sources/paper-crane.md)：过渡过程；[冷热对象的复制、读路由与迁移](../sources/paper-hot-cold-object-migration.md)：冷热、路由和成本；[边缘云 SaaS 的多目标副本放置与迁移](../sources/paper-edge-cloud-multiobjective-replication.md)：多目标与热点；[边缘节点的动态去中心化副本策略](../sources/paper-decentralized-edge-replication.md)：去中心化创建/删除 | CRANE §III–VI 指定部分；冷热对象模型、启发式与 §6.2 指定部分；其余摘要 |
| 在线迁移协议 | [Squall](../sources/paper-squall.md)：路由复查、按需拉取、副本确认、恢复与节流的相互约束 | SIGMOD 2015 pp.301–309 §2.3–7.6 指定部分；同机架闭环负载，未审代码或复现，不能替代跨中心 SLO |
| 早转归属的迁移 | [Rocksteady](../sources/paper-rocksteady.md)：按需读、新写日志与恢复依赖；字节率和请求完成可反向 | 2017指定§3–4/两页视觉；11-02新增作者历史提交指定函数，未运行/故障注入或证明完整恢复 |
| GPU直存执行 | [uGDS](../sources/paper-ugds.md)：CPU用户态控制、SSD→GPU DMA与完成依赖 | v1指定正文；v1/v2 HTML及README旧范围保留，11-30增读固定async/API/I/O、原测试与e2e bench代码；未运行，无新增性能或同语义实测 |
| 投机解码能量 | [Only Accepted Tokens Count](../sources/paper-speculative-decoding-energy.md)：被拒候选成本、最终输出分母与批量/时延取舍 | v1指定正文/Tables1–4；GPU板卡与静态批次，prefill能量边界待代码，非线上SLO |
| 混合设备 | [Harmonia：混合存储中的放置与迁移协调](../sources/paper-harmonia.md)：设备上的放置/迁移协调 | v4 摘要，不能直接替代副本模型 |
| KV 访问 | [KV 卸载中的互连瓶颈](../sources/paper-kv-offloading-bottlenecks.md)：CPU 卸载互连；[异步预取 KV：用计算覆盖访存等待](../sources/paper-asynchronous-kv-prefetching.md)：L2 预取；[Kelle：KV 缓存与 eDRAM 协同设计](../sources/paper-kelle.md)：eDRAM 维护 | 摘要，属不同硬件层次 |
| 放置与质量约束 | [Grace-Blackwell 微基准](../sources/paper-grace-blackwell-unified-memory.md)：物理放置、访问历史与计时边界；[CacheSmith](../sources/paper-cachesmith.md)：近似复用与质量/TTFT 联合成功 | v1 指定部分正文，未复现；微基准的 KV 应用仅为候选推论 |
| 服务编排 | [Nuska：分离推理的阶段感知通信调度](../sources/paper-stage-aware-communication.md)：依赖阶段和 TTFT；[OServe：随工作负载改变模型部署](../sources/paper-oserve.md)：负载构成改变部署；[WWW.Serve：去中心化 LLM 服务互联](../sources/paper-www-serve.md)：自主参与和请求分发 | 当前版本摘要 |
| 预测调度与尾部评价 | [QBA：预测引导调度中的配额老化](../sources/paper-quota-based-aging.md)：短请求完成事件、长请求晋升与预测错误；为 SLO 基础提供具体统计口径案例 | v1 §II/III/IV指定部分及Table II；归一轨迹模拟未复现，不是部署或无条件无饥饿保证 |
| 准入与保证层次 | [带时间戳容量记录的预算准入](../sources/paper-timestamped-admission.md)：概率风险、精确校准与逐前缀账本 | v1 指定正文/证明/Table I；guard 实验零正动作，未验证实际有效准入或内生容量 |
| 调度目标扩展 | [GCOS：结合模型与数据复用的绿色调度](../sources/paper-gcos.md)：缓存复用、成本与碳排放；[ARO：遥测驱动的异构集群编排](../sources/paper-aro.md)：遥测与异构资源 | S03 摘要；S04 网页部分且存在证据缺口 |
| 方法分类 | [数据复制与放置策略综述](../sources/paper-replication-placement-survey.md)：动态、元启发式、多准则与学习路线 | 仅摘要，不能据此排名 |
| 待补原文 | [十篇已核题录的文献](../questions/storage-source-evidence.md#metadata-only)：广域片段、多源迁移、预测、RLRP、云边端、早期放置、RPCE、RTT、OASIS、Laser | 题录；不承担机制和数值结论 |

[四位 KV 的内核与完整请求成本](../notes/kv-cache-optimization.md#four-bit-kernels-and-request-cost)接在表示与访问成本之后：先核软件解码的指令预算和等待重叠，再比较整步解码、实际混合表示容量与完整请求。H200 对照中，容量与 decode TPOT 的改善仍可被 prefill 抵消；质量配置和任务输入输出比例须随结果一起读取。

读[混长批次的分段对照](../notes/kv-cache-optimization.md#wavefit-splits)时，先按相同输入比较完整解码一步，再看固定缓存容量、分别放入最大批量的吞吐。前者能检验单步等待，后者还包含多装几条序列的收益。

## Inference-migration

[同模型活迁移](../notes/kv-cache-optimization.md#live-migration-and-log-backlog)是读取传输成本之后的专门分支：源继续服务也继续产生日志，最终积压可使增量迁移比快照更慢。其用户停顿与源释放分项提供测量类比，但不替代持久副本迁移的一致性和故障恢复证据。


## Field-failure-calibration

[年度故障计数与修复风险](../notes/storage-replica-reliability.md#annual-counts-and-repair-risk)接在故障域与修复窗口之后：用同一型号×年群体区分点预测、区间覆盖和宽度，再检查年度共冲击能否对应实际短修复窗。现场年度数据补充模型证据，但不能直接识别阵列内的联合失效或替代修复策略。

[控制影响的传播次序](../notes/telemetry-response-and-control-sufficiency.md#propagation-order-and-independent-check)补充静态与双时统计的区别：两级稳定队列中，外部到达对下游占用的响应从二阶时间项开始，本地自协方差却从一阶开始。先固定控制直接改变的跳转，再选择遥测；参考模型复算不替代真实服务的动态验证。

[隐藏信息与动态检测成本](../notes/telemetry-response-and-control-sufficiency.md#hidden-score-and-testing-cost)补遥测分支：校准边际 score 后，检测可能只剩短暂的动态信号，有限阶跃验收与完整控制充分性分别判断；模型正态功效投影不等于生产测量成本。

## Connections

放置与缓存都在有限资源下选择数据，但语义不同：可重新取得的缓存可以淘汰，承担持久性的副本还需满足恢复与一致性条件。[协同缓存的学习目标](../notes/cooperative-caching-and-learning.md)帮助理解命中与路由的耦合；其中的价值分解条件不能直接推广到副本迁移。

GPU 内预取、跨 PCIe 卸载和跨中心搬运都涉及数据移动，属于潜在结构相似；它们的可重叠计算、失败语义与可用带宽不同，须分别核验。

[生态与动力学地图](ecology-and-dynamics.md)区分局部恢复、状态边界与扰动过程。它与修复速度、共同故障结构及服务评价有结构类比；真实存储存在离散重配置和人工控制，尚未建立动力系统映射或经验联系，不能用生态预警统计量直接推断故障风险。

**可恢复表示的边界：**[选择性历史KV重建](../notes/kv-cache-optimization.md#selective-reconstruction)把恢复质量、共享predictor驻留和恢复时间加入字节成本；它是特定推理对象的条件解释，不替代协同缓存或存储迁移的端到端验证。

[联合请求长度与服务预测](../notes/joint-request-lengths-and-serving-prediction.md)接在逐请求驻留与排队之后：相同输入、输出边际仍可能有不同配对，导致累计驻留和预测误差不同。微基准迁移仅限同GPU与指定单模型范围，平均量不构成保守SLO。

[近似 KV 改变生成工作量](../notes/approximate-kv-and-generated-work.md)接在服务配置和联合成功之后：先核近似状态是否改变推理长度，再比较首 token 与完整请求；冷编译摊销与热服务计时分别验收，读数不能混成一个速度比。

## Object-layout-and-shared-state

[热度碎片与净回收](../notes/hotness-fragmentation-and-net-reclaim.md)接在压缩记录重排之后：先区分相似块共享匹配历史与热对象共占回收页，再将全冷页比例、压缩池驻留和完整回收窗口计入净收益。相同冷字节比例不代表相同可回收容量，原静态布局预先给定且未计在线识别/搬移成本，不是在线搬移结论。

沿此问题读[在线布局与回收反馈](../notes/hotness-fragmentation-and-net-reclaim.md#online-layout-and-control)。先算同样的访问怎样改变判冷门槛，再比较只重排时的驻留集和另测的前端开销，区分控制动作与最终回收量。

[共享祖先与沙箱放置](../notes/lineage-sharing-and-sandbox-placement.md)接在放置/迁移之后：先核恢复是否保留物理共享，再按身份去重驻留和祖先传输，最后加入工具争用与任务完成。应用边界检查点不替代持久副本恢复，较少字节也不单独证明尾延迟改善。

## Shared-compute-and-physical-kv

[公共投机步骤与请求预算](../notes/speculation-externality-and-request-budgets.md)接在投机产出和逐请求时延之后：先解释所有请求共同等待而接受数不同，再核cap参照、计时窗口及消融，平均吞吐不替代每请求收益。

[CPU KV物理提交与准入](../notes/cpu-kv-commit-return-and-admission.md)接在分页、驻留和排队之后：分清首次写入、整页归还、未来KV预约，再比较调好的slot加排队基线。物理容量增加仍须单独核CPU饱和与跨轮复用。

## Evaluation-and-decision

在[逐请求服务目标](../notes/storage-latency-and-slo.md)之后，用[首块与完整交付](../notes/storage-latency-and-slo.md#response-chunks-and-completion)检查接口与客户端是否测到同一事件。再看[同一批 vLLM 请求的首块与长度](../notes/storage-latency-and-slo.md#first-chunk-and-length)，先核对哪些请求进入计时分母，再区分文本长度能筛出的异常和必须查看实际内容才能判断的完整性。

接着用[缓存容量给出的输出长度上界](../notes/storage-latency-and-slo.md#capacity-and-output-length)复核同一轮中首块及时且通过字符门槛的请求。按指定的分词和非滑窗配置，先看三块缓存能容纳多少提示和已生成词元，再判断哪些返回即使字符够长也不可能生成足量词元。

再读[基准保真与部署选择](../notes/benchmark-fidelity-and-deployment-choice.md)，先保留真实调用依赖，再看并列集合允许哪些配置和损失。分数误差与实际选择错误分别评价。

[固定直存调用链的结果检查](../notes/kv-cache-optimization.md#application-result-validation)接在完成顺序之后，区分参数保活、完成通知和 I/O 结果验收。[取消与远端回收](../notes/storage-latency-and-slo.md#cancellation-and-reclamation)接在工具批次收尾之后，把本地终止与目标消失分项记账；两者只共享“局部确认须对应具体义务”的结构，不互相替代系统证据。

## Questions

[来源证据补全](../questions/storage-source-evidence.md)决定哪些机制还不能进入解释；[迁移收益如何计入过渡代价](../questions/storage-migration-evaluation.md)决定怎样比较动态策略。当前范围支持基本分析路径，不支持把不同论文拼成统一最优算法。

[基础模型与负载差距](../questions/foundations-validation.md)继续核验预测误差、容量及归一轨迹下的结论能否迁移到原尺度部署；候选解释没有关闭这些实验缺口。

## Trace-identity-and-execution

[KV trace身份与回放调度](../notes/kv-trace-identity-and-replay-schedule.md)接在对象可复用与服务目标之后：先保完整前缀身份，再核重命名下的状态转移，最后确定并发准入、锁定期及失败残留。服务块与提供块的命中分母不同，聚合接近也须检查逐请求结果；不能以压缩无损直接证明回放代表真实引擎。12-15优先精确build、原矩阵和引擎joins，或具体引擎所需事件集合。

[返回主题地图](../maps/_index.md)。

## Workload-guarantees-and-pooled-memory

[SCW 执行覆盖与安全](../notes/scw-execution-coverage-and-safety.md)接在在线重配置与结果验收之后：先列实际持久化步骤和可能的中间崩溃状态，再问工作负载的全称定理覆盖什么。执行域、可信语义、安全和活性分别判断，不能用一个组件定理替整个服务保证。

[跨阶段池化与逐层回收](../notes/kv-cache-optimization.md#cross-phase-pooling-and-layer-reclaim)接在分页与 CPU 物理提交之后：当前少读不等于历史少存，迁出字节不等于回收整块；逐层分配解除绑定后，再比较热缓存占用、远程访问与并发。它不替代持久副本的故障语义。


## Scale-out-and-service

[扩容带宽与净联合达标](../notes/storage-latency-and-slo.md#scale-out-bandwidth-and-joint-success)接在逐请求联合成功和迁移期服务评价之后：权重传输会挤占当前通信，也会提前新容量可用；先预测同一批请求的得失，再核带宽撤回和实际逐请求结果。总达标提高允许少数请求变慢，不构成逐请求硬保证；权重/KV 扩容也不替代持久副本的恢复语义。


## Precision-and-dependent-caching

[动态位宽与对外提交](../notes/kv-cache-optimization.md#dynamic-precision-and-output-commit)接在物理容量回收与逐请求服务目标之后：整块归还、默认近似和验证后外发分别验收。延迟验证另占host与HBM资源，完整方案的达标提高不能全部归于降位。

[混合恢复集合的条件价值](../notes/kv-cache-optimization.md#conditional-value-of-recovery-sets)接在前缀共享与分层加载之后：必要对象互补、完整恢复点可替代，淘汰费用随其余驻留和所在层级变化。AppendixB的资源增强竞争比与多rank系统实测属于不同证据范围，prefill吞吐不替代完整decode交付。

接着读[只剩一个槽时保留哪个检查点](../notes/kv-cache-optimization.md#checkpoint-choice-before-arrival)，把已知请求的恢复费、对象的分段价格和未知请求的期望节省分开。回载变慢时，即使两个选择都变贵，较少命中的状态也可能更值得留。
