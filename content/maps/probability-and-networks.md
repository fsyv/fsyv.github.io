---
title: "概率目标、请求偏斜与网络结构"
date: 2026-10-12
draft: false
tags: [foundations]
id: "5d8861aa-a6ec-4a4f-b622-5c48472d1463"
kind: map
maturity: developing
endorsement: ai-candidate
---

本地图围绕“模型到底描述了什么”组织基础知识：预测概率、对象请求与图连接属于不同对象，即使都出现分布、指数或重尾，也不能直接互相代替。

## Questions

预测损失怎样从概率模型产生？请求热度如何归一化与采样？拓扑生成假设怎样限制对现实网络的解释？

## Prerequisites

需要求和、对数、基本概率与图的节点/边概念。不要求先掌握特定缓存算法；先明确统计对象和独立性假设。

## Route

1. [交叉熵、最大似然与 KL](../notes/probability-cross-entropy.md)：回答“如何评价预测分布”，保留固定目标分布的条件。
2. [Zipf 排名请求模型](../notes/probability-zipf.md)：先解释边际热度与静态缓存，再读[对象大小与两个命中目标](../notes/probability-zipf.md#object-size-and-objective)、重用距离及教学反例，最后看[公开样本的受控投影](../notes/probability-zipf.md#public-sample-projection)；再读[采样/实例/导出版本分层](../notes/probability-zipf.md#sample-scope-followup)；沿“概率→容量单位/目标→顺序→有限数据对照→范围与版本→操作与过期语义”理解模型遗漏，先核导出关系再做生产回放；再读[采样与日志保留](../notes/probability-zipf.md#logging-and-event-retention)，理解缓冲舍弃为何可能同时改变分母和缓存状态，历史机制不等于实际样本丢失。
3. [ER 与无标度网络](../notes/network-random-and-scale-free.md)：回答“边如何形成、度分布如何检验”，区分生成机制、分布形状与实证证据。
4. [交通延误传播与条件阈值](../notes/transport-delay-propagation-and-thresholds.md)：在结构之后加入时变运行权重、雨量驱动、吸收和非负约束；需额外掌握矩阵乘法与离散递推，区分数据外测试、数值情景及有条件的增长充分界，再读[精确截断收支与交换反例](../notes/transport-delay-propagation-and-thresholds.md#clipped-balance)，理解局部富余吸收为何不能直接抵消其他站点积压。

前三条分支可独立阅读；顺序帮助先熟悉概率定义，再处理应用对象，并不意味着网络幂律依赖请求符合 Zipf。动态实例接续结构分支，其阈值也不由度分布直接推出。

## Relations

- **训练目标的应用：**[Transformer 生成](../notes/transformer-generation.md)用逐位置负对数概率训练；预测误差与事实正确性仍需不同评价。
- **资源管理的联系：**[前缀缓存](../notes/kv-cache-optimization.md#prefix-sharing)依赖重复的计算上下文；Zipf 对象热度只能提供类比，不能替代 token 前缀命中条件。
- **区别：**排名概率的 Zipf 指数和度频率的幂律指数描述不同变量，不能看到双对数直线便互用参数。
- **有条件的精确联系：**[统计物理](statistical-physics.md)从非平衡功进入指数平均；[有限状态瞬时切换](../notes/nonequilibrium-work-and-free-energy.md#sudden-switch-kl)在正则初态、同一有限状态空间和全部有限能量等条件下给出 KL 与平均耗散功的精确关系。一般有限时协议及训练损失不能直接沿用该物理解释。

- **实验识别的结构类比：**[分子遗传地图](molecular-genetics-and-experimental-inference.md)从 DNA 示踪自身问题出发，用同平均/不同分布说明比较可观察预测的重要性；生物密度实验与网络构图并无数学等价。

## Transport-and-entropy

先复习边际、联合分布和条件概率，再读[输运预算与条件熵](../notes/transport-budget-and-conditional-entropy.md#marginals-and-couplings)的可行边际关系。随后核一维高斯例，辨认约束使用的耦合和实际生成的配对。再读[多维生成核与有限采样](../notes/transport-budget-and-conditional-entropy.md#multidimensional-sampling-and-budget)，按总费用分配各坐标尺度，区分期望预算、单次费用和有限批均。有限矩、可取到的耦合与熵量定义是推导条件，一般生成器和额外硬约束仍开放。

## Telemetry-and-response

[控制充分性与遥测响应](../notes/telemetry-response-and-control-sufficiency.md)可在联合与条件分布之后独立阅读。先定义平稳分布和双时协方差，再看控制的 score 为什么决定所需观测，最后用串联队列比较静态与瞬态。响应预测的充分条件和可逆聚合的存在条件是两个问题，后者还需新的过程假设。

[控制影响的传播次序](../notes/telemetry-response-and-control-sufficiency.md#propagation-order-and-independent-check)补充静态与双时统计的区别：两级稳定队列中，外部到达对下游占用的响应从二阶时间项开始，本地自协方差却从一阶开始。先固定控制直接改变的跳转，再选择遥测；参考模型复算不替代真实服务的动态验证。

[隐藏 score 与动态检测成本](../notes/telemetry-response-and-control-sufficiency.md#hidden-score-and-testing-cost)继续解释边际校准之后的残差：静态缺口消失，隐藏初态仍可影响未来目标。先分清联合假设与边际动态检验，再看独立阶跃的功效投影，不把模型成本当真实遥测保证。

## Cache-renewal-and-capacity

[共同 TTL 与硬容量](../notes/clock-ttl-approximation-and-capacity.md)接在对象请求模型之后：先理解计数扫描为何耦合，再用驻留周期和 Little 关系求平均占用，最后以单槽反例区分近似与真实固定容量。它不要求请求符合 Zipf，也不将外生更新过程当会话反馈。

## Validation-branch

[反复评分与留出集复用](../notes/adaptive-validation-and-holdout-reuse.md)是独立统计分支：先读固定族诚实挑优反例，再用独立样本/有界分数推统一界，最后辨认自适应访问的新条件。它补评价选择规则，不由Zipf或网络幂律推出，也不假定真实缓存请求独立。

[有限评分表与顺序判决](../notes/finite-score-tables-and-sequential-verdicts.md)接在固定族选择之后，另固定本轮评分表、随机读序与缓存身份，解释共享 parent 信息及冻结预测如何减少读取。有限表路径级错误界不替代新总体泛化，读格数也不等于执行时长。

[滚动预测的区间验证](../notes/epidemic-forecast-interval-validation.md)接续评分与独立验证：先对同样起报周和预测跨度比较区间评分、实际覆盖与历史基线，再看全系列选种能用到何时的信息。这里的预测结果会跨起报窗重叠。

[任务级聚类与可预测深度](../notes/adaptive-validation-and-holdout-reuse.md#task-clusters-and-predictable-depth)接在固定族与顺序判决之后：先分任务间和同题重复噪声，再核看到当前任务之前的深度/赌注选择，最后比较成本效率。这里检验目标总体的条件均值，BranchCert 则固定有限表和无放回读序，不能互换保证对象。

## Sources-and-open

[概率资料阅读范围](../sources/foundations-probability.md)区分讲义定义和仅读的实证摘要；[网络资料](../sources/foundations-networks.md)区分理论生成模型与统计检验。真实流量的时间局部性及现实拓扑是否符合模型，保留在[边界检验问题](../questions/foundations-validation.md)，不以空标题代替已有解释。

交通分支已在2026-10-28增加两站点固定/时变交换的推导与精确递推，负总净输入及每步连通都不足以单独保证有界。11-05补[实现中的传播与雨驱图](../notes/transport-delay-propagation-and-thresholds.md#implementation-and-inputs)：该稳态入口默认等边权固定传播，8点count只用于雨驱，且存在0/1000双初态循环。先核边权与调用默认，再决定是否同语义比较；尚未运行或闭合论文流量加权/忙时图与原输入的对应。11-12先核配置与输出，异质雨场、一般充分条件及真实无界阶段仍开放。

## Quantum-test-branch

[量子相关与实验检验](quantum-correlations-and-tests.md)是条件概率之后的独立分支：先固定共同隐变量分布，再比较不同设置的相关；设置相关的缺测会改变被检验总体。它提供选择机制的结构对照，不是网络拓扑、经典服务通信或学习共识的数学等价。

[交通折间包络](../notes/transport-delay-propagation-and-thresholds.md#fold-envelope-and-coverage)接续日期配对：先核哪些参数和输入在变，再问区间是否具有未来观测覆盖率。该固定入口的静态日期缺口尚未绑定原论文图，不能据此重估外测关联。

## Repetition-memory-and-consensus

在拓扑生成之后，先读[首次重复共识](../notes/repetition-memory-and-plurality-consensus.md)的同步抽样规则，理解两轮平方放大的条件，再用四节点反例检验票数能否决定下一步分布。[三节点有限终局](../notes/repetition-memory-and-plurality-consensus.md#finite-absorption-and-three-probabilities)用意见与记忆配对求吸收，区分条件采纳概率、群体份额和最终胜率。

接着比较[五节点的两种记忆](../notes/repetition-memory-and-plurality-consensus.md#memory-and-conditional-winners)，看相同公开历史下，知道记忆内容为何能改变对赢家的预测。只看分组统计量能把终局预测误差控制到多小，仍是开放问题。这里依赖带自环的同步完全图，有限例不给出任意网络或账本的安全保证。

改成只能抽邻居后，先读[固定分组与下一轮分布](../notes/repetition-memory-and-plurality-consensus.md#sampling-without-self)，用边和缺边检验哪些点可以合并计数。再读[奇环与最终一致](../notes/repetition-memory-and-plurality-consensus.md#odd-cycles)，用四环的两种初态区分精确预测、最终一致和多数取胜。后两节是对同步邻居抽样的候选推导。

## Group-meetings

再看[群体会面与实数意见](../notes/group-size-and-opinion-consensus.md)。先用样本方差算哪些会面允许人们调整意见，再用[两个六人群体](../notes/group-size-and-opinion-consensus.md#six-people)区分会面机会与人数构成，最后看总人数如何排除多个小簇。若只有部分组合能反复成组，仍需根据实际会面结构检验共识条件。
