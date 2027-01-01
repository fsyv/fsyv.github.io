---
title: "从注意力到 Transformer 与推理资源"
date: 2026-10-12
draft: false
tags: [foundations]
id: "0e502ceb-bb1a-4a27-b2c5-c8c320efdc99"
kind: map
maturity: developing
endorsement: ai-candidate
---

本地图回答两类相连的问题：模型如何计算下一 token 的分布，以及反复生成时如何复用状态、控制资源成本。架构事实、算术复杂度和实测性能分开阅读；AI 提出的顺序不代表用户已确认所有结论。

## Prerequisites

需要矩阵乘法、向量维度、概率归一化和对数。若希望理解训练目标，先读[交叉熵从最大似然产生的推导](../notes/probability-cross-entropy.md)；概率与拓扑的其他工具见[概率与网络地图](probability-and-networks.md)。

## Route

1. [QKV、因果掩码与多头](../notes/attention-qkv.md)：先把一次表示更新的输入、输出和连接范围算清。
2. [GPT 式生成的完整计算链](../notes/transformer-generation.md)：把嵌入、注意力、MLP、残差/LN、输出分布和采样串起来，区分训练与自由生成。
3. [KV 为何可复用](../notes/kv-cache-mechanism.md)：由因果性推出状态不变，再分别计算单步、全过程和存储成本。
4. [缓存优化减少的不同成本](../notes/kv-cache-optimization.md)：在机制明确后比较分页、共享、压缩、卸载与访问优化；放置受控微基准说明计时边界，再用[远程加载与重算](../notes/kv-cache-optimization.md#remote-load-or-recompute)检查有效带宽和固定开销是否使命中值得兑现。
5. [跨调用驻留与可访问性](../notes/kv-cache-optimization.md#residency-and-accessibility)：再区分闲置时限、量化表示、路由身份及重建调用率，避免将 pooled 容量回放视为真实每副本/时延/质量结论。
6. [逐请求质量与时延联合成功](../notes/storage-latency-and-slo.md#joint-success)：在理解精确与近似复用之后，判断节省计算是否同时达到任务质量和 TTFT 目标；两个边际通过率不能替代交集。

在标准KV复用之后，读[混合层完整状态与分支隔离](../notes/kv-cache-mechanism.md#hybrid-state-and-forks)，再读[历史检查点的访问/保留量](../notes/kv-cache-optimization.md#hybrid-checkpoints)。先确认匹配边界可恢复，再决定状态放在哪一层；共享主干还须隔离兄弟分支，精确算术语义与浮点负载不变性分别检查。

[稀疏索引与前缀复用](../notes/kv-cache-mechanism.md#sparse-index-and-prefix-reuse)提供另一种恢复条件。先追踪新查询如何选取历史位置，再判断主机与 GPU 上的哪些副本能安全回收。最后在相同解码器下区分读取变快与免去重算。

[循环层的读写与前缀共享](../notes/kv-cache-mechanism.md#loop-writes)再问同一槽位里装的数值是否相同。先找两种策略第一次读取不同历史的位置，再看它能否影响下一层要保存的键和值。若前缀中途换过策略，还要核对各段边界。

[舍入与执行条件](../notes/kv-cache-mechanism.md#rounding-and-execution)接在逻辑依赖与分支隔离之后：先固定随机性身份、输入和批组成，再核归约/舍入边界，最后单独比较容量与调度改变后的请求分组。ExactLoop的有限bitwise实验不等于完整服务任意负载或跨硬件恒同。

[非前缀修复的上下文兼容](../notes/kv-cache-mechanism.md#contextual-compatibility)接在精确前缀与近似复用之后：先区分位置对齐和跨块条件化，再比较插入 full 目标与在当前 reuse 前文重算；条件 Q*、已知目标和 token 预算不能替代总体质量与部署时延。

[配置与排队](../notes/storage-latency-and-slo.md#configuration-and-queueing)将引擎比较接到服务负载：先匹配历史版本的分块 prefill，再分开小吞吐缺口与累积 TTFT；不把旧版本比较当当前排名。

[单点校准与容量](../notes/storage-latency-and-slo.md#single-point-calibration)把预测接到这条路径上。混合注意力要分别给滑窗和全注意力留空间，前缀缓存开关还可能改变长请求的并行上限。

读完混合状态的分叉与恢复，再看[Flide 验证门槛](../notes/kv-cache-mechanism.md#verification-gates)，先理解执行依赖、head 数值比较和首选容忍条件，再读[固定量化配置的对照](../notes/kv-cache-mechanism.md#quantization-and-validation)，区别同精度执行路径的验收和切换精度的误差。

若要判断如何分配精度，先从[键误差对注意力权重比的影响](../notes/numerical-conditioning-and-stability.md#key-error-direction)理解查询看到了哪些误差，再读[只够保护一层键的预算](../notes/numerical-conditioning-and-stability.md#one-layer-budget)。在相同额外字节下，按键的重构误差选层和按答案损失选层可能给出不同结果。

[四位 KV 的内核与完整请求成本](../notes/kv-cache-optimization.md#four-bit-kernels-and-request-cost)接在表示与访问成本之后：先核软件解码的指令预算和等待重叠，再比较整步解码、实际混合表示容量与完整请求。H200 对照中，容量与 decode TPOT 的改善仍可被 prefill 抵消；质量配置和任务输入输出比例须随结果一起读取。

沿着同一条路径看[长短序列同批时的线程块分配](../notes/kv-cache-optimization.md#wavefit-splits)。先根据每段需要的 KV 头数算出一波能容纳多少段，再权衡最长一段的完成时间与合并开销。比较两个四位内核之前，应查清基线能否为每个批次单独调整分段。

读完[有限槽的选择](../notes/kv-cache-optimization.md#attention-gates-and-eviction)，可用[分片摘要与最新值](../notes/kv-cache-optimization.md#merged-counts-and-latest-values)检验另一层要求。先从计数损失推出哪些类必在，再追踪同一类的最后一次更新是否随分片保留下来。若更新已被抵消，接着比较[禁止回查时必须区分的后片](../notes/kv-cache-optimization.md#latest-value-information)与[保留日志时的读取代价](../notes/kv-cache-optimization.md#looking-up-the-log)。判断有没有重写与给出最新内容，对保存的信息有不同要求。

## Live-migration-route

在混合层完整状态与舍入条件之后，读[原生追赶和日志积压](../notes/kv-cache-optimization.md#live-migration-and-log-backlog)。先对齐已消费输入和待输入token，再确定数值参照，最后在相同KV处理下比较快照与增量。随后用[用户停顿和源释放](../notes/storage-latency-and-slo.md#migration-gap-and-release)检查服务目标，避免将小状态或后台传输直接推成短停顿。


## Branches

- **另一种连接结构：**[视频时空注意力](../notes/attention-spatiotemporal.md)先以 token 数和连接范围解释联合/分解，再读[固定稀疏图的物理执行](../notes/attention-spatiotemporal.md#physical-execution)中页压实、tile 和掩码；减少连接与减少填充分别评价，非因果场景不自动满足 KV 复用前提。
- **另一种容量扩展：**[稀疏 MoE](../notes/moe-routing.md)改变参与计算的专家参数；它与注意力/KV 是不同成本项，不能互当替代方案。

- **执行中的另一项容量：**[张量存活与峰值内存](../notes/tensor-liveness-and-peak-memory.md)解释为何相同总分配仍有不同峰值，以及 allocator 怎样破坏逻辑模型；不是 KV 服务已验证。
- **训练生命周期的边界对照：**[激活压缩与换出规划](../notes/tensor-liveness-and-peak-memory.md#compression-and-offload)研究 forward/backward 之间的保存与重算；表示、传输和排程必须联合评价，不从压缩比推出训练加速或推理 KV 收益。再读[按反向需求重放](../notes/tensor-liveness-and-peak-memory.md#demand-driven-replay)，区分改变必要计算集合与固定事件重排，并核共享依赖、峰值预算和额外显存。

**恢复分支：**在精确复用与跨调用驻留之后，读[选择性KV重建](../notes/kv-cache-optimization.md#selective-reconstruction)，分开raw历史省略、共享预测器净成本、均值风险和局部恢复计时；不把512token小模型恢复结果写成生产无线迁移或长期decode净省。

**直存执行分支：**在加载与重算之后，读[控制、数据与完成顺序](../notes/kv-cache-optimization.md#direct-storage-and-ordering)；同stream的callback等待、CPU完成成本及raw接口契约均会改变有效加载路径，不能由直达GPU推端到端普适收益。

**预测预取分支：**在访问成本之后，读[下一检索集合、陈旧回退与尾等待](../notes/kv-cache-optimization.md#predictive-prefetch-and-staleness)。世界模型的 pose 外推与 LLM 下一访问并无通用等价；先核检索语义，再比较容量、平均/尾等待与长期质量。

**模型结构分支：**理解完整生成链之后，读[删除层与修复的复合目标](../notes/depth-pruning-and-repair.md)，再比较有限枚举、独立PPL、任务能力和部署成本。修复改变候选排序，不能先固定未修复最优或将PPL当全部能力。

[会话缓存压力反馈](../notes/session-cache-pressure-and-metastability.md)在完整状态/驻留之后推进到内生负载：工具期不占decode也可能保留未来前缀需求。先分会话与调用，再看冲击恢复和SLO，不能用当前活跃decode数代替潜在工作集。

[WorldPager相似性与画质](../notes/kv-cache-optimization.md#revisit-similarity-and-quality)补充预测预取分支：归一LPIPS保留率超100%仍可伴随画质下降，须保留指标、分母、开发/测试和位宽条件。

[归一化门控与 KV 淘汰](../notes/kv-cache-optimization.md#attention-gates-and-eviction)接在容量优化之后。先检查连续训练能否保留原样的稠密注意力，再区分头内排序、推理槽数与头间分配。接着看[追加词元后的输出](../notes/kv-cache-optimization.md#attention-after-append)，检验整行同乘可以约掉的条件为何随新词元加入而改变，再区分固定查询下的代数反例和多步预测分布的实测。最后比较[逐提示的在线误差差异](../notes/kv-cache-optimization.md#paired-online-errors)，分清完整样本的均值差、事后删去极端配对的敏感性和新提示上的泛化效果。

[掩码扩散的批量校验](../notes/masked-diffusion-speculative-simulation.md)是独立解码分支。先理解条件抽样，再区分预抽时钟与按序提交。相对于选定 CTMC 保持轨迹分布之后，再分别核目标串行调用数、单批成本和墙钟。

读完驻留和[会话缓存压力反馈](../notes/session-cache-pressure-and-metastability.md)后，可以沿两条证据路径比较会话边界。[缓存生命周期与共享](../notes/kv-cache-optimization.md#session-lifecycle-and-sharing)先用块的读者身份辨认潜在寿命，再用轨迹判断回收信号。[客户端控制与完整会话验收](../notes/session-cache-pressure-and-metastability.md#client-gate-and-session-completion)再把等待队列清空、完成所有轮次和用户等待分别记账。

**模型变更、路由与上下文编辑分支：**先读[跨权重移植](../notes/kv-cache-mechanism.md#cross-checkpoint-reuse)，区分缓存格式、任务得分、行为一致和同版本恢复。再读[用目标权重提前预填](../notes/kv-cache-optimization.md#routing-and-native-prefill)，比较目标原生状态的提前计算、缓存存续及对正在解码的普通流量的影响。随后读[失效 KV 提案与精确验证](../notes/kv-cache-optimization.md#invalidated-kv-and-verification)，理解第三种路径怎样将旧状态限制在草稿，并用同传输消融衡量解码余量的收益。若改写时机可选，再算[保留旧词元与重读后缀的费用](../notes/kv-cache-optimization.md#when-to-edit-cached-history)，对照容量不足时的实际命中和运行时间。

[工具调度与批次收尾](../notes/storage-latency-and-slo.md#batch-completion-and-environment)把工具期从会话容量问题推进到固定任务集。读法是先分开在场样本与同时运行的工具，再用批总时长、末段区间与终止语义判断调度效果。

## Evidence

**能量与服务目标分支：**理解完整生成链后，读[最终产出token与板卡能量](../notes/storage-latency-and-slo.md#accepted-tokens-and-energy)，先计入被拒draft的验证成本，再在同批量/同模型下比较能耗和平均时延。静态批次均值不替代逐请求尾部、质量或线上到达负载。

再从[单步与累计成本](../notes/kv-cache-mechanism.md#cost)读到[缓存历史的增量能量](../notes/kv-cache-mechanism.md#cached-context-energy)。比较固定回复长度下的从头预填、零历史命中和长历史命中，区分历史增量占比和整次调用降幅。

[请求能量归属](../notes/storage-latency-and-slo.md#request-energy-attribution)在确定硬件与总能量范围之后，解释什么时候可按使用者等分共享步骤或前缀块。连续批子集可能发生不同的执行步骤，归属证据需检查实际调度重放。

[Transformer/视频/采样资料](../sources/foundations-transformer.md)、[KV 系统资料](../sources/foundations-kv-systems.md)和[Switch 资料](../sources/foundations-moe.md)均列出实际读取范围。没有来源或实验条件的性能倍数不构成比较依据。

[Grace-Blackwell 微基准](../sources/paper-grace-blackwell-unified-memory.md)和[CacheSmith](../sources/paper-cachesmith.md)是 2026-10 的预印本指定部分阅读；前者不验证 LLM KV 服务，后者的离线代理不保证每次输出正确，两者未在本库复现。

[远程 KV 加载与重算](../sources/paper-remote-kv-load-or-recompute.md)补充选择性准入的一阶门槛及对照边界；其单点拟合、单次服务测量不构成跨长度通用阈值。与[对象大小下的命中目标](../notes/probability-zipf.md#object-size-and-objective)相似之处是命中指标要回到资源和服务目标；对象语义及模型尚不等价。

## Open

[可检验的机制边界](../questions/foundations-validation.md)保留缓存等价性、成本模型与实际延迟的差距，以及分解结构的表示代价；先看理论条件，再决定测量什么。

## Joint-control-route

在会话寿命与路由可访问性之后，读[联合路由、准入与保留](../notes/kv-cache-optimization.md#joint-routing-and-retention)：先用每字节和有效占用时间理解控制取舍，再读单副本保留消融与双副本整组比较。将精确 LP 策略的渐近保证与实际 PARK 的启发式控制分开。随后读[v2 的回访与换端对照](../notes/kv-cache-optimization.md#routing-without-switching)，区分可以换副本、实际换过副本与吞吐来源。会话成功与恢复仍需另验。

## Prefill-and-network-scheduling

理解预填与解码的成本后，读[计算宽度、层间切换与网络行组](../notes/prefill-layer-slicing-and-transport-granularity.md)。这条执行分支按计算摊销、GPU让出时点和链路让出时点分别解释激活流水，再回到逐请求目标和完整会话；它没有改变历史KV的数学复用条件。

直存分支再读[入队成功、完成结果与服务观测](../notes/kv-cache-optimization.md#async-result-and-service-observation)，理解同流顺序如何与I/O成功分开；示例命中路径通过不替代输出内容或用户SLO。

## Numerical-and-serving-models

[输出分区与forward保证](../notes/certified-summation-and-layout-invariance.md#output-partitions-and-forward-guarantees)接在机器舍入之后，区分跨设备部分和的消除、共同整数合并与计算阶段。forward log-prob逐位一致不自动覆盖backward或整个优化器轨迹。

[联合请求长度与服务预测](../notes/joint-request-lengths-and-serving-prediction.md)接在预填/解码与KV驻留之后：先看长输入是否配长输出，再理解批进度、缓存释放与下一批成本的反馈。同GPU跨模型的平均量预测，不替代完整会话恢复或尾部SLO。

[近似状态与生成工作量](../notes/approximate-kv-and-generated-work.md)接在上下文兼容与质量义务之后：先看独编块遗漏前文，再分开固定轨迹损伤诊断、自由生成长度和完整请求完成。首 token 节省与新增 decode 工作可以方向相反。

[投机公共步骤](../notes/speculation-externality-and-request-budgets.md)和[CPU KV物理生命周期](../notes/cpu-kv-commit-return-and-admission.md)提供服务层的两项补充：分别固定共同计算的成本承担与未来驻留的准入。两者都可能改变批组成，须另检每请求时延与输出一致性。

[基准保真与部署选择](../notes/benchmark-fidelity-and-deployment-choice.md)接在服务目标和配置之后：保留调用依赖，再分开基准分数、并列候选与真实任务选择损失。模型或调度改变引起的输出分岔仍需另验。直存分支另以[固定应用的结果验收](../notes/kv-cache-optimization.md#application-result-validation)补上参数存活与完成字节校验的区别，不由事件完成宣布数据有效。


## Precision-and-recovery-sets

在[静态四位内核](../notes/kv-cache-optimization.md#four-bit-kernels-and-request-cost)之后，读[运行时降位与验证后提交](../notes/kv-cache-optimization.md#dynamic-precision-and-output-commit)：先问位平面是否真正归还整块，再问临时token何时成为对外输出，最后核联合请求SLO与质量。指定INT8路径的逐位参照不替代BF16或跨厂商保证。

在[混合检查点](../notes/kv-cache-optimization.md#hybrid-checkpoints)之后，读[恢复集合的条件价值](../notes/kv-cache-optimization.md#conditional-value-of-recovery-sets)：先确定哪些对象共同构成有效恢复点，再按当前保留集合和所在层级计算边际费用；最长前缀、单块热度和最便宜恢复路径不必相同。

再看[下一轮到达前的检查点选择](../notes/kv-cache-optimization.md#checkpoint-choice-before-arrival)。当续写和改写能匹配的边界不同，先判断每个状态能恢复哪些请求，再用回载成本计算各自能省下多少重算。

当许多会话共享内存池时，转到[恢复需求与会话准入](../notes/session-cache-pressure-and-metastability.md#recovery-obligations)。先按共享的 KV 前缀和逐点保存的循环状态计算所需页数，再看提前缩短保护范围如何改变并发量。
