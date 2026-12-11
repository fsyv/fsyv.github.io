---
title: "来源：自检查工作负载与分布式系统安全证明"
date: 2026-12-11
draft: false
tags: [distributed-systems, formal-verification]
id: "b84566d1-4c80-463c-90f7-366ef0f6d6c0"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
---

## Identity

Upamanyu Sharma、Joseph Tassarotti、M. Frans Kaashoek、Nickolai Zeldovich，*Verifying Distributed Systems with Self-Checking Workloads*，2026，[arXiv:2612.15270v1](https://arxiv.org/abs/2612.15270v1)。首提 2026-12-09T16:37:49Z，12-10 公告；本轮补上次遗漏，不称上轮终点后首发。

2026-12-11 指定深读 [v1 HTML](https://arxiv.org/html/2612.15270v1) §§1–3.3、4.1（尤其 Antithesis durability）、4.2 及 §5 表格局部。未 PDF 视觉、Lean 重编译或原系统运行。

## Mechanism-and-boundaries

SCW 是驱动实现并自行断言端到端性质的可执行程序；Holt 证明语义允许的全部执行无失败。线性一致性例子使用调用/返回历史与 Porcupine。定理量化交错与模型中的网络/崩溃选择，但只覆盖工作负载允许的操作、配置和性质；不含活性。§3.2 的外部参考实现、操作语义与可信 CSL 规格属于不同信任边界。

§4.1 原子化持久化旧模型将 entries 与 commit index 一起落盘，遗漏真实允许的分写后崩溃状态；作者见 Antithesis 案例后细化。Fig.7 的 etcd 本体工作负载不含成员崩溃或成员变更，另 Raft 与 WAL 对象分别核验，不能拼成完整系统的全部故障保证。零 trusted CSL specs 不等于零 TCB。

## Fixed-artifact-reading

论文链接的案例树为 [aef24f7ff976f340f0fbbc4686076a01edfabbad](https://github.com/mit-pdos/etcd-grove/tree/aef24f7ff976f340f0fbbc4686076a01edfabbad)。研究员实际读 README，完整树 API 仅筛路径（nontruncated），并指定读取以下文件；没有通读全库。

- [kvraft/Robust.lean](https://github.com/mit-pdos/etcd-grove/blob/aef24f7ff976f340f0fbbc4686076a01edfabbad/Proof/github_com/mit_pdos/etcd_grove/examples/raft/kvraft/Robust.lean)：全 145 行，blob `5d890b8a4213e53cecc8283491d72fcbadf49da0`。第 4 行说明尚无证明，31–37 行记录翻译/客户端缺口；125–139 行为 `kvraftRobust` 定义，步数小于 2 的 61 次方。这是所读设计文件的状态，不代表全库不存在证明。
- [scw/Init.lean](https://github.com/mit-pdos/etcd-grove/blob/aef24f7ff976f340f0fbbc4686076a01edfabbad/Proof/github_com/mit_pdos/etcd_grove/examples/lib/scw/Init.lean)：全 66 行，包初始化，blob `ba2c9dfdd3cf3fa318c5822d228502e1ccfc9520`。
- [RaftWitness 的 Adequacy.lean](https://github.com/mit-pdos/etcd-grove/blob/aef24f7ff976f340f0fbbc4686076a01edfabbad/RaftWitness/Proof/github_com/mit_pdos/etcd_grove/examples/raft/kvwitness/Adequacy.lean)：指定 1–25、31–45、210–243、267–280 等声明，非全 300 行。固定 Main 启动 3 节点、4 客户端，每客户端 25 操作；`kv_adequate_of` 依主程序规格参数，另有语义/包假设及有限步界。
- [同目录 AdequacyLinked.lean](https://github.com/mit-pdos/etcd-grove/blob/aef24f7ff976f340f0fbbc4686076a01edfabbad/RaftWitness/Proof/github_com/mit_pdos/etcd_grove/examples/raft/kvwitness/AdequacyLinked.lean)：指定 1–25、31–75、82–83 行，blob `3faec6897a01cae4a3736c1cd3d5e01f9cf008f9`。42–52 行有连接 `wp_Main` 的 `kv_adequate` 顶层定理；65–75 行为另一 voter/witness 配置。
- [antithesis/Adequacy.lean](https://github.com/mit-pdos/etcd-grove/blob/aef24f7ff976f340f0fbbc4686076a01edfabbad/Proof/github_com/mit_pdos/etcd_grove/examples/raft/antithesis/Adequacy.lean)：指定 1–24、55–77 行，blob `e241d4281fb247145ed10a72fa427627aeeea1c7`。`antithesis_adequate_of` 仍以主程序证明为参数，另有有限步/线程界。

## Support-and-limits

支持[执行覆盖与安全](../notes/scw-execution-coverage-and-safety.md)。原文与工件局部表明必须绑定具体工作负载和最终声明；本轮没有完成论文全部对象的定理映射或编译，不能把作者规模报告当本库独立证明。研究/启发价值高，机制证据可定位，整体可靠性中。2026-12-18 以精确目标、构建依赖和可信假设映射推进。
