---
title: "CPU KV按写提交与归还，怎样改变准入和流式时延？"
date: 2026-12-04
draft: false
tags: [kv-cache, cpu-inference, memory, admission-control]
id: "90c6acbd-7e9c-4435-b2b7-cbfdda71c915"
kind: note
maturity: developing
endorsement: ai-candidate
---

**判断归属：AI 候选。** 依据[Write, Return, Reserve原文与同研究artifact指定部分](../sources/paper-write-return-reserve.md)，区分逻辑KV池、物理提交、归还和准入。读过指定实现，不代表已执行或复算作者测量。

## Logical-pool-and-physical-pages

KV逻辑上预留了多少token槽位，与操作系统实际提交多少物理页，是两个问题。作者固定llama.cpp提交 `c060ca974c773c7c3d17fd1b66dc9d312bc292c0` 的KV初始化会清零缓冲，写入因而触及整片内存。只让逻辑池在请求间共享，不会撤销已经发生的物理提交。

修改版用匿名映射将提交延迟到首次写入，清空和请求结束时以 `MADV_DONTNEED` 归还整页。这两步降低未用容量的驻留，但不限制仍在生成的多个请求同时增长。内存压力只从启动移到生成阶段，未来KV仍需准入控制。

## Reservation-and-release

外部proxy在准入前，按请求prompt加最大输出估计未来KV，并逐tensor按页取整；额外一页处理切片不对齐。预约的是上界范围，不只已生成的token。模型头部信息和页布局决定这部分算式，非KV增长另由经验margin承担，所以它不是整个进程内存的严格证明。

账面归还也不等于物理释放已完成。proxy在relay结束时归还预约额度，server真正释页可能晚约一个decode step；margin还需覆盖这段间隙。实现还要求匹配的flash attention启用且K/V按位置优先存储的布局，所有生成都经proxy；支持路由有限，未覆盖的生成POST被拒绝。取消、断连与server收尾时序仍需原运行核验，不能把外部预约写成绝对OOM保证。

## Capacity-and-cpu-contention

作者在Qwen2.5-1.5B、每slot16k且stock prompt cache关闭的同工作量对照中，报告stock峰值为修改版12.3倍。其计量没有把已暖共享文件权重的page cache纳入，不能将这个倍数当整机总RAM节省；7B/14B也未补齐同样关闭prompt cache的公平对照。

内存允许更多请求进入，CPU却不一定因此能完成更多工作。原文§6.6 Table2用c7i.8xlarge、15核服务、6 GiB cap、64用户、10%长文档，在同一30分钟截止与相同192请求集合下，比较修改版64slot和调好的stock10slot加排队，两边prompt cache关闭：

| 指标 | 修改版64slot | stock10slot与排队 |
| --- | ---: | ---: |
| 完成请求数 | 192 | 192 |
| 吞吐 | 0.135 req/s | 0.144 req/s |
| 中位首token时间 | 约3 s | 约362 s |
| 每输出token时间 | 1.11 s | 0.11 s |

这里较早准入把等待从队列移到了共享CPU上的流式输出阶段，没有提高已饱和CPU吞吐。若只和“stock64slot无法启动”比较，就会遗漏一个容纳得下且调过slot数量的基线。Table3较小4核机器在未饱和的2/3 GiB条件下，修改版相对stock可用slot加排队才有1.26/1.17倍吞吐，不能把这两种CPU状态拼成普遍收益。

## Reclamation-and-reuse

立即归还会放弃跨轮历史复用。作者§6.11在内存充足、固定8用户6轮的对照中，报告重处理prompt由7,464增至50,966 token，后3轮中位TTFT由1.1增至6.2 s，吞吐下降1.71倍。保留到压力出现再回收有另一组取舍，现有结果未完整验证真实会话策略。

正确性还须匹配批组成。作者Graviton初次server gate失败，配对相同到达间隔后24请求才一致；greedy不保证不同调度下输出恒同。部分stock unified-KV慢速对照也固定在upstream PR29510修复跨序列masked扫描之前，不能据此判断所有当前llama.cpp版本。

## Links-and-open-questions

[KV分页解释](kv-cache-optimization.md#paging)先说明按块分配降低逻辑浪费，本页再核匿名页何时真正提交和归还，二者互补。[批组成与舍入](kv-cache-mechanism.md#rounding-and-execution)解释同模型greedy仍需固定执行分组的原因；[公共投机步骤](speculation-externality-and-request-budgets.md)则补充批内请求承担共享计算成本的方式。

[存储与服务地图](../maps/storage-and-serving.md)将本页接在驻留与排队之后。研究价值高，提供可定位的物理页生命周期；启发价值高，省内存与提吞吐需要独立判定。指定代码可审，测量可靠性中，本库未执行或复算510次运行。2026-12-11优先归档原数据、释放/断连时序、匹配批组成的正确性与更新stock对照；真实会话恢复仍是开放问题。
