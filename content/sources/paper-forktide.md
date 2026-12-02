---
title: "ForkTide：祖先共享、工具争用与沙箱放置"
date: 2026-12-03
draft: false
tags: [systems, placement, evidence]
id: "9ada673e-af4e-4932-a53b-82a9942daf67"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
---

## Identity

- 作者：Qibin Gu。
- 标题：*ForkTide: Lineage-Aware Placement for Branching Code-Agent Sandboxes*。
- 版本：[arXiv:2612.01191v1](https://arxiv.org/abs/2612.01191v1)，首提2026-12-01T07:40:08Z，12-02公告，本轮首次发现；未核正式期刊/会议发表。
- 实读：[官方 HTML](https://arxiv.org/html/2612.01191v1) §2、§§3–7.3、8.1–8.6、10 中机制/方法/结果指定段，含式1–2、Algorithm1及Tables3–8指定正文，2026-12-03；未完整附录、源码、原日志或复现，无PDF视觉核验。

## Evidence

§§2、4 的常驻broker、祖先映射与私有checkpoint恢复，支持按快照身份去重物理页。§8.1八子进程的128MiB虚拟/44MiB distinct PFN结果只覆盖tracked mappings；72MiB快照预算不是整容器RSS。

§5 将祖先—目的地一次传输、共享驻留和工具宽度争用计入有限前看，六分支两主机可穷举64布局，超过4096分配时转少量候选启发式。§2编译宽度实验还交替-O0/-Og，宽度系数不被解释成只含拥塞的纯因果量。

§§7–8.2/Table3给两云主机40固定任务、同runtime/-pipe、recorded与live SSE释放条件。live ForkTide对fixed spread为P95 6.73/7.50s，设备写入加VPC请求体2346/2614MiB；配对95%字节差区间[−310,−232]MiB，P95差区间[−0.766,+0.034]s跨零。按task family分层bootstrap不替代重复云运行。

§8.4主队列及本地重叠任务均零成功需求迁移，针对性race才覆盖成功迁移；不能用预约机制解释所有主表收益。§8.6四任务同时换3B模型与长输出，字节减少但中位/最大时延升高，保留组合条件而非单变量因果解释。

## Support-and-limits

[完整解释](../notes/lineage-sharing-and-sandbox-placement.md)把物理共享、受跟踪预算、前看放置与指标合成一个问题。§10将应用边界适配器、集群规模和工件范围列为限制；本轮未核公开实现与异常恢复，固定树/动作/胜出分支也不等于自由搜索成功。

研究与启发价值均高，指定机制可定位，性能整体可靠性中。没有将该框架作为持久副本协议、任意OS检查点或KV精确恢复保证。
