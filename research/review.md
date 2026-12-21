# 知识研究待审 · 2026-12-21 起

[上一批 PR #36](https://github.com/fsyv/fsyv.github.io/pull/36) 已于 12 月 18 日合并。[该批次的 12 项提议与决定](https://github.com/fsyv/fsyv.github.io/blob/28a3b3997c2b17abe538c7ff41f8b3831bbb556e/research/review.md)保留在原批次的最后一次提交。本批从核对过的 origin/main 提交 3d9817a20ee535ad1f3bd628fa2e1818c4a8de7e 开始。下列提议均为 AI 候选。

| 日期 / 发现 | 具体提议与依据 | 知识位置及接受范围 | 决定 |
| --- | --- | --- | --- |
| 2026-12-21/B1 | 依据 He 与 Yu 的追加算例和表 II，补入当前注意力均值遗漏的历史权重和，以及连续调节后缀权重时使差距最大的条件。 | [追加后的注意力](../content/notes/kv-cache-optimization.md#attention-after-append)及[归一化前提](../content/notes/attention-qkv.md#computation)。推导固定查询，模型对照限指定字节预算和教师强制评测，保留 Qwen 32K 反向结果。 | 待审 |
| 2026-12-21/B2 | 依照 Jia 等的费用分解，将继续保留的命中费用与改写后失去折扣的旧后缀分开，结合两组计价和并发回放检验适用条件。 | [改写时机](../content/notes/kv-cache-optimization.md#when-to-edit-cached-history)。四次持平限固定序列的 AI 算例，单张 A100 的一次性测量不推广为稳定提速。 | 待审 |
| 2026-12-21/C1 | 同量材料移位后，低频混响可与全段均值反向。模拟教室在 2 kHz 加入扩散板前后，两处布置的实测排序互换。 | [吸声位置与房间衰减](../content/notes/absorber-placement-and-room-decay.md)及[房间声学地图](../content/maps/room-acoustics.md)。限原房间、声源、频带和测点，均值差与曲线方向不代替显著性或听感检验。 | 待审 |
| 2026-12-21/A1 | 对读 PARK 两版表 4 及 v2 第 6.3 节。16 卡实验中，两条新基线未改变最强基线的报告值，SWE 在回访零换端时与 Sticky 仍有约 2.80 倍的输出速率比。 | [路由与换端](../content/notes/kv-cache-optimization.md#routing-without-switching)及[版本证据](../content/sources/paper-park.md#routing-and-baselines)。保留原 v1 数据，未隔离首次分配、准入和打分的独立贡献。 | 待审 |
| 2026-12-21/A2 | 按 DéjàVu 的原规则对五人逐轮计数。相同的首轮公开记录下，再给定记忆内容可使最可能的赢家改变。 | [五节点条件胜率](../content/notes/repetition-memory-and-plurality-consensus.md#memory-and-conditional-winners)。限同步独立、含自环的完全图和指定初态，公开记录本身无法区分两段历史。 | 待审 |
| 2026-12-22/C1 | 三件木材都以 1021 年拟合最佳，原文检验仍容许 1022 年。直接代入配套均值与误差时，E3-1 的一项已超原报告总值。 | [年轮对齐与人类活动](../content/notes/radiocarbon-calibration-and-age-identifiability.md#annual-event-and-timber)和[计算证据](../content/sources/paper-kuitems-norse-timber-1021.md)。采纳范围可限计年、报告值和条件代入差异，保留作者实际输入与木材使用时点的缺口。 | 待审 |
| 2026-12-22/B1 | Obligo 表 3 的两组回放中，保留等待预算与缩短改写后缀保护分别减少和增加跟踪数，整批均更早完成。 | [跨轮恢复与准入](../content/notes/session-cache-pressure-and-metastability.md#recovery-obligations)。限指定回放及另测的在线时限，不推至所有改写、任务正确率或积压恢复。 | 待审 |
| 2026-12-22/A2 | 由 Premix 的请求恢复代价推得，续写概率为四成时，回载耗时超过重算 5/3 块后，保留第五块状态可比保留第三块状态更省，回载达到五块时打平。 | [回访前的状态选择](../content/notes/kv-cache-optimization.md#checkpoint-choice-before-arrival)。限一个槽、两个分支和串行回载的下一次请求。未评价在线淘汰策略。 | 待审 |
| 2026-12-22/A1 | 在原调度模型上加逐时自放电。即使全部供给早于负荷，只留均值仍有可计算的最坏绝对误差下界。 | [自放电与聚合误差](../content/notes/storage-time-aggregation-and-dual-values.md#self-discharge)。限末尾单次负荷、单位免费总供给及足够储能的 AI 构造。 | 待审 |
| 2026-12-22/B2 | Wei 等把精确投影梯度的累计降幅与同位移闭球内最优降幅比较。单步二维例达到约 83.93% 的统一下界。 | [同半径比较](../content/notes/projected-gradient-same-radius.md)及[单步证明](../content/notes/projected-gradient-same-radius.md#one-step-proof)。固定完整步长和全空间光滑凸假设，多步按作者定理引用。 | 待审 |

## 每日简报源文件

- [2026-12-22](digests/2026-12-22.md)
- [2026-12-21](digests/2026-12-21.md)

## 审核范围

接受、拒绝或暂缓可按日期、编号和具体小节分别记录。12 月 21 日的 B1、B2、A1 共用同一篇缓存笔记和[推理地图](../content/maps/transformer-and-inference.md)，三个小节可以分开判断。继续研究不改变知识的采纳状态。

[12 月 21 日反馈记录](feedback/2026-12-21.md)没有新增决定。2026-10-28/A1 的[实现核查](../content/questions/greedy-value-improvement.md)仍待可归属作者的实现，未列入本批采纳项。

[12 月 22 日反馈记录](feedback/2026-12-22.md)没有新增决定。当天 B1 讨论在多个会话间分配预算，A2 讨论给定容量后保留哪一份状态。两项可分别决定。

## 验证

[12 月 21 日运行回执](state/runs/2026-12-21.md)按实际进度记录本批候选提交的独立审核与构建。新增五项后的累计差异以[12 月 22 日运行回执](state/runs/2026-12-22.md)所列提交为准。
