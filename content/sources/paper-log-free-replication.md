---
title: "无变更日志的分页复制与首次交付下界"
date: 2026-12-18
draft: false
tags: [storage, replication, lower-bounds]
id: "b0ab5980-1432-418f-8841-c356969813fc"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
math: true
---

## Identity

Andreas Andreakis，*Foundations of State Replication Without a Change Log*，[arXiv:2612.25885v1](https://arxiv.org/abs/2612.25885v1)，2026-12-16 04:45:49 UTC 首次提交，12 月 17 日公告。12 月 18 日读 [v1 原文](https://arxiv.org/pdf/2612.25885v1) §1.2 第 2 页图 1、§6 第 17–19 页模型、定理 6.1 和 6.2 及其证明、百万键例。

## Evidence

图 1 中的价格固定。相同两页对应三条合法历史，每条历史有两行在两次查询时都存在。三个交集的并集覆盖四键，两个接收端共需八次逐键写入。用同一个请求发送多行仍按行、按接收端计数。

定理 6.1 允许每次按以前回复中的键和值选择游标。在 $n$ 个有序位置中，至多 $K$ 键同时存在，相邻观测至多新增 $a$ 键，每页最多读 $s$ 行。连续 $t$ 轮至多见到 $B(t)=\min\{n,K+(t-1)a\}$ 个不同键。最早保证发现全部持续在表中的键所需的轮数为

$$
T=\min\{t\ge 1:st\ge B(t)\}.
$$

令 $M=B(T)$ 。对至多 $M$ 个键，可以仿照全都存在的目录应答。证明为每个指定键保留一个位置，其余位置按未来最早需要的顺序安排，使每页都有合法解释。这里预知未来的是证明中构造的历史，在线查询者只见过去的回复。

定理 6.2 讨论空接收端的首次交付。每端订阅全键，单行投影每键至少有两种活值，允许多余条目。每轮一次查询，样本可不限量保留，写入须有样本且按序发布。同端各键共享可见期限与延迟上界。扣去该上界后，将 $R$ 个接收端的正剩余期限升序记为 $d_1,\ldots,d_R$ 。每轮共享 $b$ 个写入名额时，可行当且仅当最早一期满足 $d_1\ge T$ 且各前缀满足 $jM\le b d_j$ 。前一条件保证来得及发现，后一条件保证能给前 $j$ 个接收端各发 $M$ 行。若各端独享每轮 $b_j$ 个名额，保留发现条件，改为逐端检查 $M\le b_jd_j$ 。

第 19 页 “A row count or an end marker” 区分整表行数和当前页后是否还有行。若 $K=s+1$ 且 $n\ge s+2$ ，后一标志配合至多 $n-s$ 次读取与另留的写入时间，可将最坏首次写入量降为每端 $K$ 。[结束标志如何排除旧键](../notes/storage-placement-and-migration.md#end-marker)用百万键特例展开。这里允许比最早发现期限更多的查询。

## Support

[迁移中只靠分页要写多少行](../notes/storage-placement-and-migration.md#paginated-replication)用第 18–19 页的特例解释两种上限为何相差悬殊。四键任意游标的三元组简证为 AI 推导。没有在数据库上测量设备写入或吞吐，也没有把首次交付保证延伸到删除、持续同步或一致快照。
