---
title: "OBASE 的对象重排、冷区反馈与回收实验"
date: 2026-12-17
draft: false
tags: [systems, memory, evidence]
id: "d874f3cc-ec02-42d3-b89f-7140da1daced"
kind: source
maturity: seed
endorsement: not-applicable
read_status: partial
---

## Identity

Vinay Banakar、Suli Yang、Kan Wu、Andrea C. Arpaci-Dusseau、Remzi H. Arpaci-Dusseau、Kimberly Keeton，*OBASE: Object-Based Address-Space Engineering to Improve Memory Tiering*，[OSDI ’26 会议页](https://www.usenix.org/conference/osdi26/presentation/banakar)，2026-07-13 至 15，151–166 页。[arXiv:2603.00378](https://arxiv.org/abs/2603.00378) 首版 2026-02-27T23:35:24Z，第 2 版 08-05T19:03:54Z。版本归为同一研究，本文依据会议版本与单独标明的公开代码。

2026-12-17 首读[会议论文](https://www.usenix.org/system/files/osdi26-banakar.pdf)第 155–158 页第 3.2–3.5 节和第 4.4 节算法 1 的相关内容，第 160–163 页第 5.1–5.5 节指定段落，核图 9、11–13。第 157 页脚注指向作者仓库。以下链接固定到 2026-07-20T18:44:48Z 的提交，晚于会议，未证实与论文实验使用同一构建。

## Paper

图 9 对比在 CrestDB 的 MassTree 上运行 YCSB-C 时，不同回收条件与重排组合的驻留集。图 11(a) 另测一千万键下，未接回收或分层后端时相对未插桩方案的吞吐与第 90 百分位时延。图 13 的图注与算法 1 使用 1% 目标，未辨明曲线读数与扫描间隔归一化的对应关系。本文不以该曲线反推目标配置或精确收敛时间。

## Code

- [ProcessCommand.cc 第 135–184 行](https://github.com/WiscADSL/obase/blob/2daa2ee1dcd3456ca5cb6d67defc7930cc84a867/crest/ProcessCommand.cc#L135-L184)给出扫描与迁移的启动顺序、可配置的 120 秒默认间隔及初始门槛 3。
- [ObjectCollector.cc 第 18–35 行](https://github.com/WiscADSL/obase/blob/2daa2ee1dcd3456ca5cb6d67defc7930cc84a867/crest/runtime/ObjectCollector.cc#L18-L35)将目标设为 2%。[第 141–315 行](https://github.com/WiscADSL/obase/blob/2daa2ee1dcd3456ca5cb6d67defc7930cc84a867/crest/runtime/ObjectCollector.cc#L141-L315)给出扫描顺序、分堆区间去重、每分钟指标与阈值更新。
- [第 391–413 行](https://github.com/WiscADSL/obase/blob/2daa2ee1dcd3456ca5cb6d67defc7930cc84a867/crest/runtime/ObjectCollector.cc#L391-L413)及[第 465–516 行](https://github.com/WiscADSL/obase/blob/2daa2ee1dcd3456ca5cb6d67defc7930cc84a867/crest/runtime/ObjectCollector.cc#L465-L516)约束预热、门槛更新和提示分支。[Sama.cc 第 378–420 行](https://github.com/WiscADSL/obase/blob/2daa2ee1dcd3456ca5cb6d67defc7930cc84a867/crest/runtime/Sama.cc#L378-L420)对匹配且已使用的地址范围尝试给出换出提示。

## Scope

[布局如何改变反馈](../notes/hotness-fragmentation-and-net-reclaim.md#online-layout-and-control)使用 AI 设定的扫描器输入，未验证分配器必定产生这些地址、编译运行、内核执行结果或应用收益。原文实验和公开分支分别取证。
