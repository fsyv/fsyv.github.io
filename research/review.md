# 知识研究待审 · 2026-12-16 起

[上一批 PR #34](https://github.com/fsyv/fsyv.github.io/pull/34) 已于 12 月 15 日合并。[原批次的 42 项提议和决定](https://github.com/fsyv/fsyv.github.io/blob/b342d7bea21b69e15756e8fa9b07ba126918afae/research/review.md)保留在该批次最后一次提交。本批从核对过的 origin/main 提交 b91a374261c8d4eee4b49116fe3c878bdf4a98e2 开始。下列提议均为 AI 候选。

| 日期 / 发现 | 具体提议与依据 | 知识位置及接受范围 | 决定 |
| --- | --- | --- | --- |
| 2026-12-16/A1 | 沿用全开孔径的第一暗点间距，按两源中心内外分区与按匹配模式判别对中央遮挡给出相反评价。计入光子损失后，在模式分选下遮挡相对全开也从有利转为不利。依据为两篇光学原文与独立积分。 | [光子预算与读出](../content/notes/aperture-shaping-and-resolution-criteria.md#one-versus-two)。建议采纳已知中心、理想对准的算例，保留未知主星位置、背景和实际损耗问题。 | 待审 |
| 2026-12-16/B1 | Tao 的固定凸目标支持一族十二步循环。整数矩阵的正定性与 576 项支持不等式已独立核验。 | [短周期构造](../content/notes/two-block-admm-multiplier-step.md#short-polyhedral-cycle)。仅含单位罚参数、每次固定步长及配套初始化的反例，原步长界不变。 | 待审 |
| 2026-12-16/C1 | Stommel 模型给出回流偏西的条件。以 2021 年流函数解比较海盆，西岸窄带无量纲输运与体积流量可能反向变化。 | [西边界流](../content/notes/western-boundary-currents.md)和[流体地图分支](../content/maps/fluid-mechanics-and-dynamic-similarity.md#wind-driven-circulation)。限线性模型、指定风型和积分带，保留海面高度勘误疑点。 | 待审 |
| 2026-12-16/B2 | Sreenivasa 的串行测量分开零历史基线、整次命中和从头预填。比例下降时，实际耗能仍会增加。 | [缓存历史能耗](../content/notes/kv-cache-mechanism.md#cached-context-energy)。限该模型与设备、固定 256 个输出 token 的 GPU 增量，不作通用计费系数。 | 待审 |
| 2026-12-17/B1 | TALLY 分片合并仍满足逐类计数界。固定输入的三次写入反例说明，局部抵消可删去全局高权重对象的最新值。 | [合并计数与最新值](../content/notes/kv-cache-optimization.md#merged-counts-and-latest-values)。限键能正确分类、无衰减和读刷新、仅见分片摘要的推导，真实任务影响另测。 | 待审 |
| 2026-12-17/A1 | OBASE 固定实现按不同粒度汇总冷热区。相同访问在两种地址布局下使指标跨过代码的 2% 目标，论文的 1% 目标则给出另一判断。 | [布局与控制](../content/notes/hotness-fragmentation-and-net-reclaim.md#online-layout-and-control)。接受范围为指定扫描输入与原文的分组实验，原构建参数和全窗口净收益仍待验证。 | 待审 |
| 2026-12-17/C1 | 西南极年表和南极点甲烷研究分开冰气年龄差及样品内的气龄分布。两种等谱宽分布可令短峰相对参照一早一晚。 | [冰芯年代与峰时](../content/notes/ice-core-age-and-smoothing.md)及[古气候分支](../content/maps/geophysics-and-inverse-evidence.md#ice-core-chronology)。限原年表及 AI 反例，保留真实事件先后的独立检验。 | 待审 |
| 2026-12-17/B2 | 单点校准的合并误差中位数不能代表每个模型。Gemma 4 的额外对照显示前缀复用很少时，缓存开关仍可改变各层容量。 | [单点校准](../content/notes/storage-latency-and-slo.md#single-point-calibration)。限指定负载、引擎和预测误差，未隔离开关的独立性能贡献。 | 待审 |
| 2026-12-18/B1 | Andreakis 的分页定理和四键简证说明，最大表长三行、每页两行、百万键域时，相邻读取可新增的键从一个增至两个，最坏写入从每端四行增至百万行。 | [首次分页复制](../content/notes/storage-placement-and-migration.md#paginated-replication)。限空接收端、有序分页无结束标志、持续稳定值必须交付且可留多余行，按键计写入。另有结束标志并允许 999,998 次读和足够写入时间时，每端最坏写三行。 | 待审 |
| 2026-12-18/A1 | Hensen 等的公开候选记录可重算出 245 次、196 胜。补充材料的条件胜率界给出约 0.03917 的参考上尾，两次查看的局域反例说明停止规则不可省略。 | [计数与概率上界](../content/notes/bell-local-models-and-event-ready-tests.md#counting-wins)。限所给随机性假设与独立于已见数据的目标试次数，保留实际停止与设备条件的核实问题。 | 待审 |
| 2026-12-18/C1 | 质量片变换保留单一源红移的成像，固定观测时延后，时延距离与费马势差反向缩放。双像算例和复合透镜模拟分开精确变换与近似拟合。 | [时延距离](../content/notes/lensing-mass-sheet-and-time-delay.md)及[天文学分支](../content/maps/astronomy-and-observational-inference.md#mass-sheet)。接受范围限未知源尺度和本征亮度的模型，不给真实测距统一误差。 | 待审 |
| 2026-12-18/B2 | Kliukovkin 的 vLLM 0.2.4 双进程对照显示，改为流式可令六秒首块达标率升约 49 至 55 个百分点。另一个版本重跑出现空正文。 | [首块与完整交付](../content/notes/storage-latency-and-slo.md#response-chunks-and-completion)。只判断客户端计时与输出核验，保留原论文吞吐语境。 | 待审 |

## 每日简报源文件

- [2026-12-18](digests/2026-12-18.md)
- [2026-12-17](digests/2026-12-17.md)
- [2026-12-16](digests/2026-12-16.md)

## 审核范围

知识决定可按日期、编号、具体小节标明接受、拒绝或暂缓。例如“2026-12-16/A1 接受理想条件下的算例”。另可独立提出“2026-12-16/B2 继续研究回复长度对能耗的影响”。继续研究不改变采纳状态。三日反馈分别见[12 月 16 日](feedback/2026-12-16.md)、[12 月 17 日](feedback/2026-12-17.md)和[12 月 18 日](feedback/2026-12-18.md)的核对记录。

另在 [PARK 来源](../content/sources/paper-park.md#version-boundary)补记 v2 题录与摘要差异，既有 v1 实验结论保留。

## 验证

[12 月 18 日回执](state/runs/2026-12-18.md)按实际进度记录本轮累计差异的独立审核、构建与交付。[12 月 17 日回执](state/runs/2026-12-17.md)与[12 月 16 日回执](state/runs/2026-12-16.md)保留各日结果，仅覆盖当时的候选提交。
