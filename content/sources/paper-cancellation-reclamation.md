---
title: "Liu 与 Lu：取消、清理归属与资源保留"
date: 2026-12-07
draft: false
tags: [agent-systems, lifecycle, papers]
id: "9156a5b4-1bb9-4a91-9453-ac49f3c20a45"
kind: source
maturity: seed
endorsement: not-applicable
read_status: partial
---

## Identity-and-reading

You Liu、Quanchao Lu，*Cancellation Is Not Reclamation: Cleanup Ownership and Resource Accounting in Software-Agent Evaluation*，2026。[arXiv2612.04803v1](https://arxiv.org/abs/2612.04803v1)，首提 2026-12-03T01:34:56Z，12-04 公告，本轮补遗漏而非监测终点后首发。2026-12-07 实际指定读 [HTML](https://arxiv.org/html/2612.04803v1) Execution Contracts、Cancellation Probe 全部子节、Measurement Boundaries 的资源账本部分、Limitations；未全文所有案例或引用。作者会议接受自述未独立核，不据此提高可靠性。

同研究工件固定 [20c55536fe1dd369d4935e6fd91f0e0e5a8ed163](https://github.com/LIUYOU2015/execution-contract-artifact/tree/20c55536fe1dd369d4935e6fd91f0e0e5a8ed163)，提交 2026-11-19T07:32:54Z。实际读 README.md、trials-18.md、common.py、EXPERIMENT_HISTORY.md，experiment.py proxy21–60/driver97–180及相关观察字段；未原events、完整ZIP、重算或执行Docker。上游固定 [OpenSandbox e654726234172564860a76b82d2b26909bbf4aa8 sandbox.py759–870](https://github.com/opensandbox-group/OpenSandbox/blob/e654726234172564860a76b82d2b26909bbf4aa8/sdks/sandbox/python/src/opensandbox/sandbox.py#L759) 实际读取：sandbox_id先None，await创建响应后才赋ID，异常清理guard要求ID和service已知。

另实际取得官方 [ancillary README](https://arxiv.org/src/2612.04803v1/anc/README.txt) 与 [default600-results.csv](https://arxiv.org/src/2612.04803v1/anc/default600-results.csv)，3行均valid、SDK DELETE为0、expiry_timer、未删失；未取完整default600 ZIP或复算日志。

## Evidence

Darwin Docker Desktop 上用digest固定Linux/amd64 Python镜像与execd，SDK/server同固定revision；目标限额1CPU/256MiB，独立sentinel0.1CPU/128MiB查身份和marker。代理在后端已返回202并确认目标live后扣住全部响应字节。正常对照ready后destroy，已知ID对照在首endpoint GET处取消，未交ID路径取消等待SDK；三路径×60秒/manual两寿命×三重复=18主试验，默认600秒另三次，不混为21个同设计样本。

正常与已ID对照合计12/12发SDK DELETE，首个返回后检查目标均消失。未交ID组0/6 DELETE、6/6保留超过取消后30秒；60秒寿命组三个在取消后58.42–58.89秒消失，因为TTL从后端创建起算。manual组三个观测后另行admin清除，是右删失而非永久泄漏。三重复为确定注入的机制核查，不估线上发生频率。

default600从server createdAt起算，原CSV区间分别为[600.173702719,600.490261603]、[600.148045035,600.545650731]、[599.940371589,600.262292902]秒；论文向外圆整为[600.17,600.50]、[600.14,600.55]、[599.94,600.27]。600.55是三个样本观测上端，不是保证600.55秒内消失的硬界。限额×时长给600.55CPU-s和向上圆整150.14GiB-s，是容量时长，非CPU实耗、RSS、能耗或账单。

早期main01因观察list/inspect竞态只有5valid、1invalid、12未启动；改精确label回读确认absence后另跑完整18。历史记录未池化为完整重复；只凭list失败不能确认资源已消失。

## Limits-and-support

支持[取消与远端回收](../notes/storage-latency-and-slo.md#cancellation-and-reclamation)将本地终止、取得身份、删除请求与目标消失分别记录。创建意图、稳定身份和后台查找是作者设计建议，本轮没有修复对照或任意故障证明。未执行Docker、重放原events或审所有后端；固定局部代码机制可靠性高，受测运行外推中。下一次2026-12-14以原events、不同取消窗口或明确修复实现推进。
